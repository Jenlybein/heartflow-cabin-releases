# 邮件聚合提醒 · Mail Notifications (`plugin-mail`)

Heartflow Cabin 原生多账号邮件聚合与验证码提取插件，支持 IMAP `IDLE` 实时监控、中英文验证码自动识别与定时隐藏，以及日历 `.ics` 邀请桥接。

## 核心功能 / Features

- **多账号 IMAP 监控（Multi-IMAP Watcher）**：支持 `CancellationToken` 协作取消，停用时立即中断 `IDLE` 与 TLS 读阻塞。
- **验证码自动提取（OTP Extraction）**：自动提取邮件中的验证码并在超时后全端同步隐藏。
- **独立阅读器与日历桥接（Reader & Calendar Bridge）**：通过 `calendar.push_ics_invite` 宿主机服务桥接会议邀请。
- **多端同步呈现（Multi-Surface Contributions）**：驱动灵动岛页面、桌面收件箱卡片与快捷指令面板。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `mail.copy-latest-otp` | 复制最新验证码 / Copy latest OTP |
| `mail.open-inbox` | 打开收件箱 / Open inbox |
| `mail.sync-now` | 立即同步全部账号 / Sync mail now |
| `mail.mark-all-read` | 全部标为已读 / Mark all read |
