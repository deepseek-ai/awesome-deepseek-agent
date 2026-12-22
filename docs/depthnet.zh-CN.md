[English](./depthnet.md) | [简体中文](./depthnet.zh-CN.md)

# 集成 DepthNet

[DepthNet](https://github.com/rnr1721/depthnet) 是一个开源、可自托管的持久化 AI 智能体平台。智能体拥有长期记忆（向量记忆、日志、知识库），以自主循环的方式运行，可按自己的计划唤醒，通过网页聊天、Telegram 或语音进行交流，并能使用各种工具：沙箱中的终端与代码执行、浏览器、MCP 服务器、技能（Skills）。

DepthNet 原生支持 DeepSeek，包括思考模式（thinking）和推理强度（reasoning effort）。

#### 1. 安装 DepthNet

需要 Docker、Docker Compose、Git 和 Make。

```bash
git clone https://github.com/rnr1721/depthnet.git
cd depthnet
chmod +x ./docker/manager.sh
make setup            # 交互式：URL、时区、数据库密码
make start
make logs             # 首次启动需要构建几分钟
```

打开你的 `APP_URL`，使用 `admin@example.com` / `admin123` 登录。首次登录后请立即修改密码。

#### 2. 配置 DeepSeek

在 Docker 部署中，DeepSeek 提供方默认已启用。如需为所有预设统一设置密钥，请编辑 `.env`：

```env
AI_DEEPSEEK_ENABLED=true
DEEPSEEK_API_KEY=<你的 DeepSeek API Key>
DEEPSEEK_MODEL=deepseek-v4-pro
```

然后重启：`make restart`。

也可以在管理面板中为每个预设单独设置密钥。

在管理面板中创建一个预设（即一个智能体），引擎选择 **DeepSeek**。推荐设置：

| 字段 | 值 |
| ---- | -- |
| Model | `deepseek-v4-pro`（或 `deepseek-flash`，更快更便宜）。模型列表从 DeepSeek API 加载。 |
| Thinking mode | `Enabled` |
| Reasoning effort | `Max`，最适合编程和多步骤智能体任务 |
| Max tokens | `32768` 或更高。开启思考后，推理内容也计入该上限；V4 的上限为 384K。 |

预设表单中还提供了 DeepSeek V4 的现成预设：*Agent / Coding*（Pro，开启思考，最大推理强度）、*Conversation*（Pro，关闭思考）和 *Fast*（Flash，关闭思考）。

DeepSeek V4 支持 **100 万 token 的上下文窗口**。在 DepthNet 中，发送给模型的历史长度按消息条数在每个预设中设置（**Max Context Limit**，以及用于大量工具操作的 **Context limit in production mode**），因此可以放心调大，不会触及模型的上限。

思考模式可以与工具调用配合使用：DepthNet 会保存模型的 `reasoning_content`，并按照 DeepSeek API 的要求在每次工具调用后将其回传。若要获得完整的智能体能力，请将预设的 **Agent Result Mode** 设为 `tool_calls`（原生工具调用）。

其他任何 DeepSeek 请求字段都可以以 JSON 形式填写在 **Extra request body (JSON)** 中，它会覆盖上面的选项，例如 `{"reasoning_effort": "high"}`。

#### 3. 开始使用

打开聊天页面，选择该预设并与它对话。若想让智能体在你发消息的间隙自主工作，请在聊天中打开 **Model is active**：智能体随后会按循环（每隔 **Loop Interval** 秒）思考和行动，并使用它的工具和记忆。

文档：[功能](https://github.com/rnr1721/depthnet/blob/main/docs/features.md) · [插件](https://github.com/rnr1721/depthnet/blob/main/docs/plugins/README.md) · [安装](https://github.com/rnr1721/depthnet/blob/main/docs/installation/docker.md)
