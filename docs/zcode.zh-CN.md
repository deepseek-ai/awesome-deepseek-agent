[English](./zcode.md) | [简体中文](./zcode.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 接入 ZCode

ZCode 是智谱 Z.ai 推出的 AI 编程工作台，提供桌面应用、浏览器界面与终端 Agent。除内置的 GLM 模型外，ZCode 还支持 **自定义模型供应商**，可以通过 Anthropic 或 OpenAI 协议接入 DeepSeek，只需填写自己的 API Key，无需代理或额外工具。

- **GitHub：** <https://github.com/zai-org/ZCode>
- **官网：** <https://zcode.z.ai/cn>
- **文档：** <https://zcode.net.cn/en/docs/configuration>

#### 1. 安装 ZCode

前往 [ZCode 官网](https://zcode.z.ai/cn#all-downloads) 下载对应平台的安装包并安装：

- macOS（`.dmg`，支持 Apple Silicon 与 Intel）
- Windows（`.exe`，支持 x64 与 ARM64）
- Linux（`.AppImage` / `.deb` / `.rpm`，支持 x64 与 ARM64）

首次启动时，欢迎页在连接 Z.ai / 智谱大模型账号的选项之外，还提供 **使用 API Key** 选项。没有 Z.ai / BigModel 账号的用户选择 **使用 API Key**，即可直接进入模型供应商设置。

#### 2. 获取 DeepSeek API Key

在 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 创建一个 API Key 并复制。

#### 3. 添加 DeepSeek 供应商

打开 **模型设置** 面板：点击聊天输入框底部的模型名称并选择 **管理模型**，或在 **设置 → 模型设置** 中打开。

1. 点击 **添加供应商**，在供应商模板中选择 **DeepSeek**。ZCode 会自动带出 DeepSeek 模板：API 格式为 **Anthropic Messages**，Base URL 为 `https://api.deepseek.com/anthropic`，并内置模型 `deepseek-flash` 与 `deepseek-v4-pro`。
2. 将 DeepSeek API Key 粘贴到 **API Key** 字段。
3. 点击 **保存**，然后打开 **启用供应商** 开关。

如果想手动创建供应商，点击 **创建自定义供应商** 并填写：

| 字段 | 值 |
| --- | --- |
| 名称 | `DeepSeek` |
| API 格式 | `Anthropic Messages (/anthropic/v1/messages)` |
| Base URL | `https://api.deepseek.com/anthropic` |
| API Key | 你的 DeepSeek API Key |

然后点击 **添加模型**，添加模型 ID `deepseek-flash` 与 `deepseek-v4-pro`。

> 如果你想改用 DeepSeek 的 OpenAI 兼容接口，将 **API 格式** 选择为 `Chat Completions (/v1/chat/completions)`，并把 Base URL 填为 `https://api.deepseek.com/v1`。

#### 4. 设置 1M 上下文窗口

DeepSeek V4 系列模型支持最高 **100 万 token（1,000,000）上下文窗口**，最大输出 **384K（384,000）token**。在 **模型设置** 中打开 DeepSeek 供应商，对 `deepseek-v4-pro`（或 `deepseek-flash`）点击 **编辑模型配置**，设置：

| 字段 | 值 |
| --- | --- |
| 上下文窗口 | `1000000` |
| 最大输出 Token（可选） | `384000` |

保存后对另一个模型重复操作。新的上下文窗口会在新会话中生效。如果 ZCode 的推荐配置已经填好了上下文窗口，可以保持不变。

> ZCode 会把名称以 `[1m]` 结尾的模型（如 `deepseek-v4-pro[1m]`）固定为 1M 上下文窗口，也可以直接用带后缀的模型 ID 代替手动修改。

#### 5. 开始使用 DeepSeek

1. 用 ZCode 打开你的项目目录作为工作区。
2. 在聊天输入框的模型选择器中选择 `deepseek-v4-pro` 或 `deepseek-flash`。
3. 在聊天工具栏把 **推理强度** 设为 **最高**。DeepSeek V4 系列默认开启思考模式，ZCode 会把 **最高** 映射为 DeepSeek 的最高档 `output_config.effort: "max"`（Anthropic 格式接口）或 `reasoning_effort: "max"`（OpenAI 格式接口）。
4. 发送一条消息验证连接。

#### 说明

- `deepseek-flash` 是 DeepSeek Flash 模型当前的模型名（现已升级为 DeepSeek-V4.1-Flash-1214）。旧名称 `deepseek-v4-flash` 仍可作为别名调用，并按相同价格计费。
- `deepseek-flash` 支持图片输入；`deepseek-v4-pro` 仅支持文本。
- DeepSeek 用量由你的 DeepSeek API 账户结算，当前价格见 [模型 & 价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)。
- ZCode 会根据模型 ID、Base URL 和 API 格式自动匹配模型能力（推理档位、输入类型、输出上限）；如使用自定义模型 ID，请在模型的 **高级设置** 中手动配置。

#### 常见问题

- **模型选择器里看不到 DeepSeek 模型**：确认供应商和模型已启用，保存后新建会话，并在供应商设置中点击 **测试模型** 检查连通性。
- **`401` 或鉴权失败**：检查 API Key 是否正确、是否带有多余空格，确认填写在 **API Key** 字段而不是 Base URL。
- **`404` 或找不到模型**：确认模型 ID 精确为 `deepseek-flash` 或 `deepseek-v4-pro`。
- **`400` 或请求参数错误**：确认 API 格式与 Base URL 匹配（`Anthropic Messages` 对应 `https://api.deepseek.com/anthropic`，`Chat Completions` 对应 `https://api.deepseek.com/v1`），且上下文窗口不超过 1,000,000。
- **终端能联网但 ZCode 无法联网**：ZCode 默认不读取系统 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量，请在 **设置 → 常规 → HTTP 代理** 中配置代理并重启 ZCode。
