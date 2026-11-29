**中文：** [README.zh.md](README.zh.md)

# ChatGPT / Codex desktop keys

- Bundle id: `com.openai.codex` (ChatGPT.app on macOS)
- The user’s file is `~/.codex/keybindings.json`. Do not overwrite it with the copy in this folder.
- **Restart ChatGPT / Codex** after a change. Do not fire shortcuts into a live thread just to test.

[`keybindings.json`](keybindings.json) in this folder is an example of the two command ids this repository changes, plus other entries that were already on one machine (`focusSideChat` and `navigateBack` set to `null`, and `focusMainChat` set to `Alt+L`). Those other entries are not required. Setups 1, 2, and 3 all send Option+Up / Option+Down for previous and next session. Codex matches those shortcuts only after the procedure below. Grok Bot already uses them and is not edited.

On disk the tokens are `Alt+Up` and `Alt+Down`: `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`.

| command | key | Notes |
| --- | --- | --- |
| `focusSideChat` | `null` | Example of a null unbinding already on one machine. Not required. Leave whatever the user’s file already has. |
| `navigateBack` | `null` | Same. |
| `focusMainChat` | `Alt+L` | Present on that machine. It does not reliably focus the Codex composer. Dictate does not need the composer focused first. See [Known limitations](../../README.md#known-limitations). Do not copy this row in unless it is already there. |
| `previousThread` | `Alt+Up` | The one command id this repository sets. Short command id, same style as the other entries. |
| `nextThread` | `Alt+Down` | The other command id this repository sets. |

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

## What this file changes

| command | Written value |
| --- | --- |
| Dictate | Not in this file. The app shortcut stays Command+Shift+D. Joy-Con X sends that shortcut directly. |
| `previousThread` | `Alt+Up` |
| `nextThread` | `Alt+Down` |

The file uses `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`.

Grok Bot’s own session keys are already Option+Up / Option+Down, so Grok Bot is not edited. The Edit page’s Prev Session / Next Session buttons, and Joy-Con L / R, send only Option+Up / Option+Down. The comparison of app defaults and what this repository sends is in the [root README](../../README.md#official-defaults).

## Earlier drafts

An earlier Touch Portal page in this project sent Command+Option+Left and Command+Option+Right for previous and next session. Those shortcuts are not stored in `keybindings.json`. A draft of this README also named Command+Option+[. That was a draft example, not an official app default, and no config file in this repository contains it. Older wording that cites `Command+Alt+Left` was showing the file’s token style (`Alt`, not `Option`), not a binding stored in the file.
