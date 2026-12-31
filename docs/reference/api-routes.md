---
title: API Routes
description: High-level API route map for AtlasClaw Core.
sidebar_position: 2
---

# API Routes

## Runtime APIs {#runtime-apis}

- `/api/health` (includes `model_ready` and `active_model_count`)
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

`POST /api/agent/runs/{run_id}/abort` first verifies that the authenticated
user owns the run, requests cooperative cancellation, and returns the run's
actual status. If the run was already terminal, the response preserves that
status rather than always returning `aborted`.

The run stream uses terminal phases including `end`, `aborted`, `error`, and
`timeout`. Clients should preserve already received response content and
reconcile the terminal phase with `/api/agent/runs/{run_id}` when an abort
outcome is uncertain.

## Embed APIs {#embed-apis}

- `/api/embed/bootstrap`
- `/api/embed/context/resolve`

Bootstrap validates the `menu` or `floating` surface against the configured
default embedded Provider. Context resolution accepts a floating surface ID,
page generation, and normalized host path, then returns `resolved`,
`unsupported`, or `unavailable`. See [Embedded Menu and Floating
UI](/provider-integration/embedded-menu-and-floating-ui) for the
Provider route and Context lifecycle contract.

## Auth APIs {#auth-apis}

- `/api/auth/local/login`
- `/api/auth/login`
- `/api/auth/callback`
- `/api/auth/me`
- `/api/auth/logout`

## Management APIs {#management-apis}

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

## Channel APIs {#channel-apis}

- `/api/channels`
- `/api/channels/{channel_type}/schema`
- `/api/channels/{channel_type}/connections`
- `/api/channels/{channel_type}/connections/{connection_id}`
- `/api/channels/{channel_type}/validate-config`
- `/api/channels/{channel_type}/connections/{connection_id}/verify`
- `/api/channels/{channel_type}/connections/{connection_id}/enable`
- `/api/channels/{channel_type}/connections/{connection_id}/disable`

The normal channel catalog returns only channel types allowed by the current
user's roles. `include_all=true` returns the full registered catalog only for
users who can manage role permissions or channel permissions. Channel lifecycle
routes require access to the requested `channel_type`.

## Provider Discovery APIs {#provider-discovery-apis}

- `/api/providers`
- `/api/providers/fetch-models`
- `/api/service-providers/available-instances`
- `/api/service-providers/definitions`

## Hook APIs {#hook-apis}

- `/api/hooks/{module}/events`
- `/api/hooks/{module}/pending`
- `/api/hooks/{module}/pending/{pending_id}/confirm`
- `/api/hooks/{module}/pending/{pending_id}/reject`

## Route Usage Notes {#route-usage-notes}

This page is a high-level map, not an OpenAPI replacement. Use the running
service's OpenAPI schema for request and response bodies. Management APIs are
permission-gated, and runtime APIs may still filter skills or provider tools by
role and provider instance access.

## Access Tokens, Attachments, and Extension Runtime APIs {#v1-1-api-additions}

| Route | Purpose |
| --- | --- |
| `POST /api/access-tokens` | Create a personal access token for the current active interactive user; plaintext is returned once. |
| `GET /api/access-tokens` | List owned token metadata. |
| `DELETE /api/access-tokens/{token_id}` | Revoke an owned token immediately. |
| `POST /api/chat/attachments` | Upload validated chat images (PNG/JPEG/WebP, ≤5 MiB) or documents (PDF/DOCX/TXT/MD/CSV/JSON, ≤20 MiB). |
| `GET /api/chat/attachments/{attachment_id}/content` | Read an authorized attachment. |
| `DELETE /api/chat/attachments/{attachment_id}` | Delete an eligible draft attachment. |
| `GET /api/sessions/{session_key}/input-capabilities` | Inspect the session's effective input capabilities. |
| `GET /api/agent/model-status` | Check whether at least one active model is ready for chat. |
| `POST /api/model-configs/verify` | Probe model endpoint connectivity with SSRF and stored-key guards. |
| `GET /api/model-usage` | Query immutable model call records and per-key / per-`(Key, Model)` usage totals. |
| `GET /api/ui/extensions` | Discover provider-contributed left-sidebar UI extensions authorized for the current user. |
| `GET /api/ui/extensions/{provider_type}/{nav_id}/{path}` | Serve static assets for a declared provider UI extension. |
| `/api/providers/{provider_type}/{provider_instance}/{declared_path}` | Dispatch a provider-declared HTTP operation (JSON or binary) using its declared method, RBAC, and `required_operation`. |
| `/api/providers/{provider_type}/{provider_instance}/storage/{resource}` | Capability-protected HTTP CRUD adapter (`X-AtlasClaw-Storage-Capability`) for Core-managed provider storage. |
| `POST /api/webhook/dispatch` | Dispatch a provider-qualified Markdown skill via webhook secret header (`X-AtlasClaw-SK`) or personal user access token (`Authorization: Bearer <token>`). |

Access-token management is available to all active interactive users and rejects
API-token authentication. Attachment routes enforce authenticated user and
session ownership. Provider runtime routes enforce instance RBAC, global
enablement, and manifest access policies.
