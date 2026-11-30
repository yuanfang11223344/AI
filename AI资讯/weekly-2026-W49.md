# AI 每周综述 2026-W49

> 覆盖 ISO W49（2026-11-30 至 12-06）。本周首日生成：已读取 11-30 日报；由于后续日报尚未产生，以下以当天六类检索和官方/论文原文补足，非对整周已发生事件的回溯。厂商宣称、论文实验与媒体报道分别标注，均不等于独立部署验证。

## 本周最重要的 5–8 件事

1. 🔥 **前沿模型的安全发布从政策议题进入交付路径。** 关于 OpenAI、Anthropic 内部发布风险的报道不提供可复核规格，但它提醒企业：模型可用性、准入与工具权限会直接塑造产品路线，而不能只按 benchmark 选型。[Axios](https://www.axios.com/2026/11/24/anthropic-openai-unreleased-ai-safety-risks)
2. 🔥 **on-policy RL 的数据分布漂移被点名为后训练扩展瓶颈。** Endogenous Forgetting 将“模型更新会改变自己所见样本”实验化；其重要性在于它把 replay、样本顺序和覆盖率放进同一评估框架。[论文](https://arxiv.org/abs/2611.35529)
3. ⭐ **选择性 unlearning 开始从宽泛参数修改转向机制定位。** LOCUS 把因果组件定位、子空间投影和恢复抵抗联系起来；重要性在于安全删除的验收不能只看一次拒答率，还要看通用效用与再学习。[论文](https://arxiv.org/abs/2611.35555)
4. ⭐ **冻结 VLM 也可重构视觉 Agent 的搜索轨迹。** Four Tokens to Find Waldo 用固定三步与少量 prefix 参数替代开放式多轮 RL；若可复现，可能降低局部视觉检索的训练和服务复杂度。[论文](https://arxiv.org/abs/2611.35551)
5. ⭐ **200G/lane CPO 与 224G SerDes 将互连决策推向封装级共同设计。** Marvell 的 102.4Tbps CPO demo 与 Lightmatter/Synopsys 的 IP 集成均指向同一事实：接口、热、测试和可维护性决定路线能否过渡到系统，厂商演示不等于量产。[Marvell](https://www.marvell.com/company/newsroom/marvell-industry-first-2nm-optical-technology-ai-data-center-infrastructure-ecoc-2026.html) · [Lightmatter](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)
6. 📌 **NeurIPS 2026 即将开幕。** Sydney 主会定于 12 月 6–12 日、Atlanta/Paris 为 12 月 9–13 日；论文、workshop 和开源发布将提供更高密度的模型、Agent、评测和系统信号。[NeurIPS](https://neurips.cc/Conferences/2026)

## 🧠 大模型与 LLM 技术解读

### 1. RL 后训练的持续学习与 replay

- **背景：** on-policy RL 不断改变采样策略和成功轨迹分布。
- **问题：** 过去可解决的 prompt 可能因数据非平稳性而退化，单一最终 pass@1 会掩盖覆盖损失。
- **方法：** 作者比较时间顺序与打乱顺序的成功轨迹训练，并以 successful-trajectory replay 对冲遗忘。
- **效果：** 论文称 replay 降低遗忘、prompt 波动并改善 solution coverage；仅是作者在其任务/模型上的结果，暂无独立复现。
- **来源：** [arXiv:2611.35529](https://arxiv.org/abs/2611.35529)

### 2. LOCUS 的选择性能力遗忘

- **背景：** 高风险能力控制不能以大面积损失通用问答或代码能力为代价。
- **问题：** 广泛更新难以区分目标能力的因果支撑与共享表征，并可能被后续微调恢复。
- **方法：** 以分层因果定位确定组件，估计 capability subspace，再进行 utility-aware 正交投影与局部 hardening。
- **效果：** 作者报告在多个小模型族上有更好的 utility retention 和更慢恢复；强适应仍可部分恢复，暂无独立评测。
- **来源：** [arXiv:2611.35555](https://arxiv.org/abs/2611.35555)

### 3. 用确定性搜索降低 VLM 视觉 Agent 的路径成本

- **背景：** crop/zoom 型 VLM Agent 往往依赖多轮 RL 和长推理路径。
- **问题：** 如何在不更新大骨干的前提下，将全局定位与局部细节判断解耦并行化。
- **方法：** 固定为策略/候选裁剪、并行检查、聚合三步，只训练四个 prefix tokens。
- **效果：** 作者在五个细粒度 benchmark 上报告优于其对比方法；结果应在目标模型、图像分布和实际延迟下复验。
- **来源：** [arXiv:2611.35551](https://arxiv.org/abs/2611.35551)

### 4. Universal scaling law 观察训练全过程

- **背景：** 传统 scaling law 偏重最终 loss，无法直接说明中途评测与参数动态。
- **问题：** 训练预算决策需要预测任意训练时刻、不同 scale 的多个可观测量。
- **方法：** 论文结合终点 scaling、凸优化与 collapse transformation 建立统一轨迹描述。
- **效果：** 作者称跨架构/优化器/模态得到验证；尚无独立证据证明可直接替代真实试训。
- **来源：** [arXiv:2611.35517](https://arxiv.org/abs/2611.35517)

## 📄 本周必读论文

1. **Endogenous Forgetting in RL Post-Training** — Jingyan Shen 等，2026-11-26。**问题：** on-policy RL 的内生非平稳性造成旧行为遗忘。**方法：** 成功轨迹的顺序对照与 replay。**影响：** 提醒后训练评测同时报告覆盖率和时间稳定性。[arXiv](https://arxiv.org/abs/2611.35529)
2. **Where, What, and How to Forget** — Akash Das、Ishan Roy，2026-11-26。**问题：** 移除目标能力同时保持效用且抵抗恢复。**方法：** 因果定位、子空间估计、局部投影。**影响：** 为 unlearning 提供可审计的“定位—干预—恢复”链条。[arXiv](https://arxiv.org/abs/2611.35555)
3. **Four Tokens to Find Waldo** — Feng Wang 等，2026-11-26。**问题：** 多轮 VLM visual search 的训练/延迟成本。**方法：** 冻结骨干、三步确定性搜索、四 token steering。**影响：** 为视觉 Agent 的低成本策略控制给出可测假设。[arXiv](https://arxiv.org/abs/2611.35551)

## 🖥️ 芯片与互连专项

1. **CPO 要按系统而非 optics 单项验收。** 200G/lane、102.4Tbps 的公开演示说明光电边界正在靠近 accelerator/switch silicon；真正的量产门槛仍是 laser/thermal path、yield、BER、bring-up 与 field service。厂商披露尚不构成横向能效或可靠性比较。[Marvell](https://www.marvell.com/company/newsroom/marvell-industry-first-2nm-optical-technology-ai-data-center-infrastructure-ecoc-2026.html)
2. **224G SerDes、UCIe 与 3D CPO 是一个联合约束。** Lightmatter/Synopsys 将 high-speed SerDes/UCIe IP 接入 CPO 平台，意味着 die-to-die protocol、package loss、E/O interface 与 DFT 不能分开冻结。ASIC 团队应先锁定 reach、功耗、测试覆盖和维修模型，再挑选 PHY/光引擎。[Lightmatter](https://lightmatter.co/press-release/lightmatter-collaborates-with-synopsys-to-integrate-advanced-interface-ip-with-its-passage-co-packaged-optics-platform/)
3. **LPO/NPO/CPO 的评估轴应包含运维。** 光互连综述归纳铜衰减、ASIC 带宽增长与前面板密度压力；从 LPO 到 CPO 不只是把 DSP/均衡的位置改变，也改变故障隔离、替换路径与供应链资格认证。[Photonics review](https://www.mdpi.com/2304-6732/13/12/1103)

## 趋势观察

1. **后训练质量控制正在从 reward 走向数据过程。** Endogenous Forgetting 的 replay 证据和 DART 从 rejected trace 回收数据的结果，都显示采样顺序、失败样本与覆盖率是独立工程变量，而不只是增加 rollout 数量。[Endogenous Forgetting](https://arxiv.org/abs/2611.35529) · [DART](https://arxiv.org/abs/2611.34928)
2. **Agent 的成本与安全都在“状态”层聚集。** VLM 的搜索轨迹、LLM 的训练轨迹、MCP 的身份/工具上下文分别说明：优化或治理对象是状态流与权限流，不再只是单次 prompt/response。[MCP specification](https://modelcontextprotocol.io/specification/2025-06-18)
3. **AI 集群规模继续由互连和封装约束。** 224G/200G-lane 的路线并行出现，说明 accelerator FLOPS 的提升需要与电/光接口、封装和验证节奏共同规划。[OIF](https://www.oiforum.com/wp-content/uploads/OIF_CEI-448G_and_CEI-224G_Demo_ECOC2026.pdf)

## 下周关注

| 事件 | 日期 | 关注点 | 官方链接 |
|---|---|---|---|
| AWS re:Invent 2026 | 12 月 1–5 日 | 云训练/推理、Agent 服务、企业部署 | [官网](https://reinvent.awsevents.com/) |
| NeurIPS 2026 Sydney | 12 月 6–12 日 | LLM、Agent、系统、多模态论文与 workshop | [NeurIPS](https://neurips.cc/Conferences/2026) |
| NeurIPS 2026 Atlanta / Paris | 12 月 9–13 日 | 卫星会与产业交流 | [NeurIPS](https://neurips.cc/Conferences/2026) |

## 📱 分享卡片

- **RL 后训练需要管理“模型自己改变数据”的副作用；replay 是可验证的缓解路径之一。** [论文](https://arxiv.org/abs/2611.35529)
- **Unlearning 的验收不应只有拒答率，还要测 retained utility 与 recovery。** [LOCUS](https://arxiv.org/abs/2611.35555)
- **224G/200G-lane 的关键在联合验证：PHY、封装、热、DFT 和运维缺一不可。** [Marvell](https://www.marvell.com/company/newsroom/marvell-industry-first-2nm-optical-technology-ai-data-center-infrastructure-ecoc-2026.html)
- **MCP 接入的第一性问题仍是身份、最小权限和审计，而不只是能否调用工具。** [规范](https://modelcontextprotocol.io/specification/2025-06-18)
