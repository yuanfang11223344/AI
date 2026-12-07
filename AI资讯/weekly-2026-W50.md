# AI 每周综述 2026-W50

> 覆盖 ISO W50（2026-12-07 至 12-13）。本周首日生成：已先读取并纳入 12-07 日报；其余日期尚未产生，故以当天对模型/产业/芯片、论文、开源与社区的六方向公开检索补足。厂商声明、媒体报道、论文实验与独立验证严格区分。

## 本周最重要的 5–8 件事

1. 🔥 **前沿模型的安全能力测试把 PQC 迁移推入基础设施议程。** OpenAI 与 Anthropic 说其在测试未发布模型时发现既有密码学的基础数学弱点，并支持迁移至 NIST post-quantum standards；联合声明同时说这不是即时公共威胁。重要性在于模型权重、训练数据、Agent secret 和长期归档的保密期都可能长于传统 IT 更新周期，企业需要 crypto-agility 台账与替换演练。[联合声明](https://www.anthropic.com/news/joint-statement-cryptography)
2. 🔥 **AWS 用开权重 MoE Ergo 把模型选择扩展为部署选择。** Ergo 被定位为可下载或经 Bedrock 使用的模型，AWS 给出 1.1T 总参数、55B active parameters、1M context 的产品规格。重要性不在单一参数量，而在企业能同时讨论自托管、托管推理、许可、数据隔离与 Agent 审计；性能结论仍限厂商材料。[AWS 产品页](https://aws.amazon.com/products/ergo/)｜[模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
3. ⭐ **模型供应商与云平台的接口开始覆盖 Agent 状态和安全流程。** OpenAI 宣布扩大 AWS 合作，并称 Bedrock Managed Agents for OpenAI 进入 public preview。重要性在于模型切换不再是 API endpoint 替换，而会影响状态、工具权限、日志和 incident response 的责任边界。[OpenAI](https://openai.com/index/openai-aws-reinvent-2026/)
4. ⭐ **训练治理成为前沿实验室可见的交付变量。** 有报道称 Anthropic 暂缓下一代模型 pretraining 以处理安全保障。重要性是它显示发布时间并不只由算力与数据决定，安全评估、访问控制和风险阈值也会影响路线；报道未披露训练细节或可复核指标。[Axios](https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay)
5. ⭐ **Agent memory 开始以“后续收益”而非“当前摘要”被评估。** NoteTaker 以延迟任务回报为记忆更新的训练信号。重要性在于它将长期 Agent 的状态管理变为可量化的学习问题，适合与 retrieval、压缩和权限边界一起测量；论文结果尚待复现。[arXiv](https://arxiv.org/abs/2612.06319)
6. ⭐ **AI 集群的互连竞争收敛到封装级联合验证。** Lightmatter/Synopsys 的 224G SerDes/UCIe/CPO 集成、Ayar/MediaTek 的 COUPE tape-out 与 Marvell 的 200G/lane CPO 演示同时出现。重要性是 electrical I/O、光引擎、thermal、DFT 和 field service 将共同决定路线，任何单点 demo 都不足以推断量产部署。[Lightmatter](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)｜[Ayar/MediaTek 报道](https://www.theregister.com/networks/2026/12/02/ayar-and-mediatek-say-tsmc-is-all-ready-to-start-cranking-out-next-gen-optical-engines/)

## 🧠 大模型与 LLM 技术解读

### 1. 用能力安全信号规划 crypto-agility

- **背景：** 前沿模型被用于数学与安全任务时，长期保密资产会受到“现在收集、未来破解”式风险的影响。
- **问题：** 如何在不公开攻击细节且不造成服务中断的前提下，完成资产清点、密钥替换、协议升级与回滚演练。
- **方法：** OpenAI 与 Anthropic 称向政府报告发现，并提前迁移其关键系统；公开材料没有给出模型版本、漏洞复现、受影响算法列表或外部审计报告。
- **效果：** 两家公司声明不影响 NIST 的 PQC 标准、也没有即时公共威胁；这是供应商安全声明，暂无独立技术复核。
- **来源：** [联合声明](https://www.anthropic.com/news/joint-statement-cryptography)

### 2. Ergo 的 MoE、长上下文与权重交付

- **背景：** 面向 coding 与 enterprise Agent 的模型逐渐同时承担复杂推理、长上下文、私有化与托管服务需求。
- **问题：** 单看 benchmark 无法回答 token 激活成本、上下文长度、权重控制权、隔离与许可如何共同影响总拥有成本。
- **方法：** AWS 将 Ergo 描述为 MoE Transformer（1.1T 总参数、每 token 激活 55B），提供 1M context、128K output，并提供下载权重和 Bedrock 路径。
- **效果：** AWS 的成本/性能主张仅来自其材料；暂无独立评测，目标数据、推理栈和许可合规需本地测试。
- **来源：** [AWS 产品页](https://aws.amazon.com/products/ergo/)｜[模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)

### 3. NoteTaker：为 Agent memory 加入延迟 credit assignment

- **背景：** Agent 的 memory 往往是检索、摘要或 notebook，然而“写得像摘要”并不说明它有益于后续多步任务。
- **问题：** 怎样避免记忆被一次性细节占满，同时让更新策略真正改善跨任务表现。
- **方法：** NoteTaker 先以 teacher updates 做 SFT，再在短任务序列上以 RL 优化，并把 memory update 的奖励归因到其影响的未来回报。
- **效果：** 作者称 Qwen3.5-9B 的 held-out 平均成功率由 33.6 增至 53.8；这是论文自报，部署还需评估长序列成本、隐私和遗忘风险。
- **来源：** [arXiv:2612.06319](https://arxiv.org/abs/2612.06319)

### 4. Test-time 程序搜索扩展视觉 Agent 的适应性

- **背景：** 多模态 Agent 的固定 pipeline 难以应对各异的几何/视觉输入，重新训练专用模型又成本高。
- **问题：** 如何让系统能按样本组织工具、审查中间状态并纠错，同时保持可追溯性。
- **方法：** Agentic Geometric Perception 让 coding agent 对单样本生成并执行推理程序，test time 搜索的是处理步骤而非改动基础模型参数。
- **效果：** 作者报告其在 16 个设置中 15 个超过最强基线，最高提升 5.8×；暂无独立评测，也未等同于通用视觉 Agent 的线上收益。
- **来源：** [arXiv:2612.06322](https://arxiv.org/abs/2612.06322)

## 📄 本周必读论文

1. **Learning to Learn Experiential Knowledge** — 作者提出 NoteTaker。**时间：** 2026-12。**问题：** Agent memory 不一定改善未来任务。**方法：** SFT 初始化后，用后续任务回报做 RL credit assignment。**影响：** 给长期 Agent 的记忆评价提供了比“摘要质量”更可操作的指标，但需验证长序列和真实工具环境。[arXiv](https://arxiv.org/abs/2612.06319)
2. **Agentic Geometric Perception** — **时间：** 2026-12。**问题：** 固定视觉 pipeline 无法灵活纠错。**方法：** 令 coding agent 在 test time 编写、运行并迭代几何推理程序。**影响：** 提示视觉 Agent 的适应性可来自程序化工作流搜索；论文自报结果不可直接外推到生产视觉系统。[arXiv](https://arxiv.org/abs/2612.06322)
3. **Linear? Representation? Hypothesis?** — **时间：** 2026-12。**问题：** 常把线性可解码性误判为表征的因果/可干预证据。**方法：** 系统拆解并检验 linear representation hypothesis 的不同命题。**影响：** 为 interpretability 实验的结论边界提供校正，减少从 probe 分数到机制结论的跳跃。[arXiv](https://arxiv.org/abs/2612.06321)

## 🖥️ 芯片与互连专项

1. **224G SerDes、UCIe 和 CPO 应视为一个验证对象。** Lightmatter 与 Synopsys 将 3nm 224G SerDes 与 UCIe IP 接入 Passage 3D CPO，说明 die-to-die protocol、package loss、E/O 边界与 DFT 需要一起冻结。ASIC 团队应先定义 reach、功耗、test coverage、yield 归属和可维修性，再选择 IP 与光引擎；公告没有给出独立 BER/系统功耗或客户量产数据。[Lightmatter](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)
2. **COUPE tape-out 是工艺集成门槛而非部署终点。** Ayar Labs 与 MediaTek 的三种 optical engine 已在 TSMC COUPE tape-out，瞄准 xPU 和高 radix switch。它把 electronic chiplet 与 photonic chiplet 的联合制造推进一步，但外置 laser、热路径、封装良率、bring-up 和现场可替换性仍会决定数据中心 TCO。[The Register](https://www.theregister.com/networks/2026/12/02/ayar-and-mediatek-say-tsmc-is-all-ready-to-start-cranking-out-next-gen-optical-engines/)
3. **200G/lane 的演示把铜 reach 压力转化为系统架构选择。** Marvell 展示 102.4T CPO 与 200G-per-lane silicon photonics，并列出 224G SerDes、1.6T 与 coherent 路线。这提醒规划 448G 前的团队：CPO/LPO/NPO 并不是仅改变 module 位置，还会重写热、故障隔离、供应链资格和 rack-level service 模型；当前仍为厂商展示。[Marvell](https://investor.marvell.com/_assets/_fe1fa82248ac6d1d9eb772cb4c3be236/marvell/news/2026-09-21_Marvell_to_Showcase_Industry_First_2nm_Optical_1034.pdf)
4. **标准推进不应与产品到位混为一谈。** OIF 的当前工作说明呈现 CEI-224G-LR/MR 及 VSR/Linear/XSR 的并行方向。设计决策要区分规范状态、测试方法、可采购器件、封装能力与互操作验证，避免把“正在标准化”误读为“系统已经可量产”。[OIF](https://www.oiomsa.com/spec/)

## 趋势观察

1. **安全治理正在进入模型交付的关键路径。** 加密迁移联合声明与训练节奏延后报道都说明，发布速度和部署能力开始受安全评估、凭据保护和合规准备约束；这不是单一 policy 文档可解决的问题，而需纳入工程验收。[联合声明](https://www.anthropic.com/news/joint-statement-cryptography)｜[Axios](https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay)
2. **Agent 的核心工程对象是状态与权限流。** NoteTaker 处理跨任务状态价值，Bedrock Managed Agents 处理服务化状态，而 MCP registry/servers 暴露工具权限。这三类事件共同说明，可靠性、成本和安全应围绕 memory、identity、trace 与撤销机制设计。[NoteTaker](https://arxiv.org/abs/2612.06319)｜[MCP Registry](https://github.com/modelcontextprotocol/registry)
3. **AI 集群扩展持续向封装/互连约束回传。** Lightmatter/Synopsys、Ayar/MediaTek、Marvell 的同周信号跨越 PHY、CPO、光引擎与设备路线，表明加速器 FLOPS 的边际提升离不开 electrical-optical co-design 和可运维性验证。[Lightmatter](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)｜[Marvell](https://investor.marvell.com/_assets/_fe1fa82248ac6d1d9eb772cb4c3be236/marvell/news/2026-09-21_Marvell_to_Showcase_Industry_First_2nm_Optical_1034.pdf)

## 下周关注

| 事件 | 日期 | 关注点 | 官方链接 |
|---|---|---|---|
| NeurIPS 2026 Sydney | 12 月 6–12 日 | LLM、Agent、多模态与系统论文及开源发布 | [NeurIPS](https://neurips.cc/Conferences/2026) |
| NeurIPS 2026 Atlanta / Paris | 12 月 9–13 日 | 卫星会、产业交流和论文讨论 | [NeurIPS](https://neurips.cc/Conferences/2026) |
| IEDM 2026 | 12 月 14 日起 | 器件、3D 集成、先进封装与制造 | [IEDM](https://www.ieee-iedm.org/) |

## 📱 分享卡片

- **前沿模型安全的工程答案不是恐慌，而是可审计的 crypto-agility：资产盘点、替换、演练与撤销。** [联合声明](https://www.anthropic.com/news/joint-statement-cryptography)
- **开权重 MoE 的选型要同时问：激活成本、context、许可、数据隔离和 Agent 运维，而不是只问参数规模。** [Ergo](https://aws.amazon.com/products/ergo/)
- **CPO 的量产门槛是联合验收：224G PHY、光引擎、封装、热、DFT、测试和现场服务缺一不可。** [Lightmatter](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)
- **长期 Agent 的 memory 价值，最终应体现在后续任务增益，而不是漂亮的 session summary。** [NoteTaker](https://arxiv.org/abs/2612.06319)
