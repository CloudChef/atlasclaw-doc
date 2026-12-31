---
title: Provider Integration
description: 通过 AtlasClaw Provider 集成外部系统。
sidebar_position: 1
---

# Provider Integration

Provider Integration 记录具体 Provider 包。这里可以写 Provider 特定认证模式、字段、工作流和示例。

Core 文档解释 AtlasClaw 如何加载 Provider 并执行共享运行时规则；Provider 文档解释具体集成能做什么。

## 当前 Provider {#included-providers}

当前详细覆盖以下 Provider：

- [SmartCMP Provider](/provider-integration/smartcmp/overview) — 云服务申请、审批、资源运维、深度告警分析、费用优化与安全合规。
- [Ops Advisory Provider](/provider-integration/ops-advisory/overview) — 免配置扩展型 Provider，通过对话或缓存 API 分析操作系统与软件的 EOS/EOL/扩展支持计划（ELS/EUS/ESM）及 High/Critical 安全漏洞（CVE）。
- [文档智鉴（文件审核 Provider）](/provider-integration/audit-report/overview) — 显式启用（opt-in）扩展型 Provider（`audit-report`，导航名称“文件审核”），提供本地离线脱敏、角色授权规则快照、多模态审核与合规审计交付。

`atlasclaw-providers` 中的其他参考包与共享技能（如持久化并规范暴露 `knowledge_no` 与有效 `source_url` 的 `markdown-vault`、Jira、GitHub，以及支持详情页完整表格行/列表/任意字段渲染的 `pptx`）均遵循同一套加载与扩展契约。所有 Provider 可复用的 UI 扩展、HTTP 运行时、Agent Host、模型桥接、集群缓存与核心托管存储能力，详见 [Provider 扩展平台能力](/provider-integration/provider-extensions)。

## 本章节应包含什么 {#what-belongs-here}

Provider Integration 用于记录 Provider 专属认证模式、必填字段、实例配置示例、上游工作流语义、Provider Skill 行为、安全规则和排错步骤。这些内容不应移动到 Core 页面。

## 新增 Provider 文档集 {#adding-a-provider-page-set}

新增 Provider 时至少应包括：概览、安装、认证模式、管理员配置、用户凭证设置、能力地图、主要流程和故障排查。
