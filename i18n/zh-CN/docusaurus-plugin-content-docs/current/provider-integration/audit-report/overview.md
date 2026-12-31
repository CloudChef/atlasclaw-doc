---
title: 文档智鉴（文件审核 Provider）
description: 基于 AtlasClaw 扩展平台构建的显式启用文档审核工作台，支持本地离线脱敏、授权规则多模态核查与合规审计交付。
sidebar_position: 2
---

# 文档智鉴（文件审核 Provider）

**文档智鉴**（UI 导航名称：**文件审核 / File Audit**，Provider 标识：`audit-report`，页面路径：`/ext/audit-report/file-audit`，源码包路径：`atlasclaw-providers/providers/audit-report`）是基于 [Provider 扩展平台能力](/provider-integration/provider-extensions) 构建的 **Opt-in 扩展型 Provider**。

它为检验检测报告、质量文件与技术合规资料提供独立的多用户审查工作台：先在本地普通 CPU 环境完成离线脱敏与人工复核确认，再调用受平台治理的文本与视觉多模态模型执行授权规则审核，并输出带页码和证据截图的可编辑 Word 报告。

## 核心能力 {#core-capabilities}

- **多格式文档接入与批量作业**：
  - **待审核主报告**：支持 `.pdf`、`.docx`、`.doc`、`.wps`（支持批量上传、批量脱敏、批量确认脱敏、批量提交审核；上传时可标记“已脱敏文档”跳过本地脱敏步骤）。
  - **补充附件与共享标准库资料**：支持 `.pdf`、`.docx`、`.doc`、`.wps`、`.xlsx`、`.xlsm`、`.xls`、`.et`、`.md`、`.txt`、JSON/XML 及常见图片格式。
- **本地离线脱敏与人工确认门禁**（内置 `document-desensitize` 技能）：
  - 本地脱敏层无需 GPU：结合规则/正则完成文本、表格与元数据物理擦除，清除带签名标签栏位的文字/图片并记录不含个人信息的 `signature_presence` 存在性事实，使用离线 **PP-OCRv4 ONNX** 识别并打码图片中的敏感文字。
  - **策略边界**：印章与日期按策略保留（不含自动去红章/骑缝章模型）；如 OCR 模型缺失或需补充遮盖，可在脱敏确认台在线预览脱敏副本，追加自定义敏感词或人工框选涂黑。
  - 常规 UI 审核入口强制要求完成人工脱敏确认后，才允许将脱敏副本提交给外部或内网大模型。
- **角色授权共享标准库与规则快照**：
  - 资料管理员可将共享资料分类为 `audit_rules`（审核规则）、`test_standard`（检测标准）、`equipment_ledger`（设备台账）或 `reference`（参考资料），配合 Tag 分类并在**角色管理**中按角色分配可见范围。
  - 每次审核严格冻结本次显式勾选且具备角色授权的 `audit_rules` 与参考资料快照（`selection_mode: authorized_documents`，`builtin: null`），不自动附加历史固定规则集。
- **多模态联合审核与可追溯交付**：
  - 执行有限的本地客观预检（部分变化率/数位/格式及标准、设备、日期索引），并基于**脱敏审核 PDF** 调用由 Core 路由的文本与视觉模型完成业务计算与规则结论复核（无图报告自动跳过视觉阶段，内置多图批处理、每模型并发队列与 HTTP 429/502 自适应退避排队）。
  - 输出在线 HTML 预览与可下载编辑的 `.docx` 审核报告，逐项列出风险分级、规则依据、物理页码以及从脱敏审核副本截取的证据截图（按证据区域、原文定位或整页回退生成）。
- **系统合规审计中心（`audit.trail.view`）**：
  - 全链路记录文档提交、脱敏确认状态、每文档模型调用明细，以及资料更新、删除和角色授权日志。
  - 管理员在审计中心仅预览脱敏副本，与原始未脱敏原件保持隔离。

## 启用与治理配置 {#enabling-and-configuration}

`audit-report` 声明了 `catalog.requires_config_entry: true`，**默认处于关闭状态**。仅放置代码包或仅在数据库保存配置不会启用其 UI、API 和技能。

1. 在 `atlasclaw.json` 的 `service_providers.audit-report` 下显式声明 `default` 实例（`reports_dir` 与 `standards_dir` 为可选绝对路径，留空则沿用 Core 托管目录默认值）：

   ```json
   {
     "service_providers": {
       "audit-report": {
         "default": {
           "reports_dir": "/opt/atlasclaw/documents/provider/audit-report/reports",
           "standards_dir": "/opt/atlasclaw/documents/provider/audit-report/standards"
         }
       }
     }
   }
   ```

2. 初始化核心托管 Provider 数据表（MySQL / HA 部署必须在启动应用节点前执行；单节点 SQLite 会在启动时自动建表）：

   ```bash
   python scripts/provider_db_init.py --config atlasclaw.json
   ```

3. 重启 AtlasClaw，在 [Provider 管理](/manuals/administrator/provider-management) 中为 `audit-report` 绑定兼容的文本/视觉模型，并在**角色管理**按需授予以下细粒度操作权限：
   - `library.manage`：维护共享检测标准库资料；
   - `library.tags.manage`：创建、重命名与删除 Tag（Tag 仅用于组织筛选，不授予文档读取权）；
   - `library.access.manage`：为角色分配共享资料可见范围（`role_resource_scope`）；
   - `audit.trail.view`：查看系统审计记录与脱敏内容预览。

运行所需 Python 依赖（`pymupdf`、`python-docx`、`openpyxl`、`httpx`）及 Office 转 PDF 依赖（LibreOffice 与中文字体）由 AtlasClaw 宿主运行环境统一提供。
