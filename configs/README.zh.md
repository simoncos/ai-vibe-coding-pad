**English:** [README.md](README.md)

# 导出的配置文件

本目录只存放可还原的配置，不含密钥、IP、日志或应用程序二进制。

| 路径 | 是什么 |
| --- | --- |
| [`inputconfig/joy-con-macropad.json`](inputconfig/joy-con-macropad.json) | 冻结的 InputConfig 1.11 预设 Joy-Con Macropad，20 条绑定，钉在合体的 Joy-Con (L/R) 上。与截至 2026-12-03 约 08:11 的实时映射一致：摇杆轴死区 0.55，ZL/ZR 为光标键，A 短按 Command+D、按住 450 ms 发 Command+Shift+D，X 短按 Command+R、没有长按，Plus 短按 Return、按住 3 秒发 Command+Enter。 |
| [`inputconfig/joy-con-macropad-diagram.svg`](inputconfig/joy-con-macropad-diagram.svg) | 为本仓库画的示意图。写出 A 的短按和 450 ms 长按、X 的短按 Command+R、Plus 短按和 3 秒 Steer 长按，以及 0.55 死区。书面键位才是准的：[`inputconfig/KEYMAP.zh.md`](inputconfig/KEYMAP.zh.md)。 |
| [`karabiner/grok-bot-dictation.json`](karabiner/grok-bot-dictation.json) | Karabiner-Elements complex modifications 导入文件。Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 变成 Command+D（官方 Dictate）。不是 Joy-Con 的映射程序。 |
| [`karabiner/grok-bot-dictation-rule-from-profile.json`](karabiner/grok-bot-dictation-rule-from-profile.json) | 从 `~/.config/karabiner/karabiner.json` 的 Default profile 抽出的同一条 rule。这不是完整的 Karabiner 配置，不要用它覆盖整个 `karabiner.json`。 |
| [`touch-portal/(main).tml`](touch-portal/(main).tml) | Touch Portal 第 1 页，应用内标题 Main（桌面页）。4×2，竖屏。`T` 里的换行要原样保留。 |
| [`touch-portal/Edit.tml`](touch-portal/Edit.tml) | Touch Portal 第 2 页，应用内标题 Edit。灰色 Main 按钮回到 `(main).tml`。 |
| [`codex/keybindings.json`](codex/keybindings.json) | 本仓库要改的 command id 示例，包括 `composer.steer`，以及把 `composer.submitInBackground` 解除绑定。不要用这个文件覆盖用户自己的 `~/.codex/keybindings.json`。见 [`codex/README.zh.md`](codex/README.zh.md#install-this-remap)。 |

不要提交或还原 `~/Documents/TouchPortal/config.properties`（可能含网卡和 IP）、`log.txt`，也不要提交 `Touch Portal Services BG.app` 二进制。`.gitignore` 单独列出 `log.txt`，因为 `*.log` 匹配不到这个文件名。Helper 的安装说明在仓库根目录 README 和 `skill.zh.md`。

三套方案和官方默认清单在[根目录 README](../README.zh.md#official-defaults)。这个目录里没有 WorkBuddy 或 ZCode 的文件。它们的设置在应用内：[WorkBuddy 或 ZCode 在前台时](../README.zh.md#front-apps)。只有当你认得 `Input.tml` 是这套配置里已经过时的那一页时，才把它移走。
