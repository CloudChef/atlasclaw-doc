---
title: Model Configs
description: Configure model providers and model tokens.
sidebar_position: 3
---

# Model Configs

Model configuration controls which LLM endpoints AtlasClaw can use at runtime.

## What Administrators Configure {#what-administrators-configure}

- Provider name, model ID, and display name.
- Base URL and API type.
- API key or token.
- Context window, max tokens, temperature, priority, and weight.
- Active or inactive state.

## Tokenless Startup and Live Reload {#tokenless-startup}

AtlasClaw boots cleanly with zero pre-configured LLM tokens (`model.tokens: []`
or placeholder environment variables). When unconfigured, `/api/health` reports
`model_ready: false` (`active_model_count: 0`), `GET /api/agent/model-status`
exposes setup readiness, and chat turns return a structured `503
model_not_configured` error with a setup guidance card linking to
`/models?setup=first`.

Creating, editing, toggling, or deleting model configurations in **Model
Management** (`/models`) immediately refreshes the runtime `TokenPool` (both
`0 -> N` and `N -> 0` transitions) without restarting the service. Stored API
keys are encrypted at rest in `model_configs.api_key` (`TEXT`, migration `017`),
masked in API responses, and tracked via `credential_status` (`configured` or
`unbound`, allowing inactive drafts before binding a key).

## Built-In Provider Presets and Connection Verification {#presets-and-verify}

The creation form includes built-in presets for `OpenCode` (OpenCode Go),
`OpenRouter`, `DeepSeek`, `OpenAI`, `Anthropic`, `Google Gemini`, `Qwen`,
`ZhipuAI`, `Ollama`, `vLLM`, and `Custom`. For `OpenCode` and `OpenRouter`,
AtlasClaw can fetch live public model catalogs automatically.

Use **Test Connection** (`POST /api/model-configs/verify`) before saving to
probe endpoint reachability and latency. Verification enforces SSRF protections,
prevents stored-key exfiltration to arbitrary URLs, and recognizes
reasoning-only model responses cleanly.

## Operational Notes {#operational-notes}

Store API keys securely. The API response masks stored keys. Rotate keys through
the model configuration workflow instead of editing database records directly;
runtime agents and provider bridges refresh credentials immediately and bind
credential fingerprints and visual cache identities so rotated keys or changed
models never mix cached state.

At startup, AtlasClaw validates and merges model entries from `atlasclaw.json`,
database Model Tokens, and active Model Configs before it decides whether the
runtime token pool is empty. Unusable credential entries are excluded, while a
provider that is explicitly configured to operate without an API key (such as
local `Ollama` or `vLLM`) remains eligible. File-configured models appear as
read-only entries alongside database-managed models; database entries keep
their established override priority when IDs overlap.

When multiple usable entries are configured, AtlasClaw uses priority and weight
to choose among them. A configured primary ID that is no longer usable falls
back to the first usable entry with a startup warning.

## Real Model Usage Analytics {#model-usage-analytics}

AtlasClaw records every model invocation in the private, provider-neutral
`model_usage` table (migration `014`) and exposes aggregated metrics through
`GET /api/model-usage` (administrators see workspace totals; standard users see
their own records).

In **Token Management**, usage rows are broken down by **API Key** and by
**(Key, Model)** pair, showing:

- API call count and distinct request count;
- input tokens, output tokens, total tokens, and cache-read tokens (with
  cumulative streaming usage deduplicated);
- average latency (`average_duration_ms`) and estimated/unavailable call counts.

## Recommended Rollout {#recommended-rollout}

1. Create one model configuration and mark it active.
2. Run a simple chat request before enabling provider skills.
3. Add fallback or weighted token entries only after the primary model path is
   stable.
4. Document which model is approved for production and which models are for
   testing.

## Fields to Review {#fields-to-review}

| Field | Why it matters |
| --- | --- |
| Provider/API type | Determines which model client and request format the runtime uses. |
| Base URL | Must match the model gateway or vendor endpoint reachable from AtlasClaw. |
| Model ID | Must be a model name accepted by the target provider. |
| Context window | Controls how much session history and tool evidence can fit. |
| Max tokens | Caps the generated response length and cost exposure. |
| Temperature | Controls output variability; use lower values for operational workflows. |
| Priority/weight | Controls selection when more than one token/model entry is active. |

DeepSeek uses the OpenAI-compatible client with explicit thinking-mode request
normalization. When runtime model parameters enable or disable thinking,
AtlasClaw sends the corresponding DeepSeek request body and reads
`reasoning_content` when the endpoint returns it.

## Failure Modes {#failure-modes}

- `401` or `403`: API key, token, or model entitlement is wrong.
- `404`: model ID or base URL does not match the provider.
- Timeout: AtlasClaw cannot reach the model endpoint or the model is overloaded.
- Repeated truncation: context window or max-token settings are too small for
  the workflow.

When testing provider skills, keep model errors separate from provider errors.
First confirm a plain conversation works, then test tool use.

## Enable Image Analysis

Enable **Image analysis** only for a model and endpoint that support image input. In token configuration, declare `"capabilities": {"vision": true}`. Missing declarations default to disabled. Image-bearing requests are rejected before model invocation when image analysis is disabled; failover candidates must also declare image support.

Verify an image question and a follow-up in the same session after enabling the setting. Stored API keys are preserved when editing other model settings.
