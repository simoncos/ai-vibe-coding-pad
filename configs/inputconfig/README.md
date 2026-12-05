**中文：** [README.zh.md](README.zh.md)

# Joy-Con Macropad restore

Mapper: official **InputConfig 1.11** from the Mac App Store only (id `6777759147`).

Do not map the Joy-Con with BetterJoy, AntiMicroX, JoyKeyMapper, or Karabiner. Karabiner stays in setup 1, and only as the Grok Bot keyboard rule. It is not the Joy-Con mapper.

This folder is the frozen preset. It matches the live Joy-Con mapping on the author’s Mac as of 3 December 2026, about 08:11 (Asia/Shanghai). The labeled diagram is drawn for this repository. It is not an InputConfig screenshot. ZL and ZR are Cursor Left and Cursor Right. Plus’s short press is Enter (Return), and the 3-second hold is Command+Enter. A’s short press is Command+D, and holding A for 450 ms is Command+Shift+D. X sends Command+R (Refresh) on a short press only, with no hold. InputConfig’s layout view can clip a long label and shows the short-press label, so the written keymap is authoritative.

| | |
| --- | --- |
| Preset name | Joy-Con Macropad |
| Preset id in the export | `876899B1-B8BD-4B66-94ED-8883326EFD52`. A fresh import assigns a new id and does not keep this one. |
| Bindings | 20 |
| `buttonFamily` | `nintendo` |
| Device | Fused Joy-Con (L/R) pair. `controllerModel` is `joycon-pair`. Custom name is `Joy-Con (L/R)`. |
| `filename` in the export | `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`. That is the name on the Mac that exported the file. A fresh import does not write this name. |
| `groupID` in the export | `065AE52F-1D3C-46D4-9AFF-8409C4838971`. That is a folder id on the source Mac. If this Mac has no folder with that id, import clears it and the preset shows ungrouped. |
| Repo file | [`joy-con-macropad.json`](joy-con-macropad.json) |

Hold the pair like a Switch, not sideways. The keymap, caveats, and diagram are in [`KEYMAP.md`](KEYMAP.md). The written keymap is authoritative where InputConfig’s layout view clips a label, and for both holds. A is one dictation key. X sends Command+R (Refresh) on a short press only, with no hold. Plus is Enter (Return) on a short press.

All six stick-axis bindings use deadzone 0.55. `sensitivityMultiplier` stays 1. A light touch at 0.3 could switch Spaces or scroll. The live preset used 0.45, and that still felt too sensitive, so on 1 December 2026 the deadzone was raised to 0.55. Raise it further if the sticks are still too lively. D-pad bindings are hats, not axes, and they are unchanged.

L and R send Option+Up and Option+Down. ZL (button index 6, section Triggers) sends Left Arrow, Cursor Left. ZR (button index 7, section Triggers) sends Right Arrow, Cursor Right. Both triggers use key repeat, the same flag as B Delete. InputConfig also reports ZL and ZR as axes 4 and 5 (0-or-1 copies). This preset binds the buttons, not those axes. A (button index 1) sends Command+D on a short press, and that press fires on release. Holding A for 450 ms (`holdThresholdMs` 450) sends Command+Shift+D: Left Command (227), Left Shift (225), and D (7) together. 450 ms is InputConfig’s usual hold window, the same window as the built-in Modifier Holds preset. It is not the Plus hold. X (button index 3, section Buttons) sends Command+R on a short press only, with no hold: Left Command (227) and R (21) together. That is the macOS refresh chord. Plus (button index 9) sends Return on a short press, and that press fires on release. Holding Plus for 3 seconds (`holdThresholdMs` 3000) sends Command+Enter: Left Command (227) and Return (40) together. Neither hold is a macro. Official hold range is 50–5000 ms: <https://inputconfig.com/help/hold-and-double-tap>. Capture, Home, and stick clicks stay unbound. InputConfig has no per-binding condition for the frontmost app, so these chords do not change with the front app.

