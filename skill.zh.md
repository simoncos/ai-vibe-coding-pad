---
name: mac-control-pad
description: >
  可选的 agent skill。覆盖三套已落地的 Mac 控制面板：翰林阅 Free3
  加官方免费两页 Touch Portal 键盘、同一套键盘但不使用 Free3，以及
  官方 InputConfig 1.11 上的双手 Joy-Con 宏键盘。用于还原其中一套、
  Karabiner 的 Grok Bot 听写规则，或 Codex 的会话键。给人读的文档是
  README.zh.md 和 README.md。不要把 Karabiner 当作 Joy-Con 的映射程序。
---

**English:** [skill.md](skill.md)

# Mac 控制面板（可选的 agent skill）

本文件是可选的 agent skill，和给人读的 README 分开。人应该从 [README.zh.md](README.zh.md) 或 [README.md](README.md) 读起。

配置、安装流程和这份 skill 使用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。复制到别的项目之前，保留 README 里的署名：注明 Simon（GitHub: simoncos），链接到 https://github.com/simoncos/mac-control-pad，链接到许可协议，说明改了什么，并且不要暗示作者认可了你的用法。

配套配置在 `configs/` 下。

截至 2026-11-29，Joy-Con 是 Joy-Con 和 Free3 + iPhone 这两套里当时更好的一套。第三套是纯 iPhone、不用 Free3，用的是同样的两页 Touch Portal。三套都保留。不要把 Stream Deck 或 Touch Portal Pro 加进来；它们考虑过，没有购买。

## 三套方案

方案 1 和方案 3 共用 `(main).tml` 和 `Edit.tml`。方案 1 另外保留 Free3。

- Command+Tab 只在 Free3 上。纯 iPhone 用 Mission Control 切换应用。Joy-Con 没有 Command+Tab。
- Joy-Con 的 A/X 会打开应用，等 400 ms，再发和弦。手机上的 Grok/Codex Dictate 只发和弦，不会把应用调到前台。
- Free3 和 Edit 页上都有 Enter 和 Dictate。方案 1 里这是重复的，这样就可以。
- Edit 页的 Delete 是一次一下（Backspace，键码 8）。Joy-Con 的 B 会重复。
- 手机上的滚动在聊天输入框没有焦点时更好用。

| | Free3 + iPhone | Joy-Con + InputConfig | 纯 iPhone（不用 Free3） |
| --- | --- | --- | --- |
| Mission Control | Main：Control+Up | 左摇杆上、方向键上：Control+Up | 同一个 Main 页 |
| Application Windows | Main：Control+Down | 左摇杆下、方向键下：Control+Down | 同一个 Main 页 |
| Space Left / Right | Main：Control+Left / Control+Right | 左摇杆和方向键：Control+Left / Control+Right | 同一个 Main 页 |
| Scroll Up / Down | Main：Page Up / Page Down | 右摇杆上 / 下。左右未绑定 | 同一个 Main 页 |
| Tab | Main：Tab | Y：Tab | 同一个 Main 页 |
| Prev / Next Session | Edit：Option+Up / Option+Down | L / R：Option+Up / Option+Down | 同一个 Edit 页 |
| Grok Dictate | Edit 只发 Command+D。Free3 的 Dictate 不改。重复可以 | A 打开 Grok Bot，等 400 ms，发 Command+D | 只发 Command+D。不调到前台 |
| Codex Dictate | Edit 只发 Command+Shift+D。Grok Bot 在前台时 Karabiner 把它改成 Command+D | X 打开 ChatGPT.app，等 400 ms，直接发 Command+Shift+D | 同一个 Edit 按钮。不调到前台 |
| Delete | Edit：Backspace，一次一下 | B，按键重复打开 | 同样一次一下 |
| Escape | Edit：Escape | Minus：Escape | 同一个 Edit 页 |
| Enter | Edit：Return，Free3 上也有 Enter | Plus：Return | 只有 Edit 页 |
| Command+Tab | 只在 Free3 上 | Joy-Con 上没有 | 面板上没有。用 Mission Control |
| 需要什么在运行 | iPhone、Touch Portal 桌面端、Services helper，以及 Free3 | InputConfig 和合体 Joy-Con。不需要手机和 Touch Portal | iPhone、Touch Portal 桌面端和 Services helper。不用 Free3 |

