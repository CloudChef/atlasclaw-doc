---
title: Ops Advisory Provider
description: 通过 AtlasClaw 对话或 API 核查操作系统与软件版本的厂商支持周期及 High/Critical 高危漏洞公告。
sidebar_position: 1
---

# Ops Advisory Provider

Ops Advisory 帮助运维团队、架构师和管理员快速确认任意操作系统或软件版本的两个核心问题：

1. **当前版本是否仍在厂商支持期内，何时停止支持（EOL）？**（支持区分标准/社区支持与付费扩展计划，例如 RHEL 标准版与 EUS、Spring Boot 社区版与商业版。）
2. **该版本是否存在公开的 High / Critical 级别安全漏洞公告（CVE）？**

它提供两种入口，底层共用同一套核查流程与集群缓存：

- **对话交互**：普通用户在 AtlasClaw 对话框中直接用自然语言提问，或输入 `/` 选择 `/default.version-review`。
- **外部系统集成 API**：CMDB、资产巡检脚本或合规流水线可通过 Bearer Token 调用 `POST /api/providers/ops-advisory/default/version-reviews`。

## 适用读者 {#audience}

- **普通用户（运维 / 安全 / 架构师）**：在对话中批量核查 OS 和中间件版本清单，读懂生命周期与漏洞结论。
- **管理员与运维人员**：在部署环境中启用 Ops Advisory、配置模型绑定（可选联网搜索）、配置角色权限，以及对接外部资产系统。

---

## 在对话中使用 {#using-in-chat}

管理员为您的角色开通权限后，可以直接在聊天框提问，或输入 `/` 选择 `/default.version-review`。

### 常见提问示例

- **批量核查版本支持周期**：
  > 「帮我核查 Ubuntu 22.04、MySQL 8.4 LTS、Python 3.8 和 Tomcat 9 的支持状态与停服时间。」
- **同时核查支持周期与高危漏洞**：
  > 「检查 Ubuntu 22.04 上的 OpenSSL 3.0.2-0ubuntu1.15 和 Windows Server 2019 是否停服，以及有没有 High/Critical CVE。」
- **区分标准支持、扩展支持与不同架构**：
  > 「分别核查 RHEL 9.4 标准版和 EUS（x86_64 与 arm64），以及 Spring Boot 2.7 社区版与商业版的支持状态。」

### 获得准确结果的建议

- **提供完整版本号**：已知小版本、LTS 标识或系统包构建号时尽量写全（如 `MySQL 8.4 LTS`、`3.0.2-0ubuntu1.15`、`Windows 11 23H2`）。
- **明确已购支持计划**：如果客户购买了扩展或商业支持（如 RHEL EUS、Oracle 商业支持、Spring Commercial），请在提问中说明，结果将按该计划判定。
- **区分 CPU 架构**：系统会自动规范化常见架构别名（`amd64`/`x86_64`、`aarch64`/`arm64`），不同架构的生命周期会分开评估与缓存。
- **仅提供公开版本信息**：请勿在清单中粘贴主机名、客户名称、账号密码或私有订阅号——核查缓存按公开版本标识在平台内共享复用。

### 如何解读返回结果 {#understanding-results}

| 支持状态 | 业务含义 |
| --- | --- |
| **支持中（`supported`）** | 截至当天，该版本的标准/默认支持（或您明确指定的支持计划）仍在有效期内。 |
| **有条件支持（`conditional`）** | 标准/默认支持已经结束，但厂商仍提供付费或扩展支持，且本次未指定具体支持计划；需确认实际是否采购了扩展支持。 |
| **已结束（`ended`）** | 所有适用的安全维护（或您指定的支持计划）均已到期，建议制定升级计划。 |
| **未知（`unknown`）** | 未能从权威厂商记录确认，建议人工向厂商核实。 |

当开启漏洞核查（`check_cve: true`，默认开启）时，还会返回：

- **漏洞核查结论**：`affected`（发现匹配的 High/Critical 漏洞）、`none_found`（本次未发现匹配的高危/严重 CVE）或 `unknown`（核查未完成）。
- **漏洞明细**：CVE 编号、严重级别、受影响版本范围、修复版本及官方公告来源链接。

---

## 部署与启用清单 {#setup-checklist}

Ops Advisory 属于**免配置扩展型 Provider**。与 SmartCMP 不同，它**无需配置外部系统地址或凭据表单**，部署启用后即自动提供内置 `default` 实例。

按以下 4 步即可完成启用：

### 第 1 步：确认包部署与数据库迁移

1. 确认 `providers_root` 目录下已包含 `ops-advisory`（源码路径：`atlasclaw-providers/providers/ops-advisory`）。
2. MySQL / 高可用集群部署在启动应用节点前，执行一次数据库迁移（`alembic upgrade head`），确保共享缓存表已就绪；单节点 SQLite 环境会在启动时自动建表，无需手动迁移。
3. 重启 AtlasClaw 服务，确认 `/api/health` 返回健康。

