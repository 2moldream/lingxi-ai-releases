# Handoff: 聆析 AI — 本地会议纪要（菜单栏应用 + 图标系统）

## Overview
聆析 AI 是一个 **macOS 菜单栏（menu-bar）本地会议纪要应用**：一键录音 → 本地实时转录 → AI 自动生成结构化纪要。本包含三部分设计：

1. **图标系统** — App 主图标（`.icns`）+ 7 个录音流程状态图标。
2. **菜单栏弹窗 UI** — 5 个界面态：列表·常态、列表·操作、详情·转录、详情·纪要、录音中。
3. **设置窗口 UI** — macOS System-Settings 式左侧分栏 + 右侧内容区，6 个分区：通用、转录、会议纪要总结、纪要模板、授权、关于与更新。

核心视觉隐喻是**声波**，附带 **AI 星芒**记忆点；整体为**深色玻璃质感 + 冷光**。

## About the Design Files
本包内的 `.dc.html` 文件是**用 HTML 制作的设计参考稿**——用于展示预期的外观与行为的原型，**不是可直接照搬的生产代码**。任务是**在目标代码库的既有环境中复刻这些设计**：

- 若已确定技术栈（本设计针对 macOS 菜单栏应用，推荐 **SwiftUI + AppKit `NSStatusItem` / `NSPopover`**，或 Electron + React），用该环境的既有模式与组件库实现。
- 状态图标已导出为**独立自播放 SVG**（`state-svg/`，动效内置），可直接引用；App 图标已导出为 **`AppIcon.iconset/`**（打包成 `.icns` 见下）。
- `.dc.html` 需要同目录的 `support.js` 才能在浏览器打开预览；它是原型运行时，**不要移植到生产**。

## Fidelity
**High-fidelity (hifi)。** 颜色、字体、间距、圆角、动效时长均为最终值，请按本文档 + HTML 稿**像素级复刻**，套用目标代码库的组件库实现。

## Design Tokens

### 颜色
- 背景（页面/弹窗）：`#0b0b0d`（最底） / 弹窗体 `#14151a`
- 弹窗表面叠加：`rgba(255,255,255,.03)`（头部/底栏）、`rgba(255,255,255,.055)`（悬停行）
- 描边：`rgba(255,255,255,.09)`（弹窗外框）、`rgba(255,255,255,.06~.07)`（分隔线）
- 主文字：`#f0f1f4`（标题）/ `#e6e9ee`（列表标题）/ `#c8ccd4`（正文）
- 次文字：`#8b909b` / 更弱 `#6d727d` / 元信息 `#5b606c`
- **强调色（冷银蓝）：`#5c6472`**；发光高亮变体 `#aab6d6` / `#c3cce4`（用于声波发光、"我"说话人、星芒、进度滑块）
- 录音红：`#e5484d`（计时文字 `#ff6b6f`），带 `box-shadow:0 0 7~8px rgba(229,72,77,.6~.8)` 光晕
- 图标描边（列表箭头）：`#4d525d`

### App 图标专用（浅银质，见 Icon System）
- 圆角矩形底：`linear-gradient(155deg,#fbfbfc,#c6cad2)`
- 声波柱：`#3a3e46`；中央/星芒强调：`#5c6472`
- macOS squircle 圆角比例：`border-radius: 22.5%`（宏观图标）；头部小徽标用 `30%`

### 字体
- 界面：**Space Grotesk**（400/500/600/700），中文回退 PingFang SC / system-ui
- 等宽（时间戳、计时、编号）：**IBM Plex Mono**（400/500）
- 字号：标题 15px/600；列表标题 14px/600；正文 12.5~13px；元信息 10~11px mono；分区标题 11px/700 letter-spacing .06em

### 圆角 / 阴影
- 弹窗：`border-radius:15px`；列表行/输入 `9px`；标签 `5~6px`；按钮 `9px`
- 弹窗阴影：`0 30px 70px -22px rgba(0,0,0,.8)`

### 尺寸
- 弹窗宽度：**332px**（menu-bar popover 标准窄宽）
- 头部高度：约 52px（padding 12~13px）
- 头部徽标：27×27px；录音键 26px（录音中主键 46px）

## Screens / Views

