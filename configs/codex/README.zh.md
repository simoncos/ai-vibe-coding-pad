**English:** [README.md](README.md)

# ChatGPT / Codex 桌面端键位

- 应用 bundle id：`com.openai.codex`（macOS 上的 ChatGPT.app）
- 文件还原到：`~/.codex/keybindings.json`
- 改完后需要 **重启 ChatGPT / Codex** 才会生效。不要为了测试往正在进行的对话里发快捷键。

导出的文件保留了原有的解除绑定，并把会话切换改成 Grok Bot 已经在用的 Option+Up / Option+Down。写在文件里的记号是 `Alt+Up` 和 `Alt+Down`：用 `Alt` 而不是 `Option`，用 `Up` / `Down` 而不是 `ArrowUp` / `ArrowDown`。

| command | key | 说明 |
| --- | --- | --- |
| `focusSideChat` | `null` | 保持解除绑定 |
| `navigateBack` | `null` | 保持解除绑定 |
| `focusMainChat` | `Alt+L` | 写在文件里，但不能可靠聚焦 Codex 输入框。语音输入不需要先聚焦。保留即可，不要再为它做 Focus 按钮。 |
| `previousThread` | `Alt+Up` | 短 command id，和本文件其它项同一风格。 |
| `nextThread` | `Alt+Down` | Next 对应的命令。 |

## 官方默认和这次改键

| | 官方默认 | 本文件中的值 |
| --- | --- | --- |
| Dictate | Command+Shift+D | 不在本文件里。应用默认未改。Joy-Con 的 X 直接发这个和弦。 |
| `previousThread` | Command+Option+Left。更早的一版 Touch Portal 页面发的是这个键。按本文件的键名写法，是 `Command+Alt+Left`。当前 Edit 页发的是 Option+Up。 | `Alt+Up` |
| `nextThread` | Command+Option+Right（同一套写法是 `Command+Alt+Right`） | `Alt+Down` |

这份 README 的旧稿还在 Command+Option+Left 旁边写了 Command+Option+[，当作 `previousThread` 的官方默认，并且没有写出对应的 Command+Option+]。那个方括号和弦不在 `keybindings.json` 里。根目录 README 和那一版更早的页面记的是 Left / Right，`skill.md` 用 `Command+Alt+Left` 说明官方键名的写法。本仓库把官方组合记为 Left / Right。方括号和弦不是这里保存的第二套默认。

Grok Bot 自己的会话键已经是 Option+Up / Option+Down，所以不用改 Grok Bot。Grok Bot 官方 Dictate 是 Command+D，应用内不能改。Grok Bot 官方 Focus prompt 是 Command+I。Edit 页的 Prev Session / Next Session 只发 Option+Up / Option+Down，改完之后两个应用共用这一对。该页的 Grok Dictate 发 Command+D，Codex Dictate 发 Command+Shift+D。这两个按钮不打开应用。Grok Bot 在前台时，Karabiner 仍会把 Codex Dictate 的和弦改成 Command+D。

整套配置的前后对照表在[根目录 README](../../README.zh.md)。
