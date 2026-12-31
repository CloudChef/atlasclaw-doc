---
title: Ops Advisory Provider
description: Analyze OS and software support lifecycles (EOS, EOL, extended ELS/EUS/ESM plans) and High/Critical CVE advisories through AtlasClaw Chat or cached HTTP API.
sidebar_position: 1
---

# Ops Advisory Provider

**Ops Advisory** (`ops-advisory`, package path:
`atlasclaw-providers/providers/ops-advisory`) is an **extension-only
provider** built on the [Provider Extension Platform](/provider-integration/provider-extensions)
that answers two operational risk questions for any operating system or
software release:

1. **Vendor Support Lifecycle (EOS / EOL / Extended Support Plans)**: Is this
   exact version still covered by standard/mainstream maintenance (`eos_date`),
   what is its final official end-of-life cutoff (`eol_date`), and does
   coverage depend on a paid extended lifecycle tier such as **RHEL EUS /
   ELS / Premium**, **Ubuntu Pro / ESM**, **Windows Server ESU**, **Oracle
   Premier / Extended Support**, or **Spring Boot Commercial**?
2. **High & Critical Security Advisories (CVEs)**: Are there published High or
   Critical advisories (vendor severity High/Critical or CVSS v3/v4 base ≥ 7.0)
   overlapping this release series or exact distribution package build?

Both access paths share one domain pipeline, one curated local vendor policy
catalog (`vendor_reference`), and one cluster-shared database cache:

- **Interactive Chat**: Ask naturally in AtlasClaw Chat or invoke
  `/default.version-review` (tool `ops_advisory_version_review`), including
  from embedded SmartCMP VM/resource pages whose Context projects OS and
  software attributes.
- **System Integration HTTP API**: Call
  `POST /api/providers/ops-advisory/default/version-reviews` from CMDBs,
  inventory scanners, CI/CD gates, or compliance jobs with a personal AtlasClaw
  Bearer token from [Access Tokens](/manuals/user/access-tokens)
  (`/account/tokens`).

## Audience {#audience}

- **Operations, Security, and Architecture Teams**: Audit OS and middleware
  inventories for approaching EOS/EOL cutoffs, extended-support exposure, and
  High/Critical CVE risk.
- **Administrators and Platform Integrators**: Deploy Ops Advisory with zero
  external credentials, bind a model (native web search optional), configure
  role grants, and integrate automated asset pipelines via API.

---

## Lifecycle Analysis Model (EOS, EOL, and Extended Plans) {#lifecycle-model}

Ops Advisory separates **standard/mainstream support** from **extended/final
lifecycle** so teams do not confuse community EOL with paid enterprise
coverage:

| Field | Meaning | Precision & Rules |
| --- | --- | --- |
| `support` | Overall verdict as of the review UTC date: `supported`, `conditional`, `ended`, or `unknown`. | Evaluated strictly against the current date and any explicit `support_plan`. |
| `eos_date` | Inclusive end of **standard / mainstream** vendor support (or the specified `support_plan` when explicitly named). | Preserves vendor precision (`YYYY-MM` or `YYYY-MM-DD`); `null` when unknown or ambiguous across plans. |
| `eol_date` | Inclusive **final official end-of-life** cutoff, including published extended maintenance when confirmed. | Equal to `eos_date` when a vendor publishes only a single cutoff date; `null` when ambiguous across tiers. |
| `support_basis` | Concise explanation of active vs. ended tiers and subscription conditions. | States explicitly when coverage requires a paid add-on (ESM, EUS, ELS, ESU, Commercial). |
| `support_sources` | Authoritative vendor lifecycle URLs when known. | Plain HTTP(S) URLs only; never fabricated. |
| `support_provenance` | Source provenance: `vendor_reference` (curated local vendor lifecycle record) or `model_unverified`. | Allows downstream tools to distinguish curated reference records from model lookups. |

### Support Status Semantics {#understanding-results}

| Status | Meaning | Typical Example |
| --- | --- | --- |
| **`supported`** | Standard/default maintenance—or the specific `support_plan` you named—is active today. | `Ubuntu 22.04 LTS` (`eos_date: 2027-05`, `eol_date: 2032-04`); `RHEL 9.4` with `support_plan: "EUS"` while EUS is active. |
| **`conditional`** | Standard/default support has already ended, **while a paid or extended tier (ELS / EUS / ESM / ESU / Commercial) remains active**, and no qualifying `support_plan` was supplied—or an OS-bundled component (such as Microsoft IIS 10.0) depends on an unspecified host OS release. | `RHEL 9.8` with no `support_plan` specified after 6-month standard support ends while Premium/EUS/ELCP remain active. |
| **`ended`** | All applicable official security maintenance (or the explicitly requested `support_plan`) has ended. Archive or sustaining access without new security fixes counts as `ended`. | `CentOS Linux 7.9` (`eos_date: 2024-06-30`, `eol_date: 2024-06-30`); `MySQL Server 5.6` (`2021-02-05`). |
| **`unknown`** | Authoritative vendor records could not be confirmed. | Custom/internal package names or unverifiable versions. |

