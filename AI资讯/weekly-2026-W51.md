# AI 每周综述 2026-W51
> 补档周报：依据 12-08 至 12-14 日报中的原始链接汇总；论文与厂商性能均为各自作者/厂商陈述，未声称独立复现。
## 本周最重要的 5-8 件事
- **Agent memory 转向长期回报。** NoteTaker 将记忆写入与未来任务表现关联；重要性在于它把“好摘要”改成“可验证任务收益”。[论文](https://arxiv.org/abs/2612.06319)
- **推理时工具循环进入视觉几何。** 编写、运行、修正程序把可检查中间状态引入视觉推理。[论文](https://arxiv.org/abs/2612.06322)
- **表征解释强调因果边界。** 可解码特征不能替代干预证据，影响 interpretability 结论的证据标准。[论文](https://arxiv.org/abs/2612.06321)
- **224G CPO 进入 IP/封装协同阶段。** Lightmatter/Synopsys 集成把高速 I/O、UCIe 与光引擎放在同一验证链。[公告](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)
- **CEI-224G/448G 仍先解决互操作。** OIF demo 展示生态推进，正式规范/跨厂测试才是采购依据。[OIF](https://www.oiforum.com/wp-content/uploads/OIF_CEI-448G_and_CEI-224G_Demo_ECOC2026.pdf)
## 大模型与 LLM 技术解读
### Agent memory
- **背景：** 长期 Agent 需要经验积累。**问题：** 局部训练目标错配未来任务。**方法：** teacher SFT + future-reward RL。**效果：** 作者报告基准收益，暂无独立评测。[arXiv](https://arxiv.org/abs/2612.06319)
### 视觉程序化推理
- **背景：** 多步骤视觉计算需要核验。**问题：** 固定 pipeline 难自纠。**方法：** 编写、执行、修正程序。**效果：** 作者实验优于部分基线，暂无独立评测。[arXiv](https://arxiv.org/abs/2612.06322)
### 表征可解释性
- **背景：** probe 被广泛用于模型解释。**问题：** 相关性与机制混淆。**方法：** 将 decoding 与 intervention 分离。**效果：** 需独立复现。[arXiv](https://arxiv.org/abs/2612.06321)
## 本周必读论文
- **Learning to Learn Experiential Knowledge**；作者见原文；**问题：** 记忆的长期信用分配；**方法：** 未来回报 RL；**影响：** 促使 Agent 评测报告跨任务收益。[arXiv](https://arxiv.org/abs/2612.06319)
- **Agentic Geometric Perception**；作者见原文；**问题：** 可验证视觉推理；**方法：** 推理时程序搜索；**影响：** 工具轨迹可成为错误审计面。[arXiv](https://arxiv.org/abs/2612.06322)
- **LiteCa**；作者见原文；**问题：** DiT 延迟；**方法：** 缓存与校正；**影响：** 需要在质量/内存/吞吐三轴评估。[arXiv](https://arxiv.org/abs/2612.06318)
## 芯片与互连专项
- **CPO 的 224G 价值在系统协同而非单 lane 宣传。** 应同时验 BER、热、激光器、封装良率、DFT 与可维护性。[Lightmatter](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)
- **102.4T 展示与部署之间仍隔着 TCO。** 200G-per-lane silicon photonics 演示是路线信号，尚非机架级独立证明。[Marvell](https://d1io3yog0oux5.cloudfront.net/_da667c3a8a3190ba2b293219dc0fb94d/marvell/news/2026-09-21_Marvell_to_Showcase_Industry_First_2nm_Optical_1034.pdf)
- **标准化是 CPO 规模化前提。** CEI-224G/448G 与 LPO 的多厂演示应转化为完整互操作测试。[OIF](https://www.oiforum.com/wp-content/uploads/OIF_CEI-448G_and_CEI-224G_Demo_ECOC2026.pdf)
## 趋势观察
- Agent 的竞争焦点正在从单轮能力转向长期任务、记忆与可审计工具轨迹。[NoteTaker](https://arxiv.org/abs/2612.06319) [Perception](https://arxiv.org/abs/2612.06322)
- 高速互连的指标正从速率扩展到封装、热和生态互操作。[Lightmatter](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/) [OIF](https://www.oiforum.com/wp-content/uploads/OIF_CEI-448G_and_CEI-224G_Demo_ECOC2026.pdf)
## 下周关注
|事件|日期|关注点|官网|
|---|---|---|---|
|模型/API 变更|持续|回归与弃用迁移|[OpenAI](https://developers.openai.com/api/docs/deprecations)|
|MCP server 引入|持续|身份、权限、依赖|[Registry](https://github.com/modelcontextprotocol/registry)|
## 📱 分享卡片
- [长期 Agent memory](https://arxiv.org/abs/2612.06319)应按未来成功率评估。
- [224G CPO](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)须跨 PHY、封装与运维验收。
- [MCP](https://github.com/modelcontextprotocol/registry)的便利不能替代供应链控制。