### 1. 列表 · 常态 (`#a1`)
- **Purpose**：打开菜单栏后的默认视图，浏览历史录音。
- **Layout**：竖向弹窗。头部（徽标 + "聆析 AI" + 录音键 + 折叠 chevron）→ 列表区（padding 6px，每行 padding 10px/9px，圆角 9px）。
- **Components**：
  - 每行：左侧 mini 声波图标（已总结=强调色 `#aab7cf`，未总结=灰 `#5b606c`）；中间标题 + `07-08 19:56 · 30秒`（mono）；右侧**状态标签**（已总结 `#c3cce4` on `rgba(170,182,214,.14)` / 未总结 `#7d838f` on `rgba(255,255,255,.06)`）；最右 chevron。
  - 首行有极淡选中底 `rgba(255,255,255,.04)`。
  - 操作图标（重命名/删除）**默认隐藏**，仅 hover 显现（见 a2）。

### 2. 列表 · 操作态 (`#a2`)
- **Purpose**：展示 hover 操作、重命名输入态、总结中态。
- **Components**：
  - **重命名输入行**：整行高亮底 `rgba(170,182,214,.08)` + 边框 `rgba(170,182,214,.2)`；输入框深底 `rgba(0,0,0,.35)` + `1.5px #aab6d6` 边框，含闪烁光标（`@keyframes caret` 1s step-end）；右侧绿勾确认（实心 `#aab6d6` 圆 + 深色勾）、灰叉取消。下方 mono 提示 `重命名 · Enter 确认 / Esc 取消`。
  - **hover 行**：底 `rgba(255,255,255,.055)`，右侧显现两个 26×26 圆角按钮：铅笔（重命名）、垃圾桶（删除），描边 `#c3cce4`。
  - **总结中标签**：`总结中` + 旋转 spinner（`@keyframes spin` 1s linear），配色同强调。

### 3. 详情 · 转录 (`#a3`)
- **Purpose**：单条录音详情，查看逐句转录。
- **Layout**：头部 → 标题行（返回 chevron + 标题/时间 + 重命名/删除图标）→ 播放条 → 分段切换 + 说话人筛选 → 转录列表 → 底部"在编辑器中打开"。
- **Components**：
  - **播放条**：30px 圆形播放键（`#aab6d6` + 发光）；进度轨 `rgba(255,255,255,.1)`，已播 `#aab6d6`（此处 34%），滑块白点带光晕；右侧 mono 时间 `0:10`。
  - **分段控件（纪要/转录）**：pill 容器 `rgba(255,255,255,.06)`；选中项 `#e6e9ee` 底 + 深字。
  - **说话人筛选（对方/我）**：`对方`=描边 pill；`我`=实心 `#aab6d6` 深字。
  - **转录条目**：每条 = mono 时间戳 `00:00`（`#5b606c`）+ 说话人（对方 `#8b909b` / **我 `#aab6d6`**）+ 正文 13px `#c8ccd4`。
  - **底部按钮**：浅底 `#e6e9ee` + 深字 + 外链图标 `在编辑器中打开`。
- **重要**：原界面详情页的**橙色渐变背景是异常，已移除**，改为中性深色。

### 4. 详情 · 纪要 (`#a4`)
- **Purpose**：查看 AI 生成的结构化纪要。
- **Components**：
  - 复用 a3 的头部/标题行/分段控件（此处"纪要"选中）。
  - 右上 **"AI 生成"** 标记：冷光星芒（`#c3cce4` + drop-shadow 发光 + `@keyframes twinkle`）+ 文字。
  - 分区结构（**示例字段，需与真实 AI 输出对齐**）：
    - **核心结论**：段落，关键词 `<b>` 加亮 `#f0f1f4`。
    - **待办事项**：发光小圆点 bullet（`#aab6d6` + 光晕）+ 任务，可含 `负责人 / 时限`（弱色 `#7d838f`）。
    - **参与人**：chip 标签。
  - 底部同 a3。

### 5. 录音中 (`#a5`)
- **Purpose**：录音进行时的紧凑态，含实时转录。**高度约为普通视图的一半。**
- **Components**：
  - **头部**：录音键位置换成红点 + mono 计时 pill（`rgba(229,72,77,.14)` 底，红点 `@keyframes recdot` 呼吸）。
  - **实时声波条**：约 13 根 3px 宽发光柱（`#aeb7cf`/`#c3cce4` + 光晕），`@keyframes eqbar`（.8s，各柱不同 delay）上下跳动，高度约 56px 容器。
  - **实时转录卡**：深底 `rgba(0,0,0,.28)` + 边框；顶部星芒 + mono "实时转录"；正文**逐字流入**（打字机效果，见交互），说话人前缀 `#aab6d6` 加粗；当前行尾带**闪烁光标**。
  - **控制区**：暂停键（38px，双竖条）+ 停止键（46px 红圆 + 白方块 + 红光晕）。**停止 = 结束并进入总结。**

