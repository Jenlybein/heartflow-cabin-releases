# 硬件性能监控 · Hardware Telemetry (`plugin-performance`)

Heartflow Cabin 系统硬件性能遥测插件，通过单一状态仓库与单一协作采样器同步驱动 **Dynamic Island（灵动岛）**、**Desktop Widgets（桌面组件）** 与 **Quick-Command Overlay（快捷指令面板）**，并在隐藏或禁用时严格保持 `0 FPS` 零唤醒。

## 核心功能 / Features

- **多维实时遥测（CPU / GPU / RAM / Disk / Network）**：低开销采集处理器总负载与分核、显存/GPU、内存、磁盘及网络吞吐速率。
- **可见性感知挂起（Visibility-Aware Suspension）**：在桌面全屏、锁屏或隐藏状态下自动进入 `WaitForSignal` 休眠，零后台轮询线程占用。
- **可选传感器探针（Opt-In Sensor Probe）**：支持按需开启共享内存传感器探针读取。
- **等宽数字仪表（Tabular Numerals）**：常驻胶囊与桌面卡片均使用等宽数字排版，数值跳变零抖动。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `performance.toggle_resident_bar` | 切换灵动岛常驻性能条 / Toggle resident telemetry bar |
| `performance.toggle_net_speed` | 切换网络速率指示 / Toggle network speed metric |
| `performance.toggle_sensor_probe` | 切换传感器探针 / Toggle opt-in sensor probe |
| `performance.force_sample` | 立即触发一次采样 / Force an immediate telemetry sample |

## C-ABI 集成与事件 / C-ABI Boundary & Events

导出符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。

支持事件（`AbiEvent`）：`performance.get_snapshot`、`performance.update_config`、`performance.force_sample`、`performance.toggle_resident_bar`、`performance.toggle_net_speed`、`performance.toggle_sensor_probe`、`command.invoke`、`visibility.changed`。
