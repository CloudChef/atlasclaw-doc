---
title: 功能矩阵
description: 文档到角色、UI、API 和源码模块的映射。
sidebar_position: 4
---

# 功能矩阵

| 功能 | 主要角色 | UI 入口 | API 区域 | 源码区域 |
| --- | --- | --- | --- | --- |
| 图片与文档附件 | 普通用户 | 聊天输入框 | `/api/chat/attachments` | `core/chat_attachments.py`, `core/chat_documents.py`, `api/routes_chat_attachments.py` |
| 个人访问令牌 | 普通用户 / 管理员 | `/account/tokens` | `/api/access-tokens` | `api/access_token_routes.py`, `pages/account-tokens.js` |
| Provider UI 扩展 | 按清单指定的用户或管理员 | `/ext/{provider_type}/{nav_id}` | `/api/ui/extensions*` | `api/routes_ui_extensions.py`, `pages/provider-extension.js` |
| Provider HTTP 运行时与核心存储 | 按清单指定的用户或管理员 | 扩展页面 / API 客户端 | `/api/providers/{type}/{instance}/*` | `core/provider_http_runtime.py`, `core/provider_storage.py`, `core/provider_agent_host.py` |
| 对话 | 普通用户 | `/` | `/api/agent`, `/api/sessions` | `app/atlasclaw/agent`, `api/routes_agent.py` |
| 内嵌菜单与配置 UI | 普通用户 | 内嵌 `surface=menu` / `surface=config` | `/api/embed/bootstrap`、Chat/Config API | `core/embed`, `scripts/embed` |
| 上下文感知悬浮 UI | 普通用户 | 内嵌 `surface=floating` | `/api/embed/*`, `/api/agent/run` | `core/embed`, `scripts/embed` |
| 账号资料 | 普通用户 | `/account` | `/api/users/me/*` | `api/api_routes.py`, `pages/account-settings.js` |
| Provider Token | 普通用户 | `/account/tokens` | `/api/users/me/provider-settings` | `api/api_routes.py`, `db/orm/user_provider_config.py`, `pages/account-tokens.js` |
| IM 配置 | 普通用户 | `/channels` | `/api/channels/*` | `channels/`, `pages/channels.js` |
| 用户 | 管理员 | `/admin/users` | `/api/users` | `db/orm/user.py`, `pages/admin-users.js` |
| 角色与扩展权限 | 管理员 | `/admin/roles` | `/api/roles` | `db/orm/role.py`, `pages/role-management.js` |
| 模型配置与真实用量 | 管理员 | `/models` | `/api/model-configs*`, `/api/model-usage` | `api/model_config_routes.py`, `api/model_usage_routes.py`, `pages/models.js` |
| Provider 管理与模型路由 | 管理员 | `/admin/providers` | `/api/provider-management/*` | `api/provider_management_routes.py`, `pages/provider-management.js` |
| Provider 实例 | 管理员 | —（`atlasclaw.json` / API） | `/api/provider-configs` | `api/api_routes.py` |
| Agent 配置 | 管理员 | 文件/API | `/api/agent-configs` | `agent/agent_definition.py`, `db/orm/agent_config.py` |
| Provider 集成 | 用户/管理员 | Chat、扩展页、Account、Providers | Provider 工具/HTTP/配置 API | `providers_root` 下的 Provider 包 |

更新文档时可把本矩阵作为 review 清单。

## Review Checklist {#review-checklist}

功能变化时，应同步检查：用户流程页、管理员流程页、Core 行为页、Provider Integration 页、Reference 页，以及 `i18n/zh-CN` 下的中文翻译。

## 权威来源规则 {#source-of-truth-rules}

| 内容类型 | 权威来源 |
| --- | --- |
| 权限默认值 | Role service 和 auth guard 代码。 |
| Channel 必填字段 | Channel handler schema 和 validation 代码。 |
| Agent 文件解析 | Agent definition parser 和 Agent config service。 |
| Provider 字段 | Provider `provider.schema.json`。 |
| Provider 工作流 | Provider `README.md`、`PROVIDER.md` 和 Skill 文件。 |
| API 路由 | FastAPI route 模块。 |
