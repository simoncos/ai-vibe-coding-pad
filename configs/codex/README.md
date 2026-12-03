**中文：** [README.zh.md](README.zh.md)

# ChatGPT / Codex desktop keys

- Bundle id: `com.openai.codex` (ChatGPT.app on macOS)
- The user’s file is `~/.codex/keybindings.json`. Do not overwrite it with the copy in this folder.
- **Restart ChatGPT / Codex** after a change. The shortcut applies only after that restart. Do not inject keys into a live chat or an open approval just to try it.

[`keybindings.json`](keybindings.json) in this folder is an example of the command ids this repository changes, plus other entries that were already on one machine (`focusSideChat` and `navigateBack` set to `null`, and `focusMainChat` set to `Alt+L`). Those other entries are not required. Setups 1, 2, and 3 all send Option+Up / Option+Down for previous and next session. Codex matches those shortcuts only after the procedure below. Grok Bot already uses them and is not edited.

The same file binds Steer and unbinds send-in-background. Joy-Con Plus (Setup 2) sends Command+Enter when held for 3 seconds, and that chord is Steer only after `composer.steer` is set and `composer.submitInBackground` is `null`. Steer had no factory default shortcut. Send-in-background did: its factory default was `CmdOrCtrl+Enter`, which is why a Plus hold used to do something without Steering. It sent the message in the background. The Edit page and Free3 Enter keys stay Return. They do not send Steer.

On disk the session tokens are `Alt+Up` and `Alt+Down`: `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`. Steer is written `CmdOrCtrl+Enter`.

| command | key | Notes |
| --- | --- | --- |
| `focusSideChat` | `null` | Example of a null unbinding already on one machine. Not required. Leave whatever the user’s file already has. |
| `navigateBack` | `null` | Same. |
| `focusMainChat` | `Alt+L` | Present on that machine. It does not reliably focus the Codex composer. Dictate does not need the composer focused first. See [Known limitations](../../README.md#known-limitations). Do not copy this row in unless it is already there. |
| `previousThread` | `Alt+Up` | One command id this repository sets. Short command id, same style as the other entries. |
| `nextThread` | `Alt+Down` | Another command id this repository sets. |
| `composer.steer` | `CmdOrCtrl+Enter` | Added. Steer had no factory default shortcut. Joy-Con Plus sends this when held for 3 seconds. |
| `composer.submitInBackground` | `null` | Unbound. The factory default was `CmdOrCtrl+Enter`. Leaving that default in place makes a Plus hold send in the background instead of Steering. |

<a id="install-this-remap"></a>

## Install this remap

Setups 1, 2, and 3 share this procedure. Do not replace `~/.codex/keybindings.json` with the file in this repo.

1. Quit ChatGPT / Codex.
2. If `~/.codex/keybindings.json` already exists, copy it aside first (for example `~/.codex/keybindings.json.bak`).
3. The file is a JSON array of objects with `command` and `key`. Change only the objects whose `command` is one of these four:
   - `previousThread` → `"key": "Alt+Up"`
   - `nextThread` → `"key": "Alt+Down"`
   - `composer.steer` → `"key": "CmdOrCtrl+Enter"`
   - `composer.submitInBackground` → `"key": null`
4. If one of those command ids is missing, add only that object. Do not add `focusSideChat`, `navigateBack`, or `focusMainChat` from the repo file unless the user’s file already has them.
5. Leave every other entry as it is, including entries whose `key` is `null`.
6. If the file does not exist yet, create an array that contains only those four objects.
7. Restart ChatGPT / Codex. The shortcut applies only after that restart. Do not inject keys into a live chat or an open approval just to try it.

## What this file changes

| command | Written value |
| --- | --- |
| Dictate | Not in this file. The app shortcut stays Command+Shift+D. Joy-Con A sends that chord when held for 450 ms. A short press of A sends Command+D. X sends Command+R (Refresh) on a short press and has no hold. |
| `previousThread` | `Alt+Up` |
| `nextThread` | `Alt+Down` |
| `composer.steer` | `CmdOrCtrl+Enter` |
| `composer.submitInBackground` | `null` |

The file uses `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`. Steer uses `CmdOrCtrl+Enter`.

Grok Bot’s own session keys are already Option+Up / Option+Down, so Grok Bot is not edited. The Edit page’s Prev Session / Next Session buttons, and Joy-Con L / R, send only Option+Up / Option+Down. WorkBuddy and ZCode are not in this file. Their in-app rows are in the [root README](../../README.md#front-apps). The full in-app and other-tool inventory, including these Codex rows, is in the [root README](../../README.md#official-defaults).

## Earlier drafts

An earlier Touch Portal page in this project sent Command+Option+Left and Command+Option+Right for previous and next session. Those shortcuts are not stored in `keybindings.json`. A draft of this README also named Command+Option+[. That was a draft example, not an official app default, and no config file in this repository contains it. Older wording that cites `Command+Alt+Left` was showing the file’s token style (`Alt`, not `Option`), not a binding stored in the file.
