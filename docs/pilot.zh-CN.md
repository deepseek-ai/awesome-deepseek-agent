[English](./pilot.md) | [简体中文](./pilot.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 接入 Pilot

Pilot 是一款开源的桌面端 AI 编程 Agent（Electron），在真实的本地工作区文件夹里工作：读写文件、执行命令、按需请求审批，并为每轮改动保留回退点，方便审查与撤销。它通过 OpenAI 兼容接口接入 DeepSeek，支持 DeepSeek-V4 模型（`deepseek-flash` / `deepseek-v4-pro`）的 1M token 上下文、最高 384K 输出、思考模式以及到 `max` 的 `reasoning_effort`。

- **GitHub：** <https://github.com/yunjianmanbu/pilot>
- **下载：** <https://pilot.medpilot.cc/#download>

#### 1. 安装 Pilot

从 <https://pilot.medpilot.cc/#download> 下载 Windows、macOS 或 Linux 安装包并运行。

也可以从源码运行（需要 Node.js 22.12+ 和 pnpm 11+）：

```sh
git clone https://github.com/yunjianmanbu/pilot.git
cd pilot/pilot
pnpm install
pnpm dev
```

#### 2. 配置 DeepSeek

1. 打开侧边栏的 **模型** 页。在 <https://platform.deepseek.com/api_keys> 创建 API Key。在 **模型** 页编辑默认的模型资源（或点击 **添加模型资源**），填写：
   - **模型** —— `deepseek-flash`（默认）或 `deepseek-v4-pro`，可从下拉选择，也可直接手填。`deepseek-flash` 目前由 DeepSeek-V4.1-Flash-1214 提供服务；旧名 `deepseek-v4-flash` 仍可调用，按 Flash 价格计费。
   - **Base URL** —— `https://api.deepseek.com`（默认资源已填好）。也接受 Anthropic 协议地址 `https://api.deepseek.com/anthropic`。
   - **API Key** —— 粘贴密钥。密钥仅保存在本机并加密，保存后不再回显。
   点击 **保存**，再在卡片上点击 **测试连接**。
2. 打开 **设置 → 运行参数**：
   - **上下文预算** —— 默认 `1000000` tokens。Pilot 会预留少量安全余量，并按所选模型的真实窗口收敛，因此 DeepSeek-V4 可以使用它的 1M token 上下文。
   - **单次输出上限** —— 可填 `512`–`384000`。DeepSeek-V4 最高支持 384K 输出，默认值为 `16384`，单个回答需要更长时再上调。
   - **思考努力** —— `默认` / `低` / `高` / `最高`。选 `最高` 会在 OpenAI 兼容请求里发送 `"reasoning_effort": "max"`；选 `默认` 则不发送该字段，由 DeepSeek 使用自身默认值（`high`）。DeepSeek-V4 的思考模式默认开启，Pilot 不会关闭它；流式返回的 `reasoning_content` 会作为推理过程展示。

也可以在首次启动前用环境变量设置默认值：

| 环境变量 | 作用 |
| --- | --- |
| `PILOT_API_KEY` | 首次启动使用的 API Key |
| `PILOT_BASE_URL` | 覆盖默认 Base URL |
| `PILOT_MODEL` | 覆盖默认模型 |
| `PILOT_USER_DATA_DIR` | 覆盖 Electron 的 userData 目录 |

#### 3. 首次运行

1. 选择一个工作区文件夹。文件编辑限定在该文件夹内；需要触达文件夹之外的操作（例如 shell 命令）会按所选执行模式在必要时请求确认。
2. 在输入框选择执行模式：**全部自动**、**只读自动** 或 **逐条审批**。
3. 在对话框里描述任务并回车。Agent 写过的每个文件都会出现在改动审查里，并带有逐文件 diff 与撤销。

#### 价格

已于 2026-12-15 对照 [DeepSeek API 定价页](https://api-docs.deepseek.com/zh-cn/quick_start/pricing) 核对，单位：人民币元 / 百万 tokens。高峰时段为北京时间周一至周五 9:00–12:00、14:00–18:00（不含法定节假日）；空闲时段价格为高峰的一半。

| 模型 | 输入（缓存命中）空闲 / 高峰 | 输入（缓存未命中）空闲 / 高峰 | 输出 空闲 / 高峰 |
| --- | --- | --- | --- |
| `deepseek-flash`（DeepSeek-V4.1-Flash-1214） | 0.02 / 0.04 | 1 / 2 | 4 / 8 |
| `deepseek-v4-pro`（DeepSeek-V4-Pro-0813） | 0.15 / 0.30 | 4.5 / 9.0 | 13.5 / 27.0 |

使用前请以官方定价页的最新数字为准。

---

Powered by Pilot
