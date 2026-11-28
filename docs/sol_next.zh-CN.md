[English](./sol_next.md) | [简体中文](./sol_next.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 在 Sol Next（`v0.1.0-beta`）中接入 DeepSeek

[Sol Next](https://github.com/chongyangzhang92-hub/Sol-Next)（`v0.1.0-beta` 第一版公开测试版，Apache-2.0，作者：**重阳**）是面向 **Android 10–16**（*当前不支持鸿蒙系统*）的开源 System-0 自主移动智能体参考实现，同仓公开完整中英文研究论文（`paper/`）。

项目核心聚焦**快**与**省 Token**：通过 System-0 零上下文膨胀递归技能结晶（`ΔC_prompt = 0`，高频任务 `5–200 ms`、0 Token）、七层关键路径延迟工程（10 步任务 `28.4 s → 3.82 s → 0.145 s`）、双级界面树压缩（首跑省 90.7% Token）、1:1 后台独立虚拟屏与 `390 ms` 端侧离线语音，显著降低日常手机智能体的等待时间与 Token 账单。

#### 1. 安装第一版公开测试版（零内置密钥）

从 [GitHub Releases](https://github.com/chongyangzhang92-hub/Sol-Next/releases/tag/v0.1.0-beta) 下载 `Sol-Next-v0.1.0-beta-arm64.apk`，或通过零依赖 Rust 2024 CLI 校验安装：

```bash
git clone https://github.com/chongyangzhang92-hub/Sol-Next.git && cd Sol-Next
cargo build --release --bins
./target/release/sol-cli install --verify-sha256 --grant-permissions --json
```

#### 2. 配置自有 DeepSeek API 密钥（BYOK）

1. 打开 **Sol Next → 设置 → 模型与 API 服务商**；
2. 选择 **DeepSeek**（`https://api.deepseek.com/v1`），填入自己的 API Key 与模型名称（顶部菜单支持保留地址密钥一键只换模型名）；
3. 可选桌面协同：通过 `./target/release/sol-mcp` 接入任意支持 stdio MCP 协议的桌面客户端。
