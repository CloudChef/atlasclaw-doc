---
title: Ops Advisory Provider
description: Check OS and software support lifecycles and High/Critical security advisories through AtlasClaw Chat or API.
sidebar_position: 1
---

# Ops Advisory Provider

Ops Advisory helps operations teams, architects, and administrators quickly verify two questions for any operating system or software version:

1. **Is this version still supported by its vendor, and when does support end?** (Distinguishing standard/community support from paid or extended support plans such as RHEL EUS or Spring Boot Commercial.)
2. **Are there published High or Critical security advisories (CVEs) affecting this version?**

It works in two ways using the exact same backend and shared result cache:

- **Interactive Chat**: Users ask in natural language or invoke `/default.version-review` directly in AtlasClaw Chat.
- **System Integration API**: External CMDBs, asset scanners, or compliance pipelines call `POST /api/providers/ops-advisory/default/version-reviews` with an AtlasClaw Bearer token.

## Who Should Use This Guide {#audience}

- **Standard Users (Operations / Security / Architects)**: Review OS and middleware inventories in Chat and interpret lifecycle or CVE findings.
- **Administrators & Operators**: Enable Ops Advisory in a deployment, configure model binding (with optional native web search), grant role permissions, and connect external asset tools via API.

---

## Using Ops Advisory in Chat {#using-in-chat}

Once an administrator grants access to your role, you can ask directly in Chat or type `/` and select `/default.version-review`.

### Example Prompts

- **Check support dates for an inventory**:
  > "Check the vendor support status and end-of-life dates for Ubuntu 22.04, MySQL 8.4 LTS, Python 3.8, and Tomcat 9."
- **Check both lifecycle and High/Critical vulnerabilities**:
  > "Review OpenSSL 3.0.2-0ubuntu1.15 on Ubuntu 22.04 and Windows Server 2019 for support status and High/Critical CVEs."
- **Distinguish standard vs. extended/paid support plans**:
  > "Check RHEL 9.4 (Standard vs. EUS) on x86_64 and arm64, and Spring Boot 2.7 (OSS vs. Commercial)."

### Tips for Accurate Results

- **Provide exact versions**: Include minor versions or package build suffixes when known (for example `MySQL 8.4 LTS`, `3.0.2-0ubuntu1.15`, `Windows 11 23H2`).
- **Mention your support plan if you have one**: If your organization holds an extended or commercial contract (such as RHEL EUS, Oracle Premier/Extended Support, or Spring Commercial), include it so the assessment reflects your actual coverage.
- **Specify CPU architecture when relevant**: Aliases like `amd64` / `x86_64` and `aarch64` / `arm64` are normalized automatically and evaluated separately when vendor lifecycles differ by architecture.
- **Share only public version information**: Do not paste hostnames, customer names, credentials, or private subscription IDs—results are cached by public product version and shared across the workspace.

### Understanding Support Status Results {#understanding-results}

| Status | What It Means |
| --- | --- |
| **Supported (`supported`)** | Standard/default support—or the specific support plan you named—is currently active. |
| **Conditional (`conditional`)** | Standard/default support has already ended, while a paid or extended support tier is still active, and no support plan was specified. Clarify whether you hold that extended plan. |
| **Ended (`ended`)** | All applicable vendor security maintenance (or the specific plan you named) has ended. Plan an upgrade. |
| **Unknown (`unknown`)** | No authoritative vendor record could be confirmed. Verify manually with the vendor. |

When vulnerability checking is enabled (`check_cve: true`, the default), each item also reports:

- **Security status**: `affected` (matching High/Critical advisories found), `none_found` (no matching High/Critical CVEs found in this check), or `unknown` (check could not complete).
- **Advisory details**: CVE ID, severity, affected version range, fixed version, and source link.

---

## Deployment & Setup Checklist {#setup-checklist}

Ops Advisory is an **extension-only provider**. Unlike SmartCMP, it requires **no external system credentials and no instance configuration form**—it activates automatically as the built-in `default` instance once deployed.

Follow these steps to enable it:

### Step 1: Verify Package Deployment

1. Confirm `ops-advisory` is present under the configured `providers_root` (source package: `atlasclaw-providers/providers/ops-advisory`).
2. For MySQL / high-availability (HA) deployments, ensure database migrations are up to date (`alembic upgrade head`) so the shared cache table is created before starting worker nodes. Single-node SQLite environments initialize the table automatically on startup.
3. Restart AtlasClaw and confirm `/api/health` is healthy.

