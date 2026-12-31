---
title: Upgrade and Backup
description: Upgrade AtlasClaw safely and preserve workspace data.
sidebar_position: 5
---

# Upgrade and Backup

## Before Upgrading {#before-upgrading}

Back up:

- `atlasclaw.json`
- the workspace directory
- database contents
- provider repositories
- environment variable definitions (`atlasclaw.env` / `.env`) managed by
  deployment tooling

## Upgrade Steps {#upgrade-steps}

1. Stop the service.
2. Pull the target AtlasClaw Core version.
3. Reinstall dependencies if requirements changed.
4. Provision required security secrets and run database migrations.
5. Re-encrypt legacy default-key database secrets if upgrading from pre-v1.1
   deployments.
6. Run provider database initialization (`provider_db_init.py`) when using
   MySQL/HA with providers that declare `dbschema.json`.
7. Start the service.
8. Verify login, `/api/health` (`model_ready`), chat, document/image
   attachments, sessions, model configs & usage, Provider Management, provider
   instances, access tokens, and channel connections.

## Provider Compatibility {#provider-compatibility}

Upgrade provider packages separately. Recheck provider schemas, opt-in config
entries (`requires_config_entry`), database schemas (`dbschema.json`), and
skill metadata after provider updates.

## Upgrading to v1.1 {#upgrading-to-v1-1}

### 1. Required Security Secrets (Breaking Change)

AtlasClaw v1.1 removes hardcoded default JWT and encryption keys
(`atlasclaw-dev-secret` and `DEFAULT_ENCRYPTION_KEY`):

- Configure a non-empty `ATLASCLAW_JWT_SECRET` (or `auth.jwt.secret_key`) for
  every non-anonymous auth mode. Authentication middleware initialization now
  fails closed on misconfiguration instead of silently disabling auth.
- Configure `ATLASCLAW_ENCRYPTION_KEY` in the runtime environment (for example
  in a `0600` `atlasclaw.env` file). Core validates this key during startup
  before database initialization.
- Webhook secret resolution now fails closed on unexpanded `${...}`
  placeholders, unset uppercase env var names, and known example secrets.

If your existing database still holds ciphertexts encrypted with the legacy
built-in default key across `tokens`, `model_configs`,
`service_provider_configs`, or `channels`, re-encrypt them in a single
transaction before starting v1.1:

```bash
# Inspect legacy ciphertexts (read-only)
python -m app.atlasclaw.db.reencrypt_secrets --check

# Re-encrypt into the configured ATLASCLAW_ENCRYPTION_KEY
python -m app.atlasclaw.db.reencrypt_secrets --apply
```

### 2. Database Migrations (`013` – `018`)

Run `alembic upgrade head` once from the deployment initializer before starting
application nodes in MySQL/HA environments (single-node SQLite applies schema
updates on startup):

| Migration | Purpose |
| --- | --- |
| `013` | Add document attachment metadata columns (`kind`, `extension`, `metadata_json`) to `chat_attachments`. |
| `014` | Create `model_usage` table for private, provider-neutral API call and token usage analytics. |
| `015` | Create `capability_model_policies` table for Provider Management global enablement and 3-tier model routing. |
| `016` | Create `extension_cache_entries` table for cluster-shared extension provider caching. |
| `017` | Widen `model_configs.api_key` from `VARCHAR(500)` to `TEXT` for encrypted credentials. |
| `018` | Create `user_provider_configs` table storing per-user provider tokens encrypted with AES-256-GCM (legacy `user_setting.json` stays a read-only fallback with DB entries taking precedence). |

### 3. Extension Providers and Core-Managed Provider Storage {#provider-extension-cache-and-host-api-1-1}

- **Shared cache providers** (such as [Ops Advisory](/provider-integration/ops-advisory/overview)):
  ensure migration `016` is applied, bind a model in **Models / Provider
  Management** (native web search is optional and falls back cleanly), and grant
  declared operations in **Role Management**.
- **Core-managed provider databases** (providers declaring `dbschema.json`,
  such as [Document Audit](/provider-integration/audit-report/overview)):
  in MySQL/HA deployments, run the Core provider schema initializer before
  starting nodes:

  ```bash
  python scripts/provider_db_init.py --config atlasclaw.json
  ```

  If migrating legacy provider SQLite stores, follow the
  [Provider Database Migration Runbook](https://github.com/CloudChef/atlasclaw/blob/main/docs/provider-db-migration-runbook.md)
  using `scripts/provider_db_migrate.py` (`--inventory`, `--dry-run`, import,
  `--verify`, `--activate`) while writes are quiesced.
- **Opt-in provider packages**: packages declaring
  `catalog.requires_config_entry: true` are no longer loaded automatically;
  declare an explicit instance under `service_providers` in `atlasclaw.json`
  and restart.

### 4. Post-Upgrade Verification

Verify:

1. `/api/health` returns `status: "healthy"` with expected `model_ready` and
   `active_model_count`.
2. Existing models decrypt and pass **Test Connection** (`/models`), and real
   usage records appear in Token Management.
3. Provider Management (`/admin/providers`) reflects expected enablement and
   model policies.
4. Personal Access Tokens work at `/account/tokens`, and user provider tokens
   persist into encrypted DB storage.
5. Embedded `host_cookie` deployments isolate embedded requests from standalone
   local JWT cookies.

## Upgrading to v1.0.1

The final `v1.0.1` tag points to `1838dec1f60edf5d5a9ca96f0262a6071730d57d`, including the Docker publishing fix.

```bash
docker pull registry.cn-shanghai.aliyuncs.com/atlasclaw/atlasclaw:v1.0.1
```

- Apply migration `011` for access tokens and `012` for chat attachments.
- Refresh dependencies and rebuild native packages or container images for the Python 3.14.10 configuration.
- Replace response-language mode values with a concrete locale, `null`, or omission. Include the shared response-language JSON prompt resource.
- Explicitly enable `capabilities.vision` on compatible models before using image analysis.
- Timestamp defaults in five migrations now use `CURRENT_TIMESTAMP`. Completed migrations do not rerun automatically, and tables left by failed migrations require inspection before retrying; they are not automatically removed.

See the [complete v1.0.1 release notes](https://github.com/CloudChef/atlasclaw/releases/tag/v1.0.1).
