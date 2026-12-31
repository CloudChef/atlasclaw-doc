---
title: Ops Advisory Provider
description: 通过 AtlasClaw 对话或缓存 HTTP API 深度分析操作系统与软件版本的 EOS、EOL、扩展支持计划（ELS/EUS/ESM）及 High/Critical 安全漏洞（CVE）。
sidebar_position: 1
---

# Ops Advisory Provider

**Ops Advisory**（Provider 标识：`ops-advisory`，源码包路径：`atlasclaw-providers/providers/ops-advisory`）是基于 [Provider 扩展平台能力](/provider-integration/provider-extensions) 构建的**免配置扩展型 Provider**，面向运维、安全与架构团队解答操作系统和软件版本的两类核心风险问题：

1. **厂商支持生命周期（EOS / EOL / 扩展支持计划 ELS·EUS·ESM）**：判断目标版本是否仍在标准/主流支持期（`eos_date`）、官方最终停服截止日期（`eol_date`），以及是否依赖付费扩展支持计划（如 **RHEL EUS / ELS / Premium**、**Ubuntu Pro / ESM**、**Windows Server ESU**、**Oracle Premier / Extended Support**、**Spring Boot Commercial**）。
2. **高危与严重安全漏洞（High / Critical CVE）**：核查该版本系列或精确发行版构建是否存在公开的 High / Critical 安全漏洞公告（厂商定级 High/Critical 或 CVSS v3/v4 基础分 ≥ 7.0）。

两种入口底层完全复用同一套领域分析流水线、精选厂商策略参考库（`vendor_reference`）以及跨节点共享数据库缓存：

- **交互式对话**：在 AtlasClaw 聊天框直接提问，或输入 `/` 选择 `/default.version-review`（工具 `ops_advisory_version_review`）；在嵌入式 SmartCMP 云主机/资源详情页中也可直接结合页面透出的 OS 与软件属性发起分析。
- **外部系统集成 API**：CMDB、资产扫描器、CI/CD 门禁或合规巡检脚本携带在 [访问令牌](/manuals/user/access-tokens)（`/account/tokens`）创建的个人 Bearer Token，直接调用 `POST /api/providers/ops-advisory/default/version-reviews`。

## 适用读者 {#audience}

- **运维、安全与架构人员**：盘点 OS 与中间件资产清单，提前识别临近 EOS/EOL、需采购扩展支持或受 High/Critical CVE 影响的版本。
- **平台管理员与系统集成人员**：零外部凭据启用 Ops Advisory、配置模型绑定（原生联网搜索可选）、分配角色权限并对接自动化巡检流水线。

---

## 生命周期分析模型（EOS、EOL 与扩展支持计划） {#lifecycle-model}

Ops Advisory 将**标准/主流支持截止**与**官方最终生命周期截止**清晰拆分为两个独立字段，避免将社区停服日期与付费扩展生命周期混淆：

| 返回字段 | 业务含义 | 精度与规则 |
| --- | --- | --- |
| `support` | 截至查询 UTC 当日的支持结论：`supported`、`conditional`、`ended` 或 `unknown`。 | 严格对照查询当日日期及调用方声明的 `support_plan` 判定。 |
| `eos_date` | **标准/主流支持（End of Standard Support）**截止日期（若显式指定了 `support_plan`，则为该计划截止日期）。 | 保留厂商官方精度（`YYYY-MM` 或 `YYYY-MM-DD`）；未知或跨计划歧义时返回 `null`。 |
| `eol_date` | **官方最终停服（End of Life）**截止日期（含已公布的扩展维护期；厂商仅发布单一截止日期时与 `eos_date` 相同）。 | 保留厂商官方精度；不同付费计划差异明显且未指明计划时返回 `null`。 |
| `support_basis` | 简明中文依据，说明当前所处支持阶段及订阅条件。 | 明确提示是否需要 ESM、EUS、ELS、ESU 或商业订阅等付费扩展项。 |
| `support_sources` | 权威厂商生命周期参考链接（已知时返回）。 | 仅返回纯 HTTP(S) 链接，不编造 URL。 |
| `support_provenance` | 结论来源：`vendor_reference`（内置厂商策略库记录）或 `model_unverified`。 | 便于下游系统区分精选参考记录与实时模型核查结果。 |

