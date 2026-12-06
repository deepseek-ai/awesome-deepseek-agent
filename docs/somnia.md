[English](./somnia.md) | [简体中文](./somnia.zh-CN.md) · [← Back](../README.md)

# Use Somnia with DeepSeek Harness

Somnia is an unofficial, independently maintained memory plugin for DeepSeek Harness. It consolidates selected conversation excerpts during idle time, keeps the scope and source of each memory, and provides snapshots for inspection and recovery. [Somnia repository](https://github.com/Cliping2077/somnia) Project site: [cliping2077.github.io/somnia](https://cliping2077.github.io/somnia/). The core is MPL-2.0 and the plugin layer is MIT.

## Install the local bundle

1. With Node.js installed, run `npx @deepseek-ai/dsh web` to start the Harness Web UI. [DeepSeek Harness setup](https://deepseek-harness.github.io/deepseek-harness/en/guide/quickstart)
2. Download and extract the Somnia v1.3.0 source ZIP. In the Harness **Plugins** page, install a local bundle using the absolute path to `packages/dsh-memory` inside the extracted directory. Keep the directory in place because Harness links to it. [Source ZIP](https://github.com/Cliping2077/somnia/archive/refs/tags/v1.3.0.zip)
3. Check that the `dsh-plugin-sleep-memory` bundle and its `memory` plugin are enabled. Restart Harness if the Plugin Manager requests it. [Somnia installation guide](https://github.com/Cliping2077/somnia/blob/v1.3.0/docs/install-dsh.md)

## Configure DeepSeek in Harness

In **Settings → Models**, save your API key in the **DeepSeek** provider. In the session model picker, select `deepseek-v4-pro` or `deepseek-flash`. These models support a **1M-token context window**. For a session that needs maximum reasoning effort, choose **Max** in the picker's effort menu. The plugin uses the Harness default provider and model for background consolidation. Configure credentials and session reasoning effort in Harness. [Harness model configuration](https://deepseek-harness.github.io/deepseek-harness/en/guide/providers) · [DeepSeek model catalog](https://api-docs.deepseek.com/quick_start/pricing/) · [Thinking Mode](https://api-docs.deepseek.com/guides/thinking_mode/)

## Run your first session

1. Select a workspace and start a new session. Use a synthetic preference for this test.

   ```text
   Use the memory tool to save this test preference for the demo project: use dark mode when reviewing drafts.
   ```

2. In the session trace, check for a successful `memory` call with the `save` action. Ask the agent to use `memory` with `search` to look up `dark mode` and check that it returns the test entry.
3. With the default settings, automatic consolidation becomes eligible after ten idle minutes, with at least six hours between automatic attempts. Ask the agent to call `memory` with `state` to inspect the actual consolidation state. The Web UI sleep indicator shows an estimate of idle time. [Somnia installation guide](https://github.com/Cliping2077/somnia/blob/v1.3.0/docs/install-dsh.md)

For an offline example, open the extracted Somnia directory in a terminal with Node.js 22 or later and run `node examples/quickstart.mjs`. It uses synthetic data and a local fixture in place of a model, so it needs neither Harness nor an API key. [Offline example](https://github.com/Cliping2077/somnia/blob/v1.3.0/examples/quickstart.mjs)

## Data and controls

The default store is `~/.dsh/memory/`. It includes a recent conversation buffer, consolidated entries, reports, and snapshots. Somnia redacts common sensitive patterns, but the store and its archives can still contain sensitive information. With a remote model provider, selected excerpts and memory entries can be sent to that provider during consolidation. Removing the bundle leaves memory files on disk. [Somnia installation guide](https://github.com/Cliping2077/somnia/blob/v1.3.0/docs/install-dsh.md) · [Data handling notes](https://github.com/Cliping2077/somnia/blob/v1.3.0/README.md#design-principles)

## DeepSeek API pilot

Somnia's maintainers ran a LoCoMo pilot (measured on v1.0.5) with `deepseek-flash` on 12 questions across three conversations. Exact match was normalized. End-to-end token counts include answering and, for Somnia, three consolidation calls amortized across the 12 questions. The pilot exercised Somnia's core through the DeepSeek API.

| Context supplied | Exact matches | Mean end-to-end tokens per question |
| --- | ---: | ---: |
| No memory | 0/12 | 49 |
| Full transcript | 5/12 | 25,394 |
| Somnia memory plus retrieved excerpts | 3/12 | 2,004 |

On this sample, Somnia used 92.1% fewer end-to-end tokens than the full transcript and answered two fewer questions correctly. [Recorded results](https://github.com/Cliping2077/somnia/blob/9e1e4909aab0f30cb61c81109741de51327d1fd2/eval/results/deepseek-locomo-pilot.json) · [Reproduction instructions](https://github.com/Cliping2077/somnia/blob/9e1e4909aab0f30cb61c81109741de51327d1fd2/README.md#locomo-pilot-with-the-deepseek-api)
