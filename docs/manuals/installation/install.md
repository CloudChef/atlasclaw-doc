---
title: Install and Run
description: Install dependencies, provision required secrets, and start AtlasClaw Core.
sidebar_position: 3
---

# Install and Run

AtlasClaw supports **tokenless startup**: you do not need to configure an LLM
API key before starting the service. Boot Core first, sign in as an
administrator, add your model and API key in **Model Management** (`/models`),
click **Test Connection**, and start chatting immediately without restarting.

## Required Runtime Secrets {#required-runtime-secrets}

AtlasClaw v1.1 removes built-in fallback JWT and encryption keys. Before
starting a deployment:

- Set `ATLASCLAW_ENCRYPTION_KEY` (used to encrypt model keys, provider
  credentials, channel secrets, and user provider tokens at rest). Generate a
  strong key with `openssl rand -base64 32`.
- Set `ATLASCLAW_JWT_SECRET` (or `auth.jwt.secret_key`) for any non-anonymous
  authentication mode (`local`, `oidc`, `dingtalk`, `host_cookie`). Generate a
  strong secret with `openssl rand -hex 32`.

Store secrets in a restricted environment file (`chmod 600 atlasclaw.env` or
`.env`) rather than committing them into `atlasclaw.json`.

## Path A: Docker Quick Install {#docker-quick-install}

For Linux hosts with Docker 24+ and Docker Compose v2:

```bash
curl -fsSL https://raw.githubusercontent.com/CloudChef/atlasclaw/main/build/install.sh | sudo bash
```

The installer creates `/opt/atlasclaw/{workspace,data,extensions}`, generates
random runtime secrets in `atlasclaw.env` (`0600`), writes a tokenless
`atlasclaw.json` (`"tokens": []`), starts the container, and waits for
`http://localhost:8000/api/health`.

For enterprise MySQL 8.0+ Docker Compose and Linux `systemd` deployment steps,
see the [Core Quick Start Guide](https://github.com/CloudChef/atlasclaw/blob/main/docs/QUICKSTART.md).

## Path B: Source Install and Local Run {#install-dependencies}

From the AtlasClaw Core repository:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

For frontend development:

```bash
cd app/frontend
npm install
npm run build
```

Export required secrets (or load them from a `0600` `.env` file):

```bash
export ATLASCLAW_JWT_SECRET="$(openssl rand -hex 32)"
export ATLASCLAW_ENCRYPTION_KEY="$(openssl rand -base64 32 | tr -d '\n')"
```

Use the local foreground script when working in the combined workspace:

```bash
atlasclaw-share/scripts/restart-atlasclaw-core-foreground.sh
```

Or start the FastAPI app directly:

```bash
ATLASCLAW_CONFIG=./atlasclaw.json \
  uvicorn app.atlasclaw.main:app --reload --host 0.0.0.0 --port 8000
```

The web UI is served from the same backend. Open `http://127.0.0.1:8000/`.

## Verify Health and Configure Your First Model {#verify-health-and-first-model}

Check service readiness:

```bash
curl -s http://127.0.0.1:8000/api/health
```

After a fresh tokenless install, `/api/health` returns:

```json
{
  "status": "healthy",
  "model_ready": false,
  "active_model_count": 0
}
```

1. Sign in with your initial local administrator account (`admin` / `admin` in
   local development unless overridden by `auth.local.default_admin_password`).
2. Follow the welcome card CTA (or open `/models`) to create your first model
   configuration from built-in presets (`OpenCode`, `OpenRouter`, `DeepSeek`,
   `OpenAI`, `Anthropic`, `Google Gemini`, `Qwen`, `ZhipuAI`, `Ollama`, `vLLM`,
   or `Custom`).
3. Click **Test Connection**, save with **Active** checked, and return to Chat.
   The runtime `TokenPool` hot-reloads immediately (`model_ready: true`) without
   restarting the process.
