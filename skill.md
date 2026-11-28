---
name: mac-control-pad
description: >
  Set up or restore a free official Touch Portal iPhone macropad on a Mac,
  plus the Karabiner Grok Bot dictation remap and unified Codex/Grok session
  keys. Use when the user wants an iPhone control pad, the Touch Portal
  free-tier page, Karabiner Command+Shift+D dictation, or to rebuild this
  stack from exported configs.
---

# Mac iPhone control pad (free Touch Portal)

Build a small, reliable iPhone keypad that sends Mac shortcuts into fullscreen
apps. Stay on official free Touch Portal. This keypad is a single 4×2 page.
The free tier allows at most one extra page; do not add one unless the user
asks. Do not buy Pro unless the user explicitly asks. Do not change unrelated apps
(for example a separate macro tool that already owns Command+Tab, Dictate, and
Enter).

Companion reference configs live in this repository under `configs/`.

## Tools

- Karabiner-Elements (documented working version: 17.0.0).
- Official **free** Touch Portal 4.7.1 desktop (Intel DMG) + the iPhone App Store client.
- Official **Touch Portal Services** helper 1.1.0. It does **not** ship inside the 4.7.1 Intel `.app`. Install it from the official updater zip.
- ChatGPT / Codex desktop (`com.openai.codex`) only if unified session keys are needed: `~/.codex/keybindings.json`.
- macOS Mission Control defaults (Control+Up / Left / Right) can be used as-is.
- The iPhone talks to the Mac over Wi-Fi. The desktop app must be running. Leave the **Touch Portal Services** status window open (minimizing is fine; do not close it).

Official downloads:

- Desktop DMG: https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg
  - sha256 `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`
- Helper zip: https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip
  - sha256 `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`

Prefer the official Intel DMG over Homebrew cask `touch-portal` if the cask download stalls. Verify hashes before installing.

## Default keypad (free 4×2, one page)

Only `(main)`. There is no Input page and no gray Input / Main navigation buttons. The visible 4×2 is full.

Layout: `KEY_COLUMNS=4`, `KEY_ROWS=2`, `MAX=false`, `kGB=true`, `BTN_MARGIN=6`, `kFM=2`, `PO=2` (portrait), `BiT=false`, `BiR=true`.

Typography on every label: `TS=18`, `FF=Fredoka One`, `TP=2`, `TC=-1`, `TA=5`. Two-word titles keep a newline inside `T` (the export stores it as a JSON `\n`). Do not flatten those titles. Tab stays one line.

**Row 1**

- `Mission\nControl` — Control+Up
- `Space\nLeft` — Control+Left
- `Space\nRight` — Control+Right
- `Tab` — Tab with no modifiers (not Command+Tab)

**Row 2**

- `Prev\nSession` — Option+Up
- `Next\nSession` — Option+Down
- `Scroll\nUp` — Page Up (purple, keycode 33)
- `Scroll\nDown` — Page Down (purple, keycode 34)

Scroll Up / Down use the same keycodes as the old Input page, and now live on `(main)`.

Session switching is unified: Grok Bot already uses Option+Up / Option+Down natively. Rebind Codex `previousThread` / `nextThread` to `Alt+Up` / `Alt+Down` so one Touch Portal pair works in both apps. Free Touch Portal cannot reliably send different chords from one button depending on the frontmost app.

## Process

### 1. Karabiner dictation remap (optional but part of this stack)

Import `configs/karabiner/grok-bot-dictation.json` as a complex modification, or merge the extracted rule into the existing profile. Do not overwrite a full `karabiner.json` if the user has other rules.

The rule is Grok Bot only (`com.anysphere.sand` frontmost): Command+Shift+D → Command+D (official Grok dictate).

### 2. Install official Touch Portal desktop

Install 4.7.1 from the official Intel DMG. This package does not include the key-press helper.

### 3. Install the official helper

Unpack the official updater zip and install `Touch Portal Services BG.app` to `~/Documents/TouchPortal/exec/` (the official location the desktop looks for). The helper is what the official updater installs. It may be signed “Apple Development”, so `spctl` can reject it even though it is the official zip payload. After a good start, the desktop log reports services start result 0.

Keep the **Touch Portal Services** status window open while using the keypad.

Do not commit the `.app` binary or `config.properties` (the latter can contain a network interface and IP) into a repo.

### 4. Grant Accessibility and Input Monitoring

Both of these must be enabled for **both** apps:

- `/Applications/TouchPortal.app` (the list may show “TouchPortal” with no space)
- `~/Documents/TouchPortal/exec/Touch Portal Services BG.app` (list name is often “Touch Portal Services BG”)

Apps are often missing from the list until they request the permission or the user adds them with +. In the Open dialog, the helper may sit under a date group such as Today rather than an obvious name — search for “Touch Portal” or the helper app filename.

After adding an app to Input Monitoring, macOS may show a **Quit & Reopen** / Later sheet. The permission does not fully apply until that process is quit and reopened. Do not click through password / Touch ID sheets for the user; leave them visible and say what they need to do. Do not edit TCC.db.

### 5. Write the page in the official format

The only live page belongs in `~/Documents/TouchPortal/pages/(main).tml`.

Hard format rules:

