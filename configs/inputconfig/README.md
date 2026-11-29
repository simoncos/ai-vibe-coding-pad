**中文：** [README.zh.md](README.zh.md)

# Joy-Con Macropad restore

Mapper: official **InputConfig 1.11** from the Mac App Store only (id `6777759147`).

Do not map the Joy-Con with BetterJoy, AntiMicroX, JoyKeyMapper, or Karabiner. Karabiner stays in setup 1, and only as the Grok Bot keyboard rule. It is not the Joy-Con mapper.

This folder is the frozen preset. It matches the live Joy-Con mapping on the author’s Mac as of 29 November 2026 (Asia/Shanghai). The in-app screenshot is the current layout of this preset. ZL and ZR are labeled Cursor Left and Cursor Right. Some labels are clipped by InputConfig’s layout view.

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

Hold the pair like a Switch, not sideways. The keymap, caveats, and screenshot are in [`KEYMAP.md`](KEYMAP.md). The written keymap is authoritative where the UI truncates a label. The screenshot shows the current mapping: ZL is Cursor Left and ZR is Cursor Right.

All six stick-axis bindings use deadzone 0.45. `sensitivityMultiplier` stays 1. A light touch at 0.3 could switch Spaces or scroll. D-pad bindings are hats, not axes, and they are unchanged.

L and R send Option+Up and Option+Down. ZL (button index 6, section Triggers) sends Left Arrow, Cursor Left. ZR (button index 7, section Triggers) sends Right Arrow, Cursor Right. Both triggers use key repeat, the same flag as B Delete. InputConfig also reports ZL and ZR as axes 4 and 5 (0-or-1 copies). This preset binds the buttons, not those axes. Capture, Home, and stick clicks stay unbound.

Codex matches the L and R chords only after the shared remap in [`../codex/README.md`](../codex/README.md#install-this-remap). Do not replace `~/.codex/keybindings.json` with the repo copy.

Input focus is still unsolved, and it has two layers. There is no safe automatic blur, and this preset does not add a Focus or Blur button. There is another limitation tied to this input focus: it is really the focus of the whole window UI, not only the chat composer. If the window is not focused, scroll up / scroll down does not work. Once that window is focused, Page Up / Page Down still work better when the chat composer is not focused. Leave full screen and click the middle of the title bar, away from the traffic lights: that focuses the window and does not focus the composer. Escape and Shift+Esc are unsafe or do the wrong thing. Command+I is only Grok Bot’s Focus prompt and is not on this pad. Codex `focusMainChat` is unreliable. Dictate does not need the composer focused first. The full caveat is in [`KEYMAP.md`](KEYMAP.md).

## Pair both controllers

This preset is for the fused pair, not for one Joy-Con held sideways.

1. Detach the Joy-Cons from the Switch.
2. Hold the small Sync button on the rail (between SL and SR) until the LEDs run back and forth.
3. Open System Settings → Bluetooth and click Connect on **Joy-Con (L)**. Repeat for **Joy-Con (R)**.
4. With both connected, macOS 13 or later may also show a combined **Joy-Con Pair**. That combined device is what this preset is pinned to: `controllerModel` `joycon-pair`, custom name `Joy-Con (L/R)`.
5. Bindings on the pair do not transfer to a single Joy-Con. In InputConfig, confirm the device for this preset is **Joy-Con (L/R)**, not two separate controllers. If only Joy-Con (L) and Joy-Con (R) appear as separate slots, this preset is not attached to them.

## Fresh import on InputConfig 1.11

Use Import. Do not start by copying the JSON onto `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`.

1. Install InputConfig 1.11 from the Mac App Store (id `6777759147`).
2. Import [`joy-con-macropad.json`](joy-con-macropad.json). Open the preset file, drop it on the Dock icon, or choose **Import Preset File** from the menu next to any preset.
3. The review sheet lists every action and macro. The checkbox **Remove the actions that open apps, websites, Shortcuts, Spotlight, or Launchpad, or type text** is on by default. Turn it **off** so A and X keep their Open App steps. Left on, those macros keep only Command+D and Command+Shift+D. The sharer’s activate shortcut, if the file had one, is not imported.
4. Import gives the preset a new `id` and a new on-disk name (`<new-uuid>.json`). It does not keep `876899B1-B8BD-4B66-94ED-8883326EFD52`, and it does not write `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`. A fresh import cannot overwrite a local preset that happens to share the exported id.
5. `groupID` `065AE52F-1D3C-46D4-9AFF-8409C4838971` names a folder on the source Mac. If this Mac has no folder with that id, import sets `groupID` to null and the preset shows ungrouped. Do not create a folder just to match that UUID, and do not copy `groups.json`.
6. Import leaves the preset inactive. The first start asks you to confirm what the preset does. Select **Joy-Con Macropad** and click **Activate**. InputConfig always starts with no preset active.

## If Grok Bot or ChatGPT.app is not in /Applications

The exported macros open these paths, wait 400 ms, then send the chord:

| Button | Open | Then |
| --- | --- | --- |
| A | `/Applications/Grok Bot.app` | Command+D |
| X | `/Applications/ChatGPT.app` | Command+Shift+D |

If either app lives somewhere else, change that Open App path after import. Edit it in the preset, or quit InputConfig and edit the `text` of the open-app step in the imported JSON (the step whose `systemActionKind` is `opa`). Leave the 400 ms wait and the key chord as they are. Reopen InputConfig and click Activate. If the app is still open when you edit the file, it can overwrite the change on the way out.

## Replacing a file that is already this export

Only when this Mac already has the preset and the file on disk is still `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`: quit InputConfig, replace that file with [`joy-con-macropad.json`](joy-con-macropad.json), leave the `id` inside the JSON as it is, reopen, and click Activate. A new Mac should use the import above, not this filename.

To stop the preset: choose **Deactivate** on the menu-bar InputConfig icon, or hold **Minus and Plus for 3 seconds**. The hold works even when Minus and Plus are remapped.

Do not commit the rest of the InputConfig container (version history, `groups.json`, stats, calibration) or any machine-local backup.
