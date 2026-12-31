---
title: 升级和备份
description: 安全升级 AtlasClaw 并保留 workspace 数据。
sidebar_position: 5
---

# 升级和备份

## 升级前 {#before-upgrading}

备份：

- `atlasclaw.json`
- workspace 目录
- 数据库
- Provider 仓库
- 部署系统中的环境变量定义（`atlasclaw.env` / `.env`）

## 升级步骤 {#upgrade-steps}

1. 停止服务。
2. 更新 AtlasClaw Core 到目标版本。
3. 如依赖变更，重新安装依赖。
4. 配置必填安全密钥并执行数据库迁移。
5. 如从 v1.1 之前版本升级且存在旧默认密钥加密记录，执行密文重加密迁移。
6. 如在 MySQL / HA 环境启用声明了 `dbschema.json` 的 Provider，执行 `provider_db_init.py`。
7. 启动服务。
8. 验证登录、`/api/health`（`model_ready`）、对话、图片与文档附件、会话、模型配置与真实用量统计、Provider 管理、Provider 实例、访问令牌和渠道连接。

## Provider 兼容性 {#provider-compatibility}

Provider 包单独升级。升级后请重新核对 Provider schema、显式启用配置（`requires_config_entry`）、数据库声明（`dbschema.json`）、技能元数据和认证模式。

## 升级到 v1.1 {#upgrading-to-v1-1}

### 1. 必填安全密钥（破坏性变更）

AtlasClaw v1.1 已移除硬编码默认 JWT 密钥（`atlasclaw-dev-secret`）和默认加密密钥（`DEFAULT_ENCRYPTION_KEY`）：

- 所有非匿名认证模式均必须提供非空的 `ATLASCLAW_JWT_SECRET`（或 `auth.jwt.secret_key`）。认证中间件初始化出错时将 fail-closed，不再静默关闭鉴权。
- 运行环境必须提供有效的 `ATLASCLAW_ENCRYPTION_KEY`（建议保存在 `0600` 权限的 `atlasclaw.env` 中），Core 会在启动阶段、数据库初始化前强制校验。
- Webhook 密钥解析会对未展开的 `${...}` 占位符、未设置的大写环境变量名及已知示例密钥 fail-closed。

如果旧库中的 `tokens`、`model_configs`、`service_provider_configs` 或 `channels` 表仍存在使用历史内置默认密钥加密的密文，请先在单事务内完成重加密迁移再启动 v1.1：

```bash
# 只读检查是否存在旧默认密钥密文
python -m app.atlasclaw.db.reencrypt_secrets --check

# 使用新配置的 ATLASCLAW_ENCRYPTION_KEY 重加密
python -m app.atlasclaw.db.reencrypt_secrets --apply
```

### 2. 数据库迁移（`013` – `018`）

MySQL / 高可用集群部署在启动应用节点前，由部署初始化机执行一次 `alembic upgrade head`（单节点 SQLite 会在启动时自动建表）：

| 迁移版本 | 用途 |
| --- | --- |
| `013` | 为 `chat_attachments` 增加文档附件元数据列（`kind`、`extension`、`metadata_json`）。 |
| `014` | 创建 `model_usage` 表，记录私有、厂商无关的真实模型调用与 Token 用量统计。 |
| `015` | 创建 `capability_model_policies` 表，持久化 Provider 管理的全局启停与三层模型路由策略。 |
| `016` | 创建 `extension_cache_entries` 表，提供扩展 Provider 跨节点共享数据库缓存。 |
| `017` | 将 `model_configs.api_key` 从 `VARCHAR(500)` 扩容为 `TEXT` 以容纳加密凭据。 |
| `018` | 创建 `user_provider_configs` 表，以 AES-256-GCM 加密持久化用户级 Provider Token（旧 `user_setting.json` 保留为只读回退，数据库记录优先）。 |

### 3. 扩展型 Provider 与核心托管存储 {#provider-extension-cache-and-host-api-1-1}

- **共享缓存扩展 Provider**（如 [Ops Advisory](/provider-integration/ops-advisory/overview)）：确保已执行迁移 `016`，在**模型管理 / Provider 管理**中绑定可用模型（原生联网搜索可选，无联网能力时自动回退），并在**角色管理**中开放对应操作权限。
- **核心托管关系数据库 Provider**（声明了 `dbschema.json` 的包，如 [文档智鉴（文件审核）](/provider-integration/audit-report/overview)）：MySQL / HA 部署在启动节点前执行一次核心 Provider 表初始化：

  ```bash
  python scripts/provider_db_init.py --config atlasclaw.json
  ```

  如需迁移历史 Provider SQLite 数据，请在停止写入状态下按 [Provider 数据库迁移手册](https://github.com/CloudChef/atlasclaw/blob/main/docs/provider-db-migration-runbook.md) 使用 `scripts/provider_db_migrate.py` 依次完成 `--inventory`、`--dry-run`、导入、`--verify` 与 `--activate`。
- **Opt-in 显式启用包**：声明了 `catalog.requires_config_entry: true` 的扩展包默认不加载，需在 `atlasclaw.json` 的 `service_providers` 中显式配置后重启。

### 4. 升级后核验清单

1. `/api/health` 返回 `status: "healthy"` 以及符合预期的 `model_ready` 和 `active_model_count`。
2. 已有模型配置可正常解密并通过**测试连接**（`/models`），Token Management 显示真实调用统计。
3. **Provider 管理**（`/admin/providers`）正确展示 Provider 启停与模型路由策略。
4. 个人访问令牌可在 `/account/tokens` 自助创建/撤销，用户 Provider Token 保存后进入加密数据库表。
5. 嵌入式 `host_cookie` 场景下，内嵌页面已与独立本地 JWT 登录会话隔离。

## 升级到 v1.0.1

最终的 `v1.0.1` 标签指向 `1838dec1f60edf5d5a9ca96f0262a6071730d57d`，已包含 Docker 发布修复。

```bash
docker pull registry.cn-shanghai.aliyuncs.com/atlasclaw/atlasclaw:v1.0.1
```

- 执行访问令牌迁移 `011` 和聊天附件迁移 `012`。
- 更新依赖，并按 Python 3.14.10 配置重新构建原生包或容器镜像。
- 将回复语言模式值替换为具体语言区域值、`null`，或省略字段；部署时包含共享的回复语言 JSON 提示词资源。
- 使用图片分析前，在兼容模型上明确启用 `capabilities.vision`。
- 五个迁移中的时间戳默认值现使用 `CURRENT_TIMESTAMP`。已完成的迁移不会自动重新执行；失败迁移遗留的表需要在重试前检查，不会自动删除。

参阅 [v1.0.1 完整发布说明](https://github.com/CloudChef/atlasclaw/releases/tag/v1.0.1)。
