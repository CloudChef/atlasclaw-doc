---
title: Provider Integration
description: Integrate external systems through AtlasClaw providers.
sidebar_position: 1
---

# Provider Integration

Provider Integration documents concrete provider packages. This section is the
right place for provider-specific auth modes, fields, workflows, and examples.

Core documentation explains how AtlasClaw loads providers and enforces shared
runtime rules. Provider documentation explains what a concrete integration does.

## Included Providers {#included-providers}

This documentation currently includes detailed guidance for:

- [SmartCMP Provider](/provider-integration/smartcmp/overview) — cloud service requests, approvals, resource operations, enriched alert analysis, cost optimization, and security compliance.
- [Ops Advisory Provider](/provider-integration/ops-advisory/overview) — extension-only provider (zero instance setup) for analyzing OS and software support lifecycles (EOS, EOL, extended ELS/EUS/ESM plans) and High/Critical CVE advisories via Chat or cached HTTP API.
- [Document Audit Provider](/provider-integration/audit-report/overview) — opt-in extension provider (`audit-report`, UI name **File Audit**) for local CPU document desensitization, role-authorized rule snapshots, multimodal review, and compliance-audited report delivery.

Other packages in `atlasclaw-providers` (such as `markdown-vault`—which persists
and exposes `knowledge_no` and valid `source_url` metadata—Jira, GitHub, and
shared document skills like `pptx` with full detail-slide table/bullet
rendering) follow the same provider loading and extension contracts. See
[Provider Extension Platform](/provider-integration/provider-extensions) for
shared UI, HTTP, Agent Host, model bridge, shared cache, and managed database
capabilities available to every provider.

## What Belongs Here {#what-belongs-here}

Provider Integration is the home for:

- provider-specific auth modes and required fields;
- provider instance examples;
- upstream workflow semantics;
- provider skill behavior and safety rules;
- provider troubleshooting steps;
- provider-owned UI labels, placeholders, and operational terminology.

Do not move those details into Core pages. Core pages should describe loading,
permission filtering, and credential scope without becoming responsible for one
provider's business model.

## Adding a Provider Page Set {#adding-a-provider-page-set}

When documenting a new provider, include at minimum:

1. Overview and source-of-truth package path.
2. Installation and loading instructions.
3. Auth modes and credential scopes.
4. Administrator setup.
5. User credential setup, when applicable.
6. Capability map.
7. Major workflow pages.
8. Troubleshooting.