## Interactions & Behavior
- **列表行**：hover 显示重命名/删除；点击行/箭头进详情。
- **重命名**：双击标题或点铅笔 → 内联输入框，Enter 确认 / Esc 取消 / 绿勾/灰叉。
- **录音**：点头部红键开始 → 切到 a5 录音中；暂停可继续；停止 → 生成纪要（列表出现"总结中"旋转标签，完成后变"已总结"）。
- **实时转录打字机效果**（a5 核心）：逐字追加文本，节奏约 **90ms/字**；每行写完切下一行；当前行行尾光标 **1s step-end 闪烁**。参考实现见 `Lingxi Popover.dc.html` 逻辑类 `Component`（`componentDidMount` 里的 `setInterval` + `renderVals`）。生产环境应改为**订阅真实转录流**（本地 ASR 增量结果），而非定时器演示。
- **分段/筛选**：纪要↔转录切换内容；对方/我筛选转录条目。
- **动效汇总**（时长/缓动）：
  - `eqbar` 声波：0.8s ease-in-out infinite，scaleY .28↔1
  - `recdot` 录音点呼吸：1.4s ease-in-out
  - `spin` 总结中：1s linear
  - `caret` 光标：1s step-end
  - `twinkle` 星芒：2.4s ease-in-out
  - 状态图标动效（start 脉冲环 / done 圆盘弹入+勾描绘 / error 抖动等）见 `state-svg/` 内联 CSS。

## State Management
- `recordings: [{ id, title, date, durationSec, status }]`，`status ∈ { none(未总结), summarizing(总结中), done(已总结) }`
- `view: list | detail | recording`；`detailTab: summary | transcript`；`speakerFilter: all | 对方 | 我`
- `recording: { elapsedSec, liveTranscript: [{ speaker, text }], paused }`
- `renamingId | null`
- 录音流：麦克风权限（见状态图标 permission/error）→ 采集 → 增量转录 → 停止后触发总结任务（异步，驱动列表 status）。

## Settings Window (`Lingxi Settings.dc.html`)

macOS System-Settings 式布局：**左侧分栏导航 + 右侧可滚动内容区**，标准桌面窗口（含红黄绿交通灯 + 品牌徽标 + 标题「聆析 AI 设置」）。窗口宽 760px、高约 616px；侧栏宽 196px。

### 侧栏导航（顺序即最终顺序）
上组（功能设置）：**通用 / 转录 / 会议纪要总结（侧栏简写“纪要总结”）/ 纪要模板** → 分隔线 → 下组（账户与信息）：**授权 / 关于与更新**。底部常驻 mono 脚注「音频与转录 始终只在本机处理」。
- 选中项：整行底 `rgba(170,182,214,.12)` + 左侧 3px 冷光竖条 `#aab6d6`；图标 `#c3cce4`、文字 `#f0f1f4`。未选中图标 `#8b909b`、文字 `#c8ccd4`。
- 每项左侧 16px 线性图标：授权=盾+勾、通用=滑块、转录=声波竖线、纪要总结=星芒、纪要模板=文档、关于=info 圆。
- 交互：点击切换 `section`，右侧内容整体替换（非滚动锚点）。默认停在「转录」。

### 分区内容

**通用**：两张卡片，各含标题 + 说明 + **开关（Toggle）**。开=track 渐变 `linear-gradient(90deg,#8f9ac0,#aab6d6)`、白色圆钮右移；关=track `rgba(255,255,255,.12)`。开关尺寸 42×25，钮 20px。
- `检测到会议自动开始录音`（默认开）
- `自动识别发言人姓名` + 「实验」标签（默认开）

**转录**：两组**卡片式单选**（不是原生 radio）。选中卡片 = 边框 `rgba(170,182,214,.55)` + 底 `rgba(170,182,214,.1)` + 外圈 `0 0 0 1px rgba(170,182,214,.25)`；左侧 16px 圆圈内 8px 实心冷光点。未选中边框 `rgba(255,255,255,.08)`、底 `rgba(255,255,255,.02)`、空心点。
- 转录引擎（3 选 1，默认 FunASR-Qwen）：系统(Apple) / SenseVoice 高精度(快) / FunASR-Qwen 高精度(最准,Metal 加速)
- 每组下方绿勾「模型已就绪」状态行 + 灰色说明段。
- 分隔线后：实时字幕引擎（2 选 1，默认 FunASR 流式 Paraformer）：系统(Apple,神经引擎省电) / FunASR 流式 Paraformer(中文更准)。

