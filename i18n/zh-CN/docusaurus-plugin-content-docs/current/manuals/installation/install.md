---
title: 安装和启动
description: 安装依赖、配置必填运行时密钥并启动 AtlasClaw Core。
sidebar_position: 3
---

# 安装和启动

AtlasClaw 支持 **零 Token 启动（Tokenless Startup）**：启动服务前无需预先填写 LLM API Key。可以先启动 Core，登录管理员账号后进入**模型管理**（`/models`）配置模型与密钥、点击**测试连接**并保存，立即开始对话而无需重启服务。

## 必填运行时密钥 {#required-runtime-secrets}

AtlasClaw v1.1 已移除内置默认 JWT 密钥和默认加密密钥。启动前必须提供有效密钥：

- `ATLASCLAW_ENCRYPTION_KEY`：用于静态加密模型密钥、Provider 凭据、渠道密钥与用户 Provider Token。可用 `openssl rand -base64 32` 生成。
- `ATLASCLAW_JWT_SECRET`（或 `auth.jwt.secret_key`）：所有非匿名认证模式（`local`、`oidc`、`dingtalk`、`host_cookie`）均强制要求非空签名密钥。可用 `openssl rand -hex 32` 生成。

请将密钥存放在权限为 `0600` 的环境文件（如 `atlasclaw.env` 或 `.env`）中，切勿提交到版本库或明文写死在 `atlasclaw.json` 中。

## 方式 A：Docker 一键安装 {#docker-quick-install}

在已安装 Docker 24+ 与 Docker Compose v2 的 Linux 主机执行：

```bash
curl -fsSL https://raw.githubusercontent.com/CloudChef/atlasclaw/main/build/install.sh | sudo bash
```

安装脚本会自动创建 `/opt/atlasclaw/{workspace,data,extensions}`、生成 `0600` 权限的 `atlasclaw.env` 随机密钥、生成零 Token 配置 `atlasclaw.json`（`"tokens": []`），并等待 `http://localhost:8000/api/health` 就绪。

企业级 Docker Compose + MySQL 8.0+ 与 Linux `systemd` 完整部署步骤，参见 [Core 快速开始指南](https://github.com/CloudChef/atlasclaw/blob/main/docs/QUICKSTART_CN.md)。

## 方式 B：源码安装与本地运行 {#install-dependencies}

在 AtlasClaw Core 仓库中执行：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

前端开发依赖：

```bash
cd app/frontend
npm install
npm run build
```

导出必填环境变量（或加载 `0600` 权限的 `.env` 文件）：

```bash
export ATLASCLAW_JWT_SECRET="$(openssl rand -hex 32)"
export ATLASCLAW_ENCRYPTION_KEY="$(openssl rand -base64 32 | tr -d '\n')"
```

在组合仓库中可使用前台启动脚本：

```bash
atlasclaw-share/scripts/restart-atlasclaw-core-foreground.sh
```

也可以直接启动 FastAPI：

```bash
ATLASCLAW_CONFIG=./atlasclaw.json \
  uvicorn app.atlasclaw.main:app --reload --host 0.0.0.0 --port 8000
```

Web UI 由同一个后端提供，访问 `http://127.0.0.1:8000/`。

## 验证健康状态并配置首个模型 {#verify-health-and-first-model}

执行健康检查：

```bash
curl -s http://127.0.0.1:8000/api/health
```

首次零 Token 启动后会返回：

```json
{
  "status": "healthy",
  "model_ready": false,
  "active_model_count": 0
}
```

1. 使用初始本地管理员账号登录（本地开发默认 `admin` / `admin`，生产请通过 `auth.local.default_admin_password` 修改强密码）。
2. 通过欢迎页引导卡片（或进入 `/models`）添加首个模型，可选择内置预设（`OpenCode`、`OpenRouter`、`DeepSeek`、`OpenAI`、`Anthropic`、`Google Gemini`、`Qwen`、`ZhipuAI`、`Ollama`、`vLLM` 或 `Custom`）。
3. 点击**测试连接**验证连通性，保持**启用**并保存。运行时 `TokenPool` 会立即热加载（`model_ready: true`），无需重启服务即可对话。
