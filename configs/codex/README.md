**中文：** [README.zh.md](README.zh.md)

# ChatGPT / Codex desktop keys

- Bundle id: `com.openai.codex` (ChatGPT.app on macOS)
- The user’s file is `~/.codex/keybindings.json`. Do not overwrite it with the copy in this folder.
- **Restart ChatGPT / Codex** after a change. Do not fire shortcuts into a live thread just to test.

[`keybindings.json`](keybindings.json) in this folder is an example of the two command ids this stack changes, plus other entries that were already on one machine (`focusSideChat` and `navigateBack` set to `null`, and `focusMainChat` set to `Alt+L`). Those other entries are not required. Setups 1, 2, and 3 all send Option+Up / Option+Down for previous and next session. Codex matches those chords only after the procedure below. Grok Bot already uses them and is not edited.

On disk the tokens are `Alt+Up` and `Alt+Down`: `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`.

| command | key | Notes |
| --- | --- | --- |
| `focusSideChat` | `null` | Example of a null unbinding already on one machine. Not required. Leave whatever the user’s file already has. |
| `navigateBack` | `null` | Same. |
| `focusMainChat` | `Alt+L` | Present on that machine, but it does not reliably focus the Codex composer. This input-focus problem is still unsolved. Dictate does not need the composer focused first. Command+I is only Grok Bot’s Focus prompt and is not on the pads. Do not add a Focus or Blur button, and do not copy this row in unless it is already there. |
| `previousThread` | `Alt+Up` | The one command id this stack sets. Short command id, same style as the other entries. |
| `nextThread` | `Alt+Down` | The other command id this stack sets. |

<a id="install-this-remap"></a>

## Install this remap

Setups 1, 2, and 3 share this procedure. Do not replace `~/.codex/keybindings.json` with the file in this repo.

1. Quit ChatGPT / Codex.
2. If `~/.codex/keybindings.json` already exists, copy it aside first (for example `~/.codex/keybindings.json.bak`).
3. The file is a JSON array of objects with `command` and `key`. Change only the objects whose `command` is `previousThread` or `nextThread`:
   - `previousThread` → `"key": "Alt+Up"`
   - `nextThread` → `"key": "Alt+Down"`
4. If either command id is missing, add only that object. Do not add the other objects from the repo file.
5. Leave every other entry as it is, including entries whose `key` is `null`.
6. If the file does not exist yet, create an array that contains only those two objects.
7. Restart ChatGPT / Codex.

## Official defaults and this remap

| | What this repo can show | Value this stack writes |
| --- | --- | --- |
| Dictate | Command+Shift+D is the app’s own dictate shortcut. It is not in this file, and it is unchanged. Joy-Con X sends this chord directly. | Not in this file. |
| `previousThread` | Not stored in this file as Command+Option+Left. An earlier Touch Portal page in this project sent that chord. That is a previous-page example. A draft of this README also named Command+Option+[. That was a draft example, not an official app default, and no config file contains it. | `Alt+Up` |
| `nextThread` | Not stored in this file as Command+Option+Right. The same earlier page sent that chord (previous-page example). | `Alt+Down` |

This file uses `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`. Older wording that cites `Command+Alt+Left` was showing that token style, not a binding stored here.

Grok Bot’s own session keys are already Option+Up / Option+Down, so Grok Bot is not edited. Official Grok Bot Dictate is Command+D and cannot be changed in that app. Official Grok Bot Focus prompt is Command+I. The Edit page’s Prev Session / Next Session buttons, and Joy-Con L / R, send only Option+Up / Option+Down. Grok Dictate on that page sends Command+D and Codex Dictate sends Command+Shift+D. Those buttons do not open the app. While Grok Bot is frontmost, Karabiner still rewrites the Codex Dictate chord to Command+D.

The full comparison for the stack is in the [root README](../../README.md).
