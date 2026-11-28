**中文：** [README.zh.md](README.zh.md)

# Joy-Con Macropad restore

Mapper: official **InputConfig 1.11** from the Mac App Store only (id `6777759147`).

Do not map the Joy-Con with BetterJoy, AntiMicroX, JoyKeyMapper, or Karabiner. Karabiner stays in setup 1, and only as the Grok Bot keyboard rule. It is not the Joy-Con mapper.

This folder is the frozen preset from 28 November 2026, about 23:57 Asia/Shanghai.

| | |
| --- | --- |
| Preset name | Joy-Con Macropad |
| Preset id | `876899B1-B8BD-4B66-94ED-8883326EFD52` |
| Bindings | 18 |
| `buttonFamily` | `nintendo` |
| Device | Fused Joy-Con (L/R) pair. `controllerModel` is `joycon-pair`. Custom name is `Joy-Con (L/R)`. |
| On-disk name recorded in the export | `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json` |
| Repo file | [`joy-con-macropad.json`](joy-con-macropad.json) |

Hold the pair like a Switch, not sideways. The keymap, caveats, and screenshot are in [`KEYMAP.md`](KEYMAP.md).

## Restore

InputConfig always starts with no preset active. This export has `"isActive": false`. Restoring the file does not turn the preset on.

1. Quit InputConfig before replacing the preset file. If the app is still open, it can overwrite the file on the way out.
2. Copy [`joy-con-macropad.json`](joy-con-macropad.json) into InputConfig’s presets folder:

   `~/Library/Containers/com.inputconfig.app/Data/Library/Application Support/InputConfig/presets/`

   Settings → Advanced → Reveal Data Folder opens the parent of that folder. If this Mac already has the preset, replace `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json` (the `filename` field in the export). Leave the `id` inside the JSON as it is.
3. Reopen InputConfig.
4. Select **Joy-Con Macropad** and click **Activate**.

To stop it: choose **Deactivate** on the menu-bar InputConfig icon, or hold **Minus and Plus for 3 seconds**. The hold works even when Minus and Plus are remapped.

Do not commit the rest of the InputConfig container (version history, `groups.json`, stats, calibration) or any machine-local backup.
