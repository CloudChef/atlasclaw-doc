---
title: 模型配置
description: 配置模型服务和模型 Token。
sidebar_position: 3
---

# 模型配置

模型配置决定 AtlasClaw 运行时可使用哪些 LLM 端点。

## 管理员配置内容 {#what-administrators-configure}

- Provider 名称、模型 ID 和显示名。
- Base URL 和 API 类型。
- API Key 或 Token。
- 上下文窗口、最大 token、temperature、优先级和权重。
- 启用或禁用状态。

## 零 Token 启动与热刷新 {#tokenless-startup}

AtlasClaw 支持不预置任何 LLM API Key 启动（`model.tokens: []` 或未填充的占位符环境变量）。未配置可用模型时，`/api/health` 返回 `model_ready: false`（`active_model_count: 0`），`GET /api/agent/model-status` 返回模型就绪状态，聊天界面展示配置引导卡片（跳转 `/models?setup=first`），未配置请求返回结构化 `503 model_not_configured`。

在**模型管理**（`/models`）新增、编辑、启停或删除模型配置后，运行时 `TokenPool` 会立即热刷新（支持 `0 -> N` 与 `N -> 0` 切换），无需重启服务。API Key 加密存储于 `model_configs.api_key`（`TEXT`，迁移 `017`），接口响应始终脱敏，并通过 `credential_status`（`configured` / `unbound`）标识凭据绑定状态（支持先保存未绑定密钥的停用草稿）。

## 内置厂商预设与连通性测试 {#presets-and-verify}

创建表单内置 `OpenCode`（OpenCode Go）、`OpenRouter`、`DeepSeek`、`OpenAI`、`Anthropic`、`Google Gemini`、`Qwen`、`ZhipuAI`、`Ollama`、`vLLM` 和 `Custom` 预设；其中 `OpenCode` 与 `OpenRouter` 支持自动拉取公开模型目录。

保存前可点击**测试连接**（`POST /api/model-configs/verify`）实测端点连通性与耗时。校验接口内置 SSRF 防护、防止将已保存密钥外泄至任意修改后的地址，并能正确识别仅返回推理内容的模型响应。

## 运维说明 {#operational-notes}

安全保存 API Key。API 响应会脱敏显示密钥。轮换密钥时应通过模型配置流程完成，不要直接修改数据库记录；运行时 Agent 与 Provider 桥接会即时刷新凭据，并通过凭据指纹与视觉缓存身份绑定避免密钥轮换或模型切换后串用缓存。

启动时，AtlasClaw 会先校验并合并 `atlasclaw.json`、数据库 Model Token 和 active Model Config，再判断运行时 Token 池是否为空。不可用的凭证条目会被排除；显式配置为无需 API Key 的本地 Provider（如 `Ollama`、`vLLM`）仍可保留。配置文件模型在 UI 中显示为只读条目，ID 重复时数据库条目沿用既有覆盖优先级。

存在多个可用条目时，AtlasClaw 使用优先级和权重进行选择。配置的 primary ID 已不可用时，启动日志会告警并回退到第一个可用条目。

## 真实模型调用与 Token 用量统计 {#model-usage-analytics}

AtlasClaw 将每次真实模型调用持久化至私有、厂商无关的 `model_usage` 表（迁移 `014`），并通过 `GET /api/model-usage` 提供查询（管理员查看全局汇总，普通用户仅查看个人记录）。

在 **Token Management** 中，统计明细按 **API Key** 及 **(Key, Model)** 组合拆分展示：

- API 调用次数与独立请求数；
- 输入 Token、输出 Token、总 Token 与缓存命中读取 Token（已对流式累积用量去重）；
- 平均耗时（`average_duration_ms`）及估算/不可用调用计数。

## 推荐上线步骤 {#recommended-rollout}

1. 创建一个模型配置并设为启用。
2. 在开启 Provider Skill 前，先验证普通对话可用。
3. 主模型路径稳定后，再增加 fallback 或加权 Token。
4. 记录生产模型和测试模型的用途边界。

## 需要重点检查的字段 {#fields-to-review}

| 字段 | 作用 |
| --- | --- |
| Provider/API 类型 | 决定运行时使用哪个模型客户端和请求格式。 |
| Base URL | 必须是 AtlasClaw 后端可访问的模型网关或厂商地址。 |
| Model ID | 必须是目标 Provider 接受的模型名称。 |
| Context window | 决定会话历史和工具证据可容纳的规模。 |
| Max tokens | 控制回复长度和成本暴露。 |
| Temperature | 控制输出随机性；运维流程建议较低。 |
| Priority/weight | 多个配置启用时影响选择策略。 |

DeepSeek 使用 OpenAI-compatible client，并显式规范化 thinking mode 请求。运行时模型参数启用或禁用 thinking 时，AtlasClaw 会发送相应的 DeepSeek 请求体，并在端点返回时读取 `reasoning_content`。

## 启用图片分析

仅为支持图片输入的模型和端点启用 **图片分析**。在 Token 配置中声明 `"capabilities": {"vision": true}`；未声明时默认关闭。图片分析关闭时，包含图片的请求会在调用模型前被拒绝；故障转移候选模型也必须声明图片支持能力。

启用后，请在同一会话中验证图片提问和后续追问。编辑其他模型设置时，已保存的 API Key 会保留。
