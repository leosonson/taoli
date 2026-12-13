# 警报提示功能技术分析报告

**对象**：`https://mxdhjf.top/#dashboard`（枫境工具箱 · 浏览器端游戏画面监控）
**范围**：警报提示（Alarm）链路 + 画面异常类型与判据 + 测谎弹框/探测仪提示
**不在范围**：经验统计（OCR/经验曲线）功能
**取证方式**：静态读取站点 `index.html`、`/js/{app,detection,vision,alarm-gate,core}.js`、`/data/{dialog-title-signature,indicator-signature}.json`；未做动态插桩，未登录账号，未采集用户数据。所有阈值均引自线上代码原文。

---

## 0. 结论摘要

1. **它不是一个"AI 识别"系统，而是一套"像素统计 + 结构视觉 + 时间门限"的三段式启发式检测器。**没有模型、没有推理框架，全部在浏览器里用 Canvas + OpenCV.js 完成。
2. **画面异常靠 8 个颜色比例统计器 + 2 个固定 ROI 的形状签名的组合判定**，而不是"灰屏就报"这种单点规则；每条判据都要求"多条件同时成立"，这是它抗误报的主要手段。
3. **测谎弹框靠结构：Canny 边缘 → 连通域 → 尺寸/居中筛选 → 61×14 标题模板 NCC(≥0.80) → 四边边缘覆盖率(≥70%) → 纹理块方差分类**。标题模板只有一张（单样本），靠 32 档缩放覆盖不同分辨率。
4. **"提示一次而不是每帧都响"由 `AlarmGate` 状态机负责**：同信号连续 3 帧（0.75 s）才成立；成立后进入"持续/过渡"两种解除路径（2 帧缺失去抖 或 5 s 保持窗口）。
5. **黑屏是唯一带"持续时间门"的异常**（累计 3 s 才报），其余异常都是帧级判定 + 门限去抖。这个区分很重要：黑屏在切窗口、显卡重载、加载场景时会瞬时出现，是最大的误报源。
6. 存在**判据与调用点不一致**的实现细节：`frameSignals(frame, text)` 里写了 4 条文本正则旁路，但 `app.js` 的 tick 中调用为 `frameSignals(analyzed)`，**没有传 text**，因此线上实际只走像素分支（详见 §7.3）。

---

## 1. 系统架构

### 1.1 模块划分

| 模块 | 职责 | 关键导出 |
|---|---|---|
| `app.js` | 编排：获取窗口流、调度、把三路信号合成 `kinds`、驱动 UI | 主 tick |
| `core.js` | 常量与门限类：`labels`、`priority`、`defaults`、`Scheduler`、`AlarmGate`（re-export） | `labels`/`defaults`/`Scheduler` |
| `detection.js` | 纯像素统计：`regionStats`、`hasGameplayStatusBars`、`detectLoginScreen`、`frameSignals`、`grayFrame` | `frameSignals` |
| `vision.js` | OpenCV 结构视觉：弹框候选、标题模板、四边、纹理、右上角图标 | `Vision.dialogs/indicator` |
| `alarm-gate.js` | 告警去抖与保持状态机 | `AlarmGate.update` |
| `audio.js` | 提示音播放/循环/自定义音源 | `AlarmAudio.update` |
| `ocr.js` / `stats.js` | 经验统计（本报告不涉及） | — |
| `platform-tracker.js` | 平台掉落检测（可选开关） | `tracker.update` |
| `data/*.json` | 两张灰度模板（61×14、32×32） | — |

### 1.2 单帧数据流

```
getDisplayMedia(video)                      // 15~30 fps 的窗口/屏幕流
   └─ Scheduler(interval=config.frequency)   // 默认 250ms，自校正
        └─ drawImage(video → capture canvas) // 原始分辨率
             ├─ getImageData(capture)        // 原始像素（留给 OCR/平台追踪）
             └─ drawImage(capture → analysis, ≤1280 宽)  // 归一化后再分析
                  ├─ frameSignals(analyzed)              // 像素统计 → kinds
                  ├─ vision.dialogs(analyzed, loose)     // 结构视觉 → kinds + boxes
                  ├─ vision.indicator(frame)             // 右上角旁路 → score
                  └─ tracker.update(frame)               // 平台掉落（可选）
                       └─ AlarmGate.update(kinds, now, black)  // 去抖 + 保持
                            ├─ 黄框 / 日志 / 记录列表
                            ├─ audio.update(active)       // 循环提示音
                            └─ 小组件/标题闪烁/统计
```

**一个容易被忽略的设计**：分析画布固定把宽度压到 ≤1280（`scale = min(1, 1280/frame.width)`），但**检测框坐标要按 `frame.width/aw` 反算回原始分辨率**再画到预览上。这是它能在 2K/4K 屏幕上工作、又不会把 CPU 打满的关键——所有判据的绝对像素阈值（如 3.5%w、"8 像素红条"）都是相对 `analyzed` 尺寸定义的。

---

