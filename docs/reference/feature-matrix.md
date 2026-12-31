---
title: Feature Matrix
description: Documentation mapping to roles, UI, APIs, and source modules.
sidebar_position: 4
---

# Feature Matrix

| Feature | Primary role | UI entry | API area | Source area |
| --- | --- | --- | --- | --- |
| Image and document attachments | Standard User | Chat composer | `/api/chat/attachments` | `core/chat_attachments.py`, `core/chat_documents.py`, `api/routes_chat_attachments.py` |
| Personal access tokens | Standard User / Admin | `/account/tokens` | `/api/access-tokens` | `api/access_token_routes.py`, `pages/account-tokens.js` |
| Provider UI extensions | User/Admin per manifest | `/ext/{provider_type}/{nav_id}` | `/api/ui/extensions*` | `api/routes_ui_extensions.py`, `pages/provider-extension.js` |
| Provider HTTP runtime & storage | User/Admin per manifest | Extension UI / API client | `/api/providers/{type}/{instance}/*` | `core/provider_http_runtime.py`, `core/provider_storage.py`, `core/provider_agent_host.py` |
| Chat | Standard User | `/` | `/api/agent`, `/api/sessions` | `app/atlasclaw/agent`, `api/routes_agent.py` |
| Embedded menu & config UI | Standard User | Embedded `surface=menu` / `surface=config` | `/api/embed/bootstrap`, Chat/Config APIs | `core/embed`, `scripts/embed` |
| Context-aware floating UI | Standard User | Embedded `surface=floating` | `/api/embed/*`, `/api/agent/run` | `core/embed`, `scripts/embed` |
| Account profile | Standard User | `/account` | `/api/users/me/*` | `api/api_routes.py`, `pages/account-settings.js` |
| Provider tokens | Standard User | `/account/tokens` | `/api/users/me/provider-settings` | `api/api_routes.py`, `db/orm/user_provider_config.py`, `pages/account-tokens.js` |
| IM Config | Standard User | `/channels` | `/api/channels/*` | `channels/`, `pages/channels.js` |
| Users | Administrator | `/admin/users` | `/api/users` | `db/orm/user.py`, `pages/admin-users.js` |
| Roles & extension permissions | Administrator | `/admin/roles` | `/api/roles` | `db/orm/role.py`, `pages/role-management.js` |
| Models & usage analytics | Administrator | `/models` | `/api/model-configs*`, `/api/model-usage` | `api/model_config_routes.py`, `api/model_usage_routes.py`, `pages/models.js` |
| Provider Management & model routing | Administrator | `/admin/providers` | `/api/provider-management/*` | `api/provider_management_routes.py`, `pages/provider-management.js` |
| Provider instances | Administrator | — (`atlasclaw.json` / API) | `/api/provider-configs` | `api/api_routes.py` |
| Agent config | Administrator | File/API | `/api/agent-configs` | `agent/agent_definition.py`, `db/orm/agent_config.py` |
| Provider integrations | User/Admin | Chat, Extensions, Account, Providers | Provider tools/HTTP/config APIs | Provider packages under `providers_root` |

Use this matrix as the review checklist when updating documentation.

## Review Checklist {#review-checklist}

When a feature changes, update the docs that match all affected surfaces:

1. User-facing workflow page.
2. Administrator workflow page.
3. Core behavior page, if the shared runtime contract changed.
4. Provider Integration page, if the change is provider-specific.
5. Reference page for route, permission, or configuration changes.
6. Chinese translation under `i18n/zh-CN`.

## Source-of-Truth Rules {#source-of-truth-rules}

| Content type | Source of truth |
| --- | --- |
| Permission defaults | Role service and auth guard code. |
| Channel required fields | Channel handler schemas and validation code. |
| Agent file parsing | Agent definition parser and agent config service. |
| Provider fields | Provider `provider.schema.json`. |
| Provider workflows | Provider `README.md`, `PROVIDER.md`, and skill files. |
| API route list | FastAPI route modules. |
