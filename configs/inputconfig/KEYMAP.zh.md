**英文版：** [KEYMAP.md](KEYMAP.md)

# Joy-Con 宏键盘键位

冻结预设。它与作者 Mac 上截至 2026-12-01（Asia/Shanghai）的实时 Joy-Con 映射一致。合体的 Joy-Con (L/R) 按 Switch 的方式双手握，不要横过来。

下面的表是准的。InputConfig 截图是这份预设的应用内布局。ZL 是 Cursor Left，ZR 是 Cursor Right。Plus 在画面上的标签是短按，Enter (Return)。按住 3 秒发 Command+Enter（Codex Steer）是同一行上的额外动作，所以布局视图不另画一个键。在这个窗口大小下，InputConfig 的布局视图还会截断一些标签：ZR 的 “repeats while held”、Codex 的 Command+Shift+D 快捷键，以及 Space Right 的 Control+Right。文末的示意图写出短按、长按、被截断的标签，以及 0.55 的摇杆死区。

还原步骤见 [README.zh.md](README.zh.md)。它和 Free3 + iPhone 的差别见[根目录 README](../../README.zh.md#three-setups) 里的对照表。

## 应用内布局

![InputConfig 里 Joy-Con Macropad 预设的布局](joy-con-macropad-layout.png)

这张截图是应用内布局。ZL 是 Cursor Left（Left Arrow），“repeats while held” 在画面上是完整的。ZR 是 Cursor Right（Right Arrow）；屏幕上的那一行被截在 “repeats while h…”。L 是 Prev Session（Option+Up）。R 是 Next Session（Option+Down）。Plus 标成 Enter (Return)，那是短按。3 秒的 Command+Enter 长按在这个视图里不是第二个控件。界面把标签截断的地方，以及这个长按，以下面的书面键位为准。

截图上能看到的内容，包括被界面截断的标签：

| 屏幕上的标签 | 完整映射 |
| --- | --- |
| ZL — Cursor Left (Left Arrow), repeats while held | ZL 发送 Left Arrow。按键重复已打开。这个标签在画面上是完整的 |
| ZR — “Cursor Right (Right Arrow), repeats while h…” | ZR 发送 Right Arrow。按键重复已打开。被截掉的是 “repeats while held” |
| L — Prev Session (Option+Up) | L 发送 Option+Up |
| R — Next Session (Option+Down) | R 发送 Option+Down |
| − — Escape | Minus 发送 Escape |
| + — Enter (Return) | 短按：Plus 发送 Return，并且在松开时才发出。按住 Plus 3 秒：Command+Enter（Codex Steer）。布局视图只画出短按标签 |
| 左摇杆 — Mission Control (Control+Up) +3 | 上是 Control+Up。「+3」是另外三个方向：下是 Control+Down（Application Windows），左是 Control+Left（Space Left），右是 Control+Right（Space Right） |
| 方向键的上 / 下 / 左，以及被截成 “Right: Space Right (Co…” 的那一行 | 与左摇杆同一组四个快捷键。截断的那一行是 Space Right（Control+Right） |
| Y — Tab | Y 发送 Tab |
| B — Delete (Backspace), repeats while held | B 发送 Delete（Backspace）。`keyRepeat` 已打开，按住时跟随系统的按键重复延迟和间隔 |
| X — “Open Codex (ChatGPT), wait, then Command+S…” | X 打开 `/Applications/ChatGPT.app`，等待 400 ms，再发送 Command+Shift+D |
| A — “Open Grok Bot, wait, then Command+D (Dict…” | A 打开 `/Applications/Grok Bot.app`，等待 400 ms，再发送 Command+D |
| 右摇杆 — Scroll Up (Page Up) +1 | 上是 Page Up。「+1」是 Page Down。左右没有绑定 |
| Capture、Home | 在这个视图的底部画出来，没有动作。未绑定 |

截图页脚是 InputConfig 的说明：macOS 不会报告 SL 和 SR；Joy-Con 的体感只在 macOS 报告它时才会被读到。这个预设没有绑定 SL、SR 或体感。

摇杆按下（L3 / R3）未绑定。截图里也没有给它们动作标签。

## 准键位

20 条绑定。`buttonFamily` 为 `nintendo`。预设钉在合体手柄上（`controllerModel` 为 `joycon-pair`，自定义名称 `Joy-Con (L/R)`）。

| 控件 | 发送 |
| --- | --- |
| 左摇杆上、方向键上 | Control+Up — Mission Control |
| 左摇杆下、方向键下 | Control+Down — Application Windows |
| 左摇杆左、方向键左 | Control+Left — Space Left |
| 左摇杆右、方向键右 | Control+Right — Space Right |
| 右摇杆上 | Page Up |
| 右摇杆下 | Page Down |
| 右摇杆左、右摇杆右 | 未绑定 |
| L | Option+Up — Prev Session |
| R | Option+Down — Next Session |
| ZL | Left Arrow — Cursor Left。按键重复已打开 |
| ZR | Right Arrow — Cursor Right。按键重复已打开 |
| Y | Tab |
| B | Delete（Backspace）。按键重复已打开 |
| A | 打开 `/Applications/Grok Bot.app`，等待 400 ms，再发送 Command+D（Grok Bot Dictate） |
| X | 打开 `/Applications/ChatGPT.app`，等待 400 ms，再发送 Command+Shift+D（Codex Dictate） |
| Plus，短按 | Enter（Return）。在松开时发出 |
| Plus，按住 3 秒 | Command+Enter — Codex Steer。两个键同时发出，不是宏。只按住 Plus |
| Minus | Escape |
| Capture、Home、L3、R3 | 未绑定 |

A 以前是点按 / 长按。冻结后的预设改成了上面的「打开应用」宏。保持这样，不要改回去。

这套布局没有 Command+Tab。方案 1 里，Command+Tab 留在翰林阅 Free3 上。

### A 和 X 实际做的事

两条都是宏（`macroSteps`），不是一条快捷键。

- **A。** 打开 `/Applications/Grok Bot.app`（`systemActionKind` 为 `opa`），400 ms 后再点一次带 Left Command 的 D。每一步按住 50 ms。
- **X。** 打开 `/Applications/ChatGPT.app`，400 ms 后再点一次带 Left Command 和 Left Shift 的 D。每一步按住 50 ms。X 不发送 Enter。

### Plus 实际做的事

Plus 是一行（按钮序号 9，分组 Menu buttons），不是第二条绑定，也不是宏。

- **短按。** `outputs` 是 Return（HID usage id 40）。这一行有长按动作，所以短于长按时间的那一下，InputConfig 在松开时才发 Return。官方长按说明：<https://inputconfig.com/help/hold-and-double-tap>。
- **长按。** `holdThresholdMs` 是 3000。`holdOutputs` 是两个键同时发出：Left Command（227）和 Return（40）。这就是 Command+Enter。Codex 按下面的改键把这个和弦当作 Steer（`composer.steer`）。长按动作不能是宏，所以 Command+Enter 是这两条按键输出，不是一份 `macroSteps`。官方长按范围是 50–5000 ms。
- **Minus。** Minus 仍是 Escape。官方停用仍是同时按住 Minus 和 Plus 3 秒，即使 Minus 已经改绑也有效。按住 Plus 做 Steer 时不要同时按住 Minus，否则预设可能被停用。

ZL 和 ZR 是数字扳机。InputConfig 也会把它们报成轴 4 和轴 5，各是扳机的 0 或 1 副本。实时预设把它们绑成按钮，而不是那两条轴：按钮序号 6（ZL）和按钮序号 7（ZR），分组是 `Triggers`。两条都打开了 `keyRepeat`，和 B（Delete）同一个标志。

导出文件里的摇杆轴：左摇杆 X 是轴 0，左摇杆 Y 是轴 1，右摇杆 Y 是轴 3。方向 `-` 是上或左，`+` 是下或右。六条摇杆轴绑定的死区都是 0.55。`sensitivityMultiplier` 仍是 1。死区在 0.3 时，轻触就会切换 Space 或滚动。实时预设曾经用 0.45，仍然偏灵敏，所以在 2026-12-01 把死区提到 0.55。如果摇杆还是太灵，可以再调高。方向键是 hat，不是轴，没有改：它们没有死区。右摇杆 X（轴 2）没有绑定。这些动作旁边存的 USB HID usage id 列在文末，用来对照 JSON。

## 紧急停止

同时按住 Minus 和 Plus 3 秒，或在菜单栏 InputConfig 图标里选 Deactivate。即使 Minus 和 Plus 已经绑成别的键，这个三秒长按仍然有效。

Plus 的 Steer 长按也是这三秒。只按住 Plus。如果同时按住 Minus，预设可能会被停用。

## 注意项

这些是有意记下来的。不要为了「修掉」它们去改这份冻结预设。

1. 如果 Grok Bot 是因为上半部分被点过而失焦，按 A 不一定能把它带回前台。
2. Codex（ChatGPT.app）在前台时按 A，会先切到 Grok Bot，再开始 Grok Bot 听写。这是有意的。Codex 听写用 X。映射保持原样。
3. 即使 Grok Bot 已经在前台，A 仍会等大约 0.4 秒，因为宏总是先打开应用再等待。X 同样要等。
4. InputConfig 合成的按键事件，Karabiner 可能看不到。因此只在 Grok Bot（`com.anysphere.sand`）前台时把 Command+Shift+D 改成 Command+D 的那条 Karabiner 规则，不会作用在 Joy-Con 上。所以 A 直接发 Command+D，X 直接发 Command+Shift+D。
5. 右摇杆的 Page Up 和 Page Down 需要窗口已获得焦点。Minus 发送的是 Escape，不要拿来失焦。A 和 X 的听写不需要先让输入框获得焦点。窗口焦点和输入框焦点是两层。共用的说明和办法在[已知限制](../../README.zh.md#known-limitations)。

## 和另外两套的差别

文档里是三套方案。本页是方案 2。完整对照表在[根目录 README](../../README.zh.md#three-setups)。怎么选，见[先选一套](../../README.zh.md#pick-a-setup)。

Touch Portal 的 Main 页和这份预设都有 Mission Control、Application Windows、Space Left、Space Right，以及 Scroll Up / Down。Edit 页和这份预设都有会话切换、Delete、Escape、Enter 和 Dictate。Tab 在手机的 Main 页上，在 Joy-Con 上是 Y。Joy-Con 的 Plus 还可以按住 3 秒，发送 Command+Enter（Codex Steer）。手机上的 Enter，以及 Free3 的 Enter，仍是 Return。

Joy-Con 有、手机没有的：Delete 按住会重复；A 和 X 会打开 Grok Bot 或 Codex，等 400 ms，再发听写快捷键；ZL 和 ZR 发 Cursor Left 和 Cursor Right（Left Arrow 和 Right Arrow），按住也会重复。手机上的 Grok Dictate 和 Codex Dictate 只发快捷键。方案 1 和方案 3 没有 Cursor Left，也没有 Cursor Right。

本仓库只用官方免费档的 Touch Portal。iPhone 上的页面没有光标左和光标右。再加一页或把网格加大，需要 Touch Portal Pro。Pro 不是这里的方案，也没有购买。没有 Stream Deck 方案。

Joy-Con 没有 Command+Tab。它只留在方案 1 的 Free3 上。只有 iPhone 的方案（方案 3）也没有 Command+Tab，用 Mission Control。

方案 2 是更完整的一套。ZL 和 ZR 发送光标左、光标右，按住会重复。A 和 X 可以把目标应用调到前台。它不需要 iPhone 和 Mac 在同一个 Wi-Fi。

## 官方默认与当前改键

两列分别是应用的默认快捷键，和本仓库发送的。Touch Portal 页面和 Karabiner 规则都没有因这份 Joy-Con 预设而改动。Codex 示例现在还绑定了 Steer，并解除了后台发送，这是 Plus 长按要用的。同一张表在[根目录 README](../../README.zh.md#official-defaults)。

| | 应用的默认快捷键 | 本仓库发送的 |
| --- | --- | --- |
| Grok Bot Dictate | Command+D。应用内不能改。 | Command+D。Joy-Con 的 A 会打开 Grok Bot，等 400 ms，再发送。iPhone 上的按钮只发 Command+D。 |
| Grok Bot Focus prompt | Command+I | 不发送。见[已知限制](../../README.zh.md#known-limitations)。 |
| Grok Bot 上一个 / 下一个会话 | Option+Up / Option+Down | 同一组快捷键。Touch Portal 的 Prev/Next Session 和 Joy-Con 的 L/R 发的就是这组键。 |
| Codex Dictate | Command+Shift+D | Command+Shift+D。Joy-Con 的 X 会打开 ChatGPT.app，等 400 ms，再发送。iPhone 上的按钮只发这个快捷键。Grok Bot（`com.anysphere.sand`）在前台时，Karabiner 会把键盘或 Touch Portal 的 Command+Shift+D 改成 Command+D。它不改写 Joy-Con 的按键。 |
| Codex 上一个会话（`previousThread`） | 本仓库没有核实官方默认。 | Option+Up。按 [`../codex/README.zh.md`](../codex/README.zh.md#install-this-remap) 把这条命令设成 `Alt+Up` 之后，Edit 页和 Joy-Con 的 L 发 Option+Up。 |
| Codex 下一个会话（`nextThread`） | 本仓库没有核实官方默认。 | Option+Down。同一步骤把这条命令设成 `Alt+Down` 之后，Edit 页和 Joy-Con 的 R 发 Option+Down。 |
| Codex Steer（`composer.steer`） | 没有出厂快捷键。 | Command+Enter。同一步骤把 `composer.steer` 设成 `CmdOrCtrl+Enter` 之后，Joy-Con 的 Plus 按住 3 秒就发这个和弦。Plus 短按仍是 Return，并且在松开时发出。 |
| Codex 后台发送（`composer.submitInBackground`） | Command+Enter（`CmdOrCtrl+Enter`）。 | 解除绑定（`null`）。出厂快捷键正是 Command+Enter，所以以前按住 Plus 会有反应，但并不是 Steer：它把消息发到了后台。 |
| Karabiner 17.0.0 | 两个应用都不自带这条规则。 | 仅当 Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 改写成 Command+D。这覆盖键盘，以及 Edit 页的 Codex Dictate 按钮。它不覆盖 Joy-Con。 |

写在 Codex 文件里的记号是 `Alt` 而不是 `Option`，是 `Up` / `Down` 而不是 `ArrowUp` / `ArrowDown`。Steer 写成 `CmdOrCtrl+Enter`。三套方案共用 [`../codex/README.zh.md`](../codex/README.zh.md#install-this-remap)。不要用本仓库里的副本替换用户自己的 `~/.codex/keybindings.json`。如果那个文件里已经有 `focusMainChat` 为 `Alt+L`，这一条也不能可靠地让 Codex 输入框获得焦点。见[已知限制](../../README.zh.md#known-limitations)。改完键位文件后要重启 ChatGPT / Codex。不要为了试 Steer，往正在进行的对话或一条打开的审批里注入按键。

免费版 Touch Portal 不能可靠地按前台应用，让同一个按钮发两套不同的快捷键。所以先把 Codex 改成和 Grok Bot 一样，Prev Session / Next Session 只发这一对。改完键位文件后要重启 ChatGPT / Codex。

## 示意图

下面这张图写出 Plus 的短按和 3 秒长按、0.55 的摇杆死区，以及截图里被截断的标签，包括 ZR 的 “repeats while held”。上面的截图是应用内布局。在这个布局上，Capture 在左侧方向键的下方，Home 在右侧摇杆的下方。截图把这两个未绑定的键画在画面底部。截图里的手柄画面是 InputConfig 自己的界面（第三方）。

![带完整动作名称的 Joy-Con 示意图](joy-con-macropad-diagram.svg)

## 与导出文件对照

下面的按钮序号和 HID usage id 是 [`joy-con-macropad.json`](joy-con-macropad.json) 里存的值。动作名称来自预设自己的 note。

| 按钮序号 | 控件 |
| --- | --- |
| 0 | B |
| 1 | A |
| 2 | Y |
| 3 | X |
| 4 | L |
| 5 | R |
| 6 | ZL（Cursor Left，Left Arrow，按键重复） |
| 7 | ZR（Cursor Right，Right Arrow，按键重复） |
| 8 | Minus |
| 9 | Plus（短按在松开时发 Return；按住 3 秒是 Command 227 + Enter 40） |

| HID usage id | 本预设中的键 |
| --- | --- |
| 224 | Left Control |
| 225 | Left Shift |
| 226 | Left Option |
| 227 | Left Command |
| 82 | Up |
| 81 | Down |
| 80 | Left |
| 79 | Right |
| 75 | Page Up |
| 78 | Page Down |
| 43 | Tab |
| 40 | Return |
| 42 | Delete / Backspace |
| 41 | Escape |
| 7 | D |
