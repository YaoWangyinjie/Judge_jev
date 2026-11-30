# 参考文献与证据台账

整理日期：2026-11-30。链接优先指向官方文档、arXiv、ACL Anthology 和作者仓库。本文献表服务于研究定位，不代表穷尽检索、论文同行评审状态或本项目复现成功。

## 1. 阅读深度与状态约定

- A：核对原始摘要和元数据，可支持摘要级结论。
- M：进一步查看方法章节或作者方法文档，仍不等于逐行审计全部源码。
- C：找到并查看作者仓库页面；不等于安装、运行或复现完成。
- R：实际运行复现。本项目当前没有任何条目达到 R。

前期方法核查与本次 11 月 30 日的更新核查分开理解：更新版本/摘要不自动升级为全文精读。最近论文以页面 submission history 为日期依据，不能仅由 arXiv 编号月份推断提交日期。

## 2. 官方资料

| ID | 来源 | 核查状态与用途 |
|---|---|---|
| O1 | [TypeSafe Models](https://docs.typesafe.ai/models) | 11-30 核查；服务模型、问题类型、并行说明、版本固定及客户微调边界 |
| O2 | [Function calling cookbook](https://docs.typesafe.ai/cookbooks/function_calling) | 11-30 核查；工具和参数有限选择已有官方示例 |
| O3 | [Pre-parsed value extraction cookbook](https://docs.typesafe.ai/cookbooks/pre_parsed_value_extraction_cookbook) | 11-30 核查；预提取候选再选择不是新概念 |
| O4 | [TypeSafe GitHub](https://github.com/typesafe-ai) | 官方组织入口；未核实可重建完整 Jev 的训练源码/权重发布，不做不存在的绝对断言 |

本项目依据 O1—O3 设计可调用接口，不根据宣传语反推网络架构。价格、上下文上限和别名可能变化；正式实验再次核查并记录固定版本，必要时保存符合许可的配置快照。

## 3. 最接近的 Jev 与工具调用研究

### R1 · System 1 Agents

Eleftherios Tzanis, Michail E. Klontzas. **System 1 agents: a method for local, reliable and fast agentic AI.** arXiv:2611.21053v1，2026-11-16。

[论文](https://arxiv.org/abs/2611.21053v1) · [方法全文](https://arxiv.org/html/2611.21053v1) · [作者代码/数据](https://github.com/eltzanis/SystemOneAgents) · [架构文档](https://github.com/eltzanis/SystemOneAgents/blob/main/docs/ARCHITECTURE.md)

深度 M+C；11-30 重核摘要及架构页面。用于约束 C1 定位：编译、候选、结构与冲突处理已有先例。仓库存在，尚未在本项目复现。

### R2 · REFLEX

Tiantong Wu, Wei Yang Bryan Lim. **REFLEX with Jev for Efficient Selective Control in LLM Agents.** arXiv:2609.26532v1，2026-09-22。

[论文](https://arxiv.org/abs/2609.26532v1) · [方法全文](https://arxiv.org/html/2609.26532v1)

深度 M；11-30 重核摘要。用于快速控制/回退和廉价生成级联基线。未在本次核查确认作者代码链接，不将同名社区仓库自动视为官方实现。

### R3 · JevSpawn

Haoyang Su, Weiran Huang. **JevSpawn: Adaptive Agentic Inference through Compositional Action Spaces.** arXiv:2610.00437v1，2026-09-30。

[论文](https://arxiv.org/abs/2610.00437v1) · [方法全文](https://arxiv.org/html/2610.00437v1) · [作者仓库](https://github.com/Hoyant-Su/JevSpawn)

深度 M+C；11-30 重核摘要与仓库。用于联合字段、条件依赖、分支并行和前缀复用冲突。任务及接口不等于通用对象数组工具参数，需做清晰适配比较。

### R4 · DeRef

Linhai Ma, Yan Wang, Lingfei Qian, Yupeng Cao, Victor Gutierrez Basulto. **Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments.** arXiv:2610.18497v1，2026-10-13。

[论文](https://arxiv.org/abs/2610.18497v1) · [方法全文](https://arxiv.org/html/2610.18497v1) · [作者仓库](https://github.com/SarielMa/DeRef_release)

深度 M+C；11-30 重核摘要与仓库。用于派生值、默认值、可见来源和 reference 辅助验证，直接约束 C3 的原创性表述。

### R5 · JEV-as-a-Judge

Yubo Li, Yidi Miao, Ramayya Krishnan, Rema Padman. **JEV-as-a-Judge: Accept When Confident, Escalate When Unsure.** arXiv:2609.26550；首版 2026-09-22，本次确认 v6 为 2026-10-29。

[v6 论文](https://arxiv.org/abs/2609.26550v6) · [v6 全文](https://arxiv.org/html/2609.26550v6)

深度 M（既有方法核查）+ v6 摘要更新核查。这里的 accept 是采纳有信心的裁判结论，可为正或负；不能误译成“只要很自信就放行被评估行为”。未在本次确认完整作者代码。

### R6 · Jev for RAG Claim Verification

Alden Do Rosario, Kirollos Atef. **Jev-as-a-Judge for RAG Claim Verification: Confidence-Gated Cascading Between a Non-Generative Verifier and a Frontier LLM.** arXiv:2610.20634v1，2026-09-30。

[论文](https://arxiv.org/abs/2610.20634v1) · [全文](https://arxiv.org/html/2610.20634v1) · [作者代码与原始记录](https://github.com/adorosario/jev-rag-claim-verification)

深度 M+C；11-30 由论文链接确认仓库。其同预算随机升级对照提醒我们：级联省钱不等于置信度选样有增量。本项目不把该特定实验结论推广成所有任务中路由都无效。

### R7 · JevCascade

Ran Li, Lei Chen. **JevCascade: Readout Stability and Inference-Time Compute Allocation for Prefill-Only Decision Models.** arXiv:2610.07716；首版 2026-10-06，本次确认 v2 为 2026-10-10。

[v2 论文](https://arxiv.org/abs/2610.07716v2) · [v2 全文](https://arxiv.org/html/2610.07716v2)

深度 M（相关方法段）+ 11-30 摘要更新核查。菜单限制下的排序稳定性不等于概率校准保证；用于候选菜单与计算分配的相关工作。代码可复现性未核实。

### R8 · System X

Syed Usama Khalid Bukhari, Syed Safwan Khalid, Muhammad Aamir. **System X: An LLM Decision Model That Replies from Its Own KV Cache.** arXiv:2610.25456v1，2026-10-18。

[论文](https://arxiv.org/abs/2610.25456v1)

深度 A+相关方法说明；11-30 重核摘要。支持“同模型继续使用自身 KV”已有先例；不支持不同模型直接交换 KV 的主张。代码可复现性未核实。

### R9 · Selection Is Retrieval, Abstention Is Not

Janghoon Lee. **Selection Is Retrieval, Abstention Is Not: On-Device Tool Routing over 70 Korean-English Actions.** arXiv:2609.18672v1，2026-09-16。

[论文](https://arxiv.org/abs/2609.18672v1)

深度 A+相关分析；11-30 重核摘要。用于区分工具选择、目录不适用与构造机制能力不足，不将检索最高分当成适用性证明。

### R10 · LoopRoute

Zeming Yu, Huamin Ma, Yingyu Chen, Yuan Sun, Peng Hu, Yang Qin. **Stop Going in Circles: Loop-Triggered Routing for System 1 Decision Agents.** arXiv:2611.25363v1，2026-11-19。

[论文](https://arxiv.org/abs/2611.25363v1)

深度 A；11-30 核查。与多步循环触发升级有关，尚未做全文算法和代码比较。

### R11 · TRIAGE

Basavaraj R M, Aryan Bharat Kumar. **TRIAGE: Reliability- and Load-Conditioned Escalation for Two-Tier LLM Serving with a Semantic Evidence Judge.** arXiv:2611.01174v1，2026-10-31。

[论文](https://arxiv.org/abs/2611.01174v1)

深度 A；11-30 补查。可靠性与负载成本的联合升级，以及部分模型对上随机路由更强的结果，限制“成本感知升级”作为泛化创新。完整协议与作者实现待核查。

### R12 · Partial Routing

Siddharth Arya, Kshitij Jain. **Partial Routing: Trace-Tuned Delegation for Resource-Efficient Agentic Workflows.** arXiv:2611.33402v1，2026-11-24。

[论文](https://arxiv.org/abs/2611.33402v1)

深度 A；11-30 补查。其基于历史轨迹的 lead/worker 委派构成任务内计算分配的相关先例；不能仅凭摘要宣称本项目所有阶段策略均不同。

## 4. 更早的基础工作

这些条目于 11-30 核对原始摘要/元数据；尚未逐一完成全文算法及代码比较。它们用于防止仅在 Jev 小圈子中判断 novelty。

| ID | 文献与原始来源 | 需要承认的基础 |
|---|---|---|
| F1 | Lingjiao Chen, Matei Zaharia, James Zou. [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176), 2023 | 多模型级联及质量—成本优化已有基础 |
| F2 | Isaac Ong et al. [RouteLLM: Learning to Route LLMs with Preference Data](https://arxiv.org/abs/2406.18665), 2024，页面最新 v4 为 2025-02-23 | 学习强弱模型路由已有成熟方法 |
| F3 | David Madras, Toniann Pitassi, Richard Zemel. [Predict Responsibly: Improving Fairness and Accuracy by Learning to Defer](https://arxiv.org/abs/1711.06664), 首版 2017；[NeurIPS 2018 论文](https://proceedings.neurips.cc/paper_files/paper/2018/file/09d37c08f7b129e96277388757530c72-Paper.pdf) | defer 应考虑后续决策者能力，不把 fallback 当 oracle |
| F4 | Yonatan Geifman, Ran El-Yaniv. [Selective Classification for Deep Neural Networks](https://arxiv.org/abs/1705.08500), 2017 | 风险—覆盖权衡及选择性预测不是新定义 |
| F5 | Akshat Shrivastava et al. [Span Pointer Networks for Non-Autoregressive Task-Oriented Semantic Parsing](https://aclanthology.org/2021.findings-emnlp.161/), Findings of EMNLP 2021 | 非自回归语义结构与 span 指向已有先例 |
| F6 | Urchade Zaratiana, Nadi Tomeh, Pierre Holat, Thierry Charnois. [GLiNER: Generalist Model for Named Entity Recognition using Bidirectional Transformer](https://aclanthology.org/2024.naacl-long.300/), NAACL 2024 | 轻量实体/span 抽取可作为模块，不能等同于完成结构绑定 |

## 5. 基准与流程资料

- B1：[BFCL 官方代码](https://github.com/ShishirPatil/gorilla/tree/main/berkeley-function-call-leaderboard)。用前固定 commit、子集和 evaluator；不得将子集结果标成官方全榜结果。
- B2：[τ²-bench](https://github.com/sierra-research/tau2-bench)。多步阶段候选；实际版本与任务许可实施时再次确认。
- B3：System 1 Agents 发布数据，见 R1；需要确认许可、生成方式和 split。
- W1：Timothy Kassis et al. [Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents](https://arxiv.org/abs/2609.00065v2), 2026。方案整理使用 experimental-design 技能的流程提示；此项仅作流程来源说明，不是 Jev 方法贡献或实验结果的证据。

## 6. 主张—证据映射

| 文档主张 | 证据 | 证据限制 |
|---|---|---|
| Jev 有可用决策 API、批问题与版本控制 | O1—O3 | 服务接口说明不能证明内部网络细节 |
| schema/候选填空已有直接实现 | R1、O2、O3 | 是否覆盖本项目压力集需实际实验 |
| 快速决策与强模型升级已有先例 | R2、R5—R7、F1—F4 | 各自任务和成本口径不同 |
| 条件组合/分支/前缀复用不是空白 | R3、R8 | 不能推出本项目特定对象绑定已解决 |
| 依据辅助验证已有研究 | R4 | 本项目 trace 复用的收益未知 |
| 多阶段计算分配相关工作仍在增加 | R10—R12 | 部分只有摘要核查 |
| C1/C2/C3 能带来优势 | 暂无本项目结果 | 只能写假设，必须由 08 的实验检验 |

## 7. 后续更新规则

新增文献记录原始 URL、版本、提交/修订日期、核查日期、阅读深度、作者代码来源和受影响的贡献。代码不存在或未找到时写“未确认”，不要写“没有”。正式复现再记录 commit、环境、模型版本、命令及日志，届时才标 R。

本版不引用论文性能数字作为本项目目标已达成的依据，不将预印本自动称作已同行评审论文。公开网页可能更新，投稿前必须重新核对最近邻。
