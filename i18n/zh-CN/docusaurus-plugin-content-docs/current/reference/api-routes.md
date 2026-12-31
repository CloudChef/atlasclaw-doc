---
title: API 路由
description: AtlasClaw Core 高层 API 路由地图。
sidebar_position: 2
---

# API 路由

## 运行时 API {#runtime-apis}

- `/api/health`（含 `model_ready` 与 `active_model_count`）
- `/api/agent/model-status`
- `/api/agent/capabilities`
- `/api/agent/run`
- `/api/agent/runs/{run_id}`
- `/api/agent/runs/{run_id}/stream`
- `/api/agent/runs/{run_id}/abort`
- `/api/sessions`
- `/api/sessions/{session_key}`
- `/api/sessions/{session_key}/history`
- `/api/sessions/{session_key}/status`
- `/api/sessions/{session_key}/queue`
- `/api/sessions/{session_key}/compact`
- `/api/skills`
- `/api/skills/execute`
- `/api/memory/search`
- `/api/memory/write`

`POST /api/agent/runs/{run_id}/abort` 会先校验认证用户拥有该 run，再请求协作式取消，并返回 run 的实际状态。如果 run 已经结束，响应会保留该终态，不会固定返回 `aborted`。

Run stream 的终止 phase 包括 `end`、`aborted`、`error` 和 `timeout`。客户端应保留已收到的回复内容；abort 结果不确定时，使用 `/api/agent/runs/{run_id}` 对账最终状态。

## Embed API {#embed-apis}

- `/api/embed/bootstrap`
- `/api/embed/context/resolve`

Bootstrap 使用已配置的默认内嵌 Provider 分别校验独立的 `menu` 或 `floating` 界面。两支 UI 使用相同的企业系统 Cookie 认证；Context 解析只服务悬浮 UI，接收界面 ID、页面 generation 和标准化企业系统路径，并返回 `resolved`、`unsupported` 或 `unavailable`。Provider 路由和 Context 生命周期契约详见[内嵌菜单与悬浮 UI](/provider-integration/embedded-menu-and-floating-ui)。

## 认证 API {#auth-apis}

- `/api/auth/local/login`
- `/api/auth/login`
- `/api/auth/callback`
- `/api/auth/me`
- `/api/auth/logout`

## 管理 API {#management-apis}

- `/api/users`
- `/api/users/me/profile`
- `/api/users/me/avatar`
- `/api/users/me/password`
- `/api/users/me/provider-settings`
- `/api/roles`
- `/api/model-configs`
- `/api/model-configs/verify`
- `/api/model-usage`
- `/api/provider-configs`
- `/api/provider-management/providers`
- `/api/provider-management/providers/{provider_type}/{instance_name}`
- `/api/provider-management/providers/{provider_type}/{instance_name}/activation`
- `/api/provider-management/standalone-skills`
- `/api/provider-management/standalone-skills/{skill_id}/model-policy`
- `/api/provider-management/model-options`
- `/api/agent-configs`
- `/api/token-configs`
- `/api/channels`

## Channel API {#channel-apis}

- `/api/channels`
- `/api/channels/{channel_type}/schema`
- `/api/channels/{channel_type}/connections`
- `/api/channels/{channel_type}/connections/{connection_id}`
- `/api/channels/{channel_type}/validate-config`
- `/api/channels/{channel_type}/connections/{connection_id}/verify`
- `/api/channels/{channel_type}/connections/{connection_id}/enable`
- `/api/channels/{channel_type}/connections/{connection_id}/disable`

普通 Channel catalog 只返回当前用户角色允许的 Channel 类型。只有可以管理角色权限或 Channel 权限的用户，才能通过 `include_all=true` 查看完整已注册 catalog。Channel lifecycle 路由要求用户有对应 `channel_type` 的访问权。

## Provider 发现 API {#provider-discovery-apis}

- `/api/providers`
- `/api/providers/fetch-models`
- `/api/service-providers/available-instances`
- `/api/service-providers/definitions`

## Hook API {#hook-apis}

- `/api/hooks/{module}/events`
- `/api/hooks/{module}/pending`
- `/api/hooks/{module}/pending/{pending_id}/confirm`
- `/api/hooks/{module}/pending/{pending_id}/reject`

## 使用说明 {#route-usage-notes}

本页是高层路由地图，不替代 OpenAPI。请求和响应结构以运行服务的 OpenAPI schema 为准。管理 API 受权限控制，运行时 API 还会按角色和 Provider 实例访问过滤 Skill 与工具。

## 访问令牌、附件与扩展运行时 API {#v1-1-api-additions}

| 路由 | 用途 |
| --- | --- |
| `POST /api/access-tokens` | 为当前活跃交互用户创建个人访问令牌；明文仅返回一次。 |
| `GET /api/access-tokens` | 列出自己的令牌元数据。 |
| `DELETE /api/access-tokens/{token_id}` | 立即撤销自己的令牌。 |
| `POST /api/chat/attachments` | 上传经过验证的聊天图片（PNG/JPEG/WebP，≤5 MiB）或文档（PDF/DOCX/TXT/MD/CSV/JSON，≤20 MiB）。 |
| `GET /api/chat/attachments/{attachment_id}/content` | 读取有权访问的附件。 |
| `DELETE /api/chat/attachments/{attachment_id}` | 删除符合条件的草稿附件。 |
| `GET /api/sessions/{session_key}/input-capabilities` | 查询会话实际可用的输入能力。 |
| `GET /api/agent/model-status` | 查询是否存在至少一个可用于对话的活跃模型。 |
| `POST /api/model-configs/verify` | 探测模型端点连通性（内置 SSRF 与密钥防外泄保护）。 |
| `GET /api/model-usage` | 查询模型调用记录及按 Key / `(Key, Model)` 聚合的真实用量统计。 |
| `GET /api/ui/extensions` | 发现当前用户有权限访问的 Provider 左侧导航 UI 扩展。 |
| `GET /api/ui/extensions/{provider_type}/{nav_id}/{path}` | 提供已声明 Provider UI 扩展的静态资源。 |
| `/api/providers/{provider_type}/{provider_instance}/{declared_path}` | 按声明的方法、RBAC 与 `required_operation` 分发 Provider HTTP 操作（JSON 或二进制）。 |
| `/api/providers/{provider_type}/{provider_instance}/storage/{resource}` | 受能力令牌（`X-AtlasClaw-Storage-Capability`）保护的核心托管 Provider 存储 CRUD 适配端点。 |
| `POST /api/webhook/dispatch` | 通过系统 Webhook 密钥（`X-AtlasClaw-SK`）或个人用户访问令牌（`Authorization: Bearer <token>`）派发 Provider Markdown 技能。 |

访问令牌管理向所有活跃交互用户开放，且拒绝 API 令牌嵌套管理。附件路由实施用户与会话所有权检查；Provider 运行时路由实施实例 RBAC、全局启停及清单操作权限校验。
