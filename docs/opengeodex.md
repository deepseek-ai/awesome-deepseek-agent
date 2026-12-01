# Integrate with OpenGeodex

OpenGeodex is a desktop autonomous GIS agent for Windows. Describe a geospatial task in plain language — download data, run an analysis, make a map — and it plans the steps, calls spatial tools, and returns the results and files. The agent's "brain" is the model you configure, and DeepSeek is the recommended choice. The interface is currently in Simplified Chinese; this guide notes the Chinese menu labels alongside the English.

#### 1. Install OpenGeodex

- Requires Windows 10 / 11 (64-bit).
- Download the installer from <https://www.opengeodex.com> and run it. The Microsoft WebView2 runtime is installed automatically if needed.

#### 2. Get a DeepSeek API Key

Create an API key and top up a small balance on the [DeepSeek Open Platform](https://platform.deepseek.com/).

#### 3. Add DeepSeek as the model

Open OpenGeodex and go to **Settings → Models**（设置 → 模型）, then click **Add model**（添加模型）:

1. Set **Provider**（厂商类型）to `DeepSeek`. The service address is pre-filled.
2. Enter the **Model name**（模型名）:
   - `deepseek-flash` — fast, affordable, and supports image input; the default for everyday tasks.
   - `deepseek-v4-pro` — flagship model for complex multi-step analysis (no image input).
   Both offer a 1M-token context window and support reasoning and tool calling.
3. Paste your **API Key**.
4. Click **Test**（测试）to confirm the connection, then **OK**（确定）to save.

You can add both models and switch between them from the model menu under the input box.

#### 4. First run

Sign up or sign in, then describe your task in the input box and press **Enter**. For example:

- "Download the administrative boundary of Beijing and show it in the visualization panel."
- "Convert D:\data\roads.shp to GeoJSON with the coordinate system changed to WGS84."

The agent shows its plan and the tools it calls, then returns the result; produced files appear in the **Products**（产物）panel on the right.

#### Resources

- [OpenGeodex](https://www.opengeodex.com)
- [DeepSeek API docs](https://api-docs.deepseek.com/)
