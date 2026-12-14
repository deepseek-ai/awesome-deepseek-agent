[English](./goose.md) | [简体中文](./goose.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 接入 Goose

[Goose](https://github.com/block/goose) 是由 Block 开源的可扩展本地 AI Agent，提供 CLI 与桌面端形态，支持通过 MCP 服务器与自定义工具自动化执行工程任务。

#### 1. 安装 Goose

安装 Goose CLI：

- **macOS / Linux**:

```bash
curl -fsSL https://github.com/block/goose/releases/download/stable/download_cli.sh | bash
```

- **Windows (PowerShell)**:

```powershell
irm https://github.com/block/goose/releases/download/stable/download_cli.ps1 | iex
```

验证安装：

```bash
goose --version
```

#### 2. 配置 DeepSeek 提供商

Goose 支持通过 OpenAI 兼容的自定义提供商 JSON 文件接入 DeepSeek。在 Goose 的 `custom_providers` 目录中创建 `custom_deepseek.json`：

- **macOS / Linux**: `~/.config/goose/custom_providers/custom_deepseek.json`
- **Windows**: `%APPDATA%\Block\goose\config\custom_providers\custom_deepseek.json`

```json
{
  "name": "custom_deepseek",
  "engine": "openai",
  "display_name": "DeepSeek",
  "description": "DeepSeek V4 API Provider",
  "api_key_env": "DEEPSEEK_API_KEY",
  "base_url": "https://api.deepseek.com/chat/completions",
  "models": [
    {
      "name": "deepseek-v4-pro",
      "context_limit": 1000000
    },
    {
      "name": "deepseek-v4-flash",
      "context_limit": 1000000
    }
  ],
  "supports_streaming": true,
  "requires_auth": true
}
```

> **提示：** DeepSeek V4 系列模型（`deepseek-v4-pro` 与 `deepseek-v4-flash`）支持 **100 万（1M）token 上下文窗口**（`context_limit: 1000000`）。`deepseek-v4-pro` 同时支持深度思考/推理模式（`max` / `high` 推理强度），详情可参考 [DeepSeek 思考模式文档](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode)。

前往 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 获取 API Key，并设置环境变量：

- **macOS / Linux**:

```bash
export DEEPSEEK_API_KEY="<你的 DeepSeek API Key>"
```

- **Windows (PowerShell)**:

```powershell
$env:DEEPSEEK_API_KEY="<你的 DeepSeek API Key>"
```

#### 3. 使用 DeepSeek 运行 Goose

进入项目目录并指定 `custom_deepseek` 启动交互式会话：

```bash
cd /path/to/my-project
export GOOSE_PROVIDER="custom_deepseek"
export GOOSE_MODEL="deepseek-v4-pro"
goose session
```

或在启动会话时直接通过参数指定提供商与模型：

```bash
goose session --provider custom_deepseek --model deepseek-v4-pro
```

如需切换为更快速的模型，可使用 `deepseek-v4-flash`：

```bash
goose session --provider custom_deepseek --model deepseek-v4-flash
```
