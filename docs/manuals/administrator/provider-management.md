---
title: Provider Management
description: Control global provider activation and bind models to providers and skills.
sidebar_position: 5
---

# Provider Management

Provider Management (`/admin/providers`) gives administrators a dedicated
control plane for **global provider enablement** and **capability-level model
routing** without editing files or restarting AtlasClaw.

## What You Can Configure {#what-you-can-configure}

- **Global Provider Activation**: Enable or disable any configured provider
  instance globally. Disabling an instance blocks new runs and hides its
  extension UI entries without unloading Python modules or deleting stored
  data. Already-running tasks finish under their captured runtime context.
- **Three-Tier Model Policies**: Bind allowed models and a default model at
  three independent levels:

| Target | Identity | Allowed model source | Default inheritance |
| --- | --- | --- | --- |
| Provider instance | `provider_type` + `instance_name` | Active platform models | Platform default model |
| Provider-owned Skill | `provider_type` + `instance_name` + qualified `skill_id` | Subset of parent Provider's allowed models | Inherits parent Provider |
| Standalone Skill | Qualified `skill_id` | Active platform models | Platform default model |

## Routing and Stage Handoff Rules {#routing-and-stage-handoff}

- **Core owns model selection**: Model routing is resolved deterministically by
  Core's `ModelBindingResolver` from persisted `capability_model_policies`
  records (migration `015`)—neither end users nor LLMs can override allowed
  endpoints or escape configured bindings.
- **Capability-aware filtering**: Within a target's allowed model set, Core
  prefers the default model and filters candidates by declared capabilities
  (such as `capabilities.vision` for image-bearing turns or visual bridges).
  If no allowed candidate satisfies the required capability, execution fails
  explicitly rather than falling back outside the allowed list.
- **Cross-model stage handoff**: When an orchestration turn invokes a Skill
  bound to a different model, Core runs that Skill in a dedicated execution
  stage while preserving shared task context, tool results, files, and
  artifacts. Internal stage sessions remain hidden from `/api/sessions`.
- **Background Provider bridges included**: Direct model calls from Provider
  HTTP handlers (`context.run_text`, `context.run_visual`,
  `context.run_grounded_text`) and `ProviderAgentHost` follow the same global
  model policies and refresh rotated credentials automatically without restart.

## Concurrency and Governance {#concurrency-and-governance}

- Policy writes use optimistic concurrency control (`revision`); concurrent
  edits return `409 Conflict` so administrators refresh before overwriting.
- Removing a model from a Provider that is explicitly referenced by a child
  Skill fails validation with the affected Skills listed rather than silently
  rewriting child policies.
- Dedicated RBAC permissions live under the `provider_management` module:
  - `provider_management.view`: open `/admin/providers` and inspect policies.
  - `provider_management.enable_disable`: toggle global provider activation.
  - `provider_management.configure_models`: edit allowed/default model policies
    for Providers, Provider Skills, and Standalone Skills.
  - `provider_management.manage_permissions`: delegate these permissions in
    **Role Management**.

Model candidate search (`/api/provider-management/model-options`) returns only
non-secret metadata (`model_ref`, provider, model ID, capabilities, status) so
operators configuring model routing never receive raw API keys.