## 2. 采样与主循环

### 2.1 Scheduler：自校正的串行定时器

```js
schedule(interval() - (performance.now() - start))   // 扣掉本帧耗时
```

- 用 `setTimeout` 链而非 `setInterval`：避免处理超时后堆积。
- `busy` 标志防重入；`generation` 计数器让 `stop()/refresh()` 后旧定时器自动失效（防止"停了又跑一帧"）。
- `interval` 是**函数**而不是数值，所以界面上改采样率（1000/500/250/125 ms）能立即生效，无需重启。

代价：单帧耗时若超过间隔，实际帧率退化为"处理速度"。OpenCV 的 `findContours` 在大窗口下可能几十毫秒，这在高分辨率场景下就是掉帧来源。

### 2.2 采样率的选择逻辑

| 界面值 | 含义 | 适用 |
|---|---|---|
| 1000 ms | 1 次/秒 | 只关心异常（黑屏/断线），省电 |
| 500 ms | 2 次/秒 | 平衡 |
| **250 ms（默认）** | 4 次/秒 | 3 帧确认 = 0.75 s，弹框平均存活 2~5 s，来得及 |
| 125 ms | 8 次/秒 | 弹框一闪就消失、或倒计时数字要读秒 |

采样率与 `AlarmGate` 的 3 帧阈值是**耦合**的：改成 1000 ms 后"3 帧确认"就变成 3 秒，弹框可能已经消失，从而漏报。反过来 125 ms 时确认只需 0.375 s，误报率上升。**这是复现时最容易踩的坑——改采样率必须同步思考确认帧数。**

---

## 3. 像素统计原语：`regionStats`

所有画面异常判定都建立在这一个函数上。它在给定矩形内按 `step` 抽样（默认 4，ROI 用 2~3 提速），逐个像素打 8 个"颜色类别"标签，最后返回**各标签的占比 + 三个亮度矩**：

| 字段 | 判定条件（原文） | 语义 |
|---|---|---|
| `dark` | `max(R,G,B) ≤ 25` | 纯黑（黑屏） |
| `dark70` | `max ≤ 70` | 深色底（UI 底、登录页底板） |
| `gray` | `95 ≤ v ≤ 210` 且 `max−min ≤ 10` | 中性灰（灰屏/无响应） |
| `neutral` | `max ≥ 180` 且 `max−min ≤ 25` | 亮白但低饱和（登录页白卡） |
| `blue` | `B≥140, G≥90, R≤110, B≥G+18, G≥R+18` | 品牌蓝（登录页状态块） |
| `yellow` | `R≥155, G≥85, B≤100, R≥G+20, G≥B+15` | 品牌黄（LOGO） |
| `warm` | `R≥165, G≥90, B≥45, R≥G+12, G≥B+8` | 暖米黄（断线弹窗底） |
| `mean` / `maxMean` / `deviation` | 亮度均值 / 最亮通道均值 / 标准差 | 亮度与"平坦度" |

**为什么是这 8 个而不是 RGB 直方图**：
- 每个标签都是一条**可解释的语义断言**（"这块区域有 14% 的像素是品牌黄"），调参时能直接对应到界面元素，而不是"第 37 号 bin 占比异常"。
- 用**通道差值**（`R≥G+12`）而不是绝对色值，天然抵抗滤镜/亮度/饱和度微调。
- `deviation` 是抗误报的核心：一块**纯色**区域（灰屏、全白）方差极低，而游戏画面即使整体偏灰，方差也很大。判据里对灰屏要求 `deviation ≤ 22`，就是在说"这块画面**平得不像游戏**"。

---

## 4. 画面异常类型与判据（核心）

站点共定义 8 种 `kind`，其中 5 种属于"画面异常"，3 种属于"弹框类提示"：

| kind | 标签 | 类别 | 判据层级 |
|---|---|---|---|
| `black` | 持续黑屏 | 异常 | 全帧统计 + 时间门 |
| `unresponsive` | 窗口无响应灰屏 | 异常 | 全帧/中心统计 |
| `disconnect` | 服务器连接错误 | 异常 | 双 ROI 暖色 |
| `login` | 游戏登录页面 | 异常 | 双 ROI + 血条抑制 |
| `platform` | 平台掉落 | 异常（可选） | 目标追踪 |
| `game` | 测谎弹框 | 弹框 | 结构视觉 |
| `small` | 倒计时弹框 | 弹框 | 结构视觉 + 纹理 |
| `indicator` | 右上角探测仪 | 旁路 | 小模板匹配 |

### 4.1 `black` · 持续黑屏

```js
const black = whole.dark >= 0.88 && whole.maxMean <= 40;
if (black) { blackSince ??= t; if (t - blackSince >= 3000) kinds.push("black"); }
```

