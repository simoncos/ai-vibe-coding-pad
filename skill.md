---
name: mac-control-pad
description: >
  Optional agent skill for three documented Mac control-pad setups built for
  dictation-based AI vibe coding (hands-off voice input to coding agents):
  HanLinYue Free3 plus the official free two-page Touch Portal keypad,
  that same keypad with no Free3, and a two-handed Joy-Con macropad
  on official InputConfig 1.11. Use when restoring any setup, the
  Karabiner Grok Bot dictation rule, the Codex session-key and Steer remap,
  or the WorkBuddy, ZCode, and Antigravity App in-app rows in the README.
  Human docs are README.md and README.zh.md. Do not treat Karabiner
  as a Joy-Con mapper.
---

**中文：** [skill.zh.md](skill.zh.md)

# Mac control pad (optional agent skill)

This file is an optional agent skill. It is separate from the human README. People should start at [README.md](README.md) or [README.zh.md](README.zh.md).

**This control pad was built for dictation-based AI vibe coding** — speaking to coding agents with hands off the keyboard. It is not a general-purpose gamepad or macropad.

The configs, the setup process, and this skill are under the MIT License. Copyright (c) 2026 Che Zhao. The legal text is [LICENSE](LICENSE). InputConfig screenshots, Touch Portal UI, and Nintendo / Joy-Con hardware photos are third-party and are not licensed as original MIT-licensed material of this repository. The README identifies that third-party material separately from this license.

Companion configs live under `configs/`.

