**中文：** [README.zh.md](README.zh.md)

# Exported configs

This directory holds configs that can be restored. It does not hold secrets, IP addresses, logs, or application binaries.

| Path | What it is |
| --- | --- |
| [`inputconfig/joy-con-macropad.json`](inputconfig/joy-con-macropad.json) | Frozen InputConfig 1.11 preset, Joy-Con Macropad, 20 bindings, pinned to the fused Joy-Con (L/R) pair. Matches the live mapping as of 1 December 2026: stick-axis deadzone 0.55, ZL/ZR cursor keys, Plus short-press Return and a 3-second Command+Enter hold. |
| [`inputconfig/joy-con-macropad-layout.png`](inputconfig/joy-con-macropad-layout.png) | In-app InputConfig screenshot. ZL is Cursor Left and ZR is Cursor Right. Plus is labeled Enter (Return), the short press. The 3-second hold is not drawn on this view. Some labels are clipped. The written keymap is authoritative: [`inputconfig/KEYMAP.md`](inputconfig/KEYMAP.md). |
| [`inputconfig/joy-con-macropad-diagram.svg`](inputconfig/joy-con-macropad-diagram.svg) | Diagram with the full labels: Plus short press versus the 3-second Steer hold, the 0.55 deadzone, and the labels the screenshot clips. The written keymap is authoritative. |
| [`karabiner/grok-bot-dictation.json`](karabiner/grok-bot-dictation.json) | Karabiner-Elements complex-modification import. While Grok Bot (`com.anysphere.sand`) is frontmost, Command+Shift+D becomes Command+D (official Dictate). Not a Joy-Con mapper. |
| [`karabiner/grok-bot-dictation-rule-from-profile.json`](karabiner/grok-bot-dictation-rule-from-profile.json) | The same rule, extracted from the Default profile in `~/.config/karabiner/karabiner.json`. This is not a full Karabiner config. Do not use it to overwrite `karabiner.json`. |
| [`touch-portal/(main).tml`](touch-portal/(main).tml) | Touch Portal page 1, in-app title Main (the desktop page). 4×2, portrait. Keep the newlines inside `T`. |
| [`touch-portal/Edit.tml`](touch-portal/Edit.tml) | Touch Portal page 2, in-app title Edit. Gray Main button returns to `(main).tml`. |
| [`codex/keybindings.json`](codex/keybindings.json) | Example of the command ids this repository changes, including `composer.steer` and the `composer.submitInBackground` unbinding. Do not overwrite the user’s `~/.codex/keybindings.json` with this file. See [`codex/README.md`](codex/README.md#install-this-remap). |

Do not commit or restore `~/Documents/TouchPortal/config.properties` (it can contain a network interface and an IP), `log.txt`, or the `Touch Portal Services BG.app` binary. `.gitignore` lists `log.txt` because `*.log` does not match that name. Helper install notes are in the root README and in `skill.md`.

The three setups and the official-defaults table are in the [root README](../README.md). Move `Input.tml` aside only if you recognize it as this setup’s obsolete page.
