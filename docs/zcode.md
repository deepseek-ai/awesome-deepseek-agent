[English](./zcode.md) | [简体中文](./zcode.zh-CN.md) · [← Back](../README.md)

# Integrate with ZCode

ZCode is an AI coding workspace from Z.ai (Zhipu AI), available as a desktop app, a browser interface, and a terminal agent. Besides its built-in GLM models, ZCode supports **custom model providers** that speak the Anthropic or OpenAI protocol, so you can connect DeepSeek with your own API key.

- **GitHub:** <https://github.com/zai-org/ZCode>
- **Website:** <https://zcode.z.ai>
- **Docs:** <https://zcode.net.cn/en/docs/configuration>

#### 1. Install ZCode

Download the installer for your platform from the [ZCode official website](https://zcode.z.ai/cn#all-downloads) and install it:

- macOS (`.dmg`, Apple Silicon and Intel)
- Windows (`.exe`, x64 and ARM64)
- Linux (`.AppImage` / `.deb` / `.rpm`, x64 and ARM64)

On first launch, the welcome screen offers **Use API Key** alongside the Z.ai / BigModel account options. Choose **Use API Key** to jump straight to the model provider settings.

#### 2. Get a DeepSeek API Key

Create an API key on the [DeepSeek Platform](https://platform.deepseek.com/api_keys) and copy it.

#### 3. Add DeepSeek as a Provider

Open the **Model settings** panel: click the model name at the bottom of the chat box and choose **Manage models**, or open **Settings → Model settings**.

1. Click **Add provider** and select **DeepSeek** from the provider templates. ZCode fills in the DeepSeek template: API format **Anthropic messages**, Base URL `https://api.deepseek.com/anthropic`, and the models `deepseek-flash` and `deepseek-v4-pro`.
2. Paste your DeepSeek API key into **API key**.
3. Click **Save**, then turn on **Enable provider**.

To create the provider manually instead, click **Create custom provider** and fill in:

| Field | Value |
| --- | --- |
| Name | `DeepSeek` |
| API format | `Anthropic messages (/anthropic/v1/messages)` |
| Base URL | `https://api.deepseek.com/anthropic` |
| API key | Your DeepSeek API Key |

Then click **Add model** and add the model IDs `deepseek-flash` and `deepseek-v4-pro`.

> To use DeepSeek's OpenAI-compatible endpoint instead, select `Chat completions (/v1/chat/completions)` as the API format and set the Base URL to `https://api.deepseek.com/v1`.

#### 4. Set the 1M Context Window

DeepSeek V4 models support a **1M-token (1,000,000) context window** and up to **384K (384,000) output tokens**. In **Model settings**, open the DeepSeek provider, click **Edit model settings** on `deepseek-v4-pro` (or `deepseek-flash`), and set:

| Field | Value |
| --- | --- |
| Context window | `1000000` |
| Max output tokens (optional) | `384000` |

Save the model, then repeat for the other one. The new context window applies to new sessions. If ZCode's recommended configuration has already filled in the context window, keep it as is.

> ZCode pins any model whose ID ends with `[1m]` (for example `deepseek-v4-pro[1m]`) to a 1M context window, so you can also add the models with that suffix instead of editing the context window manually.

#### 5. Start Using DeepSeek

1. Open your project folder as a workspace.
2. Select `deepseek-v4-pro` or `deepseek-flash` from the model selector in the chat box.
3. In the chat toolbar, set **Reasoning effort** to **Max**. DeepSeek V4 models have thinking enabled by default, and ZCode maps **Max** to DeepSeek's highest effort level (`output_config.effort: "max"` on Anthropic-format endpoints, `reasoning_effort: "max"` on OpenAI-format endpoints).
4. Send a prompt to verify the connection.

#### Notes

- `deepseek-flash` is the current model name for DeepSeek's Flash model (now DeepSeek-V4.1-Flash-1214). The older name `deepseek-v4-flash` is still accepted as an alias and billed at the same price.
- `deepseek-flash` accepts image input; `deepseek-v4-pro` is text-only.
- DeepSeek usage is billed to your DeepSeek API account. See [Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing) for current rates.
- ZCode matches model capabilities (reasoning levels, input modalities, output limit) from the model ID, Base URL, and API format. If you use a custom model ID, configure them manually under **Advanced settings**.

#### Troubleshooting

- **The model does not appear in the model selector:** Confirm the provider and the models are enabled, create a new session after saving, and click **Test model** in the provider settings to check connectivity.
- **`401` or authentication errors:** Check that the API key is correct and has no extra spaces, and that you pasted it into **API key** rather than the Base URL field.
- **`404` or model not found:** Check that the model ID is exactly `deepseek-flash` or `deepseek-v4-pro`.
- **`400` or bad request:** Check that the API format matches the Base URL (`Anthropic messages` with `https://api.deepseek.com/anthropic`, or `Chat completions` with `https://api.deepseek.com/v1`), and that the context window does not exceed 1,000,000.
- **Network errors while the terminal works:** ZCode does not read the system `HTTP_PROXY` / `HTTPS_PROXY` variables. Configure the proxy in **Settings → General → HTTP Proxy** and restart ZCode.
