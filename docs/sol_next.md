[English](./sol_next.md) | [简体中文](./sol_next.zh-CN.md) · [← Back](../README.md)

# Integrate DeepSeek with Sol Next (`v0.1.0-beta`)

[Sol Next](https://github.com/chongyangzhang92-hub/Sol-Next) (`v0.1.0-beta` First Public Beta, Apache-2.0, authored by **Chongyang**) is an open-source reference implementation of **System-0 Autonomous Mobile Agents** for **Android 10–16** *(HarmonyOS is not supported)*, published alongside its companion research monograph (`paper/`).

Focused on **execution speed** and **token efficiency**, Sol Next combines zero-context-bloat System-0 skill crystallization (`ΔC_prompt = 0`, `5–200 ms`, `0` LLM tokens on repeated tasks), seven-layer critical-path optimization (`28.4 s → 3.82 s → 0.145 s`), two-stage Rust/Kotlin UI-tree compression (`-90.7%` first-run tokens), 1:1 background VirtualDisplay execution, and offline `390 ms` Matcha-TTS voice.

#### 1. Install Sol Next (Zero Embedded Secrets)

Download `Sol-Next-v0.1.0-beta-arm64.apk` from [GitHub Releases](https://github.com/chongyangzhang92-hub/Sol-Next/releases/tag/v0.1.0-beta) or install via the bundled zero-dependency Rust 2024 CLI:

```bash
git clone https://github.com/chongyangzhang92-hub/Sol-Next.git && cd Sol-Next
cargo build --release --bins
./target/release/sol-cli install --verify-sha256 --grant-permissions --json
```

#### 2. Configure DeepSeek (BYOK)

1. Open **Sol Next → Settings → Model & API Providers**.
2. Select **DeepSeek** (`https://api.deepseek.com/v1`), enter your own DeepSeek API key, choose your model (with 1-tap Model-Name-Only switching), and verify connectivity.
3. Optional desktop integration: attach `./target/release/sol-mcp` as a stdio MCP Server in Claude Code, Cursor, or any MCP client.
