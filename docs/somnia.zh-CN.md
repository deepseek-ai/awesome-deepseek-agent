[English](./somnia.md) | [简体中文](./somnia.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 在 DeepSeek Harness 中使用 Somnia

Somnia 是由社区独立维护的非官方 DeepSeek Harness 记忆插件。它在空闲时整理选定的对话片段，记录每条记忆的适用范围和来源，并提供快照供查看与恢复。[Somnia 项目仓库](https://github.com/Cliping2077/somnia) 项目官网：[cliping2077.github.io/somnia](https://cliping2077.github.io/somnia/)。核心采用 MPL-2.0 许可，插件层采用 MIT 许可。

## 安装本地组合包

1. 安装 Node.js 后运行 `npx @deepseek-ai/dsh web`，启动 Harness 的 Web UI。[DeepSeek Harness 入门指南](https://deepseek-harness.github.io/deepseek-harness/guide/quickstart)
2. 下载并解压 Somnia v1.3.0 源码 ZIP。在 Harness 的**插件**页面安装本地组合包，填写解压目录下 `packages/dsh-memory` 的绝对路径。Harness 会链接到这个目录，请保留它。[源码 ZIP](https://github.com/Cliping2077/somnia/archive/refs/tags/v1.3.0.zip)
3. 确认 `dsh-plugin-sleep-memory` 组合包及其中的 `memory` 插件均已启用。如果插件管理器提示需要重启，请重启 Harness。[Somnia 安装指南](https://github.com/Cliping2077/somnia/blob/v1.3.0/docs/install-dsh.md)

## 在 Harness 中配置 DeepSeek

打开**设置 → 模型**，在 **DeepSeek** 提供商中保存 API 密钥。在会话的模型选择器中选择 `deepseek-v4-pro` 或 `deepseek-flash`。这两个模型均支持 **100 万 token 上下文窗口**。需要最高推理强度时，在模型选择器的推理等级菜单中选择 **Max**。插件使用 Harness 的默认提供商和模型执行后台整理。凭据与会话的推理等级均在 Harness 中配置。[Harness 模型配置](https://deepseek-harness.github.io/deepseek-harness/guide/providers) · [DeepSeek 模型目录](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) · [思考模式](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode/)

## 首次运行

1. 选中一个工作区并新建会话，用一条虚构的偏好进行测试。

   ```text
   请用 memory 工具为演示项目保存一条测试偏好：审阅草稿时使用深色模式。
   ```

2. 在会话轨迹中确认 `memory` 工具成功执行了 `save` 操作。再让 Agent 通过 `memory` 的 `search` 操作查找“深色模式”，确认结果中有这条测试记忆。
3. 按默认设置，空闲十分钟后可以触发自动整理，两次自动尝试之间至少间隔六小时。让 Agent 调用 `memory` 的 `state` 操作查看实际整理状态。Web UI 的睡眠指示器显示估算的空闲时间。[Somnia 安装指南](https://github.com/Cliping2077/somnia/blob/v1.3.0/docs/install-dsh.md)

也可以先运行离线示例。在解压后的 Somnia 目录中，用 Node.js 22 或更高版本运行 `node examples/quickstart.mjs`。示例使用虚构数据，由本地测试程序代替模型，无需 Harness 或 API 密钥。[离线示例](https://github.com/Cliping2077/somnia/blob/v1.3.0/examples/quickstart.mjs)

## 数据存储与管理

默认存储目录是 `~/.dsh/memory/`，其中包含近期对话缓冲、整理后的记忆、报告和快照。Somnia 会遮蔽常见格式的敏感信息，但存储文件和归档仍可能包含敏感内容。使用远程模型提供商时，后台整理可能会将选定的对话片段和记忆条目发送给该提供商。卸载组合包后，记忆文件会保留在磁盘上。[Somnia 安装指南](https://github.com/Cliping2077/somnia/blob/v1.3.0/docs/install-dsh.md) · [数据处理说明](https://github.com/Cliping2077/somnia/blob/v1.3.0/README.md#design-principles)

## DeepSeek API 小规模试验

Somnia 维护者使用 `deepseek-flash` 对 LoCoMo 的三段对话共 12 道问题进行了试验（基于 v1.0.5 测得）。答案按归一化后是否完全一致计分。端到端 token 数计入答题开销，Somnia 组还将三次整理调用的开销分摊到 12 道题。该试验通过 DeepSeek API 运行 Somnia 的核心模块。

| 提供给模型的上下文 | 答对题数 | 平均每题端到端 token 数 |
| --- | ---: | ---: |
| 无记忆 | 0/12 | 49 |
| 完整对话记录 | 5/12 | 25,394 |
| Somnia 记忆及检索到的对话片段 | 3/12 | 2,004 |

在这组样本中，Somnia 的端到端 token 用量比完整对话记录低 92.1%，少答对两题。[原始结果](https://github.com/Cliping2077/somnia/blob/9e1e4909aab0f30cb61c81109741de51327d1fd2/eval/results/deepseek-locomo-pilot.json) · [复现说明](https://github.com/Cliping2077/somnia/blob/9e1e4909aab0f30cb61c81109741de51327d1fd2/README.md#locomo-pilot-with-the-deepseek-api)
