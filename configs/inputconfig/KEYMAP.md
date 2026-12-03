**中文版：** [KEYMAP.zh.md](KEYMAP.zh.md)

# Joy-Con Macropad keymap

Frozen preset. It matches the live Joy-Con mapping on the author’s Mac as of 3 December 2026, about 08:11 (Asia/Shanghai). Hold the fused Joy-Con (L/R) pair like a Switch, not sideways.

The written table below is the authority. The diagram writes the full labels, including A’s short press, A’s 450 ms hold, X’s short-press Command+R, the Plus short press, the 3-second Command+Enter hold, and the 0.55 stick deadzone. InputConfig’s layout view can clip a long label, and it shows a row’s short-press label. Plus appears there as Enter (Return). A’s 450 ms hold and Plus’s 3-second hold are extra actions on those same rows, so that view does not draw them as a second control. This folder does not include an in-app screenshot of this export.

Restore steps: [README.md](README.md). How this sits next to Free3 + iPhone: the comparison table in the [root README](../../README.md#three-setups).

## Diagram

The drawing below is drawn for this repository. It is not an InputConfig screenshot. On this layout, Capture sits below the left directional buttons, and Home sits below the right stick. Gray means unbound. X is not gray: it sends Command+R (Refresh). The written keymap is authoritative.

![Labeled Joy-Con diagram with complete action names](joy-con-macropad-diagram.svg)

A is one dictation key. A short press sends Command+D (Grok Bot Dictate) into the app that is already frontmost. Holding A for 450 ms sends Command+Shift+D (Codex Dictate). 450 ms is InputConfig’s usual hold window, the same window as the built-in Modifier Holds preset. It is not the 3-second Plus Steer hold. X sends Command+R (Refresh) on a short press only, with no hold. That is the macOS refresh chord: Left Command + R.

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
| A, short press | Command+D — Grok Bot Dictate. Fires on release. The chord goes to the frontmost app |
| A, hold 450 ms | Command+Shift+D — Codex Dictate. InputConfig’s usual hold window, not the Plus hold |
| X | Command+R — Refresh. Short press only. Left Command + R. No hold |
| Plus, short press | Enter (Return). Fires on release |
| Plus, hold 3 seconds | Command+Enter — Codex Steer. Two keys at once, not a macro. Hold Plus alone |
| Minus | Escape |
| Capture, Home, L3, R3 | Unbound |

There is no Command+Tab on this layout. In Setup 1, Command+Tab stays on HanLinYue Free3.

### What A actually does

A is one row (button index 1, section Buttons), not a macro and not a second binding.

- **Short press.** `outputs` is two keys at once: Left Command (227) and D (7). That is Command+D, Grok Bot Dictate. Because the row has a hold action, InputConfig fires that chord on release, for a press shorter than the hold time. The chord goes to the app that is already frontmost. Official hold behavior: <https://inputconfig.com/help/hold-and-double-tap>.
- **Hold.** `holdThresholdMs` is 450. `holdOutputs` is three keys at once: Left Command (227), Left Shift (225), and D (7). That is Command+Shift+D, Codex Dictate. 450 ms is InputConfig’s usual hold window, the same window as the built-in Modifier Holds preset. It is not the 3-second Plus Steer hold. A hold action cannot be a macro, so both chords are key outputs, not a `macroSteps` list. The official hold range is 50–5000 ms.

### What X actually does

X is one row (button index 3, section Buttons). It is a short press only. There is no `holdThresholdMs` and no `holdOutputs`.

- **Short press.** `outputs` is two keys at once: Left Command (227) and R (21). That is Command+R, the macOS refresh chord. The preset note calls it Refresh. The row has no hold, so this is not the on-release short press used by A and Plus.
- It is not a dictate key. A remains the only dictation key.

InputConfig has no per-binding condition for the frontmost app. The same physical keys always emit the same chords. Another app follows this pad through its own shortcuts. This preset was not given a separate map for WorkBuddy or ZCode.

Karabiner does not see these events. That was live-tested on 2026-12-02. One Command+Shift+D on A would stay Command+Shift+D when Grok Bot is frontmost, because Karabiner never receives the Joy-Con event. The short press and the 450 ms hold are how one physical key sends both dictate chords. Karabiner still rewrites a keyboard or Touch Portal Command+Shift+D to Command+D while Grok Bot (`com.anysphere.sand`) is frontmost.

### What Plus actually does

Plus is one row (button index 9, section Menu buttons), not a second binding and not a macro.

- **Short press.** `outputs` is Return (HID usage id 40). Because the row has a hold action, InputConfig fires that Return on release, for a press shorter than the hold time. Official hold behavior: <https://inputconfig.com/help/hold-and-double-tap>.
- **Hold.** `holdThresholdMs` is 3000. `holdOutputs` is two keys at once: Left Command (227) and Return (40). That is Command+Enter. After the Codex remap, that chord is Steer (`composer.steer`). A hold action cannot be a macro, so Command+Enter is those two key outputs, not a `macroSteps` list. The official hold range is 50–5000 ms.
- **Minus.** Minus stays Escape. Official deactivate is still Minus and Plus together for 3 seconds, and it works even when Minus is remapped. Do not hold Minus while holding Plus to Steer, or the preset can deactivate.

ZL and ZR are digital triggers. InputConfig also reports them as axes 4 and 5, each a 0-or-1 copy of the trigger. The live preset binds them as buttons, not as those axes: button index 6 (ZL) and button index 7 (ZR), section `Triggers`. Both use `keyRepeat`, the same flag as B Delete.

Stick axes in the export: left stick X is axis 0, left stick Y is axis 1, right stick Y is axis 3. Direction `-` is up or left, `+` is down or right. Deadzone on all six stick-axis bindings is 0.55. `sensitivityMultiplier` stays 1. At 0.3 a light touch could switch Spaces or scroll. The live preset used 0.45, and that still felt too sensitive, so on 1 December 2026 the deadzone was raised to 0.55. Raise it further if the sticks are still too lively. D-pad bindings are hats, not axes, and they are unchanged: they have no deadzone. Right stick X (axis 2) has no binding. USB HID usage ids stored next to those actions are listed at the end of this page, so the JSON can be checked against the table.

## Emergency stop

Hold Minus and Plus together for 3 seconds, or choose Deactivate on the menu-bar InputConfig icon. The three-second hold works even if Minus and Plus are remapped.

The Plus Steer hold is the same three seconds. Hold Plus alone. If Minus is held at the same time, the preset can deactivate. The A dictation hold is 450 ms. It is not this three-second chord, and it does not use Minus.

## Caveats

These are recorded on purpose. Do not “fix” them by editing this frozen preset.

1. A sends its chord into the app that is already frontmost. Bring Grok Bot or Codex forward yourself, then press A.
2. The A hold is 450 ms. The Plus Steer hold is 3 seconds, and it is Plus alone. Holding Minus at the same time can deactivate the preset, because official deactivate is still Minus and Plus together for 3 seconds.
3. Karabiner does not see InputConfig Joy-Con events (live-tested 2026-12-02). While Grok Bot (`com.anysphere.sand`) is frontmost, Karabiner still rewrites a keyboard or Touch Portal Command+Shift+D to Command+D. It does not rewrite Joy-Con A. A’s short press is Command+D and A’s hold is Command+Shift+D for that reason.
4. InputConfig has no per-binding front-app condition, so the same physical keys always emit the same chords. WorkBuddy and ZCode use those chords through their own shortcuts. The pad was not changed for them. L and R switch tasks there once those apps remap previous task and next task to Option+Up and Option+Down. WorkBuddy ignores previous task and next task while focus is in the composer, a search field, or an overlay. Click a task in the sidebar first, with the WorkBuddy window already frontmost. Grok Bot and Codex were not found to ignore session switch in that same way while the composer is focused. For those two, the better-known focus limits are a window that is not frontmost, and Page Up / Page Down while the composer is focused.
5. Right-stick Page Up and Page Down need the window focused. Minus sends Escape and must not be used as a blur. Dictate on A does not need the composer focused. Window focus and composer focus are two layers. The shared explanation and the workaround are in [Known limitations](../../README.md#known-limitations).

## Compared with the other two setups

Three setups are documented. This page is Setup 2. The full table is in the [root README](../../README.md#three-setups). How to choose is in [Pick a setup](../../README.md#pick-a-setup).

The Touch Portal Main page and this preset both have Mission Control, Application Windows, Space Left, Space Right, and Scroll Up / Down. The Edit page and this preset both have Tab’s neighbor keys for sessions, plus Delete, Escape, Enter, and Dictate. Tab itself is on Main (the phone) and on Y (the Joy-Con). Joy-Con Dictate is one key, A: a short press is Command+D and a 450 ms hold is Command+Shift+D. The phone keeps those as two buttons, and each button sends only its shortcut. Joy-Con Plus also holds for 3 seconds to send Command+Enter (Codex Steer). The phone’s Enter, and Free3’s Enter, stay Return.

What the Joy-Con does that the phone does not: Delete repeats while held; A is one dictation key with a short press and a 450 ms hold; ZL and ZR send Cursor Left and Cursor Right (Left Arrow and Right Arrow), and those repeat while held. X sends Command+R (Refresh) on a short press, with no hold. The phone pages do not send Refresh. The phone’s Grok Dictate and Codex Dictate send only the shortcut. Setups 1 and 3 do not have Cursor Left or Cursor Right.

This repository uses only the official free Touch Portal tier. The iPhone pages do not have cursor left or cursor right. Adding another page or a larger grid would need Touch Portal Pro, which is not a setup here and was not purchased. There is no Stream Deck setup.

What the Joy-Con does not have: Command+Tab. That stays on Free3 in Setup 1. The iPhone-only setup (Setup 3) also has no Command+Tab; it uses Mission Control.

Setup 2 is the more complete option. ZL and ZR send cursor left and right with key repeat. A is one dictation key and sends its chord into the app that is already frontmost. It does not need the iPhone and the Mac on the same Wi-Fi.

## Official defaults and current remaps

The columns are the app’s default shortcut and what this repository sends. The Touch Portal pages and the Karabiner rule are unchanged by this Joy-Con preset. The Codex example now also binds Steer and unbinds send-in-background, which is what the Plus hold needs. The same table is in the [root README](../../README.md#official-defaults).

| | App default shortcut | What this repository sends |
| --- | --- | --- |
| Grok Bot Dictate | Command+D. It cannot be changed in the app. | Command+D. Joy-Con A sends it on a short press, into the frontmost app. The iPhone button sends Command+D only. |
| Grok Bot Focus prompt | Command+I | Not sent. See [Known limitations](../../README.md#known-limitations). |
| Grok Bot previous / next session | Option+Up / Option+Down | The same shortcuts. Touch Portal Prev/Next Session and Joy-Con L/R send them. |
| Codex Dictate | Command+Shift+D | Command+Shift+D. Joy-Con A sends it when held for 450 ms. X sends Command+R (Refresh) on a short press and has no hold. The iPhone button sends the shortcut only. While Grok Bot (`com.anysphere.sand`) is frontmost, Karabiner rewrites a keyboard or Touch Portal Command+Shift+D to Command+D. It does not rewrite Joy-Con presses. That was live-tested on 2026-12-02. |
| Codex previous session (`previousThread`) | Not verified in this repository. | Option+Up, after [`../codex/README.md`](../codex/README.md#install-this-remap) sets that command to `Alt+Up`. The Edit page and Joy-Con L send Option+Up. |
| Codex next session (`nextThread`) | Not verified in this repository. | Option+Down, after the same steps set that command to `Alt+Down`. The Edit page and Joy-Con R send Option+Down. |
| Codex Steer (`composer.steer`) | No factory default shortcut. | Command+Enter, after the same steps set `composer.steer` to `CmdOrCtrl+Enter`. Joy-Con Plus sends that chord when held for 3 seconds. A short press of Plus stays Return and fires on release. |
| Codex send in the background (`composer.submitInBackground`) | Command+Enter (`CmdOrCtrl+Enter`). | Unbound (`null`). That factory shortcut is why a Plus hold used to do something without Steering: it sent the message in the background. |
| Karabiner 17.0.0 | Neither app ships this rule. | Only while Grok Bot (`com.anysphere.sand`) is frontmost, Command+Shift+D is rewritten to Command+D. That covers the keyboard and the Edit page’s Codex Dictate button. It does not cover Joy-Con presses. Live-tested on 2026-12-02: Karabiner does not see InputConfig Joy-Con events, so A is a short press and a 450 ms hold rather than one chord for Karabiner to rewrite. |

On disk, the Codex file uses `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`. Steer is written `CmdOrCtrl+Enter`. All three setups share [`../codex/README.md`](../codex/README.md#install-this-remap). Do not replace the user’s `~/.codex/keybindings.json` with the copy in this repository. If that file already has `focusMainChat` set to `Alt+L`, the entry does not reliably focus the Codex composer. See [Known limitations](../../README.md#known-limitations). Restart ChatGPT / Codex after editing the file. Do not inject keys into a live chat or an open approval just to try Steer.

The free Touch Portal pages cannot reliably send two different shortcuts from one button based on which app is in front. Codex is changed to match Grok Bot, and Prev Session / Next Session send one pair. Restart ChatGPT / Codex after editing the keybindings file.

## Export cross-check

Button indexes and HID usage ids below are the values stored in [`joy-con-macropad.json`](joy-con-macropad.json). The action names are the preset’s own notes. Button index 3 (X) is Command+R.

| Button index | Control |
| --- | --- |
| 0 | B |
| 1 | A (short press Command 227 + D 7, on release; hold 450 ms is Command 227 + Shift 225 + D 7) |
| 2 | Y |
| 3 | X (short press Command 227 + R 21; no hold) |
| 4 | L |
| 5 | R |
| 6 | ZL (Cursor Left, Left Arrow, key repeat) |
| 7 | ZR (Cursor Right, Right Arrow, key repeat) |
| 8 | Minus |
| 9 | Plus (short press Return on release; hold 3 seconds is Command 227 + Enter 40) |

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
| 21 | R |
