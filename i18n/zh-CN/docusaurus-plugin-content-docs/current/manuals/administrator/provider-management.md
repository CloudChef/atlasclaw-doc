---
title: Provider 管理
description: 全局启停 Provider 实例，并为 Provider 与 Skill 绑定模型策略。
sidebar_position: 5
---

# Provider 管理

**Provider 管理**（`/admin/providers`）为管理员提供独立的业务控制面，用于**全局启停 Provider 实例**以及配置**能力级模型路由**，所有变更热生效，无需编辑配置文件或重启服务。

## 可配置能力 {#what-you-can-configure}

- **全局启停 Provider 实例**：按实例粒度启用或停用业务 Provider。停用会阻止新任务进入并隐藏其扩展导航入口，但不会卸载模块或删除已有数据；已接收的在途任务仍按原运行上下文继续完成。
- **三层模型路由策略**：分别配置可用模型范围与默认模型：

| 配置对象 | 唯一身份 | 可选模型来源 | 未显式配置时的默认继承 |
| --- | --- | --- | --- |
| Provider 实例 | `provider_type` + `instance_name` | 平台已配置的可用模型 | 平台默认模型 |
| Provider 下属 Skill | `provider_type` + `instance_name` + 完整 `skill_id` | 所属 Provider 允许的模型子集 | 继承所属 Provider |
| 独立 Skill | 完整 `skill_id` | 平台已配置的可用模型 | 平台默认模型 |

## 路由与跨模型阶段交接规则 {#routing-and-stage-handoff}

- **Core 统一决定模型**：模型路由由 Core 的 `ModelBindingResolver` 根据数据库 `capability_model_policies`（迁移 `015`）确定性解析；普通用户与 LLM 均无法越权指定或逃逸允许范围。
- **按声明能力过滤**：在允许范围内优先选择默认模型，并按真实输入所需能力（例如视觉调用所需的 `capabilities.vision`）过滤候选；若范围内无满足能力的可用模型，将返回明确配置错误，不会越界回退到平台其他模型。
- **跨模型阶段交接**：当协调阶段调用绑定了不同模型的 Skill 时，Core 通过独立执行阶段切换模型并保留共享任务上下文、工具结果与文件产物；内部阶段会话不会混入 `/api/sessions` 用户会话列表。
- **后台 Provider 桥接同步生效**：Provider HTTP 路由中的 `context.run_text`、`context.run_visual`、`context.run_grounded_text` 以及 `ProviderAgentHost` 均遵循同一套全局策略，并实时读取轮换后的最新模型凭据。

## 并发保护与权限治理 {#concurrency-and-governance}

- 策略保存采用乐观锁（`revision`），并发修改返回 `409 Conflict` 提示刷新，避免互相覆盖。
- 从 Provider 移除已被下属 Skill 显式引用的模型时，服务端会返回受影响的 Skill 列表，拒绝静默改写。
- 独立管理权限模块 `provider_management` 包含：
  - `provider_management.view`：查看 `/admin/providers` 菜单、启停状态与模型策略。
  - `provider_management.enable_disable`：启用或停用 Provider 实例。
  - `provider_management.configure_models`：为 Provider、下属 Skill 和独立 Skill 配置可用模型与默认模型。
  - `provider_management.manage_permissions`：在**角色管理**中分配上述管理权限。

候选模型查询接口（`/api/provider-management/model-options`）仅返回脱敏后的模型元数据（引用 ID、服务商、模型 ID、能力与状态），不暴露任何 API Key。
