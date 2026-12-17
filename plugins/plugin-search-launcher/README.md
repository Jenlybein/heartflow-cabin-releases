# 极速搜索启动器 · Quick Search & Launcher (`plugin-search-launcher`)

Heartflow Cabin 原生全局聚合搜索与启动器插件，以统一检索管线同步驱动 **Quick-Command Overlay（快捷指令面板）**、**Desktop Widgets（桌面组件）** 与 **Settings Workbench（设置工作台）**。

## 核心功能 / Features

- **本地文件毫秒检索（Everything IPC Integration）**：通过轻量本地 IPC 与文件索引后端实时检索磁盘文件，并在禁用或离线时自动清理缓存。
- **实时表达式计算（Instant Calculator）**：支持四则运算、三角函数、幂运算与单位换算，输入即得结果。
- **多源联邦搜索（Federated Search）**：聚合已安装应用、系统命令面板、网页搜索回退以及笔记/剪贴板历史条目。
- **零低级钩子快捷键（Scoped Hotkey）**：通过 `GlobalHotkeyService` 注册 `Alt+D` 快捷呼出，严格保持空闲 `0 FPS`。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `search-launcher.open` | 打开全局搜索面板（`Alt+D`）/ Open Global Search |
| `search-launcher.command-palette` | 打开命令面板（`>` 前缀）/ Open Command Palette |
| `search-launcher.rescan-apps` | 后台重新扫描已安装应用 / Rescan installed applications |

## C-ABI 集成与事件 / C-ABI Boundary & Events

- 导出标准 8 符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- 处理 `AbiEvent`：`command.invoke`、`search.query`、`visibility.changed`。
