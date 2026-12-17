# 划词快捷工具条 · Selection Action Bar (`plugin-selection`)

Heartflow Cabin 原生全局划词快捷工具条插件，通过宿主共享 `InputHookHub` 感知文本选中并在光标旁浮现两段式防误触上下文工具条，同步驱动 **Dynamic Island（灵动岛）**、**Desktop Widgets（桌面组件）** 与 **Quick-Command Overlay（快捷指令面板）**。

## 核心功能 / Features

- **共享输入订阅（Shared InputHookHub）**：通过宿主 `input_hook` 服务订阅选中事件，绝不安装重复的全局低级钩子。
- **两段式防误触工具条（Two-Stage Action Bar）**：支持全局与按应用模式切换、终端黑名单与全屏游戏自动静默，静止时严格保持 `0 FPS`。
- **内置翻译、朗读与 AI 动作（Translate, TTS & AI）**：支持离线词典回退、系统 TTS 朗读，以及通过宿主 `ai_hub` 服务调用 AI 翻译、解释与总结。
- **一键收藏待办与笔记（CabinStore Capture）**：将划词文本一键保存为待办任务或双链笔记。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `selection.toggle_bar` | 启用或暂停划词工具条 / Toggle Selection Bar |
| `selection.explain_selection` | 使用 AI 解释选中文本 / Explain highlighted text |
| `selection.translate_selection` | 使用 AI 翻译选中文本 / Translate highlighted text |

## C-ABI 集成与事件 / C-ABI Boundary & Events

- 导出标准 8 符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- 处理 `AbiEvent`：`command.invoke`、`selection.toggle`、`visibility.changed`。