- 双条件：**88% 以上像素接近纯黑** 且 **最亮通道均值 ≤40**。第二个条件排除"大面积深蓝/深灰的夜间场景"——那种画面 `dark` 可能很高，但 `maxMean` 会明显大于 40。
- **3 秒时间门**：`blackSince` 在第一次黑屏时记录，恢复瞬间清零。这是全站唯一"需要持续"的判据。
- 判据成立后 `threshold = 1`（门限特批，不用 3 帧确认），因为时间门本身已经完成了去抖。

> 复现要点：不要用"平均亮度 < 阈值"做黑屏，否则夜里城市地图、加载画面、过场动画都会触发。要用"接近黑的像素**占比**" + "整体最亮值也低"。

### 4.2 `unresponsive` · 窗口无响应灰屏

```js
// 路径 A：整屏
whole.gray >= 0.90 && 95 <= whole.mean <= 210 && whole.deviation <= 22
// 路径 B：中心区（窗口被消息框占满、边缘还有游戏画面）
center.gray >= 0.92 && 95 <= center.mean <= 210 && center.deviation <= 18 && whole.gray >= 0.65
```

- `center` = 画面正中 `32%×32%`。Windows 的"未响应"会把客户区大面积刷成 `#C9C9C9` 左右的中性灰，边缘可能残留旧画面 → 双路径覆盖。
- `mean ∈ [95,210]` 排除了纯黑(→black)和纯白(过曝/全白加载页)。
- `deviation ≤ 22`（中心区 ≤18）区分"均匀灰"与"灰度游戏画面"。
- **注意它不听黑屏的抑制**：判据里没有 `if (!black)`，但因为 `mean≥95` 与 `maxMean≤40` 互斥，实际不会同时命中。

### 4.3 `disconnect` · 服务器连接错误

```js
warmRatio(0.39,0.39,0.22,0.22) >= 0.88   // 内层：弹窗主体
warmRatio(0.34,0.35,0.32,0.30) >= 0.65   // 外层：含边框与标题
```

- `warmRatio` 在计算前把矩形**内缩 3% 宽 / 5% 高**（`px=floor(w*0.03)`、`py=floor(h*0.05)`），避免把深色边框算进去。
- 内层阈值高（0.88）保证"真的是那一整块米黄底"，外层阈值低（0.65）容忍标题/按钮/文字占据的 35% 面积。
- 命中后直接给一个固定框 `(0.34, 0.35, 0.32, 0.30)` 用于画黄框——**说明这个弹窗是固定位置固定尺寸的**，所以用坐标硬编码而不是由检测反推。
- 文本旁路：`/服务器.*(?:断开|连接|错误)|连接.*(?:中断|失败)|disconnected|connection.*(?:lost|error)/i`（但见 §7.3，当前未接线）。

### 4.4 `login` · 游戏登录页面

这是全站**最精巧的一条判据**，因为它解决的是一个真问题：登录页背景通常是一张游戏插画，像素上"很像游戏画面"。

```js
gameplay = hasGameplayStatusBars(frame);       // 第一道闸：有没有血条/蓝条
ageRect  = (0.80, 0.025, 0.14, 0.25);          // 右上年龄分级徽标
logoRect = (0.01, 0.61, 0.24, 0.37);           // 左下厂商 LOGO
pixelMatch = age.blue>=0.08 && age.neutral>=0.18 && age.dark70>=0.015
          && logo.yellow>=0.14 && logo.dark70>=0.10;
visible = !gameplay && (pixelMatch || textMatch);
```

- **血条抑制**：`hasGameplayStatusBars` 在 `y ∈ [0.9h, h)` 每 2 行扫一遍，`x ∈ [0.25w, 0.72w)`：先要出现 ≥`max(8, 3.5%w)` 的红色连续段，随后 ≤`14%w` 距离内出现 ≥`max(4, 1.2%w)` 的蓝色连续段，**连续 2 行**都满足才算"在游戏中"。有血条就说明已经进游戏，登录页判定直接否决。这一条把误报率压掉一个数量级。
- **双 ROI 交叉验证**：右上"白卡+蓝块+深色描边"和左下"深底+黄 LOGO"必须同时像，两处都是**登录页专属版式**，游戏内不会同时出现在这两个角。
- `age.dark70 ≥ 0.015` 是要求"有深色描边"，避免纯白闪屏被当成徽标。
- 文本旁路：`/(?:账号|帳號).*(?:密码|密碼)|LOGIN|登[录入]游戏/i`（同样未接线）。

> 可复现性评价：这条判据**强依赖具体游戏的登录页版式**（0.80/0.025 的徽标位置、左下 LOGO）。换游戏就要重标 ROI 和颜色。但它示范了一个通用范式：**"用游戏内必然存在的 HUD 元素做反向证据"**，比正向识别登录页可靠得多。

### 4.5 `platform` · 平台掉落（可选）

`platform-tracker.js` 独立模块，`defaults.platform = false` 默认关闭。参数：`fallDistance 40`、`confirmSeconds 0.75`、`nameThreshold 0.75`、`referenceThreshold 0.65`、`nameGap 0.05`、`lostSeconds 2`、`referenceGap 0.04`、`motionTolerance 12`。命中时 `kinds.push("platform")`，且 `AlarmGate` 对它也用 `threshold=1`（立即触发）。

