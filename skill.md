---
name: mac-control-pad
description: >
  Optional agent skill for three documented Mac control-pad setups:
  HanLinYue Free3 plus the official free two-page Touch Portal keypad,
  that same keypad with no Free3, and a two-handed Joy-Con macropad
  on official InputConfig 1.11. Use when restoring any setup, the
  Karabiner Grok Bot dictation rule, or the Codex session-key remap.
  Human docs are README.md and README.zh.md. Do not treat Karabiner
  as a Joy-Con mapper.
---

**中文：** [skill.zh.md](skill.zh.md)

# Mac control pad (optional agent skill)

This file is an optional agent skill. It is separate from the human README. People should start at [README.md](README.md) or [README.zh.md](README.zh.md).

The configs, the setup process, and this skill are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Before copying them into another project, keep the attribution in the README: credit Simon (GitHub: simoncos), link to https://github.com/simoncos/mac-control-pad, link to the license, say what changed, and do not imply endorsement.

Companion configs live under `configs/`.

As of 29 November 2026 the Joy-Con was the better of the Joy-Con and Free3 + iPhone setups. A third setup, pure iPhone with no Free3, uses the same two Touch Portal pages. All three stay documented. Do not add Stream Deck or Touch Portal Pro; they were considered and were not purchased.

## Three setups

Setups 1 and 3 share `(main).tml` and `Edit.tml`. Setup 1 also keeps Free3.

- Command+Tab is only on Free3. Pure iPhone uses Mission Control to switch apps. The Joy-Con has no Command+Tab.
- Joy-Con A/X open the app, wait 400 ms, then send the chord. Phone Grok/Codex Dictate buttons send only the chord and do not foreground the app.
- Enter and Dictate on both Free3 and the Edit page are redundant in setup 1, and that is fine.
- Edit-page Delete is tap-by-tap (Backspace, key code 8). Joy-Con B repeats.
- Phone scroll still works better when the chat composer is not focused.

| | Free3 + iPhone | Joy-Con + InputConfig | Pure iPhone (no Free3) |
| --- | --- | --- | --- |
| Mission Control | Main: Control+Up | Left stick up and D-pad up: Control+Up | Same Main page |
| Application Windows | Main: Control+Down | Left stick down and D-pad down: Control+Down | Same Main page |
| Space Left | Main: Control+Left | Left stick left and D-pad left: Control+Left | Same Main page |
| Space Right | Main: Control+Right | Left stick right and D-pad right: Control+Right | Same Main page |
| Scroll Up / Down | Main: Page Up / Page Down | Right stick up / down. Left and right unbound | Same Main page |
| Tab | Main: Tab | Y: Tab | Same Main page |
| Prev / Next Session | Edit: Option+Up / Option+Down | L / R: Option+Up / Option+Down | Same Edit page |
| Grok Dictate | Edit sends Command+D only. Free3’s Dictate button stays. Overlap is fine | A opens Grok Bot, waits 400 ms, sends Command+D | Command+D only. Does not foreground |
| Codex Dictate | Edit sends Command+Shift+D only. Karabiner rewrites it to Command+D while Grok Bot is frontmost | X opens ChatGPT.app, waits 400 ms, sends Command+Shift+D directly | Same Edit button. Does not foreground |
| Delete | Edit: Backspace, tap by tap | B, key repeat on | Same tap-by-tap button |
| Escape | Edit: Escape | Minus: Escape | Same Edit page |
| Enter | Edit: Return, and Free3 also has Enter | Plus: Return | Edit page only |
| Command+Tab | Free3 only | Not on the Joy-Con | Not on the pad. Use Mission Control |
| What has to be running | iPhone, Touch Portal desktop, Services helper, and Free3 | InputConfig and the fused Joy-Con. No phone and no Touch Portal | iPhone, Touch Portal desktop, and the Services helper. No Free3 |

Joy-Con A always opens Grok Bot, so pressing A while Codex is frontmost switches apps and then starts Grok Bot dictate. That is intentional. If Grok Bot lost focus because its upper area was clicked, A may not bring it back. A and X wait about 0.4 s even when the app is already frontmost. Karabiner may not see InputConfig’s synthetic keys, so A and X send the app chords directly. Do not edit the frozen preset to “fix” those points unless the user asks.

## Official defaults and current remaps

