[English](./pilot.md) | [简体中文](./pilot.zh-CN.md) · [← Back](../README.md)

# Integrate with Pilot

Pilot is an open-source desktop AI coding agent (Electron) that works inside a real workspace folder: it reads and edits files, runs commands, asks for approval and keeps checkpoints so every change can be reviewed and undone. It connects to DeepSeek through the OpenAI-compatible API and supports DeepSeek-V4 (`deepseek-v4-pro` / `deepseek-flash`) with a 1M-token context, up to 384K output tokens, thinking mode and `reasoning_effort` up to `max`.

- **GitHub:** <https://github.com/yunjianmanbu/pilot>
- **Downloads:** <https://pilot.medpilot.cc/#download>

#### 1. Install Pilot

Download the installer for Windows, macOS or Linux from <https://pilot.medpilot.cc/#download> and run it.

Or run from source (Node.js 22.12+ and pnpm 11+):

```sh
git clone https://github.com/yunjianmanbu/pilot.git
cd pilot/pilot
pnpm install
pnpm dev
```

#### 2. Configure DeepSeek

1. Open the **Model** page in the sidebar. Create an API key at <https://platform.deepseek.com/api_keys>, paste it into the **API Key** field of the model card and click **Test connection**. The card already points at the official endpoint:
   - **Base URL:** `https://api.deepseek.com` (the Anthropic-protocol address `https://api.deepseek.com/anthropic` is also accepted)
   - **Model:** `deepseek-flash` (default) or `deepseek-v4-pro`. The old name `deepseek-v4-flash` is still routed to the current Flash model.
2. Open **Settings → Run parameters**:
   - **Context budget** — defaults to `1000000` tokens. Pilot reserves a small safety margin and also clamps the value to the selected model's real window, so DeepSeek-V4 runs with its 1M-token context.
   - **Max output tokens** — accepts `512`–`384000`; DeepSeek-V4 can output up to 384K, while the default is `16384`. Raise it if a single answer needs more room.
   - **Reasoning effort** — `Default` / `Low` / `High` / `Max`. Choosing `Max` sends `"reasoning_effort": "max"` on the OpenAI-compatible request; `Default` leaves the field out so DeepSeek applies its own default (`high`). Thinking mode is on by default and the streamed `reasoning_content` is shown as the reasoning step.

You can also set defaults before the first launch with environment variables:

| Variable | Purpose |
| --- | --- |
| `PILOT_API_KEY` | API key used on first launch |
| `PILOT_BASE_URL` | Override the default base URL |
| `PILOT_MODEL` | Override the default model |
| `PILOT_USER_DATA_DIR` | Override the Electron userData directory |

#### 3. First run

1. Choose a workspace folder. Pilot only writes inside that folder; the rest of the filesystem stays read-only.
2. Pick an approval mode in the composer (ask before commands, or auto-approve).
3. Describe the task in the chat box and press Enter. Every file the agent writes is listed in the change review with a per-file diff and undo.

#### Pricing

Verified against the [DeepSeek API pricing page](https://api-docs.deepseek.com/quick_start/pricing) — CNY per 1M tokens. Peak hours are 09:00–12:00 and 14:00–18:00 Beijing time on weekdays (excluding public holidays); off-peak is half the peak price.

| Model | Input (cache hit) off-peak / peak | Input (cache miss) off-peak / peak | Output off-peak / peak |
| --- | --- | --- | --- |
| `deepseek-flash` | 0.02 / 0.04 | 1 / 2 | 4 / 8 |
| `deepseek-v4-pro` | 0.15 / 0.30 | 4.5 / 9.0 | 13.5 / 27.0 |

See the pricing page for the latest numbers before you rely on them.

---

Powered by Pilot
