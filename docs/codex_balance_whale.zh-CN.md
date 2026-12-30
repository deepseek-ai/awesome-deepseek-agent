[English](./codex_balance_whale.md) | [简体中文](./codex_balance_whale.zh-CN.md) · [← 返回](../README.zh-CN.md)

# Codex 余额小鲸鱼

Codex 余额小鲸鱼是面向 Windows 的桌面伴随组件和本地 Codex 插件，适用于通过
DeepSeek API 运行 Codex 的用户。它通过可配置的小鲸鱼挂件显示真实 DeepSeek
余额、今日已观测消费、当前峰谷时段、Token 用量和缓存统计。

> 这个伴随组件不会替换模型传输层，也不会修改 Codex 的模型配置。请先按照
> [Codex 接入指南](./codex.zh-CN.md) 把 Codex 连接到 DeepSeek V4。现有 Codex
> 指南支持 `deepseek-v4-pro`、`deepseek-v4-flash`、100 万 Token 上下文，以及
> Codex 模型配置中的 `high` / `max` 推理等级。

#### 1. 环境要求

- Windows 10 或 Windows 11 x64。
- 支持本地插件的 Codex Desktop。
- 已经配置好 Codex 接 DeepSeek，并使用当前 V4 模型名，例如
  `deepseek-v4-pro`、`deepseek-v4-flash`。
- Node.js 24 或更新版本，包含 npm。
- 首次安装需要联网下载 Electron。

#### 2. 安装

克隆项目并运行只读预检：

```powershell
git clone https://github.com/BFLian/deepseek-whale-codex.git
cd deepseek-whale-codex
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts\install-package.ps1 -CheckOnly
```

安装 Codex 插件、透明伴随组件和 Windows 跟随任务：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts\install-package.ps1
```

安装器会在 `%LOCALAPPDATA%\CodexWhale\backups` 保存私有回滚回执。

#### 3. 配置

伴随组件会跟随现有 Codex provider 配置，并复用 Codex 已配置的 DeepSeek
凭据，不需要重复填写 API Key，也不会修改 Codex 使用的模型。

确认 `%USERPROFILE%\.codex\config.toml` 中已经选择 DeepSeek provider。模型名
必须使用当前 DeepSeek V4 名称：

```toml
model = "deepseek-v4-flash"
model_provider = "deepseek"
```

如果使用其他 DeepSeek 余额接口或兼容服务商，可在小鲸鱼的 API 设置中选择
“跟随 Codex 配置”，然后运行“重新检测接口”。

DeepSeek V4 支持最多 100 万 Token 上下文。上下文窗口和推理等级（`high` /
`max`）由 [Codex 接入指南](./codex.zh-CN.md) 中的 Codex / Moon Bridge 配置
决定，不由小鲸鱼修改。

#### 4. 首次运行

1. 打开 Codex Desktop，新建一个聊天以加载插件和 MCP 工具。
2. 小鲸鱼会出现在 Codex 窗口旁；如果处于隐藏状态，可使用已配置的全局快捷键。
3. 点击鲸鱼，显示月匠原版余额和用量气泡。
4. 右键或使用菜单按钮，可配置气泡、角色、音效、吸附和其他选项。
5. 鼠标放在鲸鱼上按中键，可打开 DeepSeek 充值页面。

插件还会提供本地 MCP 工具：

- `whale_balance`：当前 API 余额和已观测用量。
- `whale_usage`：本地每日与历史消费记录。
- `whale_status`：伴随组件、服务商和 Codex 监听状态。
- `whale_open`：显示小鲸鱼。

#### 5. 当前模型适配范围

- **Codex 接 DeepSeek API：完整适配。** 支持真实余额、已观测消费、峰谷时段、
  Token 用量和缓存信息。
- **Codex 接官方 ChatGPT 账号：** 可以运行并记录本地 Token，但当前月匠原版
  前端不会自动切换到 Codex 订阅额度模式，额度显示仍需额外适配。
- **Codex 接 OpenAI API Key：** 可以运行，但 OpenAI 没有与 DeepSeek
  `/user/balance` 对应的公开余额接口，不能查询账户剩余金额。

#### 常见问题

- **没有余额：** 在已安装的插件目录运行
  `node scripts/control.mjs balance`，并确认 Codex 当前 provider 指向 DeepSeek。
- **新聊天里看不到插件：** 安装后请新建 Codex 聊天。
- **挂件没有跟随 Codex：** 运行 `node scripts/control.mjs status`，检查跟随任务
  是否正在运行。
- **需要回退：** 使用安装器生成的私有回滚回执。

#### 相关链接

- [DeepSeek Balance Whale for Codex](https://github.com/BFLian/deepseek-whale-codex)
- [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)
- [Codex 接入指南](./codex.zh-CN.md)