- `KEY_COLUMNS` 4, `KEY_ROWS` 2, `PO=2` (portrait). Stay 4×2. A 2×4 grid overlays “Pro Upgrade Required” on the bottom four buttons in the free editor. Do not add an Input page or gray navigation buttons.
- 15×15 `BUTTONS` array. Cells outside the visible 4×2 must be `{}`, never JSON `null` (null makes the page fail to load).
- Use `KEY_PRESS_ACTION` with Java `KeyEvent` integer codes, not unproven `KEY_PRESS_ACTION_V2` RawKeyInfo strings (those produced dead taps).
- Known working codes: Control=17, Option=18, Command=157, Up=38, Down=40, Left=37, Right=39, Tab=9, Page Up=33, Page Down=34.
- `BiT=false` (opaque tile colors). `BiT=true` paints no backgrounds; only labels show on the dark page. Official sample pages use `BiT=false`.
- `BiR=true` for rounded corners (boolean only on the free tier).
- Label font is Fredoka One at `TS=18`, with `TP=2`, `TC=-1`, `TA=5`. Do not leave size on the old Auto default (`TS=-1` and no `FF`).
- Two-word `T` values contain a real newline (`Mission\nControl`, `Space\nLeft`, `Space\nRight`, `Prev\nSession`, `Next\nSession`, `Scroll\nUp`, `Scroll\nDown`). Tab stays `Tab`. Keep that newline when copying or reformatting the file.
- Layout flags that keep a tight cluster of squarer tiles: `MAX=false`, `kGB=true`, `BTN_MARGIN=6`, `kFM=2`.
  - `MAX=true` on portrait 4×2 stretches tiles into tall skinny bars.
  - `MAX=false` without grouping (`kGB=false`) pins the two rows to the top and bottom with a large mid-screen gap.
  - `MAX=false` + `kGB=true` sizes tiles as squares and groups them in the middle; leftover space becomes outer margin, not a canyon between rows.

Touch Portal does not reliably pick up external file writes until the desktop app is relaunched. After relaunch, the iPhone usually needs a refresh. “Device Not Connected” is normal until it reconnects. When relaunching, leave the Services window running if you can; if the helper exits with the desktop, start it again with the official helper and keep the status window open. Do not chmod page files read-only during a quit — that can produce a “could not be found / Create (main)” dialog.

Restore from this repo by copying only `configs/touch-portal/(main).tml` into `~/Documents/TouchPortal/pages/`, then relaunch the desktop and refresh the iPhone. If an old `Input.tml` is still in that folder, delete it so the unused page does not come back.

### 6. Connect the iPhone

Install the official Touch Portal app from the App Store, join the same Wi-Fi as the Mac, open the app, and connect to the running desktop. The desktop must stay running.

### 7. Unified session keys (Codex + Grok Bot)

If the user wants one Prev / Next pair for both apps:

1. Trust or verify Grok Bot’s native Option+Up / Option+Down session switch.
2. Edit `~/.codex/keybindings.json` (backup first). The official command ids in the desktop registry are short names `previousThread` and `nextThread` (same style as `focusMainChat`). Key tokens in this file and in the official defaults look like `Alt+L` and `Command+Alt+Left`, so write `Alt+Up` and `Alt+Down` (not `Option+ArrowUp`).
3. Do not drop existing `"key": null` unbindings the user already has. An unused `focusMainChat` binding may remain; Command+I is Grok Bot “Focus prompt” only, and `focusMainChat` has been ineffective for focusing the Codex composer. Voice / dictate can type without the composer being focused. Do not add Focus buttons.
4. Restart ChatGPT / Codex so the keymap is picked up. Do not quit it solely to poke a live thread, and do not inject test keys into an open chat or approval.

### 8. What not to automate

There is no safe automatic “blur / unfocus composer” to ship as a keypad button:

- Escape closes Grok Bot menus and can decline a Codex approval.
- Shift+Esc is ChatGPT “Focus Input” and Codex “Clear all unread indicators”.
- Control+F5 (move focus to the window toolbar) often does nothing in these Electron apps, and leaving keyboard-access chrome may require Escape.
- A computed title-bar click is unsafe or a no-op when the chat window is fullscreen-sized (for example 1920×1080 at (0, 0)).

If the user needs to scroll the transcript, they can manually exit full screen, click the middle of the title bar (away from the traffic lights), then use Scroll Up / Down.

Do not send Mission Control, keypresses, or clicks into a live Grok Bot / ChatGPT / Codex conversation or an open approval to “test”. Prefer a throwaway target if a live test is required.

## Restore checklist

1. Karabiner: import or merge `configs/karabiner/grok-bot-dictation.json` (see `configs/karabiner/README.md`).
2. Touch Portal page: copy only `(main).tml` into `~/Documents/TouchPortal/pages/`, delete a leftover `Input.tml` if one is still there, relaunch the desktop, and refresh the iPhone (`configs/touch-portal/README.md`).
3. Helper: official zip into `~/Documents/TouchPortal/exec/` if missing; confirm services start result 0; leave the Services window open.
4. Permissions: both apps in Accessibility and Input Monitoring; honor Quit & Reopen when it appears.
5. Codex: merge `configs/codex/keybindings.json` without deleting existing null unbindings, then restart ChatGPT / Codex.
6. Do not restore `config.properties` or logs into a shared repo, and do not commit the helper `.app`.
