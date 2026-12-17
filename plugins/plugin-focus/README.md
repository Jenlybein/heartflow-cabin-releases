# 番茄专注计时器 · Pomodoro Focus (`plugin-focus`)

Heartflow Cabin 原生番茄工作法专注与休息计时插件，以单状态核心同步驱动 **Dynamic Island（灵动岛）**、**Desktop Widgets（桌面组件）** 与 **Quick-Command Overlay（快捷指令面板）**。

## 核心功能 / Features

- **等宽数字倒计时（Tabular Numerals）**：固定步进 `MM:SS` 倒计时排版，每秒跳变零水平抖动。
- **灵动岛常驻胶囊（Resident Chip）**：在折叠胶囊中实时显示计时图标、倒计时与进度条，暂停或空闲时严格保持 `0 FPS` 零唤醒。
- **完整番茄周期**：支持专注（Focus）、短休息（Rest）、长休息（Long Rest）与自动开启休息模式，并在阶段完成时广播 `focus.finished` 事件与系统通知。
- **多实例桌面组件**：支持在桌面放置多个独立的 `focus-widget` 卡片实例。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `focus.toggle` | 开始或暂停当前计时 / Start or pause countdown |
| `focus.start` | 立即开启专注时段 / Start a focus session |
| `focus.start_rest` | 开启休息倒计时（支持 `duration_minutes` 参数）/ Start a rest session |
| `focus.pause` | 暂停计时并冻结剩余时间 / Pause timer |
| `focus.reset` | 重置计时器至初始状态 / Reset timer |
| `focus.skip` | 跳过当前阶段并进入下一阶段 / Skip current phase |

## 可配置项 / Settings

- `focus_minutes`：单次专注时长（1–180 分钟，默认 `25`）
- `rest_minutes`：短休息时长（1–60 分钟，默认 `5`）
- `long_rest_minutes`：长休息时长（1–90 分钟，默认 `15`）
- `cycles_before_long_rest`：触发长休息前的专注轮数（1–12 轮，默认 `4`）
- `auto_start_rest`：专注结束后是否自动开始休息（默认 `false`）
