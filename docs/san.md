[English](./san.md) | [简体中文](./san.zh-CN.md) · [← Back](../README.md)

# Integrate with San

[San](https://github.com/genai-io/san) is an open-source terminal agent runtime distributed as a single Go executable. DeepSeek is a built-in provider, so you don't need to configure a custom endpoint for the standard DeepSeek API.

#### 1. Install San

On macOS or Linux with Homebrew:

```bash
brew install genai-io/san/san
```

For Windows and other installation methods, see the [official installation instructions](https://github.com/genai-io/san#installation).

Verify the installation:

```bash
san version
```

#### 2. Connect DeepSeek and select a model

Create an API key on the [DeepSeek Platform](https://platform.deepseek.com/api_keys). Start San in your project directory:

```bash
san
```

In San, enter `/models`, select **DeepSeek**, and paste your key when prompted. Alternatively, set `DEEPSEEK_API_KEY` in your local environment before launching San, then use `/models` to select DeepSeek. Don't commit your key or include it in prompts.

Choose `deepseek-v4-pro` or `deepseek-v4-flash`. Both support up to 1 million tokens of context; you don't need to set a context window manually for the built-in provider.

#### 3. Run your first prompt

In the interactive session, type `Explain what this repository does without changing any files.` and press Enter.

With DeepSeek V4 Pro selected, you can use `/think max` in the interactive session to request maximum reasoning effort. `/think` without an argument cycles through the active model's available settings.

After setting DeepSeek as your default model in San, you can also run a one-shot prompt in a new shell invocation:

```bash
san -p "Explain what this repository does without changing any files."
```

Print mode writes the response to standard output without opening the interactive UI. See San's [Getting Started guide](https://github.com/genai-io/san/blob/main/docs/guides/getting-started.md) and [slash command reference](https://github.com/genai-io/san/blob/main/docs/guides/slash-commands.md) for more options.
