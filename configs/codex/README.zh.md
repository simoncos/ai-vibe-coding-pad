**English:** [README.md](README.md)

# ChatGPT / Codex 桌面端键位

- 应用 bundle id：`com.openai.codex`（macOS 上的 ChatGPT.app）
- 用户自己的文件是 `~/.codex/keybindings.json`。不要用本目录里的副本整份覆盖它。
- 改完后需要 **重启 ChatGPT / Codex** 才会生效。不要为了测试往正在进行的对话里发快捷键。

本目录的 [`keybindings.json`](keybindings.json) 只是示例：它写出本套配置要改的两条 command id，另外还带着某一台机器上已经有的条目（`focusSideChat` 和 `navigateBack` 为 `null`，`focusMainChat` 为 `Alt+L`）。那些其它条目不是必需的。方案 1、2、3 的上一个 / 下一个会话都发 Option+Up / Option+Down。Codex 要按下面的步骤改过，才会跟上这组键。Grok Bot 本来就是这组键，不用改。

写在文件里的记号是 `Alt+Up` 和 `Alt+Down`：用 `Alt` 而不是 `Option`，用 `Up` / `Down` 而不是 `ArrowUp` / `ArrowDown`。

| command | key | 说明 |
| --- | --- | --- |
| `focusSideChat` | `null` | 某一台机器上已有的 null 解除绑定，示例而已。不是必需的。用户文件里原来是什么就留什么。 |
| `navigateBack` | `null` | 同上。 |
| `focusMainChat` | `Alt+L` | 那台机器上有这一条，但不能可靠聚焦 Codex 输入框。这个输入焦点问题仍未解决。听写不需要先让输入框获得焦点。Command+I 只是 Grok Bot 的 Focus prompt，面板上没有这个键。不要为它做 Focus 或 Blur 按钮，文件里原来没有就不要抄进去。 |
| `previousThread` | `Alt+Up` | 本套配置要改的一条 command id。短 id，和文件里其它项同一风格。 |
| `nextThread` | `Alt+Down` | 本套配置要改的另一条 command id。 |

<a id="install-this-remap"></a>

## 安装这次改键

方案 1、2、3 共用这一套步骤。不要用仓库里的文件替换 `~/.codex/keybindings.json`。

1. 退出 ChatGPT / Codex。
2. 如果 `~/.codex/keybindings.json` 已经存在，先复制一份留底（例如 `~/.codex/keybindings.json.bak`）。
3. 这个文件是 JSON 数组，每一项有 `command` 和 `key`。只改 `command` 为 `previousThread` 或 `nextThread` 的项：
   - `previousThread` → `"key": "Alt+Up"`
   - `nextThread` → `"key": "Alt+Down"`
4. 如果缺了其中一条，只补上那一条。不要把仓库示例里的其它项加进去。
5. 其余每一项都原样保留，包括 `"key"` 为 `null` 的解除绑定。
6. 如果这个文件还不存在，新建一个数组，里面只放这两条。
7. 重启 ChatGPT / Codex。

## 官方默认和这次改键

| | 本仓库能说明的 | 本套配置写入的值 |
| --- | --- | --- |
| Dictate | Command+Shift+D 是应用自己的听写快捷键。它不在这个文件里，也没有改。Joy-Con 的 X 直接发这个和弦。 | 不在这个文件里。 |
| `previousThread` | 这个文件里没有把 Command+Option+Left 存成这条命令。本项目更早的一版 Touch Portal 页面发过那个和弦，那是上一页的例子。这份 README 的旧稿还写过 Command+Option+[。那是草稿里的例子，不是应用的官方默认，任何配置文件里都没有它。 | `Alt+Up` |
| `nextThread` | 这个文件里没有把 Command+Option+Right 存成这条命令。同一版更早的页面发过那个和弦（上一页的例子）。 | `Alt+Down` |

这个文件用 `Alt` 而不是 `Option`，用 `Up` / `Down` 而不是 `ArrowUp` / `ArrowDown`。旧文里的 `Command+Alt+Left` 只是在说明这种写法，不是这里存着的绑定。

Grok Bot 自己的会话键已经是 Option+Up / Option+Down，所以不用改 Grok Bot。Grok Bot 官方 Dictate 是 Command+D，应用内不能改。Grok Bot 官方 Focus prompt 是 Command+I。Edit 页的 Prev Session / Next Session，以及 Joy-Con 的 L / R，只发 Option+Up / Option+Down。该页的 Grok Dictate 发 Command+D，Codex Dictate 发 Command+Shift+D。这两个按钮不打开应用。Grok Bot 在前台时，Karabiner 仍会把 Codex Dictate 的和弦改成 Command+D。

整套配置的对照表在[根目录 README](../../README.zh.md)。
