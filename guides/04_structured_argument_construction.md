# 结构化参数构造：把“填空”变成有约束的联合选择

状态：以下为拟实施算法，不是 Jev 官方内部结构，也不是已有实验结论。术语与控制流以 [03](03_problem_and_architecture.md) 为准。

## 1. 问题究竟难在哪里

标量填空可以在上下文中的几个数值之间选择；对象数组还必须决定有几条记录、每条记录有哪些字段、字段属于哪条记录、记录是否重复以及顺序是否有意义。例如“甲要两本 A，乙要三本 B；甲改成四本”中，2、3、4 都有文字来源，但只有甲→4、乙→3 的绑定符合最终请求。

因此，核心表示单位不是孤立的字段值，而是“对象实例、字段状态、候选值、关系及其依据”。我们希望扩展有限选择路径的适用范围，但不声称能用有限候选解决所有生成问题。

## 2. Schema 编译为中间表示

将工具 schema 编译成 SchemaIR，保留原始 schema 哈希和版本：

| 元素 | 内容 |
|---|---|
| 字段节点 | 路径、类型、required、nullable、enum、默认值、数值范围 |
| 结构节点 | object、array、items、长度约束、嵌套路径 |
| 依赖边 | 父子关系、分支条件、字段约束及已声明的业务关系 |
| 语义注释 | 工具文档对顺序、重复项、单位和默认行为的说明 |
| 能力标志 | 可支持、需特殊处理、不支持；不得静默忽略约束 |

JSON Schema 中的 default 通常是注释，不自动等于必须填入。是否填默认值应由工具调用契约明确规定。oneOf、anyOf、条件 schema、跨字段业务约束不能只按字段类型检查；第一版不支持的情况直接升级，并记录原因。

## 3. 构建候选和对象线索

候选提取先使用确定性解析、类型相关抽取和已有上下文中的实体/记录定位。允许增加轻量抽取器，但其延迟、训练数据及错误需要独立记录。每个候选至少包含：candidate_id、value、type、source_id、source_version、span 或 JSON pointer、operation、occurrence_id、候选适用的字段集合。

候选来源与变换仅限已定义的操作：

- COPY：复制原始文字或已经收到的工具结果。
- NORMALIZE：日期、单位或数字的可审计归一化，保留规则版本及输入。
- MAP：从已提供的有限映射表或 schema 枚举中映射。
- LOOKUP：读取当前可访问且允许使用的记录；若需要额外工具请求，作为显式步骤计费。
- DEFAULT：仅在工具契约允许且未被用户要求覆盖时使用。

不在输入中的实体 ID 不可凭名称编造。任意新内容生成、复杂计算或新的外部事实检索属于另一个能力范围，不能伪装成 COPY。

同一数值在两处出现，要保留两个 occurrence；同一共享条件作用于多个对象，也允许通过明确广播关系复用。不要加“一个数值只能用一次”的全局规则。对象数组的重复项、排序与集合语义必须服从工具定义。

## 4. 四种字段状态必须分开

~~~text
VALUE(v)   已有具体值；v 可以为 0、false、"" 或 []
OMIT       合法省略可选字段
NULL       schema 允许且语义上确实应填 null
UNRESOLVED 仍无法完成；不能当作合法输出
~~~

候选生成需要显式加入适用的 OMIT、NULL；required 不代表允许 null。用 if value 判断是否保留字段会误删 0 和 false，必须按状态处理。

## 5. 联合构造算法草案

先定位可能的对象锚点，例如“收件人甲”“第二项订单”，形成带 occurrence ID 的实例候选。实体是否应合并、哪些描述是更正关系，也是需要评分的决策，不能假设 NER 已解决对象划分。

令 z 为整个结构赋值，包含对象数、实例归属、字段状态和值。拟使用评分：

~~~text
S(z) = Σ unary(field, candidate | context, schema, object_anchor)
     + λ_rel Σ relation(object, field_pair, binding | context)
     + λ_req request_coverage(z | context)
     - λ_conf conflict_penalty(z)

z* ≈ bounded_search over z satisfying schema/type/known hard constraints
~~~

unary 来自 Jev 的有限选择/评分输出或一个本地分类模型；relation 表示字段与对象的归属、时间更正、共享条件等；request_coverage 评估请求中的必要记录是否被遗漏。三者都是待实现的估计器，不是可靠性证明。数值的量纲和尺度必须在开发集上统一，不能把不同评分接口返回的原始数直接相加。

第一版以有上限的 beam search 实现，不宣称找到全局最优。建议初始 beam=8、每字段保留最多 K=8 个候选，对象上限 16、嵌套深度 3；这些是 pilot 起点。被截断候选的数量、累计评分调用和未解决约束均写入轨迹，超预算就升级。

~~~text
compile(schema)
collect_candidates(context, schema)
enumerate_object_anchors_and_supported_skeletons()
score_independent_unaries_in_batches()
beam = initial_skeletons
for dependency_layer in schema_ir:
    propose bounded field/record expansions
    prune violations of deterministic constraints
    batch-score unresolved bindings and request relations
    keep best B partial structures, preserving alternative bindings
    if unsupported or budget exhausted or G2 rejects: ESCALATE
validate complete structures
if no supported complete candidate: ESCALATE
return best candidate + evidence + search diagnostics
~~~

先构造骨架再填字段是一个可实现起点；为了避免错误骨架不可恢复，beam 中需保留若干骨架替代，而不是提前固定唯一对象数。对长数组，如果分块会丢失全局更正或共享约束，必须保留全局摘要和最后完整性检查，不能将其视为独立请求。

## 6. 并行边界和复杂度

同一上下文下、不依赖彼此答案的 unary 问题可以批处理；明确对象关系后，一层中独立的字段也可批处理。依赖上层选项的问题下一轮再问。全面枚举所有组合会随字段和候选数指数增长，所以必须限制候选、骨架和搜索预算。

粗略地，独立评分量与字段数 F、候选数 K 相关；若枚举全字段对会出现 O(F²K²) 的负担，应仅对 schema/对象关系图中的必要边评分。beam、批次上限、上下文长度及 API 的计费单位决定实际开销。一次 API 请求并不代表常数计算量。

## 7. 能力上限诊断

分别测量正确工具是否被检索、正确值是否进入候选、正确对象骨架是否被保留，以及约束搜索是否找到正确组合。诊断实验可使用金标候选/金标对象绑定作为 oracle 上限，必须明确标注，不能混进真实部署结果。

候选覆盖差时，增加 gate 无法创造缺失答案；检索正确但绑定差时，应先修构造。若联合机制没有优于同候选独立选择，C1 尚未成立。

## 8. 创新边界

候选抽取、schema 编译和有限选择已有直接先例，联合评分和 beam search 也不是新算法。拟争取的增量是针对变长对象数组，将实例划分、绑定、更正与完整性纳入一个可预算、可退出、可审计的构造过程，并证明它在相同候选和后端下优于最强相关基线。对照细节见 [09](09_related_work_and_novelty.md)；路由训练见 [05](05_selective_routing_and_training.md)。
