# 实时天气与预警 (`plugin-weather`) / Weather Plugin

Heartflow Cabin 的官方动态天气插件（`DynamicPluginBundle`），通过统一 C-ABI（`cabin-plugin-abi` v1）以独立原生动态库（`plugin_weather.dll`）运行，并在 **灵动岛 (Dynamic Island)**、**桌面组件 (Desktop Widgets)** 与 **快捷指令浮层 (Quick-Command Overlay)** 之间共享同一份天气状态。

Official dynamic weather plugin (`DynamicPluginBundle`) for Heartflow Cabin. Compiled as an independent native shared library (`plugin_weather.dll`) over `cabin-plugin-abi` v1, sharing one canonical weather store across **Dynamic Island**, **Desktop Widgets**, and **Quick-Command Overlay**.

---

## 核心特性 / Features

- **灵动岛自绘卡片与常驻胶囊 / Self-Painted Island Card & Resident Chip**
  - **68 px 折叠胶囊**：展示当前天气图标与等宽数字温度（`tabular-nums`），遵循 `normal` 常驻层级，在媒体播放时自动让位。
  - **504 × 258 px 展开卡片（v3 `CardPaintPage`）**：支持 **7 日预报** 与 **12 小时逐时预报** 一键切换、体感温度 / 湿度 / 风速 / 日出日落四宫格、最多 5 个常用城市弹窗切换，以及深色/浅色毛玻璃皮肤实时同步（`IslandSkinChanged`）。
  - **无角标纯净卡片**：卡片界面保持纯净，仅在插件设置页保留单行数据源说明。
- **开箱即用与多源容错 / Keyless Primary & Resilient Fallbacks**
  - 默认以 **Open-Meteo** 为免密钥主数据源，并内置自定义代理 URL 与 MSN Weather 备用回退；支持通过系统凭据库（`SecretVault`）可选配置和风天气（QWeather）及月度配额保护。
  - 所有出站 HTTP 请求均通过宿主 `HostVTable::http_request_json` 路由，复用宿主统一 TLS 栈与代理配置。
- **确定性生命周期与零后台空转 / Deterministic Lifecycle & 0 FPS Idle**
  - 当表面处于全屏隐藏状态时自动暂停轮询，保持严格 `0 FPS` 静止能耗。
  - 禁用或热更新时，`cabin_plugin_disable` 会立即唤醒、停止并 `join` 后台天气轮询线程与持久化线程，确保 `FreeLibrary` 后可即时无锁卸载或替换 DLL。

---

## C-ABI 集成与事件 / C-ABI Boundary & Events

- **导出符号 / Exported Symbols**：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- **支持事件 / Handled `AbiEvent` Kinds**：
  - `IslandSkinChanged` (`{ "is_dark_glass": bool }`)：同步深/浅色毛玻璃墨水并重绘卡片与胶囊。
  - `Place`：打开/关闭 5 城市快速切换弹窗。
  - `City` (`{ "index": usize }` 或 `{ "city_id": string }`)：切换当前城市并关闭弹窗。
  - `SunCard`：点击日出/日落卡片直接跳转至 12 小时逐时视图。
  - `SevenDayTab` / `TwelveHourTab`：在 7 日与 12 小时预报视图间切换。
  - `Refresh`：触发后台线程立即刷新天气数据。
  - `CardRegion`：支持按区域索引与 `IslandRegionAction` 直接路由交互回调。
