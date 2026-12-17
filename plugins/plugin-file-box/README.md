# 文件暂存盒 (`plugin-file-box`) / File Box & Shelf Plugin

Heartflow Cabin 的官方动态文件暂存盒插件（`DynamicPluginBundle`），通过统一 C-ABI（`cabin-plugin-abi` v1）以独立原生动态库（`plugin_file_box.dll`）运行，并在 **灵动岛 (Dynamic Island)**、**桌面组件 (Desktop Widgets)** 与 **快捷指令浮层 (Quick-Command Overlay)** 之间共享同一套文件盒状态。

Official dynamic File Box & Shelf plugin (`DynamicPluginBundle`) for Heartflow Cabin. Compiled as an independent native shared library (`plugin_file_box.dll`) over `cabin-plugin-abi` v1, sharing one canonical store across **Dynamic Island**, **Desktop Widgets**, and **Quick-Command Overlay**.

---

## 核心特性 / Features

- **三端统一文件暂存 / Unified Three-Surface Staging**
  - **灵动岛文件架 (`file-box.island-shelf`)**：拖拽文件即刻暂存，支持 Keep-Open 钉住开关与实时数量胶囊。
  - **桌面多实例文件盒 (`file-box.desktop-box`)**：支持托管存储与映射目录两种模式、虚拟分类堆叠（Documents / Images / Audio / Video / Archives）以及子文件夹网格弹窗。
  - **浮层快速文件夹与拖放区**：提供 Overlay 指令树与拖放目标。
- **宿主桥接与零冗余线程 / Host Service Bridge & Zero Duplicate Threads**
  - 目录监听通过宿主 `fs_watch` 服务复用全局单线程 `FsWatchHub`，绝不自行启动重复的目录监听线程。
  - 对外提供 `file_box` 服务（`list_boxes`、`island_shelf`、`resolve_shortcut`），供其他动态插件通过 `host_service_call_json` 调用。
- **确定性卸载 / Deterministic Lifecycle**
  - `cabin_plugin_disable` 会停止并等待所有内部工作线程及 `AsyncPersistence` 退出，并释放全部宿主订阅与 `EffectGuard`，确保 Windows `FreeLibrary` 后可立即无锁删除或替换 `.dll`。

---

## C-ABI 集成与事件 / C-ABI Boundary & Events

- **导出符号 / Exported Symbols**：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- **支持事件 / Handled `AbiEvent` Kinds**：
  - `visibility.changed`：同步宿主隐藏/全屏状态，空闲或隐藏时暂停缩略图任务。
  - `command.invoke`：响应 `file-box.island.toggle-pin` 与 `file-box.open-entry`。
  - `drop.received`：处理拖放至灵动岛文件架、桌面文件盒或浮层拖放区的文件/URL。
  - `fs_watch.changed`：响应宿主 `FsWatchHub` 转发的目录变更通知。
  - `service.call`：处理 `file_box` 服务请求并回传 `contributions.complete_service_call`。
