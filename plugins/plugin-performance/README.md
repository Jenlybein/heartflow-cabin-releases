# 系统性能监控 · System Performance (`plugin-performance`)

Heartflow Cabin 系统性能监控插件，实时采集 CPU（总占用、逐核负载、实时频率、内核/用户态）、显卡（引擎占用、专用/共享显存、显卡功耗）、内存（程序/内核/缓存/空闲构成）、磁盘（读写速率、活动时间、本地分区）、网络（上下行速率、链路速率与累计流量）及 Top 进程排行，支持灵动岛总览页、五大硬件详情页以及 6 种可自由切换的胶囊常驻样式。

## 核心功能 / Features

- **总览 + 五大详情页**：点击 CPU、显卡、内存、磁盘、网络卡片即可进入对应详情页，顶部 5 页签支持实时迷你折线与一键切换。
- **6 种胶囊常驻样式**：在「插件控制台 → 已启用插件 → 系统性能监控」自由切换「三联环 / 自由搭配 / 核心点阵 / CPU 脉冲 / 上下行 / 综合监测」；最终是否显示与优先级由「灵动岛 → 卡片编排」统一控制。
- **低开销原生采集**：基于 Windows 原生系统接口与 RAII 资源封装，隐藏或禁用时自动停止重绘与释放采样线程。
- **等宽数字排版**：所有百分比、频率、吞吐速率与容量均采用等宽数字，刷新零抖动。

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
