[English](./dsh_mobile.md) | [简体中文](./dsh_mobile.zh-CN.md) · [← Back](../README.md)

# Integrate with DSH Mobile

DSH Mobile is an open-source (Apache-2.0) plugin and Android app for DeepSeek Harness. It lets your phone securely continue the DSH session, workspace, messages and tools running on your computer, over the local network or through a remote channel. DSH runs DeepSeek-V4-Pro / DeepSeek-V4-Flash (1M context window, `max` reasoning effort supported); see the [DeepSeek API docs](https://api-docs.deepseek.com/) for current models and pricing.

#### 1. Install DSH and configure DeepSeek V4

Install DeepSeek Harness (`dsh`) following its official docs, then configure it with a [DeepSeek API key](https://platform.deepseek.com/api_keys), selecting `deepseek-v4-pro` or `deepseek-v4-flash` (current model names; V3 names such as `deepseek-chat` are deprecated). DeepSeek V4 supports a 1M-token context window and `max` reasoning effort; enable `max` when available for the best coding experience.

#### 2. Install the DSH Mobile plugin

```bash
dsh plugin --profile web add dsh-mobile@latest
dsh plugin --profile web exec dsh-mobile setup
dsh --profile web
```

Restart DSH, then open **移动访问** in the DSH app and follow the setup wizard.

#### 3. First run on your phone

- **LAN**: open the displayed URL on your phone's browser, or install the Android app from [Releases](https://github.com/saya-ch/dsh-mobile/releases) and pair by scanning the QR code. LAN access uses a private CA; pairing authorization and LAN/remote access are toggled separately.
- **Remote**: enable one channel — Tailscale Funnel, cpolar, cloudflared, self-hosted FRP, your own reverse proxy, or iroh for encrypted direct connection (Android full build). Public remote channels use a system-trusted certificate.
- **Continue your desktop session**: the phone shows the same conversations, workspace, messages and tools as the desktop. Task-completion web push is available, and you can use `/mobile <需求>` inside a DSH conversation to customize the mobile layout.

Project page: https://dsh-mobile.saya.work/
Repo: https://github.com/saya-ch/dsh-mobile
