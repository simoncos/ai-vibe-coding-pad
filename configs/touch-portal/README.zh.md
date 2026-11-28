**English:** [README.md](README.md)

# Touch Portal 页面

当前的免费档导出是两页竖屏 4×2。这就是免费档允许的那一页额外页面。不要再加第三页，也不要把网格改成 2×4（免费编辑器会在下面四个按钮上叠「Pro Upgrade Required」）。没有购买 Touch Portal Pro。

这两页是方案 1（Free3 + iPhone）的手机一半，也是方案 3（纯 iPhone，不用 Free3）的全部。

- `(main).tml` — 应用内标题 `Main`。这是桌面页。
- `Edit.tml` — 应用内标题 `Edit`。
- 仓库里不保存 `Input.tml`。如果 pages 目录里还留着旧的 `Input.tml`，还原时删掉。

两个文件的布局都是：`KEY_COLUMNS=4`，`KEY_ROWS=2`，`MAX=false`，`kGB=true`，`BTN_MARGIN=6`，`kFM=2`，`PO=2`（竖屏），`BiT=false`（不透明底色），`BiR=true`（圆角；免费档只有开关，没有半径）。

文字：`TS=18`，`FF=Fredoka One`，`TP=2`（居中），`TC=-1`，`TA=5`。两个词的标题在 `T` 里保留换行，文件中是 JSON `\n`。保留这些换行。一个词的标题保持一行。

按键动作用 `KEY_PRESS_ACTION` 和 Java `KeyEvent` 整数键码。翻页用 `GOTO_PAGE_ACTION`。15×15 里看不见的空单元格是 `{}`，不能是 JSON `null`。

每一页的右下角有一个灰色翻页按钮（`#4B5563`）。

## Main（桌面）— `(main).tml`

| 行 | `T` | 发送 |
| --- | --- | --- |
| 1 | `Mission\nControl` | Control+Up（17, 38） |
| 1 | `App\nWindows` | Control+Down（17, 40） |
| 1 | `Space\nLeft` | Control+Left（17, 37） |
| 1 | `Space\nRight` | Control+Right（17, 39） |
| 2 | `Scroll\nUp` | Page Up（33） |
| 2 | `Scroll\nDown` | Page Down（34） |
| 2 | `Tab` | Tab（9），无修饰键 |
| 2 | `Edit` | `GOTO_PAGE_ACTION`，`KEY_PAGE_NAME` 为 `/Edit.tml`。灰色 |

聊天输入框没有焦点时，滚动更好用。

## Edit — `Edit.tml`

| 行 | `T` | 发送 |
| --- | --- | --- |
| 1 | `Prev\nSession` | Option+Up（18, 38） |
| 1 | `Next\nSession` | Option+Down（18, 40） |
| 1 | `Grok\nDictate` | Command+D（157, 68）。只发和弦。不打开、也不把 Grok Bot 调到前台 |
| 1 | `Codex\nDictate` | Command+Shift+D（157, 16, 68）。只发和弦。不打开、也不把 Codex 调到前台 |
| 2 | `Delete` | Backspace（8）。一次按一下。Touch Portal 没有设按键重复 |
| 2 | `Escape` | Escape（27） |
| 2 | `Enter` | Return（13） |
| 2 | `Main` | `GOTO_PAGE_ACTION`，`KEY_PAGE_NAME` 为 `/(main).tml`。灰色 |

Grok Bot（`com.anysphere.sand`）在前台时，未改动的 Karabiner 规则会把 Command+Shift+D 改成 Command+D，所以这时 Codex Dictate 会变成 Grok 的 Command+D。手机从不发送 Command+Tab。方案 1 里这个和弦留在翰林阅 Free3。方案 3 用 Mission Control 切换应用。方案 1 里，Free3 自己的 Dictate 和 Enter 与 Edit 页重复，这样就可以。

## 还原

1. 把 `(main).tml` 和 `Edit.tml` 都拷进 `~/Documents/TouchPortal/pages/`。文件名必须仍是 `(main).tml` 和 `Edit.tml`。
2. 如果该目录里还留着旧的 `Input.tml`，删掉。不要把 `Input.tml` 加回来。
3. 退出并重新打开 **Touch Portal** 桌面端，让它加载在应用外改过的页面。
4. **Touch Portal Services** 状态窗口保持打开（可以最小化）。
5. 在 iPhone 上刷新或重新连接。桌面重启后出现 Device Not Connected 是正常的，直到手机重新连上。

## Helper（不要把 .app 放进仓库）

4.7.1 Intel 桌面安装包 **不包含** 按键 helper。官方 helper 需要另外从 updater zip 安装：

- 应用：Touch Portal 4.7.1（Intel DMG）
- Helper：Touch Portal Services BG 1.1.0，路径 `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`
- 官方 DMG：<https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
  - sha256：`8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`
- 官方 helper zip：<https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>
  - sha256：`d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`

Helper 由官方 updater 安装，签名是 Apple Development，`spctl` 有可能拒绝，但仍是官方 zip 里的那份。启动成功时，日志里 services start result 为 0。

不要用 Homebrew cask `touch-portal` 安装桌面端。那个下载可能会停住。请用官方 Intel DMG。