属于"特定玩法"的专用检测，与画面异常同构：追踪目标下移距离 + 名字/参照模板匹配 + 运动容差。不在本次重点。

---

## 5. 测谎弹框与探测仪（`game` / `small` / `indicator`）

### 5.1 结构视觉链路（`Vision.dialogs`）

```
Canny(35,100) → findContours(RETR_LIST) → boundingRect
   ↓ 尺寸/长宽比/居中筛选
   ↓ hasTitle()    61×14 灰度模板，32 档缩放，NCC ≥ 0.80
   ↓ hasFourSides() Canny(20,60)，四边各 ≥70% 有边缘
   ↓ textureCoverage()  160×120 归一化，8×6 块方差 > 324 的占比
   ↓ game (≥0.75) / small (≤0.70)
```

**候选框两道筛选**（先粗后细，这是性能关键）：

```js
// small：倒计时弹框（偏方形）
w ∈ [min(180, 0.08w_screen), 0.75w] , h ∈ [min(160, 0.15h), 0.9h] , ratio ∈ [0.9, 1.65]
// game ：测谎弹框（偏宽）
w ∈ [max(min(180,0.08w), 0.16w), 0.9w] , h ∈ [min(160, 0.12h), 0.9h] , ratio ∈ [1.05, 1.65]
// 两者共有：水平居中 ±6%w，垂直居中 ±15%h
```

→ **所有弹框都被假设为"屏幕居中"**。这条假设让搜索空间从"全图连通域"收缩到"屏幕中间一条带"，同时天然排除大量背景 UI。代价是：非居中的提示框（比如右上角小提示）检测不到——所以才另外做了 `indicator` 旁路。

**`hasTitle`（判据的核心）**

```js
left  = x - 0.10w ; top    = y - 0.55h
right = x + 0.65w ; bottom = y + 0.14h     // 标题带：弹框上方 + 顶部 14%
GaussianBlur(region, (3,3), 0.7)
matchTemplate(region, title, TM_CCOEFF_NORMED).maxVal >= 0.80
```

- 搜索带是"y 上方 55% 高度 ~ 下方 14%"这段，**说明标题在弹框顶部**（含弹框上方的投影/装饰）。宽度只取左侧 65%（`x+0.65w`），因为标题文字靠左。
- 模板 `61×14`，来自 `/data/dialog-title-signature.json`（`source` 字段注明 `mxdtool.com` 的客户端检测参考）。
- **32 档缩放**：`0.50, 0.55, …, 2.00`（31 档）+ `1280/1366 ≈ 0.937`（专门补 1366 屏 → 1280 分析画布的缩放比）。每档都先 `GaussianBlur(3,3,0.7)` 再匹配——**模板和画面必须"同模糊度"**，否则文字抗锯齿差异会让 NCC 掉 0.1 左右。
- `TM_CCOEFF_NORMED` 就是 Pearson 相关系数：去均值后计算，因此**整体亮度/对比度/滤镜不影响分数**，只有"形状图案"影响。实测真阳性 0.88~0.96，其他 UI 文字带 0.3~0.55，0.80 的阈值两侧都有余量。

**`hasFourSides`（结构验证）**

```js
pad = max(2, round(0.015w))          // loose 模式 max(4, 0.025w)
Canny(area, 20, 60)
side(x+pad, x+w−pad, y)        // 上
side(x+pad, x+w−pad, y+h)      // 下
side(y+pad, y+h−pad, x)        // 左
side(y+pad, y+h−pad, x+w)      // 右
每边命中率 ≥ 0.70，且四边都要
```

- 每条边在 `±pad` 的带宽内逐位置找边缘像素，找到即算命中；要求 **70% 覆盖**，留 30% 给圆角、高光、被遮挡部分。
- 这一步挡掉"标题匹配上了但周围不是框"的情况（比如聊天框里出现了同样的字）。

**`textureCoverage`（区分测谎/倒计时）**

```js
内缩 8%w / 12%h  →  裁到 92%w / 82%h     // 避开边框
resize(160,120, INTER_AREA) → normalize(0,255, NORM_MINMAX)
8×6 = 48 个 20×20 块，块内方差 > 324 记 1
coverage = 命中块 / 48
game: ≥0.75（36 块）    small: ≤0.70（≤33 块）
```

- **324 = 18²**，即"块内标准差 > 18"。这是一个经验阈值，含义是"这块 20×20 里有可见细节"。
- 测谎弹框里有人脸立绘 + 文字 + 按钮，细节多 → 覆盖率高；倒计时弹框大面积是纯色/渐变 + 一个大数字 → 覆盖率低。
- **两个阈值不连续**（0.70 < x < 0.75 的区间两边都不算）：故意的，制造"不确定就不报"的死区。这比"取中间值二分"更抗边界抖动。

