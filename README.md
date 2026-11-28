# mac-control-pad

用 **iPhone + 官方免费版 Touch Portal** 当 Mac 宏键盘，再配合 **Karabiner-Elements** 和 **ChatGPT / Codex** 的 `keybindings.json`。本仓库保存：用到的软件、完整配置流程、踩过的坑，以及可还原的配置文件。

一套免费 4×2 单页键位已经实际测过（会话切换 Prev / Next Session 在 Grok Bot 与 Codex 上测试通过；Scroll Up / Down 在同一页上发 Page Up / Page Down）。未购买 Touch Portal Pro。

配置流程的可复用版本见 [`skill.md`](skill.md)（之后可以再收成 Grok Bot skill）。导出文件说明见 [`configs/README.md`](configs/README.md)。

## 工具与角色

| 工具 | 作用 |
| --- | --- |
| **Karabiner-Elements 17.0.0** | 仅在 Grok Bot 前台时，把 Command+Shift+D 映射成 Command+D（官方 Dictate）。 |
| **官方免费 Touch Portal 4.7.1**（Intel 桌面端 + App Store iPhone 客户端） | iPhone 通过局域网 Wi-Fi 发 Mac 快捷键。桌面端必须开着。 |
| **官方 Touch Portal Services helper 1.1.0** | 真正代发按键。**不在** 4.7.1 Intel `.app` 里，必须另外从官方 updater zip 安装。状态窗口标题是 **Touch Portal Services**，请保持开着（可以最小化，不要关掉）。 |
| **翰林阅 / HanLinYue Free3** | 本方案没有改它。它继续只保留 Command+Tab、Dictate、Enter。 |
| **ChatGPT / Codex 桌面端**（`com.openai.codex`） | 用 `~/.codex/keybindings.json` 把 `previousThread` / `nextThread` 改成 Option+Up / Option+Down，与 Grok Bot 原生快捷键统一。 |
| **macOS Mission Control 默认键** | Control+Up / Control+Left / Control+Right，本方案直接复用，没有改系统快捷键。 |
| **iPhone** | 当 macropad。和 Mac 在同一 Wi-Fi；桌面端要在跑。改完页面或重启桌面后，手机往往需要刷新 / 重连。 |

不要用 Homebrew cask `touch-portal` 装正式环境（曾经因下载过慢中止）。请用官方 Intel DMG。本机没有安装该 cask。

官方下载（校验和见下方「如何还原」）：

- 桌面端 DMG：<https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
- Helper zip：<https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>

## 最终键位

免费档是 **4×2**。本方案只用 **一页** `(main)`，没有 Input 页，也没有 Input / Main 灰色导航键。

### (main)

竖屏 4×2。布局：`KEY_COLUMNS=4`，`KEY_ROWS=2`，`MAX=false`，`kGB=true`，`BTN_MARGIN=6`，`kFM=2`，`PO=2`，`BiT=false`，`BiR=true`。

文字：`TS=18`，`FF=Fredoka One`，`TP=2`（居中），`TC=-1`，`TA=5`。双词标题在 `T` 里带换行（导出文件中是 JSON 的 `\n`），还原或再编辑时必须原样保留，不要压成一行。Tab 保持一行。

| 行 | 标题（`T`） | 发送 |
| --- | --- | --- |
| 1 | `Mission\nControl` | Control+Up |
| 1 | `Space\nLeft` | Control+Left |
| 1 | `Space\nRight` | Control+Right |
| 1 | `Tab` | Tab（无修饰键，不是 Command+Tab） |
| 2 | `Prev\nSession` | Option+Up |
| 2 | `Next\nSession` | Option+Down |
| 2 | `Scroll\nUp` | Page Up（紫色，键码 33） |
| 2 | `Scroll\nDown` | Page Down（紫色，键码 34） |

Scroll Up / Down 用的是原先 Input 页的同一组键码，现在放在 `(main)` 上。

### 会话切换为什么能两套应用共用一对键

- Grok Bot 原生就是 Option+Up / Option+Down 切换 session。
- Codex 官方 command 是 `previousThread` / `nextThread`（界面文案是 Previous / Next sidebar item）。macOS 默认还包括 Command+Option+Left / Right。已在 `keybindings.json` 里改成 `Alt+Up` / `Alt+Down`。改完后必须重启 ChatGPT / Codex。
- Touch Portal 只发 Option+Up / Option+Down。免费版 **不能** 可靠地按前台应用给同一按钮绑两套不同按键，所以要先把 Codex 改成和 Grok 一样。

## 配置流程（摘要）

更完整、可复用的步骤在 [`skill.md`](skill.md)。这里是一条主路径：

1. 安装 Karabiner-Elements，导入 `configs/karabiner/grok-bot-dictation.json`（或把 rule 合并进现有 profile，不要整份覆盖 `karabiner.json`）。
2. 从官方 Intel DMG 安装 Touch Portal 4.7.1，不要依赖 Homebrew cask。
3. 从官方 updater zip 安装 helper 到 `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`。这是官方 updater 会装的那份；签名是 Apple Development，`spctl` 可能提示拒绝，但启动成功时日志里 services start result 为 0。
4. 在 **辅助功能（Accessibility）** 和 **输入监控（Input Monitoring）** 里同时打开：
   - `/Applications/TouchPortal.app`（列表里有时显示成 TouchPortal，中间没有空格）
   - `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`（列表名常为 Touch Portal Services BG）
   加入输入监控后，系统可能弹出 **Quit & Reopen / Later**。要让权限生效，需要 Quit & Reopen（会退出对应进程再打开）。不要关掉 Services 状态窗口；可以最小化。
