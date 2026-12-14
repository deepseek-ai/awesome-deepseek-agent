[English](./near.md) | [简体中文](./near.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 接入 Near

Near 是本地优先的桌面智能体工作区，支持分身与群聊、技能、MCP、知识库，并内置 DeepSeek 服务商。

- **GitHub：** <https://github.com/DemonDamon/AgenticX>
- **网站：** <https://www.agxbuilder.com>

#### 1. 安装 Near

从 [AgenticX Releases](https://github.com/DemonDamon/AgenticX/releases) 下载桌面端安装包。

现有安装包：

- macOS Apple Silicon（`.dmg`）
- Windows x64（`.exe`）

#### 2. 配置 DeepSeek 服务商

打开 Near，点击侧栏底部的齿轮图标，进入**设置**。

1. 打开**模型服务**，选择 **DeepSeek**。
2. 把 [DeepSeek API Key](https://platform.deepseek.com/api_keys) 粘贴到 **API 密钥**。**API 地址**留空，Near 会使用 `https://api.deepseek.com/v1`。
3. 点击**检测**，确认密钥可用。
4. 点击**从 API 获取模型**。在列表里只把 **`deepseek-v4-pro`** 和 **`deepseek-v4-flash`** **设为可见**。
5. 打开 DeepSeek 的**启用**开关。

#### 3. 开始对话

在聊天输入区打开模型切换器，选择 **`deepseek-v4-pro`**（或 **`deepseek-v4-flash`**）。

把鼠标悬停在该模型行上，在卡片里设置：

- **思考模式**保持开启。Near 会在请求里发送 `thinking: { "type": "enabled" }`。保持开启后，工具调用才能把 `reasoning_content` 回传给接口。
- **思考强度**选**超高**。这会发送 `reasoning_effort: "max"`。选**高**则发送 `reasoning_effort: "high"`。
- **上下文窗口**选 **1M**。卡片里还有 300K；**1M** 才是 DeepSeek V4 的上下文（1,048,576 tokens）。

发送一条消息。回复会以思考模式、最大推理强度和 1M 上下文运行。

#### 4. 进一步使用

- **知识库。** 在**设置 → 知识库**加入文档，再用 DeepSeek V4 在对话里提问。
- **MCP。** 在**设置 → MCP** 添加服务。DeepSeek V4 的对话可以调用这些工具。
- **技能。** 在**设置 → 技能配置**里打开需要的技能。
- **群聊。** 添加分身，在同一个会话里和多个智能体对话，模型选用 DeepSeek V4。
