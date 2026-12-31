---
title: 告警与资源健康
description: 结合依赖监控指标与 ES 任务日志深度分析 SmartCMP 告警、评估资源运行健康并执行合法状态操作。
sidebar_position: 10
---

# 告警与资源健康

SmartCMP alarm 技能支持告警列表查询、融合多源证据的单告警深度分析、脱离告警的独立资源运行健康评估，以及严格符合状态机的告警状态操作。

## 支持操作 {#supported-actions}

- 按有界分页与过滤条件列出当前告警。
- 对单个告警开展深度分析，自动关联规则阈值、目标指标、依赖组件监控指标、近期平台操作记录与 Elasticsearch 执行任务日志。
- 根据资源组件专属 Prometheus 监控模型判断资源运行状态为 `healthy`、`abnormal` 或 `indeterminate`。
- 在用户明确要求且状态合法的前提下，执行告警状态操作（`mute`、`resolve`，以及仅针对已静音告警的 `reopen`）。

## 安全规则 {#safety-rule}

除非用户明确要求执行操作，否则 Agent 绝不会改变告警状态；告警分析本身不等于允许执行变更。

## 单告警深度分析 {#single-alert-analysis}

针对精确的 SmartCMP `alertId` 调用 `smartcmp_analyze_alert`（若用户按列表序号选择，Agent 会从前序 `smartcmp_list_alerts` 元数据解析真实 `alertId`）时，SmartCMP Provider 会组装结构化多源证据：

1. **规则与触发上下文**：告警策略定义、阈值条件、告警级别与当前生命周期状态（`ALERT_FIRING`、`ALERT_MUTED`、`ALERT_RESOLVED`）。
2. **触发时刻与当前指标对比**：对比触发值与最新 Prometheus 采样，明确区分“告警仍未关闭”与“底层指标是否已实际恢复”。
3. **目标与依赖组件监控指标**：解析告警关联的目标资源及其直接关联/依赖组件（如宿主机、集群、上游服务）指标，判断根因方向与波及范围。
4. **近期操作与 ES 执行任务日志关联**：查询目标资源在相关时间窗口内的近期平台操作与 Elasticsearch 执行任务日志，定位部署、重启、扩缩容或失败作业等潜在诱因。
5. **结论先行与安全隔离**：先给出恢复状态、可能根因、规则有效性与下一步建议，仅在存在有效证据时展开依赖指标或日志段落，显式说明证据缺口，并将日志文本严格视为不可信数据。

## 资源健康分析 {#resource-health-analysis}

资源健康分析不要求存在活跃告警，也不会把“没有告警”当作资源健康的证明。Provider 会：

1. 解析精确资源及其 `componentType`；
2. 加载该组件的有效监控模型；
3. 仅执行可限定到该资源的 Prometheus 指标定义；
4. 返回当前窗口精简采样及 7 天统计基线；
5. 由 AtlasClaw LLM 基于具体事实与覆盖率得出 `healthy`、`abnormal` 或 `indeterminate`。

实现中不存在硬编码的通用 VM 指标列表。AWS VM、AWS RDS、vSphere VM、软件、硬件和其他资源类型分别使用自身的组件监控定义。监控未启用、不支持、不可访问或返回空序列时，回答必须说明证据缺口，不能报告资源健康。

## 工作流 {#workflow}

1. 列出活跃或相关告警（`smartcmp_list_alerts`）。普通列表返回从 1 开始的有界分页，每页最多 50 行；需要继续浏览时推进 `page`，不要把第一页当成完整清单。
2. 按真实 `alertId` 或最新列表序号选择目标告警。
3. 执行 `smartcmp_analyze_alert` 评估恢复状态、可能根因、依赖影响与近期任务日志。
4. 如用户明确要求状态变更，核对动作是否符合当前告警状态并确认目标告警与操作。
5. 执行 `smartcmp_operate_alert` 并反馈上游结果。

## 合法的告警状态操作 {#status-operations}

告警状态变更严格遵循 SmartCMP 状态机：

| 当前告警状态 | 允许的操作 | 说明 |
| --- | --- | --- |
| `ALERT_FIRING` | `mute`、`resolve` | 触发中告警支持静音或解决。 |
| `ALERT_MUTED` | `resolve`、`reopen` | 已静音告警支持解决或重新打开。 |
| `ALERT_RESOLVED` | *无* | **已解决告警禁止重新打开（Reopen）。** Agent 不得对 `ALERT_RESOLVED` 告警提供重新打开确认或发起 `reopen` 调用。 |

## 故障排查 {#troubleshooting-alerts}

若无法列出告警，请检查 SmartCMP Token 有效性及上游告警查看权限；若状态操作失败，请对照上表核查告警当前状态（例如已解决告警不允许 `reopen`）。若资源健康或依赖指标缺失，请检查对应组件是否具备有效监控模型与可达 Prometheus 序列；若缺少任务日志关联，请确认当前凭据对 Elasticsearch 执行日志的查询权限。
