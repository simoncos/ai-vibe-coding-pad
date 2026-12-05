**English:** [README.md](README.md)

# Joy-Con 宏键盘：还原

映射程序只用 Mac App Store 上的官方 **InputConfig 1.11**（id `6777759147`）。

不要用 BetterJoy、AntiMicroX、JoyKeyMapper 或 Karabiner 来映射 Joy-Con。Karabiner 仍属于方案 1，而且只保留 Grok Bot 的键盘规则。它不是 Joy-Con 的映射程序。

这个目录是冻结的预设。它与作者 Mac 上截至 2026-12-03 约 08:11（Asia/Shanghai）的实时 Joy-Con 映射一致。示意图是为本仓库画的，不是 InputConfig 的截图。ZL 和 ZR 是 Cursor Left 和 Cursor Right。Plus 的短按是 Enter (Return)，3 秒长按是 Command+Enter。A 的短按是 Command+D，按住 A 450 ms 是 Command+Shift+D。X 短按只发 Command+R（Refresh），没有长按。InputConfig 的布局视图会截断过长的标签，并且显示短按标签，所以以书面键位为准。

| | |
| --- | --- |
| 预设名称 | Joy-Con Macropad |
| 导出文件里的预设 id | `876899B1-B8BD-4B66-94ED-8883326EFD52`。全新导入会另给一个 id，不保留这一个。 |
| 绑定数 | 20 |
| `buttonFamily` | `nintendo` |
| 设备 | 合体的 Joy-Con (L/R)。`controllerModel` 为 `joycon-pair`，自定义名称是 `Joy-Con (L/R)`。 |
| 导出文件里的 `filename` | `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`。这是导出那台 Mac 上的文件名。全新导入不会写成这个名字。 |
| 导出文件里的 `groupID` | `065AE52F-1D3C-46D4-9AFF-8409C4838971`。这是来源 Mac 上的文件夹 id。这台 Mac 没有同 id 的文件夹时，导入会清掉它，预设显示为未分组。 |
| 仓库中的文件 | [`joy-con-macropad.json`](joy-con-macropad.json) |

双手拿法与 Switch 相同，不要横过来单手握。键位、注意项和示意图见 [`KEYMAP.zh.md`](KEYMAP.zh.md)。InputConfig 布局视图把标签截断的地方，以及两处长按，以书面键位为准。A 是一个听写键。X 短按只发 Command+R（Refresh），没有长按。Plus 短按是 Enter (Return)。

六条摇杆轴绑定的死区都是 0.55。`sensitivityMultiplier` 仍是 1。死区在 0.3 时，轻触就会切换 Space 或滚动。实时预设曾经用 0.45，仍然偏灵敏，所以在 2026-12-01 把死区提到 0.55。如果摇杆还是太灵，可以再调高。方向键是 hat，不是轴，没有改。

L 和 R 发的是 Option+Up 和 Option+Down。ZL（按钮序号 6，分组 Triggers）发 Left Arrow，也就是 Cursor Left。ZR（按钮序号 7，分组 Triggers）发 Right Arrow，也就是 Cursor Right。两个扳机都打开了按键重复，和 B（Delete）同一个标志。InputConfig 也会把 ZL 和 ZR 报成轴 4 和轴 5（0 或 1 的副本）。这份预设绑的是按钮，不是那两条轴。A（按钮序号 1）短按发 Command+D，并且在松开时才发出。按住 A 450 ms（`holdThresholdMs` 为 450）发 Command+Shift+D：Left Command（227）、Left Shift（225）和 D（7）同时发出。450 ms 是 InputConfig 常用的长按窗口，和内置的 Modifier Holds 预设相同。它不是 Plus 的长按。X（按钮序号 3，分组 Buttons）短按只发 Command+R，没有长按：Left Command（227）和 R（21）同时发出。这是 macOS 的刷新和弦。Plus（按钮序号 9）短按发 Return，并且在松开时才发出。按住 Plus 3 秒（`holdThresholdMs` 为 3000）发 Command+Enter：Left Command（227）和 Return（40）同时发出。两处长按都不是宏。官方长按范围是 50–5000 ms：<https://inputconfig.com/help/hold-and-double-tap>。Capture、Home 和摇杆按下仍未绑定。InputConfig 没有按前台应用拆开的单条绑定，所以这些和弦不随前台应用改变。

