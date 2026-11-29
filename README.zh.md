**English:** [README.md](README.md)

# mac-control-pad

在 Grok Bot 或 Codex 前台时操作 Mac，文档里有三套已经落地的做法：Free3 加 iPhone、双手 Joy-Con，以及只用 iPhone。截至 2026-11-29，Joy-Con 是 Joy-Con 和 Free3 + iPhone 这两套里当时更好的一套。纯 iPhone 是第三套，这样手机可以不依赖 Free3。三套都留在本仓库。

本文件是给人读的说明。[`skill.zh.md`](skill.zh.md) 是可选的 agent skill，英文版是 [`skill.md`](skill.md)。先读这里，不要从 skill 文件读起。

## 许可

本仓库采用 [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)。法律文本是 [LICENSE](LICENSE)。中文权利说明见 <https://creativecommons.org/licenses/by/4.0/deed.zh>。

允许商业使用。

署名适用于分享这些许可材料的时候，包括修改后的版本。许可材料是本仓库的安装说明和配置（下面三套方案，以及 [`configs/`](configs/README.zh.md) 下的说明）。

分享时：

- 注明作者 **Simon**（GitHub：[simoncos](https://github.com/simoncos)）。
- 链接到本仓库：<https://github.com/simoncos/mac-control-pad>
- 链接到许可：<https://creativecommons.org/licenses/by/4.0/>
- 如果做了修改，说明改了什么。
- 不要让人以为 Simon 认可了你或你的用法。

原样复制、没有改文件时，可以这样写：

> mac-control-pad by Simon (GitHub: simoncos), https://github.com/simoncos/mac-control-pad, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

[`configs/inputconfig/joy-con-macropad-layout.png`](configs/inputconfig/joy-con-macropad-layout.png) 里的手柄画面是 InputConfig 自己的界面，属于第三方软件。这里的 CC BY 4.0 覆盖本仓库的安装说明和预设文件，并不把那个界面重新许可为 CC BY 4.0。

## 三套方案

Stream Deck 和 Touch Portal Pro 考虑过，没有购买。它们不是这里的方案，表里也不单列。

方案 1 和方案 3 用同一套两页 Touch Portal。方案 1 另外保留翰林阅 Free3。方案 2 是 Joy-Con。

- **Command+Tab** 只在 Free3 上。Joy-Con 没有。纯 iPhone 也没有；切换应用用 Mission Control。
- **Joy-Con 的 Dictate**（A / X）会打开应用，等 400 ms，再发和弦。手机上的 Grok Dictate 和 Codex Dictate 只发和弦，不会把应用调到前台。
- **Enter 和 Dictate** 在 Free3 和 Edit 页上都有。方案 1 里这是重复的，这样就可以。
- **Delete**：Edit 页每次只发一下（Backspace，键码 8）。Touch Portal 没有设按键重复。Joy-Con 的 B 会重复，并跟随系统的重复延迟和间隔。
- **Cursor Left 和 Cursor Right** 只在 Joy-Con 上。ZL 发 Left Arrow，ZR 发 Right Arrow，按住都会重复。方案 1 和方案 3 没有这两个键。官方免费 Touch Portal 已经是两页竖屏 4×2，也就是免费档允许的那一页额外页面。要在 iPhone 上加上它们，就得再加一页或把网格加大，这需要付费购买 Touch Portal Pro。付费买 Pro 也是一条可行的路。这次没有走。Pro 不是当前的方案，也没有购买。
- **输入焦点的问题仍未解决，而且有两层。** 没有既安全又自动的失焦，三套方案都不加 Focus 或 Blur 按钮。还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down）其实是不行的。这和输入框是两层：窗口没有焦点时，上滑下滑没有反应；窗口已经有焦点时，聊天输入框没有焦点，滚动更好用。当前的办法两层都管用：退出全屏，点标题栏中间（避开红绿灯）。这一下让窗口得到焦点，又不把焦点放进输入框。Escape 和 Shift+Esc 不安全，或做的是别的事：Escape 会关掉 Grok Bot 的菜单，也可能拒绝一条 Codex 审批；Shift+Esc 在 ChatGPT 是 Focus Input，在 Codex 是 Clear all unread indicators。Command+I 只是 Grok Bot 的 Focus prompt，面板上没有这个键。Codex 的 `focusMainChat` 不可靠。听写不需要先让输入框获得焦点。

| | Free3 + iPhone | Joy-Con + InputConfig | 纯 iPhone（不用 Free3） |
| --- | --- | --- | --- |
| Mission Control | Main：Control+Up | 左摇杆上、方向键上：Control+Up | 同一个 Main 页 |
| Application Windows | Main：Control+Down | 左摇杆下、方向键下：Control+Down | 同一个 Main 页 |
| Space Left | Main：Control+Left | 左摇杆左、方向键左：Control+Left | 同一个 Main 页 |
| Space Right | Main：Control+Right | 左摇杆右、方向键右：Control+Right | 同一个 Main 页 |
| Scroll Up | Main：Page Up | 右摇杆上：Page Up | 同一个 Main 页 |
| Scroll Down | Main：Page Down | 右摇杆下：Page Down。左右未绑定 | 同一个 Main 页 |
| Tab | Main：Tab | Y：Tab | 同一个 Main 页 |
| Prev Session | Edit：Option+Up | L：Option+Up | 同一个 Edit 页 |
| Next Session | Edit：Option+Down | R：Option+Down | 同一个 Edit 页 |
| Cursor Left | iPhone 页面上没有 | ZL：Left Arrow，按键重复打开 | iPhone 页面上没有 |
| Cursor Right | iPhone 页面上没有 | ZR：Right Arrow，按键重复打开 | iPhone 页面上没有 |
| Grok Dictate | Edit 只发 Command+D。Free3 自己的 Dictate 按钮不改。重复是可以的 | A 打开 Grok Bot，等 400 ms，发 Command+D | Edit 只发 Command+D。不会把 Grok Bot 调到前台 |
| Codex Dictate | Edit 只发 Command+Shift+D。不会把 Codex 调到前台。若 Grok Bot 在前台，Karabiner 会把这个和弦改成 Command+D | X 打开 ChatGPT.app，等 400 ms，直接发 Command+Shift+D | 与方案 1 同一个 Edit 按钮。不会把 Codex 调到前台 |
| Delete | Edit：Backspace，一次一下 | B：Backspace，按键重复打开 | 与 Edit 页相同，一次一下 |
| Escape | Edit：Escape | Minus：Escape | 同一个 Edit 页 |
| Enter | Edit：Return。Free3 上也有 Enter。重复是可以的 | Plus：Return | 只有 Edit 页 |
| Command+Tab | 只在 Free3 上 | Joy-Con 上没有 | 面板上没有。用 Mission Control |
| 翻页 | Main 右下角灰色 Edit。Edit 右下角灰色 Main | 没有分页 | 同样两页 |
| 需要什么在运行 | iPhone 在同一 Wi-Fi，Touch Portal 桌面端，Services helper，以及 Free3 | InputConfig 和合体 Joy-Con。不需要 iPhone，也不需要 Touch Portal | iPhone 在同一 Wi-Fi，Touch Portal 桌面端，以及 Services helper。不用 Free3 |

Joy-Con 的注意项保持原样：

- A 总会打开 Grok Bot。Codex 在前台时按 A，会先切到 Grok Bot，再开始 Grok Bot 听写。这是有意的。Codex 听写用 X。
- 如果 Grok Bot 是因为上半部分被点过而失焦，A 不一定能把它带回前台。
- 即使目标应用已经在前台，A 和 X 也会等大约 0.4 秒，因为宏里有「先打开应用」。
- Karabiner 可能看不到 InputConfig 合成的按键。所以 A 和 X 直接发各自应用的听写快捷键。

截至 2026-11-29，Joy-Con 是 Joy-Con 和 Free3 + iPhone 这两套里当时更好的一套。纯 iPhone 的两页也写在文档里。三套都保留。

## 官方默认与当前改键

| | 官方默认 | 本仓库里的当前值 |
| --- | --- | --- |
| Grok Bot Dictate | Command+D。应用内不能改。 | 仍是 Command+D。Joy-Con 的 A 会打开 Grok Bot 并发送 Command+D。 |
| Grok Bot Focus prompt | Command+I | 仍是 Command+I。三套方案都没有把这个键放到面板上。 |
| Grok Bot 上一个 / 下一个会话 | Option+Up / Option+Down | 未改。Touch Portal 的 Prev/Next Session 和 Joy-Con 的 L/R 发的就是这组键。 |
| Codex Dictate | Command+Shift+D | 仍是 Command+Shift+D。Edit 页只发这个和弦，不打开应用。Joy-Con 的 X 会先打开 ChatGPT.app 再发送。Grok Bot 在前台时，Karabiner 会把键盘或 Touch Portal 的 Command+Shift+D 改成 Command+D。 |
| Codex 上一个会话（`previousThread`） | 不在 [`configs/codex/keybindings.json`](configs/codex/keybindings.json) 里。该文件对这条命令只存了 `Alt+Up`。本项目更早的一版 Touch Portal 页面发过 Command+Option+Left，那是上一页的例子。`configs/codex/README.md` 的旧稿还写过 Command+Option+[，那是草稿里的例子，不是应用的官方默认，任何配置文件里都没有它。 | `Alt+Up`。Edit 页和 Joy-Con 的 L 发 Option+Up。 |
| Codex 下一个会话（`nextThread`） | 不在 [`configs/codex/keybindings.json`](configs/codex/keybindings.json) 里。同一版更早的页面发过 Command+Option+Right（上一页的例子）。 | `Alt+Down`。Edit 页和 Joy-Con 的 R 发 Option+Down。 |
| Karabiner 17.0.0 | 两个应用都不自带这条规则。 | 未改。仅当 Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 改写成 Command+D。这覆盖键盘，以及 Edit 页的 Codex Dictate 按钮。它不覆盖 Joy-Con。 |
| Touch Portal 页面 | 不是应用自带的默认键。 | 免费两页 4×2：桌面页 Main 在 `(main).tml`，Edit 在 `Edit.tml`。 |

[`configs/codex/keybindings.json`](configs/codex/keybindings.json) 对这两条命令只记录 `Alt+Up` 和 `Alt+Down`。Command+Option+Left / Right 是本项目更早一版 Touch Portal 页面上的例子。Command+Option+[ 是 `configs/codex/README.md` 旧稿里的例子，不是应用的官方默认。旧文里的 `Command+Alt+Left` 只是在说明键名写法（用 `Alt` 不用 `Option`），不是文件里存着的绑定。文件用 `Up` / `Down`，不用 `ArrowUp` / `ArrowDown`。三套方案共用的安装步骤：[`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。

`focusMainChat` 在文件里仍是 `Alt+L`。它不能可靠地聚焦 Codex 输入框。听写不需要先让输入框获得焦点。Command+I 只是 Grok Bot 的 Focus prompt，面板上没有这个键。不要加 Focus 或 Blur 按钮。

## 方案 1 — Free3 + iPhone

翰林阅 / HanLinYue Free3 没有改。它仍然只有 Command+Tab、Dictate 和 Enter。

另一半是官方**免费** Touch Portal iPhone 键盘：两页 4×2，也就是免费档允许的那一页额外页面。没有购买 Touch Portal Pro，它也不是这里的方案。这两页上没有 Cursor Left 和 Cursor Right。要加上它们，就得付费购买 Touch Portal Pro，因为那需要第三页或更大的网格。付费买 Pro 也是一条可行的路。这次没有走，买 Pro 也不是还原时的必做步骤。不要再加第三页。桌面端必须开着。手机和 Mac 在同一个 Wi-Fi。方案 3 用同样的两页，并且不用 Free3。

| 工具 | 作用 |
| --- | --- |
| Karabiner-Elements 17.0.0 | 仅当 Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 变成 Command+D（官方 Dictate）。这是键盘路径。它不是 Joy-Con 的映射程序。 |
| 官方免费 Touch Portal 4.7.1（Intel 桌面端 + App Store iPhone 客户端） | 手机通过局域网发送 Mac 快捷键。桌面端必须保持打开。 |
| 官方 Touch Portal Services helper 1.1.0 | 真正代发按键的进程。**不在** 4.7.1 Intel `.app` 里。解开官方 zip，把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`，如果这个目录还不存在就先建好。标题为 **Touch Portal Services** 的窗口请保持打开（可以最小化）。 |
| 翰林阅 Free3 | 不改：Command+Tab、Dictate、Enter。 |
| ChatGPT / Codex 桌面端（`com.openai.codex`） | 用 `~/.codex/keybindings.json` 把 `previousThread` / `nextThread` 改成 `Alt+Up` / `Alt+Down`，与 Grok Bot 原生的会话键一致。 |
| macOS Mission Control | 直接用系统自带的 Control+Up / Control+Down / Control+Left / Control+Right。不改系统快捷键。纯 iPhone 方案里，切换应用也靠 Mission Control，因为面板上没有 Command+Tab。 |

不要用 Homebrew cask `touch-portal` 安装桌面端。那个下载可能会停住。请用官方 Intel DMG。

- 桌面端 DMG：<https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
- Helper zip：<https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>

校验和见下面的还原一节。

### 这两页

两页都是竖屏 4×2。`KEY_COLUMNS=4`，`KEY_ROWS=2`，`MAX=false`，`kGB=true`，`BTN_MARGIN=6`，`kFM=2`，`PO=2`，`BiT=false`，`BiR=true`。

文字：`TS=18`，`FF=Fredoka One`，`TP=2`（居中），`TC=-1`，`TA=5`。两个词的标题在 `T` 里保留换行（导出文件中是 JSON 的 `\n`）。还原或再编辑时原样保留，不要压成一行。一个词的标题保持一行。

每一页的右下角有一个灰色翻页按钮（`#4B5563`）。没有 `Input.tml`。

**Main（桌面）** — 文件 `(main).tml`，应用内标题 `Main`：

| 行 | 标题（`T`） | 发送 |
| --- | --- | --- |
| 1 | `Mission\nControl` | Control+Up（17, 38） |
| 1 | `App\nWindows` | Control+Down（17, 40） |
| 1 | `Space\nLeft` | Control+Left（17, 37） |
| 1 | `Space\nRight` | Control+Right（17, 39） |
| 2 | `Scroll\nUp` | Page Up（33） |
| 2 | `Scroll\nDown` | Page Down（34） |
| 2 | `Tab` | Tab（9），无修饰键。不是 Command+Tab |
| 2 | `Edit` | `GOTO_PAGE_ACTION` 到 `/Edit.tml`。灰色 |

**Edit** — 文件 `Edit.tml`，应用内标题 `Edit`：

| 行 | 标题（`T`） | 发送 |
| --- | --- | --- |
| 1 | `Prev\nSession` | Option+Up（18, 38） |
| 1 | `Next\nSession` | Option+Down（18, 40） |
| 1 | `Grok\nDictate` | Command+D（157, 68）。只发和弦，不打开 Grok Bot |
| 1 | `Codex\nDictate` | Command+Shift+D（157, 16, 68）。只发和弦，不打开 Codex |
| 2 | `Delete` | Backspace（8）。一次按一下。没有按键重复 |
| 2 | `Escape` | Escape（27） |
| 2 | `Enter` | Return（13） |
| 2 | `Main` | `GOTO_PAGE_ACTION` 到 `/(main).tml`。灰色 |

这些页面用的是 Touch Portal 官方编辑器导出的整数键码。Return 是 `KEY_KEYCODES` `[13]`，与作者 Mac 上的实时导出一致。它不是 Java `KeyEvent.VK_ENTER`（`10`）。

Grok Bot 原生就是用 Option+Up / Option+Down 切换会话。Codex 的 `previousThread` / `nextThread`（界面文案是 Previous / Next sidebar item）按 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap) 的共用步骤改成 `Alt+Up` / `Alt+Down`。本项目更早的一版 Touch Portal 页面发过 Command+Option+Left / Right，那是上一页的例子，不在 `keybindings.json` 里。当前 Edit 页发的是 Option+Up / Option+Down。改完键位文件后必须重启 ChatGPT / Codex。免费版 Touch Portal 不能可靠地按前台应用给同一个按钮发两套不同的键，所以先把 Codex 改成和 Grok Bot 一样，Prev / Next Session 只发这一对。

手机上的听写按钮不会把应用调到前台。Grok Bot 在前台时，Karabiner 仍会把 Codex Dictate 的 Command+Shift+D 改成 Command+D。这两页没有 Cursor Left 和 Cursor Right。输入焦点的问题仍未解决，而且有两层。没有既安全又自动的失焦，这两页也不加 Focus 或 Blur 按钮。还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down）其实是不行的。窗口已经有焦点时，聊天输入框没有焦点，滚动更好用。先退出全屏，点标题栏中间（避开红绿灯）：这一下让窗口得到焦点，又不把焦点放进输入框。Escape 和 Shift+Esc 不安全，或做的是别的事。Command+I 只是 Grok Bot 的 Focus prompt，这两页上没有。Codex 的 `focusMainChat` 不可靠。听写不需要先让输入框获得焦点。

细节：[`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md)、[`configs/karabiner/README.zh.md`](configs/karabiner/README.zh.md)、[`configs/codex/README.zh.md`](configs/codex/README.zh.md)。

### 方案 1 简要步骤

1. 安装 Karabiner-Elements，导入 `configs/karabiner/grok-bot-dictation.json`，或把这条 rule 合并进现有 profile。不要整份覆盖 `karabiner.json`。
2. 用官方 Intel DMG 安装 Touch Portal 4.7.1。不要用 Homebrew cask。
3. 解开官方 zip，把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`。如果这个目录还不存在，先建好。签名是 Apple Development，`spctl` 可能报警。启动成功时，日志里 services start result 为 0。
4. 在**辅助功能（Accessibility）**和**输入监控（Input Monitoring）**里同时打开这两个应用：
   - `/Applications/TouchPortal.app`（列表里有时显示成 TouchPortal，中间没有空格）
   - `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`（列表名常为 Touch Portal Services BG）
   加入输入监控后，系统可能弹出 **Quit & Reopen / Later**。需要真正退出再打开，权限才会生效。不要关掉 Services 窗口；可以最小化。
5. 按 [`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md#restore-pages) 还原这两页。先退出桌面端，并先备份 pages 目录。只有当你认得 `Input.tml` 是这套配置里已经过时的那一页时，才把它移走。
6. Codex 会话键：按 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。先备份 `~/.codex/keybindings.json`，只改 `previousThread` 和 `nextThread`，其余每一项（包括 `null` 解除绑定）都保留，然后重启 ChatGPT / Codex。不要用仓库里的文件替换用户自己的那份。
7. 桌面端和 Services 窗口保持运行。手机连上同一网络后打开 Touch Portal 客户端。

不要动 Free3。

### 踩过的坑

- **没有官方 helper，键全是死的。** 4.7.1 Intel 安装包不带它。手机能连上、能看到按钮，但没有反应。helper 没装上时，辅助功能里甚至可能一直不出现 Touch Portal。
- **要用 `KEY_PRESS_ACTION`，以及 Touch Portal 官方编辑器导出的整数键码。** 这套配置里已经用过的：Control=17，Option=18，Command=157，Up=38，Down=40，Left=37，Right=39，Tab=9，Page Up=33，Page Down=34，Return=13。Return 是 `[13]`，不是 Java `KeyEvent.VK_ENTER`（`10`）。`KEY_PRESS_ACTION_V2` 加 RawKeyInfo 字符串试过，按了没反应。
- **15×15 的 `BUTTONS` 空格必须是 `{}`，不能是 JSON `null`。** 写成 `null` 会导致页面加载失败。
- **`BiT=true` 表示背景透明。** 文件里写了颜色也不会画出来。官方示例页是 `BiT=false`。
- **按钮形状由 MAX 和 kGB 决定，不是只改间距。** 竖屏 4×2 上 `MAX=true` 会把每格拉成又高又瘦的长条。`MAX=false` 且 `kGB=false` 会把两行钉在屏幕顶和底，中间一条大缝。`MAX=false` 且 `kGB=true` 会把方形按钮收成一簇放在中间。`BTN_MARGIN=6`、`kFM=2` 能看出缝。免费档的圆角只有 `BiR` 开关。
- **不要改成 2×4。** 免费编辑器会在下面四个按钮上叠「Pro Upgrade Required」。
- **改完页面或重启桌面后，手机通常要刷新。** 重新连上之前，底部的 Device Not Connected 是正常的。
- **辅助功能列表里经常看不到刚装的应用。** 需要应用自己请求权限，或用「+」手动添加。Helper 在打开对话框里可能落在按日期分组的位置。搜索「Touch Portal」。
- **输入焦点的问题仍未解决，而且有两层。没有既安全又自动的失焦。** 还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down）其实是不行的。窗口已经有焦点时，聊天输入框没有焦点，滚动更好用。Escape 会关掉 Grok Bot 的菜单，也可能在 Codex 里拒绝一条审批。Shift+Esc 在 ChatGPT 是 Focus Input，在 Codex 是 Clear all unread indicators。这两条都不安全，或做的是别的事，不能拿来失焦。Control+F5 在这些 Electron 应用里经常没反应。聊天窗口是全屏大小时，按算出来的坐标去点标题栏不安全。需要滚动时，先手动退出全屏，点标题栏中间（避开红绿灯），再用 Scroll Up / Down。这一下让窗口得到焦点，又不把焦点放进输入框。不要加 Focus 或 Blur 按钮。
- **Command+I 只是 Grok Bot 的 Focus prompt，面板上没有这个键。** Codex 的 `focusMainChat` 不能可靠聚焦输入框。听写不需要先让输入框获得焦点。不要加 Focus 或 Blur 按钮。
- **免费 Touch Portal 不能可靠地按前台应用给同一个按钮发不同的键。** 所以要先把会话键统一。
- **Homebrew cask 的下载可能会停住。** 改用官方 Intel DMG。不要把 cask 当作安装来源。

## 方案 2 — Joy-Con + InputConfig

自成一套的宏键盘。合体手柄按 Switch 的方式双手握，不要横过来。映射程序只用 Mac App Store 上的官方 **InputConfig 1.11**（id `6777759147`）。不要用 BetterJoy、AntiMicroX、JoyKeyMapper 或 Karabiner 来映射 Joy-Con。

预设名 **Joy-Con Macropad**，id `876899B1-B8BD-4B66-94ED-8883326EFD52`，20 条绑定，`buttonFamily` 为 `nintendo`，钉在 Joy-Con (L/R) 上。文件与截至 2026-11-29（Asia/Shanghai）的实时映射一致：摇杆轴死区 0.45，ZL / ZR 发 Left Arrow / Right Arrow，按住重复。`sensitivityMultiplier` 仍是 1。方向键绑定没有改。

界面把标签截断的地方，以 [`configs/inputconfig/KEYMAP.zh.md`](configs/inputconfig/KEYMAP.zh.md) 里的表为准。截图是当前的应用内布局：ZL 是 Cursor Left，ZR 是 Cursor Right。InputConfig 会截断 ZR 的 “repeats while held”、Codex 的 Command+Shift+D，以及 Space Right 的 Control+Right。

![InputConfig 里 Joy-Con Macropad 预设的布局](configs/inputconfig/joy-con-macropad-layout.png)

上面这张截图是当前映射。ZL 显示 Cursor Left（Left Arrow），repeats while held。ZR 显示 Cursor Right；“repeats while held” 的后半被截掉。被截断的标签以书面键位为准。下面的示意图把这些标签补全。

这张截图里的手柄画面是 InputConfig 自己的界面（第三方）。本仓库的 CC BY 4.0 覆盖安装说明和预设文件，并不把那个界面重新许可为 CC BY 4.0。

![同一预设的示意图，双手握法与 Switch 相同](configs/inputconfig/joy-con-macropad-diagram.svg)

紧急停止：按住 Minus 和 Plus 3 秒（即使这两个键已经绑成别的功能，长按仍然有效），或在菜单栏 InputConfig 图标里选 Deactivate。

在新的 Mac 上，还原是一次 InputConfig 1.11 的全新导入：先配对两只手柄并确认设备是 Joy-Con (L/R)，再导入 JSON。导出文件里的文件名和 `groupID` 属于来源机器，导入不会保留。如果 Grok Bot 或 ChatGPT.app 不在 `/Applications`，就改 A 和 X 打开应用的路径。步骤见 [`configs/inputconfig/README.zh.md`](configs/inputconfig/README.zh.md)。L 和 R 发的是 Option+Up / Option+Down，所以 Codex 仍要走 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。InputConfig 每次启动都没有激活的预设。

## 方案 3 — 纯 iPhone，不用 Free3

与方案 1 相同的两页 Touch Portal，并且不用翰林阅 Free3。

面板上没有 Command+Tab。这两页上也没有 Cursor Left 和 Cursor Right。切换应用用 Mission Control（Main 页上的 Control+Up）。Grok Dictate 和 Codex Dictate 只发 Command+D 和 Command+Shift+D，不会像 Joy-Con 的 A 和 X 那样打开或调到前台。Delete 是一次一下。要在这里加上 Cursor Left 和 Cursor Right，就得付费购买 Touch Portal Pro。那是一条可行的路，这次没有走。

输入焦点的问题仍未解决，而且有两层。没有既安全又自动的失焦，这套方案也不加 Focus 或 Blur 按钮。还有一个局限性跟这个输入焦点有关：其实是整个窗口界面的焦点问题。如果窗口没有 focus，上滑下滑（scroll up / scroll down）其实是不行的。窗口已经有焦点时，聊天输入框没有焦点，滚动更好用。当前的办法两层都管用：退出全屏，点标题栏中间（避开红绿灯）。这一下让窗口得到焦点，又不把焦点放进输入框。Escape 和 Shift+Esc 不安全，或做的是别的事。Command+I 只是 Grok Bot 的 Focus prompt，面板上没有。Codex 的 `focusMainChat` 不可靠。听写不需要先让输入框获得焦点。

需要运行的是：iPhone 在同一 Wi-Fi、Touch Portal 桌面端，以及 Services helper。页面还原与方案 1 相同：[`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md#restore-pages)。Codex 会话键与另外两套共用同一套改键：[`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)。不要装 Free3。

## 还原

1. **Karabiner。** 按 [`configs/karabiner/README.zh.md`](configs/karabiner/README.zh.md)。版本 17.0.0。不要覆盖其它规则。
2. **Touch Portal 页面。** 方案 1 和方案 3 用同一套步骤：[`configs/touch-portal/README.zh.md`](configs/touch-portal/README.zh.md#restore-pages)。先退出桌面端，并先备份 `~/Documents/TouchPortal/pages/`。把两页都拷进去。只有当你认得 `Input.tml` 是这套配置里已经过时的那一页时，才把它移走。重启桌面端，让 Touch Portal Services 状态窗口保持打开，再刷新 iPhone。
3. **Helper**（如果还没有）。下载官方 zip，校验 sha256 `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`，解开后把 `Touch Portal Services BG.app` 放进 `~/Documents/TouchPortal/exec/`。如果这个目录还不存在，先建好。桌面端 DMG 的 sha256 是 `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`。不要把 `.app` 提交进仓库。
4. **权限。** 辅助功能和输入监控都要包含这两个应用。遇到 Quit & Reopen 时要真正再开一次。
5. **Codex。** 方案 1、2、3 共用 [`configs/codex/README.zh.md`](configs/codex/README.zh.md#install-this-remap)：先备份 `~/.codex/keybindings.json`，只改 `previousThread` 和 `nextThread`，其余每一项（包括 `null` 解除绑定）都保留，然后重启 ChatGPT / Codex。不要用仓库里的文件替换用户自己的那份。
6. **Joy-Con。** 按 [`configs/inputconfig/README.zh.md`](configs/inputconfig/README.zh.md)：配对两只手柄，确认是 Joy-Con (L/R)，在 InputConfig 1.11 上导入；如果应用不在 `/Applications`，就改 A 和 X 的路径。然后点 Activate。
7. 不要还原 `config.properties` 或日志（里面可能有网卡和 IP）。不要改 Free3 的那三个按钮。

## 仓库里有什么、没有什么

有：上述配置、这份 README、对应的英文文档，以及可选的 agent skill。

没有：完整的 `Documents/TouchPortal` 目录、`config.properties`、日志、helper 二进制、除这一份预设 JSON 以外的 InputConfig 容器、任何 IP、Webhook 或 API key。

文件索引：[`configs/README.zh.md`](configs/README.zh.md)。
