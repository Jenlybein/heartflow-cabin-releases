# 饮水与健康提醒 · Hydration & Health (`plugin-health`)

Heartflow Cabin 原生健康节律插件，将每日饮水追踪与久坐起身提醒统一于同一状态机，横跨 **Dynamic Island（灵动岛）**、**Desktop Widgets（桌面组件）** 与 **Quick-Command Overlay（快捷指令面板）**。

## 核心功能 / Features

- **每日饮水追踪与撤销**：支持按默认杯量或自定义毫升数记录饮水，支持 LIFO 撤销最近一次打卡，并在达成每日目标时触发提醒。
- **久坐起身提醒**：连续久坐达到设定阈值时发送可交互通知（支持“我已起身”或“稍后提醒 10 分钟”）；锁屏或隐藏状态下自动暂停累积。
- **活跃时段与午休免打扰**：共享活跃时间窗与午休 DND 区间，非工作或午休时段绝不打扰。
- **跨日自动归档**：午夜自动归档当日饮水总量与达标情况（保留最近 30 天记录），并持久化至 `<AppData>/plugin-data/plugin-health/`。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `health.drink` | 记录一次饮水（可选 `amount_ml` 参数）/ Log water intake |
| `health.undo_drink` | 撤销最近一次饮水记录 / Undo the last drink entry |
| `health.stood_up` | 标记已起身活动并清零久坐计时 / Reset sedentary timer |
| `health.snooze_sedentary` | 推迟久坐提醒（默认 `10` 分钟）/ Snooze sedentary alert |

## 可配置项 / Settings

- `daily_goal_ml`：每日饮水目标（250–10,000 ml，默认 `2000`）
- `serving_ml`：单次默认杯量（50–2,000 ml，默认 `250`）
- `hydration_interval_minutes`：饮水提醒间隔（5–360 分钟，默认 `60`）
- `sit_minutes`：连续久坐提醒阈值（5–240 分钟，默认 `45`）
- `active_hours`：每日活跃提醒时段（默认 `09:00–22:00`）
- `lunch_dnd`：午休免打扰时段（默认 `12:00–13:30`）
