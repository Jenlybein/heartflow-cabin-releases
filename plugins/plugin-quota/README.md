# AI 额度监控 · AI Quota Monitor (`plugin-quota`)

Heartflow Cabin 原生 AI 模型额度与令牌消耗监控插件，聚合多服务商配额、本地中转站解析与 Codex Live 环回状态，超限前主动温和预警。

## 核心功能 / Features

- **多服务商额度聚合（Multi-Provider Quota）**：支持多账号独立凭证与声明式 JSON 路径提取规则。
- **Codex Live 环回监听（Loopback Listener）**：基于调度器的非阻塞环回监听器，停用时立即释放端口与全部协作任务。
- **令牌用量实时统计（Live Token Accounting）**：订阅 `AiTokenUsageEvent` 汇总请求与令牌消耗。
- **多端同步呈现（Multi-Surface Contributions）**：驱动灵动岛面板、桌面 AI 额度墙与快捷指令面板。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `quota.refresh_all` | 立即刷新全部账号额度 / Refresh all quotas |
| `quota.refresh_account` | 刷新指定账号额度 / Refresh account quota |
| `quota.codex.allow_once` | 单次放行 Codex 审批 / Allow Codex once |
| `quota.codex.deny` | 拒绝 Codex 审批 / Deny Codex |
| `quota.codex.reply` | 回复 Codex 问题 / Reply to Codex |
