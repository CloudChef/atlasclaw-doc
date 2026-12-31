---
title: Provider Extension Platform
description: Build full-featured enterprise provider apps on AtlasClaw's UI, HTTP, Agent Host, Model Bridge, Shared Cache, and Managed Storage contracts.
sidebar_position: 3
---

# Provider Extension Platform

Beyond chat-only skills, AtlasClaw Core provides a **versioned Provider
Extension Standard (v1 / Host API 1.1)** so a provider package can deliver a
complete enterprise application—navigation pages, HTTP APIs, multimodal LLM
stages, cluster-shared caching, relational storage, and role-scoped
permissions—without importing Core internals or rebuilding authentication,
RBAC, or model governance.

Extension providers such as [Ops Advisory](/provider-integration/ops-advisory/overview)
and [Document Audit](/provider-integration/audit-report/overview) are built
entirely on these provider-agnostic host contracts.

## Extension Surfaces Overview {#extension-surfaces}

| Platform Capability | Manifest / Contract | What Core Owns | What the Provider Owns |
| --- | --- | --- | --- |
| **UI Extensions** | `provider.schema.json` → `extensions.ui` | Left sidebar entries, `/ext/{provider_type}/{nav_id}` routing, auth & RBAC gating, sandboxed iframe host, asset serving | Self-contained HTML/JS/CSS under `ui/`, domain UI, i18n, relative asset loading |
| **Backend HTTP Runtime** | `runtime-api.json` + `api/` | Route registration under `/api/providers/{type}/{instance}/{path}`, auth, RBAC, `required_operation`, 256 MiB body cap, error envelope | Async Python handlers, domain validation, JSON or binary (`Response`) delivery |
| **Provider Agent Host** | `context.host.agent` | Pinned skill execution (`run_skill` / `start_run`), hidden `provider-*` sessions, replayable events, workspace artifact collection | Prompt orchestration, job tracking, artifact retention |
| **Managed Model Bridges** | `context.run_text`, `context.run_visual`, `context.run_grounded_text` | Global Provider/Skill model routing, credential refresh, vision/web-search capability checks, usage accounting | Stage prompts, structured output validation, business interpretation |
| **Cluster-Shared Cache** | `extensions.cache.namespaces` + `context.host.cache` | DB-backed `extension_cache_entries` table (migration `016`), namespace isolation, distributed refresh leases | Canonical keys, domain validity checks, TTL policy |
| **Core-Managed Storage** | `dbschema.json` + `context.host.db` | SQLAlchemy engine, table cloning, transactions, ACL enforcement, additive migrations, CLI migration ledger | Table declarations (`TABLES`), resource ACL specs, domain repositories |
| **Role-Scoped Permissions** | `runtime.operation_permissions` & `runtime.role_resource_scope` | Dynamic Role Management UI, localized toggles, resource-assignment calls, active-role enforcement | Operation IDs, labels, and role-assignment endpoints |

## 1. Activation Models: Auto-Default vs. Opt-In {#activation-models}

A provider package declares how it activates in `provider.schema.json → catalog`:

- **Standard external-system providers**: require one or more configured
  instances under `service_providers` (or Provider Instances UI) with upstream
  URLs and credentials.
- **Extension-only providers (`extension_only: true`)**: do not connect to an
  external tenant system and automatically expose an implicit `default`
  instance (for example [Ops Advisory](/provider-integration/ops-advisory/overview)).
- **Opt-in providers (`requires_config_entry: true`)**: stay disabled by
  default even if installed under `providers_root` or saved in the database.
  An administrator must explicitly declare an entry under `service_providers`
  in `atlasclaw.json` and restart AtlasClaw to load their UI, API, and skills
  (for example [Document Audit](/provider-integration/audit-report/overview)).
  Disabling an opt-in entry does not delete stored data or role grants.

## 2. UI Extensions and iframe Bridge {#ui-extensions}

Declare sidebar entries in `provider.schema.json → extensions.ui.nav`:

