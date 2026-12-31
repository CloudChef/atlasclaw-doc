---
title: 认证和 RBAC
description: 认证、影子用户、角色和权限控制。
sidebar_position: 2
---

# 认证和 RBAC

AtlasClaw 区分认证和 workspace 授权。

## 认证 {#authentication}

认证从本地登录、Host Cookie、OIDC、SSO 或其他 Provider 中解析当前用户。运行时会得到包含用户 ID、显示名、租户、角色、Token、Provider subject 和认证类型的 `UserInfo`。

认证回答“请求是谁发起的”。它不会自动授予管理员权限。认证完成后，AtlasClaw 解析 workspace 角色并计算有效权限。

## 影子用户 {#shadow-users}

外部身份可以映射为内部影子用户，使会话、记忆和用户设置在外部身份系统之外保持稳定。

## Workspace 授权 {#workspace-authorization}

Workspace 角色授予管理权限，例如 `users.view`、`roles.edit`、`channels.module_permissions.manage_permissions` 或 `model_configs.delete`。

Provider 运行时操作仍然继承认证用户在上游系统中的访问权。AtlasClaw 不能用 workspace 管理员身份绕过 Provider 侧 RBAC。

## 有效权限 {#effective-permissions}

用户拥有多个角色时会合并权限。布尔权限采用 OR 语义。Skill、Provider 实例和 Channel 类型等运行时访问条目使用正向授权：至少一个活跃角色显式允许时，用户才有访问权。

Skill 权限使用逐 Skill 条目表示。Provider 运行时权限使用 Provider 类型加实例名表示。Channel 运行时权限使用 Channel 类型表示，因此角色可以分别控制 Skill、Provider 实例和 IM Channel。

## 内置角色规则 {#built-in-role-rules}

内置 `admin` 和 `user` 角色由系统管理。其元数据只读。Skill、Provider 和 Channel 等运行时访问模块基于已注册目录初始化，之后可用于控制实际开放的能力。

## 会话安全与加固机制 {#session-security-and-hardening}

- **强制外部密钥**：非匿名认证模式要求非空 JWT 密钥（`ATLASCLAW_JWT_SECRET`），启动阶段数据库初始化前强制校验 `ATLASCLAW_ENCRYPTION_KEY`；认证中间件初始化异常时 fail-closed，不会静默降级为无认证。
- **本地会话滑动续期**：活跃本地会话自动续期并与同源 Provider 扩展 iframe 同步凭证，同时保留版本化静态资源的私有缓存；过期 JWT Cookie 不会阻断重新登录或 `host_cookie` 回退。
- **嵌入式 `host_cookie` 隔离**：内嵌请求忽略独立登录产生的本地 JWT Cookie，鉴权失败返回内联 `403`（`Cache-Control: no-store`）而非 `302` 登录跳转；非默认租户的 `host_cookie` 用户名按 `<tenant>:<subject>` 隔离防冲突。
- **用户自助访问令牌**：所有活跃交互用户均可在 `/account/tokens` 创建仅存摘要的个人令牌，用于扩展 API、`/api/skills/execute` 与 `/api/webhook/dispatch`（严格遵循本人权限，禁止指定 `robot_profile`）。
- **传输与重定向防护**：登录重定向仅允许单前导 `/` 路径以防 DOM XSS/开放重定向；WebSocket 与 Gateway 在启用认证时强制校验 `auth_token`；OAuth/OIDC 日志不记录原始 Token 或 UserInfo 响应体。

## 执行检查点 {#request-enforcement-points}

| 层级 | 示例 |
| --- | --- |
| API 路由 | `agent_configs.create`、`roles.edit`、`model_configs.delete`、`provider_management.configure_models` |
| UI 导航 | 根据模块 view 与 Provider 权限显示或隐藏管理页及扩展导航页。 |
| Skill Registry | 只向 Agent 暴露启用且授权的 Skill。 |
| Provider Registry | 只暴露全局启用且用户有权访问的 Provider 实例。 |
| Provider 扩展 API | 校验实例访问权及声明的 `required_operation`（`runtime.operation_permissions`）。 |
| Channel Registry | 只暴露用户可访问的 Channel 类型。 |
| Provider API | 执行上游系统自己的 RBAC。 |
