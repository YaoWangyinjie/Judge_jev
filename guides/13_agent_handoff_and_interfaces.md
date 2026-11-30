# Agent 接手细则与拟定接口

## 1. 接手时先确认事实

这是研究方案仓库，不是已经可运行的软件。先读 [guide.md](guide.md)，再按任务阅读技术文件。没有训练结果、权重、真实 API 凭证或正式 benchmark 分数；不要根据伪代码推断这些已经存在。

用户已授权本次报告公开发布，要求 guides/ 单目录。后续若用户要求开始实现，再根据新的任务决定代码结构与资源。当前可以继续完善文献、发现技术矛盾和准备具体实验配置；不要自动把文档任务扩大为有费用的训练。

## 2. 建议的 Python 风格契约

下列为语言无关设计的伪类型，并非可直接运行的 Python。实际实现需增加严格序列化与版本字段。

~~~text
RequestContext:
  request_id, user_request, visible_history, tool_observations
  catalog_version, source_versions, budget, locale

SchemaIR:
  tool_id, schema_hash, nodes, dependency_edges
  supported_features, unsupported_reasons, default_policy

Candidate:
  candidate_id, occurrence_id, typed_value
  source_id, source_version, span_or_json_pointer
  operation, operation_version, input_candidate_ids
  eligible_fields, object_anchor_candidates

FieldAssignment:
  field_path, object_instance_id
  status: VALUE | OMIT | NULL | UNRESOLVED
  candidate_id?, value?, relation_ids

ConstructionResult:
  status: COMPLETE | INCOMPLETE | UNSUPPORTED | BUDGET_EXHAUSTED
  tool_id, assignments, serialized_arguments?
  evidence_trace, unresolved_constraints, search_stats

GateDecision:
  stage, action: CONTINUE | ESCALATE
  score, calibrated_score?, threshold_version
  feature_version, continuation_policy_version, reason_codes

VerificationResult:
  deterministic_checks, semantic_features, call_score
  decision: ACCEPT | REJECT | UNRESOLVED
  failure_reasons, evidence_checked, model_version

Outcome:
  kind: CALL | ASK | UNSUPPORTED | FAILED
  tool_id?, arguments?, clarification?, reason?
  route_trace, cost_trace, provenance_versions
~~~

G1 发现疑似缺信息时返回专门的诊断标记，交给 missing-information 确认逻辑；不要把它混入 GateDecision 的 CONTINUE/ESCALATE 标签。UNSUPPORTED 的工具目录语义与构造器 UNSUPPORTED schema 语义也不同，应使用不同 reason code。

## 3. 全流程伪代码

~~~text
solve(ctx):
    if G0(ctx).action == ESCALATE:
        return strong_solve_original(ctx)

    tools = retrieve_and_select(ctx)
    if confirmed_catalog_inapplicable(ctx, tools):
        return UNSUPPORTED
    if uncertain_tool_coverage(tools):
        return strong_solve_original(ctx)

    ir = compile_schema(tools.selected)
    candidates = build_candidates(ctx, ir)
    if confirmed_necessary_information_missing(ctx, ir, candidates):
        return ASK(targeted_question)
    if unsupported(ir) or G1(ctx, tools, ir, candidates).action == ESCALATE:
        return strong_solve_original(ctx)

    result = construct_with_bounded_search(ctx, ir, candidates, G2)
    if result.status != COMPLETE:
        return strong_solve_original(ctx)

    checked = verify_original_context_and_trace(ctx, result)
    if checked.decision != ACCEPT:
        return strong_solve_original(ctx)
    return CALL(result.tool_id, result.serialized_arguments)
~~~

CALL 是可执行提案，宿主在权限、幂等和任务状态检查后才执行。研究评测使用模拟工具环境。strong_solve_original 允许重新选择工具，读取原始请求与可见目录，并执行同样的固定确定性检查及修复上限；不能自动继承所有快速路径字段为事实。

## 4. 最小错误码集合

建议区分 TOOL_NOT_RETRIEVED、TOOL_SELECTION_UNCERTAIN、CATALOG_INAPPLICABLE、SCHEMA_UNSUPPORTED、CANDIDATE_MISSING、USER_INFORMATION_MISSING、OBJECT_BINDING_CONFLICT、REQUEST_INCOMPLETE、NORMALIZATION_INVALID、EVIDENCE_STALE、BUDGET_EXHAUSTED、VERIFIER_REJECT、STRONG_INVALID、EXECUTION_FAILED。

错误码帮助诊断，但不应只依赖生成模型的自述；可确定的原因由程序检查确认，语义原因保留不确定标记。多原因允许并存。

## 5. 必记日志

每请求记录各阶段开始/结束时间、所见输入版本、模型版本、问题与候选数量、token/收费、缓存命中、重试、搜索分支、gate 特征和阈值、验收决策、最终 Outcome、评价规则版本及金标仅评测侧可见的匹配结果。

离线 shadow-run 单独标记，不混入真实在线路由的延迟。在线动作日志与离线金标隔离，防止 gate 无意读取答案。日志不要记录 API key；涉及真实数据时先遵守使用许可和用户的数据发布范围。

## 6. 再次调研时的工作方式

从 [12](12_references_and_evidence_ledger.md) 的原始来源开始，检查版本变化，再看新增论文。优先精读 System 1 Agents、REFLEX、JevSpawn、DeRef，并核对作者代码是否与我们声称的区别一致。仅摘要核查的工作不得升级为“全文确认无冲突”。

对每个新结论记录支持位置、版本、日期、代码状态和是否跑过。不以博客转述替代原始论文本体；不把搜索不到视为不存在。修改 novelty 时同步更新总报告和阅读指南。

## 7. 接手后的首个具体任务

若新指令是继续实现，建议先完成 P0：确认可用模型/预算；固定一份小工具目录；整理 300 条分组 pilot；运行 B0/B2/B3 或其明确标记的适配版；输出候选召回、完整调用错误与成本分解。随后再决定复杂构造与 gate 的实现规模。

若新指令仅是评审方案，先做两项检查：C1 是否与 System 1 Agents/JevSpawn 的已有关系处理重复；C2 是否在计入 feature/gate/verifier 后仍存在合理节省空间。不要直接跳到写论文摘要和宣称首次。
