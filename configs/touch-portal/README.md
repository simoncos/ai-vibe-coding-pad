**中文：** [README.zh.md](README.zh.md)

# Touch Portal pages

Live free-tier export: two portrait 4×2 pages. This is the one extra page the free tier allows. Do not add a third page, and do not switch the grid to 2×4 (the free editor stamps “Pro Upgrade Required” on the bottom four buttons). Touch Portal Pro was not purchased, and it is not a setup here.

These pages do not include Cursor Left or Cursor Right. The Joy-Con sends those on ZL and ZR. Adding the two buttons here would require paying for Touch Portal Pro, because the free tier is already using its one extra page (a third page or a larger grid). Paying for Pro is a viable path. It was not taken, and buying Pro is not a required step.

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

Input focus is still unsolved, and it has two layers. There is no safe automatic blur, and these pages do not add a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once that window is focused, scroll still works better when the chat composer is not focused. The workaround for both layers is to leave full screen and click the middle of the title bar, away from the traffic lights: that focuses the window and does not focus the composer. Escape on the Edit page, and Shift+Esc, are unsafe or do the wrong thing: Escape closes Grok Bot menus and can decline a Codex approval, and Shift+Esc is ChatGPT “Focus Input” and Codex “Clear all unread indicators”. Command+I is only Grok Bot’s Focus prompt and is not on these pages. Codex `focusMainChat` is unreliable. Dictate does not need the composer focused first.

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

While Grok Bot (`com.anysphere.sand`) is frontmost, the unchanged Karabiner rule rewrites Command+Shift+D to Command+D, so Codex Dictate becomes Grok’s Command+D in that case. The phone never sends Command+Tab. In setup 1 that chord stays on HanLinYue Free3. In setup 3, switch apps with Mission Control. Free3’s own Dictate and Enter overlap the Edit page in setup 1; that redundancy is fine.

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
- Official DMG: <https://www.touch-portal.com/downloads/releases/mac/TouchPortalMacRelease.dmg>
  - sha256: `8cb20a9068fe01682b7717cf11270fc1901b930ce6e0969497c4caa392467766`
- Official helper zip: <https://www.touch-portal.com/updates/v2/data/release/tps_mac_update.zip>
  - sha256: `d5833412a551c8e65615b86082110120214be1fa3d725fa18f5f5e1d5693527f`

After you extract the zip, move `Touch Portal Services BG.app` into that `exec` folder. The signature is Apple Development, so `spctl` may reject it. It is still the app from the official zip. A good start logs services start result 0.

Do not install the desktop app with the Homebrew cask `touch-portal`. That download can stall. Use the official Intel DMG.
