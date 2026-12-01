# 接入 OpenGeodex

OpenGeodex 是 Windows 上的桌面端自主 GIS 智能体。用一句话描述任务——下载数据、做分析、出地图——它会自动规划步骤、调用空间工具，把结果和成果文件交给你。智能体的「大脑」是你自己配置的大模型，推荐用 DeepSeek。

#### 1. 安装 OpenGeodex

- 需要 Windows 10 / 11（64 位）。
- 从 <https://www.opengeodex.com> 下载安装包并双击安装。缺少 Microsoft WebView2 运行时会自动安装。

#### 2. 获取 DeepSeek API Key

到 [DeepSeek 开放平台](https://platform.deepseek.com/) 创建 API Key 并充值少量余额。

#### 3. 把 DeepSeek 添加为模型

打开 OpenGeodex，进入「设置 → 模型」，点「添加模型」：

1. 「厂商类型」选 `DeepSeek`，服务地址自动预置。
2. 填「模型名」：
   - `deepseek-flash`：快、便宜、支持看图，日常任务默认推荐。
   - `deepseek-v4-pro`：旗舰，适合复杂多步骤分析（不支持看图）。
   两者上下文均为 1M，都支持思考模式与工具调用。
3. 粘贴「API Key」。
4. 点「测试」确认连通，再点「确定」保存。

可以把两个模型都添加上，对话时在输入框下方切换。

#### 4. 首次运行

注册或登录后，在输入框里描述任务，按 **Enter** 发送。例如：

- 「下载北京市行政区边界，并在产物可视化里显示出来」
- 「把 D:\data\roads.shp 转成 GeoJSON，坐标系转成 WGS84」

智能体会展示它的规划和调用的工具，最后给出结论；成果文件出现在右侧的「产物」面板里。

#### 相关资源

- [OpenGeodex](https://www.opengeodex.com)
- [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)
