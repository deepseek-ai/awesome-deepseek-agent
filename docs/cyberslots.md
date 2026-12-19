[English](./cyberslots.md) | [简体中文](./cyberslots.zh-CN.md) · [← Back](../README.md)

# Integrate with CyberSlots

[CyberSlots](https://github.com/seeyaSisyphus/cyberslots) is an open-source (MIT) desktop and mobile PWA workbench that orchestrates 8 local coding CLIs without API proxying — including **DeepSeek Harness (`dsh`)**. It reuses your local CLI configs and credentials directly, supports mid-chat engine switching with preserved context, cross-engine subagent dispatch via MCP, and adversarial multi-agent planning/critique/audit races.

- **GitHub:** <https://github.com/seeyaSisyphus/cyberslots>
- **Releases:** <https://github.com/seeyaSisyphus/cyberslots/releases> (Windows, macOS, Linux)

## 1. Prerequisites

1. Get an API key from the [DeepSeek Platform](https://platform.deepseek.com/api_keys).
2. Install **DeepSeek Harness (`dsh`)** (`>= 0.1.3-alpha.1`; `>= 0.1.5-alpha.1` recommended for native session handover; certified against `0.3.0-rc.2`):

```sh
npm i -g @deepseek-ai/dsh
```

3. Configure your key in either way:

```sh
export DEEPSEEK_API_KEY=<your API key>
```

Or run `dsh web` once and paste the key under **Settings → Models** (stored in `~/.dsh/.credentials.yaml`).

## 2. Install CyberSlots

Download a prebuilt package from the [Releases page](https://github.com/seeyaSisyphus/cyberslots/releases) (`v1.2.1`, Windows / macOS / Linux), or run from source (requires Node.js `>= 22.19` or `>= 24`):

```sh
git clone https://github.com/seeyaSisyphus/cyberslots.git
cd cyberslots
npm install
npm run dev
```

## 3. Configuration

CyberSlots auto-detects `dsh` on your `PATH` and reads `~/.dsh` directly — no extra API config or proxy setup is needed.

To override the detected runtime, open **Settings → Engines → DeepSeek Harness**:

| Setting | Default | Notes |
| ------- | ------- | ----- |
| **CLI path** | Empty (auto-detect) | Explicit path to the `dsh` binary if not on `PATH`. |
| **Source dir** | Empty | Optional path to a local `deepseek-harness` repo (`apps/cli/src/bin.ts`); requires Node `>= 24.9` (override via `DSH_NODE`). |

### Context Window (1M Tokens)

DeepSeek V4 models (`deepseek-v4-pro`, `deepseek-v4-flash`) support up to a **1 million token** context window. CyberSlots does not require a manual `context_window` override for `dsh`: the model catalog omits a static limit, and CyberSlots reads the live window reported by `request/context` events during each session and shows it in the context ring.

### Reasoning Effort (`max`)

CyberSlots reads reasoning effort levels directly from DSH's `models/catalog` response (`off` / `low` / `high` / `max` for DeepSeek models; falls back to `session/modelCatalog` on DSH 0.2.x). Select **`deepseek-v4-pro`** or **`deepseek-v4-flash`** in the composer, then pick **`max`** in the effort selector for complex coding tasks.

## 4. First Run

1. Open **New Session** and choose **DeepSeek Harness**.
2. Pick a model (`deepseek-v4-pro` or `deepseek-v4-flash`), effort (`max`), and a built-in DSH preset:
   - **`standard`** — general coding (search, edit, terminal, subagents)
   - **`ptc`** — batch tool execution via generated code
   - **`minimal`** — terminal-only toolset
   - **`cordis`** — plugin authoring and mode customization
   - **`chat`** — web search and link reading without file edits
3. Send your task. Token usage, cache hits, and cost (peak/off-peak in USD or CNY) are tracked automatically; see the official [DeepSeek pricing page](https://api-docs.deepseek.com/quick_start/pricing) for current rates.

<div align="center">
  <img src="./assets/cyberslots_switch_engine.png" width="720" alt="Switching mid-chat into DeepSeek Harness presets" />
</div>

## 5. Multi-Engine Workflows with DeepSeek

- **Mid-chat engine switching:** Switch or fork between DeepSeek Harness and 7 other CLIs without losing context (native session handover on `dsh >= 0.1.5-alpha.1`).
- **Multi-Model Race:** Pit `deepseek-v4-pro` / `deepseek-v4-flash` against other engines in blind planning → cross-rebuttal → judge synthesis → build → independent audit, with per-stage cost tracking.
- **Cross-engine subagents (XAgent):** Other CLIs (Claude Code, Codex, Kimi Code, opencode, Oh My Pi, Pi, Antigravity) can dispatch DeepSeek Harness as a background subagent via CyberSlots' built-in MCP server. *(Note: DSH itself does not currently call CyberSlots' built-in MCP tools directly as a caller.)*
- **Using other DeepSeek-configured CLIs:** If you already run `deepseek-v4-pro` or `deepseek-v4-flash` inside Claude Code, Codex, Oh My Pi, Pi, or OpenCode using the other guides in this repo, CyberSlots detects and drives them out of the box.

<div align="center">
  <img src="./assets/cyberslots_race_dsh.png" width="780" alt="Multi-Model Race running DeepSeek Harness at max effort alongside Antigravity and opencode" />
</div>