Joy-Con 的 A 总会打开 Grok Bot，所以 Codex 在前台时按 A 会先切换应用，再开始 Grok Bot 听写。这是有意的。如果 Grok Bot 因为上半部分被点过而失焦，A 不一定能把它带回前台。即使应用已经在前台，A 和 X 也会等大约 0.4 秒。Karabiner 可能看不到 InputConfig 的合成按键，所以 A 和 X 直接发应用自己的和弦。除非用户明确要求，不要为了「修掉」这些点去改冻结预设。

## 官方默认与当前改键

| | 官方默认 | 本仓库里的当前值 |
| --- | --- | --- |
| Grok Bot Dictate | Command+D。应用内不能改。 | 仍是 Command+D。Joy-Con 的 A 在打开 Grok Bot 之后发送它。 |
| Grok Bot Focus prompt | Command+I | 仍是 Command+I。三套方案都没有放这个键。 |
| Grok Bot 会话切换 | Option+Up / Option+Down | 未改。Touch Portal 和 Joy-Con 的 L/R 发的就是这组键。 |
| Codex Dictate | Command+Shift+D | 仍是 Command+Shift+D。Edit 页只发它，不打开应用。Joy-Con 的 X 在打开 ChatGPT.app 之后发送它。 |
| Codex `previousThread` | Command+Option+Left（键位文件里写成 `Command+Alt+Left`）。更早的一版 Touch Portal 页面发的是这个键。当前 Edit 页发 Option+Up。 | `Alt+Up` |
| Codex `nextThread` | Command+Option+Right（`Command+Alt+Right`） | `Alt+Down` |
| Karabiner 17.0.0 | 两个应用都不自带这条规则。 | 未改：仅当 `com.anysphere.sand` 在前台时，Command+Shift+D → Command+D。这会作用在键盘和 Edit 页的 Codex Dictate 上，不会作用在 Joy-Con 上。 |
| Touch Portal 页面 | 不是应用自带的默认键。 | 免费两页 4×2：桌面页 Main 和 Edit。 |