### 支持状态判定规则 {#understanding-results}

| 支持状态 | 业务含义 | 典型示例 |
| --- | --- | --- |
| **支持中（`supported`）** | 截至当天，标准/默认支持（或您显式指定的 `support_plan`）仍在有效期内。 | `Ubuntu 22.04 LTS`（`eos_date: 2027-05`，`eol_date: 2032-04`）；指定 `support_plan: "EUS"` 且处于 EUS 期内的 `RHEL 9.4`。 |
| **有条件支持（`conditional`）** | 标准/默认支持已结束，**但厂商仍提供付费或扩展支持（ELS / EUS / ESM / ESU / Commercial）**且未指定具体支持计划；或随宿主 OS 绑定的组件（如 Microsoft IIS 10.0）未提供宿主 `platform`。 | 未指定 `support_plan` 且 6 个月标准支持已过的 `RHEL 9.8`（Premium / EUS / ELCP 期限各异）。 |
| **已结束（`ended`）** | 所有适用的官方安全维护（或显式指定的 `support_plan`）均已到期；仅提供存档或无新安全补丁的 Sustaining Support 亦视为 `ended`。 | `CentOS Linux 7.9`（`eos_date` / `eol_date` 均为 `2024-06-30`）；`MySQL Server 5.6`（`2021-02-05`）。 |
| **未知（`unknown`）** | 无法从权威厂商记录核实。 | 自研/内部组件名或不可验证的版本号。 |

**结论一致性校准**：除非显式指定的 `support_plan` 已过期，只要 `eol_date >= 查询当日` 或 `eos_date >= 查询当日`，系统会自动校准避免误报为 `ended`；当处于 `eos_date < 当日 <= eol_date` 区间时，若标准授权仍含安全更新（如 Windows Server Extended Support、RHEL Maintenance Support）则判为 `supported`，若需额外付费扩展包（如 ESM、ELS、ESU）则判为 `conditional`。

---

## High / Critical 安全漏洞（CVE）分析 {#cve-analysis}

开启 `check_cve: true`（默认开启）时，每条结果同步输出产品级高危/严重安全公告分析（基于公开公告与版本范围，不推断单机补丁安装状态）：

| 返回字段 | 业务含义 |
| --- | --- |
| `security` | `affected`（存在匹配的 High/Critical 公告）、`none_found`（本次核查未发现匹配项，不代表绝对不存在未公开漏洞）或 `unknown`（核查未完成）。 |
| `security_basis` | 汇总匹配到的高危漏洞风险或未完成核查的原因。 |
| `security_sources` | 权威安全公告来源链接（NVD、厂商安全通告、发行版 USN/RHSA/DSA 等）。 |
| `findings[]` | 漏洞明细列表：包含 `id`（如 `CVE-...`）、`severity`（`high` 或 `critical`，对应厂商定级或 CVSS v3/v4 ≥ 7.0）、`severity_basis`、`affected_versions`（OS 级别会标明具体受影响组件/软件包范围）、`fixed_version`（已知修复版本或 `null`）与 `source`。 |

### 发行版构建、版本系列与架构规范化

- **版本系列**（如 `MySQL 8.0`、`Tomcat 9`）：只要该系列存在重叠的公开受影响范围即标记 `affected`，即使后续小版本已修复也会在明细中列明修复版本。
- **发行版精确构建包**（如 `OpenSSL 3.0.2-0ubuntu1.15` + `platform: "Ubuntu 22.04"`）：按对应发行版维护流与安全补丁回移植（backport）口径核查，不简单套用上游源码版本号。
- **CPU 架构规范化**：自动将常见别名（`amd64` ↔ `x86_64`、`aarch64` ↔ `arm64`）规范化，并在不同架构支持周期有差异时分开评估与缓存。