### Step 2: Bind a Model (Native Web Search Optional)

Ops Advisory uses live vendor web search automatically when the bound model supports native web search. If the bound model does not support native web search (for example, an intranet or OpenAI-compatible chat model), Ops Advisory falls back cleanly to standard model completion without failing.

1. In **Models**, configure a model for AtlasClaw. For the freshest vendor EOL announcements and newly published CVEs, a model with native web search (such as OpenRouter web search, DeepSeek web search, Anthropic, or Google) is recommended.
2. In **Provider Management** (or global default model settings), ensure `ops-advisory` is bound to your chosen model.

### Step 3: Grant Role Permissions

- Administrators can use Ops Advisory immediately.
- For non-admin users, open **Role Management**, select the target role (such as `Standard User`), and enable **Ops Advisory (`default`) → `version-review.run`**.
- Verify as a standard user that `/default.version-review` appears in the Chat `/` menu (and remains hidden for roles without the grant).

### Step 4: Connect External Systems via API (Optional) {#api-integration}

External asset inventories, CMDB jobs, or CI/CD gates can call Ops Advisory directly without going through Chat:

1. In **Account Settings**, create an AtlasClaw **Access Token** using an account whose role has `version-review.run`.
2. Send a `POST` request with `Authorization: Bearer <token>`:

```http
POST /api/providers/ops-advisory/default/version-reviews
Authorization: Bearer <AtlasClaw access token>
Content-Type: application/json

{
  "check_cve": false,
  "items": [
    "Ubuntu 22.04",
    {
      "kind": "software",
      "product": "MySQL",
      "version": "8.4 LTS"
    },
    {
      "kind": "os",
      "product": "RHEL",
      "version": "9.4",
      "support_plan": "EUS",
      "architecture": "arm64"
    }
  ]
}
```

**Common API parameters**:

| Parameter | Default | When to Use |
| --- | --- | --- |
| `items` | required (1–100) | Mix plain strings (`"Ubuntu 22.04"`) or structured objects (`product`, `version`, optional `kind`, `vendor`, `platform`, `edition`, `channel`, `support_plan`, `architecture`). |
| `check_cve` | `true` | Set to `false` when you only need lifecycle / EOL dates (faster and cached long-term). |
| `cache_only` | `false` | Set to `true` for instant, zero-LLM lookups against already-cached items; uncached items are listed in `needs_analysis` so your pipeline can batch-refresh them separately. |

### How Shared Caching Saves Cost and Latency {#shared-cache}

All AtlasClaw nodes share one database-backed cache for Ops Advisory:

- **Lifecycle-only lookups (`check_cve: false`)**: Reused across users and nodes without fixed time expiry.
- **CVE advisory lookups (`check_cve: true`)**: Cached for **24 hours** using the database clock.
- **Zero-LLM cache hits**: Repeat queries for the same normalized version return in milliseconds without invoking the model.
- **Concurrent deduplication**: If multiple users or batch jobs request the same uncached version simultaneously, only one node runs the live search while others wait or retry cleanly.

---

## Troubleshooting {#troubleshooting}

| Symptom | Likely Cause | Action |
| --- | --- | --- |
| Chat `/` menu does not show `/default.version-review`, or HTTP API returns `403` | The user's role lacks permission on `ops-advisory`. | In **Role Management**, grant `version-review.run` under `ops-advisory/default` to the user's role. |
| Results lack live advisory URLs or recent CVEs | The bound model does not support native web search (fell back to ungrounded completion). | For live vendor and CVE verification, bind a web-search-capable model in **Models / Provider Management**; otherwise the fallback answer is returned without error. |
| Error `analysis_busy` | Another node or request is currently refreshing the same version key. | Wait a few seconds and retry, or send `"cache_only": true` to read already-cached items first. |
| Items returned in `needs_analysis` with empty `results` | `"cache_only": true` was sent for versions not yet in the cluster cache. | Re-run with `"cache_only": false` to perform live lookup and populate the cache. |
| MySQL error about missing `extension_cache_entries` table | Database migration was skipped during upgrade. | Run `alembic upgrade head` once from the deployment host and restart the service. |
