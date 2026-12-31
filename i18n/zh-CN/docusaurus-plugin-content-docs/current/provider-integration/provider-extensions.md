---
title: Provider 扩展平台能力
description: 基于 AtlasClaw UI 扩展、HTTP 运行时、Agent Host、模型桥接、集群共享缓存与核心托管存储构建完整企业级 Provider 应用。
sidebar_position: 3
---

# Provider 扩展平台能力

除了对话型 Skill，AtlasClaw Core 还提供版本化的 **Provider 扩展标准（Extension Standard v1 / Host API 1.1）**。业务 Provider 可以在不引入 Core 内部代码、不重复建设登录鉴权、RBAC 权限或模型网关的前提下，交付完整的企业级业务应用——包括左侧导航工作台、HTTP API、多模态模型编排、集群共享缓存、核心托管关系数据库与角色级细粒度授权。

[Ops Advisory](/provider-integration/ops-advisory/overview) 与 [文档智鉴（文件审核）](/provider-integration/audit-report/overview) 均完全构建在这套通用平台契约之上。

## 平台通用扩展能力总览 {#extension-surfaces}

| 平台能力 | 契约声明 | Core 负责 | Provider 负责 |
| --- | --- | --- | --- |
| **UI 扩展工作台** | `provider.schema.json` → `extensions.ui` | 左侧导航入口、`/ext/{provider_type}/{nav_id}` 路由、认证与权限拦截、同源 iframe 沙箱与静态资源托管 | `ui/` 下自包含前端页面、业务交互、本地化与相对路径资源加载 |
| **后端 HTTP 运行时** | `runtime-api.json` + `api/` | 自动挂载 `/api/providers/{type}/{instance}/{path}`、认证、RBAC、`required_operation`、最高 256 MiB 请求体限制与标准错误信封 | 异步 Python 处理函数、业务校验与 JSON / 二进制响应输出 |
| **Provider Agent Host** | `context.host.agent` | 固定 Skill 执行（`run_skill` / `start_run`）、隐藏 `provider-*` 内部会话、可回放事件流与产物收集 | 提示词编排、任务跟踪与产物保留 |
| **核心托管模型桥接** | `context.run_text`、`context.run_visual`、`context.run_grounded_text` | 全局 Provider/Skill 模型路由、凭据热刷新、视觉/联网能力校验与真实用量统计 | 阶段提示词、结构化输出校验与业务判定 |
| **集群共享缓存** | `extensions.cache.namespaces` + `context.host.cache` | 数据库共享缓存表 `extension_cache_entries`（迁移 `016`）、命名空间隔离与跨节点租约防击穿 | 规范化缓存键、领域有效性判断与 TTL 策略 |
| **核心托管关系存储** | `dbschema.json` + `context.host.db` | 数据库连接池、防冲突物理表克隆、事务、ACL 鉴权、增量迁移与迁移台账 | 声明式 `TABLES` 定义、资源 ACL 规则与业务仓储适配 |
| **角色级细粒度授权** | `runtime.operation_permissions` 与 `runtime.role_resource_scope` | 在角色管理中动态渲染本地化操作开关与资源分配面板、运行时强校验 | 声明操作 ID、文案与资源授权端点 |

## 1. 激活模式：自动默认 vs. 显式 Opt-in {#activation-models}

Provider 可在 `provider.schema.json → catalog` 中声明自身激活方式：

- **标准外部系统 Provider**：需要在 `service_providers`（或管理界面）配置外部系统地址和凭据实例。
- **免配置扩展 Provider（`extension_only: true`）**：不依赖外部租户凭据，安装后自动暴露内置 `default` 实例（如 [Ops Advisory](/provider-integration/ops-advisory/overview)）。
- **显式 Opt-in 扩展包（`requires_config_entry: true`）**：默认处于未启用状态，即使已放入 `providers_root` 也不会自动加载；管理员必须在 `atlasclaw.json` 的 `service_providers` 下显式声明配置并重启服务后才会加载其 UI、API 与 Skill（如 [文档智鉴（文件审核）](/provider-integration/audit-report/overview)）。停用不会删除已有数据库记录或角色授权。

## 2. UI 扩展与 iframe 通信桥 {#ui-extensions}