| | Official default | Current in this stack |
| --- | --- | --- |
| Grok Bot Dictate | Command+D. It cannot be changed in the app. | Still Command+D. Joy-Con A sends it after opening Grok Bot. |
| Grok Bot Focus prompt | Command+I | Still Command+I. Not placed on any of the three setups. |
| Grok Bot session switch | Option+Up / Option+Down | Unchanged. Touch Portal and Joy-Con L/R send these. |
| Codex Dictate | Command+Shift+D | Still Command+Shift+D. The Edit page sends it and does not open the app. Joy-Con X sends it after opening ChatGPT.app. |
| Codex `previousThread` | Command+Option+Left (`Command+Alt+Left` in the keybindings file). An earlier Touch Portal page sent this. The current Edit page sends Option+Up. | `Alt+Up` |
| Codex `nextThread` | Command+Option+Right (`Command+Alt+Right`) | `Alt+Down` |
| Karabiner 17.0.0 | Neither app ships this rule. | Unchanged: only while `com.anysphere.sand` is frontmost, Command+Shift+D → Command+D. That hits the keyboard and the Edit page’s Codex Dictate button, not Joy-Con presses. |
| Touch Portal pages | Not an application default. | Two free 4×2 pages: Main (desktop) and Edit. |

Do not record Command+Option+[ as an official Codex default. That chord appeared only as an extra phrase in an older `configs/codex/README.md`. It is not in `configs/codex/keybindings.json`. The file uses `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp`. `focusMainChat` may remain `Alt+L`; it does not reliably focus Codex. Do not add a Focus button.

## Setup 1 — Free3 + iPhone

Leave HanLinYue Free3 unchanged (Command+Tab, Dictate, Enter) when restoring setup 1. Setup 3 is the same phone pages with no Free3. The free tier is a 4×2 grid plus one extra page, and that extra page is `Edit.tml`. Do not add a third page. Do not buy Pro unless the user explicitly asks.

### Tools

- Karabiner-Elements (documented working version: 17.0.0). Grok Bot keyboard rule only. Not a Joy-Con mapper.
- Official **free** Touch Portal 4.7.1 desktop (Intel DMG) plus the iPhone App Store client.
- Official **Touch Portal Services** helper 1.1.0. It does **not** ship inside the 4.7.1 Intel `.app`. Install it from the official updater zip.
- ChatGPT / Codex desktop (`com.openai.codex`) when unified session keys are needed: `~/.codex/keybindings.json`.
- macOS Mission Control defaults (Control+Up / Left / Right), used as-is.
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

The rule is Grok Bot only (`com.anysphere.sand` frontmost): Command+Shift+D → Command+D (official Grok dictate). Do not extend it into a Joy-Con mapper. InputConfig’s synthetic keys may not reach Karabiner.

### 2. Install official Touch Portal desktop

Install 4.7.1 from the official Intel DMG. This package does not include the key-press helper.

### 3. Install the official helper

Unpack the official updater zip and install `Touch Portal Services BG.app` to `~/Documents/TouchPortal/exec/` (the location the desktop looks for). The helper may be signed “Apple Development”, so `spctl` can reject it even though it is the official zip payload. After a good start, the desktop log reports services start result 0.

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
- Use `KEY_PRESS_ACTION` with Java `KeyEvent` integer codes, not unproven `KEY_PRESS_ACTION_V2` RawKeyInfo strings (those produced dead taps). Page switches use `GOTO_PAGE_ACTION` with `KEY_PAGE_NAME` `/Edit.tml` or `/(main).tml`.
- Known working codes: Control=17, Option=18, Command=157, Shift=16, Up=38, Down=40, Left=37, Right=39, Tab=9, Page Up=33, Page Down=34, D=68, Backspace=8, Escape=27, Enter=13.
- `BiT=false` (opaque tiles). `BiT=true` paints no backgrounds. Official sample pages use `BiT=false`.
- `BiR=true` for rounded corners (boolean only on the free tier).
- Label font is Fredoka One at `TS=18`, with `TP=2`, `TC=-1`, `TA=5`. Do not leave size on Auto (`TS=-1` and no `FF`).
- Two-word `T` values contain a real newline (`Mission\nControl`, `App\nWindows`, `Space\nLeft`, `Space\nRight`, `Scroll\nUp`, `Scroll\nDown`, `Prev\nSession`, `Next\nSession`, `Grok\nDictate`, `Codex\nDictate`). `Tab`, `Edit`, `Delete`, `Escape`, `Enter`, and `Main` stay one line.
- `MAX=false`, `kGB=true`, `BTN_MARGIN=6`, `kFM=2`.
  - `MAX=true` on portrait 4×2 stretches tiles into tall bars.
  - `MAX=false` without grouping pins the two rows to the top and bottom.
  - `MAX=false` + `kGB=true` groups square tiles in the middle.

Touch Portal does not reliably pick up an external file write until the desktop app is relaunched. After relaunch, the iPhone usually needs a refresh. “Device Not Connected” is normal until it reconnects. Do not chmod page files read-only during a quit — that can produce a “could not be found / Create (main)” dialog.

Restore by copying both `configs/touch-portal/(main).tml` and `configs/touch-portal/Edit.tml` into `~/Documents/TouchPortal/pages/`, deleting a leftover `Input.tml` if one is still there, relaunching the Touch Portal desktop, leaving the Touch Portal Services status window open, and refreshing the iPhone.

### 6. Connect the iPhone

Install the official Touch Portal app from the App Store, join the same Wi-Fi as the Mac, open the app, and connect to the running desktop. The desktop must stay running.

### 7. Unified session keys (Codex + Grok Bot)

1. Grok Bot’s native session switch is Option+Up / Option+Down.
2. Edit `~/.codex/keybindings.json` (backup first). Command ids are the short names `previousThread` and `nextThread`. Write `Alt+Up` and `Alt+Down`, not `Option+ArrowUp`.
3. Do not drop existing `"key": null` unbindings. An unused `focusMainChat` binding may remain. Command+I is Grok Bot “Focus prompt” only.
4. Restart ChatGPT / Codex so the keymap is picked up. Do not inject test keys into an open chat or approval.

### 8. What not to automate

There is no safe automatic blur to ship as a keypad button:

- Escape closes Grok Bot menus and can decline a Codex approval.
- Shift+Esc is ChatGPT “Focus Input” and Codex “Clear all unread indicators”.
- Control+F5 often does nothing in these Electron apps, and leaving that mode may require Escape.
- A computed title-bar click is unsafe or a no-op when the chat window is fullscreen-sized (for example 1920×1080 at (0, 0)).

To scroll a transcript, the user can leave full screen, click the middle of the title bar (away from the traffic lights), then use Scroll Up / Down. Scroll still works better when the chat composer is not focused.

Do not send Mission Control, keypresses, or clicks into a live Grok Bot / ChatGPT / Codex conversation or an open approval just to test. Prefer a throwaway target.

## Setup 2 — Joy-Con + InputConfig

Hold the fused Joy-Con (L/R) pair like a Switch, not sideways. Mapper: official InputConfig 1.11 from the Mac App Store only (id `6777759147`). Do not recommend or install BetterJoy, AntiMicroX, JoyKeyMapper, or Karabiner as the Joy-Con mapper.

Frozen preset: `configs/inputconfig/joy-con-macropad.json`.

- Name: Joy-Con Macropad
- Id: `876899B1-B8BD-4B66-94ED-8883326EFD52`
- 18 bindings, `buttonFamily` `nintendo`, pinned to `joycon-pair` / `Joy-Con (L/R)`
- Exported 28 November 2026, about 23:57 Asia/Shanghai
- The in-app picture is `configs/inputconfig/joy-con-macropad-layout.png`. Labels there can be truncated. The written keymap in `configs/inputconfig/KEYMAP.md` wins.
- A opens `/Applications/Grok Bot.app`, waits 400 ms, sends Command+D. This replaced an earlier tap/hold. Do not put the tap/hold back.
- X opens `/Applications/ChatGPT.app`, waits 400 ms, sends Command+Shift+D.
- B is Delete (Backspace) with `keyRepeat` on.
- Plus is Return. Minus is Escape. L / R are Option+Up / Option+Down.
- Unbound: ZL, ZR, Capture, Home, stick clicks, right-stick left/right. macOS does not report SL or SR. This preset does not bind motion.
- Emergency stop: hold Minus and Plus for 3 seconds (works even if those buttons are remapped), or Deactivate from the menu-bar icon.

Restore:

1. Quit InputConfig before replacing the preset file.
2. Copy the JSON into `~/Library/Containers/com.inputconfig.app/Data/Library/Application Support/InputConfig/presets/`. If the live file is still `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`, replace that file. Do not change the preset `id`.
3. Reopen InputConfig.
4. Click Activate. InputConfig always starts with no preset active (`isActive` is false in the export).

Do not commit the rest of the InputConfig container. Do not change the Karabiner rule, the Touch Portal pages, or `keybindings.json` merely to restore this preset.

## Restore checklist

1. Karabiner: import or merge `configs/karabiner/grok-bot-dictation.json` (see `configs/karabiner/README.md`).
2. Touch Portal pages: copy both `(main).tml` and `Edit.tml` into `~/Documents/TouchPortal/pages/`, delete a leftover `Input.tml` if one is still there, relaunch the desktop, leave the Services window open, and refresh the iPhone.
3. Helper: official zip into `~/Documents/TouchPortal/exec/` if missing; confirm services start result 0; leave the Services window open.
4. Permissions: both apps in Accessibility and Input Monitoring; honor Quit & Reopen when it appears.
5. Codex: merge `configs/codex/keybindings.json` without deleting existing null unbindings, then restart ChatGPT / Codex.
6. Joy-Con: quit InputConfig, replace the preset, reopen, Activate (`configs/inputconfig/README.md`).
7. Do not restore `config.properties` or logs, and do not commit the helper `.app`.
