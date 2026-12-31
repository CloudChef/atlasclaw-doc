---
title: Channels
description: Channel runtime, supported handlers, and user-owned connections.
sidebar_position: 7
---

# Channels

Channels connect AtlasClaw to web, API, webhook, and IM entry points.

## Channel Types {#channel-types}

Current handlers include:

- DingTalk
- Feishu/Lark
- WeCom
- REST
- WebSocket
- SSE

Planned or UI-only channel cards must not be documented as available runtime
handlers unless the backend exposes them through the channel registry.

## User Ownership {#user-ownership}

Channel connections are stored per user, keyed by the database user's primary
key (`db_user.id`) for consistent foreign-key integrity across both local and
external accounts, while inbound execution resolves local runtime workspaces
back to the user's workspace identity. Before sending a placeholder
acknowledgement on an inbound message, Core verifies the channel owner's active
account status and effective channel permissions; in HA startup, connections
owned by deactivated users are filtered out.

Each channel connection has a channel type, display name, enabled flag,
configuration payload, runtime state, and timestamps. Long-connection handlers
establish persistent connections (and WeCom configuration validation reuses an
already-healthy live WebSocket connection so validation never kicks an active
session offline). Webhook-style handlers validate endpoint configuration and
process inbound or outbound messages according to their mode.

## Connection Lifecycle {#connection-lifecycle}

The channel catalog is filtered by the current user's effective role
permissions. A user can list a channel type, fetch its schema, create a
connection, validate config, verify a saved connection, enable or disable it,
edit it, and delete it only when at least one active role has an allowed
`channels.channel_permissions` entry for that channel type.

`include_all=true` on the channel catalog is a governance view. It is available
only to users who can manage role permissions or channel permissions.

## HA Node Ownership {#ha-node-ownership}

In HA mode, a Channel connection has a runtime owner node. New connections are
assigned to the node serving the user's sticky session. Historical connections
without an owner are assigned for that user on the first Channel API request;
enabled connections are then started only on the assigned node.

HA accepts only connection modes identified by the registered Handler as
long-connection modes. Webhook modes are rejected in HA even if that Handler
supports webhooks in standalone mode. AtlasClaw does not automatically move a
Channel to another node after a permanent owner-node failure; operators must
restore the node or follow a deployment-specific, manually controlled recovery
procedure.

Channel API calls fail closed when the current sticky node does not match the
recorded owner. Keep the user's Channel management traffic and persistent
connection lifecycle on the same node.

## Message Model {#message-model}

Inbound messages normalize external events into common fields such as
`message_id`, `sender_id`, `sender_name`, `chat_id`, `channel_type`, `content`,
`content_type`, `thread_id`, metadata, and timestamp. Outbound messages carry
the target chat, content, optional thread information, and metadata.

This model lets the agent runtime treat web chat, IM messages, and API-triggered
messages consistently while still allowing channel handlers to manage their own
platform-specific details.

## Operational Checks {#operational-checks}

- Confirm the user owns the channel connection being edited.
- Validate required fields before enabling a connection.
- Prefer HTTPS webhook endpoints.
- Disable unused long-connection channels to reduce background load.
- Keep provider tokens separate from channel credentials.
