[English](./near.md) | [简体中文](./near.zh-CN.md) · [← Back](../README.md)

# Integrate with Near

Near is a local-first desktop workspace for multi-agent chat. It includes avatars and group chat, skills, MCP, a knowledge base, and a built-in DeepSeek provider.

- **GitHub:** <https://github.com/DemonDamon/AgenticX>
- **Website:** <https://www.agxbuilder.com>

#### 1. Install Near

Download the desktop app from the [AgenticX releases page](https://github.com/DemonDamon/AgenticX/releases).

Available builds:

- macOS Apple Silicon (`.dmg`)
- Windows x64 (`.exe`)

#### 2. Configure the DeepSeek provider

Open Near and click the gear icon at the bottom of the sidebar to open **Settings**.

1. Open **Model providers** and select **DeepSeek**.
2. Paste your [DeepSeek API key](https://platform.deepseek.com/api_keys) into **API key**. Leave **API URL** empty so Near uses `https://api.deepseek.com/v1`.
3. Click **Check** to confirm the key.
4. Click **Fetch models from API**. In the list, choose **Make visible** for **`deepseek-v4-pro`** and **`deepseek-v4-flash`** only.
5. Turn the DeepSeek provider **Enable** switch on.

#### 3. Start chatting

Open the model switcher in the chat composer and select **`deepseek-v4-pro`** (or **`deepseek-v4-flash`**).

Hover that model row and set the card:

- Leave **Thinking mode** on. Near sends `thinking: { "type": "enabled" }` with the request. Keep it on so tool calls can pass `reasoning_content` back.
- Set **Thinking effort** to **Ultra**. That sends `reasoning_effort: "max"`. **High** sends `reasoning_effort: "high"`.
- Set **Context window** to **1M**. The card also lists 300K; **1M** is the DeepSeek V4 window (1,048,576 tokens).

Send a message. The reply runs with thinking enabled, max effort, and the 1M context budget.

#### 4. Going further

- **Knowledge base.** Add documents under **Settings → Knowledge base**, then ask DeepSeek V4 about them in chat.
- **MCP.** Add servers under **Settings → MCP**. A DeepSeek V4 conversation can call their tools.
- **Skills.** Turn skills on under **Settings → Skills**.
- **Group chat.** Add avatars and talk to several agents in one conversation, with DeepSeek V4 as the selected model.
