---
name: mac-control-pad
description: >
  可选的 agent skill。覆盖三套已落地的 Mac 控制面板：翰林阅 Free3
  加官方免费两页 Touch Portal 键盘、同一套键盘但不使用 Free3，以及
  官方 InputConfig 1.11 上的双手 Joy-Con 宏键盘。用于还原其中一套、
  Karabiner 的 Grok Bot 听写规则，或 Codex 的会话键和 Steer。给人读的文档是
  README.zh.md 和 README.md。不要把 Karabiner 当作 Joy-Con 的映射程序。
---

**English:** [skill.md](skill.md)

# Mac 控制面板（可选的 agent skill）

本文件是可选的 agent skill，和给人读的 README 分开。人应该从 [README.zh.md](README.zh.md) 或 [README.md](README.md) 读起。

配置、安装流程和这份 skill 使用 MIT 许可。版权所有 (c) 2026 Che Zhao。法律文本是 [LICENSE](LICENSE)。InputConfig 截图、Touch Portal 界面，以及 Nintendo / Joy-Con 硬件照片属于第三方，并不作为本仓库原创的 MIT 许可材料进行许可。README 把这些第三方内容和这份许可分开说明。

配套配置在 `configs/` 下。

怎么选一套，以及为什么方案 2 更完整，写在 [README.zh.md](README.zh.md#pick-a-setup)。三套都保留。本仓库的 iPhone 布局只用官方免费档 Touch Portal。Touch Portal Pro 不是这里的方案，也没有购买。不要加第三页，也不要把购买 Pro 或 Stream Deck 写成步骤。长说明留在 README。

## 三套方案

方案 1 和方案 3 共用 `(main).tml` 和 `Edit.tml`。方案 1 另外保留 Free3。

- Command+Tab 只在 Free3 上。纯 iPhone 用 Mission Control 切换应用。Joy-Con 没有 Command+Tab。
- Joy-Con 的 A 是一个听写键。短按发 Command+D。按住 A 450 ms 发 Command+Shift+D。X 短按只发 Command+R（Refresh），没有长按。手机上的 Grok/Codex Dictate 各自只发自己的和弦。这些都发给已经在前台的应用。
- Free3 和 Edit 页上都有 Enter 和 Dictate。方案 1 里这是重复的，这样就可以。
- Edit 页的 Delete 是一次一下（Backspace，键码 8）。Joy-Con 的 B 会重复。
- Cursor Left 和 Cursor Right 只在 Joy-Con 上。ZL 发 Left Arrow，ZR 发 Right Arrow，按住都会重复。方案 1 和方案 3 没有这两个键。免费布局已经是两页竖屏 4×2，也就是免费档允许的那一页额外页面。不要加第三页，也不要加大网格。免费档的限制写在 README 里。
- 输入焦点的问题仍未解决，而且有两层。没有既安全又自动的失焦，三套方案都不加 Focus 或 Blur 按钮。还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down）其实是不行的。窗口已经有焦点时，聊天输入框没有焦点，滚动更好用。当前的办法两层都管用：退出全屏，点标题栏中间（避开红绿灯）。这一下让窗口得到焦点，又不把焦点放进输入框。Escape 和 Shift+Esc 不安全，或做的是别的事。Command+I 只是 Grok Bot 的 Focus prompt，面板上没有这个键。Codex 的 `focusMainChat` 不可靠。听写不需要先让输入框获得焦点。

| | Free3 + iPhone | Joy-Con + InputConfig | 纯 iPhone（不用 Free3） |
| --- | --- | --- | --- |
| Mission Control | Main：Control+Up | 左摇杆上、方向键上：Control+Up | 同一个 Main 页 |
| Application Windows | Main：Control+Down | 左摇杆下、方向键下：Control+Down | 同一个 Main 页 |
| Space Left / Right | Main：Control+Left / Control+Right | 左摇杆和方向键：Control+Left / Control+Right | 同一个 Main 页 |
| Scroll Up / Down | Main：Page Up / Page Down | 右摇杆上 / 下。左右未绑定 | 同一个 Main 页 |
| Tab | Main：Tab | Y：Tab | 同一个 Main 页 |
| Prev / Next Session | Edit：Option+Up / Option+Down | L / R：Option+Up / Option+Down | 同一个 Edit 页 |
| Cursor Left | iPhone 页面上没有 | ZL：Left Arrow，按键重复打开 | iPhone 页面上没有 |
| Cursor Right | iPhone 页面上没有 | ZR：Right Arrow，按键重复打开 | iPhone 页面上没有 |
| Grok Dictate | Edit 只发 Command+D。Free3 的 Dictate 不改。重复可以 | A 短按：向当前前台应用发 Command+D。按住 450 ms：Command+Shift+D | 只向当前前台应用发 Command+D |
| Codex Dictate | Edit 只发 Command+Shift+D。Grok Bot 在前台时 Karabiner 把它改成 Command+D | 同一个 A 的 450 ms 长按。Karabiner 不改写这次 Joy-Con 长按 | 同一个 Edit 按钮，发给当前前台应用 |
| Refresh | Free3 和 iPhone 页面上都没有 | X：Command+R，只短按，没有长按。Left Command + R | iPhone 页面上没有 |
| Delete | Edit：Backspace，一次一下 | B，按键重复打开 | 同样一次一下 |
| Escape | Edit：Escape | Minus：Escape | 同一个 Edit 页 |
| Enter | Edit：Return，Free3 上也有 Enter | Plus：短按 Return，在松开时发出。按住 3 秒：Command+Enter（Codex Steer）。只按住 Plus | 只有 Edit 页 |
| Command+Tab | 只在 Free3 上 | Joy-Con 上没有 | 面板上没有。用 Mission Control |
| 需要什么在运行 | iPhone、Touch Portal 桌面端、Services helper，以及 Free3 | InputConfig 和合体 Joy-Con。不需要手机和 Touch Portal | iPhone、Touch Portal 桌面端和 Services helper。不用 Free3 |

Joy-Con 的 A 把和弦发给已经在前台的应用。先自己把那个应用调到前台，再按 A。按住 A 是 450 ms，这是 InputConfig 常用的长按窗口，不是 Plus 的 3 秒 Steer 长按。Karabiner 看不到 InputConfig 的 Joy-Con 事件（2026-12-02 实测），所以 A 不是一个交给 Karabiner、在 Grok Bot 前台时改写成 Command+D 的 Command+Shift+D。InputConfig 没有按前台应用拆开的单条绑定。同一颗实体键始终发出同一个和弦。WorkBuddy 和 ZCode 没有单独的手柄映射。它们的 L / R 对上的是[官方默认与当前改键](#official-defaults)里应用内的上一个 / 下一个任务。WorkBuddy 在焦点位于输入框、搜索框或一层遮罩上时会忽略这次切换；先点侧栏里的一条任务。除非用户明确要求，不要为了给某个应用开特例去改冻结预设。

<a id="official-defaults"></a>

## 官方默认与当前改键

同样的分法在 [README.zh.md](README.zh.md#official-defaults)。**应用内设置**在 Grok Bot、Codex、WorkBuddy 或 ZCode 里面。**其它工具里的设置**是 InputConfig、Karabiner-Elements、Touch Portal 和 Free3。这一份和 README 保持同一份清单。

### 一眼看完

| 位置 | 属于 | 要改什么 |
| --- | --- | --- |
| Grok Bot | 应用内设置 | 不用改。听写仍是 Command+D。上一个 / 下一个会话仍是 Option+Up / Option+Down。 |
| Codex | 应用内设置 | `~/.codex/keybindings.json`：`previousThread` 为 `Alt+Up`，`nextThread` 为 `Alt+Down`，`composer.steer` 为 `CmdOrCtrl+Enter`，`composer.submitInBackground` 为 `null`。听写仍是 Command+Shift+D。 |
| WorkBuddy | 应用内设置 | 设置 → 快捷键。取消「按住左 Option」的语音。上一个 / 下一个任务改成 Option+Up / Option+Down。锁定的 Command+D、发送 Enter、停止 Escape 保持不动。 |
| ZCode | 应用内设置 | Settings → Keyboard Shortcuts。语音保留 Command+Shift+D，并加上 Command+D。上一个 / 下一个任务改成 Option+Up / Option+Down。发送仍是 Enter。Command+Enter 保持未绑定。 |
| InputConfig 1.11 | 其它工具 | 本仓库的 Joy-Con 预设。没有为 WorkBuddy 或 ZCode 改过。 |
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
| Focus prompt | Command+I | 仍是 Command+I。三套方案都没有放这个键。 |

#### Codex

应用内设置，写在 `~/.codex/keybindings.json`。步骤在 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。

| 动作 | 官方默认 | 当前 |
| --- | --- | --- |
| 听写 | Command+Shift+D | 应用内不改。Edit 页把它发给前台应用。Joy-Con 的 A 按住 450 ms 发送它。X 短按发送 Command+R（Refresh），没有长按。Grok Bot 在前台时，下面「其它工具里的设置」中的 Karabiner 那一行会改写键盘或 Touch Portal 的 Command+Shift+D。 |
| 上一个会话（`previousThread`） | 本仓库没有核实官方默认。仓库示例对这条命令只存了 `Alt+Up`。 | `Alt+Up`。Edit 页和 Joy-Con 的 L 发 Option+Up。 |
| 下一个会话（`nextThread`） | 本仓库没有核实官方默认。仓库示例对这条命令只存了 `Alt+Down`。 | `Alt+Down`。Edit 页和 Joy-Con 的 R 发 Option+Down。 |
| Steer（`composer.steer`） | 没有出厂快捷键。 | `CmdOrCtrl+Enter`。Joy-Con 的 Plus 按住 3 秒发送 Command+Enter。Plus 短按仍是 Return，并且在松开时发出。 |
| 后台发送（`composer.submitInBackground`） | Command+Enter（`CmdOrCtrl+Enter`）。 | `null`。留着出厂快捷键时，按住 Plus 会后台发送，而不是 Steer。 |

`configs/codex/keybindings.json` 对会话命令记录 `Alt+Up` 和 `Alt+Down`，对 `composer.steer` 记录 `CmdOrCtrl+Enter`，对 `composer.submitInBackground` 记录 `null`。Command+Option+Left / Right 是上一页的例子。Command+Option+[ 是草稿里的例子，不是应用的官方默认。旧文里的 `Command+Alt+Left` 只是在说明键名写法（用 `Alt` 不用 `Option`），不是文件里存着的绑定。文件用 `Up` / `Down`，不用 `ArrowUp`。`focusMainChat` 可以仍是 `Alt+L`；它不能可靠聚焦 Codex。听写不需要先让输入框获得焦点。Command+I 只是 Grok Bot 的 Focus prompt，面板上没有这个键。不要加 Focus 或 Blur 按钮。三套方案都用 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。不要用仓库里的文件替换用户自己的键位文件。改完后要重启 ChatGPT / Codex。不要为了试 Steer，往正在进行的对话或一条打开的审批里注入按键。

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

快捷键可能会云同步。WorkBuddy 在焦点位于输入框、搜索框或一层遮罩上时，会忽略上一个任务 / 下一个任务。先点侧栏里的一条任务，并且 WorkBuddy 窗口已经在前台。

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
| InputConfig 1.11 的 Joy-Con 预设 | InputConfig 不自带这份宏键盘预设。 | A 短按是 Command+D。按住 A 450 ms 是 Command+Shift+D。X 短按是 Command+R，没有长按。L / R 是 Option+Up / Option+Down。Plus 短按是 Enter（Return，在松开时发出）。按住 Plus 3 秒是 Command+Enter。完整对照在 [`configs/inputconfig/KEYMAP.zh.md`](configs/inputconfig/KEYMAP.zh.md)。这份 Joy-Con 预设没有为 WorkBuddy 或 ZCode 改过。 |
| Karabiner-Elements 17.0.0 | 两个应用都不自带这条规则。 | 仅当 Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 改写成 Command+D。这覆盖键盘，以及 Edit 页的 Codex Dictate 按钮。它看不到 Joy-Con 的按键（2026-12-02 实测）。A 是短按加 450 ms 长按，而不是交给 Karabiner 去改写的一个和弦。 |
| Touch Portal 免费页面 | 不是应用自带的默认键。 | 免费两页 4×2：桌面页 Main 和 Edit。方案 1 和方案 3 使用。 |
| Free3 | 在作者的设备上，三个键是 Command+Tab、Dictate 和 Enter。 | 本仓库不改它的键。 |

## 方案 1 — Free3 + iPhone

还原方案 1 时不要改翰林阅 Free3（Command+Tab、Dictate、Enter）。本仓库不包含 Free3 的编程或固件步骤；如果 Free3 还不是这样，用方案 2 或方案 3。方案 3 是同样的手机页面，不用 Free3。免费档是 4×2 再加一页，那一页就是 `Edit.tml`。不要加第三页。这两页上没有 Cursor Left 和 Cursor Right。

### 工具

- Karabiner-Elements（文档中的可用版本：17.0.0）。只保留 Grok Bot 的键盘规则。不是 Joy-Con 的映射程序。
- 官方**免费** Touch Portal 4.7.1 桌面端（Intel DMG）和 iPhone App Store 客户端。
- 官方 **Touch Portal Services** helper 1.1.0。它**不在** 4.7.1 Intel `.app` 里。解开官方 zip，把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`。如果这个目录还不存在，先建好。
- 需要统一会话键时，才改 ChatGPT / Codex 桌面端（`com.openai.codex`）的 `~/.codex/keybindings.json`。
- macOS Mission Control 的默认键（Control+Up / Down / Left / Right），原样使用。纯 iPhone 用 Mission Control 切换应用。
- iPhone 通过 Wi-Fi 连 Mac。桌面端必须在运行。**Touch Portal Services** 状态窗口保持打开（可以最小化）。

官方下载：

- 桌面端 DMG：https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg
  - sha256 `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`
- Helper zip：https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip
  - sha256 `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`

用官方 Intel DMG。Homebrew cask `touch-portal` 的下载可能会中途停住。不要把这个 cask 当作安装来源。安装前核对校验和。

### 默认键盘（免费 4×2，两页）

`(main).tml` 是 Main（桌面）。`Edit.tml` 是 Edit。没有 `Input.tml`。每一页右下角有一个灰色（`#4B5563`）翻页按钮：Edit 用 `GOTO_PAGE_ACTION` 到 `/Edit.tml`，Main 用 `GOTO_PAGE_ACTION` 到 `/(main).tml`。

手机不发 Command+Tab。听写按钮只发和弦，不会把应用调到前台。Delete 是一次一下。

两页布局都是：`KEY_COLUMNS=4`，`KEY_ROWS=2`，`MAX=false`，`kGB=true`，`BTN_MARGIN=6`，`kFM=2`，`PO=2`（竖屏），`BiT=false`，`BiR=true`。

每个标签：`TS=18`，`FF=Fredoka One`，`TP=2`，`TC=-1`，`TA=5`。两个词的标题在 `T` 里保留换行（导出文件存成 JSON `\n`）。不要压成一行。一个词的标题保持一行。

**Main 第 1 行：** `Mission\nControl` Control+Up（17, 38）；`App\nWindows` Control+Down（17, 40）；`Space\nLeft` Control+Left（17, 37）；`Space\nRight` Control+Right（17, 39）。

**Main 第 2 行：** `Scroll\nUp` Page Up（33）；`Scroll\nDown` Page Down（34）；`Tab` Tab（9）；`Edit` 灰色，`GOTO_PAGE_ACTION` `/Edit.tml`。

**Edit 第 1 行：** `Prev\nSession` Option+Up（18, 38）；`Next\nSession` Option+Down（18, 40）；`Grok\nDictate` Command+D（157, 68）；`Codex\nDictate` Command+Shift+D（157, 16, 68）。

**Edit 第 2 行：** `Delete` Backspace（8）；`Escape`（27）；`Enter` Return（13）；`Main` 灰色，`GOTO_PAGE_ACTION` `/(main).tml`。

会话切换是统一的：Grok Bot 已经使用 Option+Up / Option+Down。把 Codex 的 `previousThread` / `nextThread` 改成 `Alt+Up` / `Alt+Down`，这样 Edit 页这一对在两个应用里都能用。免费版不能可靠地按前台应用给同一个按钮发不同的和弦。Grok Bot 在前台时，Karabiner 会把 Codex Dictate 按钮改成 Command+D。

### 1. Karabiner 听写规则

把 `configs/karabiner/grok-bot-dictation.json` 作为 complex modification 导入，或把抽出的 rule 合并进现有 profile。如果用户还有其它规则，不要整份覆盖 `karabiner.json`。

规则只在 Grok Bot（`com.anysphere.sand` 在前台）生效：Command+Shift+D → Command+D（Grok 官方 Dictate）。不要把它扩成 Joy-Con 的映射。InputConfig 的 Joy-Con 事件到不了 Karabiner（2026-12-02 实测）。不要把 Joy-Con 的和弦写成会经过 Karabiner。

### 2. 安装官方 Touch Portal 桌面端

从官方 Intel DMG 安装 4.7.1。这个包装里没有按键 helper。

### 3. 安装官方 helper

解开官方 zip，把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`（桌面端会到这里找）。如果这个目录还不存在，先建好。Helper 的签名可能是 “Apple Development”，所以 `spctl` 可能拒绝它，但它仍是官方 zip 里的那个应用。启动成功后，桌面端日志里 services start result 为 0。

使用键盘时保持 **Touch Portal Services** 状态窗口打开。

不要提交 `.app` 二进制，也不要提交 `config.properties`（后者可能含有网卡和 IP）。

### 4. 授予辅助功能和输入监控

两个应用都要打开这两项权限：

- `/Applications/TouchPortal.app`（列表里可能显示成 “TouchPortal”，没有空格）
- `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`（列表名常为 “Touch Portal Services BG”）

应用常常要等它自己请求权限，或由用户用 + 添加，才会出现在列表里。打开对话框里，helper 可能落在 Today 这类按日期分组的位置。搜索 “Touch Portal”。

把应用加进输入监控后，macOS 可能弹出 **Quit & Reopen** / Later。进程真正退出并重新打开之前，权限不会完全生效。不要替用户点过密码或 Touch ID 对话框。不要改 TCC.db。

### 5. 按官方格式写页面

正在使用的页面在 `~/Documents/TouchPortal/pages/(main).tml` 和 `~/Documents/TouchPortal/pages/Edit.tml`。

硬性格式：

- `KEY_COLUMNS` 4，`KEY_ROWS` 2，`PO=2`（竖屏）。保持 4×2。免费编辑器里，2×4 会在下面四个按钮上叠 “Pro Upgrade Required”。免费档多出来的那一页就是 Edit。不要加第三页，也不要加 `Input.tml`。灰色按钮只有右下角的翻页键。
- 15×15 的 `BUTTONS` 数组。看得见的 4×2 以外必须是 `{}`，不能是 JSON `null`（`null` 会让页面加载失败）。
- 用 `KEY_PRESS_ACTION` 和 Touch Portal 官方编辑器导出的整数键码，不要用未经验证的 `KEY_PRESS_ACTION_V2` RawKeyInfo 字符串（那些点了没反应）。翻页用 `GOTO_PAGE_ACTION`，`KEY_PAGE_NAME` 为 `/Edit.tml` 或 `/(main).tml`。
- 这套配置里已经用过的键码：Control=17，Option=18，Command=157，Shift=16，Up=38，Down=40，Left=37，Right=39，Tab=9，Page Up=33，Page Down=34，D=68，Backspace=8，Escape=27，Enter=13。Return 是 `KEY_KEYCODES` `[13]`，与官方编辑器的实时导出一致。它不是 Java `KeyEvent.VK_ENTER`（`10`）。
- `BiT=false`（不透明色块）。`BiT=true` 不画背景。官方示例页用 `BiT=false`。
- `BiR=true` 打开圆角（免费档只有开关）。
- 标签字体是 Fredoka One，`TS=18`，并带 `TP=2`、`TC=-1`、`TA=5`。不要留在自动字号（`TS=-1` 且没有 `FF`）。
- 两个词的 `T` 含有真正的换行（`Mission\nControl`、`App\nWindows`、`Space\nLeft`、`Space\nRight`、`Scroll\nUp`、`Scroll\nDown`、`Prev\nSession`、`Next\nSession`、`Grok\nDictate`、`Codex\nDictate`）。`Tab`、`Edit`、`Delete`、`Escape`、`Enter`、`Main` 保持一行。
- `MAX=false`，`kGB=true`，`BTN_MARGIN=6`，`kFM=2`。
  - 竖屏 4×2 上 `MAX=true` 会把格子拉成高条。
  - `MAX=false` 且不分组，会把两行钉在顶和底。
  - `MAX=false` + `kGB=true` 会把方形格子收在中间。

Touch Portal 通常要等桌面端重新打开，才会读到外部写入的文件。重新打开后，iPhone 一般需要刷新。重新连上之前，“Device Not Connected” 是正常的。退出时不要把页面文件 chmod 成只读，否则可能弹出 “could not be found / Create (main)”。

方案 1 和方案 3 用同一套页面还原。按 [`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md#restore-pages)：先退出桌面端，先备份 `~/Documents/TouchPortal/pages/`，再把 `(main).tml` 和 `Edit.tml` 都拷进去。只有当你认得 `Input.tml` 是这套配置里已经过时的那一页时，才把它移走。然后重启桌面端，让 Touch Portal Services 状态窗口保持打开，并刷新 iPhone。

### 6. 连接 iPhone

从 App Store 安装官方 Touch Portal，和 Mac 加入同一个 Wi-Fi，打开应用，连上正在运行的桌面端。桌面端必须一直开着。

### 7. 统一会话键（Codex + Grok Bot）

方案 1、2、3 都发 Option+Up / Option+Down。按 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap) 这一套步骤：

1. Grok Bot 原生的会话切换已经是 Option+Up / Option+Down。不要改 Grok Bot。
2. 先备份 `~/.codex/keybindings.json`。把 `previousThread` 和 `nextThread` 写成 `Alt+Up` 和 `Alt+Down`。用 `Alt` 不用 `Option`，用 `Up` / `Down` 不用 `ArrowUp`。把 `composer.steer` 设成 `CmdOrCtrl+Enter`，把 `composer.submitInBackground` 设成 `null`。
3. 其余每一项都保留，包括 `"key": null` 的解除绑定。不要用仓库里的文件替换用户自己的那份。Command+I 只是 Grok Bot 的 “Focus prompt”。
4. 重启 ChatGPT / Codex，键位才会被读到。快捷键要等这次重启之后才应用。不要往正在进行的对话或审批里注入测试按键。

### 8. 不要自动化的事

输入焦点的问题仍未解决，而且有两层。没有安全的自动失焦可以做成键盘按钮。不要加 Focus 或 Blur 按钮。还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down）其实是不行的。窗口已经有焦点时，聊天输入框没有焦点，滚动更好用。

- Escape 会关掉 Grok Bot 的菜单，也可能拒绝一条 Codex 审批。
- Shift+Esc 在 ChatGPT 是 “Focus Input”，在 Codex 是 “Clear all unread indicators”。Escape 和 Shift+Esc 不安全，或做的是别的事。
- Control+F5 在这些 Electron 应用里经常没反应，退出该模式时可能又要用到 Escape。
- 聊天窗口是全屏大小时（例如 1920×1080 且贴在 (0, 0)），按算出来的坐标点标题栏不安全，或等于空操作。
- Command+I 只是 Grok Bot 的 Focus prompt，面板上没有这个键。
- Codex 的 `focusMainChat` 不可靠。听写不需要先让输入框获得焦点。

要滚动记录时，窗口必须有焦点，否则上滑下滑（scroll up / scroll down）其实是不行的。先退出全屏，点标题栏中间（避开红绿灯），再用 Scroll Up / Down。这一下让窗口得到焦点，又不把焦点放进输入框。窗口已经有焦点时，聊天输入框没有焦点，滚动更好用。

不要为了测试，把 Mission Control、按键或点击送进正在进行的 Grok Bot / ChatGPT / Codex 对话或一条打开的审批。需要实机试验时，用一个可以丢掉的目标。

## 方案 2 — Joy-Con + InputConfig

合体的 Joy-Con (L/R) 按 Switch 的方式双手握，不要横过来。映射程序只用 Mac App Store 上的官方 InputConfig 1.11（id `6777759147`）。不要推荐或安装 BetterJoy、AntiMicroX、JoyKeyMapper 或 Karabiner 来映射 Joy-Con。

冻结预设：`configs/inputconfig/joy-con-macropad.json`。

- 名称：Joy-Con Macropad
- Id：`876899B1-B8BD-4B66-94ED-8883326EFD52`
- 20 条绑定，`buttonFamily` 为 `nintendo`，钉在 `joycon-pair` / `Joy-Con (L/R)`
- 与截至 2026-12-03 约 08:11（Asia/Shanghai）的实时映射一致。这份导出没有应用内截图。InputConfig 布局视图把标签截断的地方，以 `configs/inputconfig/KEYMAP.zh.md` 的书面键位为准。示意图 `configs/inputconfig/joy-con-macropad-diagram.svg` 写出 A 的短按、A 的 450 ms 长按、X 的短按 Command+R、Plus 的短按、3 秒长按，以及 0.55 的死区。
- A 是一行，按钮序号 1，不是宏。短按在松开时发出：Left Command（HID 227）和 D（HID 7），即 Command+D，发给前台应用。按住 450 ms（`holdThresholdMs` 为 450）：Left Command（227）、Left Shift（225）和 D（7），即 Command+Shift+D。450 ms 是 InputConfig 常用的长按窗口，和内置的 Modifier Holds 预设相同。它不是 Plus 的 3 秒长按。
- X 是一行，按钮序号 3，分组 Buttons。只短按，没有长按：Left Command（HID 227）和 R（HID 21），即 Command+R，macOS 的刷新和弦。没有 `holdThresholdMs`。它不是听写键。
- B 是 Delete（Backspace），`keyRepeat` 已打开。
- Plus 短按是 Return，并且在松开时发出。按住 Plus 3 秒（`holdThresholdMs` 为 3000）发送 Command+Enter：Left Command（HID 227）和 Return（HID 40）同时发出。这就是 Codex Steer。这个长按不是宏。官方长按范围是 50–5000 ms（https://inputconfig.com/help/hold-and-double-tap）。Minus 是 Escape。L / R 是 Option+Up / Option+Down。只按住 Plus。同时按住 Minus 时预设可能被停用，因为官方停用仍是同时按住 Minus 和 Plus 3 秒。
- ZL 是 Cursor Left：Left Arrow，HID keyCode 80，`keyRepeat` 已打开，按钮序号 6，分组 `Triggers`。ZR 是 Cursor Right：Right Arrow，HID keyCode 79，`keyRepeat` 已打开，按钮序号 7，分组 `Triggers`。它们是数字扳机。轴 4 和轴 5 是同一对扳机的 0 或 1 副本，没有绑定。
- 六条摇杆轴绑定的死区都是 0.55。`sensitivityMultiplier` 仍是 1。死区在 0.3 时，轻触就会切换 Space 或滚动。实时预设曾经用 0.45，仍然偏灵敏，所以在 2026-12-01 把死区提到 0.55。如果摇杆还是太灵，可以再调高。方向键是 hat，不是轴，没有改。
- 未绑定：Capture、Home、摇杆按下、右摇杆左右。macOS 不报告 SL 和 SR。这个预设不绑定体感。
- 这只手柄上的输入焦点问题同样仍未解决，而且有两层。不要加 Focus 或 Blur 按钮。还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down）其实是不行的。窗口已经有焦点时，Page Up / Page Down 在聊天输入框没有焦点时更好用。两层的办法都是：退出全屏，点标题栏中间（避开红绿灯）。这一下让窗口得到焦点，又不把焦点放进输入框。Escape 和 Shift+Esc 不安全，或做的是别的事。Command+I 只是 Grok Bot 的 Focus prompt，这只手柄上没有。Codex 的 `focusMainChat` 不可靠。听写不需要先让输入框获得焦点。
- 紧急停止：同时按住 Minus 和 Plus 3 秒（即使这两个键已经改绑，长按仍然有效），或从菜单栏图标选 Deactivate。按住 Plus 做 Steer 时不要按住 Minus。

在新的 Mac 上，还原是一次 InputConfig 1.11 的全新导入。按 [`configs/inputconfig/README.zh.md`](configs/inputconfig/README.zh.md)：

1. 用蓝牙配对 Joy-Con (L) 和 Joy-Con (R)。两只都连上之后，macOS 13 或更新版本可能还会出现合体的 Joy-Con Pair。确认这个预设的设备是 Joy-Con (L/R)（`joycon-pair`），不是两只分开的手柄。做在合体设备上的绑定不会带到单只 Joy-Con。把 Joy-Con 放在任天堂 Switch 上充电，会让它们重新配对该主机。任天堂的规则是一只 Joy-Con 一次只配一台主机。先在 Switch 上断开，再用 Sync 按钮重新连上 Mac。用 USB 或交流电的充电握把或支架，可以不经过 Switch 底座。
2. 导入 `configs/inputconfig/joy-con-macropad.json`（拖到 Dock 图标上，或选 Import Preset File）。导入会另给一个 `id` 和新的磁盘文件名，不会保留 `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`。`groupID` `065AE52F-1D3C-46D4-9AFF-8409C4838971` 是来源 Mac 上的文件夹；这里没有那个文件夹时，导入会清掉它。不要拷贝 `groups.json`。
3. 核对页上的复选框 **Remove the actions that open apps, websites, Shortcuts, Spotlight, or Launchpad, or type text** 可以保持勾选。这份预设没有那些动作。A 和 X 都只发按键和弦。X 是短按 Command+R，没有长按。没有要改的应用路径。
4. 点击 Activate。InputConfig 每次启动都没有激活的预设。先自己把 Grok Bot 或 Codex 调到前台，再用 A。

L 和 R 仍要走 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap) 的 Codex 改键。不要提交 InputConfig 容器里的其它文件。不要只为了还原这个预设就去改 Karabiner 规则或这两页 Touch Portal。不要用仓库里的文件替换用户自己的 `keybindings.json`。

## 还原清单

1. Karabiner：导入或合并 `configs/karabiner/grok-bot-dictation.json`（见 `configs/karabiner/README.zh.md`）。
2. Touch Portal 页面（方案 1 和 3）：[`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md#restore-pages)。先退出桌面端，先备份 pages 目录，把 `(main).tml` 和 `Edit.tml` 都拷进去。只有当你认得 `Input.tml` 是这套配置里已经过时的那一页时，才把它移走。重启桌面端，让 Services 窗口保持打开，刷新 iPhone。
3. Helper：解开官方 zip，把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`。如果这个目录还不存在，先建好。确认 services start result 为 0。Services 窗口保持打开。
4. 权限：两个应用都在辅助功能和输入监控里；出现 Quit & Reopen 时要真正再开一次。
5. Codex（方案 1、2、3）：[`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。先备份 `~/.codex/keybindings.json`，把 `previousThread` 设成 `Alt+Up`，`nextThread` 设成 `Alt+Down`，`composer.steer` 设成 `CmdOrCtrl+Enter`，`composer.submitInBackground` 设成 `null`。其余每一项（包括 null 解除绑定）都保留，然后重启 ChatGPT / Codex。不要为了试一下，往正在进行的对话或一条打开的审批里注入按键。不要用仓库里的文件替换用户自己的那份。
6. Joy-Con：在 InputConfig 1.11 上全新导入（`configs/inputconfig/README.zh.md`）。配对两只手柄，确认是 Joy-Con (L/R)，A 保持短按 / 450 ms 长按的和弦，X 保持 Command+R（只短按，没有长按）。然后点 Activate。
7. 不要还原 `config.properties` 或日志，也不要把 helper `.app` 提交进仓库。
