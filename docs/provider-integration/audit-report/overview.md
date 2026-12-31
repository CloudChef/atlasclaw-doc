---
title: Document Audit Provider
description: Opt-in extension provider for local document desensitization, authorized rule-based multimodal review, and compliance-audited report delivery.
sidebar_position: 2
---

# Document Audit Provider

**Document Audit** (UI entry: **File Audit**, provider slug: `audit-report`,
workspace route: `/ext/audit-report/file-audit`, package path:
`atlasclaw-providers/providers/audit-report`) is an **opt-in extension
provider** built on the [Provider Extension Platform](/provider-integration/provider-extensions).

It provides a dedicated multi-user workspace for reviewing third-party
inspection reports, quality documents, and technical compliance packages while
keeping sensitive client identities off external LLM endpoints through local
desensitization and explicit human confirmation.

## Core Capabilities {#core-capabilities}

- **Multi-format document workspace**:
  - **Main reports**: `.pdf`, `.docx`, `.doc`, and `.wps` (batch upload,
    batch desensitization, batch confirmation, and batch audit submission, plus
    an option to mark already-desensitized uploads to skip local redaction).
  - **Report attachments & shared library materials**: `.pdf`, `.docx`, `.doc`,
    `.wps`, `.xlsx`, `.xlsm`, `.xls`, `.et`, `.md`, `.txt`, JSON/XML, and
    supported image formats.
- **Local CPU desensitization and confirmation gate** (`document-desensitize`
  skill):
  - Runs locally without requiring a GPU: rule-based text/table/metadata
    redaction, signature-field text/image removal (recording non-personal
    `signature_presence` metadata), and offline **PP-OCRv4 ONNX** text
    localization and masking on images.
  - Stamps/seals and dates are preserved per policy (there is no automatic
    red-seal removal model). If OCR models are unavailable or additional
    masking is needed, reviewers verify the prepared PDF inline and apply
    custom sensitive terms or manual redaction boxes.
  - Standard UI submission enforces explicit human desensitization
    confirmation before sending the prepared, desensitized PDF to configured
    text and visual models.
- **Role-authorized shared library and rule snapshots**:
  - Library managers categorize shared documents as `audit_rules`,
    `test_standard`, `equipment_ledger`, or `reference`, organize them with
    tags, and assign visibility per Core role in **Role Management**.
  - Each audit freezes the explicitly selected, role-authorized `audit_rules`
    and reference materials (`selection_mode: authorized_documents`,
    `builtin: null`).
- **Multimodal audit and evidence-backed delivery**:
  - Combines bounded local objective pre-checks (selected rate, digit, format,
    and standard/equipment/date indexing) with Core-routed text and visual LLM
    verification over the **desensitized audit PDF** (skipping visual stages
    automatically on image-free reports, batching images, and applying
    per-model concurrency buckets with adaptive HTTP 429/502 queuing).
  - Publishes inline HTML previews and downloadable editable `.docx` reports
    with severity classification, rule references, physical PDF page numbers,
    and evidence screenshots captured from the desensitized audit PDF (region,
    quote, or full-page fallback).
- **System Audit compliance ledger (`audit.trail.view`)**:
  - Tracks document submissions, desensitization confirmation records,
    per-document model call breakdowns, and update/delete/authorization logs.
  - Administrators preview desensitized copies in the audit center while
    keeping unredacted originals isolated.

## Enabling and Configuration {#enabling-and-configuration}

`audit-report` declares `catalog.requires_config_entry: true` and is **disabled
by default**. Installing the package alone does not expose its UI, API, or
skills.

1. Add an explicit instance under `service_providers.audit-report` in
   `atlasclaw.json` (`reports_dir` and `standards_dir` are optional absolute
   paths; leave blank to use Core Host Services defaults):

   ```json
   {
     "service_providers": {
       "audit-report": {
         "default": {
           "reports_dir": "/opt/atlasclaw/documents/provider/audit-report/reports",
           "standards_dir": "/opt/atlasclaw/documents/provider/audit-report/standards"
         }
       }
     }
   }
   ```

2. Initialize Core-managed provider tables (required before starting MySQL/HA
   nodes; SQLite initializes automatically on startup):

   ```bash
   python scripts/provider_db_init.py --config atlasclaw.json
   ```

3. Restart AtlasClaw, bind compatible text and vision models in
   [Provider Management](/manuals/administrator/provider-management) for
   `audit-report`, and configure role grants in **Role Management**:
   - `library.manage` — maintain shared library documents;
   - `library.tags.manage` — create, rename, and delete tags (tags filter only
     and never grant access);
   - `library.access.manage` — assign role visibility (`role_resource_scope`)
     on shared library materials;
   - `audit.trail.view` — inspect the System Audit compliance ledger and
     desensitized previews.

Runtime dependencies (`pymupdf`, `python-docx`, `openpyxl`, `httpx`, plus
LibreOffice and CJK fonts for Office-to-PDF conversion) are supplied by the
AtlasClaw host environment.
