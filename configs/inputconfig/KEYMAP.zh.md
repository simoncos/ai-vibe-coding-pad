**英文版：** [KEYMAP.md](KEYMAP.md)

# Joy-Con 宏键盘键位

冻结预设。它与作者 Mac 上截至 2026-12-03 约 08:11（Asia/Shanghai）的实时 Joy-Con 映射一致。合体的 Joy-Con (L/R) 按 Switch 的方式双手握，不要横过来。

下面的表是准的。示意图写出完整标签，包括 A 的短按、A 的 450 ms 长按、X 的短按 Command+R、Plus 的短按、3 秒的 Command+Enter 长按，以及 0.55 的摇杆死区。InputConfig 的布局视图会截断过长的标签，并且只显示一行的短按标签。Plus 在那里显示为 Enter (Return)。A 的 450 ms 长按和 Plus 的 3 秒长按是同一行上的额外动作，所以那个视图不会把它们画成第二个控件。这个目录没有这份导出的应用内截图。

还原步骤见 [README.zh.md](README.zh.md)。它和 Free3 + iPhone 的差别见[根目录 README](../../README.zh.md#three-setups) 里的对照表。

## 示意图

下面这张图是为本仓库画的，不是 InputConfig 的截图。在这个布局上，Capture 在左侧方向键的下方，Home 在右侧摇杆的下方。灰色表示未绑定。X 不是灰色：它发送 Command+R（Refresh）。书面键位才是准的。

![带完整动作名称的 Joy-Con 示意图](joy-con-macropad-diagram.svg)

A 是一个听写键。短按向已经在前台的应用发送 Command+D（Grok Bot Dictate）。按住 A 450 ms 发送 Command+Shift+D（Codex Dictate）。450 ms 是 InputConfig 常用的长按窗口，和内置的 Modifier Holds 预设相同。它不是 Plus 的 3 秒 Steer 长按。X 短按只发 Command+R（Refresh），没有长按。这是 macOS 的刷新和弦：Left Command + R。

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
| A，短按 | Command+D — Grok Bot Dictate。在松开时发出。和弦发给前台应用 |
| A，按住 450 ms | Command+Shift+D — Codex Dictate。这是 InputConfig 常用的长按窗口，不是 Plus 的长按 |
| X | Command+R — Refresh。只短按。Left Command + R。没有长按 |
| Plus，短按 | Enter（Return）。在松开时发出 |
| Plus，按住 3 秒 | Command+Enter — Codex Steer。两个键同时发出，不是宏。只按住 Plus |
| Minus | Escape |
| Capture、Home、L3、R3 | 未绑定 |

这套布局没有 Command+Tab。方案 1 里，Command+Tab 留在翰林阅 Free3 上。

### A 实际做的事

A 是一行（按钮序号 1，分组 Buttons），不是宏，也不是第二条绑定。

- **短按。** `outputs` 是两个键同时发出：Left Command（227）和 D（7）。这就是 Command+D，Grok Bot Dictate。这一行有长按动作，所以短于长按时间的那一下，InputConfig 在松开时才发这个和弦。和弦发给已经在前台的应用。官方长按说明：<https://inputconfig.com/help/hold-and-double-tap>。
- **长按。** `holdThresholdMs` 是 450。`holdOutputs` 是三个键同时发出：Left Command（227）、Left Shift（225）和 D（7）。这就是 Command+Shift+D，Codex Dictate。450 ms 是 InputConfig 常用的长按窗口，和内置的 Modifier Holds 预设相同。它不是 Plus 的 3 秒 Steer 长按。长按动作不能是宏，所以两个和弦都是按键输出，不是一份 `macroSteps`。官方长按范围是 50–5000 ms。

### X 实际做的事

X 是一行（按钮序号 3，分组 Buttons）。它只有短按。没有 `holdThresholdMs`，也没有 `holdOutputs`。

- **短按。** `outputs` 是两个键同时发出：Left Command（227）和 R（21）。这就是 Command+R，macOS 的刷新和弦。预设的 note 把它叫做 Refresh。这一行没有长按，所以它不是 A 和 Plus 那种在松开时才发出的短按。
- 它不是听写键。A 仍是唯一的听写键。

InputConfig 没有按「当前前台应用」拆开的单条绑定条件。同一颗实体键始终发出同一个和弦。别的应用要跟上这只手柄，靠的是那个应用自己的快捷键。这份预设没有为 WorkBuddy 或 ZCode 另做一份映射。

Karabiner 看不到这些事件。这是 2026-12-02 实测的。A 上如果只发一个 Command+Shift+D，Grok Bot 在前台时它仍是 Command+Shift+D，因为 Karabiner 收不到 Joy-Con 事件。短按和 450 ms 长按，是让一颗实体键发出两个听写和弦的办法。Grok Bot（`com.anysphere.sand`）在前台时，Karabiner 仍会把键盘或 Touch Portal 的 Command+Shift+D 改成 Command+D。

### Plus 实际做的事

Plus 是一行（按钮序号 9，分组 Menu buttons），不是第二条绑定，也不是宏。

- **短按。** `outputs` 是 Return（HID usage id 40）。这一行有长按动作，所以短于长按时间的那一下，InputConfig 在松开时才发 Return。官方长按说明：<https://inputconfig.com/help/hold-and-double-tap>。
- **长按。** `holdThresholdMs` 是 3000。`holdOutputs` 是两个键同时发出：Left Command（227）和 Return（40）。这就是 Command+Enter。Codex 按下面的改键把这个和弦当作 Steer（`composer.steer`）。长按动作不能是宏，所以 Command+Enter 是这两条按键输出，不是一份 `macroSteps`。官方长按范围是 50–5000 ms。
- **Minus。** Minus 仍是 Escape。官方停用仍是同时按住 Minus 和 Plus 3 秒，即使 Minus 已经改绑也有效。按住 Plus 做 Steer 时不要同时按住 Minus，否则预设可能被停用。

ZL 和 ZR 是数字扳机。InputConfig 也会把它们报成轴 4 和轴 5，各是扳机的 0 或 1 副本。实时预设把它们绑成按钮，而不是那两条轴：按钮序号 6（ZL）和按钮序号 7（ZR），分组是 `Triggers`。两条都打开了 `keyRepeat`，和 B（Delete）同一个标志。

导出文件里的摇杆轴：左摇杆 X 是轴 0，左摇杆 Y 是轴 1，右摇杆 Y 是轴 3。方向 `-` 是上或左，`+` 是下或右。六条摇杆轴绑定的死区都是 0.55。`sensitivityMultiplier` 仍是 1。死区在 0.3 时，轻触就会切换 Space 或滚动。实时预设曾经用 0.45，仍然偏灵敏，所以在 2026-12-01 把死区提到 0.55。如果摇杆还是太灵，可以再调高。方向键是 hat，不是轴，没有改：它们没有死区。右摇杆 X（轴 2）没有绑定。这些动作旁边存的 USB HID usage id 列在文末，用来对照 JSON。

## 紧急停止

同时按住 Minus 和 Plus 3 秒，或在菜单栏 InputConfig 图标里选 Deactivate。即使 Minus 和 Plus 已经绑成别的键，这个三秒长按仍然有效。

Plus 的 Steer 长按也是这三秒。只按住 Plus。如果同时按住 Minus，预设可能会被停用。A 的听写长按是 450 ms。它不是这个三秒和弦，也不用 Minus。

## 注意项

这些是有意记下来的。不要为了「修掉」它们去改这份冻结预设。

1. A 把和弦发给已经在前台的应用。先自己把 Grok Bot 或 Codex 调到前台，再按 A。
2. A 的长按是 450 ms。Plus 的 Steer 长按是 3 秒，而且只按住 Plus。同时按住 Minus 时预设可能被停用，因为官方停用仍是同时按住 Minus 和 Plus 3 秒。
3. Karabiner 看不到 InputConfig 的 Joy-Con 事件（2026-12-02 实测）。Grok Bot（`com.anysphere.sand`）在前台时，Karabiner 仍会把键盘或 Touch Portal 的 Command+Shift+D 改成 Command+D。它不改写 Joy-Con 的 A。因此 A 的短按是 Command+D，A 的长按是 Command+Shift+D。
4. InputConfig 没有按前台应用拆开的单条绑定，所以同一颗实体键始终发出同一个和弦。WorkBuddy 和 ZCode 靠下面[官方默认与当前改键](#official-defaults)里的应用内设置来用这些和弦。手柄没有为它们改过。WorkBuddy 在焦点位于输入框、搜索框或一层遮罩上时，会忽略上一个任务 / 下一个任务。先点侧栏里的一条任务，并且 WorkBuddy 窗口已经在前台。Grok Bot 和 Codex 没有发现同样会在输入框有焦点时忽略会话切换。对这两个应用，更熟悉的焦点限制是窗口不在前台，以及输入框有焦点时的 Page Up / Page Down。
5. 右摇杆的 Page Up 和 Page Down 需要窗口已获得焦点。Minus 发送的是 Escape，不要拿来失焦。A 的听写不需要先让输入框获得焦点。窗口焦点和输入框焦点是两层。共用的说明和办法在[已知限制](../../README.zh.md#known-limitations)。

## 和另外两套的差别

文档里是三套方案。本页是方案 2。完整对照表在[根目录 README](../../README.zh.md#three-setups)。怎么选，见[先选一套](../../README.zh.md#pick-a-setup)。

Touch Portal 的 Main 页和这份预设都有 Mission Control、Application Windows、Space Left、Space Right，以及 Scroll Up / Down。Edit 页和这份预设都有会话切换、Delete、Escape、Enter 和 Dictate。Tab 在手机的 Main 页上，在 Joy-Con 上是 Y。Joy-Con 的 Dictate 是一颗键 A：短按是 Command+D，按住 450 ms 是 Command+Shift+D。手机上仍是两个按钮，每个按钮只发自己的快捷键。Joy-Con 的 Plus 还可以按住 3 秒，发送 Command+Enter（Codex Steer）。手机上的 Enter，以及 Free3 的 Enter，仍是 Return。

Joy-Con 有、手机没有的：Delete 按住会重复；A 是一个听写键，带短按和 450 ms 长按；ZL 和 ZR 发 Cursor Left 和 Cursor Right（Left Arrow 和 Right Arrow），按住也会重复。X 短按发送 Command+R（Refresh），没有长按。手机页面不发 Refresh。手机上的 Grok Dictate 和 Codex Dictate 只发快捷键。方案 1 和方案 3 没有 Cursor Left，也没有 Cursor Right。

本仓库只用官方免费档的 Touch Portal。iPhone 上的页面没有光标左和光标右。再加一页或把网格加大，需要 Touch Portal Pro。Pro 不是这里的方案，也没有购买。没有 Stream Deck 方案。

Joy-Con 没有 Command+Tab。它只留在方案 1 的 Free3 上。只有 iPhone 的方案（方案 3）也没有 Command+Tab，用 Mission Control。

方案 2 是更完整的一套。ZL 和 ZR 发送光标左、光标右，按住会重复。A 是一个听写键，把和弦发给已经在前台的应用。它不需要 iPhone 和 Mac 在同一个 Wi-Fi。

<a id="official-defaults"></a>

## 官方默认与当前改键

同样的两组在[根目录 README](../../README.zh.md#official-defaults)。本页再写一遍，避免 Joy-Con 预设变成另一份不一样的清单。**应用内设置**在 Grok Bot、Codex、WorkBuddy 或 ZCode 里面。**其它工具里的设置**是这份 InputConfig 预设、Karabiner-Elements、Touch Portal 和 Free3。这份 Joy-Con 预设没有为 WorkBuddy 或 ZCode 改过。Touch Portal 页面和 Karabiner 规则也没有因它而改动。Codex 示例绑定了 Steer，并解除了后台发送，这是 Plus 长按要用的。

### 一眼看完

| 位置 | 属于 | 要改什么 |
| --- | --- | --- |
| Grok Bot | 应用内设置 | 不用改。听写仍是 Command+D。上一个 / 下一个会话仍是 Option+Up / Option+Down。 |
| Codex | 应用内设置 | `~/.codex/keybindings.json`：`previousThread` 为 `Alt+Up`，`nextThread` 为 `Alt+Down`，`composer.steer` 为 `CmdOrCtrl+Enter`，`composer.submitInBackground` 为 `null`。听写仍是 Command+Shift+D。 |
| WorkBuddy | 应用内设置 | 设置 → 快捷键。取消「按住左 Option」的语音。上一个 / 下一个任务改成 Option+Up / Option+Down。锁定的 Command+D、发送 Enter、停止 Escape 保持不动。 |
| ZCode | 应用内设置 | Settings → Keyboard Shortcuts。语音保留 Command+Shift+D，并加上 Command+D。上一个 / 下一个任务改成 Option+Up / Option+Down。发送仍是 Enter。Command+Enter 保持未绑定。 |
| InputConfig 1.11 | 其它工具 | 本页的 Joy-Con 预设。没有为 WorkBuddy 或 ZCode 改过。 |
| Karabiner-Elements 17 | 其它工具 | 一条规则：Grok Bot 在前台时，键盘和 Touch Portal 上的 Command+Shift+D 变成 Command+D。 |
| Touch Portal | 其它工具 | 本仓库里的免费页面（方案 1 和方案 3）。 |
| Free3 | 其它工具 | 不用改。本仓库不改它的键。 |

### 应用内设置

这些是每个应用自己的快捷键设置。手柄发出的和弦不变。应用要么本来就对得上，要么在这里改成对得上。

#### Grok Bot

应用内不用改。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 听写 | Command+D。应用内不能改。 | 不改。Joy-Con 的 A 短按向已经在前台的应用发 Command+D。iPhone 上的 Grok Dictate 只发 Command+D。 |
| 上一个 / 下一个会话 | Option+Up / Option+Down | 不改。手柄发的就是这一对。Touch Portal 的 Prev/Next Session 和 Joy-Con 的 L/R 发的就是这组键。 |
| Focus prompt | Command+I | 不发送。见[已知限制](../../README.zh.md#known-limitations)。 |

#### Codex

应用内设置，写在 `~/.codex/keybindings.json`。步骤在 [`../codex/README.zh.md`](../codex/README.zh.md#install-this-remap)。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 听写 | Command+Shift+D | 应用内不改。Joy-Con 的 A 按住 450 ms 发送它。X 短按发送 Command+R（Refresh），没有长按。iPhone 上的按钮只发 Command+Shift+D。Grok Bot 在前台时，下面「其它工具里的设置」中的 Karabiner 那一行会改写键盘或 Touch Portal 的 Command+Shift+D。 |
| 上一个会话（`previousThread`） | 本仓库没有核实官方默认。 | `Alt+Up`。Edit 页和 Joy-Con 的 L 发 Option+Up。 |
| 下一个会话（`nextThread`） | 本仓库没有核实官方默认。 | `Alt+Down`。Edit 页和 Joy-Con 的 R 发 Option+Down。 |
| Steer（`composer.steer`） | 没有出厂快捷键。 | `CmdOrCtrl+Enter`。Joy-Con 的 Plus 按住 3 秒发 Command+Enter。Plus 短按仍是 Return，并且在松开时发出。 |
| 后台发送（`composer.submitInBackground`） | Command+Enter（`CmdOrCtrl+Enter`）。 | 解除绑定（`null`）。出厂快捷键正是 Command+Enter，所以以前按住 Plus 会有反应，但并不是 Steer：它把消息发到了后台。 |

写在 Codex 文件里的记号是 `Alt` 而不是 `Option`，是 `Up` / `Down` 而不是 `ArrowUp` / `ArrowDown`。Steer 写成 `CmdOrCtrl+Enter`。三套方案共用 [`../codex/README.zh.md`](../codex/README.zh.md#install-this-remap)。不要用本仓库里的副本替换用户自己的 `~/.codex/keybindings.json`。如果那个文件里已经有 `focusMainChat` 为 `Alt+L`，这一条也不能可靠地让 Codex 输入框获得焦点。见[已知限制](../../README.zh.md#known-limitations)。改完键位文件后要重启 ChatGPT / Codex。不要为了试 Steer，往正在进行的对话或一条打开的审批里注入按键。

免费版 Touch Portal 不能可靠地按前台应用，让同一个按钮发两套不同的快捷键。所以先把 Codex 改成和 Grok Bot 一样，Prev Session / Next Session 只发这一对。改完键位文件后要重启 ChatGPT / Codex。

#### WorkBuddy

应用内设置。作者的 Mac，版本 5.11.3，2026-12-02 已改。打开 设置 → 快捷键（头像菜单，或 帮助 → 设置 → 快捷键）。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 语音（按住） | 按住左 Option | 已取消绑定。 |
| 语音（组合键） | Command+D，这一行是锁定的 | 保持。打开了语音输入时，Command+D 的语音才有效。 |
| 发送 | Enter | 仍是 Enter。 |
| 停止 | Escape | 仍是 Escape。 |
| 上一个 / 下一个任务 | Command+[ / Command+] | Option+Up / Option+Down。 |
| Plus 长按（Command+Enter） | 这不是 Steer。主输入框里的默认是换行。 | 保持这样。在 Cowriting 的 AI 编辑框里，Plus 长按会发送。 |

快捷键可能会云同步。WorkBuddy 在焦点位于输入框、搜索框或一层遮罩上时，会忽略上一个任务 / 下一个任务。这条限制在[已知限制](../../README.zh.md#known-limitations)。

#### ZCode

应用内设置。作者的 Mac，版本 4.1.2，2026-12-02 已改。打开 Settings → Keyboard Shortcuts。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 语音 | 只有 Command+Shift+D。Command+D 没有绑定。 | 同时有 Command+Shift+D 和 Command+D。如果重置某一行，保留 Command+Shift+D。 |
| 发送 | Enter | 仍是 Enter。 |
| 上一个 / 下一个任务 | Command+Shift+[ / Command+Shift+] | Option+Up / Option+Down。 |
| Steer / Command+Enter | 没有绑定。没有 Steer 快捷键。 | 保持未绑定。Plus 长按不要绑上。 |

### 其它工具里的设置

这些在 InputConfig、Karabiner-Elements、Touch Portal 和 Free3 里。它们不是 Grok Bot、Codex、WorkBuddy、ZCode 里面的快捷键页。

| 工具 | 原本 | 本仓库里的设置 |
| --- | --- | --- |
| InputConfig 1.11 的 Joy-Con 预设 | InputConfig 不自带这份宏键盘预设。 | A 短按是 Command+D。按住 A 450 ms 是 Command+Shift+D。X 短按是 Command+R，没有长按。L / R 是 Option+Up / Option+Down。Plus 短按是 Enter（Return，在松开时发出）。按住 Plus 3 秒是 Command+Enter。这份 Joy-Con 预设没有为 WorkBuddy 或 ZCode 改过。 |
| Karabiner-Elements 17.0.0 | 两个应用都不自带这条规则。 | 仅当 Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 改写成 Command+D。这覆盖键盘，以及 Edit 页的 Codex Dictate 按钮。它不覆盖 Joy-Con。2026-12-02 实测：Karabiner 看不到 InputConfig 的 Joy-Con 事件，所以 A 是短按加 450 ms 长按，而不是交给 Karabiner 去改写的一个和弦。 |
| Touch Portal 免费页面 | 不是应用自带的默认键。 | 本仓库里的两页免费页面，方案 1 和方案 3 使用。 |
| Free3 | 在作者的设备上，三个键是 Command+Tab、Dictate 和 Enter。 | 本仓库不改它的键。 |

## 与导出文件对照

下面的按钮序号和 HID usage id 是 [`joy-con-macropad.json`](joy-con-macropad.json) 里存的值。动作名称来自预设自己的 note。按钮序号 3（X）是 Command+R。

| 按钮序号 | 控件 |
| --- | --- |
| 0 | B |
| 1 | A（短按在松开时发 Command 227 + D 7；按住 450 ms 是 Command 227 + Shift 225 + D 7） |
| 2 | Y |
| 3 | X（短按 Command 227 + R 21；没有长按） |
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
| 21 | R |
