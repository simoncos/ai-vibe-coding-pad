**中文：** [README.zh.md](README.zh.md)

# Karabiner-Elements

- App version: Karabiner-Elements 17.0.0
- Scope: only while Grok Bot (bundle id `com.anysphere.sand`) is frontmost
- Mapping: Command+Shift+D → Command+D. Grok Bot’s official “Dictate into the composer” shortcut is Command+D and cannot be changed in the app. This rule lets a Command+Shift+D keypress on the keyboard follow the same habit as Codex.

This rule is unchanged. It covers a keyboard Command+Shift+D, and the Touch Portal Edit page’s Codex Dictate button, only while Grok Bot is frontmost. It is not a Joy-Con mapper. Karabiner does not see InputConfig Joy-Con events. That was live-tested on 2026-12-02. A Joy-Con Command+Shift+D stays Command+Shift+D. Joy-Con A therefore uses a short press for Command+D and a 450 ms hold for Command+Shift+D. Do not edit this rule to chase Joy-Con events, and do not describe Joy-Con chords as going through Karabiner.

When WorkBuddy or ZCode is the front app, this rule does not run, so a keyboard or Touch Portal Command+Shift+D stays Command+Shift+D. Those apps match the pad through their own in-app settings, in the [root README](../../README.md#front-apps).

The rule file is unchanged.

## Restore

1. Open Karabiner-Elements → Complex Modifications.
2. Import `grok-bot-dictation.json` as a complex modification (place it in `~/.config/karabiner/assets/complex_modifications/`, then Enable the rule in the UI).
3. Or merge the rule in `grok-bot-dictation-rule-from-profile.json` into the existing profile’s `complex_modifications.rules`. That file was extracted from the Default profile. Do not replace the whole `karabiner.json`, or other rules will be lost.
