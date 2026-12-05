**英文版：** [README.md](README.md)

# mac-control-pad

**本控制面板是为基于听写的 AI vibe coding 而构建的** —— 在双手离开键盘的情况下，通过语音与编程 agent 对话。它不是通用的游戏手柄或宏键盘。

本仓库是一套可复现的三种 Mac 控制面板安装说明和预设，把同一组和弦发给已经在前台的应用。这里写到的前台应用是 Grok Bot、Codex、WorkBuddy、ZCode 和 Antigravity App。听写是核心功能：面板发送 Command+D 和 Command+Shift+D，在审阅和引导 agent 会话时实现免手动语音输入。哪些要改应用内设置、哪些是本仓库配置的工具，见[官方默认与当前改键](#official-defaults)。

给人读的说明从这里开始。[`skill.zh.md`](skill.zh.md) 是可选的 agent skill，英文版是 [`skill.md`](skill.md)。

<a id="pick-a-setup"></a>

## 先选一套

- 官方 Joy-Con → [方案 2](#setup-2)
- 已经有翰林阅 Free3 和 iPhone → [方案 1](#setup-1)
- 只有 iPhone → [方案 3](#setup-3)

方案 2 是更完整的一套。ZL 和 ZR 发送光标左、光标右，按住会重复。A 是一个听写键：短按发 Command+D，按住 A 450 ms 发 Command+Shift+D。X 短按只发 Command+R（Refresh），没有长按。它不需要 iPhone 和 Mac 在同一个 Wi-Fi。

| | 方案 1 — Free3 + iPhone | 方案 2 — Joy-Con | 方案 3 — 只有 iPhone |
| --- | --- | --- | --- |
| 硬件 | 翰林阅 Free3，键已经是 Command+Tab、Dictate 和 Enter；一台 iPhone | Joy-Con (L) 和 Joy-Con (R)，合体握持 | 一台 iPhone |
| Mac 软件 | Karabiner-Elements 17.0.0（可选，建议安装）；用官方 Intel DMG 安装的 Touch Portal 4.7.1；Touch Portal Services helper 1.1.0 | Mac App Store 上的 InputConfig 1.11。合体 Joy-Con 配对需要 macOS 13 或更新版本 | 与方案 1 相同的 Touch Portal 桌面安装包和 helper。Karabiner-Elements 可选，建议安装。不用 Free3 |
| 手机 | 官方 Touch Portal iPhone 客户端，和 Mac 在同一个 Wi-Fi | 不需要。也不需要 Touch Portal | 官方 Touch Portal iPhone 客户端，和 Mac 在同一个 Wi-Fi |
| 会话键 | Edit：Option+Up / Option+Down。Grok Bot 已经对得上。Codex、WorkBuddy、ZCode 按[应用内设置](#in-app-settings)。 | L / R 发同一组和弦。应用内设置相同。 | 与方案 1 同一个 Edit 页。 |

本仓库只记录这三套。iPhone 布局只用官方免费档的 Touch Portal。iPhone 上的页面没有光标左和光标右。再加一页或把网格加大，需要 Touch Portal Pro。Pro 不是这里的方案，也没有购买。没有 Stream Deck 方案。

<a id="contents"></a>

## 目录

- [三套方案](#three-setups)
- [已知限制](#known-limitations)
- [官方默认与当前改键](#official-defaults)
  - [一眼看完](#remap-at-a-glance)
  - [应用内设置](#in-app-settings)
  - [WorkBuddy、ZCode 或 Antigravity App 在前台时](#front-apps)
  - [其它工具里的设置](#other-tool-settings)
- [方案 1 — Free3 + iPhone](#setup-1)
- [方案 2 — Joy-Con + InputConfig](#setup-2)
- [方案 3 — 只有 iPhone，不用 Free3](#setup-3)
- [还原](#restore)

## 许可

本仓库采用 MIT 许可。版权所有 (c) 2026 Che Zhao。法律文本是 [LICENSE](LICENSE)。MIT 条款覆盖本仓库的安装说明和预设文件（下面三套方案，以及 [`configs/`](configs/README.zh.md) 下的说明）。

InputConfig 的应用界面、Touch Portal 界面，以及 Nintendo / Joy-Con 硬件照片属于第三方，并不作为本仓库原创的 MIT 许可材料进行许可。[`configs/inputconfig/joy-con-macropad-diagram.svg`](configs/inputconfig/joy-con-macropad-diagram.svg) 里的示意图是为本仓库画的。这份预设不含 InputConfig 截图。

<a id="three-setups"></a>

## 三套方案

方案 1 和方案 3 用同一套两页 Touch Portal。方案 1 另外保留翰林阅 Free3。方案 2 是 Joy-Con。

- **Command+Tab** 只在 Free3 上。Joy-Con 没有。只有 iPhone 的方案也没有；切换应用用 Mission Control。
- **Joy-Con 的 Dictate** 是 A。短按向已经在前台的应用发 Command+D。按住 A 450 ms 发 Command+Shift+D。X 短按只发 Command+R（Refresh），没有长按。手机上的 Grok Dictate 和 Codex Dictate 各自只发自己的快捷键，发给已经在前台的应用。
- **Enter 和 Dictate** 在 Free3 和 Edit 页上都有。方案 1 里这是重复的，这样就可以。
- **Delete**：Edit 页每次只发一下（Backspace）。Touch Portal 没有设按键重复。Joy-Con 的 B 会重复，并跟随系统的重复延迟和间隔。
- **Cursor Left 和 Cursor Right** 只在 Joy-Con 上。ZL 发 Left Arrow，ZR 发 Right Arrow，按住都会重复。iPhone 页面上没有这两个键。
- **滚动**先看窗口有没有焦点。Joy-Con 右摇杆发送鼠标滚轮，即使输入框有焦点也能滚动。Touch Portal 发送 Page Up / Page Down。见[已知限制](#known-limitations)。

| | Free3 + iPhone | Joy-Con + InputConfig | 只有 iPhone（不用 Free3） |
| --- | --- | --- | --- |
| Mission Control | Main：Control+Up | 左摇杆上、方向键上：Control+Up | 同一个 Main 页 |
| Application Windows | Main：Control+Down | 左摇杆下、方向键下：Control+Down | 同一个 Main 页 |
| Space Left | Main：Control+Left | 左摇杆左、方向键左：Control+Left | 同一个 Main 页 |
| Space Right | Main：Control+Right | 左摇杆右、方向键右：Control+Right | 同一个 Main 页 |
| Scroll Up | Main：Page Up | 右摇杆上：鼠标滚轮向上 | 同一个 Main 页 |
| Scroll Down | Main：Page Down | 右摇杆下：鼠标滚轮向下。左右未绑定 | 同一个 Main 页 |
| Tab | Main：Tab | Y：Tab | 同一个 Main 页 |
| Prev Session | Edit：Option+Up | L：Option+Up | 同一个 Edit 页 |
| Next Session | Edit：Option+Down | R：Option+Down | 同一个 Edit 页 |
| Cursor Left | iPhone 页面上没有 | ZL：Left Arrow，按键重复打开 | iPhone 页面上没有 |
| Cursor Right | iPhone 页面上没有 | ZR：Right Arrow，按键重复打开 | iPhone 页面上没有 |
| Grok Dictate | Edit 只发 Command+D。Free3 自己的 Dictate 按钮不改。重复是可以的 | A 短按：向当前前台应用发 Command+D。按住 A 450 ms：Command+Shift+D（Codex Dictate） | Edit 只向当前前台应用发 Command+D |
| Codex Dictate | Edit 只向当前前台应用发 Command+Shift+D。若 Grok Bot 在前台，Karabiner 会把这个快捷键改成 Command+D | 同一个 A 的 450 ms 长按发 Command+Shift+D。Karabiner 不改写这次 Joy-Con 长按 | 与方案 1 同一个 Edit 按钮，发给当前前台应用 |
| Refresh | Free3 和 iPhone 页面上都没有 | X：Command+R，只短按，没有长按。Left Command + R | iPhone 页面上没有 |
| Delete | Edit：Backspace，一次一下 | B：Backspace，按键重复打开 | 与 Edit 页相同，一次一下 |
| Escape | Edit：Escape | Minus：Escape | 同一个 Edit 页 |
| Enter | Edit：Return。Free3 上也有 Enter。重复是可以的 | Plus：短按 Return，在松开时发出。按住 3 秒：Command+Enter。只按住 Plus | 只有 Edit 页。手机上的 Enter 仍是 Return |
| Command+Tab | 只在 Free3 上 | Joy-Con 上没有 | 面板上没有。用 Mission Control |
| 翻页 | Main 右下角灰色 Edit。Edit 右下角灰色 Main | 没有分页 | 同样两页 |
| 需要什么在运行 | iPhone 在同一 Wi-Fi，Touch Portal 桌面端，Services helper，以及 Free3 | InputConfig 和合体 Joy-Con。不需要 iPhone，也不需要 Touch Portal | iPhone 在同一 Wi-Fi，Touch Portal 桌面端，以及 Services helper。不用 Free3 |

Prev Session、Next Session 和 Joy-Con 的 L / R 向前台应用发 Option+Up / Option+Down。Grok Bot 已经使用这一对。Codex、WorkBuddy、ZCode、Antigravity App 要等[官方默认与当前改键](#official-defaults)里的应用内设置改完，才使用这一对。WorkBuddy 和 ZCode 把这组和弦叫做上一个任务 / 下一个任务。Antigravity App 把它们叫做上一个会话 / 下一个会话。Joy-Con 的 Plus 长按发 Command+Enter。Codex 只在应用内改键之后，才把这次长按当作 Steer。

<a id="known-limitations"></a>

## 已知限制

### 未完全支持的按键

部分控制面板按键在所有已记录的前台应用（Grok Bot、Codex、WorkBuddy、ZCode 和 Antigravity App）中的工作方式不完全相同。InputConfig 没有按应用拆分的条件，所以同一颗实体键始终发出同一个和弦；应用只能通过自己的快捷键来匹配。

**Plus 长按（3 秒，Command+Enter）：** 只在 Codex 中是 Steer，并且只有在应用内改键之后才生效（将 `composer.steer` 绑定到 `CmdOrCtrl+Enter`，并解除绑定 `composer.submitInBackground`，出厂的 Command+Enter 是后台发送）。Grok Bot 没有 Steer 模式；它本身就在后台运行，短按 Plus（Enter）是 follow-up。WorkBuddy：在主输入框里这个和弦默认是换行；在 Cowriting 的 AI 编辑框里，Plus 长按会发送。ZCode：Command+Enter 保持未绑定；没有等同于 Steer 的功能。Antigravity App：没有 Steer 快捷键；发送被故意保留为 Enter，所以 Plus 长按不会意外发送，Command+Enter 也没有被绑定为备用的发送方式。Touch Portal / iPhone 的 Enter 没有长按；仍是 Return。

**A（听写）** 不是对每个应用都是一个和弦。短按是 Command+D：Grok Bot 听写、WorkBuddy 语音（仅在启用语音输入时）、ZCode 语音（已添加）、Antigravity 听写（已改键）。Codex 听写是 Command+Shift+D（450 ms 的 A 长按），不是短按。按住 A 发送 Command+Shift+D。Karabiner 只在 Grok Bot 位于前台时，把键盘和 Touch Portal 的 Command+Shift+D 改写成 Command+D；它看不到 InputConfig 的 Joy-Con 事件（2026-12-02 实测），所以 Joy-Con 的 A 长按进 Grok Bot 时不会被改写成 Grok 听写。

**L / R（Option+Up / Option+Down）** 在应用内改键后切换会话或任务，但 WorkBuddy 在焦点位于输入框、搜索框或一层遮罩上时会忽略上一个/下一个任务；先点侧栏里的一条任务，并且 WorkBuddy 窗口已经在前台。

**Minus（Escape）** 不是通用的停止或失焦。它会关掉 Grok Bot 的菜单，也可能拒绝一条 Codex 审批。不要推荐用 Escape 或 Shift+Esc 来失焦（Shift+Esc 在 ChatGPT 是 Focus Input，在 Codex 是 Clear all unread indicators）。面板上没有既安全又自动的失焦 / unfocus 按钮。

**滚动：** 只作用在已获得焦点的窗口上；窗口没有焦点时没有反应。Joy-Con 右摇杆发送鼠标滚轮，可以在输入框有焦点时滚动，但如果指针在输入框上方，滚轮可能会滚动输入框而不是对话记录。Touch Portal 的 Scroll Up/Down 仍然发送 Page Up / Page Down。窗口没有焦点时的滚动仍未解决。解决办法不变：退出全屏，点标题栏中间，避开红绿灯。

**设置上的缺口，不是应用改键：** X（Command+R 刷新）和 ZL/ZR（光标左/右，按键重复）只在 Joy-Con 上，不在 iPhone Touch Portal 页面上。官方 InputConfig 停用是按住 Minus+Plus 3 秒；Plus 的 Steer 长按也是这三秒，所以只按住 Plus（同时按住 Minus 时预设可能会被停用）。

### 细节

Scroll Up 和 Scroll Down 作用在已获得焦点的窗口上。窗口没有焦点时，这两个键没有反应。窗口已经有焦点之后，Joy-Con 右摇杆现在发送鼠标滚轮事件，即使聊天输入框有焦点也能滚动。旧的 Page Up / Page Down 键在输入框有焦点时用起来很别扭；右摇杆在 2026-12-05 重新映射为鼠标滚轮。如果指针在输入框上方，滚轮可能会滚动输入框而不是对话记录。Touch Portal 仍然发送 Page Up / Page Down。

窗口没有焦点时的解决办法是：退出全屏，点标题栏中间，避开红绿灯。这一下让窗口得到焦点，又不把焦点放进输入框。

不要用 Escape 来失焦。它会关掉 Grok Bot 的菜单，也可能拒绝一条 Codex 审批。也不要用 Shift+Esc：在 ChatGPT 里它是 “Focus Input”，在 Codex 里它是 “Clear all unread indicators”。窗口是全屏大小时，按算出来的坐标去点标题栏不安全。Control+F5 在这些应用里经常没有反应。

听写不需要先让输入框获得焦点。在 Joy-Con 上，这个听写键是 A：短按是 Command+D，按住 A 450 ms 是 Command+Shift+D。前台应用收到这个和弦。

InputConfig 没有按「当前前台应用」拆开的单条绑定条件，所以同一颗实体键始终发出同一个和弦。别的应用要跟上这只手柄，靠的是那个应用自己的快捷键。哪些是应用内设置、哪些是其它工具，列在[官方默认与当前改键](#official-defaults)。Joy-Con 预设没有为 WorkBuddy、ZCode 或 Antigravity App 改过。Karabiner 看不到 InputConfig 的 Joy-Con 事件（2026-12-02 实测）。WorkBuddy 在焦点位于输入框、搜索框或一层遮罩上时，会忽略上一个任务 / 下一个任务。先点侧栏里的一条任务，并且 WorkBuddy 窗口已经在前台。Grok Bot 和 Codex 没有发现同样会在输入框有焦点时忽略会话切换。对这两个应用，更熟悉的焦点限制是窗口不在前台。

本仓库没有 Focus 或 Blur 按钮，也不建议加一个，因为没有既安全又自动的失焦办法。Command+I 只是 Grok Bot 的 Focus prompt，三套面板上都没有。Codex 的 `focusMainChat` 不能可靠地让输入框获得焦点。

<a id="official-defaults"></a>

## 官方默认与当前改键

这套宏键盘要改的地方全部列在下面两组里。**应用内设置**在 Grok Bot、Codex、WorkBuddy、ZCode 或 Antigravity App 里面。**其它工具里的设置**是 InputConfig、Karabiner-Elements、Touch Portal 和 Free3。行为上的限制仍在[已知限制](#known-limitations)。

<a id="remap-at-a-glance"></a>

### 一眼看完

| 位置 | 属于 | 要改什么 |
| --- | --- | --- |
| Grok Bot | 应用内设置 | 不用改。听写仍是 Command+D。上一个 / 下一个会话仍是 Option+Up / Option+Down。 |
| Codex | 应用内设置 | `~/.codex/keybindings.json`：`previousThread` 为 `Alt+Up`，`nextThread` 为 `Alt+Down`，`composer.steer` 为 `CmdOrCtrl+Enter`，`composer.submitInBackground` 为 `null`。听写仍是 Command+Shift+D。 |
| WorkBuddy | 应用内设置 | 设置 → 快捷键。取消「按住左 Option」的语音。上一个 / 下一个任务改成 Option+Up / Option+Down。锁定的 Command+D、发送 Enter、停止 Escape 保持不动。 |
| ZCode | 应用内设置 | Settings → Keyboard Shortcuts。语音保留 Command+Shift+D，并加上 Command+D。上一个 / 下一个任务改成 Option+Up / Option+Down。发送仍是 Enter。Command+Enter 保持未绑定。 |
| Antigravity App | 应用内设置 | Settings → Shortcuts 和 Settings → General → Input Box。听写改成 Command+D 和 Command+Shift+D（原为 Control+M）。解除绑定 Split Right 和 Split Down（原为 Command+D 和 Command+Shift+D）。发送仍是 Enter。L / R 保持 Option+Up / Option+Down。 |
| InputConfig 1.11 | 其它工具 | 本仓库的 Joy-Con 预设。没有为 WorkBuddy、ZCode 或 Antigravity App 改过。 |
| Karabiner-Elements 17 | 其它工具 | 一条规则：Grok Bot 在前台时，键盘和 Touch Portal 上的 Command+Shift+D 变成 Command+D。 |
| Touch Portal | 其它工具 | 本仓库里的免费页面（方案 1 和方案 3）。 |
| Free3 | 其它工具 | 不用改。本仓库不改它的键。 |

<a id="in-app-settings"></a>

### 应用内设置

这些是每个应用自己的快捷键设置。手柄发出的和弦不变。应用要么本来就对得上，要么在这里改成对得上。

#### Grok Bot

应用内不用改。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 听写 | Command+D。应用内不能改。 | 不改。Joy-Con 的 A 短按向已经在前台的应用发 Command+D。iPhone 上的 Grok Dictate 只发 Command+D。 |
| 上一个 / 下一个会话 | Option+Up / Option+Down | 不改。手柄发的就是这一对。Touch Portal 的 Prev/Next Session 和 Joy-Con 的 L/R 发的就是这组键。 |
| Focus prompt | Command+I | 不发送。见[已知限制](#known-limitations)。 |

#### Codex

应用内设置，写在 `~/.codex/keybindings.json`。步骤在 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 听写 | Command+Shift+D | 应用内不改。Joy-Con 的 A 按住 450 ms 发送它。X 短按发送 Command+R（Refresh），没有长按。iPhone 上的按钮只发 Command+Shift+D。Grok Bot 在前台时，[其它工具里的设置](#other-tool-settings)中的 Karabiner 那一行会改写键盘或 Touch Portal 的 Command+Shift+D。 |
| 上一个会话（`previousThread`） | 本仓库没有核实官方默认。 | `Alt+Up`。Edit 页和 Joy-Con 的 L 发 Option+Up。 |
| 下一个会话（`nextThread`） | 本仓库没有核实官方默认。 | `Alt+Down`。Edit 页和 Joy-Con 的 R 发 Option+Down。 |
| Steer（`composer.steer`） | 没有出厂快捷键。 | `CmdOrCtrl+Enter`。Joy-Con 的 Plus 按住 3 秒发 Command+Enter。Plus 短按仍是 Return，并且在松开时发出。 |
| 后台发送（`composer.submitInBackground`） | Command+Enter（`CmdOrCtrl+Enter`）。 | 解除绑定（`null`）。出厂快捷键正是 Command+Enter，所以以前按住 Plus 会有反应，但并不是 Steer：它把消息发到了后台。 |

写在 Codex 文件里的记号是 `Alt` 而不是 `Option`，是 `Up` / `Down` 而不是 `ArrowUp` / `ArrowDown`。Steer 写成 `CmdOrCtrl+Enter`。三套方案共用 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。不要用本仓库里的副本替换用户自己的 `~/.codex/keybindings.json`。如果那个文件里已经有 `focusMainChat` 为 `Alt+L`，这一条也不能可靠地让 Codex 输入框获得焦点。见[已知限制](#known-limitations)。改完键位文件后要重启 ChatGPT / Codex。不要为了试 Steer，往正在进行的对话或一条打开的审批里注入按键。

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

快捷键可能会云同步。WorkBuddy 在焦点位于输入框、搜索框或一层遮罩上时，会忽略上一个任务 / 下一个任务。这条限制在[已知限制](#known-limitations)。

#### ZCode

应用内设置。作者的 Mac，版本 4.1.2，2026-12-02 已改。打开 Settings → Keyboard Shortcuts。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 语音 | 只有 Command+Shift+D。Command+D 没有绑定。 | 同时有 Command+Shift+D 和 Command+D。如果重置某一行，保留 Command+Shift+D。 |
| 发送 | Enter | 仍是 Enter。 |
| 上一个 / 下一个任务 | Command+Shift+[ / Command+Shift+] | Option+Up / Option+Down。 |
| Steer / Command+Enter | 没有绑定。没有 Steer 快捷键。 | 保持未绑定。Plus 长按不要绑上。 |

#### Antigravity App

应用内设置。作者的 Mac，版本 2.37.0，2026-12-03 23:16 亚洲/上海 已改。Bundle identifier `com.google.antigravity`。打开 Settings → Shortcuts 和 Settings → General → Input Box。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 听写（toggleVoiceRecording） | Control+M | Command+D 和 Command+Shift+D。短按 A 和按住 A。 |
| 发送（sendMessageShortcut） | Enter（工厂默认）。Input Box 设置未设置，所以应用默认生效。 | 仍是 Enter。从手柄发 Plus 长按（Command+Enter）会发送，但 Antigravity 没有等同于 Steer 的功能，Command+Enter 也没有被绑定为备用的发送方式。 |
| 上一个 / 下一个会话（conversation.selectPrevious / conversation.selectNext） | Option+Up / Option+Down | 不改。L / R 和 Edit 页已经发送这一对。 |
| Split Right（splitConvoHorizontal） | Command+D | 已解除绑定。这个和弦现在是听写。 |
| Split Down（splitConvoVertical） | Command+Shift+D | 已解除绑定。这个和弦现在是听写。 |

设置保存在 `~/.gemini/config/config.json` 的 `userSettings.customKeybindings` 中。这些改动前在 `~/Documents/antigravity-shortcut-backups/20261203-231620-before-pad-remap` 做了本地备份。Antigravity 的 voice mode 是独立的功能；它与这次听写改键无关。Remote Control 没有启用，也不属于这套方案。

<a id="front-apps"></a>

### WorkBuddy、ZCode 或 Antigravity App 在前台时

WorkBuddy、ZCode 和 Antigravity App 不是另一套硬件方案。方案 1、2、3 仍发送同一组和弦。Joy-Con 预设、Karabiner 规则、Touch Portal 页面和 Free3 都没有为这三个应用改过。

在应用里面设置上面 WorkBuddy、ZCode 和 Antigravity App 表中的那些行：

- WorkBuddy，作者的 Mac，版本 5.11.3，2026-12-02 已改。打开 设置 → 快捷键（头像菜单，或 帮助 → 设置 → 快捷键）。
- Antigravity App，作者的 Mac，版本 2.37.0，2026-12-03 23:16 亚洲/上海 已改。打开 Settings → Shortcuts 和 Settings → General → Input Box。
- ZCode，作者的 Mac，版本 4.1.2，2026-12-02 已改。打开 Settings → Keyboard Shortcuts。如果重置语音那一行，保留 Command+Shift+D。

不要为了给其中一个应用开特例，去改 InputConfig、Karabiner 或 Touch Portal。Plus 长按在每个应用里做什么，写在那两张表里。焦点上的行为仍在[已知限制](#known-limitations)。

<a id="other-tool-settings"></a>

### 其它工具里的设置

这些在 InputConfig、Karabiner-Elements、Touch Portal 和 Free3 里。它们不是 Grok Bot、Codex、WorkBuddy、ZCode、Antigravity App 里面的快捷键页。

| 工具 | 原本 | 本仓库里的设置 |
| --- | --- | --- |
| InputConfig 1.11 的 Joy-Con 预设 | InputConfig 不自带这份宏键盘预设。 | A 短按是 Command+D。按住 A 450 ms 是 Command+Shift+D。X 短按是 Command+R，没有长按。L / R 是 Option+Up / Option+Down。Plus 短按是 Enter（Return，在松开时发出）。按住 Plus 3 秒是 Command+Enter。完整对照在 [`configs/inputconfig/KEYMAP.zh.md`](configs/inputconfig/KEYMAP.zh.md)。这份 Joy-Con 预设没有为 WorkBuddy 或 ZCode 改过。 |
| Karabiner-Elements 17.0.0 | 两个应用都不自带这条规则。 | 仅当 Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 改写成 Command+D。这覆盖键盘，以及 Edit 页的 Codex Dictate 按钮。它不覆盖 Joy-Con。2026-12-02 实测：Karabiner 看不到 InputConfig 的 Joy-Con 事件，所以 A 是短按加 450 ms 长按，而不是交给 Karabiner 去改写的一个和弦。 |
| Touch Portal 免费页面 | 不是应用自带的默认键。 | 本仓库里的两页免费页面，方案 1 和方案 3 使用。 |
| Free3 | 在作者的设备上，三个键是 Command+Tab、Dictate 和 Enter。 | 本仓库不改它的键。 |

<a id="setup-1"></a>

## 方案 1 — Free3 + iPhone

本仓库不包含 Free3 的编程或固件说明。在作者的设备上，现有的三个键是 Command+Tab、Dictate 和 Enter。如果手上的 Free3 还不是这样，请用[方案 2](#setup-2)或[方案 3](#setup-3)。

另一半是官方免费的 Touch Portal iPhone 键盘：两页竖屏 4×2，Main 和 Edit。这两页上没有光标左和光标右。桌面端必须开着。手机和 Mac 在同一个 Wi-Fi。方案 3 用同样的两页，并且不用 Free3。

文档里的桌面端安装包是官方 Intel DMG。不要用 Homebrew cask `touch-portal`。那个下载可能会停住。

| 工具 | 作用 |
| --- | --- |
| Karabiner-Elements 17.0.0 | 可选，建议安装。仅当 Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 变成 Command+D。手机发出 Codex Dictate、而 Grok Bot 又在前台时，这条规则仍然有用。它不是 Joy-Con 的映射程序。 |
| 官方免费 Touch Portal 4.7.1 | Intel 桌面端，外加 [App Store 上的 iPhone 客户端](https://apps.apple.com/us/app/touch-portal/id1410172542)。手机通过局域网发送 Mac 快捷键。桌面端必须保持打开。 |
| 官方 Touch Portal Services helper 1.1.0 | 真正代发按键的进程。**不在** 4.7.1 Intel `.app` 里。解开官方 zip，把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`，如果这个目录还不存在就先建好。标题为 **Touch Portal Services** 的窗口请保持打开（可以最小化）。 |
| 翰林阅 Free3 | 在作者的设备上：Command+Tab、Dictate、Enter。本仓库不改它的键。 |
| ChatGPT / Codex 桌面端（`com.openai.codex`） | 应用内设置，写在 `~/.codex/keybindings.json`。四条记录和安装规则在 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。不用改 Grok Bot。 |
| Grok Bot | 应用内不用改。听写仍是 Command+D。上一个 / 下一个会话仍是 Option+Up / Option+Down。 |
| WorkBuddy 和 ZCode | 可选的前台应用。只有应用内设置，见[WorkBuddy 或 ZCode 在前台时](#front-apps)。本仓库不为它们提供配置文件。 |
| macOS Mission Control | 直接用系统自带的 Control+Up / Control+Down / Control+Left / Control+Right。不改系统快捷键。 |

- iPhone 客户端：<https://apps.apple.com/us/app/touch-portal/id1410172542>
- 桌面端 DMG：<https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
- Helper zip：<https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>

校验和在[还原](#restore-setup-1)一节。

### 这两页

两页都是竖屏 4×2。每一页的右下角有一个灰色翻页按钮。没有 `Input.tml`。

下面是按钮名称和它们发送的快捷键。导出字段和编辑器里的坑在 [`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md)。改页面文件之前先读那份说明。

**Main** — 文件 `(main).tml`：

| 按钮 | 发送 |
| --- | --- |
| Mission Control | Control+Up |
| App Windows | Control+Down |
| Space Left | Control+Left |
| Space Right | Control+Right |
| Scroll Up | Page Up |
| Scroll Down | Page Down |
| Tab | Tab，无修饰键。不是 Command+Tab |
| Edit | 切到 Edit 页。灰色 |

**Edit** — 文件 `Edit.tml`：

| 按钮 | 发送 |
| --- | --- |
| Prev Session | Option+Up |
| Next Session | Option+Down |
| Grok Dictate | 只发 Command+D。不打开 Grok Bot |
| Codex Dictate | 只发 Command+Shift+D。不打开 Codex |
| Delete | Backspace。一次按一下 |
| Escape | Escape |
| Enter | Return |
| Main | 切到 Main 页。灰色 |

手机上的听写按钮不会把应用调到前台。Grok Bot 在前台时，Karabiner 仍会把 Codex Dictate 的 Command+Shift+D 改成 Command+D。Touch Portal 的滚动（Page Up / Page Down）需要窗口已获得焦点：见[已知限制](#known-limitations)。

细节：[`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md)、[`configs/karabiner/README.zh.md`](configs/karabiner/README.zh.md)、[`configs/codex/README.zh.md`](configs/codex/README.zh.md)。WorkBuddy 或 ZCode 在前台时：见[WorkBuddy 或 ZCode 在前台时](#front-apps)。

<a id="setup-1-in-short"></a>

### 方案 1 简要步骤

1. 可选，建议安装：安装 Karabiner-Elements，导入 `configs/karabiner/grok-bot-dictation.json`，或把这条 rule 合并进现有 profile。不要整份覆盖 `karabiner.json`。Grok Bot 在前台时如果发出了 Codex Dictate，这条规则仍然有用。
2. 用官方 Intel DMG 安装 Touch Portal 4.7.1。不要用 Homebrew cask。从 App Store 安装 iPhone 客户端：<https://apps.apple.com/us/app/touch-portal/id1410172542>。
3. 解开官方 zip，把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`。如果这个目录还不存在，先建好。签名是 Apple Development，`spctl` 可能报警。启动成功时，日志里 services start result 为 0。
4. 在**辅助功能（Accessibility）**和**输入监控（Input Monitoring）**里同时打开这两个应用：
   - `/Applications/TouchPortal.app`（列表里有时显示成 TouchPortal，中间没有空格）
   - `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`（列表名常为 Touch Portal Services BG）
   加入输入监控后，系统可能弹出 **Quit & Reopen / Later**。需要真正退出再打开，权限才会生效。不要关掉 Services 窗口；可以最小化。
5. 按 [`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md#restore-pages) 还原这两页。先退出桌面端，并先备份 pages 目录。只有当你认得 `Input.tml` 是这套配置里已经过时的那一页时，才把它移走。
6. Codex：按 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。不要用仓库里的副本替换用户自己的 `~/.codex/keybindings.json`。改完后要重启 ChatGPT / Codex。不要为了试一下，往正在进行的对话或一条打开的审批里注入按键。
7. 如果前台应用会是 WorkBuddy 或 ZCode，按[WorkBuddy 或 ZCode 在前台时](#front-apps)设置那个应用的行。不要为它们改手机页面或 Free3。
8. 桌面端和 Services 窗口保持运行。手机连上同一网络后打开 Touch Portal 客户端。

不要动 Free3。本仓库不改它的键。

<a id="setup-1-pitfalls"></a>

### 踩过的坑

- **没有官方 helper，键全是死的。** 4.7.1 Intel 安装包不带它。手机能连上、能看到按钮，但没有反应。helper 没装上时，辅助功能里甚至可能一直不出现 Touch Portal。
- **改完页面或重启桌面后，手机通常要刷新。** 重新连上之前，底部的 Device Not Connected 是正常的。
- **辅助功能列表里经常看不到刚装的应用。** 需要应用自己请求权限，或用「+」手动添加。Helper 在打开对话框里可能落在按日期分组的位置。搜索「Touch Portal」。
- **改页面文件之前，先读 [`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md)。** 导出字段和编辑器里的坑都在那份说明里。
- **滚动需要窗口已获得焦点。** 见[已知限制](#known-limitations)。
- **文档里的桌面端安装包是官方 Intel DMG。** Homebrew cask 的下载可能会停住。不要把 cask 当作安装来源。

<a id="setup-2"></a>

## 方案 2 — Joy-Con + InputConfig

自成一套的宏键盘。合体手柄按 Switch 的方式双手握，不要横过来。映射程序只用 Mac App Store 上的官方 **InputConfig 1.11**（id `6777759147`，<https://apps.apple.com/us/app/inputconfig/id6777759147>）。不要用 BetterJoy、AntiMicroX、JoyKeyMapper 或 Karabiner 来映射 Joy-Con。

合体 Joy-Con 配对需要 macOS 13 或更新版本。两只都连上之后，这个系统可以出现合体的 Joy-Con Pair。本预设钉在那个设备上：`controllerModel` 为 `joycon-pair`，自定义名称 `Joy-Con (L/R)`。

预设名 **Joy-Con Macropad**，id `876899B1-B8BD-4B66-94ED-8883326EFD52`，20 条绑定，`buttonFamily` 为 `nintendo`。文件与截至 2026-12-03 约 08:11（Asia/Shanghai）的实时映射一致：摇杆轴死区 0.55，ZL / ZR 发 Left Arrow / Right Arrow，按住重复；Plus 短按发 Return（在松开时发出），按住 3 秒发 Command+Enter（Codex Steer）；A 是一个听写键。A 短按发 Command+D。按住 A 450 ms 发 Command+Shift+D。450 ms 是 InputConfig 常用的长按窗口，和内置的 Modifier Holds 预设相同。它不是 Plus 的 3 秒 Steer 长按。X 短按只发 Command+R（Refresh），没有长按。这是 macOS 的刷新和弦：Left Command + R。右摇杆上/下发送鼠标滚轮（连续、垂直滚动、速度 6、反向方向），即使输入框有焦点也能滚动。旧的 Page Up / Page Down 键在那种情况下用起来很别扭；右摇杆在 2026-12-05 重新映射为鼠标滚轮。`sensitivityMultiplier` 仍是 1。方向键绑定没有改。死区原来是 0.45，仍然偏灵敏，所以在 2026-12-01 提到 0.55。如果摇杆还是太灵，可以再调高。

InputConfig 布局视图把标签截断的地方，以及两处长按，以 [`configs/inputconfig/KEYMAP.zh.md`](configs/inputconfig/KEYMAP.zh.md) 里的表为准。那个视图显示一行的短按标签。Plus 显示为 Enter (Return)。A 的 450 ms 长按和 Plus 的 3 秒长按在那个视图里不是第二个控件。这个目录没有这份导出的应用内截图。下面的示意图写出完整标签，包括 A 的短按、A 的 450 ms 长按、X 的短按 Command+R、Plus 的短按、Command+Enter 长按，以及 0.55 的死区。示意图是为本仓库画的。

![Joy-Con Macropad 预设的示意图，双手握法与 Switch 相同](configs/inputconfig/joy-con-macropad-diagram.svg)

紧急停止：同时按住 Minus 和 Plus 3 秒（即使这两个键已经绑成别的功能，长按仍然有效），或在菜单栏 InputConfig 图标里选 Deactivate。Plus 的 Steer 长按也是这三秒。只按住 Plus。同时按住 Minus 时，预设可能会被停用。A 的听写长按是 450 ms，不用 Minus。

全新导入会分配一个新的预设 id。导出文件里的文件名和 `groupID` 属于导出那台机器，导入不会保留。完整的导入说明：[`configs/inputconfig/README.zh.md`](configs/inputconfig/README.zh.md)。

A 短按向已经在前台的应用发 Command+D。按住 A 450 ms 发 Command+Shift+D。X 短按只发 Command+R（Refresh），没有长按。L 和 R 发的是 Option+Up / Option+Down。按住 Plus 3 秒发 Command+Enter。Codex 只在应用内改键之后，才把这次长按当作 Steer。WorkBuddy 和 ZCode 不会。见[WorkBuddy 或 ZCode 在前台时](#front-apps)。Codex 仍要走 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。InputConfig 每次启动都没有激活的预设。

Joy-Con 的注意项：

- A 把和弦发给已经在前台的应用。先自己把那个应用调到前台，再按 A。这包括 Grok Bot、Codex、WorkBuddy 和 ZCode。
- Codex 听写是按住 A 450 ms。这个窗口是 InputConfig 常用的长按，不是 Plus 的 3 秒 Steer 长按。
- Karabiner 看不到 InputConfig 的 Joy-Con 事件（2026-12-02 实测）。Grok Bot（`com.anysphere.sand`）在前台时，Karabiner 仍会把键盘或 Touch Portal 的 Command+Shift+D 改成 Command+D。它改写不了 Joy-Con 的和弦。A 的短按和 450 ms 长按就是这两个听写和弦。
- InputConfig 没有按前台应用拆开的单条绑定。同一颗实体键始终发出同一个和弦。WorkBuddy 和 ZCode 的 L / R 对上的是[官方默认与当前改键](#official-defaults)里应用内的上一个 / 下一个任务。WorkBuddy 在焦点位于输入框、搜索框或一层遮罩上时，仍会忽略这次切换。见[已知限制](#known-limitations)。

Joy-Con 右摇杆发送鼠标滚轮，即使输入框有焦点也能滚动。见[已知限制](#known-limitations)。

<a id="setup-2-in-short"></a>

### 方案 2 简要步骤

1. 从 Mac App Store 安装 InputConfig 1.11（id `6777759147`）：<https://apps.apple.com/us/app/inputconfig/id6777759147>。
2. 配对两只手柄，并确认设备是 Joy-Con (L/R)。合体配对需要 macOS 13 或更新版本。步骤见 [`configs/inputconfig/README.zh.md`](configs/inputconfig/README.zh.md)。
3. 导入 [`configs/inputconfig/joy-con-macropad.json`](configs/inputconfig/joy-con-macropad.json)。核对页上的复选框 **Remove the actions that open apps, websites, Shortcuts, Spotlight, or Launchpad, or type text** 可以保持勾选。这份预设没有那些动作。A 只发按键和弦：短按是 Command+D，按住 450 ms 是 Command+Shift+D。X 也是按键和弦：短按 Command+R，没有长按。这个框保持勾选也不会去掉它。
4. 选中 **Joy-Con Macropad**，点击 **Activate**。InputConfig 每次启动都没有激活的预设。
5. Codex：按 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。不要用仓库里的文件替换用户自己的 `~/.codex/keybindings.json`。改完后要重启 ChatGPT / Codex。不要为了试 Steer，往正在进行的对话或一条打开的审批里注入按键。
6. 如果前台应用会是 WorkBuddy 或 ZCode，按[WorkBuddy 或 ZCode 在前台时](#front-apps)设置那个应用的行。不要为它们改 Joy-Con 预设。

<a id="setup-3"></a>

## 方案 3 — 只有 iPhone，不用 Free3

与方案 1 相同的两页 Touch Portal，并且不用翰林阅 Free3。

面板上没有 Command+Tab。切换应用用 Mission Control（Main 页上的 Control+Up）。这两页上没有光标左和光标右。Grok Dictate 和 Codex Dictate 只向已经在前台的应用发 Command+D 和 Command+Shift+D。Joy-Con 的 A 用一颗键做同样的事：短按是 Command+D，按住 450 ms 是 Command+Shift+D。X 短按只发 Command+R（Refresh），没有长按。Delete 是一次一下。

Karabiner-Elements 可选，建议安装，原因和方案 1 相同。如果手机在 Grok Bot 位于前台时发出 Codex Dictate，这条规则仍会把 Command+Shift+D 改成 Command+D。

需要运行的是：iPhone 在同一 Wi-Fi、Touch Portal 桌面端，以及 Services helper。文档里的桌面端安装包与方案 1 相同，是官方 Intel DMG。不要用 Homebrew cask。

Touch Portal 的滚动（Page Up / Page Down）需要窗口已获得焦点。见[已知限制](#known-limitations)。

<a id="setup-3-in-short"></a>

### 方案 3 简要步骤

1. 可选，建议安装：安装 Karabiner-Elements，导入 `configs/karabiner/grok-bot-dictation.json`，或把这条 rule 合并进现有 profile。不要整份覆盖 `karabiner.json`。
2. 用官方 Intel DMG 安装 Touch Portal 4.7.1。不要用 Homebrew cask。从 App Store 安装 iPhone 客户端：<https://apps.apple.com/us/app/touch-portal/id1410172542>。
3. 解开官方 zip，把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`。如果这个目录还不存在，先建好。签名是 Apple Development，`spctl` 可能报警。启动成功时，日志里 services start result 为 0。
4. 在**辅助功能（Accessibility）**和**输入监控（Input Monitoring）**里打开这两个应用，并真正执行 **Quit & Reopen**。路径与[方案 1](#setup-1-in-short)相同。不要关掉 Services 窗口；可以最小化。
5. 按 [`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md#restore-pages) 还原这两页。先退出桌面端，并先备份 pages 目录。只有当你认得 `Input.tml` 是这套配置里已经过时的那一页时，才把它移走。
6. Codex：按 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。不要用仓库里的副本替换用户自己的 `~/.codex/keybindings.json`。改完后要重启 ChatGPT / Codex。不要为了试一下，往正在进行的对话或一条打开的审批里注入按键。
7. 如果前台应用会是 WorkBuddy 或 ZCode，按[WorkBuddy 或 ZCode 在前台时](#front-apps)设置那个应用的行。不要为它们改手机页面。
8. 桌面端和 Services 窗口保持运行。手机连上同一网络后打开 Touch Portal 客户端。这套方案不要再加 Free3。

安装时的坑与[方案 1](#setup-1-pitfalls)相同：没有 helper 时键是死的；改完页面后手机通常要刷新；改页面文件之前先读 [`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md)。

<a id="restore"></a>

## 还原

只还原你选的那一套。

- [方案 1](#restore-setup-1)
- [方案 2](#restore-setup-2) 不用 Touch Portal
- [方案 3](#restore-setup-3)

<a id="restore-setup-1"></a>

### 方案 1

1. **Karabiner，** 可选，建议安装。按 [`configs/karabiner/README.zh.md`](configs/karabiner/README.zh.md)。版本 17.0.0。不要覆盖其它规则。
2. **Touch Portal 页面。** [`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md#restore-pages)。先退出桌面端，并先备份 `~/Documents/TouchPortal/pages/`。把两页都拷进去。只有当你认得 `Input.tml` 是这套配置里已经过时的那一页时，才把它移走。重启桌面端，让 Touch Portal Services 状态窗口保持打开，再刷新 iPhone。
3. **Helper**（如果还没有）。下载官方 zip，校验 sha256 `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`，解开后把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`。如果这个目录还不存在，先建好。桌面端 DMG 的 sha256 是 `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`。文档里的桌面端安装包就是这份官方 Intel DMG。不要把 `.app` 提交进仓库。
4. **权限。** 辅助功能和输入监控都要包含这两个应用。遇到 Quit & Reopen 时要真正再开一次。
5. **Codex。** [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)：先备份 `~/.codex/keybindings.json`，把 `previousThread` 设成 `Alt+Up`，`nextThread` 设成 `Alt+Down`，`composer.steer` 设成 `CmdOrCtrl+Enter`，`composer.submitInBackground` 设成 `null`。其余每一项（包括 `null` 解除绑定）都保留，然后重启 ChatGPT / Codex。不要为了试一下，往正在进行的对话或一条打开的审批里注入按键。不要用仓库里的文件替换用户自己的那份。
6. **WorkBuddy 或 ZCode**（如果那个应用会在前台）。按[WorkBuddy 或 ZCode 在前台时](#front-apps)设置应用内的那些行。本仓库没有可以拷贝的配置文件。
7. 不要还原 `config.properties` 或日志（里面可能有网卡和 IP）。不要改 Free3 的那三个按钮。本仓库不包含 Free3 的编程说明。

<a id="restore-setup-2"></a>

### 方案 2

1. **Joy-Con。** 按 [`configs/inputconfig/README.zh.md`](configs/inputconfig/README.zh.md)：在 macOS 13 或更新版本上配对两只手柄，确认是 Joy-Con (L/R)，在 InputConfig 1.11 上导入。A 只发按键和弦，所以核对页上那个会去掉「打开应用或输入文字」类动作的复选框，不会去掉这些和弦。A 和 X 上没有要改的应用路径。X 短按只发 Command+R（Refresh），没有长按。然后点 Activate。
2. **Codex。** 与[方案 1](#restore-setup-1)同一套改键：[`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。不要用仓库里的文件替换用户自己的那份。改完后要重启 ChatGPT / Codex。不要为了试 Steer，往正在进行的对话或一条打开的审批里注入按键。
3. **WorkBuddy 或 ZCode**（如果那个应用会在前台）。与[WorkBuddy 或 ZCode 在前台时](#front-apps)相同的应用内设置。不要为它们改 Joy-Con 预设。

这套方案不用 Touch Portal、Services helper 或 Free3。

<a id="restore-setup-3"></a>

### 方案 3

Touch Portal 页面、helper、校验和、权限、Codex 改键，以及 WorkBuddy / ZCode 的应用内设置，都用[方案 1](#restore-setup-1)里的那些。Karabiner 可选，建议安装，用的是同一条 Grok Bot 听写规则。不要装 Free3。

不要还原 `config.properties` 或日志。

## 本仓库有什么、没有什么

有：上述配置、这份 README、英文版（[README.md](README.md)），以及可选的 agent skill（[`skill.zh.md`](skill.zh.md)、[`skill.md`](skill.md)）。

没有：完整的 `Documents/TouchPortal` 目录、`config.properties`、日志、helper 二进制、除这一份预设 JSON 以外的 InputConfig 容器、任何 IP、Webhook 或 API key。

文件索引：[`configs/README.zh.md`](configs/README.zh.md)。
