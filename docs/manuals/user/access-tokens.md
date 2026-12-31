---
title: Access Tokens
description: Create and manage personal AtlasClaw API access tokens.
sidebar_position: 4
---

# Access Tokens

Every active interactive user can create, list, and revoke personal AtlasClaw
**Access Tokens** from the dedicated **Access Tokens** page (`/account/tokens`,
opened from the user profile dropdown menu).

Access tokens authenticate external scripts, CI/CD jobs, CMDB pipelines, or API
clients to **AtlasClaw itself**. Although `/account/tokens` hosts both the
**API Access Tokens** card and the **Provider Tokens** card on the same page,
they serve separate purposes: [Provider Tokens](/manuals/user/provider-tokens)
store credentials for external upstream systems.

## Create, List, and Revoke {#manage-tokens}

1. Open **Access Tokens** (`/account/tokens`) from your profile menu.
2. Enter a descriptive token name (such as `cmdb-version-review` or
   `approval-automation`) and click **Create**.
3. Copy the plaintext token immediately. AtlasClaw shows the plaintext value
   only once and stores only a cryptographic digest in the database.
4. Revoke unused or compromised tokens from the same page; revocation takes
   effect immediately while retaining non-secret audit metadata.

For security, requests authenticated with an API token cannot create, list, or
revoke access tokens—token management requires an interactive login session.

## Supported Call Surfaces {#supported-call-surfaces}

Send your personal token as `Authorization: Bearer <token>`:

- **Extension Provider HTTP APIs** (for example
  `POST /api/providers/ops-advisory/default/version-reviews`): runs under your
  active role grants and declared provider operation permissions.
- **Direct Skill Execution** (`POST /api/skills/execute`): executes authorized
  skills under your identity and personal provider bindings.
- **Personal Webhook Dispatch** (`POST /api/webhook/dispatch`): triggers
  authorized provider-qualified Markdown skills under your own permissions and
  saved provider tokens. Unlike system secret (`X-AtlasClaw-SK`) webhooks,
  personal access tokens **cannot** select a `robot_profile` (requests passing
  `args.robot_profile` are rejected with `403`).

## Permission and Lifecycle Rules {#permission-rules}

- Every request uses the token owner's **current** effective roles, provider
  instance grants, and provider enablement state.
- Role changes, account deactivation, or token revocation apply immediately to
  subsequent requests.
- To rotate a token safely: create a replacement token interactively, update
  and verify the calling client, then revoke the old token.
- Never paste access tokens into chat messages or commit them to source
  control.