**会议纪要总结**：`总结方式` 为 **2×2 卡片单选**：Codex(本机 CLI) / 远程 Codex(SSH) / LLM API 接入 / 关闭(只保留转录)，默认远程。**关键交互——按所选方式条件展开不同配置卡**（深底 `rgba(0,0,0,.2)`）：
- 远程 Codex：三个输入框 SSH 主机 / 远端 codex 路径(可选) / 指定 Skill(可选) + 说明。
- 本机 CLI：本机 codex 路径(可选) + 说明。
- LLM API：API 供应商(select) / API Key(password) / 模型 + **橙色隐私警告**（会把转录发第三方）。
- 关闭：仅说明文字。
- `推理档位`（native select：低/中(推荐)/高，默认中）**仅在两种 Codex 方式下显示**，LLM/关闭时隐藏 + 对应说明。
- 输入框样式：底 `rgba(0,0,0,.32)`、边框 `rgba(255,255,255,.1)`、圆角 9px、mono 12.5px；focus 时边框 `#aab6d6` + `0 0 0 3px rgba(170,182,214,.15)`。

**纪要模板**：说明段 + 卡片列表（sc-for）。每行文档图标 + 名称 + **hover 才显现**的「编辑」链接(`#aab6d6`) 和删除图标。底部「+ 新增模板」(浅底主按钮，点击追加 `new-template`) 与「恢复内置模板」(次按钮，重置为 interview/job-interview/meeting)。

**授权**：卡片含绿色勾徽 + 「已授权 · 永久有效」；机器码行(mono `LXAI-BVTV-3ZHS-2B5V`) + **复制按钮**(点击 `navigator.clipboard`，1.6s 内显示绿勾「已复制」)；说明；红色描边「移除本机授权」危险按钮。

**关于与更新**：卡片含 52px App 图标徽标 + 「聆析 AI」+ 当前版本 `v0.9.7`；**检查更新**按钮(点击进入 1.8s「检查中」旋转态，随后回「已是最新版本」)；绿勾状态行；`自动检查更新` 开关(默认开)；签名校验说明。下方发布日志/隐私说明/开源许可链接。

### Settings 相关状态
```
section: 'general'|'transcribe'|'summary'|'template'|'auth'|'about'
autoRecord, speaker, autoUpdate: boolean（开关）
engine: 'apple'|'sense'|'qwen'（默认 qwen）
caption: 'apple'|'funasr'（默认 funasr）
summary: 'local'|'remote'|'llm'|'off'（默认 remote）→ 决定条件展开的配置卡
tier: 'low'|'mid'|'high'（默认 mid，仅 codex 方式生效）
templates: [{ id, name }]（增删/恢复）
copied, checking: 瞬时反馈标志
```

## Assets
- **App 图标**：`AppIcon.iconset/`（16→1024，含 @2x）。打包：`iconutil -c icns AppIcon.iconset -o AppIcon.icns`。
  - 注意：文件系统可能把 `@2x` 存成 `-2x`，打包前需改回 `@2x`。
- **状态图标（7 个，自播放 SVG，动效内置）**：`state-svg/recording|paused|stop|summarizing|done|permission|error.svg`。用法：`<img src="…/summarizing.svg">` 或内联 `<svg>`；改色替换 `#5c6472`(强调)与 `#c2c7d0`(浅描边)。
- **头部品牌徽标**：银质 squircle + 5 根声波柱（中柱 `#5c6472`）+ 右上星芒，与 App 图标同款（见任一弹窗头部）。
- 字体：Space Grotesk + IBM Plex Mono（Google Fonts）。图标为纯 SVG path，无第三方图标库依赖。

## Files
- `Lingxi Popover.dc.html` — 5 个弹窗界面态（列表/详情/录音）。**主参考。**
- `Lingxi Settings.dc.html` — 设置窗口，6 个分区 + 侧栏导航 + 全部交互（开关/卡片单选/条件展开/复制/检查更新/模板增删）。
- `Meeting Notes Icon System.dc.html` — App 图标 3 方向 + 尺寸梯度 + 7 状态图标规格表。
- `state-svg/*.svg` — 可直接用的状态图标。
- `AppIcon.iconset/*` — macOS App 图标全套尺寸。
- `support.js` — 仅用于在浏览器打开 `.dc.html` 预览，**不用于生产**。

> 用浏览器打开 `.dc.html` 即可查看交互原型（实时转录会自动播放）。
