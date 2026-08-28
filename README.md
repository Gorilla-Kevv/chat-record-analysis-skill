# chat-record-analysis

一个用于分析和查询微信聊天记录的 skill，配合 [CipherTalk](https://github.com/ILoveBingLu/CipherTalk) 与 [ChatLab](https://github.com/ChatLab/ChatLab) 使用。

## 这是什么

它记录了用两个 MCP 分析聊天记录的工作流：

- **ciphertalk MCP**：实时解密读取本机微信（会话、消息、朋友圈、语音、记忆/人设）。
- **chatlab MCP**：对已导入 ChatLab 的数据做统计、趋势、跨会话对比、SQL 分析。

skill 的核心价值在于分清「什么时候用哪个 MCP」以及「导出 → 导入 → 分析」的链路。

## 前置条件

- 已安装 CipherTalk（微信读取）并配置好 `ciphertalk` MCP。
- 已安装 ChatLab（分析）并配置好 `chatlab-mcp` MCP。

## 安装

**方式一：直接放源码**

把 `chat-record-analysis/` 目录放到 opencode 项目的 skills 目录：

```
.opencode/skills/chat-record-analysis/SKILL.md
```

**方式二：安装打包文件**

安装仓库里的 `chat-record-analysis.skill` 文件。

## 用法

在对话里直接说，例如：

- 「总结一下我和 X 最近聊了什么」
- 「对比两个群的活跃时间分布」
- 「群里谁最活跃」
- 「谁没回我消息」

## 说明

- 日常查询分析不需要打开 CipherTalk / ChatLab 桌面端，两个 MCP 都是独立进程直接读本地数据。
- 只有「同步/导入」这一步需要 ChatLab 提供本地 API 或使用 `clb import` CLI。
