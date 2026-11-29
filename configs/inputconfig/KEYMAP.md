**中文：** [KEYMAP.zh.md](KEYMAP.zh.md)

# Joy-Con Macropad keymap

Frozen preset. It matches the live Joy-Con mapping on the author’s Mac as of 29 November 2026 (Asia/Shanghai). Hold the fused Joy-Con (L/R) pair like a Switch, not sideways.

The written table below is the authority. The InputConfig screenshot is the current in-app layout of this preset. ZL is Cursor Left and ZR is Cursor Right. InputConfig’s layout view clips some labels at this window size: ZR’s “repeats while held”, the Codex Command+Shift+D chord, and Space Right’s Control+Right. A supplementary diagram with those full wordings is at the bottom of this page.

Restore steps: [README.md](README.md). How this sits next to Free3 + iPhone: the comparison table in the [root README](../../README.md).

## In-app layout

![InputConfig layout of the Joy-Con Macropad preset](joy-con-macropad-layout.png)

This screenshot is the current mapping. ZL is Cursor Left (Left Arrow), and the “repeats while held” label is fully visible. ZR is Cursor Right (Right Arrow); the on-screen line is clipped at “repeats while h…”. L is Prev Session (Option+Up). R is Next Session (Option+Down). Where the UI truncates a label, the written keymap below is authoritative.

What the screenshot shows, including labels the UI truncates:

| On-screen label | Full mapping |
| --- | --- |
| ZL — Cursor Left (Left Arrow), repeats while held | ZL sends Left Arrow. Key repeat is on. This label is fully visible |
| ZR — “Cursor Right (Right Arrow), repeats while h…” | ZR sends Right Arrow. Key repeat is on. The clipped words are “repeats while held” |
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
| Capture, Home | Drawn along the bottom of this view, with no action. Unbound |

The footer of that screenshot is an InputConfig notice: macOS does not report SL or SR, and Joy-Con motion is read when macOS reports it. This preset does not bind SL, SR, or motion.

Stick clicks (L3 / R3) are unbound. They are not given an action label in the screenshot.

## Authoritative mapping

20 bindings. `buttonFamily` is `nintendo`. The preset is pinned to the fused pair (`controllerModel` `joycon-pair`, custom name `Joy-Con (L/R)`).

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
| ZL | Left Arrow — Cursor Left. Key repeat is on |
| ZR | Right Arrow — Cursor Right. Key repeat is on |
| Y | Tab |
| B | Delete (Backspace). Key repeat is on |
| A | Open `/Applications/Grok Bot.app`, wait 400 ms, then Command+D (Grok Bot Dictate) |
| X | Open `/Applications/ChatGPT.app`, wait 400 ms, then Command+Shift+D (Codex Dictate) |
| Plus | Enter (Return) |
| Minus | Escape |
| Capture, Home, L3, R3 | Unbound |

A used to be a tap/hold. The frozen preset replaces that with the open-app macro above. Leave it that way.

There is no Command+Tab on this layout. In setup 1, Command+Tab stays on HanLinYue Free3.

### What A and X actually do

Both are macros (`macroSteps`), not a single key chord.

- **A.** Open `/Applications/Grok Bot.app` (`systemActionKind` `opa`), then after 400 ms tap D with Left Command. Each step is held 50 ms.
- **X.** Open `/Applications/ChatGPT.app`, then after 400 ms tap D with Left Command and Left Shift. Each step is held 50 ms.

ZL and ZR are digital triggers. InputConfig also reports them as axes 4 and 5, each a 0-or-1 copy of the trigger. The live preset binds them as buttons, not as those axes: button index 6 (ZL) and button index 7 (ZR), section `Triggers`. Both use `keyRepeat`, the same flag as B Delete.

