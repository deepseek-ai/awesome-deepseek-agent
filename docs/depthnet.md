[English](./depthnet.md) | [简体中文](./depthnet.zh-CN.md)

# Integrating DepthNet

[DepthNet](https://github.com/rnr1721/depthnet) is an open-source, self-hosted platform for persistent AI agents. Agents keep long-term memory (vector memory, journal, knowledge base), run in autonomous cycles, wake on their own schedule, talk through the web chat, Telegram or voice, and work with tools: terminal and code execution in a sandbox, a browser, MCP servers, skills.

DeepSeek is supported as a native provider, including thinking mode and reasoning effort.

#### 1. Install DepthNet

Requires Docker, Docker Compose, Git and Make.

```bash
git clone https://github.com/rnr1721/depthnet.git
cd depthnet
chmod +x ./docker/manager.sh
make setup            # interactive: URL, timezone, DB password
make start
make logs             # the first start builds for a few minutes
```

Open your `APP_URL` and log in as `admin@example.com` / `admin123`. Change the password right after the first login.

#### 2. Configure DeepSeek

The DeepSeek provider is enabled by default in the Docker setup. To set the key for all presets at once, edit `.env`:

```env
AI_DEEPSEEK_ENABLED=true
DEEPSEEK_API_KEY=<your DeepSeek API Key>
DEEPSEEK_MODEL=deepseek-v4-pro
```

Then restart: `make restart`.

You can also set the key per preset in the admin panel instead.

In the admin panel, create a preset (an agent) and choose **DeepSeek** as the engine. Recommended settings:

| Field | Value |
| ----- | ----- |
| Model | `deepseek-v4-pro` (or `deepseek-flash` — faster and cheaper). The list is loaded from the DeepSeek API. |
| Thinking mode | `Enabled` |
| Reasoning effort | `Max` — best for coding and multi-step agent work |
| Max tokens | `32768` or more. With thinking on, reasoning counts towards this limit; the V4 ceiling is 384K. |

The preset form also offers ready-made presets for DeepSeek V4: *Agent / Coding* (Pro, thinking on, max effort), *Conversation* (Pro, thinking off) and *Fast* (Flash, thinking off).

DeepSeek V4 supports a **1M-token context window**. In DepthNet, how much history goes to the model is set per preset in messages (**Max Context Limit** and, for tool-heavy work, **Context limit in production mode**), so you can raise them freely without hitting the model's limit.

Thinking mode works together with tool calls: DepthNet keeps the model's `reasoning_content` and passes it back after every tool call, as the DeepSeek API requires. For a fully agentic setup, set the preset's **Agent Result Mode** to `tool_calls` (native tool calls).

Any other DeepSeek request field can be added in **Extra request body (JSON)**; it overrides the selectors above, e.g. `{"reasoning_effort": "high"}`.

#### 3. Get Started

Open the chat, select the preset and write to it. To let the agent work on its own between your messages, turn on **Model is active** in the chat: it then thinks and acts in cycles (every **Loop Interval** seconds), using its tools and memory.

Docs: [features](https://github.com/rnr1721/depthnet/blob/main/docs/features.md) · [plugins](https://github.com/rnr1721/depthnet/blob/main/docs/plugins/README.md) · [installation](https://github.com/rnr1721/depthnet/blob/main/docs/installation/docker.md)