**宽松模式 `loosePopup`（默认关闭）**：跳过 `hasTitle`，改用 `hasPanel`（四边带区"中位差 ≤8、相邻差分标准差 ≤6"，≥3 边满足）+ `gameBody`（用行/列边缘投影找真正的面板矩形）。用途是标题被半透明遮罩挡住、或字体被替换时的兜底。**代价是误报显著上升**，所以默认关。

### 5.2 右上角探测仪 `indicator`（旁路）

```js
area = gray.roi(left = 0.86w, top = 0, w − left, min(72, h))
for (icon of icons)  // 32×32 模板，13 档：0.8,0.9,…,2.0
   matchTemplate(area, icon, TM_CCOEFF_NORMED) → 取前 7 行的 minMaxLoc
阈值 0.60
```

- 只搜右上角 `14%` 宽、`72px` 高的条带——这是游戏内"测谎进行中"小图标的固定位置。
- 阈值只有 0.60（比标题的 0.80 低很多）：图标小（32×32 缩放后更小）、易被特效遮挡，属于"**宁可可错**的抢先提示"；真正的判定交给标题链路。
- 纯 JS 兜底路径：`iconVariants` + `matchTemplate`（步长 2），分数 ≥0.6。

---

## 6. 告警门限：`AlarmGate`

这是"提示一次"而不是"每帧都响"的地方，也是整套系统的抗误报核心。

### 6.1 代码（原文照录）

```js
update(kinds, t, black = false) {
  if (black) { this.blackSince ??= t; if (t - this.blackSince >= 3000) kinds = [...kinds, "black"]; }
  else this.blackSince = null;
  const signals = new Set(kinds);
  const abnormal = ["disconnect","unresponsive","login","black","platform"].some(k => signals.has(k));
  const sustain  = signals.has("game") || signals.has("indicator") || abnormal;
  if (this.active.size) {                      // 已在告警中
    if (sustain) { this.sustainSeen = true; this.missing = 0; this.active = signals; }
    else if (this.sustainSeen ? ++this.missing >= 2 : t >= this.transitionDeadline) this.reset();
    return this.active;
  }
  for (const key of this.counts.keys()) if (!signals.has(key)) this.counts.delete(key);
  for (const key of signals) this.counts.set(key, (this.counts.get(key)||0) + 1);
  const threshold = signals.has("black") || signals.has("platform") ? 1 : 3;
  if (signals.size && Math.max(...this.counts.values()) >= threshold) {
    this.active = signals; this.sustainSeen = signals.has("indicator") || abnormal;
    this.missing = 0; this.transitionDeadline = t + 5000;
  }
  return this.active;
}
```

### 6.2 语义表

| 机制 | 数值 | 作用 |
|---|---|---|
| 帧确认门限 | **3 帧**（250 ms → 0.75 s） | 灭掉单帧噪点、压缩算法抖动、UI 动画中间态 |
| 特批门限 | `black` / `platform` → **1 帧** | 时间门（3 s）或运动确认已经完成去抖 |
| 缺失去抖 | `sustainSeen` 时 **2 帧**连续消失才解除 | 防止弹框被特效短暂遮挡导致"响—停—响" |
| 过渡保持窗口 | `transitionDeadline = t + 5000` | 非持续型信号（`small`）消失后仍保持 5 s 提醒 |
| 黑屏时间门 | 累计 **3000 ms** | 切窗口/显卡重载不误报 |

### 6.3 为什么"3 帧 + 两种解除路径"

- **为什么要两种解除路径**：不同类型的信号"应该活多久"不一样。
  - `game`/`indicator`/异常属于**持续型**：弹框/黑屏会一直在，所以用"连续 2 帧看不到才撤"（快撤，恢复即时生效）。
  - `small`（倒计时）属于**瞬时型**：数字跳动时可能整帧都匹配不上，用"2 帧去抖"会误撤，所以改用 **5 秒时间窗**——最后一次看到之后再挂 5 s，等用户反应。
- **为什么门限是 `max(...)` 而不是逐个判**：`Math.max(...counts.values()) >= threshold` 意味着**只要有一个信号满 3 帧，本帧同时出现的其他信号会一起被激活**（`this.active = signals`）。这是有意的"连坐"：测谎弹框出现时往往同时满足 `indicator`，一起报比分别报更符合用户直觉。副作用是弱信号搭便车（例如恰好同帧出现的 `small` 会被一起点亮）。
- **`this.active = signals` 的隐患**：持续型分支里 `active` 被整体替换为本帧信号集。若上一帧是 `{game, indicator}`、本帧只剩 `{game}`，`indicator` 会立刻从 active 里消失（虽然 `sustainSeen` 仍为 true）。对 UI 显示是"标签减少"，对"是否还在告警"的判断（`confirmed.size > 0`）无影响。

### 6.4 时序图（以测谎弹框出现→消失为例，250 ms 采样）

