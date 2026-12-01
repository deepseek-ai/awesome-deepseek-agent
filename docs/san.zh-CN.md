[English](./san.md) | [简体中文](./san.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 接入 San

[San](https://github.com/genai-io/san) 是一个开源的终端 Agent 运行时，以单个 Go 可执行文件分发。San 内置 DeepSeek 提供商，使用标准 DeepSeek API 时无需配置自定义端点。

#### 1. 安装 San

在 macOS 或 Linux 上使用 Homebrew：

```bash
brew install genai-io/san/san
```

Windows 和其他安装方式请参阅 [官方安装说明](https://github.com/genai-io/san#installation)。

验证安装：

```bash
san version
```

#### 2. 接入 DeepSeek 并选择模型

在 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 创建 API Key，然后在项目目录中启动 San：

```bash
san
```

在 San 中输入 `/models`，选择 **DeepSeek**，按提示粘贴 API Key。也可以在启动 San 之前在本地环境中设置 `DEEPSEEK_API_KEY`，再通过 `/models` 选择 DeepSeek。请勿提交 API Key 或将它写入提示词。

选择 `deepseek-v4-pro` 或 `deepseek-v4-flash`。两者均支持最多 100 万 token 的上下文；使用内置提供商时，无需手动配置上下文窗口。

#### 3. 发送第一条提示词

在交互会话中输入 `请解释这个仓库的用途，不要修改任何文件。`，然后按 Enter。

选用 DeepSeek V4 Pro 时，可以在交互会话中输入 `/think max`，请求最高推理强度。不带参数的 `/think` 会在当前模型支持的档位间循环切换。

在 San 中将 DeepSeek 设为默认模型后，也可以从命令行单次运行：

```bash
san -p "请解释这个仓库的用途，不要修改任何文件。"
```

输出模式会将回复写入标准输出，不打开交互界面。更多用法请参阅 San 的 [入门指南](https://github.com/genai-io/san/blob/main/docs/guides/getting-started.md) 和 [斜杠命令参考](https://github.com/genai-io/san/blob/main/docs/guides/slash-commands.md)。
