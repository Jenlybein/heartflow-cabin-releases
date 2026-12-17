# 蓝牙与外设电量 · Wireless & Battery (`plugin-wireless`)

Heartflow Cabin 无线外设电量监控插件，统一蓝牙（BLE / GATT / BAS / AirPods）与纯 Rust 原生 2.4G USB HID 设备协议解析，同步驱动 **Dynamic Island（灵动岛）**、**Desktop Widgets（桌面组件）** 与 **Quick-Command Overlay（快捷指令面板）**。

## 核心功能 / Features

- **多协议电量解析（BLE & USB HID）**：支持标准 BLE BAS、AirPods 近场广播以及主流无线键鼠 2.4G 接收器私有 HID 报文解析。
- **签名兼容规则热更新（Signed HID Rule Catalog）**：支持通过 Ed25519 签名验证的 `HidDeviceTable` 规则目录动态扩展设备支持。
- **连接与低电量分级提醒（Connection & Low-Battery Alerts）**：外设连接、断开、充电与低电量时按阈值发布温和系统通知。
- **单一协作扫描器（0 FPS Idle）**：隐藏或禁用时立即挂起 GATT/HID 扫描任务。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `wireless.refresh` | 立即扫描无线外设电量 / Refresh wireless peripherals |
| `wireless.toggle_ring_mode` | 切换灵动岛电量环显示策略 / Toggle resident battery ring mode |

## C-ABI 集成与事件 / C-ABI Boundary & Events

导出符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。

支持事件（`AbiEvent`）：`wireless.get_snapshot`、`wireless.update_config`、`wireless.refresh`、`wireless.toggle_ring_mode`、`command.invoke`、`visibility.changed`。
