**中文：** [README.zh.md](README.zh.md)

# Exported configs

This directory holds configs that can be restored. It does not hold secrets, IP addresses, logs, or application binaries.

| Path | What it is |
| --- | --- |
| [`inputconfig/joy-con-macropad.json`](inputconfig/joy-con-macropad.json) | Frozen InputConfig 1.11 preset, Joy-Con Macropad, 20 bindings, pinned to the fused Joy-Con (L/R) pair. Matches the live mapping as of 3 December 2026, about 08:11: stick-axis deadzone 0.55, ZL/ZR cursor keys, A short-press Command+D and a 450 ms Command+Shift+D hold, X short-press Command+R with no hold, Plus short-press Return and a 3-second Command+Enter hold. |
| [`inputconfig/joy-con-macropad-diagram.svg`](inputconfig/joy-con-macropad-diagram.svg) | Diagram drawn for this repository. It writes A’s short press and 450 ms hold, X’s short-press Command+R, the Plus short press and 3-second Steer hold, and the 0.55 deadzone. The written keymap is authoritative: [`inputconfig/KEYMAP.md`](inputconfig/KEYMAP.md). |
| [`karabiner/grok-bot-dictation.json`](karabiner/grok-bot-dictation.json) | Karabiner-Elements complex-modification import. While Grok Bot (`com.anysphere.sand`) is frontmost, Command+Shift+D becomes Command+D (official Dictate). Not a Joy-Con mapper. |
| [`karabiner/grok-bot-dictation-rule-from-profile.json`](karabiner/grok-bot-dictation-rule-from-profile.json) | The same rule, extracted from the Default profile in `~/.config/karabiner/karabiner.json`. This is not a full Karabiner config. Do not use it to overwrite `karabiner.json`. |
| [`touch-portal/(main).tml`](touch-portal/(main).tml) | Touch Portal page 1, in-app title Main (the desktop page). 4×2, portrait. Keep the newlines inside `T`. |
| [`touch-portal/Edit.tml`](touch-portal/Edit.tml) | Touch Portal page 2, in-app title Edit. Gray Main button returns to `(main).tml`. |
| [`codex/keybindings.json`](codex/keybindings.json) | Example of the command ids this repository changes, including `composer.steer` and the `composer.submitInBackground` unbinding. Do not overwrite the user’s `~/.codex/keybindings.json` with this file. See [`codex/README.md`](codex/README.md#install-this-remap). |

Do not commit or restore `~/Documents/TouchPortal/config.properties` (it can contain a network interface and an IP), `log.txt`, or the `Touch Portal Services BG.app` binary. `.gitignore` lists `log.txt` because `*.log` does not match that name. Helper install notes are in the root README and in `skill.md`.

The three setups and the official-defaults inventory are in the [root README](../README.md#official-defaults). WorkBuddy and ZCode have no file in this folder. Their settings are in-app: [When WorkBuddy or ZCode is in front](../README.md#front-apps). Move `Input.tml` aside only if you recognize it as this setup’s obsolete page.
