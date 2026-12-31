---
title: Auth and RBAC
description: Authentication, shadow users, roles, and permission enforcement.
sidebar_position: 2
---

# Auth and RBAC

AtlasClaw separates authentication from workspace authorization.

## Authentication {#authentication}

Authentication resolves the current user from local login, host cookie, OIDC,
SSO, or other configured providers. The runtime receives a `UserInfo` object
with user ID, display name, tenant, roles, token, provider subject, and auth
type.

Authentication answers "who is making this request". It does not automatically
grant administrative access. After authentication, AtlasClaw resolves workspace
roles and calculates effective permissions.

## Shadow Users {#shadow-users}

External identities can be mapped to internal shadow users. This lets AtlasClaw
keep sessions, memory, and workspace settings stable even when the upstream
identity provider is external.

## Workspace Authorization {#workspace-authorization}

Workspace roles grant management permissions such as `users.view`,
`roles.edit`, `channels.module_permissions.manage_permissions`, or
`model_configs.delete`.

Runtime provider actions still inherit the authenticated user's upstream access.
AtlasClaw must not use workspace admin status to bypass provider-side RBAC.

Management permissions protect AtlasClaw configuration. Provider runtime
permissions protect which provider instances and skills a user may invoke from
AtlasClaw. Provider-native permissions protect the final upstream operation.

## Effective Permissions {#effective-permissions}

When a user has multiple active roles, permissions are merged. Boolean module
permissions use OR semantics. Runtime access entries for skills, provider
instances, and channel types use positive grants: the user has access when at
least one active role explicitly allows that runtime target.

Skill permissions are represented as per-skill entries. Provider runtime
permissions are represented as provider type plus instance name entries.
Channel runtime permissions are represented as channel type entries. This lets
roles grant access to a skill, provider instance, and IM channel independently.

## Built-In Role Rules {#built-in-role-rules}

The built-in `admin` and `user` roles are system-managed. Their metadata is
read-only. Runtime access modules for skills, providers, and channels are
catalog-backed so administrators can expose or hide operational capabilities
without changing the built-in role metadata.

## Session Security and Hardening {#session-security-and-hardening}

- **No built-in secret defaults**: Non-anonymous authentication modes require a
  non-empty JWT signing secret (`ATLASCLAW_JWT_SECRET`), and startup validates
  `ATLASCLAW_ENCRYPTION_KEY` before database initialization. Auth middleware
  initialization fails closed rather than silently disabling auth.
- **Sliding local sessions**: Active local-auth sessions renew automatically
  and synchronize credentials with same-origin provider extension iframes while
  keeping versioned static assets privately cacheable. Expired JWT cookies do
  not block fresh logins or `host_cookie` fallback.
- **Embedded `host_cookie` isolation**: Embedded requests ignore ambient
  standalone local JWT cookies and return styled inline `403` responses
  (`Cache-Control: no-store`) on document auth failure instead of `302` login
  redirects. Non-default tenant host-cookie usernames are scoped as
  `<tenant>:<subject>` (and `default:<subject>` when a default-tenant subject
  contains `:`) with SHA-256 truncation above 100 characters.
- **Self-service user access tokens**: Any active interactive user can issue
  digest-stored personal access tokens at `/account/tokens` for provider APIs,
  `/api/skills/execute`, and `/api/webhook/dispatch` (under the owner's active
  permissions; never allowed to use webhook `robot_profile`).
- **Transport and redirect guards**: Login redirect targets are restricted to
  single-leading-`/` paths without backslashes or control characters; WebSocket
  and Gateway connections require valid `auth_token` verification when an auth
  handler is configured; raw OAuth/OIDC token and userinfo response bodies are
  never written to logs.

## Request Enforcement Points {#request-enforcement-points}

| Layer | Example check |
| --- | --- |
| API route | `agent_configs.create`, `roles.edit`, `model_configs.delete`, `provider_management.configure_models` |
| UI navigation | Hide or show admin and provider extension pages based on module view and provider access permissions. |
| Skill registry | Expose only enabled skills to the agent runtime. |
| Provider registry | Expose only globally enabled provider instances allowed for the user. |
| Provider extension API | Enforce instance access plus declared `required_operation` (`runtime.operation_permissions`). |
| Channel registry | Expose only channel types allowed for the user. |
| Provider script/API | Enforce the upstream system's native RBAC. |