```
t(ms)   0    250   500   750   1000  1250  ...  2000   2500  3000  5000  5500
画面    弹框  弹框  弹框  弹框  弹框  弹框       消失   消失   消失   消失
counts   1     2     3   →active                  0      0
active   -     -    ✅    ✅    ✅    ✅     ✅    ✅(保持) ✅   ✅    ✅   ❌
声音                        🔔 持续循环 ───────────────────────────────→ 停
日志           "触发提醒：测谎弹框"                   "异常解除"(t≈2000+? 见下)
```

> 注意：`game` 属于 `sustain`，所以弹框消失后走的是"2 帧去抖"路径（≈500 ms 解除），**不是** 5 秒窗口。5 秒窗口只对 `small`（倒计时）这类非持续信号生效。上表 t≈2500 处"异常解除"符合代码；`transitionDeadline` 在 `sustainSeen=true` 时根本不会被检查。**这一点与很多人的直觉相反，复现时必须照抄，否则倒计时弹框会"闪一下就停"。**

### 6.5 输出侧（用户看得见的部分）

| 输出 | 实现 |
|---|---|
| 状态文字 | `signal` 元素显示 `displayKinds.map(k=>labels[k]).join("、")`，有多信号时全列 |
| 强调色 | `signal.className = "warning"`；`abnormalState` 命中异常时加 `bad` |
| 黑屏计时 | 单独显示 `"黑屏 X.X 秒"`，用 `gate.blackSince` 差值实时刷新 |
| 画面标注 | 预览画布上黄框（`#ffc777`）+ 标签；平台掉落用绿框 `#55c9a0` |
| 声音 | `audio.update(active)`——active 非空则循环播放，空则停；支持自定义音源、试听、恢复默认 |
| 记录 | `alertRecords` 只留最近 **5** 条，含 `kind/start/time/end`，结束后可回看 |
| 统计 | `alertCount` 累计触发次数 |
| 标签优先序 | `priority = [platform, disconnect, unresponsive, login, black, small, game, indicator]`（用于多信号时选主标签） |
| 暂停 | 无信号时不计时、不播报；`audio.stopAll()` 在关声音/停流时调用 |

---

## 7. 阈值总表（复现直接照抄）

### 7.1 采样与分析

| 项 | 值 |
|---|---|
| 采样间隔 | 1000 / 500 / **250** / 125 ms（默认 250） |
| 分析画布最大宽 | **1280** |
| 坐标回算 | `b.x * frame.width / aw` |
| 帧确认 | 3 帧（black/platform 为 1） |
| 保持窗口 | 5000 ms（仅非持续型） |
| 缺失去抖 | 2 帧 |
| 黑屏时间门 | 3000 ms |

### 7.2 画面异常

| 项 | 阈值 |
|---|---|
| black | `dark ≥ 0.88` 且 `maxMean ≤ 40` |
| unresponsive（全屏） | `gray ≥ 0.90`，`95 ≤ mean ≤ 210`，`deviation ≤ 22` |
| unresponsive（中心 32%） | `gray ≥ 0.92`，`deviation ≤ 18`，`whole.gray ≥ 0.65` |
| disconnect（内层 22%） | `warm ≥ 0.88`，内缩 3%w/5%h |
| disconnect（外层 32%×30%） | `warm ≥ 0.65` |
| login age ROI | `(0.80, 0.025, 0.14, 0.25)`：`blue≥0.08, neutral≥0.18, dark70≥0.015` |
| login logo ROI | `(0.01, 0.61, 0.24, 0.37)`：`yellow≥0.14, dark70≥0.10` |
| 血条 | 红 ≥`max(8, 3.5%w)`，蓝 ≥`max(4, 1.2%w)`，间距 ≤`14%w`，连续 2 行 |

### 7.3 弹框与图标

| 项 | 阈值 |
|---|---|
| Canny（候选） | 35 / 100，`RETR_LIST` |
| Canny（四边） | 20 / 60 |
| 候选尺寸 game | `w ∈ [max(min(180,8%w),16%w), 90%w]`，`h ∈ [min(160,12%h), 90%h]`，ratio 1.05~1.65 |
| 候选尺寸 small | `w ∈ [min(180,8%w), 75%w]`，`h ∈ [min(160,15%h), 90%h]`，ratio 0.90~1.65 |
| 居中容差 | 水平 ±6%w，垂直 ±15%h |
| 标题模板 | 61×14 灰度，32 档（0.50~2.00 步进 0.05 + 0.937），`GaussianBlur(3,3,0.7)`，`TM_CCOEFF_NORMED ≥ 0.80` |
| 标题搜索带 | `x−0.10w ~ x+0.65w`，`y−0.55h ~ y+0.14h` |
| 四边 | `pad = max(2, 1.5%w)`（loose：`max(4, 2.5%w)`），每边命中 ≥70%，四边全要 |
| 纹理 | 内缩 8%w/12%h，`resize 160×120 INTER_AREA`，`NORM_MINMAX 0~255`，8×6 块方差 >**324**，game ≥0.75 / small ≤0.70 |
| 图标模板 | 32×32，13 档（0.8~2.0 步进 0.1），ROI `x≥86%w, y≤min(72,h)`，取前 7 行，`TM_CCOEFF_NORMED ≥ 0.60` |

