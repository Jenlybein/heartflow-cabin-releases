# 待办清单 · Todo List (`plugin-todo-notes`)

Heartflow Cabin 原生轻量待办清单插件，同步驱动 **Dynamic Island（灵动岛）**、**Desktop Widgets（桌面组件）** 与 **Quick-Command Overlay（快捷指令面板）**。

## 核心功能 / Features

- **自然语言日程解析（ZH/EN NLP Scheduling）**：支持中英文时间表达解析、重复提醒规则与截止时间管理。
- **三面联动待办管理**：在灵动岛、桌面微件与快捷指令面板之间共享同一份待办状态，空闲保持 `0 FPS`。
- **逾期一键顺延**：支持一键顺延逾期待办，快速整理当日任务优先级。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `todo-notes.quick-capture-todo` | 快速捕获一条待办任务 / Quick Capture Todo |
| `todo-notes.defer-overdue` | 顺延所有已逾期待办 / Defer All Overdue |

## C-ABI 集成与事件 / C-ABI Boundary & Events

- 导出标准 8 符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- 处理 `AbiEvent`：`command.invoke`、`todo_notes.summary`、`fs_watch.changed`、`visibility.changed`。
