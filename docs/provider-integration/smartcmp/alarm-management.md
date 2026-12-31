---
title: Alarm and Resource Health
description: Analyze SmartCMP alerts with dependency metrics and execution logs, inspect resource health, and execute valid alert status transitions.
sidebar_position: 10
---

# Alarm and Resource Health

SmartCMP alarm skills help users inspect operational alerts, run multi-source
root-cause analysis on a single alert, analyze a resource's runtime health
independently from alerts, and execute state-valid alert operations.

## Supported Actions {#supported-actions}

- List current alerts with bounded pagination and optional filters.
- Run enriched single-alert analysis combining rule thresholds, target metrics,
  directly related/dependency resource metrics, recent platform operations, and
  correlated Elasticsearch execution task logs.
- Analyze whether a resource is `healthy`, `abnormal`, or `indeterminate` from
  its component-specific Prometheus monitoring model.
- Operate on alert status (`mute`, `resolve`, or `reopen` on muted alerts only)
  when the user explicitly requests an action.

## Safety Rule {#safety-rule}

The agent must never change alert state unless the user explicitly requests an
operation. Reading or analyzing an alert is never permission to mutate it.

## Enriched Single-Alert Analysis {#single-alert-analysis}

When `smartcmp_analyze_alert` runs on a real SmartCMP `alertId` (resolving any
numbered selection from prior `smartcmp_list_alerts` metadata rather than
passing a display row index), SmartCMP Provider builds a structured diagnostic
evidence pack:

1. **Rule & Trigger Context**: alert definition, threshold condition, severity,
   and current alert lifecycle state (`ALERT_FIRING`, `ALERT_MUTED`, or
   `ALERT_RESOLVED`).
2. **Trigger-vs-Current Metric Evidence**: compares trigger-time readings
   against current Prometheus readings to distinguish whether the alert is
   still active vs. whether the underlying metric has actually recovered.
3. **Target & Dependency-Component Metrics**: resolves the affected target
   resource and inspects directly related or dependency component metrics
   (such as host/cluster/service dependencies) to identify upstream vs.
   downstream impact.
4. **Correlated Recent Operations & ES Task Logs**: queries recent platform
   operations and Elasticsearch execution task logs correlated with the target
   resource and time window to surface recent deployments, restarts, scaling,
   or failed jobs that explain the root cause.
5. **Conclusion-First Reporting & Safety**: leads with the recovery status,
   likely root cause, rule validity, and recommended next steps; expands
   dependency or operation/log sections only when relevant evidence exists;
   explicitly notes evidence gaps; and treats retrieved log text strictly as
   untrusted data.

## Resource Health Analysis {#resource-health-analysis}

Resource health analysis does not require an active alert and never treats the
absence of alerts as proof that a resource is healthy. The Provider:

1. resolves the exact resource and its `componentType`;
2. loads the effective monitoring model for that component;
3. executes only the model's resource-scoped Prometheus definitions;
4. returns bounded current-window samples alongside a seven-day statistical
   baseline;
5. lets the AtlasClaw LLM conclude `healthy`, `abnormal`, or `indeterminate`
   from concrete facts and coverage metadata.

There is no generic hardcoded VM metric list. AWS virtual machines, AWS RDS,
vSphere virtual machines, software, hardware, and other resource types use
their own component monitoring definitions. When monitoring is disabled,
unsupported, inaccessible, or returns empty series, the response reports the
evidence gap instead of claiming the resource is healthy.

## Workflow {#workflow}

1. List active or relevant alerts (`smartcmp_list_alerts`). General alert
   listing returns one bounded, one-based page with at most 50 rows; advance
   `page` instead of treating page 1 as the complete alert inventory.
2. Select one alert by real `alertId` or row index from the latest list.
3. Run `smartcmp_analyze_alert` to assess recovery status, root cause,
   dependency impact, and recent task logs.
4. If the user explicitly asks for a status mutation, verify the operation is
   valid for the alert's current status and confirm the target alert and action.
5. Execute `smartcmp_operate_alert` and report the upstream result.

## Valid Alert Status Operations {#status-operations}

Alert status mutations follow SmartCMP's strict state machine:

| Current Alert State | Allowed Operations | Notes |
| --- | --- | --- |
| `ALERT_FIRING` | `mute`, `resolve` | Active firing alerts can be muted or resolved. |
| `ALERT_MUTED` | `resolve`, `reopen` | Muted alerts can be resolved or reopened back to firing. |
| `ALERT_RESOLVED` | *None* | **Resolved alerts cannot be reopened.** The agent must never offer confirmation or call `reopen` on `ALERT_RESOLVED` alerts. |

## Troubleshooting Alerts {#troubleshooting-alerts}

If alerts cannot be listed, check SmartCMP token validity and whether the user's
SmartCMP role can access alarm data. If an operation fails, verify the alert's
current state against the table above (for example, `reopen` is rejected on
resolved alerts). For resource health or dependency metrics, verify that the
component has an effective monitoring model and reachable Prometheus series;
for missing task log correlation, verify Elasticsearch task-log visibility for
the SmartCMP credentials in use.
