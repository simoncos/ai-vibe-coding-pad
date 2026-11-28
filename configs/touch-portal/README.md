# Touch Portal 页面

- 来源：本机 `~/Documents/TouchPortal/pages/(main).tml`。免费方案只有这一页，仓库里不再保存 `Input.tml`。
- 免费档：4×2 网格。不要改成 2×4：免费编辑器会在下四格叠「Pro Upgrade Required」。未购买 Pro。本方案不加第二页。
- 布局：`KEY_COLUMNS=4`，`KEY_ROWS=2`，`MAX=false`，`kGB=true`，`BTN_MARGIN=6`，`kFM=2`，`PO=2`（竖屏），`BiT=false`（不透明底色），`BiR=true`（圆角，免费档只有开关没有半径数值）。
- 文字：`TS=18`，`FF=Fredoka One`，`TP=2`（居中），`TC=-1`，`TA=5`。不再使用默认 / Auto（`TS=-1`、没有 `FF`）。
- 按键动作：`KEY_PRESS_ACTION`，Java `KeyEvent` 整型键码。15×15 里看不见的空单元格必须是 `{}`，不能是 JSON `null`。
- 双词标题的 `T` 里有换行，文件中写成 JSON `\n`。拷贝或编辑时要保留这些换行，不要 pretty-print 成一行，也不要把换行变成空格。`Tab` 没有换行。

## 页面内容

只有 **(main)**。没有 Input / Main 导航键，看得见的 4×2 也没有空功能格。

| 行 | `T` | 按键 |
| --- | --- | --- |
| 1 | `Mission\nControl` | Control+Up |
| 1 | `Space\nLeft` | Control+Left |
| 1 | `Space\nRight` | Control+Right |
| 1 | `Tab` | Tab（无修饰键） |
| 2 | `Prev\nSession` | Option+Up |
| 2 | `Next\nSession` | Option+Down |
| 2 | `Scroll\nUp` | Page Up（紫色，键码 33） |
| 2 | `Scroll\nDown` | Page Down（紫色，键码 34） |

Scroll Up / Down 用的是原先 Input 页的同一组键码，现在放在 `(main)` 上。

## 还原

1. 只把 `(main).tml` 拷回 `~/Documents/TouchPortal/pages/`（文件名必须是 `(main).tml`）。不要再拷第二页。
2. 若该目录里还留着旧的 `Input.tml`，删掉它。
3. 退出并重新打开 **Touch Portal** 桌面端，让编辑器加载外部改过的页面（只改文件通常不会自动刷新）。
4. 不要关掉 **Touch Portal Services** 状态窗口（可以最小化）。
5. 在 iPhone 上刷新 / 重新连接。桌面重启后出现 Device Not Connected 是正常的，直到手机重新连上。

## Helper（不要把 .app 放进仓库）

4.7.1 Intel 桌面安装包 **不包含** 按键 helper。官方 helper 需要另外从 updater zip 安装：

- 应用：Touch Portal 4.7.1（Intel DMG）
- Helper：Touch Portal Services BG 1.1.0，路径 `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`
- 官方 DMG：<https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
  - sha256：`8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`
- 官方 helper zip：<https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>
  - sha256：`d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`

Helper 由官方 updater 安装，签名是 Apple Development，`spctl` 有可能拒绝，但仍是官方 zip 里的那份。启动成功时日志里 services start result 为 0。
