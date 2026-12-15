[English](./pilot.md) | [简体中文](./pilot.zh-CN.md) · [← Back](../README.md)

# Integrate with Pilot

Pilot is an open-source desktop AI coding agent (Electron) that works inside a real local workspace folder: it reads and edits files, runs commands, asks for approval and keeps checkpoints so every change can be reviewed and undone. It connects to DeepSeek through the OpenAI-compatible API and supports DeepSeek-V4 models (`deepseek-flash` / `deepseek-v4-pro`) with a 1M-token context, up to 384K output tokens, thinking mode and `reasoning_effort` up to `max`.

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

1. Open the **Model** page in the sidebar. Create an API key at <https://platform.deepseek.com/api_keys>. On the **Model** page, edit the default model resource (or click **Add model resource**) and fill in:
   - **Model** — `deepseek-flash` (default) or `deepseek-v4-pro`. You can pick from the dropdown or type a name. `deepseek-flash` is currently served by DeepSeek-V4.1-Flash-1214; the legacy name `deepseek-v4-flash` is still accepted and billed at the Flash price.
   - **Base URL** — `https://api.deepseek.com` (already filled in for the default resource). The Anthropic-protocol address `https://api.deepseek.com/anthropic` is also accepted.
   - **API Key** — paste the key. It is stored locally and encrypted, and is never shown again after saving.
   Click **Save**, then **Test connection** on the card.
2. Open **Settings → Run parameters**:
   - **Context budget** — defaults to `1000000` tokens. Pilot reserves a small safety margin and clamps the value to the selected model's real window, so DeepSeek-V4 runs with its 1M-token context.
   - **Max output tokens** — accepts `512`–`384000`. DeepSeek-V4 can output up to 384K tokens; the default is `16384`. Raise it if a single answer needs more room.
   - **Reasoning effort** — `Default` / `Low` / `High` / `Max`. Choosing `Max` sends `"reasoning_effort": "max"` on the OpenAI-compatible request; `Default` omits the field so DeepSeek applies its own default (`high`). Thinking mode is on by default for DeepSeek-V4 and Pilot never turns it off; the streamed `reasoning_content` is shown as the reasoning step.

You can also set defaults before the first launch with environment variables:

| Variable | Purpose |
| --- | --- |
| `PILOT_API_KEY` | API Key used on first launch |
| `PILOT_BASE_URL` | Override the default Base URL |
| `PILOT_MODEL` | Override the default model |
| `PILOT_USER_DATA_DIR` | Override the Electron userData directory |

#### 3. First run

1. Pick a workspace folder. File edits stay inside that folder; actions that reach outside it (for example shell commands) follow the selected approval mode and ask when required.
2. Pick an approval mode in the composer: **Full auto**, **Read-only auto** or **Ask each time**.
3. Describe the task in the chat box and press Enter. Every file the agent writes is listed in the change review with a per-file diff and undo.

#### Pricing

Verified on 2026-12-15 against the [DeepSeek API pricing page](https://api-docs.deepseek.com/quick_start/pricing) — USD per 1M tokens. Peak hours are 01:00–04:00 and 06:00–10:00 UTC, Monday to Friday (excluding Chinese public holidays); off-peak is half of the peak price.

| Model | Input (cache hit) off-peak / peak | Input (cache miss) off-peak / peak | Output off-peak / peak |
| --- | --- | --- | --- |
| `deepseek-flash` (DeepSeek-V4.1-Flash-1214) | 0.003 / 0.006 | 0.15 / 0.30 | 0.60 / 1.20 |
| `deepseek-v4-pro` (DeepSeek-V4-Pro-0813) | 0.022 / 0.044 | 0.66 / 1.32 | 1.98 / 3.96 |

See the pricing page for the latest numbers before you rely on them.

---

Powered by Pilot
