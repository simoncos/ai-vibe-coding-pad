# 导出的配置文件

本目录只存放可还原的配置，不含密钥、IP、日志或应用程序二进制。

| 路径 | 是什么 |
| --- | --- |
| `karabiner/grok-bot-dictation.json` | Karabiner-Elements **complex modifications** 导入文件。Grok Bot（`com.anysphere.sand`）在前台时，把 Command+Shift+D 映射为 Command+D（官方 Dictate）。 |
| `karabiner/grok-bot-dictation-rule-from-profile.json` | 从本机 `~/.config/karabiner/karabiner.json` 的 Default profile 里抽出的同一条 rule。这不是完整的 Karabiner 配置，不要用它覆盖整个 `karabiner.json`。 |
| `touch-portal/(main).tml` | Touch Portal 主页（4×2，竖屏）。 |
| `touch-portal/Input.tml` | Touch Portal 第二页（滚动与返回主页）。 |
| `codex/keybindings.json` | ChatGPT / Codex 桌面端 `~/.codex/keybindings.json`。 |

不要提交或还原 `~/Documents/TouchPortal/config.properties`（可能含网卡与 IP）、`log.txt`，也不要提交 `Touch Portal Services BG.app` 二进制。Helper 的安装说明见仓库根目录 README 与 `skill.md`。
