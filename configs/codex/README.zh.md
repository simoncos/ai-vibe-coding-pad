**English:** [README.md](README.md)

# ChatGPT / Codex 桌面端键位

- 应用 bundle id：`com.openai.codex`（macOS 上的 ChatGPT.app）
- 用户自己的文件是 `~/.codex/keybindings.json`。不要用本目录里的副本整份覆盖它。
- 改完后需要 **重启 ChatGPT / Codex** 才会生效。快捷键要等这次重启之后才应用。不要为了试一下，往正在进行的对话或一条打开的审批里注入按键。

本目录的 [`keybindings.json`](keybindings.json) 只是示例：它写出本仓库要改的 command id，另外还带着某一台机器上已经有的条目（`focusSideChat` 和 `navigateBack` 为 `null`，`focusMainChat` 为 `Alt+L`）。那些其它条目不是必需的。方案 1、2、3 的上一个 / 下一个会话都发 Option+Up / Option+Down。Codex 要按下面的步骤改过，才会跟上这组快捷键。Grok Bot 本来就是这组键，不用改。

同一份文件还绑定了 Steer，并解除了后台发送。Joy-Con 的 Plus（方案 2）按住 3 秒会发 Command+Enter。只有把 `composer.steer` 设上，并且把 `composer.submitInBackground` 设成 `null`，这个和弦才是 Steer。Steer 没有出厂快捷键。后台发送有：出厂默认是 `CmdOrCtrl+Enter`。所以以前按住 Plus 会有反应，但并不是 Steer，它把消息发到了后台。Edit 页和 Free3 的 Enter 仍是 Return。它们不发 Steer。

写在文件里的会话记号是 `Alt+Up` 和 `Alt+Down`：用 `Alt` 而不是 `Option`，用 `Up` / `Down` 而不是 `ArrowUp` / `ArrowDown`。Steer 写成 `CmdOrCtrl+Enter`。

| command | key | 说明 |
| --- | --- | --- |
| `focusSideChat` | `null` | 某一台机器上已有的 null 解除绑定，示例而已。不是必需的。用户文件里原来是什么就留什么。 |
| `navigateBack` | `null` | 同上。 |
| `focusMainChat` | `Alt+L` | 那台机器上有这一条，但不能可靠聚焦 Codex 输入框。听写不需要先让输入框获得焦点。见根目录 README 的[已知限制](../../README.zh.md#known-limitations)。文件里原来没有就不要抄进去。 |
| `previousThread` | `Alt+Up` | 本仓库要改的一条 command id。短 id，和文件里其它项同一风格。 |
| `nextThread` | `Alt+Down` | 本仓库要改的另一条 command id。 |
| `composer.steer` | `CmdOrCtrl+Enter` | 新加的。Steer 没有出厂快捷键。Joy-Con 的 Plus 按住 3 秒发送这一条。 |
| `composer.submitInBackground` | `null` | 解除绑定。出厂默认是 `CmdOrCtrl+Enter`。留着这个默认时，按住 Plus 会后台发送，而不是 Steer。 |

<a id="install-this-remap"></a>

## 安装这次改键

方案 1、2、3 共用这一套步骤。不要用仓库里的文件替换 `~/.codex/keybindings.json`。

1. 退出 ChatGPT / Codex。
2. 如果 `~/.codex/keybindings.json` 已经存在，先复制一份留底（例如 `~/.codex/keybindings.json.bak`）。
3. 这个文件是 JSON 数组，每一项有 `command` 和 `key`。只改 `command` 为下面四条之一的项：
   - `previousThread` → `"key": "Alt+Up"`
   - `nextThread` → `"key": "Alt+Down"`
   - `composer.steer` → `"key": "CmdOrCtrl+Enter"`
   - `composer.submitInBackground` → `"key": null`
4. 如果缺了其中一条，只补上那一条。用户文件里原来没有 `focusSideChat`、`navigateBack` 或 `focusMainChat` 时，不要从仓库示例里加进去。
5. 其余每一项都原样保留，包括 `"key"` 为 `null` 的解除绑定。
6. 如果这个文件还不存在，新建一个数组，里面只放这四条。
7. 重启 ChatGPT / Codex。快捷键要等这次重启之后才应用。不要为了试一下，往正在进行的对话或一条打开的审批里注入按键。

## 这个文件改什么

| command | 写入的值 |
| --- | --- |
| Dictate | 不在这个文件里。应用自己的听写快捷键仍是 Command+Shift+D。Joy-Con 的 A 按住 450 ms 发这个和弦。A 短按发 Command+D。X 短按发送 Command+R（Refresh），没有长按。 |
| `previousThread` | `Alt+Up` |
| `nextThread` | `Alt+Down` |
| `composer.steer` | `CmdOrCtrl+Enter` |
| `composer.submitInBackground` | `null` |

这个文件用 `Alt` 而不是 `Option`，用 `Up` / `Down` 而不是 `ArrowUp` / `ArrowDown`。Steer 用 `CmdOrCtrl+Enter`。

Grok Bot 自己的会话键已经是 Option+Up / Option+Down，所以不用改 Grok Bot。Edit 页的 Prev Session / Next Session，以及 Joy-Con 的 L / R，只发 Option+Up / Option+Down。WorkBuddy 和 ZCode 不在这个文件里。它们的应用内设置在[根目录 README](../../README.zh.md#front-apps)。完整的应用内设置和其它工具清单，包括这里的 Codex 几行，在[根目录 README](../../README.zh.md#official-defaults)。

## 更早的草稿

本项目更早的一版 Touch Portal 页面，上一个 / 下一个会话发的是 Command+Option+Left 和 Command+Option+Right。这两个快捷键不在 `keybindings.json` 里。这份 README 的旧稿还写过 Command+Option+[。那是草稿里的例子，不是应用的官方默认，本仓库的任何配置文件里都没有它。旧文里的 `Command+Alt+Left` 只是在说明文件里的记号（用 `Alt` 不用 `Option`），不是这里存着的绑定。