```json
{
  "extensions": {
    "version": 1,
    "requires": { "host": ">=1.0 <2.0" },
    "ui": {
      "assets_root": "ui",
      "nav": [
        {
          "id": "workspace",
          "title": { "en-US": "Workspace", "zh-CN": "工作台" },
          "icon_path": "assets/icon.svg",
          "entry": "index.html",
          "access": "user",
          "layout": "full",
          "order": 10
        }
      ]
    }
  }
}
```

- **Discovery and routing**: Core aggregates authorized entries at
  `GET /api/ui/extensions`, renders them in the left sidebar in `order`
  sequence, and hosts each page at `/ext/{provider_type}/{nav_id}`.
- **Asset serving**: Static files under `assets_root` are served from
  `/api/ui/extensions/{provider_type}/{nav_id}/{path}` with path-traversal and
  symlink rejection, MIME allowlisting, `X-Content-Type-Options: nosniff`,
  `Content-Security-Policy: frame-ancestors 'self'`, `no-store` for HTML, and
  private caching for versioned static assets.
- **Sandboxed same-origin iframe & bridge**: Core mounts the page in a
  same-origin sandboxed iframe (`allow-scripts allow-forms allow-same-origin
  allow-popups allow-popups-to-escape-sandbox allow-modals allow-downloads`) so
  cookie-authenticated `fetch` calls work directly while keeping top-level
  navigation blocked.
  - Parent → iframe events: `atlasclaw:init` (locale, theme, `basePath`,
    provider info, user summary), `atlasclaw:locale`, `atlasclaw:theme`.
  - Iframe → parent events: `atlasclaw:ready`, `atlasclaw:title`,
    `atlasclaw:toast`, `atlasclaw:navigate`, `atlasclaw:resize`,
    `atlasclaw:close`.
  - Active local-auth sessions renew automatically and synchronize credentials
    with same-origin extension iframes.

## 3. Backend HTTP Runtime (`runtime-api.json`) {#backend-http-runtime}

Providers ship `runtime-api.json` beside `provider.schema.json` to expose
routes under `/api/providers/{provider_type}/{instance}/{path}`:

- Supports `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`, path parameters
  (`{param}`), per-route `capability`, `access` (`user` or `admin`), and
  optional `required_operation` checked against active Core role grants.
- Supports JSON (`response: "json"`) and materialized binary/HTML responses
  (`response: "binary"`), with request bodies up to **256 MiB** (default
  32 MiB) and standardized error envelopes
  (`{ "detail": { "code": "...", "message": "..." } }`).
- Handlers receive `(request, context: ProviderHttpContext)` exposing
  `provider_config`, `path_params`, `user_id`, `tenant_id`, `is_admin`,
  `effective_role_ids`, `allowed_operations`, `host`, and Core-managed model
  bridges—never raw model API keys.

## 4. Provider Agent Host (`context.host.agent`) {#provider-agent-host}

When a provider backend needs full agent orchestration or skill execution,
`context.host.agent` provides a first-class contract:

- **Deterministic skill pinning**: `run_skill(skill_id=...)` /
  `start_run(skills=[...])` forces routing onto authorized pinned skills and
  fails immediately (`skill_unavailable`) if missing or unauthorized rather
  than silently falling back.
- **Hidden provider sessions**: `ephemeral` (default) or `persistent` sessions
  are namespaced under `provider-{provider_type}-*` and filtered out of
  `GET /api/sessions`, so background automation never clutters user chat
  history.
- **Progress, artifacts, and RBAC**: Runs execute strictly as the authenticated
  user (`context.host.user`), stream replayable `ProviderRunEvent` updates, and
  copy declared workspace downloads or collected files into
  `host.data_dir/runs/{run_id}/`.

## 5. Core-Managed Model Bridges and `provider_context` {#model-bridges}

Provider handlers invoke platform-governed models through three Core bridges—all
bound by [Provider Management](/manuals/administrator/provider-management)
policies and recorded in `model_usage`:

- **`context.run_text(...)`**: Direct text model invocation supporting optional
  canonical `skill_id`, opt-in `stream=False`, selective `reasoning_effort`,
  and optional text/thinking stream progress callbacks (without leaking raw
  streamed text to telemetry hooks).
