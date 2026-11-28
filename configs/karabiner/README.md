# Karabiner-Elements

- 应用版本：Karabiner-Elements 17.0.0
- 规则范围：仅当 Grok Bot（bundle id `com.anysphere.sand`）在前台时生效
- 映射：Command+Shift+D → Command+D（Grok Bot 官方「Dictate into the composer」是 Command+D；这条规则是为了统一按键习惯）

## 还原

1. 打开 Karabiner-Elements → Complex Modifications。
2. 用 `grok-bot-dictation.json` 作为 complex modifications 资源导入（放到 `~/.config/karabiner/assets/complex_modifications/`，然后在界面里 Enable 该 rule）。
3. 或者把 `grok-bot-dictation-rule-from-profile.json` 这条 rule **合并**进现有 profile 的 `complex_modifications.rules`，不要整文件覆盖，以免丢掉其它规则。
