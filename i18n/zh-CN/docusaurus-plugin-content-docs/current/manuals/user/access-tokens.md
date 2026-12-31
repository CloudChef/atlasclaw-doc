---
title: 访问令牌
description: 自助创建和管理个人 AtlasClaw API 访问令牌。
sidebar_position: 4
---

# 访问令牌

所有活跃的交互登录用户均可在独立的**访问令牌（Access Tokens）**页面（`/account/tokens`，从右上角个人头像下拉菜单进入）自助创建、查看和撤销自己的 AtlasClaw 访问令牌。

访问令牌用于让外部脚本、CI/CD 流水线、CMDB 工具或 API 客户端向 **AtlasClaw 平台本身**认证。`/account/tokens` 页面同时承载**API 访问令牌**与 **Provider Tokens** 两张卡片，两者用途相互独立：[Provider Token](/manuals/user/provider-tokens) 用于保存访问上游外部系统的个人凭据。

## 创建、查看与撤销 {#manage-tokens}

1. 从个人下拉菜单进入**访问令牌**（`/account/tokens`）。
2. 输入便于识别的名称（例如 `cmdb-version-review` 或 `approval-automation`）并创建。
3. 立即复制明文令牌：系统仅在创建时展示一次明文，服务端只保存加密摘要。
4. 不再使用或怀疑泄露时可随时撤销，撤销立即生效并保留非敏感审计记录。

出于安全约束，使用 API 令牌认证的请求不能再创建、列出或撤销访问令牌，令牌管理必须通过交互登录会话完成。

## 支持的调用场景 {#supported-call-surfaces}

在请求头中携带 `Authorization: Bearer <token>`：

- **扩展 Provider HTTP API**（例如 `POST /api/providers/ops-advisory/default/version-reviews`）：按令牌所属用户的当前角色与 Provider 操作权限执行。
- **直接技能执行**（`POST /api/skills/execute`）：以本人身份和个人 Provider 绑定执行已授权技能。
- **个人身份 Webhook 派发**（`POST /api/webhook/dispatch`）：按用户自身权限与个人 Provider 凭据触发已授权的 Provider Markdown 技能。与系统密钥（`X-AtlasClaw-SK`）模式不同，个人访问令牌**禁止**指定 `robot_profile`（传入 `args.robot_profile` 会返回 `403`）。

## 权限与轮换规则 {#permission-rules}

- 每次请求均实时检查令牌所有者的有效角色、Provider 实例授权及全局启停状态。
- 角色变更、账号停用或令牌撤销对后续请求立即生效。
- 轮换令牌时，先通过交互会话创建新令牌，更新并验证调用方正常后再撤销旧令牌。
- 切勿将访问令牌粘贴到聊天输入框或提交至代码仓库。