- **`context.run_visual(...)`**: Single-image or ordered multi-image visual
  turns (`images=[{"data", "media_type", "identifier"}, ...]`) guarded by
  `capabilities.vision`, with automatic per-image identifier labeling and
  fail-closed error handling on truncated/errored responses.
- **`context.run_grounded_text(...)` (Host API 1.1)**: Live web-search-backed
  text stage. With `require_web_search=True` (default), Core verifies a
  completed vendor-native web search; with `require_web_search=False`, Core
  uses native web search when supported and falls back cleanly to standard
  ungrounded completion (`result.grounded = False`).
- **`check_model_binding`**: Lightweight binding readiness check without
  cold-starting an agent instance.
- **In-process Skill `provider_context` (Host API 1.1)**: Provider Skill
  callables (`file.py:callable`) may declare `provider_context` to receive the
  exact same `ProviderHttpContext` as HTTP routes, allowing chat Skills and
  HTTP APIs to share one service layer.

## 6. Cluster-Shared Database Cache (`host.cache`) {#shared-cache}

Providers declaring `extensions.cache.namespaces` receive `context.host.cache`
backed by `extension_cache_entries` (migration `016`, shared across all HA
nodes via MySQL or single-node SQLite):

- Namespaces are isolated per provider (`<provider_type>:<namespace>`) with
  declarative `default_ttl` (seconds or `null` for no fixed time expiry).
- Distributed lease primitives (`lookup`, `claim`, `renew`, `release`, `store`,
  `put`, `invalidate`) prevent multi-node cache stampedes: only the lease owner
  refreshes an uncached key while peers observe `busy` or reuse the committed
  result.
- Cache only actor-independent public data—never store user- or tenant-scoped
  secrets or private records in `host.cache`.

## 7. Core-Managed Relational Provider Storage (`dbschema.json`) {#managed-storage}

Providers that need structured relational persistence declare `dbschema.json`
and export `TABLES: Mapping[str, sqlalchemy.Table]` without creating database
engines or importing Core ORM models:

- **Safe, collision-free ownership**: Core clones validated tables into
  provider-scoped physical tables, injects trusted namespace/tenant/owner
  values, and enforces row-level and shared role-ACL policies.
- **Structured async service (`context.host.db`)**: Exposes `query`, `count`,
  `get`, `create`, `update`, `delete`, `compare_and_update`, and `transaction`
  using schema-validated filter objects (`eq`, `in`, `contains`, `is_null`)—no
  arbitrary SQL strings. Transient SQLite busy/locked or MySQL deadlock
  rollbacks raise `ProviderStorageConflict` for clean caller retry.
- **Additive migrations and operations**: Supports declared `add_column`,
  `create_index`, `create_table`, and `widen_text_column` (`LONGTEXT`) steps;
  unexpected schema drift fails closed. Run
  `python scripts/provider_db_init.py --config atlasclaw.json` before starting
  MySQL/HA nodes, and use `scripts/provider_db_migrate.py` for audited
  read-only SQLite-to-Core cutovers.
- **Capability-protected HTTP CRUD adapter**: Trusted backend components can
  request short-lived `db.issue_http_capability(resource, actions)` tokens sent
  via `X-AtlasClaw-Storage-Capability` to call
  `/api/providers/{provider_type}/{provider_instance}/storage/{resource}`.

## 8. Role-Scoped Operations and Resource Assignments {#role-scoped-extensions}

By declaring `runtime.operation_permissions` and optional
`runtime.role_resource_scope` in `provider.schema.json`, providers surface
localized permission toggles and paginated shared-resource assignment controls
directly inside Core **Role Management**. HTTP routes enforce
`required_operation` automatically, and chat tools enforce operations via
`context.host.require_operation(...)`.

For the complete wire-level specification, see the
[Core Provider Extension Standard](https://github.com/CloudChef/atlasclaw/blob/main/docs/PROVIDER-EXTENSION-STANDARD.md)
and [Provider Database Migration Runbook](https://github.com/CloudChef/atlasclaw/blob/main/docs/provider-db-migration-runbook.md).