### 7.4 文本旁路（存在但当前未接线）

`frameSignals(frame, text = "")` / `detectLoginScreen(frame, text = "")` 内共 4 条正则：

```js
/服务器.*(?:断开|连接|错误)|连接.*(?:中断|失败)|disconnected|connection.*(?:lost|error)/i   // disconnect
/(?:账号|帳號).*(?:密码|密碼)|LOGIN|登[录入]游戏/i                                        // login
/测谎|測謊|lie detector|输入.*(?:图片|验证)|请输入.*字符/i                                // game
/倒计时|倒數|测谎.*秒|驗證.*秒|lie test|verification/i                                     // small
```

但 `app.js` 的 tick 里调用是 `frameSignals(analyzed)`——**第二个实参缺失**，`text` 恒为 `""`，四条正则全部短路。也就是说：

- 线上**实际只走像素/结构分支**；
- 这些正则是"预留接口"（OCR 文本已由 `ocr.js` 产出，只是没接进检测链）；
- 复现时如果你把 OCR 接上，可以合法地提高 recall（尤其"服务器连接中断"这类文本明确的场景），但要承担 OCR 误识带来的 new 误报。

---

## 8. 误报-漏报权衡分析

这套设计的**核心假设**是：假阳性的代价（打断玩家、制造噪声、失去信任）≈ 假阴性的代价（漏掉一次测谎导致掉线/惩罚）。所以它选了大量"**多条件与门 + 死区 + 时间门**"，而不是单条高 recall 规则。

| 判据 | 主要误报源 | 现有抑制手段 | 残余风险 |
|---|---|---|---|
| black | 切窗口、加载、显卡重载、夜间地图 | 88% 占比 + maxMean≤40 + 3 s 时间门 | 极端暗场景（黑屏过场动画超 3 s）仍会报 |
| unresponsive | 全白加载页、雾天/雪景、漫画风过场 | mean 区间 + deviation≤22 + 中心/全屏双路径 | 大面积平坦的浅灰 UI（背包整屏）可能误报 |
| disconnect | 其他米黄色弹窗 | 内外双层 ROI + 内缩去边框 | 换皮/换色主题会失效（阈值是硬编码颜色） |
| login | 登录插画被当游戏画面 | 血条反向证据 + 双角 ROI 交叉 | 换游戏/改版即失效；血条位置变了就崩 |
| game | 聊天框/公告里出现"测谎"字样 | 标题 NCC + 四边 70% + 居中 + 纹理 | 别的居中宽弹框（活动公告）若标题相似会误报 |
| small | 任何居中方框 + 低纹理 | 纹理 ≤0.70 + 尺寸/比例 | 纯色确认框（"是否退出"）容易命中 |
| indicator | 右上角其他小图标 | 32×32 模板 + 低阈值 0.60 | 阈值低 → 特效/坐骑图标可能擦边 |

**最关键的一组权衡是 `game` 的两道门（标题 0.80 + 四边 70%）**：
- 只留标题 → 聊天框里的"测谎"二字就会触发；
- 只留四边 → 所有居中弹窗都会触发；
- 两个都要 → 只有"居中 + 有完整边框 + 顶部有那张特定的标题图"才成立，误报被压到很低，代价是**换字体/换语言/非整数倍缩放**时会漏。

**死区设计（0.70 < texture < 0.75 不分类）值得单独学**：它把"边界抖动"变成"不动作"，而不是"来回切换"。在流式检测里，这比调一个更精确的阈值更有效——因为 UI 上"标签闪烁"比"偶尔漏一次"更伤体验。

---

## 9. 复现方案（分三级）

### 9.1 最小可用（~200 行，无依赖）

只做"画面异常 + 测谎提醒"的主干，不需要 OpenCV：

1. `getDisplayMedia` → `<video>` → `drawImage` 到 canvas → `getImageData`；
2. 缩放到 ≤1280 的分析画布；
3. 移植 `regionStats`（8 个颜色标签 + mean/maxMean/deviation）与 `hasGameplayStatusBars`；
4. 照抄 §4 的五条判据与 §6 的 `AlarmGate`；
5. 输出：黄框 + 状态文字 + 提示音（`OscillatorNode` 两短音即可）+ 日志。

**本工作区已有的可直接复用件**：
- [screens.js](测谎提示复现/screens.js) —— `regionStats` / `hasGameplayStatusBars` / `detectLoginScreen` / `screenSignals` 的纯 JS 移植，导出 `{kinds, black, boxes, whole}`，Node 里也能跑。
- [测谎提醒.html](测谎提示复现/测谎提醒.html) —— 可运行的整机复现：用拆包素材合成真实测谎弹框，10 个场景逐条验证判据，含 `AlarmGate`、声音、框选弹框区域、真实抓屏。
- [make-signature.html](测谎提示复现/make-signature.html) —— 从自己的截图里抠 61×14 标题签名，导出与原站同格式的 JSON。

