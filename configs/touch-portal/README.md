**中文：** [README.zh.md](README.zh.md)

# Touch Portal pages

Live free-tier export: two portrait 4×2 pages. This is the one extra page the free tier allows. Do not add a third page, and do not switch the grid to 2×4 (the free editor stamps “Pro Upgrade Required” on the bottom four buttons). Touch Portal Pro was not purchased, and it is not a setup here.

These pages do not include Cursor Left or Cursor Right. The Joy-Con sends those on ZL and ZR. The free tier is already using its one extra page, so another page or a larger grid would need Touch Portal Pro. Pro is not a setup in this repository, and it was not purchased.

These two pages are the iPhone half of setup 1 (Free3 + iPhone) and the whole of setup 3 (pure iPhone, no Free3).

- `(main).tml` — in-app title `Main`. This is the desktop page.
- `Edit.tml` — in-app title `Edit`.
- This repo does not store `Input.tml`. On restore, move an `Input.tml` aside only if you recognize it as the obsolete page from this setup. Leave a page you do not recognize.

Layout on both files: `KEY_COLUMNS=4`, `KEY_ROWS=2`, `MAX=false`, `kGB=true`, `BTN_MARGIN=6`, `kFM=2`, `PO=2` (portrait), `BiT=false` (opaque tiles), `BiR=true` (rounded corners; the free tier has a switch, not a radius).

Type: `TS=18`, `FF=Fredoka One`, `TP=2` (centered), `TC=-1`, `TA=5`. Two-word titles keep a newline inside `T`, stored as a JSON `\n`. Keep those newlines. One-word titles stay one line.

Actions are `KEY_PRESS_ACTION` with the integer codes Touch Portal’s official editor exports. Return is `KEY_KEYCODES` `[13]`, matching the live export on the author’s Mac. It is not Java `KeyEvent.VK_ENTER` (`10`). The page switch is `GOTO_PAGE_ACTION`. Empty cells in the 15×15 grid are `{}`, never JSON `null`.

Each page has one gray page-switch button (`#4B5563`) at the bottom-right.

## Main (Desktop) — `(main).tml`

| Row | `T` | Sends |
| --- | --- | --- |
| 1 | `Mission\nControl` | Control+Up (17, 38) |
| 1 | `App\nWindows` | Control+Down (17, 40) |
| 1 | `Space\nLeft` | Control+Left (17, 37) |
| 1 | `Space\nRight` | Control+Right (17, 39) |
| 2 | `Scroll\nUp` | Page Up (33) |
| 2 | `Scroll\nDown` | Page Down (34) |
| 2 | `Tab` | Tab (9), no modifier |
| 2 | `Edit` | `GOTO_PAGE_ACTION`, `KEY_PAGE_NAME` `/Edit.tml`. Gray |

