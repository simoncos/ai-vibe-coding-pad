**中文版：** [README.zh.md](README.zh.md)

# mac-control-pad

**This control pad was built for dictation-based AI vibe coding** — speaking to coding agents with hands off the keyboard. It is not a general-purpose gamepad or macropad.

This repository is reproducible setup documentation and presets for three Mac control-pad setups that send the same chords into the app that is already in front. The front apps documented here are Grok Bot, Codex, WorkBuddy, ZCode, and Antigravity App. Dictation is central: the pads send Command+D and Command+Shift+D for hands-free voice input while reviewing and steering agent sessions. Which apps need an in-app change, and which tools this repository configures, is in [Official defaults and current remaps](#official-defaults).

The human documentation starts here. [`skill.md`](skill.md) is an optional agent skill. [`skill.zh.md`](skill.zh.md) is its Chinese version.

<a id="pick-a-setup"></a>

## Pick a setup

- Official Joy-Con → [Setup 2](#setup-2)
- You already have a HanLinYue Free3 and an iPhone → [Setup 1](#setup-1)
- iPhone only → [Setup 3](#setup-3)

Setup 2 is the more complete option. ZL and ZR send cursor left and right with key repeat. A is one dictation key: a short press sends Command+D, and holding A for 450 ms sends Command+Shift+D. X sends Command+R (Refresh) on a short press only, with no hold. It does not need the iPhone and the Mac on the same Wi-Fi.

| | Setup 1 — Free3 + iPhone | Setup 2 — Joy-Con | Setup 3 — iPhone only |
| --- | --- | --- | --- |
| Hardware | HanLinYue Free3, already set to Command+Tab, Dictate, and Enter; an iPhone | Joy-Con (L) and Joy-Con (R), held as a pair | An iPhone |
| Mac software | Karabiner-Elements 17.0.0 (optional, recommended); Touch Portal 4.7.1 from the official Intel DMG; Touch Portal Services helper 1.1.0 | InputConfig 1.11 from the Mac App Store. Combined Joy-Con pairing needs macOS 13 or later | The same Touch Portal desktop installer and helper as Setup 1. Karabiner-Elements is optional and recommended. No Free3 |
| Phone | Official Touch Portal iPhone client, on the same Wi-Fi as the Mac | None. No Touch Portal | Official Touch Portal iPhone client, on the same Wi-Fi as the Mac |
| Session keys | Edit: Option+Up / Option+Down. Grok Bot already matches. Codex, WorkBuddy, and ZCode follow [in-app settings](#in-app-settings). | L / R send the same chords. Same in-app rows. | Same Edit page as Setup 1. |

This repository documents those three setups. It uses only the official free Touch Portal tier. The iPhone layouts do not have cursor left or cursor right. Adding another page or a larger grid would need Touch Portal Pro, which is not a setup here and was not purchased. There is no Stream Deck setup.

<a id="contents"></a>

## Contents

- [Three setups](#three-setups)
- [Known limitations](#known-limitations)
- [Official defaults and current remaps](#official-defaults)
  - [At a glance](#remap-at-a-glance)
  - [In-app settings](#in-app-settings)
  - [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps)
  - [Other-tool settings](#other-tool-settings)
- [Setup 1 — Free3 + iPhone](#setup-1)
- [Setup 2 — Joy-Con + InputConfig](#setup-2)
- [Setup 3 — iPhone only, no Free3](#setup-3)
- [Restore](#restore)

## License

This repository is licensed under the MIT License. Copyright (c) 2026 Che Zhao. The legal text is [LICENSE](LICENSE). The MIT terms cover this repository’s setup documentation and preset files (the three setups below, and the notes under [`configs/`](configs/README.md)).

InputConfig’s application UI, Touch Portal UI, and Nintendo / Joy-Con hardware photos are third-party and are not licensed as original MIT-licensed material of this repository. The labeled diagram in [`configs/inputconfig/joy-con-macropad-diagram.svg`](configs/inputconfig/joy-con-macropad-diagram.svg) is drawn for this repository. This preset does not include an InputConfig screenshot.

<a id="three-setups"></a>

## Three setups

Setups 1 and 3 share the same two Touch Portal pages. Setup 1 also keeps HanLinYue Free3. Setup 2 is the Joy-Con.

- **Command+Tab** is only on Free3. The Joy-Con does not have it. The iPhone-only setup does not have it either; use Mission Control to switch apps.
- **Joy-Con Dictate** is A. A short press sends Command+D into the app that is already frontmost. Holding A for 450 ms sends Command+Shift+D. X sends Command+R (Refresh) on a short press only, with no hold. The phone’s Grok Dictate and Codex Dictate each send only their own shortcut, into the app that is already frontmost.
- **Enter and Dictate** exist both on Free3 and on the Edit page. In Setup 1 that overlap is redundant and fine.
- **Delete** on the Edit page is one tap per press (Backspace). Touch Portal is not set up for key repeat. Joy-Con B repeats, following the system key-repeat delay and interval.
- **Cursor Left and Cursor Right** are on the Joy-Con only. ZL sends Left Arrow and ZR sends Right Arrow, both with key repeat. The iPhone pages do not have these two keys.
- **Scroll** depends on which window is focused. Joy-Con right stick sends Mouse Wheel, which works even with the composer focused. Touch Portal sends Page Up / Page Down. See [Known limitations](#known-limitations).

| | Free3 + iPhone | Joy-Con + InputConfig | iPhone only (no Free3) |
| --- | --- | --- | --- |
| Mission Control | Main: Control+Up | Left stick up and D-pad up: Control+Up | Same Main page |
| Application Windows | Main: Control+Down | Left stick down and D-pad down: Control+Down | Same Main page |
| Space Left | Main: Control+Left | Left stick left and D-pad left: Control+Left | Same Main page |
| Space Right | Main: Control+Right | Left stick right and D-pad right: Control+Right | Same Main page |
| Scroll Up | Main: Page Up | Right stick up: Mouse Wheel up | Same Main page |
| Scroll Down | Main: Page Down | Right stick down: Mouse Wheel down. Left and right unbound | Same Main page |
| Tab | Main: Tab | Y: Tab | Same Main page |
| Prev Session | Edit: Option+Up | L: Option+Up | Same Edit page |
| Next Session | Edit: Option+Down | R: Option+Down | Same Edit page |
| Cursor Left | Not on the iPhone pages | ZL: Left Arrow, key repeat on | Not on the iPhone pages |
| Cursor Right | Not on the iPhone pages | ZR: Right Arrow, key repeat on | Not on the iPhone pages |
| Grok Dictate | Edit sends Command+D only. Free3’s Dictate button is unchanged. The overlap is fine | A, short press: Command+D into the frontmost app. Hold A 450 ms: Command+Shift+D (Codex Dictate) | Edit sends Command+D only, into the frontmost app |
| Codex Dictate | Edit sends Command+Shift+D only, into the frontmost app. If Grok Bot is frontmost, Karabiner turns that shortcut into Command+D | The same A hold (450 ms) sends Command+Shift+D. Karabiner does not rewrite this Joy-Con hold | Same Edit button, into the frontmost app |
| Refresh | Not on Free3 or the iPhone pages | X: Command+R, short press only, no hold. Left Command + R | Not on the iPhone pages |
| Delete | Edit: Backspace, tap by tap | B: Backspace, key repeat on | Same tap-by-tap Edit button |
| Escape | Edit: Escape | Minus: Escape | Same Edit page |
| Enter | Edit: Return. Free3 also has Enter. The overlap is fine | Plus: short press Return, fires on release. Hold 3 seconds: Command+Enter. Hold Plus alone | Edit page only. The phone’s Enter stays Return |
| Command+Tab | Free3 only | Not on the Joy-Con | Not on the pad. Use Mission Control |
| Page switch | Gray Edit at the bottom-right of Main. Gray Main at the bottom-right of Edit | No pages | Same two pages |
| What has to be running | iPhone on the same Wi-Fi, Touch Portal desktop, Services helper, and Free3 | InputConfig and the fused Joy-Con. No iPhone and no Touch Portal | iPhone on the same Wi-Fi, Touch Portal desktop, and the Services helper. No Free3 |

Prev Session, Next Session, and Joy-Con L / R send Option+Up / Option+Down into the front app. Grok Bot already uses that pair. Codex, WorkBuddy, ZCode, and Antigravity App use it after the in-app rows in [Official defaults and current remaps](#official-defaults). WorkBuddy and ZCode call those chords previous task and next task. Antigravity App calls them previous session and next session. Joy-Con Plus hold sends Command+Enter. Codex treats that hold as Steer only after its in-app remap.

<a id="known-limitations"></a>

## Known limitations

### Incompletely supported keys

Several control-pad keys do not work the same way across all documented front apps (Grok Bot, Codex, WorkBuddy, ZCode, and Antigravity App). The same physical keys always emit the same chords because InputConfig has no per-app conditions; an app matches only through its own shortcuts.

**Plus hold (3 seconds, Command+Enter):** Steer only in Codex, and only after the in-app remap that binds `composer.steer` to `CmdOrCtrl+Enter` and unbinds `composer.submitInBackground` (the factory Command+Enter was send-in-the-background). Grok Bot has no Steer mode; it already runs in the background, and a short Plus (Enter) is the follow-up. WorkBuddy: in the main composer this chord defaults to a newline; in the Cowriting AI-edit box, Plus hold sends. ZCode: Command+Enter is left unbound; there is no Steer equivalent. Antigravity App: no Steer shortcut; send was deliberately left as Enter so Plus hold would not accidentally send, and Command+Enter was not bound as an alternate send. Touch Portal / iPhone Enter has no hold; it stays Return.

**A (dictation)** is not one chord for every app. Short press is Command+D: Grok Bot dictate, WorkBuddy voice only when voice input is enabled, ZCode voice (added), Antigravity dictate (remapped). Codex dictate is Command+Shift+D (the 450 ms A hold), not the short press. Hold A sends Command+Shift+D. Karabiner rewrites Command+Shift+D to Command+D only for the keyboard and Touch Portal while Grok Bot is frontmost; it does not see InputConfig Joy-Con events (live-tested 2026-12-02), so a Joy-Con A hold into Grok Bot is not rewritten into Grok dictate.

**L / R (Option+Up / Option+Down)** switch sessions or tasks after the in-app remaps, except WorkBuddy ignores previous/next task while focus is in the composer, a search field, or an overlay; click a task in the sidebar first, with the WorkBuddy window already frontmost.

**Minus (Escape)** is not a universal stop or blur. It closes Grok Bot menus and can decline a Codex approval. Do not recommend Escape or Shift+Esc as a blur (Shift+Esc is ChatGPT Focus Input and Codex Clear all unread indicators). There is no safe automatic blur / unfocus button on the pad.

**Scroll:** only acts on a focused window; an unfocused window does nothing. Joy-Con right stick sends Mouse Wheel and can scroll while the composer is focused, but if the pointer is over the input box the wheel may scroll the input box instead of the transcript. Touch Portal Scroll Up/Down still send Page Up / Page Down. Window-unfocused scrolling remains unsolved. Workaround stays: leave full screen and click the middle of the title bar, away from the traffic lights.

**Setup gaps, not app remaps:** X (Command+R refresh) and ZL/ZR (cursor left/right with key repeat) are Joy-Con only, not on the iPhone Touch Portal pages. Official InputConfig deactivate is hold Minus+Plus for 3 seconds; the Plus Steer hold is the same three seconds, so hold Plus alone (holding Minus at the same time can deactivate the preset).

### Detail

Scroll Up and Scroll Down act on the focused window. If that window is not focused, they do nothing. Once the window is focused, the Joy-Con right stick now sends Mouse Wheel events, which scroll even when the chat composer is focused. The old Page Up / Page Down keys were awkward with the composer focused; the right stick was remapped to Mouse Wheel on 2026-12-05. If the pointer is over the input box, the wheel may scroll the input box instead of the transcript. Touch Portal still sends Page Up / Page Down.

The workaround for an unfocused window is to leave full screen and click the middle of the title bar, away from the traffic lights. That click focuses the window and does not focus the composer.

Escape must not be used as a blur. It closes Grok Bot menus and can decline a Codex approval. Shift+Esc must not be used either: in ChatGPT it is “Focus Input”, and in Codex it is “Clear all unread indicators”. A computed title-bar click is unsafe when the window is fullscreen-sized, and Control+F5 often does nothing in these apps.

Dictate does not need the composer focused first. On the Joy-Con, that dictate key is A: a short press is Command+D, and holding A for 450 ms is Command+Shift+D. The frontmost app receives the chord.

InputConfig has no per-binding condition for which app is in front, so the same physical keys always emit the same chords. Another app matches the pad through its own shortcuts. Which rows are in-app settings, and which are other tools, is the inventory in [Official defaults and current remaps](#official-defaults). The Joy-Con preset was not changed for WorkBuddy, ZCode, or Antigravity App. Karabiner does not see InputConfig Joy-Con events (live-tested 2026-12-02). WorkBuddy ignores previous task and next task while focus is in the composer, a search field, or an overlay. Click a task in the sidebar first, with the WorkBuddy window already frontmost. Grok Bot and Codex were not found to ignore session switch in that same way while the composer is focused. For those two apps, the better-known focus limit is a window that is not frontmost.

This repository does not include a Focus or Blur button, and it does not recommend adding one, because there is no safe automatic blur. Command+I is only Grok Bot’s Focus prompt and is not on any pad. Codex `focusMainChat` does not reliably focus the composer.

<a id="official-defaults"></a>

## Official defaults and current remaps

Everything this macropad setup changes is in the two groups below. **In-app settings** are inside Grok Bot, Codex, WorkBuddy, or ZCode. **Other-tool settings** are InputConfig, Karabiner-Elements, Touch Portal, and Free3. Behavior caveats stay in [Known limitations](#known-limitations).

<a id="remap-at-a-glance"></a>

### At a glance

| Where | Kind | What must change |
| --- | --- | --- |
| Grok Bot | In-app setting | Nothing. Dictate stays Command+D. Previous / next session stay Option+Up / Option+Down. |
| Codex | In-app setting | `~/.codex/keybindings.json`: `previousThread` `Alt+Up`, `nextThread` `Alt+Down`, `composer.steer` `CmdOrCtrl+Enter`, `composer.submitInBackground` `null`. Dictate stays Command+Shift+D. |
| WorkBuddy | In-app setting | Settings → 快捷键. Unassign hold-left-Option voice. Previous / next task become Option+Up / Option+Down. Keep locked Command+D, send Enter, and stop Escape. |
| ZCode | In-app setting | Settings → Keyboard Shortcuts. Voice keeps Command+Shift+D and also uses Command+D. Previous / next task become Option+Up / Option+Down. Send stays Enter. Leave Command+Enter unbound. |
| Antigravity App | In-app setting | Settings → Shortcuts and Settings → General → Input Box. Dictate becomes Command+D and Command+Shift+D (was Control+M). Unbind Split Right and Split Down (were Command+D and Command+Shift+D). Send stays Enter. L / R stay Option+Up / Option+Down. |
| InputConfig 1.11 | Other tool | This repository’s Joy-Con preset. It was not changed for WorkBuddy, ZCode, or Antigravity App. |
| Karabiner-Elements 17 | Other tool | One rule: while Grok Bot is frontmost, Command+Shift+D becomes Command+D on the keyboard and in Touch Portal. |
| Touch Portal | Other tool | The free pages in this repository (Setups 1 and 3). |
| Free3 | Other tool | Nothing. This repository does not reprogram it. |

<a id="in-app-settings"></a>

### In-app settings

These are each app’s own shortcut settings. The pad’s chords stay the same. An app either already matches them, or is set here so that it does.

#### Grok Bot

No in-app change.

| Action | Official default | Current |
| --- | --- | --- |
| Dictate | Command+D. It cannot be changed in the app. | No change. Joy-Con A sends Command+D on a short press, into the frontmost app. The iPhone Grok Dictate button sends Command+D only. |
| Previous / next session | Option+Up / Option+Down | No change. That pair is what the pad sends. Touch Portal Prev/Next Session and Joy-Con L/R send it. |
| Focus prompt | Command+I | Not sent. See [Known limitations](#known-limitations). |

#### Codex

In-app, through `~/.codex/keybindings.json`. The steps are in [`configs/codex/README.md`](configs/codex/README.md#install-this-remap).

| Action | Official default | Current |
| --- | --- | --- |
| Dictate | Command+Shift+D | No in-app change. Joy-Con A sends it when held for 450 ms. X sends Command+R (Refresh) on a short press and has no hold. The iPhone button sends Command+Shift+D only. While Grok Bot is frontmost, the Karabiner row under [Other-tool settings](#other-tool-settings) rewrites a keyboard or Touch Portal Command+Shift+D. |
| Previous session (`previousThread`) | Not verified in this repository. | `Alt+Up`. The Edit page and Joy-Con L send Option+Up. |
| Next session (`nextThread`) | Not verified in this repository. | `Alt+Down`. The Edit page and Joy-Con R send Option+Down. |
| Steer (`composer.steer`) | No factory default shortcut. | `CmdOrCtrl+Enter`. Joy-Con Plus sends Command+Enter when held for 3 seconds. A short press of Plus stays Return and fires on release. |
| Send in the background (`composer.submitInBackground`) | Command+Enter (`CmdOrCtrl+Enter`). | Unbound (`null`). That factory shortcut is why a Plus hold used to do something without Steering: it sent the message in the background. |

On disk, the Codex file uses `Alt`, not `Option`, and `Up` / `Down`, not `ArrowUp` / `ArrowDown`. Steer is written `CmdOrCtrl+Enter`. All three setups share [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Do not replace the user’s `~/.codex/keybindings.json` with the copy in this repository. If that file already has `focusMainChat` set to `Alt+L`, the entry does not reliably focus the Codex composer. See [Known limitations](#known-limitations). Restart ChatGPT / Codex after editing the file. Do not inject keys into a live chat or an open approval just to try Steer.

The free Touch Portal pages cannot reliably send two different shortcuts from one button based on which app is in front. Codex is changed to match Grok Bot, and Prev Session / Next Session send one pair. Restart ChatGPT / Codex after editing the keybindings file.

#### WorkBuddy

In-app on the author’s Mac, version 5.11.3, applied 2026-12-02. Open Settings → 快捷键 (the avatar menu, or Help → 设置 → 快捷键).

| Action | Official default | Current |
| --- | --- | --- |
| Voice (hold) | Hold left Option | Unassigned. |
| Voice (combo) | Command+D, and the row is locked | Kept. Command+D voice works only when voice input is enabled. |
| Send | Enter | Still Enter. |
| Stop | Escape | Still Escape. |
| Previous / next task | Command+[ / Command+] | Option+Up / Option+Down. |
| Plus hold (Command+Enter) | This is not Steer. In the main composer the default is a newline. | Left that way. In the Cowriting AI-edit box, Plus hold sends. |

Shortcuts may cloud-sync. WorkBuddy ignores previous task and next task while focus is in the composer, a search field, or an overlay. That caveat is in [Known limitations](#known-limitations).

#### ZCode

In-app on the author’s Mac, version 4.1.2, applied 2026-12-02. Open Settings → Keyboard Shortcuts.

| Action | Official default | Current |
| --- | --- | --- |
| Voice | Command+Shift+D only. Command+D is not bound. | Both Command+Shift+D and Command+D. If a row is reset, keep Command+Shift+D. |
| Send | Enter | Still Enter. |
| Previous / next task | Command+Shift+[ / Command+Shift+] | Option+Up / Option+Down. |
| Steer / Command+Enter | Not bound. There is no Steer shortcut. | Left unbound. Leave the Plus hold unbound. |

#### Antigravity App

In-app on the author's Mac, version 2.37.0, applied 2026-12-03 23:16 Asia/Shanghai. Bundle identifier `com.google.antigravity`. Open Settings → Shortcuts and Settings → General → Input Box.

| Action | Official default | Current |
| --- | --- | --- |
| Dictate (toggleVoiceRecording) | Control+M | Command+D and Command+Shift+D. Short press A and hold A. |
| Send (sendMessageShortcut) | Enter (factory default). The Input Box setting was unset, so the app default applies. | Still Enter. Plus hold (Command+Enter) sends from the pad, but Antigravity has no Steer equivalent and Command+Enter was not bound as an alternate send. |
| Previous / next session (conversation.selectPrevious / conversation.selectNext) | Option+Up / Option+Down | No change. L / R and the Edit page already send that pair. |
| Split Right (splitConvoHorizontal) | Command+D | Unbound. That chord is now dictate. |
| Split Down (splitConvoVertical) | Command+Shift+D | Unbound. That chord is now dictate. |

Settings are saved in `userSettings.customKeybindings` within `~/.gemini/config/config.json`. A local backup was taken before these changes at `~/Documents/antigravity-shortcut-backups/20261203-231620-before-pad-remap`. Antigravity's voice mode is a separate feature; it is not related to this dictate remap. Remote Control was not enabled and is not part of this setup.

<a id="front-apps"></a>

### When WorkBuddy, ZCode, or Antigravity App is in front

WorkBuddy, ZCode, and Antigravity App are not another hardware setup. Setups 1, 2, and 3 keep sending the same chords. The Joy-Con preset, the Karabiner rule, the Touch Portal pages, and Free3 were not changed for these three apps.

Set the rows in the WorkBuddy, ZCode, and Antigravity App tables above, inside the app:

- WorkBuddy, on the author’s Mac, version 5.11.3, applied 2026-12-02. Open Settings → 快捷键 (the avatar menu, or Help → 设置 → 快捷键).
- ZCode, on the author’s Mac, version 4.1.2, applied 2026-12-02. Open Settings → Keyboard Shortcuts. If a voice row is reset, keep Command+Shift+D.
- Antigravity App, on the author's Mac, version 2.37.0, applied 2026-12-03 23:16 Asia/Shanghai. Open Settings → Shortcuts and Settings → General → Input Box.

Do not edit InputConfig, Karabiner, or Touch Portal to special-case either app. What Plus hold does in each app is in those tables. Focus behavior stays in [Known limitations](#known-limitations).

<a id="other-tool-settings"></a>

### Other-tool settings

These live in InputConfig, Karabiner-Elements, Touch Portal, and Free3. They are not the shortcut pages inside Grok Bot, Codex, WorkBuddy, or ZCode.

| Tool | Stock | What this repository sets |
| --- | --- | --- |
| InputConfig 1.11 Joy-Con preset | InputConfig does not ship this pad preset. | A short press is Command+D. Holding A for 450 ms is Command+Shift+D. X is Command+R on a short press, with no hold. L / R are Option+Up / Option+Down. A short press of Plus is Enter (Return, on release). Holding Plus for 3 seconds is Command+Enter. The written map is [`configs/inputconfig/KEYMAP.md`](configs/inputconfig/KEYMAP.md). The Joy-Con preset was not changed for WorkBuddy, ZCode, or Antigravity App. |
| Karabiner-Elements 17.0.0 | Neither app ships this rule. | Only while Grok Bot (`com.anysphere.sand`) is frontmost, Command+Shift+D is rewritten to Command+D. That covers the keyboard and the Edit page’s Codex Dictate button. It does not cover Joy-Con presses. Live-tested on 2026-12-02: Karabiner does not see InputConfig Joy-Con events, so A is a short press and a 450 ms hold rather than one chord for Karabiner to rewrite. |
| Touch Portal free pages | Not an application default. | The two free pages in this repository, used by Setups 1 and 3. |
| Free3 | On the author’s device the three keys are Command+Tab, Dictate, and Enter. | Not reprogrammed by this repository. |

<a id="setup-1"></a>

## Setup 1 — Free3 + iPhone

This repository does not include Free3 programming or firmware instructions. On the author’s device the three existing keys are Command+Tab, Dictate, and Enter. If the Free3 is not already set up that way, use [Setup 2](#setup-2) or [Setup 3](#setup-3).

The other half is the official free Touch Portal iPhone keypad: two portrait 4×2 pages, Main and Edit. Cursor left and cursor right are not on these pages. The desktop app has to be running. The phone and the Mac share a Wi-Fi network. Setup 3 uses these same two pages and leaves Free3 out.

The documented desktop installer is the official Intel DMG. Do not use the Homebrew cask `touch-portal`. That download can stall.

| Tool | Role |
| --- | --- |
| Karabiner-Elements 17.0.0 | Optional, and recommended. Only while Grok Bot (`com.anysphere.sand`) is frontmost, Command+Shift+D becomes Command+D. This still matters when the phone sends Codex Dictate and Grok Bot is the front app. It is not a Joy-Con mapper. |
| Official free Touch Portal 4.7.1 | Intel desktop app, plus the [iPhone client on the App Store](https://apps.apple.com/us/app/touch-portal/id1410172542). The phone sends Mac shortcuts over the LAN. The desktop app must stay open. |
| Official Touch Portal Services helper 1.1.0 | The process that actually presses keys. It is **not** inside the 4.7.1 Intel `.app`. Extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed. Leave the window titled **Touch Portal Services** open (minimized is fine). |
| HanLinYue Free3 | On the author’s device: Command+Tab, Dictate, Enter. This repository does not reprogram it. |
| ChatGPT / Codex desktop (`com.openai.codex`) | In-app, through `~/.codex/keybindings.json`. The four entries and the install rules are in [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Grok Bot is not edited. |
| Grok Bot | No in-app change. Dictate stays Command+D. Previous / next session stay Option+Up / Option+Down. |
| WorkBuddy, ZCode, and Antigravity App | Optional front apps. In-app settings only, in [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps). This repository does not ship a config file for them. |
| macOS Mission Control | Control+Up / Control+Down / Control+Left / Control+Right are used as shipped. System shortcuts are not edited. |

- iPhone client: <https://apps.apple.com/us/app/touch-portal/id1410172542>
- Desktop DMG: <https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
- Helper zip: <https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>

Checksums are in [Restore](#restore-setup-1).

### The pages

Both pages are portrait 4×2. Each page has one gray page-switch button at the bottom-right. There is no `Input.tml`.

Button names and the shortcuts they send are below. Export fields and editor pitfalls are in [`configs/touch-portal/README.md`](configs/touch-portal/README.md). Read that file before editing the page files.

**Main** — file `(main).tml`:

| Button | Sends |
| --- | --- |
| Mission Control | Control+Up |
| App Windows | Control+Down |
| Space Left | Control+Left |
| Space Right | Control+Right |
| Scroll Up | Page Up |
| Scroll Down | Page Down |
| Tab | Tab, with no modifier. Not Command+Tab |
| Edit | Switches to the Edit page. Gray |

**Edit** — file `Edit.tml`:

| Button | Sends |
| --- | --- |
| Prev Session | Option+Up |
| Next Session | Option+Down |
| Grok Dictate | Command+D only. It does not open Grok Bot |
| Codex Dictate | Command+Shift+D only. It does not open Codex |
| Delete | Backspace. One tap per press |
| Escape | Escape |
| Enter | Return |
| Main | Switches to the Main page. Gray |

The phone’s dictate buttons do not bring an app forward. While Grok Bot is frontmost, Karabiner still rewrites Codex Dictate (Command+Shift+D) to Command+D. Scroll needs the window focused: see [Known limitations](#known-limitations).

Details: [`configs/touch-portal/README.md`](configs/touch-portal/README.md), [`configs/karabiner/README.md`](configs/karabiner/README.md), [`configs/codex/README.md`](configs/codex/README.md). WorkBuddy, ZCode, or Antigravity App, when any is the front app: [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps).

<a id="setup-1-in-short"></a>

### Setup 1 in short

1. Optional, recommended: install Karabiner-Elements and import `configs/karabiner/grok-bot-dictation.json`, or merge that rule into the existing profile. Do not overwrite a whole `karabiner.json`. The rule matters when Codex Dictate is sent while Grok Bot is frontmost.
2. Install Touch Portal 4.7.1 from the official Intel DMG. Do not use the Homebrew cask. Install the iPhone client from the App Store: <https://apps.apple.com/us/app/touch-portal/id1410172542>.
3. Extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed. The signature is Apple Development, so `spctl` may warn. A good start logs services start result 0.
4. Enable both apps in **Accessibility** and **Input Monitoring**:
   - `/Applications/TouchPortal.app` (the list sometimes shows TouchPortal, with no space)
   - `~/Documents/TouchPortal/exec/Touch Portal Services BG.app` (often listed as Touch Portal Services BG)
   After Input Monitoring is granted, macOS may show **Quit & Reopen / Later**. The permission applies only after a real quit and reopen. Leave the Services window open; minimizing is fine.
5. Restore the two pages with the procedure in [`configs/touch-portal/README.md`](configs/touch-portal/README.md#restore-pages). Quit the desktop app and back up the pages folder first. Move `Input.tml` aside only if you recognize it as the obsolete page from this setup.
6. Codex: follow [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Do not replace the user’s `~/.codex/keybindings.json` with the repo copy. Restart ChatGPT / Codex after the edit. Do not inject keys into a live chat or an open approval just to try it.
7. If WorkBuddy, ZCode, or Antigravity App will be the front app, set that app’s rows in [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps). Do not reprogram the phone pages or Free3 for them.
8. Leave the desktop app and the Services window running. Open the iPhone client on the same network.

Leave Free3 alone. This repository does not reprogram it.

<a id="setup-1-pitfalls"></a>

### Pitfalls

- **Without the official helper, every key is dead.** The 4.7.1 Intel installer does not include it. The phone can connect and show buttons, and nothing happens. Touch Portal may not appear under Accessibility until the helper is installed.
- **After a page edit or a desktop relaunch, the phone usually needs a refresh.** “Device Not Connected” is normal until it reconnects.
- **New apps are often missing from the Accessibility list** until they ask, or until they are added with +. The helper can land under a date group in the Open dialog. Search for “Touch Portal”.
- **Before editing page files, read [`configs/touch-portal/README.md`](configs/touch-portal/README.md).** That file has the export fields and the editor pitfalls.
- **Scroll needs the window focused.** See [Known limitations](#known-limitations).
- **The documented desktop installer is the official Intel DMG.** The Homebrew cask download can stall. Do not use the cask as the install source.

<a id="setup-2"></a>

## Setup 2 — Joy-Con + InputConfig

Self-contained macropad. Hold the fused pair like a Switch, not sideways. Mapper: official **InputConfig 1.11** from the Mac App Store only (id `6777759147`, <https://apps.apple.com/us/app/inputconfig/id6777759147>). Do not use BetterJoy, AntiMicroX, JoyKeyMapper, or Karabiner as the Joy-Con mapper.

Combined Joy-Con pairing needs macOS 13 or later. With both controllers connected, that system can show a combined Joy-Con Pair. This preset is pinned to that device: `controllerModel` `joycon-pair`, custom name `Joy-Con (L/R)`.

Preset **Joy-Con Macropad**, id `876899B1-B8BD-4B66-94ED-8883326EFD52`, 20 bindings, `buttonFamily` `nintendo`. The file matches the live mapping as of 3 December 2026, about 08:11 (Asia/Shanghai): stick-axis deadzone 0.55, ZL / ZR send Left Arrow / Right Arrow with key repeat, Plus sends Return on a short press (on release) or Command+Enter when held for 3 seconds (Codex Steer), and A is one dictation key. A short press sends Command+D. Holding A for 450 ms sends Command+Shift+D. 450 ms is InputConfig’s usual hold window, the same window as the built-in Modifier Holds preset. It is not the 3-second Plus Steer hold. X sends Command+R (Refresh) on a short press only, with no hold. That is the macOS refresh chord: Left Command + R. Right stick up/down sends Mouse Wheel (continuous, vertical scroll, speed 6, inverted direction), which scrolls even with the composer focused. The old Page Up / Page Down keys were awkward in that case; the right stick was remapped to Mouse Wheel on 2026-12-05. `sensitivityMultiplier` stays 1. D-pad bindings are unchanged. The deadzone was 0.45. That still felt too sensitive, so on 1 December 2026 it was raised to 0.55. Raise it further if the sticks are still too lively.

The written table in [`configs/inputconfig/KEYMAP.md`](configs/inputconfig/KEYMAP.md) is authoritative where InputConfig’s layout view clips a label, and for both holds. That view shows a row’s short-press label. Plus appears as Enter (Return). A’s 450 ms hold and Plus’s 3-second hold are not a second control on that view. This folder does not include an in-app screenshot of this export. The diagram below writes the full labels, including A’s short press, A’s 450 ms hold, X’s short-press Command+R, the Plus short press, the Command+Enter hold, and the 0.55 deadzone. The diagram is drawn for this repository.

![Labeled diagram of the Joy-Con Macropad preset, held like a Switch](configs/inputconfig/joy-con-macropad-diagram.svg)

Emergency stop: hold Minus and Plus together for 3 seconds (this works even if those buttons are remapped), or choose Deactivate on the menu-bar InputConfig icon. The Plus Steer hold is the same three seconds. Hold Plus alone. Holding Minus at the same time can deactivate the preset. The A dictation hold is 450 ms, and it does not use Minus.

A fresh import assigns a new preset id. The export’s filename and `groupID` are values from the machine that exported the file, and they are not kept. Full import notes: [`configs/inputconfig/README.md`](configs/inputconfig/README.md).

A short press sends Command+D into the app that is already frontmost. Holding A for 450 ms sends Command+Shift+D. X sends Command+R (Refresh) on a short press only, with no hold. L and R send Option+Up / Option+Down. A 3-second hold of Plus sends Command+Enter. Codex treats that hold as Steer only after its in-app remap. WorkBuddy, ZCode, and Antigravity App do not. See [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps). Codex still needs [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). InputConfig always starts with no preset active.

Joy-Con notes:

- A sends its chord into whichever app is already frontmost. Bring that app forward yourself, then press A. That includes Grok Bot, Codex, WorkBuddy, and ZCode.
- Hold A for 450 ms for Codex Dictate. That window is InputConfig’s usual hold, not the 3-second Plus Steer hold.
- Karabiner does not see InputConfig Joy-Con events (live-tested 2026-12-02). The Karabiner rule still rewrites a keyboard or Touch Portal Command+Shift+D to Command+D while Grok Bot (`com.anysphere.sand`) is frontmost. It cannot rewrite a Joy-Con chord. A’s short press and 450 ms hold are the two dictate chords.
- InputConfig has no per-binding front-app condition. The same physical keys always emit the same chords. WorkBuddy, ZCode, and Antigravity App match L / R through the in-app previous / next task rows in [Official defaults and current remaps](#official-defaults). WorkBuddy still ignores that switch while focus is in the composer, a search field, or an overlay. See [Known limitations](#known-limitations).

Joy-Con right stick sends Mouse Wheel, which scrolls even with the composer focused. See [Known limitations](#known-limitations).

<a id="setup-2-in-short"></a>

### Setup 2 in short

1. Install InputConfig 1.11 from the Mac App Store (id `6777759147`): <https://apps.apple.com/us/app/inputconfig/id6777759147>.
2. Pair both controllers and confirm the device is Joy-Con (L/R). Combined pairing needs macOS 13 or later. Steps: [`configs/inputconfig/README.md`](configs/inputconfig/README.md).
3. Import [`configs/inputconfig/joy-con-macropad.json`](configs/inputconfig/joy-con-macropad.json). The review sheet’s checkbox **Remove the actions that open apps, websites, Shortcuts, Spotlight, or Launchpad, or type text** can stay on. This preset has none of those actions. A is key chords only: a short press is Command+D, and a 450 ms hold is Command+Shift+D. X is a key chord too: Command+R on a short press, with no hold. Leaving the box checked does not remove it.
4. Select **Joy-Con Macropad** and click **Activate**. InputConfig always starts with no preset active.
5. Codex: follow [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Do not replace the user’s `~/.codex/keybindings.json`. Restart ChatGPT / Codex after the edit. Do not inject keys into a live chat or an open approval just to try Steer.
6. If WorkBuddy, ZCode, or Antigravity App will be the front app, set that app’s rows in [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps). Do not edit the Joy-Con preset for them.

<a id="setup-3"></a>

## Setup 3 — iPhone only, no Free3

The same two Touch Portal pages as Setup 1, and no HanLinYue Free3.

Command+Tab is not on the pad. Switch apps with Mission Control (Control+Up on Main). Cursor left and cursor right are not on these pages. Grok Dictate and Codex Dictate send only Command+D and Command+Shift+D, into the app that is already frontmost. Joy-Con A does the same with one key: a short press is Command+D, and a 450 ms hold is Command+Shift+D. X sends Command+R (Refresh) on a short press only, with no hold. Delete is one tap per press.

Karabiner-Elements is optional and recommended, for the same reason as Setup 1. If the phone sends Codex Dictate while Grok Bot is frontmost, the rule still rewrites Command+Shift+D to Command+D.

What has to be running: the iPhone on the same Wi-Fi, the Touch Portal desktop, and the Services helper. The documented desktop installer is the same official Intel DMG as Setup 1. Do not use the Homebrew cask.

Scroll needs the window focused. See [Known limitations](#known-limitations).

<a id="setup-3-in-short"></a>

### Setup 3 in short

1. Optional, recommended: install Karabiner-Elements and import `configs/karabiner/grok-bot-dictation.json`, or merge that rule into the existing profile. Do not overwrite a whole `karabiner.json`.
2. Install Touch Portal 4.7.1 from the official Intel DMG. Do not use the Homebrew cask. Install the iPhone client from the App Store: <https://apps.apple.com/us/app/touch-portal/id1410172542>.
3. Extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed. The signature is Apple Development, so `spctl` may warn. A good start logs services start result 0.
4. Enable both apps in **Accessibility** and **Input Monitoring**, then honor **Quit & Reopen**. The paths are the same as [Setup 1](#setup-1-in-short). Leave the Services window open; minimizing is fine.
5. Restore the two pages with [`configs/touch-portal/README.md`](configs/touch-portal/README.md#restore-pages). Quit the desktop app and back up the pages folder first. Move `Input.tml` aside only if you recognize it as the obsolete page from this setup.
6. Codex: follow [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Do not replace the user’s `~/.codex/keybindings.json` with the repo copy. Restart ChatGPT / Codex after the edit. Do not inject keys into a live chat or an open approval just to try it.
7. If WorkBuddy, ZCode, or Antigravity App will be the front app, set that app’s rows in [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps). Do not reprogram the phone pages for them.
8. Leave the desktop app and the Services window running. Open the iPhone client on the same network. Do not add Free3 for this setup.

The install pitfalls match [Setup 1](#setup-1-pitfalls): a missing helper means dead keys, the phone usually needs a refresh after a page edit, and page files should be edited only after reading [`configs/touch-portal/README.md`](configs/touch-portal/README.md).

<a id="restore"></a>

## Restore

Only restore the setup you chose.

- [Setup 1](#restore-setup-1)
- [Setup 2](#restore-setup-2) does not use Touch Portal
- [Setup 3](#restore-setup-3)

<a id="restore-setup-1"></a>

### Setup 1

1. **Karabiner,** optional and recommended. Follow [`configs/karabiner/README.md`](configs/karabiner/README.md). Version 17.0.0. Do not overwrite other rules.
2. **Touch Portal pages.** [`configs/touch-portal/README.md`](configs/touch-portal/README.md#restore-pages). Quit the desktop app and back up `~/Documents/TouchPortal/pages/` first. Copy both page files in. Move `Input.tml` aside only if you recognize it as the obsolete page from this setup. Relaunch the desktop, leave the Touch Portal Services status window open, and refresh the iPhone.
3. **Helper,** if it is missing. Download the official zip, check sha256 `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`, extract it, and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed. The desktop DMG sha256 is `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`. The documented desktop installer is that official Intel DMG. Do not commit the `.app`.
4. **Permissions.** Both apps in Accessibility and Input Monitoring. Honor Quit & Reopen.
5. **Codex.** [`configs/codex/README.md`](configs/codex/README.md#install-this-remap): back up `~/.codex/keybindings.json`, set `previousThread` to `Alt+Up`, `nextThread` to `Alt+Down`, `composer.steer` to `CmdOrCtrl+Enter`, and `composer.submitInBackground` to `null`. Keep every other entry, including `null` unbindings, then restart ChatGPT / Codex. Do not inject keys into a live chat or an open approval just to try it. Do not replace the user’s file with the repo copy.
6. **WorkBuddy, ZCode, or Antigravity App,** if that app will be in front. Set the in-app rows in [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps). This repository has no config file to copy for them.
7. Do not restore `config.properties` or logs (they can contain a network interface and an IP). Do not change Free3’s three buttons. This repository does not include Free3 programming instructions.

<a id="restore-setup-2"></a>

### Setup 2

1. **Joy-Con.** Follow [`configs/inputconfig/README.md`](configs/inputconfig/README.md): pair both controllers, confirm Joy-Con (L/R) on macOS 13 or later, and import on InputConfig 1.11. A is key chords only, so the review-sheet checkbox that removes actions that open apps or type text does not remove them. There is no app path on A or X to retarget. X sends Command+R (Refresh) on a short press only, with no hold. Then Activate.
2. **Codex.** The same remap as [Setup 1](#restore-setup-1): [`configs/codex/README.md`](configs/codex/README.md#install-this-remap). Do not replace the user’s file with the repo copy. Restart ChatGPT / Codex after the edit. Do not inject keys into a live chat or an open approval just to try Steer.
3. **WorkBuddy, ZCode, or Antigravity App,** if that app will be in front. The same in-app rows as [When WorkBuddy, ZCode, or Antigravity App is in front](#front-apps). Do not edit the Joy-Con preset for them.

This setup does not use Touch Portal, the Services helper, or Free3.

<a id="restore-setup-3"></a>

### Setup 3

Use the Touch Portal pages, helper, checksums, permissions, Codex remap, and WorkBuddy / ZCode in-app rows from [Setup 1](#restore-setup-1). Karabiner is optional and recommended, for the same Grok Bot dictation rule. Skip Free3.

Do not restore `config.properties` or logs.

## What this repository contains

Configs, this README, the Chinese version ([README.zh.md](README.zh.md)), and the optional agent skill ([`skill.md`](skill.md), [`skill.zh.md`](skill.zh.md)).

It does not contain a full `Documents/TouchPortal` tree, `config.properties`, logs, the helper binary, the InputConfig container beyond the one preset JSON, any IP address, webhook, or API key.

File index: [`configs/README.md`](configs/README.md).
