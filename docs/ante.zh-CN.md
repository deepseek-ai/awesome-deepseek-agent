[English](./ante.md) | [简体中文](./ante.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 接入 Ante

[Ante](https://github.com/AntigmaLabs/ante) 是一个终端编程 Agent，整体只有一个约 15 MB 的 Rust 可执行文件。DeepSeek 是 Ante 的内置供应商：接口地址、1M 上下文和推理强度都已预设好，只需要提供 API Key。

#### 1. 安装 Ante

运行安装脚本（支持 macOS 和 Linux；Windows 请使用 WSL）：

```bash
curl -fsSL https://ante.run/install.sh | bash
```

打开一个新终端，确认安装成功：

```bash
ante --version
```

#### 2. 添加 DeepSeek API Key

在 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 获取 API Key，然后设置环境变量：

```bash
export DEEPSEEK_API_KEY="<你的 DeepSeek API Key>"
```

或者保存一次，之后所有会话都能使用：

```bash
ante auth add deepseek
```

无需配置文件。内置的 `deepseek` 供应商会请求 `https://api.deepseek.com`，上下文窗口为 1,000,000 tokens，最大输出 384,000 tokens，推理强度默认为 `max`。

#### 3. 使用 DeepSeek 运行

在项目目录中启动交互式 Agent：

```bash
cd /path/to/my-project
ante --provider deepseek
```

默认模型为 `deepseek-flash`。如需使用 DeepSeek V4 Pro，指定模型名：

```bash
ante --provider deepseek --model deepseek-v4-pro
```

在会话中输入 `/model` 可切换模型或调整推理强度，输入 `/providers` 可切换供应商。

不进入交互界面、直接执行单个任务：

```bash
ante --provider deepseek -p "给 src/main.rs 加上错误处理"
```

无界面模式、JSONL 服务和通过 ACP 接入编辑器，请参阅 [Ante 文档](https://docs.antigma.ai)。
