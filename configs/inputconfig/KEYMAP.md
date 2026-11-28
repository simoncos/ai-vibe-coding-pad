**中文：** [KEYMAP.zh.md](KEYMAP.zh.md)

# Joy-Con Macropad keymap

Frozen preset, exported from official InputConfig 1.11 on 28 November 2026, about 23:57 Asia/Shanghai. Hold the fused Joy-Con (L/R) pair like a Switch, not sideways.

The written table below is the authority. The InputConfig screenshot is the primary picture of the in-app layout, and some of its labels are cut off by the UI. A supplementary diagram with the full wording is at the bottom of this page.

Restore steps: [README.md](README.md). How this sits next to Free3 + iPhone: the comparison table in the [root README](../../README.md).

## In-app layout

![InputConfig layout of the Joy-Con Macropad preset](joy-con-macropad-layout.png)

What the screenshot shows, including labels the UI truncates:

| On-screen label | Full mapping |
| --- | --- |
| L — Prev Session (Option+Up) | L sends Option+Up |
| R — Next Session (Option+Down) | R sends Option+Down |
| − — Escape | Minus sends Escape |
| + — Enter (Return) | Plus sends Return |
| Left stick — Mission Control (Control+Up) +3 | Up is Control+Up. The “+3” is the other three directions: Down is Control+Down (Application Windows), Left is Control+Left (Space Left), Right is Control+Right (Space Right) |
| D-pad up / down / left, and “Right: Space Right (Co…” | Same four chords as the left stick. The cut-off line is Space Right (Control+Right) |
| Y — Tab | Y sends Tab |
| B — Delete (Backspace), repeats while held | B sends Delete (Backspace). `keyRepeat` is on, so a hold follows the system key-repeat delay and interval |
| X — “Open Codex (ChatGPT), wait, then Command+S…” | X opens `/Applications/ChatGPT.app`, waits 400 ms, then sends Command+Shift+D |
| A — “Open Grok Bot, wait, then Command+D (Dict…” | A opens `/Applications/Grok Bot.app`, waits 400 ms, then sends Command+D |
| Right stick — Scroll Up (Page Up) +1 | Up is Page Up. The “+1” is Page Down. Left and right are unbound |
| ZL, ZR | Drawn, with no action. Unbound |
| Capture, Home | Drawn along the bottom of this view, with no action. Unbound |

The footer of that screenshot is an InputConfig notice: macOS does not report SL or SR, and Joy-Con motion is read when macOS reports it. This preset does not bind SL, SR, or motion.

Stick clicks (L3 / R3) are unbound. They are not given an action label in the screenshot.

## Authoritative mapping

18 bindings. `buttonFamily` is `nintendo`. The preset is pinned to the fused pair (`controllerModel` `joycon-pair`, custom name `Joy-Con (L/R)`).

| Control | Sends |
| --- | --- |
| Left stick up, D-pad up | Control+Up — Mission Control |
| Left stick down, D-pad down | Control+Down — Application Windows |
| Left stick left, D-pad left | Control+Left — Space Left |
| Left stick right, D-pad right | Control+Right — Space Right |
| Right stick up | Page Up |
| Right stick down | Page Down |
| Right stick left, right stick right | Unbound |
| L | Option+Up — Prev Session |
| R | Option+Down — Next Session |
| Y | Tab |
| B | Delete (Backspace). Key repeat is on |
| A | Open `/Applications/Grok Bot.app`, wait 400 ms, then Command+D (Grok Bot Dictate) |
| X | Open `/Applications/ChatGPT.app`, wait 400 ms, then Command+Shift+D (Codex Dictate) |
| Plus | Enter (Return) |
| Minus | Escape |
| ZL, ZR, Capture, Home, L3, R3 | Unbound |

A used to be a tap/hold. The frozen preset replaces that with the open-app macro above. Leave it that way.

There is no Command+Tab on this layout. In setup 1, Command+Tab stays on HanLinYue Free3.

### What A and X actually do

Both are macros (`macroSteps`), not a single key chord.

- **A.** Open `/Applications/Grok Bot.app` (`systemActionKind` `opa`), then after 400 ms tap D with Left Command. Each step is held 50 ms.
- **X.** Open `/Applications/ChatGPT.app`, then after 400 ms tap D with Left Command and Left Shift. Each step is held 50 ms.

Stick axes in the export: left stick X is axis 0, left stick Y is axis 1, right stick Y is axis 3. Direction `-` is up or left, `+` is down or right. Deadzone is 0.3. Right stick X (axis 2) has no binding. USB HID usage ids stored next to those actions are listed at the end of this page, so the JSON can be checked against the table.

## Emergency stop

Hold Minus and Plus for 3 seconds, or choose Deactivate on the menu-bar InputConfig icon. The three-second hold works even if Minus and Plus are remapped.

## Caveats

These are recorded on purpose. Do not “fix” them by editing this frozen preset.

1. If Grok Bot lost focus because its upper area was clicked, pressing A may not bring Grok Bot back to the front.
2. Pressing A while Codex (ChatGPT.app) is frontmost switches to Grok Bot, then starts Grok Bot dictate. That is intentional. Use X for Codex dictate. Leave the mapping as it is.
3. A waits about 0.4 seconds even when Grok Bot is already frontmost, because the macro always opens the app and then waits. X has the same wait.
4. InputConfig’s synthetic key events may not be seen by Karabiner. The Grok Bot-only Karabiner rule (Command+Shift+D → Command+D while `com.anysphere.sand` is frontmost) therefore does not apply to Joy-Con presses. That is why A sends Command+D directly and X sends Command+Shift+D directly.

## Compared with the other two setups

Three setups are documented. This page is setup 2. The full table is in the [root README](../../README.md).

The Touch Portal Main page and this preset both have Mission Control, Application Windows, Space Left, Space Right, and Scroll Up / Down. The Edit page and this preset both have Tab’s neighbor keys for sessions, plus Delete, Escape, Enter, and Dictate. Tab itself is on Main (the phone) and on Y (the Joy-Con).

What the Joy-Con does that the phone does not: Delete repeats while held; A and X open Grok Bot or Codex, wait 400 ms, then send the dictate chord. The phone’s Grok Dictate and Codex Dictate send only the chord.

What the Joy-Con does not have: Command+Tab. That stays on Free3 in setup 1. The pure-iPhone setup (setup 3) also has no Command+Tab; it uses Mission Control.

As of 29 November 2026, the Joy-Con was the better of the Joy-Con and Free3 + iPhone setups. The pure-iPhone pages are documented too. All three stay in this repo.

## Official defaults and current remaps

“Official” means the app’s own shortcut. “Current” means what this repo’s stack does after the changes below. The Touch Portal page and the Karabiner rule are unchanged. `configs/codex/keybindings.json` is unchanged by the Joy-Con work.

| | Official default | Current in this stack |
| --- | --- | --- |
| Grok Bot Dictate | Command+D. It cannot be changed in the app. | Still Command+D. Joy-Con A opens Grok Bot and sends Command+D. |
| Grok Bot Focus prompt | Command+I | Still Command+I. None of the three setups puts this on a pad button. |
| Grok Bot previous / next session | Option+Up / Option+Down | Unchanged. The Touch Portal Prev/Next Session buttons and Joy-Con L/R send these chords. |
| Codex Dictate | Command+Shift+D | Still Command+Shift+D. The Edit page sends that chord and does not open the app. Joy-Con X opens ChatGPT.app and then sends it. |
| Codex previous session (`previousThread`) | Not in `configs/codex/keybindings.json`. That file only stores `Alt+Up` for this command. An earlier Touch Portal page in this project sent Command+Option+Left. That is a previous-page example. A draft of `configs/codex/README.md` also named Command+Option+[. That was a draft example, not an official app default, and no config file contains it. | `Alt+Up`. The Edit page and Joy-Con L send Option+Up. |
| Codex next session (`nextThread`) | Not in `configs/codex/keybindings.json`. The same earlier page sent Command+Option+Right (previous-page example). | `Alt+Down`. The Edit page and Joy-Con R send Option+Down. |
| Karabiner 17.0.0 | Neither app ships this rule. | Unchanged. Only while Grok Bot (`com.anysphere.sand`) is frontmost, Command+Shift+D is rewritten to Command+D. That covers the keyboard and the Edit page’s Codex Dictate button, not Joy-Con presses. |
| Touch Portal pages | Not an application default. | Two free 4×2 pages, Main (desktop) and Edit. |

`configs/codex/keybindings.json` records `Alt+Up` and `Alt+Down` for those two command ids. Command+Option+Left / Right are a previous-page example. Command+Option+[ is a draft example from an older copy of `configs/codex/README.md`, not an official app default. Older wording that cites `Command+Alt+Left` was showing token style (`Alt`, not `Option`), not a binding stored in the file. The file uses `Up` / `Down`, not `ArrowUp` / `ArrowDown`. All three setups install that remap with [`../codex/README.md`](../codex/README.md#install-this-remap). Do not replace the user’s keybindings file with the repo copy. ChatGPT / Codex must be restarted after that file changes.

`focusMainChat` remains `Alt+L` in the keybindings file. It does not reliably focus the Codex composer. Voice input does not need that focus. Do not add a Focus button. Command+I is Grok Bot’s Focus prompt only.

## Diagram

The drawing below is a supplement so the truncated screenshot labels can be read in full. The screenshot above is the in-app layout Simon exported. On this layout, Capture sits below the left directional buttons, and Home sits below the right stick. The screenshot draws those two unbound buttons along the bottom of its view. The controller graphic in the screenshot is InputConfig’s own UI (third-party).

![Labeled Joy-Con diagram with complete action names](joy-con-macropad-diagram.svg)

## Export cross-check

Button indexes and HID usage ids below are the values stored in [`joy-con-macropad.json`](joy-con-macropad.json). The action names are the preset’s own notes.

| Button index | Control |
| --- | --- |
| 0 | B |
| 1 | A |
| 2 | Y |
| 3 | X |
| 4 | L |
| 5 | R |
| 8 | Minus |
| 9 | Plus |

| HID usage id | Key in this preset |
| --- | --- |
| 224 | Left Control |
| 225 | Left Shift |
| 226 | Left Option |
| 227 | Left Command |
| 82 | Up |
| 81 | Down |
| 80 | Left |
| 79 | Right |
| 75 | Page Up |
| 78 | Page Down |
| 43 | Tab |
| 40 | Return |
| 42 | Delete / Backspace |
| 41 | Escape |
| 7 | D |