---

## 在对话中使用 {#using-in-chat}

管理员在**角色管理**授予 `version-review.run` 权限后，可直接在聊天框提问或输入 `/` 选择 `/default.version-review`。

### 常见提问示例

- **批量核查 OS / 中间件 EOS 与 EOL**：
  > 「帮我核查 Ubuntu 22.04 LTS、CentOS 7.9、MySQL 8.4 LTS、Python 3.8 和 Tomcat 9 的支持状态、EOS 时间与最终 EOL 时间。」
- **区分标准支持与扩展支持（EUS / ELS / ESM / 商业版）**：
  > 「分别核查 RHEL 9.4（标准版 vs EUS，x86_64 与 arm64）、RHEL 7（ELS）以及 Spring Boot 2.7（社区版 vs 商业版）的支持周期。」
- **发行版回移植构建 + High/Critical CVE 核查**：
  > 「检查 Ubuntu 22.04 上的 OpenSSL 3.0.2-0ubuntu1.15 和 Windows Server 2019 的生命周期与 High/Critical CVE。」
- **结合 SmartCMP 嵌入式资源页联动核查**：
  > 在 SmartCMP 云主机或资源详情页打开悬浮助手时，SmartCMP Context 会透出 `os_type`、`os_description`、`architecture`、`softwares` 等属性，可直接追问当前主机的系统与中间件是否临近停服或存在高危 CVE。

### 准确提问建议

- 尽量提供精确的小版本、发行版标识或软件包构建号。
- 已采购扩展或商业支持计划（`EUS`、`ELS`、`ESM`、`ESU`、`Premium`、`Commercial`）时请在输入中写明。
- **仅提供公开产品与版本信息**：切勿粘贴主机名、客户名、IP 或私有订阅号，因为集群缓存按规范化版本键在工作区共享。

---

## 部署与启用清单 {#setup-checklist}

Ops Advisory 属于**免配置扩展型 Provider**（`extension_only: true`，自动提供 `default` 实例），**无需填写外部系统地址或凭据表单**。

### 第 1 步：确认包部署与数据库迁移

1. 确认 `providers_root` 目录下已包含 `ops-advisory`（`atlasclaw-providers/providers/ops-advisory`）。
2. MySQL / HA 集群在启动应用节点前执行一次 `alembic upgrade head`，确保迁移 `016`（`extension_cache_entries`）已就绪；单节点 SQLite 启动时自动建表。
3. 重启服务并确认 `/api/health` 返回健康。

### 第 2 步：绑定模型（原生联网搜索可选）

当绑定模型支持原生联网搜索（如启用联网搜索的 OpenRouter、DeepSeek 联网搜索、Anthropic、Google）时，Ops Advisory 会自动实时联网核验最新停服公告与 CVE；若绑定模型不支持原生联网（如内网 vLLM/Ollama 或普通 OpenAI 兼容模型），Core 会自动降级为无联网补全（`require_web_search=False`）并返回结果，不会报错阻塞。

1. 在**模型管理**（`/models`）配置可用模型。
2. 在 [Provider 管理](/manuals/administrator/provider-management)（`/admin/providers`）为 `ops-advisory` 绑定目标模型，或继承平台默认模型。

### 第 3 步：配置角色权限

- 管理员默认可用。
- 非管理员需在**角色管理**（`/admin/roles`）中为对应角色勾选 **Ops Advisory（`default`）→ `version-review.run`**。
- 使用普通账号验证聊天框 `/` 菜单中可见 `/default.version-review`，未授权角色不可见。

### 第 4 步：通过 HTTP API 对接外部资产系统 {#api-integration}

CMDB、漏洞扫描器或 CI/CD 巡检脚本可直接调用批量同步接口：

1. 使用具备 `version-review.run` 权限的账号，在 [访问令牌](/manuals/user/access-tokens)（`/account/tokens`）创建个人 AtlasClaw API 令牌。
2. 携带 `Authorization: Bearer <token>` 发起 `POST` 请求：

