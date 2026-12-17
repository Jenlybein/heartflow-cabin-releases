# 待办与双链笔记 · Todo & Markdown Notes (`plugin-todo-notes`)

Heartflow Cabin 原生轻量待办清单与离线 Markdown 双链笔记库插件，同步驱动 **Dynamic Island（灵动岛）**、**Desktop Widgets（桌面组件）**、**Quick-Command Overlay（快捷指令面板）** 与 **Settings Workbench（设置工作台）**。

## 核心功能 / Features

- **自然语言日程解析（ZH/EN NLP Scheduling）**：支持中英文时间表达解析、重复提醒规则与缓动滚轮选择器。
- **离线 Markdown 双链笔记库（Bidirectional Vault）**：支持双向链接、块嵌入、公式与流程图预览，以及本地目录镜像同步。
- **独立弹出便签与富文本视图（Popout & RichView）**：支持将笔记弹出为桌面独立窗口，并在禁用时统一回收所有观察者与视图句柄，空闲保持 `0 FPS`。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `todo-notes.quick-capture-todo` | 快速捕获一条待办任务 / Quick Capture Todo |
| `todo-notes.quick-capture-note` | 快速新建一篇 Markdown 笔记 / Quick Capture Note |
| `todo-notes.defer-overdue` | 顺延所有已逾期待办 / Defer All Overdue |
| `todo-notes.sync-mirror` | 同步 Markdown 镜像目录 / Sync Markdown Mirror |
| `todo-notes.sync-markdown-vault` | 同步 Markdown 笔记库 / Sync Markdown Vault |

## C-ABI 集成与事件 / C-ABI Boundary & Events

- 导出标准 8 符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- 处理 `AbiEvent`：`command.invoke`、`todo_notes.summary`、`fs_watch.changed`、`visibility.changed`。