**Consistency reconciliation**: Unless an explicitly requested `support_plan`
has ended, Ops Advisory reconciles contradictory conclusions so a release with
`eol_date >= today` or `eos_date >= today` is never misclassified as `ended`.
When `eos_date < today <= eol_date`, it resolves to `supported` if standard
licensing still includes security updates (for example Windows Server Extended
Support or RHEL Maintenance Support) or `conditional` if extended security
updates require a paid add-on (such as ESM, ELS, or ESU).

---

## High & Critical CVE Advisory Analysis {#cve-analysis}

When `check_cve` is `true` (default), each item additionally reports
vulnerability intelligence scoped strictly to published product advisories (it
does not assume host patch inventory):

| Field | Meaning |
| --- | --- |
| `security` | `affected` (one or more matching High/Critical advisories found), `none_found` (review completed with zero matches—does not guarantee zero undiscovered CVEs), or `unknown` (review could not complete). |
| `security_basis` | Concise summary explaining the matched advisories or why verification was incomplete. |
| `security_sources` | Authoritative advisory URLs (NVD, vendor security bulletins, distro USN/RHSA/DSA) when known. |
| `findings[]` | Structured list of matched advisories: `id` (e.g. `CVE-...`), `severity` (`high` or `critical`, matching vendor severity or CVSS v3/v4 base ≥ 7.0), `severity_basis`, `affected_versions` (including component/package name for OS releases), `fixed_version` (or `null`), and `source`. |

### Exact Builds, Distro Backports, and Release Series

- **Release series** (e.g. `MySQL 8.0`, `Tomcat 9`): `affected` means at least
  one published affected range overlaps that series, even if a later minor
  release fixed it.
- **Exact distribution package builds** (e.g. `OpenSSL 3.0.2-0ubuntu1.15` with
  `platform: "Ubuntu 22.04"`): evaluates the distribution's package stream and
  vendor backports rather than assuming upstream vulnerability ranges apply
  unchanged.
- **CPU architecture normalization**: Common aliases (`amd64` ↔ `x86_64`,
  `aarch64` ↔ `arm64`) are normalized automatically and evaluated/cached
  separately when vendor lifecycles differ by architecture.

---

## Using Ops Advisory in Chat {#using-in-chat}

Once an administrator grants `version-review.run` to your role, ask naturally
in Chat or select `/default.version-review` from the `/` menu.

### Example Prompts

- **Inventory lifecycle review (EOS + EOL)**:
  > "Check the vendor support status, EOS date, and final EOL date for Ubuntu 22.04 LTS, CentOS 7.9, MySQL 8.4 LTS, Python 3.8, and Tomcat 9."
- **Extended lifecycle plans (EUS / ELS / ESM / Commercial)**:
  > "Compare RHEL 9.4 (Standard vs. EUS) on x86_64 and arm64, RHEL 7 with ELS, and Spring Boot 2.7 (OSS vs. Commercial)."
- **Distribution backport + High/Critical CVE check**:
  > "Review OpenSSL 3.0.2-0ubuntu1.15 on Ubuntu 22.04 and Windows Server 2019 for lifecycle dates and High/Critical CVEs."
- **From an embedded SmartCMP resource page**:
  > SmartCMP's resource Context projects OS attributes (`os_type`, `os_description`, `architecture`, `softwares`), letting you ask directly in the floating assistant whether the current VM's OS and middleware are approaching EOS/EOL or exposed to High/Critical CVEs.

### Input Guidelines

- Include exact minor versions, editions, or build suffixes when known.
- Specify `support_plan` whenever your organization holds an extended or
  commercial contract (`EUS`, `ELS`, `ESM`, `ESU`, `Premium`, `Commercial`).
- Supply **public product/version strings only**—never include hostnames,
  customer names, IP addresses, or subscription IDs, because cached results are
  shared cluster-wide by normalized product key.

---

## Deployment & Setup Checklist {#setup-checklist}

Ops Advisory is an **extension-only provider** (`extension_only: true`,
implicit `default` instance). It requires **no external system credentials and
no instance configuration form**.

### Step 1: Verify Package and Database Migration

1. Confirm `ops-advisory` is present under `providers_root`
   (`atlasclaw-providers/providers/ops-advisory`).
2. In MySQL / HA environments, ensure `alembic upgrade head` has been applied
   so migration `016` (`extension_cache_entries`) exists before starting nodes.
   Single-node SQLite creates the table automatically on startup.
3. Restart AtlasClaw and confirm `/api/health` is healthy.

### Step 2: Bind a Model (Native Web Search Optional)

When the bound model supports native web search (for example OpenRouter web
search, DeepSeek web search, Anthropic, or Google), Ops Advisory automatically
runs grounded live web verification for fresh EOL announcements and recent
CVEs. If the bound model does not support native web search (such as an
intranet vLLM/Ollama endpoint or standard OpenAI-compatible chat model), Core
automatically falls back to ungrounded completion (`require_web_search=False`)
without failing.

