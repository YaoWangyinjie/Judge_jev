# Judge_jev：给新接手 agent 的阅读指南

版本 0.1 · 2026-11-30 · **这是完整研究方案文档，尚无本项目代码、训练或实验结果。**

仓库：[YaoWangyinjie/Judge_jev](https://github.com/YaoWangyinjie/Judge_jev)。用户要求公开发布，只保留 guides/ 一个文件夹；所有总结和本指南均在其中。

## 先用一分钟理解项目

用户让 AI 调用工具时，系统通常要选一个函数，再填写一组参数。强语言模型可以生成整个调用，但比较贵。Jev 这类决策服务可以对给定候选做选择或评分，我们用程序把答案组装成工具调用。

项目的想法是：**先判断快速机制能否处理；选定工具后再判断；能处理就用结构化“填空”构造参数；廉价验证通过才执行；能力不足才升级到强模型。** 这里的填空不仅找几个值，还要解决多个对象的归属、数组长度、漏项、零值和用户更正。用户确实没给必要信息时追问，目录确实没有工具时说明不支持。

核心研究方向是复杂结构构造 C1 和构造可完成性驱动的阶段升级 C2。依据辅助验证 C3 支持可靠运行，缓存 E1 先作为工程优化。回退、Jev judge、候选填空和 KV 本身已有先例，不能直接作为首创声明。

## 你必须保留的背景

- 用户早先的 first-token、yes/NER、BIRD 描述是对已有机制的理解，不是已经确认的 Jev 内部结构，也不是本项目原创。
- BIRD 只是举例，研究对象已明确为通用工具调用。
- “不要让 agent 选函数”在当前方案中指不要一开始就必经昂贵生成 agent；仍需要轻量检索和工具选择。
- 自研部分是后续的阶段判断、结构构造及配套验证设计。技术默认值由方案整理提出，不能冒称用户已经指定。
- Judge_jev 是仓库名称，项目不是只训练一个 judge；以前的 Select-Jev 工作名称指向同一想法。

## 推荐阅读顺序

### 路径 A：第一次接触，先建立完整认识

1. [02 通俗说明](02_plain_language_walkthrough.md)：用批量订单例子理解每一步，先不要纠结模型术语。
2. [00 项目总报告](00_project_report.md)：理解研究问题、范围、贡献与交付目标。
3. [01 原始设想与演进](01_original_idea_and_evolution.md)：区分用户原话、已有机制和后来细化的设计。
4. [09 相关工作与 novelty](09_related_work_and_novelty.md)：先知道哪些想法已经有人做，避免带着错误定位实现。
5. [03 架构与控制语义](03_problem_and_architecture.md)：建立统一输入/输出、流程和失败语义。

读完这五份，你应能向不了解 Jev 的人解释项目，也应知道它尚未证明哪些东西。

### 路径 B：准备实现算法

依次读 [04 结构构造](04_structured_argument_construction.md) → [05 路由与训练](05_selective_routing_and_training.md) → [06 验证与依据](06_verification_and_evidence.md) → [13 接口与接手细则](13_agent_handoff_and_interfaces.md)。随后读 [08 实验](08_data_benchmarks_and_evaluation.md) 和 [10 实施路线](10_implementation_roadmap.md)，先完成小规模基线与 pilot，再扩大实现。

涉及性能或本地模型时再读 [07 并行和缓存](07_inference_parallelism_and_cache.md)。它解释托管接口边界、依赖分层和为什么不同模型不能直接共享 KV。

### 路径 C：评审 novelty 或准备论文

先读 [09](09_related_work_and_novelty.md)，沿 [12 证据台账](12_references_and_evidence_ledger.md) 访问原始来源；优先核查 System 1 Agents、REFLEX、JevSpawn、DeRef。再读 [04](04_structured_argument_construction.md)、[05](05_selective_routing_and_training.md)、[08](08_data_benchmarks_and_evaluation.md)，判断差异是否有可识别的算法与实验依据。

TRIAGE、Partial Routing 等部分新增工作只有摘要级核查，不能把本版相关工作表当成“全文确认无冲突”。最后看 [11 决策与风险](11_decisions_risks_and_open_questions.md)，确认哪些结论仍待定。

## 全部文件与各自负责的内容

| 文件 | 回答什么问题 | 阅读后应掌握 |
|---|---|---|
| [00_project_report.md](00_project_report.md) | 项目总体要做什么？ | 目标、范围、C1/C2/C3/E1、实验闭环 |
| [01_original_idea_and_evolution.md](01_original_idea_and_evolution.md) | 用户最初想法是什么？ | 原始引文、澄清、后续方案来源 |
| [02_plain_language_walkthrough.md](02_plain_language_walkthrough.md) | 外行怎样理解？ | 从请求到构造、验证、升级的完整例子 |
| [03_problem_and_architecture.md](03_problem_and_architecture.md) | 系统怎样流转？ | CALL/ASK/UNSUPPORTED、阶段信息、fallback 语义 |
| [04_structured_argument_construction.md](04_structured_argument_construction.md) | 复杂填空如何实现？ | SchemaIR、候选、对象实例、关系评分、有界搜索 |
| [05_selective_routing_and_training.md](05_selective_routing_and_training.md) | 怎么知道能不能 handle？ | 可完成性标签、shadow-run、阶段成本、校准 |
| [06_verification_and_evidence.md](06_verification_and_evidence.md) | 怎样低成本发现错误？ | 确定性/语义核验、依据、负例及同源盲点 |
| [07_inference_parallelism_and_cache.md](07_inference_parallelism_and_cache.md) | 哪里能并行和复用？ | 官方可知边界、两种后端、依赖与缓存限制 |
| [08_data_benchmarks_and_evaluation.md](08_data_benchmarks_and_evaluation.md) | 怎样证明方法有用？ | 数据、强基线、消融、分母、费用、统计纪律 |
| [09_related_work_and_novelty.md](09_related_work_and_novelty.md) | 与谁重叠、差异在哪里？ | 最近邻冲突、可争取贡献与不能宣称的内容 |
| [10_implementation_roadmap.md](10_implementation_roadmap.md) | 接下来怎样实施？ | 8—10 周建议排期、最小原型与验收 |
| [11_decisions_risks_and_open_questions.md](11_decisions_risks_and_open_questions.md) | 什么确定，什么没定？ | 用户约束、技术默认、风险、变更规则 |
| [12_references_and_evidence_ledger.md](12_references_and_evidence_ledger.md) | 每个相关工作有什么证据？ | 原始链接、版本、阅读深度、代码核实状态 |
| [13_agent_handoff_and_interfaces.md](13_agent_handoff_and_interfaces.md) | 如何接入实现与日志？ | 伪类型、全流程、错误码、首个任务 |
| [guide.md](guide.md) | 新 agent 从哪里开始？ | 阅读路径和文档权威关系 |

## 文档权威关系与状态纪律

用户的明确要求与澄清以 01、11 为准；系统语义以 03 为准；算法细节以 04—07 为准；实验口径以 08 为准；文献事实以 12 的原始来源为准；09 中的 novelty 是基于证据的判断，仍可能被新文献推翻。00 和本指南只是摘要，若发生矛盾，应核查并同步修订，不根据摘要擅自删改技术限制。

所有伪代码、数据规模、阈值、beam/候选上限和工期都是设计或建议值。实施时先以 pilot 决定参数，再冻结测试协议。不要把未运行的基线写成复现完成，不要把计划收益写成结果。

## 接手自检

在开始新工作前，应能回答：为什么数组难点是绑定和完整性；为什么 0/false 与省略不同；G0/G1/G2 分别能看到什么；为什么缺候选不一定是用户缺信息；fallback 是否能改工具；如何避免构造与验证共同犯错；为什么必须比较廉价生成级联和同预算随机路由；为什么官方 KV 不可访问也不阻塞主研究。

答不出时回到对应文件。若开始实施，首个交付是 P0 的基线可运行性、300 请求 pilot 与成本/错误报告，而不是先写“首次提出”或宣布已提升性能。