不要把 Command+Option+[ 记成 Codex 的官方默认。那个和弦只在旧版 `configs/codex/README.md` 里多写过一次，不在 `configs/codex/keybindings.json` 里。键位文件用 `Alt` 而不是 `Option`，用 `Up` / `Down` 而不是 `ArrowUp`。`focusMainChat` 可以仍是 `Alt+L`；它不能可靠聚焦 Codex。不要加 Focus 按钮。

## 方案 1 — Free3 + iPhone

还原方案 1 时不要改翰林阅 Free3（Command+Tab、Dictate、Enter）。方案 3 是同样的手机页面，不用 Free3。免费档是 4×2 再加一页，那一页就是 `Edit.tml`。不要加第三页。除非用户明确要求，不要购买 Pro。

### 工具

- Karabiner-Elements（文档中的可用版本：17.0.0）。只保留 Grok Bot 的键盘规则。不是 Joy-Con 的映射程序。
- 官方**免费** Touch Portal 4.7.1 桌面端（Intel DMG）和 iPhone App Store 客户端。
- 官方 **Touch Portal Services** helper 1.1.0。它**不在** 4.7.1 Intel `.app` 里。从官方 updater zip 安装。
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

规则只在 Grok Bot（`com.anysphere.sand` 在前台）生效：Command+Shift+D → Command+D（Grok 官方 Dictate）。不要把它扩成 Joy-Con 的映射。InputConfig 的合成按键可能到不了 Karabiner。

### 2. 安装官方 Touch Portal 桌面端

从官方 Intel DMG 安装 4.7.1。这个包装里没有按键 helper。

### 3. 安装官方 helper

解开官方 updater zip，把 `Touch Portal Services BG.app` 装到 `~/Documents/TouchPortal/exec/`（桌面端会到这里找）。Helper 的签名可能是 “Apple Development”，所以 `spctl` 可能拒绝它，但它仍是官方 zip 里的那一份。启动成功后，桌面端日志里 services start result 为 0。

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
- 用 `KEY_PRESS_ACTION` 加 Java `KeyEvent` 整数键码，不要用未经验证的 `KEY_PRESS_ACTION_V2` RawKeyInfo 字符串（那些点了没反应）。翻页用 `GOTO_PAGE_ACTION`，`KEY_PAGE_NAME` 为 `/Edit.tml` 或 `/(main).tml`。
- 已知可用的键码：Control=17，Option=18，Command=157，Shift=16，Up=38，Down=40，Left=37，Right=39，Tab=9，Page Up=33，Page Down=34，D=68，Backspace=8，Escape=27，Enter=13。
- `BiT=false`（不透明色块）。`BiT=true` 不画背景。官方示例页用 `BiT=false`。
- `BiR=true` 打开圆角（免费档只有开关）。
- 标签字体是 Fredoka One，`TS=18`，并带 `TP=2`、`TC=-1`、`TA=5`。不要留在自动字号（`TS=-1` 且没有 `FF`）。
- 两个词的 `T` 含有真正的换行（`Mission\nControl`、`App\nWindows`、`Space\nLeft`、`Space\nRight`、`Scroll\nUp`、`Scroll\nDown`、`Prev\nSession`、`Next\nSession`、`Grok\nDictate`、`Codex\nDictate`）。`Tab`、`Edit`、`Delete`、`Escape`、`Enter`、`Main` 保持一行。
- `MAX=false`，`kGB=true`，`BTN_MARGIN=6`，`kFM=2`。
  - 竖屏 4×2 上 `MAX=true` 会把格子拉成高条。
  - `MAX=false` 且不分组，会把两行钉在顶和底。
  - `MAX=false` + `kGB=true` 会把方形格子收在中间。

Touch Portal 通常要等桌面端重新打开，才会读到外部写入的文件。重新打开后，iPhone 一般需要刷新。重新连上之前，“Device Not Connected” 是正常的。退出时不要把页面文件 chmod 成只读，否则可能弹出 “could not be found / Create (main)”。

还原时把 `configs/touch-portal/(main).tml` 和 `configs/touch-portal/Edit.tml` 都拷进 `~/Documents/TouchPortal/pages/`。如果还留着 `Input.tml`，删掉。然后重启 Touch Portal 桌面端，让 Touch Portal Services 状态窗口保持打开，并刷新 iPhone。

### 6. 连接 iPhone

从 App Store 安装官方 Touch Portal，和 Mac 加入同一个 Wi-Fi，打开应用，连上正在运行的桌面端。桌面端必须一直开着。

### 7. 统一会话键（Codex + Grok Bot）

1. Grok Bot 原生的会话切换是 Option+Up / Option+Down。
2. 编辑 `~/.codex/keybindings.json`（先备份）。命令 id 是短名 `previousThread` 和 `nextThread`。写成 `Alt+Up` 和 `Alt+Down`，不要写成 `Option+ArrowUp`。
3. 不要丢掉已有的 `"key": null` 解除绑定。用不到的 `focusMainChat` 可以留着。Command+I 只是 Grok Bot 的 “Focus prompt”。
4. 重启 ChatGPT / Codex，键位才会被读到。不要往正在进行的对话或审批里注入测试按键。

### 8. 不要自动化的事

没有安全的自动失焦可以做成键盘按钮：

- Escape 会关掉 Grok Bot 的菜单，也可能拒绝一条 Codex 审批。
- Shift+Esc 在 ChatGPT 是 “Focus Input”，在 Codex 是 “Clear all unread indicators”。
- Control+F5 在这些 Electron 应用里经常没反应，退出该模式时可能又要用到 Escape。
- 聊天窗口是全屏大小时（例如 1920×1080 且贴在 (0, 0)），按算出来的坐标点标题栏不安全，或等于空操作。

要滚动记录时，用户可以先退出全屏，点标题栏中间（避开红绿灯），再用 Scroll Up / Down。聊天输入框没有焦点时，滚动更好用。

不要为了测试，把 Mission Control、按键或点击送进正在进行的 Grok Bot / ChatGPT / Codex 对话或一条打开的审批。需要实机试验时，用一个可以丢掉的目标。

## 方案 2 — Joy-Con + InputConfig

合体的 Joy-Con (L/R) 按 Switch 的方式双手握，不要横过来。映射程序只用 Mac App Store 上的官方 InputConfig 1.11（id `6777759147`）。不要推荐或安装 BetterJoy、AntiMicroX、JoyKeyMapper 或 Karabiner 来映射 Joy-Con。

冻结预设：`configs/inputconfig/joy-con-macropad.json`。

- 名称：Joy-Con Macropad
- Id：`876899B1-B8BD-4B66-94ED-8883326EFD52`
- 18 条绑定，`buttonFamily` 为 `nintendo`，钉在 `joycon-pair` / `Joy-Con (L/R)`
- 2026-11-28 约 23:57（Asia/Shanghai）导出
- 应用内图片是 `configs/inputconfig/joy-con-macropad-layout.png`。那里的标签可能被截断。以 `configs/inputconfig/KEYMAP.zh.md` 的书面键位为准。
- A 打开 `/Applications/Grok Bot.app`，等 400 ms，发送 Command+D。这取代了更早的点按 / 长按。不要把点按 / 长按加回去。
- X 打开 `/Applications/ChatGPT.app`，等 400 ms，发送 Command+Shift+D。
- B 是 Delete（Backspace），`keyRepeat` 已打开。
- Plus 是 Return。Minus 是 Escape。L / R 是 Option+Up / Option+Down。
- 未绑定：ZL、ZR、Capture、Home、摇杆按下、右摇杆左右。macOS 不报告 SL 和 SR。这个预设不绑定体感。
- 紧急停止：按住 Minus 和 Plus 3 秒（即使这两个键已经改绑，长按仍然有效），或从菜单栏图标选 Deactivate。

还原：

1. 替换预设文件之前先退出 InputConfig。
2. 把 JSON 拷进 `~/Library/Containers/com.inputconfig.app/Data/Library/Application Support/InputConfig/presets/`。如果正在使用的文件仍是 `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`，就替换那个文件。不要改预设 `id`。
3. 重新打开 InputConfig。
4. 点击 Activate。InputConfig 每次启动都没有激活的预设（导出文件里 `isActive` 为 false）。

不要提交 InputConfig 容器里的其它文件。不要只为了还原这个预设就去改 Karabiner 规则、这两页 Touch Portal 或 `keybindings.json`。

## 还原清单

1. Karabiner：导入或合并 `configs/karabiner/grok-bot-dictation.json`（见 `configs/karabiner/README.zh.md`）。
2. Touch Portal 页面：把 `(main).tml` 和 `Edit.tml` 都拷进 `~/Documents/TouchPortal/pages/`，如果还留着 `Input.tml` 就删掉，重启桌面端，让 Services 窗口保持打开，刷新 iPhone。
3. Helper：如果缺少，把官方 zip 装到 `~/Documents/TouchPortal/exec/`；确认 services start result 为 0；Services 窗口保持打开。
4. 权限：两个应用都在辅助功能和输入监控里；出现 Quit & Reopen 时要真正再开一次。
5. Codex：合并 `configs/codex/keybindings.json`，不要删掉已有的 null 解除绑定，然后重启 ChatGPT / Codex。
6. Joy-Con：退出 InputConfig，替换预设，重新打开，点 Activate（`configs/inputconfig/README.zh.md`）。
7. 不要还原 `config.properties` 或日志，也不要把 helper `.app` 提交进仓库。
