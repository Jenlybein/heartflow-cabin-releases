# 即时消息唤醒 · Messenger Wake Alerts (`plugin-messenger`)

Heartflow Cabin 原生即时通讯唤醒插件，追踪主流通讯客户端任务栏闪烁与系统通知，支持默认隐藏预览、验证码自动脱敏与一键直达会话窗口。

## 核心功能 / Features

- **多客户端闪烁追踪（Window Flash Tracking）**：按 HWND/PID 聚合未读会话，不读取聊天正文。
- **隐私默认隐藏（Default-Hidden Previews）**：支持预览遮罩与 4–8 位验证码自动脱敏，全屏游戏自动免打扰。
- **多端同步呈现（Multi-Surface Contributions）**：同步驱动灵动岛页面、桌面摘要卡片与快捷指令面板。
- **零阻塞日志与轮询（Off-UI Trace & Poller）**：诊断日志后台线程与调度器任务在停用时完整回收并 join。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `messenger.wake_latest` | 唤醒最新未读会话窗口 / Wake latest unread chat |
| `messenger.wake_hwnd` | 唤醒指定 HWND 窗口 / Wake target chat window |
| `messenger.mark_all_read` | 全部标记为已读 / Mark all read |
| `messenger.toggle_privacy` | 切换隐私预览遮罩 / Toggle privacy preview |