Scroll Up and Scroll Down need the window focused, and they work better when the chat composer is not focused. See [Known limitations](../../README.md#known-limitations) in the root README.

## Edit — `Edit.tml`

| Row | `T` | Sends |
| --- | --- | --- |
| 1 | `Prev\nSession` | Option+Up (18, 38) |
| 1 | `Next\nSession` | Option+Down (18, 40) |
| 1 | `Grok\nDictate` | Command+D (157, 68). The chord only. It does not open or foreground Grok Bot |
| 1 | `Codex\nDictate` | Command+Shift+D (157, 16, 68). The chord only. It does not open or foreground Codex |
| 2 | `Delete` | Backspace (8). One tap per press. Touch Portal is not set up for key repeat |
| 2 | `Escape` | Escape (27) |
| 2 | `Enter` | Return (13) |
| 2 | `Main` | `GOTO_PAGE_ACTION`, `KEY_PAGE_NAME` `/(main).tml`. Gray |

While Grok Bot (`com.anysphere.sand`) is frontmost, the unchanged Karabiner rule rewrites Command+Shift+D to Command+D, so Codex Dictate becomes Grok’s Command+D in that case. The phone never sends Command+Tab. In setup 1 that shortcut stays on HanLinYue Free3. In setup 3, switch apps with Mission Control. Free3’s own Dictate and Enter overlap the Edit page in setup 1; that redundancy is fine.

Prev Session and Next Session send Option+Up and Option+Down into the front app. The button titles stay Grok Dictate and Codex Dictate. Those buttons send chords. They do not open an app. Grok Bot already matches Option+Up / Option+Down and Command+D. Codex, WorkBuddy, and ZCode follow the in-app rows in the [root README](../../README.md#in-app-settings). The phone’s Enter stays Return. Joy-Con Plus hold is the control that sends Command+Enter.

## Before you edit a page

The root README lists button names and the shortcuts they send. These files are the export. Read this section before changing them.

- Use `KEY_PRESS_ACTION` and the integer codes the official Touch Portal editor exports. Codes in these pages: Control=17, Option=18, Command=157, Shift=16, Up=38, Down=40, Left=37, Right=39, Tab=9, Page Up=33, Page Down=34, D=68, Backspace=8, Escape=27, Return=13. Return is `KEY_KEYCODES` `[13]`, not Java `KeyEvent.VK_ENTER` (`10`). `KEY_PRESS_ACTION_V2` with RawKeyInfo strings was tried and did not fire.
- Empty cells in the 15×15 `BUTTONS` array must be `{}`, not JSON `null`. `null` makes the page fail to load.
- `BiT=true` means a transparent background. Colors in the file are not painted. These pages, and the official sample pages, use `BiT=false`.
- Shape comes from `MAX` and `kGB`, not from margin alone. `MAX=true` on a portrait 4×2 stretches each cell into a tall bar. `MAX=false` with `kGB=false` pins the rows to the top and bottom with a large gap. `MAX=false` with `kGB=true` groups square buttons in the middle. `BTN_MARGIN=6` and `kFM=2` leave a visible gap. Free-tier corners are only the `BiR` switch.
- Do not switch the grid to 2×4. The free editor stamps “Pro Upgrade Required” on the bottom four buttons. Do not add a third page.
- Two-word titles keep a newline inside `T` (a JSON `\n` in the export). Keep that newline.

<a id="restore-pages"></a>

## Restore

Setups 1 and 3 both use this procedure.

1. Quit the Touch Portal desktop app.
2. Back up `~/Documents/TouchPortal/pages/` first (copy the folder aside).
3. Copy both `(main).tml` and `Edit.tml` into that folder. The filenames must stay `(main).tml` and `Edit.tml`.
4. If you recognize an `Input.tml` in that folder as the obsolete page from this setup, move it out of `pages/`. If you do not recognize it, leave it. Do not put `Input.tml` back into this repo.
5. Reopen the **Touch Portal** desktop app so it loads the pages.
6. Leave the **Touch Portal Services** status window open (minimizing is fine).
7. Refresh or reconnect on the iPhone. “Device Not Connected” after a desktop relaunch is normal until the phone connects again.

## Helper (do not put the .app in the repo)

The 4.7.1 Intel desktop installer does **not** include the key helper. Extract the official zip and move `Touch Portal Services BG.app` into `~/Documents/TouchPortal/exec/`, creating that folder if needed:

- App: Touch Portal 4.7.1 (Intel DMG)
- Helper: Touch Portal Services BG 1.1.0 at `~/Documents/TouchPortal/exec/Touch Portal Services BG.app`
- iPhone client: <https://apps.apple.com/us/app/touch-portal/id1410172542>
- Official DMG: <https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
  - sha256: `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`
- Official helper zip: <https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>
  - sha256: `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`

After you extract the zip, move `Touch Portal Services BG.app` into that `exec` folder. The signature is Apple Development, so `spctl` may reject it. It is still the app from the official zip. A good start logs services start result 0.

Do not install the desktop app with the Homebrew cask `touch-portal`. That download can stall. Use the official Intel DMG.
