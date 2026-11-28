**中文：** [README.zh.md](README.zh.md)

# ChatGPT / Codex desktop keys

- Bundle id: `com.openai.codex` (ChatGPT.app on macOS)
- Restore to: `~/.codex/keybindings.json`
- **Restart ChatGPT / Codex** after a change. Do not fire shortcuts into a live thread just to test.

The exported file keeps the existing unbindings and rebinds session switching to the same Option+Up / Option+Down pair Grok Bot already uses. On disk the tokens are `Alt+Up` and `Alt+Down`: `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`.

| command | key | Notes |
| --- | --- | --- |
| `focusSideChat` | `null` | Left unbound |
| `navigateBack` | `null` | Left unbound |
| `focusMainChat` | `Alt+L` | Present, but it does not reliably focus the Codex composer. Voice input does not need that focus. Leave it. Do not add a Focus button for it. |
| `previousThread` | `Alt+Up` | Short command id, same style as the other entries in this file. |
| `nextThread` | `Alt+Down` | The Next command. |

## Official defaults and this remap

| | Official default | Value in this file |
| --- | --- | --- |
| Dictate | Command+Shift+D | Not in this file. The app default is unchanged. Joy-Con X sends this chord directly. |
| `previousThread` | Command+Option+Left. An earlier Touch Portal page sent this chord. In this file’s token style that is `Command+Alt+Left`. The current Edit page sends Option+Up. | `Alt+Up` |
| `nextThread` | Command+Option+Right (`Command+Alt+Right` in the same token style) | `Alt+Down` |

An older draft of this README also named Command+Option+[ next to Command+Option+Left for `previousThread`, and did not name a matching Command+Option+]. That bracket chord is not in `keybindings.json`. The root README and that earlier page record Left / Right, and `skill.md` cites `Command+Alt+Left` as the official token shape. This repo treats Left / Right as the official pair. The bracket chord is not a second default stored here.

Grok Bot’s own session keys are already Option+Up / Option+Down, so Grok Bot is not edited. Official Grok Bot Dictate is Command+D and cannot be changed in that app. Official Grok Bot Focus prompt is Command+I. The Edit page’s Prev Session / Next Session buttons send only Option+Up / Option+Down, and both apps share that pair after this remap. Grok Dictate on that page sends Command+D and Codex Dictate sends Command+Shift+D. Those buttons do not open the app. While Grok Bot is frontmost, Karabiner still rewrites the Codex Dictate chord to Command+D.

The full before/after table for the stack is in the [root README](../../README.md).
