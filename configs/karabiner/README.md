**中文：** [README.zh.md](README.zh.md)

# Karabiner-Elements

- App version: Karabiner-Elements 17.0.0
- Scope: only while Grok Bot (bundle id `com.anysphere.sand`) is frontmost
- Mapping: Command+Shift+D → Command+D. Grok Bot’s official “Dictate into the composer” shortcut is Command+D and cannot be changed in the app. This rule lets a Command+Shift+D keypress on the keyboard follow the same habit as Codex.

This rule is unchanged. It covers a keyboard Command+Shift+D, and the Touch Portal Edit page’s Codex Dictate button, only while Grok Bot is frontmost. It is not a Joy-Con mapper. InputConfig’s synthetic key events may not be seen by Karabiner, so Joy-Con A sends Command+D directly and Joy-Con X sends Command+Shift+D directly. Do not edit this rule to chase that.

The rule file is unchanged.

## Restore

1. Open Karabiner-Elements → Complex Modifications.
2. Import `grok-bot-dictation.json` as a complex modification (place it in `~/.config/karabiner/assets/complex_modifications/`, then Enable the rule in the UI).
3. Or merge the rule in `grok-bot-dictation-rule-from-profile.json` into the existing profile’s `complex_modifications.rules`. That file was extracted from the Default profile. Do not replace the whole `karabiner.json`, or other rules will be lost.