1. Configure an active model in **Model Management** (`/models`).
2. Bind `ops-advisory` to your preferred model in
   [Provider Management](/manuals/administrator/provider-management)
   (`/admin/providers`), or let it inherit the platform default model.

### Step 3: Grant Role Permissions

- Administrators can use Ops Advisory immediately.
- For non-admin users, open **Role Management** (`/admin/roles`), select the
  target role, and enable **Ops Advisory (`default`) → `version-review.run`**.
- Verify that `/default.version-review` appears in the Chat `/` menu for
  authorized users and stays hidden for unauthorized roles.

### Step 4: Integrate External Systems via HTTP API {#api-integration}

External CMDBs, vulnerability scanners, or release pipelines can call the
synchronous batch endpoint directly:

1. Create a personal AtlasClaw API token on
   [Access Tokens](/manuals/user/access-tokens) (`/account/tokens`) using an
   account whose role has `version-review.run`.
2. Send a `POST` request with `Authorization: Bearer <token>`:

```http
POST /api/providers/ops-advisory/default/version-reviews
Authorization: Bearer <AtlasClaw access token>
Content-Type: application/json

{
  "check_cve": true,
  "cache_only": false,
  "items": [
    "Ubuntu 22.04 LTS",
    {
      "kind": "software",
      "product": "OpenSSL",
      "version": "3.0.2-0ubuntu1.15",
      "platform": "Ubuntu 22.04"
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

**Request Parameters**:

| Parameter | Default | Purpose |
| --- | --- | --- |
| `items` | Required (`1–100`) | Plain strings (`"Ubuntu 22.04"`) or structured objects (`product`, `version`, optional `kind`, `vendor`, `platform`, `edition`, `channel`, `support_plan`, `architecture`). |
| `check_cve` | `true` | Set `false` for lifecycle-only (`eos_date` / `eol_date` / `support`) checks—faster and cached indefinitely. |
| `cache_only` | `false` | Set `true` for instant zero-LLM cache reads; uncached items return in `needs_analysis[]` so batch jobs can refresh misses separately. |

**Response Envelope**:

- `ttl_seconds`: Effective cache retention (`null` for lifecycle-only, `86400`
  for CVE checks).
- `results[]`: Each entry contains `item` (normalized fields), `cache`
  (`reference` for built-in vendor reference data, `hit` for cluster cache
  hits, `stored` for freshly analyzed results written to cache, or `uncached`
  for analyzed results not stored in cache), `checked_at`, `expires_at`, and
  `report` (`support`, `eos_date`, `eol_date`, `support_basis`,
  `support_sources`, `support_provenance`, plus `security`, `security_basis`,
  `security_sources`, and `findings[]` when `check_cve: true`).
- `needs_analysis[]`: Items not yet present in cache when `cache_only: true`.
- `analysis_attempts` and `errors[]`: Execution metadata and per-item errors
  (such as `analysis_busy` if another node holds the refresh lease).

### Cluster-Shared Caching and Cost Control {#shared-cache}

All AtlasClaw nodes share one database cache via `host.cache`:

- **Lifecycle-only (`check_cve: false`)**: Reused across users and HA nodes
  with no fixed time expiry.
- **Lifecycle + CVE (`check_cve: true`)**: Cached for **24 hours** using the
  database clock.
- **Zero-LLM cache hits**: Repeat queries for the same normalized version
  return in milliseconds without model calls.
- **Distributed deduplication**: Concurrent requests for the same uncached key
  acquire a single refresh lease so only one node calls the model.

---

## Troubleshooting {#troubleshooting}

| Symptom | Likely Cause | Action |
| --- | --- | --- |
| `/default.version-review` is missing from Chat or HTTP API returns `403` | The user's role lacks `version-review.run` on `ops-advisory/default`. | Grant `ops-advisory/default` → `version-review.run` in **Role Management** (`/admin/roles`). |
| Results omit recent CVE URLs or latest vendor dates | Bound model does not support native web search (fell back to ungrounded completion). | Bind a web-search-capable model in **Models / Provider Management** if live verification is needed. |
| `support` is `conditional` with `null` dates | Standard support ended while multiple extended plans (EUS/ELS/Premium/ESM) have differing end dates, or an OS-bundled component lacks `platform`. | Re-query with explicit `support_plan` or host OS `platform`. |
| Error `analysis_busy` | Another node or request holds the refresh lease for the same key. | Wait a few seconds and retry, or query with `"cache_only": true` first. |
| Items appear in `needs_analysis` with empty `results` | `"cache_only": true` was requested for uncached versions. | Run with `"cache_only": false` to populate the cluster cache. |
| MySQL error about missing `extension_cache_entries` table | Migration `016` was not applied during upgrade. | Run `alembic upgrade head` once from the deployment initializer and restart. |
