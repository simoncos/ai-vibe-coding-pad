**English:** [KEYMAP.md](KEYMAP.md)

# Joy-Con 宏键盘键位

冻结预设。它与作者 Mac 上截至 2026-11-29（Asia/Shanghai）的实时 Joy-Con 映射一致。合体的 Joy-Con (L/R) 按 Switch 的方式双手握，不要横过来。

下面的表是准的。InputConfig 截图是这份预设当前的应用内布局。ZL 是 Cursor Left，ZR 是 Cursor Right。在这个窗口大小下，InputConfig 的布局视图会截断一些标签：ZR 的 “repeats while held”、Codex 的 Command+Shift+D，以及 Space Right 的 Control+Right。文末的示意图把这些被截断的措辞补全。

还原步骤见 [README.zh.md](README.zh.md)。它和 Free3 + iPhone 的差别见[根目录 README](../../README.zh.md) 里的对照表。

## 应用内布局

![InputConfig 里 Joy-Con Macropad 预设的布局](joy-con-macropad-layout.png)

这张截图是当前映射。ZL 是 Cursor Left（Left Arrow），“repeats while held” 在画面上是完整的。ZR 是 Cursor Right（Right Arrow）；屏幕上的那一行被截在 “repeats while h…”。L 是 Prev Session（Option+Up）。R 是 Next Session（Option+Down）。界面把标签截断的地方，以下面的书面键位为准。

截图上能看到的内容，包括被界面截断的标签：

