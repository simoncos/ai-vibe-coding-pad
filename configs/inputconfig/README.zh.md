**English:** [README.md](README.md)

# Joy-Con 宏键盘：还原

映射程序只用 Mac App Store 上的官方 **InputConfig 1.11**（id `6777759147`）。

不要用 BetterJoy、AntiMicroX、JoyKeyMapper 或 Karabiner 来映射 Joy-Con。Karabiner 仍属于方案 1，而且只保留 Grok Bot 的键盘规则。它不是 Joy-Con 的映射程序。

这个目录是 2026-11-28 约 23:57（Asia/Shanghai）冻结的预设。

| | |
| --- | --- |
| 预设名称 | Joy-Con Macropad |
| 预设 id | `876899B1-B8BD-4B66-94ED-8883326EFD52` |
| 绑定数 | 18 |
| `buttonFamily` | `nintendo` |
| 设备 | 合体的 Joy-Con (L/R)。`controllerModel` 为 `joycon-pair`，自定义名称是 `Joy-Con (L/R)`。 |
| 导出文件里记录的磁盘文件名 | `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json` |
| 仓库中的文件 | [`joy-con-macropad.json`](joy-con-macropad.json) |

双手拿法与 Switch 相同，不要横过来单手握。键位、注意项和截图见 [`KEYMAP.zh.md`](KEYMAP.zh.md)。

## 还原

InputConfig 每次启动都没有激活的预设。这份导出里 `"isActive": false`。把文件拷回去不会自动打开预设。

1. 替换预设文件之前先完全退出 InputConfig。应用还开着时，退出过程可能把你拷进去的文件盖掉。
2. 把 [`joy-con-macropad.json`](joy-con-macropad.json) 拷进 InputConfig 的预设目录：

   `~/Library/Containers/com.inputconfig.app/Data/Library/Application Support/InputConfig/presets/`

   设置 → Advanced → Reveal Data Folder 会打开这个目录的上一级。如果这台 Mac 上已经有该预设，就替换 `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`（导出 JSON 里的 `filename`）。不要改 JSON 内部的 `id`。
3. 重新打开 InputConfig。
4. 选中 **Joy-Con Macropad**，点击 **Activate**。

停用：在菜单栏 InputConfig 图标里选 **Deactivate**，或按住 **Minus 和 Plus 3 秒**。即使 Minus 和 Plus 已经绑成了别的键，这个长按仍然有效。

不要把 InputConfig 容器里的其它内容（版本历史、`groups.json`、统计、校准）或只属于某一台机器的备份提交进仓库。