在 `provider.schema.json → extensions.ui.nav` 中声明导航项：

```json
{
  "extensions": {
    "version": 1,
    "requires": { "host": ">=1.0 <2.0" },
    "ui": {
      "assets_root": "ui",
      "nav": [
        {
          "id": "workspace",
          "title": { "en-US": "Workspace", "zh-CN": "工作台" },
          "icon_path": "assets/icon.svg",
          "entry": "index.html",
          "access": "user",
          "layout": "full",
          "order": 10
        }
      ]
    }
  }
}
```

- **发现与路由**：Core 通过 `GET /api/ui/extensions` 返回当前用户有权访问的导航项，按 `order` 渲染在左侧菜单栏，并挂载于 `/ext/{provider_type}/{nav_id}`。
- **安全静态资源托管**：`/api/ui/extensions/{provider_type}/{nav_id}/{path}` 严格限制在 `assets_root` 内，拦截路径穿越与符号链接，实施 MIME 白名单、`X-Content-Type-Options: nosniff`、`Content-Security-Policy: frame-ancestors 'self'`，对 HTML 设置 `no-store` 并保留版本化静态资源的私有缓存。
- **同源沙箱 iframe 与协议**：使用同源沙箱（`allow-scripts allow-forms allow-same-origin allow-popups allow-popups-to-escape-sandbox allow-modals allow-downloads`）支持携带 Cookie 调用同源后端 API，同时禁止顶层跳转。
  - 父页 → iframe：`atlasclaw:init`（语言、主题、`basePath`、Provider 信息、用户摘要）、`atlasclaw:locale`、`atlasclaw:theme`。
  - iframe → 父页：`atlasclaw:ready`、`atlasclaw:title`、`atlasclaw:toast`、`atlasclaw:navigate`、`atlasclaw:resize`、`atlasclaw:close`。
  - 活跃本地登录会话自动滑动续期，并与同源扩展 iframe 同步凭证。

## 3. 后端 HTTP 运行时（`runtime-api.json`） {#backend-http-runtime}

Provider 通过 `runtime-api.json` 将异步 Python 处理函数暴露为 `/api/providers/{provider_type}/{instance}/{path}`：

- 支持 `GET`、`POST`、`PUT`、`PATCH`、`DELETE`、路径参数 `{param}`、`capability`、`access`（`user`/`admin`）以及由 Core 自动校验的 `required_operation`。
- 支持 JSON 与二进制/HTML 响应（`response: "binary"`）、单请求体最高 **256 MiB**（默认 32 MiB）及统一错误信封（`{ "detail": { "code": "...", "message": "..." } }`）。
- 处理函数接收 `(request, context: ProviderHttpContext)`，可直接读取 `provider_config`、`user_id`、`tenant_id`、`effective_role_ids`、`allowed_operations`、`host` 与模型桥接方法，但永远不会接触原始模型 API Key。

## 4. Provider Agent Host（`context.host.agent`） {#provider-agent-host}

Provider 后端需要调用 Agent 或特定 Skill 时，通过 `context.host.agent` 获得标准编排能力：

- **确定性 Skill 固定**：`run_skill(skill_id=...)` / `start_run(skills=[...])` 强制路由至已授权目标 Skill，缺失或无权限时立即以 `skill_unavailable` 失败，不会静默回退到无关能力。
- **隐藏内部会话**：`ephemeral`（默认）或 `persistent` 会话自动添加 `provider-{provider_type}-` 前缀，并从 `GET /api/sessions` 过滤，不污染用户个人聊天列表。
- **权限继承与产物收集**：严格以当前认证用户身份执行，提供可回放的 `ProviderRunEvent` 进度流，并将声明的下载产物收集至 `host.data_dir/runs/{run_id}/`。

## 5. 核心托管模型桥接与 `provider_context` {#model-bridges}

Provider 后台任务与进程内工具均通过 Core 托管桥接访问大模型，统一受 [Provider 管理](/manuals/administrator/provider-management) 模型路由约束并计入 `model_usage` 统计：