| 屏幕上的标签 | 完整映射 |
| --- | --- |
| ZL — Cursor Left (Left Arrow), repeats while held | ZL 发送 Left Arrow。按键重复已打开。这个标签在画面上是完整的 |
| ZR — “Cursor Right (Right Arrow), repeats while h…” | ZR 发送 Right Arrow。按键重复已打开。被截掉的是 “repeats while held” |
| L — Prev Session (Option+Up) | L 发送 Option+Up |
| R — Next Session (Option+Down) | R 发送 Option+Down |
| − — Escape | Minus 发送 Escape |
| + — Enter (Return) | Plus 发送 Return |
| 左摇杆 — Mission Control (Control+Up) +3 | 上是 Control+Up。「+3」是另外三个方向：下是 Control+Down（Application Windows），左是 Control+Left（Space Left），右是 Control+Right（Space Right） |
| 方向键的上 / 下 / 左，以及被截成 “Right: Space Right (Co…” 的那一行 | 与左摇杆同一组四个和弦。截断的那一行是 Space Right（Control+Right） |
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
| Plus | Enter（Return） |
| Minus | Escape |
| Capture、Home、L3、R3 | 未绑定 |

A 以前是点按 / 长按。冻结后的预设改成了上面的「打开应用」宏。保持这样，不要改回去。

这套布局没有 Command+Tab。方案 1 里，Command+Tab 留在翰林阅 Free3 上。

### A 和 X 实际做的事

两条都是宏（`macroSteps`），不是一个按键和弦。

- **A。** 打开 `/Applications/Grok Bot.app`（`systemActionKind` 为 `opa`），400 ms 后再点一次带 Left Command 的 D。每一步按住 50 ms。
- **X。** 打开 `/Applications/ChatGPT.app`，400 ms 后再点一次带 Left Command 和 Left Shift 的 D。每一步按住 50 ms。

ZL 和 ZR 是数字扳机。InputConfig 也会把它们报成轴 4 和轴 5，各是扳机的 0 或 1 副本。实时预设把它们绑成按钮，而不是那两条轴：按钮序号 6（ZL）和按钮序号 7（ZR），分组是 `Triggers`。两条都打开了 `keyRepeat`，和 B（Delete）同一个标志。

导出文件里的摇杆轴：左摇杆 X 是轴 0，左摇杆 Y 是轴 1，右摇杆 Y 是轴 3。方向 `-` 是上或左，`+` 是下或右。六条摇杆轴绑定的死区都是 0.45。`sensitivityMultiplier` 仍是 1。死区在 0.3 时，轻触就会切换 Space 或滚动，所以实时预设用 0.45。方向键是 hat，不是轴，没有改：它们没有死区。右摇杆 X（轴 2）没有绑定。这些动作旁边存的 USB HID usage id 列在文末，用来对照 JSON。

## 紧急停止

按住 Minus 和 Plus 3 秒，或在菜单栏 InputConfig 图标里选 Deactivate。即使 Minus 和 Plus 已经绑成别的键，这个三秒长按仍然有效。

## 注意项

这些是有意记下来的。不要为了「修掉」它们去改这份冻结预设。

1. 如果 Grok Bot 是因为上半部分被点过而失焦，按 A 不一定能把它带回前台。
2. Codex（ChatGPT.app）在前台时按 A，会先切到 Grok Bot，再开始 Grok Bot 听写。这是有意的。Codex 听写用 X。映射保持原样。
3. 即使 Grok Bot 已经在前台，A 仍会等大约 0.4 秒，因为宏总是先打开应用再等待。X 同样要等。
4. InputConfig 合成的按键事件，Karabiner 可能看不到。因此只在 Grok Bot（`com.anysphere.sand`）前台时把 Command+Shift+D 改成 Command+D 的那条 Karabiner 规则，不会作用在 Joy-Con 上。所以 A 直接发 Command+D，X 直接发 Command+Shift+D。
5. 输入焦点的问题仍未解决，而且有两层。没有既安全又自动的失焦，这份预设也不加 Focus 或 Blur 按钮。还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down，也就是右摇杆的 Page Up / Page Down）其实是不行的。窗口已经有焦点时，这些键在聊天输入框没有焦点时更好用。当前的办法两层都管用：退出全屏，点标题栏中间（避开红绿灯）。这一下让窗口得到焦点，又不把焦点放进输入框。Escape（Minus）和 Shift+Esc 不安全，或做的是别的事：Escape 会关掉 Grok Bot 的菜单，也可能拒绝一条 Codex 审批；Shift+Esc 在 ChatGPT 是 Focus Input，在 Codex 是 Clear all unread indicators。Command+I 只是 Grok Bot 的 Focus prompt，这个手柄上没有。Codex 的 `focusMainChat` 不可靠。A 和 X 的听写不需要先让输入框获得焦点。

## 和另外两套的差别

文档里是三套方案。本页是方案 2。完整对照表在[根目录 README](../../README.zh.md)。

Touch Portal 的 Main 页和这份预设都有 Mission Control、Application Windows、Space Left、Space Right，以及 Scroll Up / Down。Edit 页和这份预设都有会话切换、Delete、Escape、Enter 和 Dictate。Tab 在手机的 Main 页上，在 Joy-Con 上是 Y。

Joy-Con 有、手机没有的：Delete 按住会重复；A 和 X 会打开 Grok Bot 或 Codex，等 400 ms，再发听写和弦；ZL 和 ZR 发 Cursor Left 和 Cursor Right（Left Arrow 和 Right Arrow），按住也会重复。手机上的 Grok Dictate 和 Codex Dictate 只发和弦。方案 1 和方案 3 没有 Cursor Left，也没有 Cursor Right。

官方免费 Touch Portal 已经是两页竖屏 4×2，也就是免费档允许的那一页额外页面。要在 iPhone 上加上这两个键，就得再加一页或把网格加大，这需要付费购买 Touch Portal Pro。付费买 Pro 也是一条可行的路。这次没有走。Pro 不是当前的方案，也没有购买。Stream Deck 同样考虑过，没有购买。

Joy-Con 没有 Command+Tab。它只留在方案 1 的 Free3 上。纯 iPhone（方案 3）也没有 Command+Tab，改用 Mission Control。

截至 2026-11-29，Joy-Con 是 Joy-Con 和 Free3 + iPhone 这两套里当时更好的一套。纯 iPhone 的两页也写在文档里。三套都保留。

## 官方默认与当前改键

「官方」指应用自己的快捷键。「当前」指本仓库这套配置改完之后的结果。Touch Portal 页面和 Karabiner 规则都没有因 Joy-Con 而改动。`configs/codex/keybindings.json` 也没有因这项工作而改动。

| | 官方默认 | 本仓库里的当前值 |
| --- | --- | --- |
| Grok Bot Dictate | Command+D。应用内不能改。 | 仍是 Command+D。Joy-Con 的 A 会打开 Grok Bot 并发送 Command+D。 |
| Grok Bot Focus prompt | Command+I | 仍是 Command+I。三套方案都没有把这个键放到面板上。 |
| Grok Bot 上一个 / 下一个会话 | Option+Up / Option+Down | 未改。Touch Portal 的 Prev/Next Session 和 Joy-Con 的 L/R 发的就是这组键。 |
| Codex Dictate | Command+Shift+D | 仍是 Command+Shift+D。Edit 页只发这个和弦，不打开应用。Joy-Con 的 X 会先打开 ChatGPT.app 再发送。 |
| Codex 上一个会话（`previousThread`） | 不在 `configs/codex/keybindings.json` 里。该文件对这条命令只存了 `Alt+Up`。本项目更早的一版 Touch Portal 页面发过 Command+Option+Left，那是上一页的例子。`configs/codex/README.md` 的旧稿还写过 Command+Option+[，那是草稿里的例子，不是应用的官方默认，任何配置文件里都没有它。 | `Alt+Up`。Edit 页和 Joy-Con 的 L 发 Option+Up。 |
| Codex 下一个会话（`nextThread`） | 不在 `configs/codex/keybindings.json` 里。同一版更早的页面发过 Command+Option+Right（上一页的例子）。 | `Alt+Down`。Edit 页和 Joy-Con 的 R 发 Option+Down。 |
| Karabiner 17.0.0 | 两个应用都不自带这条规则。 | 未改。仅当 Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 改写成 Command+D。这覆盖键盘和 Edit 页的 Codex Dictate，不覆盖 Joy-Con。 |
| Touch Portal 页面 | 不是应用自带的默认键。 | 免费两页 4×2：桌面页 Main 和 Edit。 |

`configs/codex/keybindings.json` 对这两条命令只记录 `Alt+Up` 和 `Alt+Down`。Command+Option+Left / Right 是上一页的例子。Command+Option+[ 是 `configs/codex/README.md` 旧稿里的例子，不是应用的官方默认。旧文里的 `Command+Alt+Left` 只是在说明键名写法（用 `Alt` 不用 `Option`），不是文件里存着的绑定。文件用 `Up` / `Down`，不用 `ArrowUp` / `ArrowDown`。三套方案都按 [`../codex/README.zh.md`](../codex/README.zh.md#install-this-remap) 安装这次改键。不要用仓库里的文件替换用户自己的键位文件。改完之后必须重启 ChatGPT / Codex。

`focusMainChat` 在键位文件里仍是 `Alt+L`。它不能可靠地聚焦 Codex 的输入框。那只是输入框这一层。还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down）其实是不行的。听写不需要先让输入框获得焦点。Command+I 只是 Grok Bot 的 Focus prompt，面板上没有这个键。输入焦点的问题仍未解决：没有既安全又自动的失焦。不要加 Focus 或 Blur 按钮。

## 示意图

下面这张图把截图里被截断的标签补全，包括 ZR 的 “repeats while held”。上面的截图是当前的应用内布局。在这个布局上，Capture 在左侧方向键的下方，Home 在右侧摇杆的下方。截图把这两个未绑定的键画在画面底部。截图里的手柄画面是 InputConfig 自己的界面（第三方）。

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
| 9 | Plus |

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