### 第 2 步：绑定模型（原生联网搜索为可选）

当绑定模型支持原生联网搜索时，Ops Advisory 会自动通过实时联网核验厂商官方公告与 CVE 记录；若绑定模型不支持原生联网搜索（例如内网部署模型或普通 OpenAI 兼容模型），会自动回退到普通模型推理并返回结果，不会报 `web_search_unsupported` 错误。

1. 在**模型管理**中配置可用模型。如需核验最新发布的厂商停服公告与最新 CVE，建议绑定支持原生联网搜索的模型（例如启用联网插件的 OpenRouter 模型、DeepSeek 联网搜索、Anthropic 或 Google 模型）。
2. 在**Provider 管理**（或全局默认模型设置）中，确认 `ops-advisory` 已绑定到目标模型。

### 第 3 步：配置角色权限

- 管理员默认拥有使用权限。
- 如需开放给普通用户，进入**角色管理**，打开对应角色（如 `Standard User`），勾选 **Ops Advisory（`default`）→ `version-review.run`**。
- 使用普通用户账号验证：聊天框输入 `/` 能看到 `/default.version-review`，未授权角色不可见。

### 第 4 步：通过 API 对接外部系统（可选） {#api-integration}

CMDB、资产台账或定期安全巡检脚本可直接调用同步接口，无需走聊天界面：

1. 使用具备 `version-review.run` 权限的账号，在**账户设置**中创建 AtlasClaw **访问令牌（Access Token）**。
2. 携带 `Authorization: Bearer <token>` 发起 `POST` 请求：

```http
POST /api/providers/ops-advisory/default/version-reviews
Authorization: Bearer <AtlasClaw access token>
Content-Type: application/json

{
  "check_cve": false,
  "items": [
    "Ubuntu 22.04",
    {
      "kind": "software",
      "product": "MySQL",
      "version": "8.4 LTS"
    },
    {
      "kind": "os",
      "product": "RHEL",
      "version": "9.4",
      "support_plan": "EUS",
      "architecture": "arm64"
    }
  ]
}
```

**常用 API 参数说明**：

| 参数 | 默认值 | 使用场景 |
| --- | --- | --- |
| `items` | 必填（1–100 项） | 支持纯字符串（如 `"Ubuntu 22.04"`）或结构化对象（`product`、`version`，可选 `kind`、`vendor`、`platform`、`edition`、`channel`、`support_plan`、`architecture`）。 |
| `check_cve` | `true` | 只需查询生命周期 / 停服时间时设为 `false`，速度更快且长期缓存复用。 |
| `cache_only` | `false` | 设为 `true` 时只读集群缓存、保证零模型开销；未命中项会返回在 `needs_analysis` 中，便于外部脚本分批补查。 |

### 集群共享缓存带来的成本与性能收益 {#shared-cache}

高可用集群下所有 AtlasClaw 节点共用同一份数据库缓存：

- **纯生命周期查询（`check_cve: false`）**：跨用户、跨节点长期复用，无固定过期时间。
- **含漏洞核查（`check_cve: true`）**：按数据库时钟缓存 **24 小时**。
- **缓存命中零模型消耗**：同一规范化版本的重复查询可在毫秒级返回，不消耗模型 Token。
- **并发去重**：多用户或批量任务同时查询同一个未命中版本时，仅由单个节点发起一次联网查询，避免重复调用模型。

---

## 常见问题排查 {#troubleshooting}

| 现象 | 可能原因 | 处理方式 |
| --- | --- | --- |
| 对话 `/` 菜单看不到 `/default.version-review`，或 API 返回 `403` | 当前用户所属角色未授予 `ops-advisory` 权限 | 在**角色管理**中为该角色开启 `ops-advisory/default` 的 `version-review.run` 权限 |
| 返回结果未包含最新漏洞或官方来源链接 | 当前绑定模型不支持原生联网搜索（已自动降级为无联网推理） | 若需要实时核验最新厂商公告与 CVE，可在**模型管理 / Provider 管理**中为 `ops-advisory` 绑定支持原生联网搜索的模型；不绑定也可正常返回结果 |
| 返回 `analysis_busy` | 其他节点或请求正在刷新同一个版本缓存 | 等待数秒后重试；或先传 `"cache_only": true` 读取已命中结果 |
| `results` 为空且条目落在 `needs_analysis` | 请求传了 `"cache_only": true` 且该版本尚未入库缓存 | 将 `"cache_only"` 改为 `false` 发起一次实时核查以填充缓存 |
| MySQL 报错缺少 `extension_cache_entries` 表 | 升级时未执行数据库迁移 | 在部署机执行一次 `alembic upgrade head` 后重启服务 |