- **`context.run_text(...)`**：直接文本推理桥接，支持传入所属 `skill_id`、可选 `stream=False`、选择性 `reasoning_effort` 以及可选流式进度回调（仅汇报进度，不向遥测暴露原始文本内容）。
- **`context.run_visual(...)`**：支持单图或有序多图视觉调用（`images=[{"data", "media_type", "identifier"}, ...]`），自动附加图片标签并强制校验模型 `capabilities.vision`，截断或报错响应均 fail-closed。
- **`context.run_grounded_text(...)`（Host API 1.1）**：支持厂商原生联网搜索的推理桥接；`require_web_search=True`（默认）时强制校验完成实时检索，`require_web_search=False` 时若绑定模型不支持原生联网则优雅回退为普通补全（`result.grounded = False`）。
- **`check_model_binding`**：无需冷启动 Agent 实例即可轻量校验模型绑定是否就绪。
- **进程内 Skill 注入 `provider_context`（Host API 1.1）**：Provider 进程内 Skill 工具（`file.py:callable`）声明 `provider_context` 参数即可获得与 HTTP 路由相同的 `ProviderHttpContext`，让聊天 Skill 与 HTTP API 共享同一套后端服务逻辑。

## 6. 集群共享数据库缓存（`host.cache`） {#shared-cache}

在 `extensions.cache.namespaces` 中声明命名空间即可使用基于 `extension_cache_entries`（迁移 `016`）的跨节点共享缓存：

- Core 按 `<provider_type>:<namespace>` 隔离各 Provider 缓存，按声明的 `default_ttl`（秒或 `null` 表示无固定过期时间）与数据库时钟管理有效期。
- 提供分布式租约原语（`lookup`、`claim`、`renew`、`release`、`store`、`put`、`invalidate`），多节点并发访问同一未命中键时仅由持有租约的节点执行刷新，避免重复消耗模型调用。
- 共享缓存跨用户、跨租户生效，**仅可缓存与用户无关的公开数据**，严禁缓存私有或租户隔离信息。

## 7. 核心托管关系存储（`dbschema.json`） {#managed-storage}

需要结构化关系数据库的 Provider 只需提供 `dbschema.json` 并导出 `TABLES: Mapping[str, sqlalchemy.Table]`，无需自建数据库引擎或依赖 Core ORM：

- **防冲突隔离托管**：Core 校验并克隆物理表，自动注入可信 namespace、tenant 与 owner 字段，并统一执行行级及共享角色 ACL 策略。
- **安全异步接口（`context.host.db`）**：提供 `query`、`count`、`get`、`create`、`update`、`delete`、`compare_and_update` 与 `transaction`，过滤条件限定为声明式字段算子（`eq`、`in`、`contains`、`is_null`），不暴露任意 SQL 拼接；遇到 SQLite 锁忙或 MySQL 死锁回滚时抛出 `ProviderStorageConflict` 供调用方安全重试。
- **声明式增量迁移与初始化**：支持 `add_column`、`create_index`、`create_table`、`widen_text_column`（`LONGTEXT`）增量演进，未声明漂移 fail-closed。MySQL / HA 部署在启动节点前执行 `python scripts/provider_db_init.py --config atlasclaw.json`，历史 SQLite 迁移通过 `scripts/provider_db_migrate.py` 完成带校验和台账的受控切换。
- **能力令牌保护的 HTTP CRUD 适配**：受信任后端可通过短期 `db.issue_http_capability(resource, actions)` 令牌（请求头 `X-AtlasClaw-Storage-Capability`）调用 `/api/providers/{provider_type}/{provider_instance}/storage/{resource}`。

## 8. 角色级操作权限与资源范围授权 {#role-scoped-extensions}

在 `provider.schema.json` 中声明 `runtime.operation_permissions` 与可选的 `runtime.role_resource_scope` 后，Core **角色管理**会自动按当前语言渲染操作开关与分页资源分配面板。HTTP 路由按 `required_operation` 自动校验，聊天工具通过 `context.host.require_operation(...)` 强制检查。

完整底层协议参见 [Core Provider Extension Standard](https://github.com/CloudChef/atlasclaw/blob/main/docs/PROVIDER-EXTENSION-STANDARD.md) 与 [Provider 数据库迁移手册](https://github.com/CloudChef/atlasclaw/blob/main/docs/provider-db-migration-runbook.md)。