Stick axes in the export: left stick X is axis 0, left stick Y is axis 1, right stick Y is axis 3. Direction `-` is up or left, `+` is down or right. Deadzone on all six stick-axis bindings is 0.45. `sensitivityMultiplier` stays 1. At 0.3 a light touch could switch Spaces or scroll, so the live preset uses 0.45. D-pad bindings are hats, not axes, and they are unchanged: they have no deadzone. Right stick X (axis 2) has no binding. USB HID usage ids stored next to those actions are listed at the end of this page, so the JSON can be checked against the table.

## Emergency stop

Hold Minus and Plus for 3 seconds, or choose Deactivate on the menu-bar InputConfig icon. The three-second hold works even if Minus and Plus are remapped.

## Caveats

These are recorded on purpose. Do not “fix” them by editing this frozen preset.

1. If Grok Bot lost focus because its upper area was clicked, pressing A may not bring Grok Bot back to the front.
2. Pressing A while Codex (ChatGPT.app) is frontmost switches to Grok Bot, then starts Grok Bot dictate. That is intentional. Use X for Codex dictate. Leave the mapping as it is.
3. A waits about 0.4 seconds even when Grok Bot is already frontmost, because the macro always opens the app and then waits. X has the same wait.
4. InputConfig’s synthetic key events may not be seen by Karabiner. The Grok Bot-only Karabiner rule (Command+Shift+D → Command+D while `com.anysphere.sand` is frontmost) therefore does not apply to Joy-Con presses. That is why A sends Command+D directly and X sends Command+Shift+D directly.
5. Input focus is still unsolved, and it has two layers. There is no safe automatic blur, and this preset does not add a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down (right-stick Page Up / Page Down) does not work. Once that window is focused, those keys still work better when the chat composer is not focused. The workaround for both layers is to leave full screen and click the middle of the title bar, away from the traffic lights: that focuses the window and does not focus the composer. Escape (Minus) and Shift+Esc are unsafe or do the wrong thing: Escape closes Grok Bot menus and can decline a Codex approval, and Shift+Esc is ChatGPT “Focus Input” and Codex “Clear all unread indicators”. Command+I is only Grok Bot’s Focus prompt and is not on this pad. Codex `focusMainChat` is unreliable. Dictate on A and X does not need the composer focused first.

## Compared with the other two setups

Three setups are documented. This page is setup 2. The full table is in the [root README](../../README.md).

The Touch Portal Main page and this preset both have Mission Control, Application Windows, Space Left, Space Right, and Scroll Up / Down. The Edit page and this preset both have Tab’s neighbor keys for sessions, plus Delete, Escape, Enter, and Dictate. Tab itself is on Main (the phone) and on Y (the Joy-Con).

What the Joy-Con does that the phone does not: Delete repeats while held; A and X open Grok Bot or Codex, wait 400 ms, then send the dictate chord; ZL and ZR send Cursor Left and Cursor Right (Left Arrow and Right Arrow), and those repeat while held. The phone’s Grok Dictate and Codex Dictate send only the chord. Setups 1 and 3 do not have Cursor Left or Cursor Right.

The official free Touch Portal layout is already two portrait 4×2 pages, which is the one extra page the free tier allows. Adding these two keys on the iPhone would take a third page or a larger grid, and that requires paying for Touch Portal Pro. Paying for Pro is a viable path. It was not taken. Pro is not a current setup, and it was not purchased. Stream Deck was considered and was not purchased either.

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

`focusMainChat` remains `Alt+L` in the keybindings file. It does not reliably focus the Codex composer. That is the composer layer only. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Dictate does not need the composer focused first. Command+I is only Grok Bot’s Focus prompt and is not on the pads. Input focus is still unsolved: there is no safe automatic blur. Do not add a Focus or Blur button.

## Diagram

The drawing below spells out labels the screenshot clips, including ZR’s “repeats while held”. The screenshot above is the current in-app layout. On this layout, Capture sits below the left directional buttons, and Home sits below the right stick. The screenshot draws those two unbound buttons along the bottom of its view. The controller graphic in the screenshot is InputConfig’s own UI (third-party).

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
| 6 | ZL (Cursor Left, Left Arrow, key repeat) |
| 7 | ZR (Cursor Right, Right Arrow, key repeat) |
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
