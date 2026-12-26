[English](./dsh_mobile.md) | [简体中文](./dsh_mobile.zh-CN.md) · [← Back](../README.md)

# 接入 DSH Mobile

DSH Mobile 是 DeepSeek Harness 的开源插件与 Android App（Apache-2.0），让手机经局域网或远程通道安全续上电脑中的 DSH 会话、工作区、消息与工具。DSH 使用 DeepSeek-V4-Pro / DeepSeek-V4-Flash（支持 1M 上下文与 `max` 推理强度）；当前模型名与价格以 [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/) 为准。

#### 1. 安装 DSH 并配置 DeepSeek V4

按官方文档安装 DeepSeek Harness（`dsh`），配置 [DeepSeek API Key](https://platform.deepseek.com/api_keys)，选择 `deepseek-v4-pro` 或 `deepseek-v4-flash`（勿使用已弃用的 V3 名称如 `deepseek-chat`）。DeepSeek V4 支持 100 万 token 上下文，并支持 `max` 推理强度，建议开启以获得最佳编码体验。

#### 2. 安装 DSH Mobile 插件

```bash
dsh plugin --profile web add dsh-mobile@latest
dsh plugin --profile web exec dsh-mobile setup
dsh --profile web
```

重启 DSH，在应用里打开「移动访问」，按向导完成配置。

#### 3. 手机端首次使用

- **局域网**：手机浏览器打开页面，或从 [Releases](https://github.com/saya-ch/dsh-mobile/releases) 安装 Android App 后扫码配对。局域网使用私有 CA；配对授权与局域网/远程访问分别启停。
- **远程通道**：按需启用 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理，或 Android 完整版支持的 iroh 加密直连与中继；公开远程通道使用系统信任证书。
- **续上电脑端会话**：手机端与桌面端共用同一份会话、工作区、消息和工具状态，支持任务完成网页推送；还能在 DSH 对话里用 `/mobile <需求>` 定制手机端。

项目页：https://dsh-mobile.saya.work/
仓库：https://github.com/saya-ch/dsh-mobile
