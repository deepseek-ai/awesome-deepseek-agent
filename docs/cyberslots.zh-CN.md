[English](./cyberslots.md) | [简体中文](./cyberslots.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 在 CyberSlots 中接入 DeepSeek

[CyberSlots](https://github.com/seeyaSisyphus/cyberslots) 是一款开源（MIT）桌面 + 手机 PWA 多引擎编程工作台，零代理直连包括 **DeepSeek Harness（`dsh`）** 在内的 8 个本地编程 CLI。直接复用本机配置与凭据，支持对话中途无缝切引擎、跨引擎 MCP 子代理派发，以及多 Agent 赛马（盲跑规划 → 交叉反驳 → 裁判融合 → 实现 → 独立审计）。

- **GitHub:** <https://github.com/seeyaSisyphus/cyberslots>
- **Releases:** <https://github.com/seeyaSisyphus/cyberslots/releases>（Windows / macOS / Linux）

## 1. 前置准备

1. 在 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 获取 API Key。
2. 安装 **DeepSeek Harness（`dsh`）**（要求 `>= 0.1.3-alpha.1`；原生会话交接建议 `>= 0.1.5-alpha.1`；当前已认证版本 `0.3.0-rc.2`）：

```sh
npm i -g @deepseek-ai/dsh
```

3. 任选一种方式配置密钥：

```sh
export DEEPSEEK_API_KEY=<你的 API Key>
```

或先运行一次 `dsh web`，在 **Settings → Models** 中填入密钥（保存在 `~/.dsh/.credentials.yaml`）。

## 2. 安装 CyberSlots

前往 [Releases 页面](https://github.com/seeyaSisyphus/cyberslots/releases) 下载 `v1.2.1` 安装包（Windows / macOS / Linux），或从源码启动（需要 Node.js `>= 22.19` 或 `>= 24`）：

```sh
git clone https://github.com/seeyaSisyphus/cyberslots.git
cd cyberslots
npm install
npm run dev
```

## 3. 配置说明

CyberSlots 启动时会自动探测 `PATH` 上的 `dsh` 并直接读取 `~/.dsh`，无需重复填写 API Key 或搭建代理。

如需指定运行时，可在 **设置 → 引擎 → DeepSeek Harness** 中调整：

| 配置项 | 默认值 | 说明 |
| ------ | ------ | ---- |
| **CLI 路径** | 留空（自动探测） | 当 `dsh` 不在 `PATH` 时填入可执行文件路径。 |
| **源码目录** | 留空 | 可选：本地 `deepseek-harness` 源码仓库目录（含 `apps/cli/src/bin.ts`）；要求 Node `>= 24.9`（可用 `DSH_NODE` 覆盖）。 |

### 1M 上下文窗口

DeepSeek V4 系列模型（`deepseek-v4-pro`、`deepseek-v4-flash`）支持高达 **100 万 token** 上下文窗口。接入 `dsh` 时无需手动配置 `context_window`：CyberSlots 会在会话内直接读取 `request/context` 事件上报的真实窗口大小，并在上下文圆环中实时展示。

### 思考深度（`max`）

CyberSlots 直接读取 DSH `models/catalog` 接口实报的思考档位（DeepSeek 模型为 `off` / `low` / `high` / `max`；DSH 0.2.x 自动回退到 `session/modelCatalog`），不做硬编码。在输入框选择 **`deepseek-v4-pro`** 或 **`deepseek-v4-flash`** 后，直接把思考档切换为 **`max`** 即可获得最强编码推理效果。

## 4. 首次运行

1. 点击**新建会话**，选择 **DeepSeek Harness**。
2. 选定模型（`deepseek-v4-pro` 或 `deepseek-v4-flash`）、思考深度（`max`）以及 DSH 内置模式（preset）：
   - **`standard`（标准模式）**：常规代码检索、编辑、终端与子代理
   - **`ptc`（PTC 模式）**：通过生成代码批量调用工具后汇总
   - **`minimal`（极简模式）**：仅保留终端工具
   - **`cordis`（创造模式）**：编写插件、定制工具与提示词
   - **`chat`（聊天模式）**：联网搜索与读链接，不读写本地文件
3. 发送任务。内置 Token、缓存命中及高峰/闲时费用统计（USD / CNY），当前官方费率见 [DeepSeek API 定价页](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)。

<div align="center">
  <img src="./assets/cyberslots_switch_engine.png" width="720" alt="对话中途切换至 DeepSeek Harness 各预设模式" />
</div>

## 5. 与多引擎协同

- **中途切换引擎**：在 DeepSeek Harness 与其余 7 个 CLI 之间随时切换或分叉，上下文完整保留（`dsh >= 0.1.5-alpha.1` 走原生会话交接）。
- **多 Agent 赛马**：让 `deepseek-v4-pro` / `deepseek-v4-flash` 与其他引擎同台盲跑规划 → 交叉反驳 → 裁判融合 → 实现 → 独立审计，分阶段记录耗时与费用。
- **跨引擎子代理（XAgent）**：其他引擎（Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、Antigravity）可通过内置 MCP 把 DeepSeek Harness 当后台子代理派发任务。*（注：DSH 自身暂不支持作为调用方直接访问 CyberSlots 内置 MCP 工具。）*
- **复用其他已配 DeepSeek 的 CLI**：如果你已按本仓库其他指南在 Claude Code、Codex、Oh My Pi、Pi、OpenCode 中配好 `deepseek-v4-pro` / `deepseek-v4-flash`，CyberSlots 会自动识别并直接驱动。

<div align="center">
  <img src="./assets/cyberslots_race_dsh.png" width="780" alt="多 Agent 赛马中 DeepSeek Harness 以 max 思考档并行参与规划" />
</div>
