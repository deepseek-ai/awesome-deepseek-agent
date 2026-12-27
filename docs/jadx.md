[English](./jadx.md) | [简体中文](./jadx.zh-CN.md) · [← Back](../README.md)

# Integrate with JadX

[JadX](https://github.com/Lavalx100/JadX) is a macOS desktop assistant. It starts with LM Studio as the local provider. This guide connects the **Assistant** workspace directly to the DeepSeek API.

## Run JadX from source

On an Apple Silicon Mac, install the [JadX prerequisites](https://github.com/Lavalx100/JadX#requirements) including Xcode Command Line Tools, Node.js 20 or later with npm, stable Rust, and LM Studio with its `lms` CLI. You can leave local models unloaded.

```bash
git clone https://github.com/Lavalx100/JadX.git
cd JadX
npm ci
npm run tauri:dev
```

Leave the terminal open while you use JadX. The first launch compiles the desktop app.

## Connect to DeepSeek

1. Create an [API key on the DeepSeek Platform](https://platform.deepseek.com/api_keys). In JadX, open **Settings** (⌘,). If DeepSeek is already active and you need to change the reasoning effort, select **Providers → Use local** first.
2. While LM Studio is still active, open **General**. Set **Thinking** to **On** and **Reasoning effort** to **XHigh**. JadX sends `max` for [`reasoning_effort`](https://api-docs.deepseek.com/guides/thinking_mode). Once you activate DeepSeek, the effort selector is disabled.
3. Choose **Providers → DeepSeek**. Check the fields below before entering your key.

   | Field | Value |
   | --- | --- |
   | **API base URL** | `https://api.deepseek.com` |
   | **Model ID** | `deepseek-v4-pro` or `deepseek-flash` (default) |
   | **Model context limit** | `1000000` (both [models](https://api-docs.deepseek.com/quick_start/pricing) support a 1M-token context) |
   | **API key** | Paste your key here. JadX stores it in macOS Keychain. |

4. Click **Test & list models**. Look for **Connected** and the model count. This checks your key and lists models. You still need to activate the provider.
5. Read **External data sharing**. DeepSeek can receive prompts, chat history, attachments, and tool results. If you agree, check the box and click **Activate DeepSeek**. Wait for **DeepSeek is now active.**
6. Open **Performance → Context window**, set **Context size** to **64K**, and click **Done**. JadX saves this working context for DeepSeek. It uses the remaining space for `max_tokens`, so **Auto** with a short prompt can exceed DeepSeek’s [384K output limit](https://api-docs.deepseek.com/api/create-chat-completion).

## Send a first message

1. In **Assistant**, click **New chat** (⌘N). Check that the header shows **DEEPSEEK** and your model ID.
2. Under **Options**, set **JadX tools** and **Agent mode** to **Off** for a text-only check. Confirm that **Reasoning** shows **XHigh effort**.
3. Send `What is 17 + 25? Reply with just the number.` You should see `42` in the reply. API usage is billed to your DeepSeek account.

To switch back to LM Studio, choose **Settings → Providers → Use local**. Check that **Active inference provider** shows **LOCAL**. The chat header can still show the last model when LM Studio is offline. To delete the key from Keychain, select **DeepSeek → Remove saved API key** in the same panel.
