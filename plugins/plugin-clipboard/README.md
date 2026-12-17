# 剪贴板与局域网同步 · Clipboard & LAN Sync (`plugin-clipboard`)

Heartflow Cabin 原生多格式剪贴板历史与局域网加密同步插件，以统一存储与后台管线驱动 **Dynamic Island（灵动岛）**、**Desktop Widgets（桌面组件）**、**Quick-Paste（`Alt+V` 快捷连贴）** 与 **Quick-Command Overlay（快捷指令面板）**。

## 核心功能 / Features

- **全文检索与分组片段（FTS5 & Clip Groups）**：基于 `CabinStore` 实现毫秒级全文检索、触发词展开、顺序连贴与纯文本粘贴。
- **隐私规则与加密存储（Privacy & DPAPI）**：自动识别敏感条目并屏蔽历史记录，支持本地加密与大体积二进制外置存储。
- **局域网加密互传（Encrypted LAN Sync）**：基于 `X25519 + AES-GCM` 的点对点局域网同步，卸载时精确信号停止并 join 所有后台线程。
- **零低级钩子快捷键（Scoped Hotkey）**：通过 `GlobalHotkeyService` 注册 `Alt+V` 快捷呼出，空闲保持 `0 FPS`。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `clipboard.open_quick_paste` | 打开快捷剪贴板面板（`Alt+V`）/ Open Quick-Paste Clipboard |

## C-ABI 集成与事件 / C-ABI Boundary & Events

- 导出标准 8 符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- 处理 `AbiEvent`：`command.invoke`、`clipboard.stats`、`capture.lifecycle`、`screen_capture.pinned`、`visibility.changed`。