How to pick a setup, and why Setup 2 is the more complete option, is in [README.md](README.md#pick-a-setup). All three setups stay documented. This repository uses only the official free Touch Portal tier. Touch Portal Pro is not a setup here and was not purchased. Do not add a third page, and do not add buying Pro or a Stream Deck as a step. Long explanations stay in the README.

## Three setups

Setups 1 and 3 share `(main).tml` and `Edit.tml`. Setup 1 also keeps Free3.

- Command+Tab is only on Free3. Pure iPhone uses Mission Control to switch apps. The Joy-Con has no Command+Tab.
- Joy-Con A is one dictation key. A short press sends Command+D. Holding A for 450 ms sends Command+Shift+D. X sends Command+R (Refresh) on a short press only, with no hold. Phone Grok/Codex Dictate buttons each send only their own chord. All of these go to the app that is already frontmost.
- Enter and Dictate on both Free3 and the Edit page are redundant in setup 1, and that is fine.
- Edit-page Delete is tap-by-tap (Backspace, key code 8). Joy-Con B repeats.
- Cursor Left and Cursor Right are Joy-Con only. ZL sends Left Arrow and ZR sends Right Arrow, both with key repeat. Setups 1 and 3 do not have these two keys. The free layout is already two portrait 4×2 pages, the one extra page the free tier allows. Do not add a third page or a larger grid. The free-tier limit is in the README.
- Input focus is still unsolved, and it has two layers. There is no safe automatic blur, and none of the setups adds a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once that window is focused, scroll still works better when the chat composer is not focused. The workaround for both layers is to leave full screen and click the middle of the title bar, away from the traffic lights: that focuses the window and does not focus the composer. Escape and Shift+Esc are unsafe or do the wrong thing. Command+I is only Grok Bot’s Focus prompt and is not on the pads. Codex `focusMainChat` is unreliable. Dictate does not need the composer focused first.

| | Free3 + iPhone | Joy-Con + InputConfig | Pure iPhone (no Free3) |
| --- | --- | --- | --- |
| Mission Control | Main: Control+Up | Left stick up and D-pad up: Control+Up | Same Main page |
| Application Windows | Main: Control+Down | Left stick down and D-pad down: Control+Down | Same Main page |
| Space Left | Main: Control+Left | Left stick left and D-pad left: Control+Left | Same Main page |
| Space Right | Main: Control+Right | Left stick right and D-pad right: Control+Right | Same Main page |
| Scroll Up / Down | Main: Page Up / Page Down | Right stick up / down. Left and right unbound | Same Main page |
| Tab | Main: Tab | Y: Tab | Same Main page |
| Prev / Next Session | Edit: Option+Up / Option+Down | L / R: Option+Up / Option+Down | Same Edit page |
| Cursor Left | Not on the iPhone pages | ZL: Left Arrow, key repeat on | Not on the iPhone pages |
| Cursor Right | Not on the iPhone pages | ZR: Right Arrow, key repeat on | Not on the iPhone pages |
| Grok Dictate | Edit sends Command+D only. Free3’s Dictate button stays. Overlap is fine | A, short press: Command+D into the frontmost app. Hold 450 ms: Command+Shift+D | Command+D only, into the frontmost app |
| Codex Dictate | Edit sends Command+Shift+D only. Karabiner rewrites it to Command+D while Grok Bot is frontmost | The same A hold (450 ms). Karabiner does not rewrite this Joy-Con hold | Same Edit button, into the frontmost app |
| Refresh | Not on Free3 or the iPhone pages | X: Command+R, short press only, no hold. Left Command + R | Not on the iPhone pages |
| Delete | Edit: Backspace, tap by tap | B, key repeat on | Same tap-by-tap button |
| Escape | Edit: Escape | Minus: Escape | Same Edit page |
| Enter | Edit: Return, and Free3 also has Enter | Plus: short press Return, fires on release. Hold 3 seconds: Command+Enter. Hold Plus alone | Edit page only. The phone’s Enter stays Return |
| Command+Tab | Free3 only | Not on the Joy-Con | Not on the pad. Use Mission Control |
| What has to be running | iPhone, Touch Portal desktop, Services helper, and Free3 | InputConfig and the fused Joy-Con. No phone and no Touch Portal | iPhone, Touch Portal desktop, and the Services helper. No Free3 |

Joy-Con A sends its chord into whichever app is already frontmost. Bring that app forward yourself, then press A. Holding A is 450 ms, InputConfig’s usual hold window, not the 3-second Plus Steer hold. Karabiner does not see InputConfig Joy-Con events (live-tested 2026-12-02), so A is not one Command+Shift+D for Karabiner to rewrite while Grok Bot is frontmost. InputConfig has no per-binding front-app condition. The same physical keys always emit the same chords. WorkBuddy, ZCode, and Antigravity App were not given a different pad map. They match L / R through the in-app previous / next task rows in [README.md](README.md#official-defaults). WorkBuddy ignores that switch while focus is in the composer, a search field, or an overlay; click a sidebar task first. Do not edit the frozen preset to special-case an app unless the user asks.

## Front-app shortcuts

The inventory is in [README.md](README.md#official-defaults). **In-app settings** are inside Grok Bot, Codex, WorkBuddy, or ZCode. **Other-tool settings** are InputConfig, Karabiner-Elements, Touch Portal, and Free3. Do not copy that inventory into a second table.

Grok Bot needs no in-app change. Codex is `~/.codex/keybindings.json`, in [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). WorkBuddy, ZCode, and Antigravity App are in-app only: [When WorkBuddy, ZCode, or Antigravity App is in front](README.md#front-apps). Do not edit the Joy-Con preset, the Karabiner rule, or the Touch Portal pages for these three apps.

`configs/codex/keybindings.json` records `Alt+Up` and `Alt+Down` for the session command ids, `CmdOrCtrl+Enter` for `composer.steer`, and `null` for `composer.submitInBackground`. Command+Option+Left / Right are a previous-page example. Command+Option+[ is a draft example, not an official app default. Older wording that cites `Command+Alt+Left` was showing token style (`Alt`, not `Option`), not a stored binding. The file uses `Up` / `Down`, not `ArrowUp`. `focusMainChat` may remain `Alt+L`; it does not reliably focus Codex. Dictate does not need the composer focused first. Command+I is only Grok Bot’s Focus prompt and is not on the pads. Do not add a Focus or Blur button. Do not replace the user’s keybindings file with the repo copy. Restart ChatGPT / Codex after the edit. Do not inject keys into a live chat or an open approval just to try Steer.

## Setup 1 — Free3 + iPhone

Leave HanLinYue Free3 unchanged (Command+Tab, Dictate, Enter) when restoring setup 1. This repository does not include Free3 programming or firmware steps; if Free3 is not already set up that way, use setup 2 or 3. Setup 3 is the same phone pages with no Free3. The free tier is a 4×2 grid plus one extra page, and that extra page is `Edit.tml`. Do not add a third page. Cursor Left and Cursor Right are not on these pages.

### Tools

- Karabiner-Elements (documented working version: 17.0.0). Grok Bot keyboard rule only. Not a Joy-Con mapper.
- Official **free** Touch Portal 4.7.1 desktop (Intel DMG) plus the iPhone App Store client.
- Official **Touch Portal Services** helper 1.1.0. It does **not** ship inside the 4.7.1 Intel `.app`. Extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed.
- ChatGPT / Codex desktop (`com.openai.codex`) when its session keys and Steer are needed: `~/.codex/keybindings.json`.
- WorkBuddy, ZCode, and Antigravity App, when any will be the front app: in-app settings only. See [README.md](README.md#front-apps). No config file in this repository.
- macOS Mission Control defaults (Control+Up / Control+Down for Application Windows / Control+Left / Control+Right), used as-is.
- The iPhone talks to the Mac over Wi-Fi. The desktop app must be running. Leave the **Touch Portal Services** status window open (minimizing is fine).

Official downloads:

- Desktop DMG: https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg
  - sha256 `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`
- Helper zip: https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip
  - sha256 `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`

Use the official Intel DMG. The Homebrew cask `touch-portal` can stall mid-download. Do not treat that cask as the install source. Verify hashes before installing.

### Default keypad (free 4×2, two pages)

`(main).tml` is Main (desktop). `Edit.tml` is Edit. No `Input.tml`. Each page has one gray (`#4B5563`) page-switch button at the bottom-right: Edit goes to `/Edit.tml`, Main goes to `/(main).tml`, both with `GOTO_PAGE_ACTION`.

The phone does not send Command+Tab. Dictate buttons send only the chord; they do not foreground the app. Delete is tap-by-tap.

Layout on both pages: `KEY_COLUMNS=4`, `KEY_ROWS=2`, `MAX=false`, `kGB=true`, `BTN_MARGIN=6`, `kFM=2`, `PO=2` (portrait), `BiT=false`, `BiR=true`.

Typography on every label: `TS=18`, `FF=Fredoka One`, `TP=2`, `TC=-1`, `TA=5`. Two-word titles keep a newline inside `T` (the export stores it as a JSON `\n`). Do not flatten those titles. One-word titles stay one line.

**Main, row 1:** `Mission\nControl` Control+Up (17, 38); `App\nWindows` Control+Down (17, 40); `Space\nLeft` Control+Left (17, 37); `Space\nRight` Control+Right (17, 39).

**Main, row 2:** `Scroll\nUp` Page Up (33); `Scroll\nDown` Page Down (34); `Tab` Tab (9); `Edit` gray, `GOTO_PAGE_ACTION` `/Edit.tml`.

**Edit, row 1:** `Prev\nSession` Option+Up (18, 38); `Next\nSession` Option+Down (18, 40); `Grok\nDictate` Command+D (157, 68); `Codex\nDictate` Command+Shift+D (157, 16, 68).

**Edit, row 2:** `Delete` Backspace (8); `Escape` (27); `Enter` Return (13); `Main` gray, `GOTO_PAGE_ACTION` `/(main).tml`.

Session switching is unified: Grok Bot already uses Option+Up / Option+Down. Rebind Codex `previousThread` / `nextThread` to `Alt+Up` / `Alt+Down` so the Edit-page pair works in both apps. Free Touch Portal cannot reliably send different chords from one button depending on the frontmost app. While Grok Bot is frontmost, Karabiner rewrites the Codex Dictate button to Command+D.

### 1. Karabiner dictation rule

Import `configs/karabiner/grok-bot-dictation.json` as a complex modification, or merge the extracted rule into the existing profile. Do not overwrite a full `karabiner.json` if the user has other rules.

The rule is Grok Bot only (`com.anysphere.sand` frontmost): Command+Shift+D → Command+D (official Grok dictate). Do not extend it into a Joy-Con mapper. InputConfig’s Joy-Con events do not reach Karabiner (live-tested 2026-12-02). Do not describe Joy-Con chords as going through Karabiner.

### 2. Install official Touch Portal desktop

Install 4.7.1 from the official Intel DMG. This package does not include the key-press helper.

### 3. Install the official helper

Extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed (the location the desktop looks for). The helper may be signed “Apple Development”, so `spctl` can reject it even though it is the app from the official zip. After a good start, the desktop log reports services start result 0.

Keep the **Touch Portal Services** status window open while using the keypad.

Do not commit the `.app` binary or `config.properties` (the latter can contain a network interface and an IP).

### 4. Grant Accessibility and Input Monitoring

Both must be enabled for **both** apps:

- `/Applications/TouchPortal.app` (the list may show “TouchPortal” with no space)
- `~/Documents/TouchPortal/exec/Touch Portal Services BG.app` (list name is often “Touch Portal Services BG”)

Apps are often missing from the list until they request the permission or the user adds them with +. In the Open dialog, the helper may sit under a date group such as Today. Search for “Touch Portal”.

After adding an app to Input Monitoring, macOS may show a **Quit & Reopen** / Later sheet. The permission does not fully apply until that process is quit and reopened. Do not click through password / Touch ID sheets for the user. Do not edit TCC.db.

### 5. Write the page in the official format

The live pages belong in `~/Documents/TouchPortal/pages/(main).tml` and `~/Documents/TouchPortal/pages/Edit.tml`.

Hard format rules:

- `KEY_COLUMNS` 4, `KEY_ROWS` 2, `PO=2` (portrait). Stay 4×2. A 2×4 grid overlays “Pro Upgrade Required” on the bottom four buttons in the free editor. The one extra free page is Edit. Do not add a third page, and do not add `Input.tml`. The only gray buttons are the bottom-right page switches.
- 15×15 `BUTTONS` array. Cells outside the visible 4×2 must be `{}`, never JSON `null` (`null` makes the page fail to load).
- Use `KEY_PRESS_ACTION` with the integer codes Touch Portal’s official editor exports, not unproven `KEY_PRESS_ACTION_V2` RawKeyInfo strings (those produced dead taps). Page switches use `GOTO_PAGE_ACTION` with `KEY_PAGE_NAME` `/Edit.tml` or `/(main).tml`.
- Known working codes in this stack: Control=17, Option=18, Command=157, Shift=16, Up=38, Down=40, Left=37, Right=39, Tab=9, Page Up=33, Page Down=34, D=68, Backspace=8, Escape=27, Enter=13. Return is `KEY_KEYCODES` `[13]`, matching the live official-editor export. It is not Java `KeyEvent.VK_ENTER` (`10`).
- `BiT=false` (opaque tiles). `BiT=true` paints no backgrounds. Official sample pages use `BiT=false`.
- `BiR=true` for rounded corners (boolean only on the free tier).
- Label font is Fredoka One at `TS=18`, with `TP=2`, `TC=-1`, `TA=5`. Do not leave size on Auto (`TS=-1` and no `FF`).
- Two-word `T` values contain a real newline (`Mission\nControl`, `App\nWindows`, `Space\nLeft`, `Space\nRight`, `Scroll\nUp`, `Scroll\nDown`, `Prev\nSession`, `Next\nSession`, `Grok\nDictate`, `Codex\nDictate`). `Tab`, `Edit`, `Delete`, `Escape`, `Enter`, and `Main` stay one line.
- `MAX=false`, `kGB=true`, `BTN_MARGIN=6`, `kFM=2`.
  - `MAX=true` on portrait 4×2 stretches tiles into tall bars.
  - `MAX=false` without grouping pins the two rows to the top and bottom.
  - `MAX=false` + `kGB=true` groups square tiles in the middle.

Touch Portal does not reliably pick up an external file write until the desktop app is relaunched. After relaunch, the iPhone usually needs a refresh. “Device Not Connected” is normal until it reconnects. Do not chmod page files read-only during a quit — that can produce a “could not be found / Create (main)” dialog.

Setups 1 and 3 restore the pages the same way. Follow [`configs/touch-portal/README.md`](configs/touch-portal/README.md#restore-pages): quit the desktop app, back up `~/Documents/TouchPortal/pages/` first, copy both `(main).tml` and `Edit.tml` in, and move `Input.tml` aside only if you recognize it as the obsolete page from this setup. Then relaunch the desktop, leave the Touch Portal Services status window open, and refresh the iPhone.

### 6. Connect the iPhone

Install the official Touch Portal app from the App Store, join the same Wi-Fi as the Mac, open the app, and connect to the running desktop. The desktop must stay running.

### 7. Front-app shortcuts

Setups 1, 2, and 3 all send Option+Up / Option+Down, Command+D, Command+Shift+D, Enter, and (on the Joy-Con only) Command+Enter. The inventory is [README.md](README.md#official-defaults). Follow one Codex procedure, in [`configs/codex/README.md`](configs/codex/README.md#install-this-remap):

1. Grok Bot’s native session switch is already Option+Up / Option+Down. Dictate is already Command+D. Do not edit Grok Bot.
2. Back up `~/.codex/keybindings.json`. Set `previousThread` and `nextThread` to `Alt+Up` and `Alt+Down`. Write `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp`. Set `composer.steer` to `CmdOrCtrl+Enter` and `composer.submitInBackground` to `null`.
3. Keep every other entry, including `"key": null` unbindings. Do not replace the user’s file with the repo copy. Command+I is Grok Bot “Focus prompt” only.
4. Restart ChatGPT / Codex so the keymap is picked up. The shortcut applies only after that restart. Do not inject test keys into an open chat or approval.
5. If WorkBuddy, ZCode, or Antigravity App will be the front app, set that app’s rows in [README.md](README.md#front-apps). Do not edit the pad for them. Do not bind ZCode’s Plus hold. If a ZCode voice row is reset, keep Command+Shift+D. WorkBuddy ignores previous / next task while focus is in the composer, a search field, or an overlay.

### 8. What not to automate

Input focus is still unsolved, and it has two layers. There is no safe automatic blur to ship as a keypad button. Do not add a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once that window is focused, scroll still works better when the chat composer is not focused.

- Escape closes Grok Bot menus and can decline a Codex approval.
- Shift+Esc is ChatGPT “Focus Input” and Codex “Clear all unread indicators”. Escape and Shift+Esc are unsafe or do the wrong thing.
- Control+F5 often does nothing in these Electron apps, and leaving that mode may require Escape.
- A computed title-bar click is unsafe or a no-op when the chat window is fullscreen-sized (for example 1920×1080 at (0, 0)).
- Command+I is only Grok Bot’s Focus prompt, and it is not on the pads.
- Codex `focusMainChat` is unreliable. Dictate does not need the composer focused first.

To scroll a transcript, the window has to be focused or scroll up / scroll down does not work. Leave full screen, click the middle of the title bar (away from the traffic lights), then use Scroll Up / Down. That click focuses the window and does not focus the composer. Once the window is focused, scroll still works better when the chat composer is not focused.

Do not send Mission Control, keypresses, or clicks into a live Grok Bot / ChatGPT / Codex conversation or an open approval just to test. Prefer a throwaway target.

## Setup 2 — Joy-Con + InputConfig

Hold the fused Joy-Con (L/R) pair like a Switch, not sideways. Mapper: official InputConfig 1.11 from the Mac App Store only (id `6777759147`). Do not recommend or install BetterJoy, AntiMicroX, JoyKeyMapper, or Karabiner as the Joy-Con mapper.

Frozen preset: `configs/inputconfig/joy-con-macropad.json`.

- Name: Joy-Con Macropad
- Id: `876899B1-B8BD-4B66-94ED-8883326EFD52`
- 20 bindings, `buttonFamily` `nintendo`, pinned to `joycon-pair` / `Joy-Con (L/R)`
- Matches the live mapping as of 3 December 2026, about 08:11 (Asia/Shanghai). There is no in-app screenshot of this export. The written keymap in `configs/inputconfig/KEYMAP.md` wins where InputConfig’s layout view clips a label. The diagram `configs/inputconfig/joy-con-macropad-diagram.svg` writes A’s short press, A’s 450 ms hold, X’s short-press Command+R, the Plus short press, the 3-second hold, and the 0.55 deadzone.
- A is one row, button index 1, not a macro. Short press fires on release: Left Command (HID 227) and D (HID 7), Command+D, into the frontmost app. Hold 450 ms (`holdThresholdMs` 450): Left Command (227), Left Shift (225), and D (7), Command+Shift+D. 450 ms is InputConfig’s usual hold window, the same window as the built-in Modifier Holds preset. It is not the 3-second Plus hold.
- X is one row, button index 3, section Buttons. Short press only, no hold: Left Command (HID 227) and R (HID 21), Command+R, the macOS refresh chord. There is no `holdThresholdMs`. It is not a dictate key.
- B is Delete (Backspace) with `keyRepeat` on.
- Plus, short press, is Return and fires on release. Hold Plus for 3 seconds (`holdThresholdMs` 3000) and it sends Command+Enter: Left Command (HID 227) and Return (HID 40) together. Codex treats that as Steer only after its in-app remap. WorkBuddy, ZCode, and Antigravity App do not; see [README.md](README.md#front-apps). The hold is not a macro. Official hold range is 50–5000 ms (https://inputconfig.com/help/hold-and-double-tap). Minus is Escape. L / R are Option+Up / Option+Down. Hold Plus alone. Holding Minus at the same time can deactivate the preset, because official deactivate is still Minus and Plus together for 3 seconds.
- ZL is Cursor Left: Left Arrow, HID keyCode 80, `keyRepeat` on, button index 6, section `Triggers`. ZR is Cursor Right: Right Arrow, HID keyCode 79, `keyRepeat` on, button index 7, section `Triggers`. These are digital triggers. Axes 4 and 5 are 0-or-1 copies of the same triggers and are not bound.
- Stick-axis deadzone is 0.55 on all six stick-axis bindings. `sensitivityMultiplier` stays 1. At 0.3 a light touch could switch Spaces or scroll. The live preset used 0.45, and that still felt too sensitive, so on 1 December 2026 the deadzone was raised to 0.55. Raise it further if the sticks are still too lively. D-pad bindings are hats, not axes, and they are unchanged.
- Unbound: Capture, Home, stick clicks, right-stick left/right. macOS does not report SL or SR. This preset does not bind motion.
- Input focus is still unsolved on this pad too, and it has two layers. Do not add a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once that window is focused, Page Up / Page Down still work better when the chat composer is not focused. Workaround for both layers: leave full screen and click the middle of the title bar, away from the traffic lights. That focuses the window and does not focus the composer. Escape and Shift+Esc are unsafe or do the wrong thing. Command+I is only Grok Bot’s Focus prompt and is not on the pad. Codex `focusMainChat` is unreliable. Dictate does not need the composer focused first.
- Emergency stop: hold Minus and Plus together for 3 seconds (works even if those buttons are remapped), or Deactivate from the menu-bar icon. Do not hold Minus during the Plus Steer hold.

Restore on a new Mac is a fresh InputConfig 1.11 import. Follow [`configs/inputconfig/README.md`](configs/inputconfig/README.md):

1. Pair Joy-Con (L) and Joy-Con (R) over Bluetooth. With both connected, macOS 13 or later may also show a combined Joy-Con Pair. Confirm the device for this preset is Joy-Con (L/R) (`joycon-pair`), not two separate controllers. Bindings on the pair do not transfer to a single Joy-Con. Charging the controllers on a Nintendo Switch pairs them to that console again. Nintendo’s rule is one Joy-Con to one console at a time. Disconnect them from the Switch, then reconnect with the Sync button. A charging grip or stand on USB or AC power avoids the Switch dock.
2. Import `configs/inputconfig/joy-con-macropad.json` (drop it on the Dock icon, or choose Import Preset File). Import assigns a new `id` and a new on-disk filename. It does not keep `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`. `groupID` `065AE52F-1D3C-46D4-9AFF-8409C4838971` is a folder on the source Mac; if that folder is not here, import clears it. Do not copy `groups.json`.
3. The review sheet’s checkbox **Remove the actions that open apps, websites, Shortcuts, Spotlight, or Launchpad, or type text** can stay on. This preset has none of those actions. A and X are key chords only. X is Command+R on a short press, with no hold. There is no app path to retarget.
4. Click Activate. InputConfig always starts with no preset active. Bring the app you want forward yourself, then use A.

L and R need the front app’s own shortcut. Grok Bot already matches. Codex needs [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). WorkBuddy, ZCode, and Antigravity App need [README.md](README.md#front-apps). Do not commit the rest of the InputConfig container. Do not change the Karabiner rule or the Touch Portal pages merely to restore this preset. Do not replace the user’s `keybindings.json` with the repo copy.

## Restore checklist

1. Karabiner: import or merge `configs/karabiner/grok-bot-dictation.json` (see `configs/karabiner/README.md`).
2. Touch Portal pages (setups 1 and 3): [`configs/touch-portal/README.md`](configs/touch-portal/README.md#restore-pages). Quit the desktop, back up the pages folder, copy both `(main).tml` and `Edit.tml`, and move `Input.tml` aside only if you recognize it as this setup’s obsolete page. Relaunch the desktop, leave the Services window open, and refresh the iPhone.
3. Helper: extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed; confirm services start result 0; leave the Services window open.
4. Permissions: both apps in Accessibility and Input Monitoring; honor Quit & Reopen when it appears.
5. Codex (setups 1, 2, and 3): [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Back up `~/.codex/keybindings.json`, set `previousThread` to `Alt+Up`, `nextThread` to `Alt+Down`, `composer.steer` to `CmdOrCtrl+Enter`, and `composer.submitInBackground` to `null`. Keep every other entry including null unbindings, then restart ChatGPT / Codex. Do not inject keys into a live chat or an open approval just to try it. Do not replace the user’s file with the repo copy.
6. WorkBuddy, ZCode, or Antigravity App, if that app will be in front: [README.md](README.md#front-apps). No file to copy. Do not edit the pad for them.
7. Joy-Con: fresh InputConfig 1.11 import (`configs/inputconfig/README.md`). Pair both controllers, confirm Joy-Con (L/R), leave A as the short-press / 450 ms hold chords, and leave X as Command+R (short press only, no hold). Then Activate.
8. Do not restore `config.properties` or logs, and do not commit the helper `.app`.
