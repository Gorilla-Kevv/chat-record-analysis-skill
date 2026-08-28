---
name: chat-record-analysis
description: 分析和查询微信聊天记录的工作流。当用户想搜索、总结、分析、对比聊天记录，提到某个人的对话、群聊、聊天统计、朋友圈、语音转文字，或要在 CipherTalk 与 ChatLab 之间导出/导入/同步聊天数据时使用。即使用户没有明说"分析聊天记录"，只要涉及"我和X聊过什么""群里的活跃度""聊天统计""某句话是谁说的"等，都应使用本 skill。涵盖 ciphertalk MCP（实时微信读取）与 chatlab MCP（分析）的分工，以及导出→导入→分析的同步链路。
---

# 聊天记录分析工作流

## 两个数据源（先分清用哪个）

本环境挂了两个 MCP，工具名有重叠，但数据来源和定位不同：

| | ciphertalk | chatlab |
|---|---|---|
| 数据 | 实时解密读取本机微信 | ChatLab 已导入的持久数据 |
| 定位 | 读最新、读原始、语音、朋友圈、记忆/人设 | 统计、趋势、跨会话对比、SQL、可视化 |
| 读写 | 可导出 | 只读 |

**选择原则**：
- 快速总结、查某句话、查某人最近对话 → 直接用 **ciphertalk**（最快，不用导出）。
- 跨会话统计、时间趋势、活跃度排行、SQL 分析 → 用 **chatlab**（数据要先同步进去）。

## 快速总结（不动 ChatLab）

用 ciphertalk 直接读：
- `list_sessions` / `resolve_session` 找会话（支持名字/昵称模糊解析）。
- `get_session_context`（mode=latest）拉最近上下文。
- `get_messages` / `search_messages` 检索消息。
- 特色工具：`search_memory`（记忆/关系/事实）、`get_moments_timeline`（朋友圈）、`transcribe_voice_message`（语音转文字）。

## 深度分析（走 ChatLab）

链路：**ciphertalk 导出 → ChatLab 导入 → chatlab 分析**

1. 导出：ciphertalk `export_chat`，`format=chatlab`，`dateRange` 给 Unix 秒起止，`mediaOptions` 按需（不导媒体就全 false）。
2. 导入：用 ChatLab 任一导入方式 —— 桌面端拖入、`clb import` CLI、或 Push API（`POST /api/v1/imports/:sessionId`）。同一会话重复导入会自动去重（增量）。
3. 分析：chatlab MCP 的 32 个工具（`chatlab_list_sessions`、`chatlab_search_messages`、`chatlab_execute_sql`、`chatlab_get_time_stats`、`chatlab_activity_heatmap`、`chatlab_unanswered_messages` 等）。

## 常见任务速查

| 需求 | 做法 |
|---|---|
| 总结我和 X 最近聊了什么 | ciphertalk `resolve_session` → `get_session_context` → 总结 |
| X 在群里最常说什么 | 导出该群 → 导入 ChatLab（可按人过滤）→ chatlab 统计/关键词 |
| 对比两个群活跃度 | 都导入 → chatlab `get_time_stats` / `activity_heatmap` |
| 谁没回我消息 | chatlab `unanswered_messages` |
| 找某句话是谁说的 | ciphertalk `search_messages`（关键词） |
