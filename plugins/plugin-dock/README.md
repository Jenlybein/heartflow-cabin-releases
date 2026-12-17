# 桌面停靠栏 · Desktop Dock (`plugin-dock`)

Heartflow Cabin 可逆桌面停靠栏插件，支持四边贴靠与多显示器迁移、余弦波弹簧放大动效（`(420, 0.85)` 缩放与 `(360, 0.88)` 槽位重排）、运行态指示器、拖拽投递启动、`File Box` 文件夹栈弹出面板、等宽数字实时角标与全屏/最大化智能自动隐藏。

## 核心功能 / Features

- **四边与多显示器停靠（Multi-Edge & Multi-Monitor）**：支持底部、顶部、左侧、右侧边缘贴靠，并响应显示器拓扑变化。
- **流体弹簧放大与零帧静止（Fluid Spring Wave & 0 FPS Idle）**：遵循 `ReduceMotion` 策略，动画收敛后立即进入零唤醒静止状态。
- **文件夹栈与拖拽投递（Folder Stacks & Drop Launch）**：通过宿主 `file_box` 服务联动文件夹栈预览，并支持向应用/文件夹图标拖放文件。
- **智能自动隐藏（Smart Auto-Hide）**：全屏应用或遮挡窗口出现时自动收起，边缘热区触发平滑唤出。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `dock.set_edge` | 设置停靠栏边缘（`bottom` / `top` / `left` / `right`）/ Set dock edge |
| `dock.toggle_magnification` | 开关指针放大动效 / Toggle magnification |
| `dock.toggle_auto_hide` | 切换智能自动隐藏模式 / Toggle auto-hide mode |
| `dock.set_monitor` | 切换目标显示器 / Set target monitor |
| `dock.reveal` | 临时唤出自动隐藏的停靠栏 / Reveal auto-hidden dock |

## C-ABI 集成与事件 / C-ABI Boundary & Events

导出符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。

支持事件（`AbiEvent`）：`dock.get_snapshot`、`dock.update_config`、`dock.set_edge`、`dock.toggle_magnification`、`dock.toggle_auto_hide`、`dock.reveal`、`command.invoke`、`visibility.changed`。
