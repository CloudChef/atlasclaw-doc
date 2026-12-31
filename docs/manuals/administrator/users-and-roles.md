---
title: Users and Roles
description: Manage workspace users, built-in roles, and permissions.
sidebar_position: 2
---

# Users and Roles

AtlasClaw uses workspace roles for management permissions. Runtime provider
actions still execute under the authenticated user's real upstream identity.

## Built-In Roles {#built-in-roles}

| Role | Identifier | Purpose |
| --- | --- | --- |
| Platform Admin | `admin` | Full administrative access to workspace configuration and access control. |
| General User | `user` | Default collaborator role with runtime access to registered skills, provider instances, and channel types. |
| Viewer | `viewer` | Read-only role for audit and oversight workflows. |

## User Management {#user-management}

Administrators can create users, edit profiles, change authentication type,
activate or deactivate accounts, assign roles, and delete users other than
themselves.

For local-auth users, profile and password lifecycle is managed in AtlasClaw.
For federated or host-cookie users, AtlasClaw stores the workspace profile and
role mapping, while the upstream identity system remains responsible for login
credentials and identity assurance.

Before deleting or deactivating a user, check whether the account owns active
channel connections, provider tokens, or sessions that other teams expect to
audit. User-owned runtime data should be handled according to your retention
policy.

## Permission Model {#permission-model}

Permissions are grouped by module:

- `users`
- `roles`
- `channels`
- `tokens`
- `agent_configs`
- `provider_configs`
- `provider_management` (`view`, `enable_disable`, `configure_models`, `manage_permissions`)
- `model_configs`
- `skills`
- `providers` (instance access plus declared provider extension `operation_permissions` and `role_resource_scope` assignments)

Use custom roles when an operator needs access to one module without full admin
privileges.

## Provider Extension Operations and Resource Scopes {#provider-extension-permissions}

Extension providers can declare fine-grained operation toggles
(`runtime.operation_permissions`) and role-scoped resource assignment endpoints
(`runtime.role_resource_scope`) in `provider.schema.json`. **Role Management**
renders these controls dynamically using the active UI locale—even for
credential-less extension-only providers—so administrators can grant specific
provider capabilities (such as running an advisory check, maintaining a shared
library, or viewing system audit logs) and assign shared resources per role
without custom Core UI code.

Runtime authorization refreshes emit structured logs through the initialized
runtime authorization logger so permission refresh failures remain observable
during troubleshooting.

## Built-In Role Behavior {#built-in-role-behavior}

The built-in `admin` and `user` roles are system-managed. Their metadata is
read-only. Runtime access modules for skills, providers, and channels are
initialized from the registered catalogs so administrators can decide which
skills, provider instances, and channel types users can actually run.

Do not model a custom access policy by trying to turn the built-in Standard
User role into an administrator or a locked-down viewer. Create a custom role
instead.

## Creating a Custom Role {#creating-a-custom-role}

Use a custom role when a group needs a clear operational responsibility, for
example model-configuration operators, provider administrators, or user
managers.

1. Choose a stable `identifier`. Identifiers cannot be changed after creation.
2. Grant only the module permissions needed for the role.
3. Add skill permissions for the skills the role should use.
4. Add provider runtime access if the role should execute provider-backed skills.
5. Add channel access for every IM channel type the role should manage.
6. Assign the role to a test user and verify the UI and chat runtime behavior.

## Permission Examples {#permission-examples}

| Need | Permissions to consider |
| --- | --- |
| Manage users but not models | `users.view`, `users.create`, `users.edit`, `users.assign_roles` |
| Operate provider instances | `provider_configs.view`, `provider_configs.create`, `provider_configs.edit` |
| Grant provider runtime access | `providers.manage_permissions` plus provider permission entries |
| Manage model endpoints | `model_configs.view`, `model_configs.create`, `model_configs.edit`, `model_configs.delete` |
| Allow personal channel setup | `channels.channel_permissions` entries for the allowed channel types |

## Troubleshooting Access {#troubleshooting-access}

When a user can see a skill but cannot complete a provider-backed request,
check these layers:

1. The role has the skill enabled.
2. The role has access to the target provider instance.
3. The role has access to the IM channel type when the request comes from IM.
4. The user has valid provider-native credentials when the provider requires
   per-user authentication.

## Newly Registered Providers

Built-in role refresh adds missing provider-instance permissions to the standard `user` role. Existing explicit allow and deny settings are preserved. Review provider permissions after installing an integration; synchronization does not replace administrator-managed authorization decisions.
