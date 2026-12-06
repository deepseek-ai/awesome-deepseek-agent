[English](./ante.md) | [简体中文](./ante.zh-CN.md) · [← Back](../README.md)

# Integrate with Ante

[Ante](https://github.com/AntigmaLabs/ante) is a terminal coding agent shipped as a single ~15 MB Rust binary. DeepSeek is a built-in provider: Ante already knows the endpoint, the 1M context window and the reasoning-effort levels, so you only need an API key.

#### 1. Install Ante

Run the installer (macOS and Linux; on Windows, use WSL):

```bash
curl -fsSL https://ante.run/install.sh | bash
```

Open a new terminal, then check the installation:

```bash
ante --version
```

#### 2. Add your DeepSeek API key

Get your API key from the [DeepSeek Platform](https://platform.deepseek.com/api_keys), then either export it:

```bash
export DEEPSEEK_API_KEY="<your DeepSeek API Key>"
```

or store it once so every session can use it:

```bash
ante auth add deepseek
```

No configuration file is needed. The built-in `deepseek` provider sends requests to `https://api.deepseek.com` with a 1,000,000-token context window, up to 384,000 output tokens and `max` reasoning effort.

#### 3. Run with DeepSeek

Start the interactive agent in your project:

```bash
cd /path/to/my-project
ante --provider deepseek
```

The default model is `deepseek-flash`. To use DeepSeek V4 Pro, pass the model name:

```bash
ante --provider deepseek --model deepseek-v4-pro
```

Inside the session, type `/model` to switch models or adjust the effort slider, and `/providers` to switch providers.

To run a single task without the interactive UI:

```bash
ante --provider deepseek -p "add error handling to src/main.rs"
```

See the [Ante docs](https://docs.antigma.ai) for headless mode, the JSONL server and editor integration over ACP.
