# ChatGPT / Codex 桌面端键位

- 应用 bundle id：`com.openai.codex`（macOS 上的 ChatGPT.app）
- 文件还原到：`~/.codex/keybindings.json`
- 改完后需要 **重启 ChatGPT / Codex** 才会生效。不要只为测试而在对话里乱发快捷键。

本文件在保留原有解除绑定的前提下，把会话切换改成与 Grok Bot 相同的 Option+Up / Option+Down：

| command | key | 说明 |
| --- | --- | --- |
| `focusSideChat` | `null` | 保持解除绑定 |
| `navigateBack` | `null` | 保持解除绑定 |
| `focusMainChat` | `Alt+L` | 已写入但实测不能可靠聚焦 Codex 输入框；语音输入不需要先聚焦。保留即可，不必再为聚焦做按钮。 |
| `previousThread` | `Alt+Up` | 官方 command id（短名，与文件中其它项一致）。macOS 默认还包括 Command+Option+Left 与 Command+Option+[。 |
| `nextThread` | `Alt+Down` | 对应 Next。键名写法与官方 registry / 本文件一致：用 `Alt` 和 `Up`/`Down`，不是 `Option+ArrowUp`。 |

Grok Bot 原生已是 Option+Up / Option+Down 切换会话，无需改 Grok。Touch Portal 主页的 Prev Session / Next Session 只发 Option+Up / Option+Down，两套应用共用这一对键。