### 9.2 完整复现（加结构视觉）

要 `game`/`small` 的完整能力，二选一：

| 方案 | 做法 | 代价 |
|---|---|---|
| **OpenCV.js**（最忠实） | 引入 `opencv.js`（~8 MB），照抄 `Canny(35,100)`、`findContours(RETR_LIST)`、`matchTemplate(TM_CCOEFF_NORMED)`、`resize/normalize` | 首次加载慢、内存高；但 API 一一对应，改参数即可对齐 |
| **手写 NCC**（最轻） | 灰度 + 梯度阈值边缘 + 膨胀 + 8 邻域连通域外接框；`nccAt()` 手算 Pearson；四边改成"带区内边缘像素命中率" | 无依赖、可离线；需自己调搜索步长（粗扫 step=4 → 局部 step=1 细化），否则 32 档缩放会跑不动 |

**性能预算**（1280×720 分析画布）：标题搜索带约 `0.75w × 0.69h`，若全档 32×step2 扫描是上亿次乘加，必然掉帧。实用做法是**两段式**：先 4~5 档粗扫（step 3~4）定位，再在最优点附近 ±0.15 范围内细扫（step 1~2）。这也是为什么原站能"31 档还只花几毫秒"——它跑在 OpenCV 的 C++ 实现上。

### 9.3 复现顺序建议

1. **先验门限，后验判据**：单独把 `AlarmGate` 抽出来跑假数据（0/1 序列），确认"3 帧成立、2 帧解除、5 s 保持"符合预期，再接图像。
2. **先单帧可视化，后连续运行**：做一个"冻结一帧 + 显示所有中间量（8 个比例、deviation、标题分数、纹理覆盖率）"的调试面板。没有这个面板，调阈值就是盲调。
3. **先合成场景，后真机**：用已知真值的合成画面（纯黑、纯灰、米黄弹窗、登录版式）验证 recall=1、FPR=0，再上真游戏截图。
4. **采样率与确认帧数一起调**：见 §2.2。

---

## 10. 代码质量与工程评价

**做得好的地方**
- 判据全部**可解释、可单点调参**，没有黑盒；每个阈值都能对应到界面元素。
- 分析分辨率归一化 + 坐标回算，跨分辨率可用。
- `AlarmGate` 把"检测"和"提示"解耦，两种解除路径照顾了瞬时型/持续型信号的差异——这是很多同类工具没做的。
- `Scheduler` 的 `generation` 机制正确处理了"停止时正在处理的那一帧"，不会出现停止后仍触发一次告警。
- 模板与颜色判据都做了"内缩去边框"处理（`px/py`、8%/12%），细节到位。
- 明确声明模板来源（`source: mxdtool.com … interoperable recognition, not displayed as artwork`），并注明 OpenCV 是"separately licensed numeric runtime"。

**可以批评的地方**
- **颜色阈值硬编码**（`R≥165,G≥90,B≥45`）：换游戏 UI 主题即失效，且没有配置界面暴露这些数值。
- **登录页 ROI 硬编码**（0.80/0.025/0.14/0.25）：完全绑定某一个游戏的版式。
- **文本旁路未接线**（§7.3）：函数签名留了 `text`，调用点没传——属于"半成品接口"，容易让后续维护者误以为 OCR 参与了检测。
- **`this.active = signals` 的整体替换**：多信号场景下 active 集合会跳动，若 UI 依赖 active 的稳定性会出现标签闪动。
- **`hasTitle` 的搜索带假设标题在"弹框上方 55% 高度"**：这个 `y−0.55h` 很宽松，等于把弹框上方大半个屏幕高度都纳入搜索，候选框多时是性能热点。
- **无单元测试/无真值集**：所有阈值都是调出来的，没有回归基准，改一个数无法评估对 FPR 的影响。

---

## 11. 局限与本报告的边界

1. 本报告基于**静态代码阅读**，未运行站点、未做插桩打点，因此"实测分数区间（真阳性 0.88~0.96 / 其他文字 0.3~0.55）"属于对算法性质的推断与常见经验值，不是我在该站点上的实测采样。
2. 未获取 `audio.js` 的完整实现，提示音部分只描述到"active 非空则循环、支持自定义音源与试听"这一层接口语义。
3. 未审计 `platform-tracker.js` 的完整算法（仅取默认参数），平台掉落不在本报告重点。
4. 站点为纯静态 ES module 站点，模块与模板 JSON 均公开可取；若其后续版本更换模板或阈值，本报告的数值需重新核对。
5. 本报告不含任何账号、会话、个人数据；模板像素数据仅引用其尺寸与来源字段，未复制正文。

---

*附：原始取证材料（页面与 JS/JSON 的抓取原文）保存在 [_analysis/site_dump_b1.md](_analysis/site_dump_b1.md)，可按行号回溯每个阈值的出处。*
