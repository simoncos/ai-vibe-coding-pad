**中文：** [README.zh.md](README.zh.md)

# mac-control-pad

Three documented ways to drive a Mac while Grok Bot or Codex is in front: Free3 plus the iPhone, a two-handed Joy-Con, and the iPhone alone. As of 29 November 2026, the Joy-Con was the better of the Joy-Con and Free3 + iPhone setups. The pure-iPhone layout is the third setup, so the phone can work without Free3. All three stay in this repo.

This README is the human documentation. [`skill.md`](skill.md) is an optional agent skill, with a Chinese counterpart at [`skill.zh.md`](skill.zh.md). Start here, not in the skill file.

## License

This repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The legal text is [LICENSE](LICENSE).

Commercial use is allowed.

Attribution applies when you share the licensed material, including modified versions. The licensed material is the setup documentation and the configs in this repository (the three setups below, and the notes under [`configs/`](configs/README.md)).

When you share it:

- Credit **Simon** (GitHub: [simoncos](https://github.com/simoncos)).
- Link to this repository: <https://github.com/simoncos/mac-control-pad>
- Link to the license: <https://creativecommons.org/licenses/by/4.0/>
- Say what you changed, if you changed anything.
- Do not imply that Simon endorses you or your use.

A copy that leaves the files unchanged can use:

> mac-control-pad by Simon (GitHub: simoncos), https://github.com/simoncos/mac-control-pad, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

The controller graphic in [`configs/inputconfig/joy-con-macropad-layout.png`](configs/inputconfig/joy-con-macropad-layout.png) is InputConfig’s own UI, which is third-party. The CC BY 4.0 terms here cover this repository’s setup documentation and preset files. They do not relicense that UI.

## Three setups

Stream Deck and Touch Portal Pro were considered and were not purchased. They are not setups here, and they are not columns in the table.

Setups 1 and 3 share the same two Touch Portal pages. Setup 1 also keeps HanLinYue Free3. Setup 2 is the Joy-Con.

- **Command+Tab** is only on Free3. The Joy-Con does not have it. The pure-iPhone setup does not have it either; use Mission Control to switch apps.
- **Joy-Con Dictate** (A / X) opens the app, waits 400 ms, then sends the chord. The phone’s Grok Dictate and Codex Dictate send only the chord. They do not bring the app to the front.
- **Enter and Dictate** exist both on Free3 and on the Edit page. In setup 1 that overlap is redundant and fine.
- **Delete** on the Edit page is one tap per press (Backspace, key code 8). Touch Portal is not set up for key repeat. Joy-Con B repeats, following the system key-repeat delay and interval.
- **Cursor Left and Cursor Right** are on the Joy-Con only. ZL sends Left Arrow and ZR sends Right Arrow, both with key repeat. Setups 1 and 3 do not have these two keys. The official free Touch Portal layout is already two portrait 4×2 pages, which is the one extra page the free tier allows. Adding them on the iPhone would take a third page or a larger grid, and that requires paying for Touch Portal Pro. Paying for Pro is a viable path. It was not taken. Pro is not a current setup, and it was not purchased.
- **Input focus is still unsolved, and it has two layers.** There is no safe automatic blur, and none of the three setups adds a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once that window is focused, scroll still works better when the chat composer is not focused. The workaround for both layers is to leave full screen and click the middle of the title bar, away from the traffic lights: that focuses the window and does not focus the composer. Escape and Shift+Esc are unsafe or do the wrong thing: Escape closes Grok Bot menus and can decline a Codex approval, and Shift+Esc is ChatGPT “Focus Input” and Codex “Clear all unread indicators”. Command+I is only Grok Bot’s Focus prompt and is not on the pads. Codex `focusMainChat` is unreliable. Dictate does not need the composer focused first.

| | Free3 + iPhone | Joy-Con + InputConfig | Pure iPhone (no Free3) |
| --- | --- | --- | --- |
| Mission Control | Main: Control+Up | Left stick up and D-pad up: Control+Up | Same Main page |
| Application Windows | Main: Control+Down | Left stick down and D-pad down: Control+Down | Same Main page |
| Space Left | Main: Control+Left | Left stick left and D-pad left: Control+Left | Same Main page |
| Space Right | Main: Control+Right | Left stick right and D-pad right: Control+Right | Same Main page |
| Scroll Up | Main: Page Up | Right stick up: Page Up | Same Main page |
| Scroll Down | Main: Page Down | Right stick down: Page Down. Left and right unbound | Same Main page |
| Tab | Main: Tab | Y: Tab | Same Main page |
| Prev Session | Edit: Option+Up | L: Option+Up | Same Edit page |
| Next Session | Edit: Option+Down | R: Option+Down | Same Edit page |
| Cursor Left | Not on the iPhone pages | ZL: Left Arrow, key repeat on | Not on the iPhone pages |
| Cursor Right | Not on the iPhone pages | ZR: Right Arrow, key repeat on | Not on the iPhone pages |
| Grok Dictate | Edit sends Command+D only. Free3’s Dictate button is unchanged. The overlap is fine | A opens Grok Bot, waits 400 ms, sends Command+D | Edit sends Command+D only. It does not foreground Grok Bot |
| Codex Dictate | Edit sends Command+Shift+D only. It does not foreground Codex. If Grok Bot is frontmost, Karabiner turns that chord into Command+D | X opens ChatGPT.app, waits 400 ms, sends Command+Shift+D directly | Same Edit button. It does not foreground Codex |
| Delete | Edit: Backspace, tap by tap | B: Backspace, key repeat on | Same tap-by-tap Edit button |
| Escape | Edit: Escape | Minus: Escape | Same Edit page |
| Enter | Edit: Return. Free3 also has Enter. The overlap is fine | Plus: Return | Edit page only |
| Command+Tab | Free3 only | Not on the Joy-Con | Not on the pad. Use Mission Control |
| Page switch | Gray Edit at the bottom-right of Main. Gray Main at the bottom-right of Edit | No pages | Same two pages |
| What has to be running | iPhone on the same Wi-Fi, Touch Portal desktop, Services helper, and Free3 | InputConfig and the fused Joy-Con. No iPhone and no Touch Portal | iPhone on the same Wi-Fi, Touch Portal desktop, and the Services helper. No Free3 |

Joy-Con caveats, left as they are:

- A always opens Grok Bot. Pressing A while Codex is frontmost switches to Grok Bot and then starts Grok Bot dictate. That is intentional. Use X for Codex dictate.
- If Grok Bot lost focus because its upper area was clicked, A may not bring it back to the front.
- A and X wait about 0.4 seconds even when the target app is already frontmost, because of the open-app step.
- Karabiner may not see InputConfig’s synthetic keys. That is why A and X send the app’s own dictate shortcut directly.

As of 29 November 2026, the Joy-Con was the better of the Joy-Con and Free3 + iPhone setups. The pure-iPhone pages are documented as well. All three remain in this repo.

## Official defaults and current remaps

| | Official default | Current in this stack |
| --- | --- | --- |
| Grok Bot Dictate | Command+D. It cannot be changed in the app. | Still Command+D. Joy-Con A opens Grok Bot and sends Command+D. |
| Grok Bot Focus prompt | Command+I | Still Command+I. None of the three setups puts this on a pad button. |
| Grok Bot previous / next session | Option+Up / Option+Down | Unchanged. Touch Portal Prev/Next Session and Joy-Con L/R send these chords. |
| Codex Dictate | Command+Shift+D | Still Command+Shift+D. The Edit page sends that chord and does not open the app. Joy-Con X opens ChatGPT.app and then sends it. While Grok Bot is frontmost, Karabiner rewrites a keyboard or Touch Portal Command+Shift+D into Command+D. |
| Codex previous session (`previousThread`) | Not in [`configs/codex/keybindings.json`](configs/codex/keybindings.json). That file only stores `Alt+Up` for this command. An earlier Touch Portal page in this project sent Command+Option+Left. That is a previous-page example. A draft of `configs/codex/README.md` also named Command+Option+[. That was a draft example, not an official app default, and no config file contains it. | `Alt+Up`. The Edit page and Joy-Con L send Option+Up. |
| Codex next session (`nextThread`) | Not in [`configs/codex/keybindings.json`](configs/codex/keybindings.json). The same earlier page sent Command+Option+Right (previous-page example). | `Alt+Down`. The Edit page and Joy-Con R send Option+Down. |
| Karabiner 17.0.0 | Neither app ships this rule. | Unchanged. Only while Grok Bot (`com.anysphere.sand`) is frontmost, Command+Shift+D is rewritten to Command+D. That covers the keyboard and the Edit page’s Codex Dictate button. It does not cover Joy-Con presses. |
| Touch Portal pages | Not an application default. | Two free 4×2 pages: Main (desktop) in `(main).tml`, and Edit in `Edit.tml`. |

[`configs/codex/keybindings.json`](configs/codex/keybindings.json) records `Alt+Up` and `Alt+Down` for those two command ids. Command+Option+Left / Right are a previous-page example from an earlier Touch Portal page in this project. Command+Option+[ is a draft example from an older copy of `configs/codex/README.md`, not an official app default. Older wording that cites `Command+Alt+Left` was showing token style (`Alt`, not `Option`), not a binding stored in the file. The file uses `Up` / `Down`, not `ArrowUp` / `ArrowDown`. Install steps, shared by all three setups: [`configs/codex/README.md`](configs/codex/README.md#install-this-remap).

`focusMainChat` remains `Alt+L` in the file. It does not reliably focus the Codex composer. Dictate does not need the composer focused first. Command+I is only Grok Bot’s Focus prompt and is not on the pads. Do not add a Focus or Blur button.

## Setup 1 — Free3 + iPhone

HanLinYue / 翰林阅 Free3 is unchanged. It still has only Command+Tab, Dictate, and Enter.

The other half is the official **free** Touch Portal iPhone keypad: two 4×2 pages, which is the free tier’s one extra page. Touch Portal Pro was not purchased, and it is not a setup here. Cursor Left and Cursor Right are not on these pages. Adding them would require paying for Touch Portal Pro, because that takes a third page or a larger grid. Paying for Pro is a viable path. It was not taken, and buying Pro is not a required step. Do not add a third page. The desktop app has to be running. The phone and the Mac share a Wi-Fi network. Setup 3 uses these same two pages and leaves Free3 out.

| Tool | Role |
| --- | --- |
| Karabiner-Elements 17.0.0 | Only while Grok Bot (`com.anysphere.sand`) is frontmost, Command+Shift+D becomes Command+D (official Dictate). This is the keyboard path. It is not a Joy-Con mapper. |
| Official free Touch Portal 4.7.1 (Intel desktop + App Store iPhone client) | The phone sends Mac shortcuts over the LAN. The desktop app must stay open. |
| Official Touch Portal Services helper 1.1.0 | The process that actually presses keys. It is **not** inside the 4.7.1 Intel `.app`. Extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed. Leave the window titled **Touch Portal Services** open (minimized is fine). |
| HanLinYue Free3 | Unchanged: Command+Tab, Dictate, Enter. |
| ChatGPT / Codex desktop (`com.openai.codex`) | `~/.codex/keybindings.json` rebinds `previousThread` / `nextThread` to `Alt+Up` / `Alt+Down`, matching Grok Bot’s native session keys. |
| macOS Mission Control | Control+Up / Control+Down / Control+Left / Control+Right are used as shipped. System shortcuts are not edited. On the pure-iPhone setup, Mission Control is also how you switch apps, because Command+Tab is not on the pad. |

Do not install the desktop app with the Homebrew cask `touch-portal`. That download can stall. Use the official Intel DMG.

- Desktop DMG: <https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
- Helper zip: <https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>

Checksums are in the restore section below.

### The pages

Portrait 4×2 on both pages. `KEY_COLUMNS=4`, `KEY_ROWS=2`, `MAX=false`, `kGB=true`, `BTN_MARGIN=6`, `kFM=2`, `PO=2`, `BiT=false`, `BiR=true`.

Type: `TS=18`, `FF=Fredoka One`, `TP=2` (centered), `TC=-1`, `TA=5`. Two-word titles keep a newline inside `T` (a JSON `\n` in the export). Keep that newline. One-word titles stay one line.

Each page has one gray page-switch button (`#4B5563`) at the bottom-right. There is no `Input.tml`.

**Main (Desktop)** — file `(main).tml`, in-app title `Main`:

| Row | Title (`T`) | Sends |
| --- | --- | --- |
| 1 | `Mission\nControl` | Control+Up (17, 38) |
| 1 | `App\nWindows` | Control+Down (17, 40) |
| 1 | `Space\nLeft` | Control+Left (17, 37) |
| 1 | `Space\nRight` | Control+Right (17, 39) |
| 2 | `Scroll\nUp` | Page Up (33) |
| 2 | `Scroll\nDown` | Page Down (34) |
| 2 | `Tab` | Tab (9), no modifier. Not Command+Tab |
| 2 | `Edit` | `GOTO_PAGE_ACTION` to `/Edit.tml`. Gray |

**Edit** — file `Edit.tml`, in-app title `Edit`:

| Row | Title (`T`) | Sends |
| --- | --- | --- |
| 1 | `Prev\nSession` | Option+Up (18, 38) |
| 1 | `Next\nSession` | Option+Down (18, 40) |
| 1 | `Grok\nDictate` | Command+D (157, 68). The chord only. It does not open Grok Bot |
| 1 | `Codex\nDictate` | Command+Shift+D (157, 16, 68). The chord only. It does not open Codex |
| 2 | `Delete` | Backspace (8). One tap per press. Not key repeat |
| 2 | `Escape` | Escape (27) |
| 2 | `Enter` | Return (13) |
| 2 | `Main` | `GOTO_PAGE_ACTION` to `/(main).tml`. Gray |

These pages use the integer codes Touch Portal’s official editor exports. Return is `KEY_KEYCODES` `[13]`. That matches the live export. It is not Java `KeyEvent.VK_ENTER` (`10`).

Grok Bot already switches sessions with Option+Up / Option+Down. Codex `previousThread` / `nextThread` (the UI says Previous / Next sidebar item) are set to `Alt+Up` / `Alt+Down` by the shared procedure in [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). An earlier Touch Portal page in this project sent Command+Option+Left / Right. That is a previous-page example, and those chords are not in `keybindings.json`. The current Edit page sends Option+Up / Option+Down. Restart ChatGPT / Codex after editing the keybindings file. Free Touch Portal cannot reliably send two different chords from one button based on which app is frontmost, so Codex is changed to match Grok Bot, and Prev / Next Session send one pair.

The phone’s dictate buttons do not foreground an app. While Grok Bot is frontmost, Karabiner still rewrites the Codex Dictate chord (Command+Shift+D) to Command+D. These pages do not include Cursor Left or Cursor Right. Input focus is still unsolved, and it has two layers. There is no safe automatic blur, and these pages do not add a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once that window is focused, scroll still works better when the chat composer is not focused. Leave full screen and click the middle of the title bar, away from the traffic lights: that focuses the window and does not focus the composer. Escape and Shift+Esc are unsafe or do the wrong thing. Command+I is only Grok Bot’s Focus prompt and is not on these pages. Codex `focusMainChat` is unreliable. Dictate does not need the composer focused first.

Details: [`configs/touch-portal/README.md`](configs/touch-portal/README.md), [`configs/karabiner/README.md`](configs/karabiner/README.md), [`configs/codex/README.md`](configs/codex/README.md).

### Setup 1 in short

1. Install Karabiner-Elements and import `configs/karabiner/grok-bot-dictation.json`, or merge that rule into the existing profile. Do not overwrite a whole `karabiner.json`.
2. Install Touch Portal 4.7.1 from the official Intel DMG. Do not use the Homebrew cask.
3. Extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed. The signature is Apple Development, so `spctl` may warn. A good start logs services start result 0.
4. Enable both apps in **Accessibility** and **Input Monitoring**:
   - `/Applications/TouchPortal.app` (the list sometimes shows TouchPortal, with no space)
   - `~/Documents/TouchPortal/exec/Touch Portal Services BG.app` (often listed as Touch Portal Services BG)
   After Input Monitoring is granted, macOS may show **Quit & Reopen / Later**. The permission applies only after a real quit and reopen. Leave the Services window open; minimizing is fine.
5. Restore the two pages with the procedure in [`configs/touch-portal/README.md`](configs/touch-portal/README.md#restore-pages). Quit the desktop app and back up the pages folder first. Move `Input.tml` aside only if you recognize it as the obsolete page from this setup.
6. Codex session keys: follow [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Back up `~/.codex/keybindings.json`, change only `previousThread` and `nextThread`, keep every other entry including `null` unbindings, then restart ChatGPT / Codex. Do not replace the user’s file with the repo copy.
7. Leave the desktop app and the Services window running. Open the iPhone client on the same network.

Leave Free3 alone.

### Pitfalls

- **Without the official helper, every key is dead.** The 4.7.1 Intel installer does not include it. The phone can connect and show buttons, and nothing happens. Touch Portal may not even appear under Accessibility until the helper is installed.
- **Use `KEY_PRESS_ACTION` and the integer codes the official Touch Portal editor exports.** Known-good codes in this stack: Control=17, Option=18, Command=157, Up=38, Down=40, Left=37, Right=39, Tab=9, Page Up=33, Page Down=34, Return=13. Return is `[13]`, not Java `KeyEvent.VK_ENTER` (`10`). `KEY_PRESS_ACTION_V2` plus RawKeyInfo strings was tried and did not fire.
- **Empty cells in the 15×15 `BUTTONS` array must be `{}`, not JSON `null`.** `null` makes the page fail to load.
- **`BiT=true` means a transparent background.** Colors in the file are not painted. Official sample pages use `BiT=false`.
- **Shape comes from MAX and kGB, not from margin alone.** `MAX=true` on a portrait 4×2 stretches each cell into a tall bar. `MAX=false` with `kGB=false` pins the rows to the top and bottom with a large gap. `MAX=false` with `kGB=true` groups square buttons in the middle. `BTN_MARGIN=6` and `kFM=2` leave a visible gap. Free-tier corners are only the `BiR` switch.
- **Do not switch the grid to 2×4.** The free editor stamps “Pro Upgrade Required” on the bottom four buttons.
- **After a page edit or a desktop relaunch, the phone usually needs a refresh.** “Device Not Connected” is normal until it reconnects.
- **New apps are often missing from the Accessibility list** until they ask, or until they are added with +. The helper can land under a date group in the Open dialog. Search for “Touch Portal”.
- **Input focus is still unsolved, and it has two layers. There is no safe automatic blur.** There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once the window is focused, scroll still works better when the chat composer is not focused. Escape closes Grok Bot menus and can decline a Codex approval. Shift+Esc is ChatGPT “Focus Input” and Codex “Clear all unread indicators”. Both are unsafe or do the wrong thing, so they are not a blur. Control+F5 often does nothing in these Electron apps. A computed title-bar click is unsafe when the window is fullscreen-sized. To scroll, leave full screen by hand, click the middle of the title bar (away from the traffic lights), then use Scroll Up / Down. That click focuses the window and does not focus the composer. Do not add a Focus or Blur button.
- **Command+I is only Grok Bot’s Focus prompt, and it is not on the pads.** Codex `focusMainChat` does not reliably focus the composer. Dictate does not need the composer focused first. Do not add a Focus or Blur button.
- **Free Touch Portal cannot fan one button out to different chords per front app.** Session keys are unified first.
- **The Homebrew cask download can stall.** Use the official Intel DMG. Do not treat the cask as the install source.

## Setup 2 — Joy-Con + InputConfig

Self-contained macropad. Hold the fused pair like a Switch, not sideways. Mapper: official **InputConfig 1.11** from the Mac App Store only (id `6777759147`). Do not use BetterJoy, AntiMicroX, JoyKeyMapper, or Karabiner as the Joy-Con mapper.

Preset **Joy-Con Macropad**, id `876899B1-B8BD-4B66-94ED-8883326EFD52`, 20 bindings, `buttonFamily` `nintendo`, pinned to the Joy-Con (L/R) pair. The file matches the live mapping as of 29 November 2026 (Asia/Shanghai): stick-axis deadzone 0.45, and ZL / ZR send Left Arrow / Right Arrow with key repeat. `sensitivityMultiplier` stays 1. D-pad bindings are unchanged.

The written table in [`configs/inputconfig/KEYMAP.md`](configs/inputconfig/KEYMAP.md) is authoritative where the UI truncates a label. The screenshot is the current in-app layout: ZL is Cursor Left and ZR is Cursor Right. InputConfig clips ZR’s “repeats while held”, the Codex Command+Shift+D chord, and Space Right’s Control+Right.

![InputConfig layout of the Joy-Con Macropad preset](configs/inputconfig/joy-con-macropad-layout.png)

The screenshot above is the current mapping. ZL shows Cursor Left (Left Arrow), repeats while held. ZR shows Cursor Right; the rest of “repeats while held” is clipped. The written keymap is authoritative for the clipped labels. The diagram below spells those labels out in full.

The controller graphic in that screenshot is InputConfig’s own UI (third-party). This repository’s CC BY 4.0 text covers the setup documentation and the preset files, and it does not relicense that UI.

![Labeled diagram of the same preset, held like a Switch](configs/inputconfig/joy-con-macropad-diagram.svg)

Emergency stop: hold Minus and Plus for 3 seconds (this works even if those buttons are remapped), or choose Deactivate on the menu-bar InputConfig icon.

Restore on a new Mac is a fresh InputConfig 1.11 import: pair both controllers and confirm the device is Joy-Con (L/R), then import the JSON. The export’s filename and `groupID` are source-machine values and are not kept. If Grok Bot or ChatGPT.app is not in `/Applications`, retarget the A and X open-app paths. Steps: [`configs/inputconfig/README.md`](configs/inputconfig/README.md). L and R send Option+Up / Option+Down, so Codex still needs [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). InputConfig always starts with no preset active.

## Setup 3 — Pure iPhone, no Free3

The same two Touch Portal pages as setup 1, and no HanLinYue Free3.

Command+Tab is not on the pad. Cursor Left and Cursor Right are not on these pages either. Switch apps with Mission Control (Control+Up on Main). Grok Dictate and Codex Dictate send only Command+D and Command+Shift+D. They do not open or foreground the app the way Joy-Con A and X do. Delete is tap-by-tap. Adding Cursor Left and Cursor Right here would require paying for Touch Portal Pro, which is a viable path and was not taken.

Input focus is still unsolved, and it has two layers. There is no safe automatic blur, and this setup does not add a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once that window is focused, scroll still works better when the chat composer is not focused. The workaround for both layers is to leave full screen and click the middle of the title bar, away from the traffic lights: that focuses the window and does not focus the composer. Escape and Shift+Esc are unsafe or do the wrong thing. Command+I is only Grok Bot’s Focus prompt and is not on the pad. Codex `focusMainChat` is unreliable. Dictate does not need the composer focused first.

What has to be running: the iPhone on the same Wi-Fi, the Touch Portal desktop, and the Services helper. Restore the pages with the same procedure as setup 1: [`configs/touch-portal/README.md`](configs/touch-portal/README.md#restore-pages). Codex session keys use the same remap as the other setups: [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Leave Free3 out.

## Restore

1. **Karabiner.** Follow [`configs/karabiner/README.md`](configs/karabiner/README.md). Version 17.0.0. Do not overwrite other rules.
2. **Touch Portal pages.** Setups 1 and 3 use the same procedure: [`configs/touch-portal/README.md`](configs/touch-portal/README.md#restore-pages). Quit the desktop app and back up `~/Documents/TouchPortal/pages/` first. Copy both page files in. Move `Input.tml` aside only if you recognize it as the obsolete page from this setup. Relaunch the desktop, leave the Touch Portal Services status window open, and refresh the iPhone.
3. **Helper,** if it is missing. Download the official zip, check sha256 `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`, extract it, and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed. The desktop DMG sha256 is `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`. Do not commit the `.app`.
4. **Permissions.** Both apps in Accessibility and Input Monitoring. Honor Quit & Reopen.
5. **Codex.** Setups 1, 2, and 3 share [`configs/codex/README.md`](configs/codex/README.md#install-this-remap): back up `~/.codex/keybindings.json`, change only `previousThread` and `nextThread`, keep every other entry including `null` unbindings, then restart ChatGPT / Codex. Do not replace the user’s file with the repo copy.
6. **Joy-Con.** Follow [`configs/inputconfig/README.md`](configs/inputconfig/README.md): pair both controllers, confirm Joy-Con (L/R), import on InputConfig 1.11, and retarget A and X if the apps are not in `/Applications`. Then Activate.
7. Do not restore `config.properties` or logs (they can contain a network interface and an IP). Do not change Free3’s three buttons.

## What this repo contains

Configs, this README, the Chinese twins, and the optional agent skill.

It does not contain a full `Documents/TouchPortal` tree, `config.properties`, logs, the helper binary, the InputConfig container beyond the one preset JSON, any IP address, webhook, or API key.

File index: [`configs/README.md`](configs/README.md).
