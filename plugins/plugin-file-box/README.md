# 文件格子与整理 (`plugin-file-box`) / File Box & Organizer Plugin

Heartflow Cabin 的官方动态文件格子与桌面整理插件（`DynamicPluginBundle`），通过统一 C-ABI（`cabin-plugin-abi` v1）以独立原生动态库（`plugin_file_box.dll`）运行，并将多实例桌面文件盒、灵动岛文件架、浮层快速文件夹与预览优先桌面整理整合在同一插件与状态存储内。该插件通过 **插件市场 (Plugin Marketplace)** 分发，不包含在默认五插件安装包内。

Official dynamic File Box & Organizer plugin (`DynamicPluginBundle`) for Heartflow Cabin. Compiled as a single native shared library (`plugin_file_box.dll`) over `cabin-plugin-abi` v1, unifying multi-instance desktop File Boxes, the Dynamic Island File Shelf, Overlay quick folders, preview-first desktop organization, undoable batch history, and opt-in auto-organization (disabled by default). Distributed via the Plugin Marketplace (outside the five-plugin default bundle).

---

## 核心特性 / Features

- **三端统一文件暂存 / Unified Three-Surface Staging**
  - **灵动岛文件架 (`file-box.island-shelf`)**：拖拽文件即刻暂存，支持 Keep-Open 钉住开关与实时数量胶囊。
  - **桌面多实例文件盒 (`file-box.desktop-box`)**：支持托管存储与映射目录两种模式、虚拟分类堆叠（Documents / Images / Audio / Video / Archives）以及子文件夹网格弹窗。
  - **浮层快速文件夹与拖放区**：提供 Overlay 指令树与拖放目标。
- **预览优先桌面整理与撤销 / Preview-First Desktop Organization & Undo**
  - 先生成预览方案并应用安全分类器（跳过目录、隐藏/系统文件、重解析点/符号链接、云端占位符、下载中临时文件、超限文件与受保护快捷方式），再原子提交并记录 SHA-256 校验历史以支持整批撤销。
  - **自动整理默认关闭**：开启后首先采集桌面现有项目基线快照，仅处理后续新增文件；基于 `(path, generation, epoch)` 代次校验状态机（`Pending -> Settling -> Processing -> Deferred | Completed | Ignored | Missing`）避免陈旧异步结果覆盖新状态，锁定文件采用有界退避重试（`min(30s, 2s * attempt)`，超过上限后转为持久化固定间隔）。
- **统一桌面右键菜单 / Declarative `WidgetContextMenu` Actions**
  - 通过 `PluginAbiBoundary` 注册 `file-box.organizer.menu` 子菜单（预览、执行、撤销、开关自动整理、打开工作台）；插件禁用或卸载后相关菜单项自动移除。
- **宿主桥接与确定性卸载 / Host Service Bridge & Deterministic Lifecycle**
  - 目录监听通过宿主 `fs_watch` 服务复用全局单线程 `FsWatchHub`，绝不自行启动重复的目录监听线程。
  - 对外提供 `file_box` 服务（`list_boxes`、`island_shelf`、`resolve_shortcut`、`plan`、`execute`、`ingest_files`、`list_folder_stacks`）。
  - `cabin_plugin_disable` 会逆序停止自动整理协调线程、文件盒监听与 `AsyncPersistence`，并释放全部宿主订阅与 `EffectGuard`，确保 Windows `FreeLibrary` 后可立即无锁删除或替换 `.dll`。

---

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `file-box.island.toggle-pin` | 切换灵动岛文件架 Keep-Open 钉住状态 |
| `file-box.open-entry` | 以非提权方式打开文件盒条目 |
| `desktop-organizer.preview` | 生成桌面整理预览方案 / Generate organize preview plan |
| `desktop-organizer.execute` | 执行最新预览整理方案 / Execute latest organize plan |
| `desktop-organizer.undo-last` | 撤销最近一次整理批次 / Undo last organize batch |
| `desktop-organizer.toggle-auto` | 开关自动整理监听（默认关闭）/ Toggle automatic organizer |
| `desktop-organizer.open-workbench` | 打开桌面整理工作台 / Open organize workbench |

---

## C-ABI 集成与事件 / C-ABI Boundary & Events

- **导出符号 / Exported Symbols**：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- **支持事件 / Handled `AbiEvent` Kinds**：
  - `visibility.changed`：同步宿主隐藏/全屏状态，空闲或隐藏时暂停缩略图任务。
  - `command.invoke`：响应文件盒与桌面整理指令。
  - `widget.menu.invoke`：响应 `WidgetContextMenu` 声明式菜单操作。
  - `drop.received`：处理拖放至灵动岛文件架、桌面文件盒或浮层拖放区的文件/URL。
  - `fs_watch.changed`：响应宿主 `FsWatchHub` 转发的目录变更通知并唤醒自动整理扫描。
  - `service.call`：处理 `file_box` 服务请求并回传 `contributions.complete_service_call`。
  - `desktop_organizer.get_snapshot` / `desktop_organizer.update_config` / `desktop_organizer.preview` / `desktop_organizer.execute` / `desktop_organizer.undo_last` / `desktop_organizer.toggle_auto`。