Grok Bot already uses Option+Up / Option+Down for previous / next session. Codex matches L, R, and the Plus hold only after the shared remap in [`../codex/README.md`](../codex/README.md#install-this-remap). That remap sets the session keys, sets `composer.steer` to `CmdOrCtrl+Enter`, and sets `composer.submitInBackground` to `null`. Do not replace `~/.codex/keybindings.json` with the repo copy. Restart ChatGPT / Codex after the edit. Do not inject keys into a live chat or an open approval just to try it. WorkBuddy and ZCode match the same chords through their own in-app settings. Those rows, and what Plus hold does in each app, are in the [root README](../../README.md#official-defaults). Do not edit this preset to special-case an app.

Right stick sends Mouse Wheel (vertical scroll), which works even when the chat composer is focused. The old Page Up / Page Down keys were awkward in that case; the right stick was remapped to Mouse Wheel on 2026-12-05. See [Known limitations](../../README.md#known-limitations) in the root README. Joy-Con notes for this preset are in [`KEYMAP.md`](KEYMAP.md).

## Pair both controllers

This preset is for the fused pair, not for one Joy-Con held sideways.

1. Detach the Joy-Cons from the Switch.
2. Hold the small Sync button on the rail (between SL and SR) until the LEDs run back and forth.
3. Open System Settings → Bluetooth and click Connect on **Joy-Con (L)**. Repeat for **Joy-Con (R)**.
4. With both connected, macOS 13 or later may also show a combined **Joy-Con Pair**. That combined device is what this preset is pinned to: `controllerModel` `joycon-pair`, custom name `Joy-Con (L/R)`.
5. Bindings on the pair do not transfer to a single Joy-Con. In InputConfig, confirm the device for this preset is **Joy-Con (L/R)**, not two separate controllers. If only Joy-Con (L) and Joy-Con (R) appear as separate slots, this preset is not attached to them.

## Charging

Charging Joy-Cons on a Nintendo Switch pairs them to that console again. Nintendo’s rule is one Joy-Con to one console at a time. Disconnect them from the Switch, then reconnect on the Mac with the Sync button (steps 2 and 3 above). A charging grip or stand on USB or AC power charges the controllers without the Switch dock, so they can stay paired to the Mac.

## Fresh import on InputConfig 1.11

Use Import. Do not start by copying the JSON onto `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`.

1. Install InputConfig 1.11 from the Mac App Store (id `6777759147`).
2. Import [`joy-con-macropad.json`](joy-con-macropad.json). Open the preset file, drop it on the Dock icon, or choose **Import Preset File** from the menu next to any preset.
3. The review sheet lists every action. The checkbox **Remove the actions that open apps, websites, Shortcuts, Spotlight, or Launchpad, or type text** is on by default. This preset has none of those actions. A is key chords only: a short press is Command+D, and a 450 ms hold is Command+Shift+D. Leaving the box checked does not remove them. X is a key chord too: Command+R on a short press, with no hold. Leaving the box checked does not remove it. The sharer’s activate shortcut, if the file had one, is not imported.
4. Import gives the preset a new `id` and a new on-disk name (`<new-uuid>.json`). It does not keep `876899B1-B8BD-4B66-94ED-8883326EFD52`, and it does not write `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`. A fresh import cannot overwrite a local preset that happens to share the exported id.
5. `groupID` `065AE52F-1D3C-46D4-9AFF-8409C4838971` names a folder on the source Mac. If this Mac has no folder with that id, import sets `groupID` to null and the preset shows ungrouped. Do not create a folder just to match that UUID, and do not copy `groups.json`.
6. Import leaves the preset inactive. The first start asks you to confirm what the preset does. Select **Joy-Con Macropad** and click **Activate**. InputConfig always starts with no preset active. There is no app path on A or X to retarget. Bring the app you want forward yourself, then use A. The chord goes to whichever app is already frontmost.

## Replacing a file that is already this export

Only when this Mac already has the preset and the file on disk is still `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`: quit InputConfig, replace that file with [`joy-con-macropad.json`](joy-con-macropad.json), leave the `id` inside the JSON as it is, reopen, and click Activate. A new Mac should use the import above, not this filename.

To stop the preset: choose **Deactivate** on the menu-bar InputConfig icon, or hold **Minus and Plus together for 3 seconds**. The hold works even when Minus and Plus are remapped. The Plus Steer hold is also 3 seconds. Hold Plus alone. Holding Minus at the same time can deactivate the preset.

Do not commit the rest of the InputConfig container (version history, `groups.json`, stats, calibration) or any machine-local backup.
