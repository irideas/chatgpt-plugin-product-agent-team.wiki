# Adoption · 选择什么工作交给 AI，哪些理由足以拒绝

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[固定导引](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/README.md) · [Maturity Assessment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/maturity-assessment.md) · [Maturity Model](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/maturity-model.md) · [Human-in-the-Loop Framework](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/hitl-framework.md)

## 同样叫成熟度，先辨评价对象

**Maturity Assessment** 对阶段活动盘点人工、辅助与自治的实际分布。按角色看参与面，组织汇总时要保留活动数权重。战略治理、数据、技术与工具、人员技能、文化则在组织层面判断。两方面都用 Sporadic、Isolated、Struggling、Scaling、Mature 描述。高参与而缺值守、基础设施具备而没有真实使用都可能发生。前者宜先恢复承接条件，后者先查问题与适用性。不能用这五个词推断交付改善。

**Maturity Model** 关注一条工作流。AWS L0 人独立完成，L1 由 AI 起草人定稿，L2 由 AI 成件人采用前审核，L3 在已定触发条件内端到端运行并按例外交人。横向分别看单一角色、单阶段多数活跃角色、跨阶段交接和全生命周期。若每一阶段都有人用 AI 写初稿却互不消费，不能当作跨阶段交接。[原四档与本书六档如何区分](PDLC-06-Competence#pdlc-s216b)。

### 80% 覆盖，为什么可以没有一项自治

假设一个阶段有 10 项活动，8 项日常由 AI 起草、由人逐件修改定稿，另 2 项全由人完成。按[阶段覆盖口径](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/maturity-assessment.md#L83-L93)，分母是这 10 项活动，分子是 Assistive 与 Autonomous 的合计，即（8 + 0）÷ 10 = **80%**。单看数值，这落在阶段 Mature 的 76% 以上区间。原表同一行还写着 “Many Autonomous activities”。本例没有一项自治，须并列写出这个差异，仅凭比例不能说已经具备原表所描述的运行方式。

按[单项活动判据](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/maturity-assessment.md#L67-L77)，这 8 项若已在生产中常规使用、由人负责成果，可记为 Scaling / Assistive。单项 Mature 要求界内端到端执行并有明确的转交条件。按[工作流自主程度](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/maturity-model.md#L13-L18)，这 8 项仍是 **AWS L1**，另 2 项是 AWS L0。在相同的 10 项活动中，只把那 8 项的起草次数增加一倍，活动覆盖率和定稿权都不变。组织能否接管、谁有批准权或执行权、业务结果有无改善，仍要各自举证。

**HITL** 须把受影响范围、可逆性、监管与审计、用户可见性、错放与误拒代价同时计入。把连续多笔合起来估损，核真正试过的撤回、审计原件和用户可见时点，指明什么异常结束自主处理、谁能接管、怎样复查结果、怎样缩减或退出。原文的受监管企业、成长型公司与内部团队是三种权衡示例。内部工具若实际向外部发送消息，原来的低影响前提立即失效。[转交期限与实际制止](PDLC-06-Competence#pdlc-s216e)。

## Anti-patterns · 一个误判会破坏哪种依据

- [1. AI writes code without an approved design artifact](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L9)　有代码候选没有有效设计或替代证据：查先前承诺、技术条件与谁有权改，再推进。 [实践组合](PDLC-04-Practices#pdlc-s112)

- [2. One prompt plays multiple roles](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L22)　用一个提示混合所有专业角色：易失去独立反证；小事可兼任，重要判断保留专业制衡。 [个人判断与组队](PDLC-06-Competence#pdlc-s221a)

- [3. No human on the Definition of Done](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L34)　完成条件没有有效的人类判断：缺资格、时机和拒收能力就不能靠“人在环中”措辞。 [审核前的效力](PDLC-06-Competence#pdlc-s216c)

- [4. Autonomy set by vibes, not by blast radius](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L46)　自主范围按感觉放大：用影响、证据、人实际能否接管与可逆性决定。 [限额与干预](PDLC-06-Competence#pdlc-s216e)

- [5. Agent cards written before artifact docs exist](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L58)　先配 Agent 再想它交什么：以真实职责、生产消费对象和完成条件反推，不做岗位凑数。 [专业分工](PDLC-03-Roles#pdlc-s059)

- [6. Skipping Discover because AI makes Build cheap](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L70)　因 Build 变快跳过 Discover：加速不能补证问题存在、替代办法无效或值得投入。 [发现的依据](PDLC-03-Discovery-and-Definition#pdlc-s098)

- [7. Treating AI output as source of truth rather than draft](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L82)　AI 文本直接变权威：保留原件和采用决定，同源材料不能互证。 [实际权源](PDLC-04-Practices#pdlc-s110)

- [8. Letting AI choose tools without governance](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L94)　允许 AI 自由换工具：声明访问、持久化、数据范围和行动权限，核相同语义是否仍成立。 [真实组合](PDLC-06-Architecture-and-Data#pdlc-s162)

- [9. No escalation triggers — AI runs until something breaks](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L106)　无例外直到坏了才干预：定义可辨认的条件、实际暂停和转交，超时不变授权。 [接管与恢复](PDLC-07-Operations#pdlc-s229a)

- [10. Uniform autonomy across roles (chasing symmetry on the grid)](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L118)　给所有岗位统一一档：按工作和后果分别选分工；同一团队混合是正常可能。 [分段预授权](PDLC-06-Competence#pdlc-s216d)

- [11. Measuring velocity instead of leverage](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L130)　只量速度：同时量真实交付、组织收益和补救、审核、协调成本。 [度量对象](PDLC-07-Operations#pdlc-s238)

- [12. Treating AI adoption as a tool rollout, not a culture change](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/anti-patterns.md#L142)　把组织学习当工具安装：看人实际用、职责是否承担和效果是否累积，保留反馈与不采用的选择。 [建设与采用](PDLC-04-Practices#pdlc-s125)

## Objection handling · 当反对意见可能成立

- [1. &quot;AI will make our engineers worse at their job&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L9)　比较撤掉辅助后的独立首判与陌生题表现，技能退化要保留练习与可接管者。

- [2. &quot;We can&#x27;t have AI touching production code&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L20)　生产代码不可接触时，只评获准材料上的用途，不能借脱敏名义改变授权。

- [3. &quot;Our regulator won&#x27;t allow this&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L31)　核具体受限对象、法域和审计要求。确有禁止时保留禁止。

- [4. &quot;We tried an AI pilot; it didn&#x27;t stick&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L42)　查上次试点在哪一环失效，尤其是交接与实际使用条件。

- [5. &quot;This just speeds up the wrong thing&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L53)　回到问题证据和不做的价值，缩短错误方案工期不会改进方向。

- [6. &quot;Our team won&#x27;t trust AI output&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L64)　用可拒绝的真实交件和复查原件建立信赖。

- [7. &quot;We&#x27;d have to rewrite our PDLC&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L75)　先辨原有工作中哪些关系已能成立，避免为接入重写有效流程。

- [8. &quot;We can&#x27;t measure whether this is working&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L86)　没有同口径基准只能报告当期事实，保留未知成本。

- [9. &quot;We&#x27;re too small / too big for this&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L102)　小团队可兼责，大团队可分段，独立性要求仍须满足。

- [10. &quot;Who&#x27;s accountable when the AI is wrong?&quot;](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/objection-handling.md#L113)　明确谁划界、谁采用、谁能止用及承担补救。不能把责任交给模型名。

判断是否值得采用，还须回到[组合相对单人究竟改善了什么](PDLC-06-Competence#pdlc-s221a)。这些异议不构成固定批准顺序。
