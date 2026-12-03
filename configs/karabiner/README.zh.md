**English:** [README.md](README.md)

# Karabiner-Elements

- 应用版本：Karabiner-Elements 17.0.0
- 范围：仅当 Grok Bot（bundle id `com.anysphere.sand`）在前台时生效
- 映射：Command+Shift+D → Command+D。Grok Bot 官方的 “Dictate into the composer” 是 Command+D，而且应用内不能改。这条规则是为了让键盘上的 Command+Shift+D 和 Codex 的习惯一致。

这条规则没有改。它覆盖键盘上的 Command+Shift+D，以及 Touch Portal Edit 页的 Codex Dictate 按钮，而且只在 Grok Bot 前台时生效。它不是 Joy-Con 的映射程序。Karabiner 看不到 InputConfig 的 Joy-Con 事件。这是 2026-12-02 实测的。Joy-Con 发出的 Command+Shift+D 仍是 Command+Shift+D。所以 Joy-Con 的 A 用短按发 Command+D，用 450 ms 长按发 Command+Shift+D。不要为了 Joy-Con 事件去改这条规则，也不要把 Joy-Con 的和弦写成会经过 Karabiner。

WorkBuddy 或 ZCode 在前台时，这条规则不生效，所以键盘或 Touch Portal 的 Command+Shift+D 仍是 Command+Shift+D。这两个应用靠自己的应用内设置跟上手柄，见[根目录 README](../../README.zh.md#front-apps)。

规则文件本身没有改动。

## 还原

1. 打开 Karabiner-Elements → Complex Modifications。
2. 把 `grok-bot-dictation.json` 作为 complex modifications 资源导入（放到 `~/.config/karabiner/assets/complex_modifications/`，然后在界面里 Enable 该 rule）。
3. 或者把 `grok-bot-dictation-rule-from-profile.json` 这条 rule **合并**进现有 profile 的 `complex_modifications.rules`。该文件是从 Default profile 抽出的。不要整文件覆盖，以免丢掉其它规则。