Grok Bot 的上一个 / 下一个会话已经是 Option+Up / Option+Down。Codex 要按 [`../codex/README.zh.md`](../codex/README.zh.md#install-this-remap) 里那一套共用步骤改过，才会跟上 L、R 和 Plus 长按。那一套步骤会改会话键，把 `composer.steer` 设成 `CmdOrCtrl+Enter`，并把 `composer.submitInBackground` 设成 `null`。不要用仓库里的副本替换 `~/.codex/keybindings.json`。改完后要重启 ChatGPT / Codex。不要为了试一下，往正在进行的对话或一条打开的审批里注入按键。WorkBuddy 和 ZCode 靠它们自己的应用内设置来跟上同一组和弦。那些行，以及 Plus 长按在每个应用里做什么，在[根目录 README](../../README.zh.md#official-defaults)。不要为了给某个应用开特例去改这份预设。

右摇杆发送鼠标滚轮（垂直滚动），即使聊天输入框有焦点也能用。旧的 Page Up / Page Down 键在那种情况下用起来很别扭；右摇杆在 2026-12-05 重新映射为鼠标滚轮。见根目录 README 的[已知限制](../../README.zh.md#known-limitations)。这份预设的 Joy-Con 注意项在 [`KEYMAP.zh.md`](KEYMAP.zh.md)。

## 配对两只手柄

这个预设针对合体的一对，不是横握的单只 Joy-Con。

1. 把 Joy-Con 从 Switch 上拆下来。
2. 按住滑轨上的小 Sync 按钮（在 SL 和 SR 之间），直到灯来回跑。
3. 打开系统设置 → 蓝牙，在 **Joy-Con (L)** 上点连接。对 **Joy-Con (R)** 再做一次。
4. 两只都连上之后，macOS 13 或更新版本可能还会出现合体的 **Joy-Con Pair**。这个预设钉的就是那个合体设备：`controllerModel` 为 `joycon-pair`，自定义名称 `Joy-Con (L/R)`。
5. 做在合体设备上的绑定不会带到单只 Joy-Con。在 InputConfig 里确认这个预设的设备是 **Joy-Con (L/R)**，不是两只分开的手柄。如果只看到分开的 Joy-Con (L) 和 Joy-Con (R)，这个预设并没有挂在它们上面。

## 充电

把 Joy-Con 放在任天堂 Switch 上充电，会让它们重新配对该主机。任天堂的规则是一只 Joy-Con 一次只配一台主机。先在 Switch 上断开，再用 Sync 按钮在 Mac 上重新连接（上面的第 2、3 步）。用 USB 或交流电的充电握把或支架来充电，可以不经过 Switch 底座，这样它们可以保持和 Mac 的配对。

## 在 InputConfig 1.11 上全新导入

用导入。不要一上来就把 JSON 拷到 `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`。

1. 从 Mac App Store 安装 InputConfig 1.11（id `6777759147`）。
2. 导入 [`joy-con-macropad.json`](joy-con-macropad.json)。打开这个预设文件，把它拖到 Dock 图标上，或在任意预设旁边的菜单里选 **Import Preset File**。
3. 核对页会列出每一个动作。复选框 **Remove the actions that open apps, websites, Shortcuts, Spotlight, or Launchpad, or type text** 默认是勾上的。这份预设没有那些动作。A 只发按键和弦：短按是 Command+D，按住 450 ms 是 Command+Shift+D。这个框保持勾选也不会去掉它们。X 也是按键和弦：短按 Command+R，没有长按。这个框保持勾选也不会去掉它。如果文件里带有分享者自己的激活快捷键，导入不会带上它。
4. 导入会给预设一个新的 `id` 和新的磁盘文件名（`<新的 uuid>.json`）。它不保留 `876899B1-B8BD-4B66-94ED-8883326EFD52`，也不会写成 `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json`。全新导入不会盖掉一台机器上碰巧 id 相同的本地预设。
5. `groupID` `065AE52F-1D3C-46D4-9AFF-8409C4838971` 是来源 Mac 上的文件夹。这台 Mac 没有同 id 的文件夹时，导入把 `groupID` 设为 null，预设显示为未分组。不要为了凑这个 UUID 去建文件夹，也不要拷贝 `groups.json`。
6. 导入之后预设是未激活的。第一次启动时，应用会列出它要做的事并请你确认。选中 **Joy-Con Macropad**，点击 **Activate**。InputConfig 每次启动都没有激活的预设。A 和 X 上没有要改的应用路径。先自己把要用的应用调到前台，再用 A。和弦发给已经在前台的应用。

## 磁盘上已经是这份导出时

只有这台 Mac 上已经有该预设，而且磁盘文件仍是 `78AB0AF0-319A-4EEB-8BC0-3D59C5C65713.json` 时：先退出 InputConfig，用 [`joy-con-macropad.json`](joy-con-macropad.json) 替换那个文件，不要改 JSON 里面的 `id`，重新打开，再点 Activate。新的 Mac 走上面的导入，不要用这个文件名。

停用：在菜单栏 InputConfig 图标里选 **Deactivate**，或同时按住 **Minus 和 Plus 3 秒**。即使 Minus 和 Plus 已经绑成了别的键，这个长按仍然有效。Plus 的 Steer 长按也是 3 秒。只按住 Plus。同时按住 Minus 时，预设可能会被停用。

不要把 InputConfig 容器里的其它内容（版本历史、`groups.json`、统计、校准）或只属于某一台机器的备份提交进仓库。
