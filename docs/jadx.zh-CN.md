[English](./jadx.md) | [简体中文](./jadx.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 接入 JadX

[JadX](https://github.com/Lavalx100/JadX) 是一款 macOS 桌面助手，默认使用本机的 LM Studio。本指南介绍如何在 **Assistant** 工作区直接调用 DeepSeek API。

## 从源码启动 JadX

在搭载 Apple 芯片的 Mac 上，按 [JadX 的环境要求](https://github.com/Lavalx100/JadX#requirements)安装 Xcode 命令行工具、Node.js 20 或更高版本（含 npm）、稳定版 Rust，以及 LM Studio 和它的命令行工具 `lms`。无需加载本地模型。

```bash
git clone https://github.com/Lavalx100/JadX.git
cd JadX
npm ci
npm run tauri:dev
```

首次启动时需要编译桌面应用。使用 JadX 期间请保持终端窗口开启。

## 配置 DeepSeek

1. 在 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys)创建 API 密钥。打开 JadX 的 **Settings**（⌘,）。如果已启用 DeepSeek 且需要调整思考强度，请先选择 **Providers → Use local**。
2. 在 LM Studio 仍处于启用状态时，打开 **General**，将 **Thinking** 设为 **On**，将 **Reasoning effort** 设为 **XHigh**。此时 JadX 会将请求中的 [`reasoning_effort`](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode) 设为 `max`。启用 DeepSeek 后，思考强度选项会变灰。
3. 选择 **Providers → DeepSeek**，核对下表中的设置后再填入密钥。

   | 字段 | 填写内容 |
   | --- | --- |
   | **API base URL** | `https://api.deepseek.com` |
   | **Model ID** | `deepseek-v4-pro` 或 `deepseek-flash`（默认） |
   | **Model context limit** | `1000000`（两款[模型](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)均支持 100 万 token 的上下文） |
   | **API key** | 在此处粘贴密钥。JadX 会将密钥保存在 macOS 钥匙串中。 |

4. 点击 **Test & list models**。看到 **Connected** 和可用模型数量，说明密钥验证成功，已获取模型列表。接下来还需要启用 DeepSeek。
5. 阅读 **External data sharing** 提示。JadX 可能会将提示词、对话历史、附件和工具结果发送给 DeepSeek。如果同意，请勾选确认框，点击 **Activate DeepSeek**，等待界面显示 **DeepSeek is now active.**
6. 打开 **Performance → Context window**，将 **Context size** 设为 **64K**，然后点击 **Done**。JadX 会为 DeepSeek 保存此设置，并根据剩余的上下文空间设置 `max_tokens`。如果选择 **Auto**，提示词较短时，`max_tokens` 可能超出 DeepSeek 的 [384K 输出上限](https://api-docs.deepseek.com/zh-cn/api/create-chat-completion)。

## 发送第一条消息

1. 在 **Assistant** 中点击 **New chat**（⌘N），确认顶部显示 **DEEPSEEK** 和所选模型的 ID。
2. 打开 **Options**，将 **JadX tools** 和 **Agent mode** 都设为 **Off**，先测试纯文本对话。确认 **Reasoning** 下方显示 **XHigh effort**。
3. 发送 `17 加 25 等于多少？只回复数字。`，回复中应显示 `42`。本次 API 调用会从你的 DeepSeek 账户扣费。

如需切回 LM Studio，请选择 **Settings → Providers → Use local**，并确认 **Active inference provider** 显示 **LOCAL**。如果 LM Studio 处于离线状态，对话顶部可能仍会显示上次使用的模型。如需从钥匙串中删除密钥，请在同一面板中选择 **DeepSeek → Remove saved API key**。
