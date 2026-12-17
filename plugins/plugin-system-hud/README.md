# 音量与亮度浮窗 · Volume & Brightness HUD (`plugin-system-hud`)

Heartflow Cabin 系统状态浮窗与控制插件，以低开销事件驱动监听系统音量、静音（带回声抑制）、电源/电量、网络状态、Caps Lock 与输入法语言，并同步驱动 **Dynamic Island（灵动岛）** 与 **Quick-Command Overlay（快捷指令面板）**。

## 核心功能 / Features

- **音量与静音回声抑制（Echo-Suppressed Audio HUD）**：调节音量或切换静音后在抑制窗口内自动过滤系统回传抖动，避免重复弹窗。
- **电源与电池预警（Power & Battery Alerts）**：响应 `PowerStateChangedEvent` 实时刷新充电与低电量状态，并发布温和分级通知。
- **网络与输入法指示（Network, Caps Lock & IME）**：实时同步在线状态、传输类型（有线/无线）与当前输入法标识。
- **零帧空闲（0 FPS Idle）**：隐藏或禁用时立即挂起观察任务，不占用轮询线程。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `system.volume_up` | 提高系统音量 / Increase volume |
| `system.volume_down` | 降低系统音量 / Decrease volume |
| `system.volume_set` | 设置指定音量百分比 / Set volume percentage |
| `system.mute_toggle` | 切换静音状态 / Toggle mute |
| `system.lock` | 锁定工作站 / Lock workstation |
| `system.power.sleep` | 系统睡眠 / Sleep |
| `system.power.sign_out` | 注销当前会话 / Sign out |
| `system.power.restart` | 重启系统 / Restart |
| `system.power.shutdown` | 关机 / Shutdown |

## C-ABI 集成与事件 / C-ABI Boundary & Events

导出符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。

支持事件（`AbiEvent`）：`system_hud.get_snapshot`、`system_hud.update_config`、`system_hud.set_volume`、`system_hud.adjust_volume`、`system_hud.toggle_mute`、`system_hud.poll`、`command.invoke`。
