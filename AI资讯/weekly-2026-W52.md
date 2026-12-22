# AI 每周综述 2026-W52

> 依据本 ISO 周已生成的周一日报，补充此前公开资料。周内后续事件尚未发生。

## 本周最重要的事

- **Claude Opus 5.6 / Sonnet 5.6** [来源](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)。企业模型同时服务复杂分析与高频任务。 复杂视觉判断及长任务检查容易遗漏。
- **Gemini Helium** [来源](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)。高吞吐 Agent 工作流需要降低每次任务成本。 多步任务中输出 token 和延迟累积。
- **Gemini Live 1 / Live Duplex 1** [来源](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)。实时语音 Agent 需要持续处理音视频。 串行交互容易产生停顿，打断处理困难。
- **GPT API 模型更新** [来源](https://help.openai.com/en/articles/9624314-model-release-notes)。模型通过 API 为分析和研究工作提供能力。 不同任务需要平衡推理成本与完成质量。

## 大模型与 LLM 技术解读

### Claude Opus 5.6 / Sonnet 5.6

- 背景 企业模型同时服务复杂分析与高频任务。
- 问题 复杂视觉判断及长任务检查容易遗漏。
- 方法 两款模型保留 thinking，提供 effort 调节，官方未公开完整训练架构。
- 效果 Anthropic 报告 FrontierCode 2.0 中 Opus 在 Medium effort 得分 56%，前代 31%；这是发布方展示的结果。
- 来源 [官方材料](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

### Gemini Helium

- 背景 高吞吐 Agent 工作流需要降低每次任务成本。
- 问题 多步任务中输出 token 和延迟累积。
- 方法 Google 将模型定位于高频复杂任务，强调输出效率；详细架构未公开。
- 效果 Google 称相对 Hydrogen 使用超过 40% 更少输出 token，属于厂商测试，暂无独立评测。
- 来源 [官方材料](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

### Gemini Live 1 / Live Duplex 1

- 背景 实时语音 Agent 需要持续处理音视频。
- 问题 串行交互容易产生停顿，打断处理困难。
- 方法 Live 1 面向多语言对话，Duplex 1 在说话时继续接收音视频；两者支持 Live Interactions API。
- 效果 Google 引用 Artificial Analysis 排名及 Hume 评测；排名随版本变化，需核对测试条件。
- 来源 [官方材料](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

### GPT API 模型更新

- 背景 模型通过 API 为分析和研究工作提供能力。
- 问题 不同任务需要平衡推理成本与完成质量。
- 方法 发布记录提供模型版本与可用性，具体训练机制以公开技术材料为准。
- 效果 发布说明不足以判断具体任务收益，暂无独立评测。
- 来源 [官方材料](https://help.openai.com/en/articles/9624314-model-release-notes)

## 本周必读论文

- **AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning**，2026-12-21。问题与方法见 [论文](https://arxiv.org/abs/2612.31345)。作者及实验影响需以原文核对。
- **SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions**，2026-12-21。问题与方法见 [论文](https://arxiv.org/abs/2612.31328)。作者及实验影响需以原文核对。
- **Can Misalignment Spiral out of Control in AI Agent Teams?**，2026-12-21。问题与方法见 [论文](https://arxiv.org/abs/2612.31309)。作者及实验影响需以原文核对。

## 芯片与互连专项

- **Ayar Labs / MediaTek 光引擎** [来源](https://www.mediatek.com/press-room/ayar-labs-and-mediatek-collaborate-to-tape-out-portfolio-of-optical-engines-on-tsmcs-coupe-platform)。双方宣布 COUPE 光引擎 tape-out，包含 200G/lambda 目标版本。流片不代表客户已完成验证。 从系统角度应分别评估链路预算、封装热设计与互操作验证，厂商路线图尚需实测支撑。
- **Lightmatter / Synopsys CPO** [来源](https://lightmatter.com/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)。双方计划集成 224G SerDes 与 UCIe IP，关注电接口与光引擎的封装协同。 从系统角度应分别评估链路预算、封装热设计与互操作验证，厂商路线图尚需实测支撑。
- **ST Lumiere** [来源](https://www.globenewswire.com/news-release/2026/12/16/3422336/0/en/stmicroelectronics-acquires-laser-capabilities-from-almae-and-unveils-st-lumiere-the-industry-s-most-comprehensive-semiconductor-technology-platform-to-tackle-the-ai-infrastructure.html)。ST 宣布获得激光相关能力并推出平台，需继续核查器件验证与供货进度。 从系统角度应分别评估链路预算、封装热设计与互操作验证，厂商路线图尚需实测支撑。
- **OIF CEI 规范** [来源](https://www.oiomsa.com/spec/)。规范目录可用于核对电接口条款；不同距离等级的互操作需分别验证。 从系统角度应分别评估链路预算、封装热设计与互操作验证，厂商路线图尚需实测支撑。

## 趋势观察

- [Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) 强调输出效率，[Claude 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) 提供 effort 调节，模型比较需要统一任务预算。
- [COUPE 流片](https://www.mediatek.com/press-room/ayar-labs-and-mediatek-collaborate-to-tape-out-portfolio-of-optical-engines-on-tsmcs-coupe-platform) 与 [CPO 集成](https://lightmatter.com/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/) 显示封装成为光互连的重要环节，量产仍需验证。

## 下周关注

| 事件 | 日期 | 关注点 | 官方链接 |
|---|---|---|---|
| 模型发布记录 | 12-28 起持续观察 | API 版本与价格变化 | [发布记录](https://help.openai.com/en/articles/9624314-model-release-notes) |

## 📱 分享卡片

- [Claude Opus 5.6 / Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)：关注实际任务质量、延迟与成本。
- [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)：关注实际任务质量、延迟与成本。
- [Gemini Live 1 / Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)：关注实际任务质量、延迟与成本。
