[English](./goose.md) | [简体中文](./goose.zh-CN.md) · [← Back](../README.md)

# Integrate with Goose

[Goose](https://github.com/block/goose) is an open-source, extensible AI agent built by Block that runs locally as a CLI or desktop app, automating engineering tasks with MCP servers and custom tools.

#### 1. Install Goose

Install the Goose CLI:

- **macOS / Linux**:

```bash
curl -fsSL https://github.com/block/goose/releases/download/stable/download_cli.sh | bash
```

- **Windows (PowerShell)**:

```powershell
irm https://github.com/block/goose/releases/download/stable/download_cli.ps1 | iex
```

Verify installation:

```bash
goose --version
```

#### 2. Configure DeepSeek Provider

Goose supports DeepSeek through an OpenAI-compatible custom provider JSON file. Create `custom_deepseek.json` in Goose's `custom_providers` directory:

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

> **Note:** DeepSeek V4 models (`deepseek-v4-pro` and `deepseek-v4-flash`) support a **1M token context window** (`context_limit: 1000000`). `deepseek-v4-pro` also supports DeepSeek's thinking/reasoning mode (`max` / `high` reasoning effort); see the [DeepSeek Thinking Mode docs](https://api-docs.deepseek.com/guides/thinking_mode) for details.

Get your API key from the [DeepSeek Platform](https://platform.deepseek.com/api_keys) and set the environment variable:

- **macOS / Linux**:

```bash
export DEEPSEEK_API_KEY="<your DeepSeek API Key>"
```

- **Windows (PowerShell)**:

```powershell
$env:DEEPSEEK_API_KEY="<your DeepSeek API Key>"
```

#### 3. Run Goose with DeepSeek

Start an interactive session in your project directory using `custom_deepseek`:

```bash
cd /path/to/my-project
export GOOSE_PROVIDER="custom_deepseek"
export GOOSE_MODEL="deepseek-v4-pro"
goose session
```

Or pass the provider and model directly when starting a session:

```bash
goose session --provider custom_deepseek --model deepseek-v4-pro
```

To switch to the faster model, use `deepseek-v4-flash`:

```bash
goose session --provider custom_deepseek --model deepseek-v4-flash
```