```http
POST /api/providers/ops-advisory/default/version-reviews
Authorization: Bearer <AtlasClaw access token>
Content-Type: application/json

{
  "check_cve": true,
  "cache_only": false,
  "items": [
    "Ubuntu 22.04 LTS",
    {
      "kind": "software",
      "product": "OpenSSL",
      "version": "3.0.2-0ubuntu1.15",
      "platform": "Ubuntu 22.04"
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

**常用请求参数**：

| 参数 | 默认值 | 使用说明 |
| --- | --- | --- |
| `items` | 必填（`1–100` 项） | 支持纯字符串（`"Ubuntu 22.04"`）或结构化对象（`product`、`version`，可选 `kind`、`vendor`、`platform`、`edition`、`channel`、`support_plan`、`architecture`）。 |
| `check_cve` | `true` | 仅需查询生命周期（`eos_date` / `eol_date` / `support`）时设为 `false`，速度更快且长期缓存复用。 |
| `cache_only` | `false` | 设为 `true` 时只读集群缓存、保证零模型调用；未命中项会返回在 `needs_analysis[]` 中便于分批补查。 |

**响应结构说明**：

- `ttl_seconds`：当前查询模式对应的缓存 TTL（仅生命周期为 `null`，含 CVE 为 `86400` 秒）。
- `results[]`：每项包含规范化 `item`、`cache`（`reference` 命中内置厂商参考数据、`hit` 命中集群缓存、`stored` 本次分析并写入缓存、`uncached` 本次分析但未写入缓存）、`checked_at`、`expires_at` 与 `report`（`support`、`eos_date`、`eol_date`、`support_basis`、`support_sources`、`support_provenance`，开启 `check_cve` 时附带 `security`、`security_basis`、`security_sources`、`findings[]`）。
- `needs_analysis[]`：`cache_only: true` 时的未命中项列表。
- `analysis_attempts` 与 `errors[]`：执行计数与单条错误（如并发刷新时的 `analysis_busy`）。

### 集群共享缓存与成本控制 {#shared-cache}

高可用集群下所有节点通过 `host.cache` 共用数据库缓存：

- **纯生命周期查询（`check_cve: false`）**：跨用户、跨节点长期复用，无固定过期时间。
- **含 CVE 核查（`check_cve: true`）**：按数据库时钟缓存 **24 小时**。
- **零模型开销命中**：相同规范化版本重复查询毫秒级返回，不消耗模型 Token。
- **分布式并发去重**：多节点同时查询同一未命中键时仅由一个节点持有刷新租约发起核查。

---

## 常见问题排查 {#troubleshooting}

| 现象 | 可能原因 | 处理方式 |
| --- | --- | --- |
| 对话 `/` 菜单看不到 `/default.version-review` 或 API 返回 `403` | 角色缺少 `ops-advisory/default` 的 `version-review.run` 权限 | 在**角色管理**（`/admin/roles`）授予 `version-review.run` |
| 结果缺少最新漏洞链接或最新厂商停服公告 | 绑定模型不支持原生联网搜索，已自动降级为无联网补全 | 如需实时联网验证，可在**模型管理 / Provider 管理**绑定支持原生联网搜索的模型 |
| `support` 为 `conditional` 且日期为 `null` | 标准支持已结束但多种扩展计划（EUS/ELS/Premium/ESM）截止日不同，或随系统绑定组件缺少 `platform` | 补充具体 `support_plan` 或宿主 OS `platform` 后重试 |
| 返回 `analysis_busy` | 其他节点或请求正持有该版本键的刷新租约 | 等待数秒重试，或先传 `"cache_only": true` 读取已有缓存 |
| `results` 为空且条目进入 `needs_analysis` | 请求传了 `"cache_only": true` 且该版本尚未入库缓存 | 改传 `"cache_only": false` 触发实时核查并填充缓存 |
| MySQL 报错缺少 `extension_cache_entries` 表 | 升级未执行迁移 `016` | 在部署初始化机执行一次 `alembic upgrade head` 并重启 |
