# Touch Portal 页面

- 来源：`~/Documents/TouchPortal/pages/(main).tml` 与 `Input.tml`
- 免费档：4×2 网格，最多两页（主页 + 一页）。不要改成 2×4：免费编辑器会在下四格叠「Pro Upgrade Required」。未购买 Pro。
- 布局字段（两页相同）：`MAX=false`，`kGB=true`，`BTN_MARGIN=6`，`kFM=2`，`PO=2`（竖屏），`BiT=false`（不透明底色），`BiR=true`（圆角，免费档只有开关没有半径数值），文字居中 `TP=2`。
- 按键动作：`KEY_PRESS_ACTION`，Java `KeyEvent` 整型键码。空单元格必须是 `{}`，不能是 JSON `null`。

## 页面内容

**Main**

| 按钮 | 按键 |
| --- | --- |
| Mission Control | Control+Up |
| Space Left / Space Right | Control+Left / Control+Right |
| Tab | Tab（无修饰键） |
| Prev Session / Next Session | Option+Up / Option+Down |
| Input | 跳到 `/Input.tml`（灰色导航键） |
| （右下空格） | 空，不要用假功能键填上 |

**Input**

| 按钮 | 按键 |
| --- | --- |
| Scroll Up / Scroll Down | Page Up / Page Down |
| Main | 跳到 `/(main).tml`（灰色导航键） |

## 还原

1. 把这两个 `.tml` 拷回 `~/Documents/TouchPortal/pages/`（主页文件名必须是 `(main).tml`）。
2. 退出并重新打开 **Touch Portal** 桌面端，让编辑器加载外部改过的页面（只改文件通常不会自动刷新）。
3. 不要关掉 **Touch Portal Services** 状态窗口（可以最小化）。
4. 在 iPhone 上刷新 / 重新连接。桌面重启后出现 Device Not Connected 是正常的，直到手机重新连上。

## Helper（不要把 .app 放进仓库）

4.7.1 Intel 桌面安装包 **不包含** 按键 helper。官方 helper 需要另外从 updater zip 安装：

- 应用：Touch Portal 4.7.1（Intel DMG）
- Helper：Touch Portal Services BG 1.1.0，路径 `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`
- 官方 DMG：<https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
  - sha256：`8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`
- 官方 helper zip：<https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>
  - sha256：`d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`

Helper 由官方 updater 安装，签名是 Apple Development，`spctl` 有可能拒绝，但仍是官方 zip 里的那份。启动成功时日志里 services start result 为 0。