5. 只把 `configs/touch-portal/(main).tml` 拷到 `~/Documents/TouchPortal/pages/`，重启 Touch Portal 桌面端加载，iPhone 刷新连接。若 pages 目录里还留着旧的 `Input.tml`，删掉后再启动。
6. 把 `configs/codex/keybindings.json` 拷到 `~/.codex/keybindings.json`（先备份现有文件，保留你已经解除的绑定），然后重启 ChatGPT / Codex。
7. 桌面端保持运行，Services 窗口保持打开；用 iPhone 连上同一网络后打开 Touch Portal 客户端。

翰林阅 Free3 不用动。

## 踩过的坑

- **没有官方 helper，键全是死的。** 4.7.1 Intel 安装包不带按键 helper。没有它，iPhone 能连上、能看到按钮，但八点都没有反应；辅助功能里甚至可能一直不出现 Touch Portal。必须装官方 updater zip 里的 helper。
- **要用 `KEY_PRESS_ACTION` + Java 键码整数。** 已验证可用：Control=17，Option=18，Command=157，Up=38，Down=40，Left=37，Right=39，Tab=9，Page Up=33，Page Down=34。`KEY_PRESS_ACTION_V2` 加 RawKeyInfo 字符串未经验证，实际按了没反应。
- **15×15 的 `BUTTONS` 空格必须是 `{}`，不能是 JSON `null`。** 写成 `null` 会导致页面加载失败。
- **`BiT=true` 表示背景透明。** 颜色写进文件也不会画出来，只剩深色页面上的文字。官方示例页是 `BiT=false`（不透明色块）。
- **按钮形状由 MAX + kGB 决定，不是只改间距。**
  - `MAX=true` 在竖屏 4×2 上会把每格拉满半屏，变成又高又瘦的长条，几乎贴在一起。
  - `MAX=false` 且 `kGB=false` 会把两行分别钉在屏幕顶和底，中间一条大黑缝（旧的失败布局）。
  - `MAX=false` 且 `kGB=true`（Group buttons）会把方形按钮收成一簇放在中间，多出来的空间变成外边距，而不是行与行之间的峡谷。`BTN_MARGIN=6`、`kFM=2` 能看出明显缝隙。圆角在免费档只有 `BiR` 开关，没有半径数值。
- **不要用 2×4 网格「更适合竖屏」。** 免费编辑器会在下面四个按钮上叠「Pro Upgrade Required」。维持 4×2。
- **改页面或重启桌面后，iPhone 往往要刷新。** 底部 Device Not Connected 在重连前是正常的。
- **辅助功能列表里经常看不到刚装的应用。** 需要应用先请求权限，或用「+」手动添加。Helper 的 Open 对话框可能按日期分组；bundle 日期可能导致它出现在「今天 / 最近」而不是按名字一眼看到，搜索「Touch Portal」或选 `Touch Portal Services BG.app`。
- **没有既安全又自动的「失焦 / Blur」。** Escape 会关 Grok 的菜单，也可能在 Codex 里拒绝一条审批。Shift+Esc 在 ChatGPT 是 Focus Input，在 Codex 是「Clear all unread indicators」。系统的 Control+F5（焦点移到工具栏）在 Electron 应用里经常没反应，离开该模式又可能要用到 Escape。按计算坐标点窗口标题栏，在聊天窗口是全屏大小（例如 1920×1080 且贴在 (0,0)）时不安全或等于空操作。需要滚动时，可以手动退出全屏，点标题栏中间（避开红绿灯），再按 Scroll Up / Down。
- **Command+I 只是 Grok Bot 的 Focus prompt。** Codex 的 `focusMainChat` 实测无效；语音/听写不需要先聚焦输入框。不要再做 Focus 按钮。
- **免费 Touch Portal 不能可靠地按前台应用给同一按钮发不同快捷键。** 所以会话切换要先统一成 Option+Up / Option+Down。
- **Homebrew cask 安装官方套件曾因过慢中止。** 改用官方 Intel DMG。不要把 cask 当成已安装来源。

## 如何还原

1. **Karabiner**：按 [`configs/karabiner/README.md`](configs/karabiner/README.md) 导入或合并规则。应用版本为 17.0.0。
2. **Touch Portal 页面**：只把 [`configs/touch-portal/(main).tml`](configs/touch-portal/(main).tml) 拷到 `~/Documents/TouchPortal/pages/`，重启桌面端，手机刷新。若本机还留着旧的 `Input.tml`，删掉它。细节见 [`configs/touch-portal/README.md`](configs/touch-portal/README.md)。
3. **Helper**（若尚未安装）：下载官方 zip，校验 sha256 `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`，安装到 `~/Documents/TouchPortal/exec/`。桌面端 DMG sha256 为 `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`。不要把 `.app` 提交进本仓库。
4. **权限**：辅助功能与输入监控都要包含桌面端和 helper。遇到 Quit & Reopen 对话框时，需要真正再开一次进程，权限才生效。
5. **Codex**：先备份现有 `~/.codex/keybindings.json`，再合并 [`configs/codex/keybindings.json`](configs/codex/keybindings.json) 里的项（不要丢掉你已经设成 `null` 的解除绑定），然后重启 ChatGPT / Codex。
6. 不要还原 `config.properties` 或日志（可能含本机网卡与 IP）。不要改翰林阅 Free3 的现有三项。

## 仓库里有什么、没有什么

有：上述配置、本说明、以及可复用的 [`skill.md`](skill.md)。

没有：Touch Portal 完整 `Documents/TouchPortal` 目录、`config.properties`、日志、helper 二进制、任何 IP、Webhook、API key，或其它 VPN / 代理凭据与配置内容。
