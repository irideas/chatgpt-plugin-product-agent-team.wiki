# Discover（发现）· 是否值得把机会界定成一次投入？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md)　·　[回到本书的判断](PDLC-03-Discovery-and-Definition#pdlc-s098)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

一手现场观察能推翻细分人群假设。把“谁没遇到障碍”和不做的代价带进业务论证，才能分开问题存在、值得投入和有权继续。机会简报可由其他材料合载，反证条件不能省。

**近邻反证**　同样有预算，若资金只供调查，Define 承诺范围仍未获准。

**可对读的原项**　[L119 opportunity brief](PDLC-AWS-Discover#aws-l119) → [L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121) → [L126 validated problem statement](PDLC-AWS-Discover#aws-l126) → [L122 business case](PDLC-AWS-Discover#aws-l122) → [L138 approved budget &amp; investment commitment](PDLC-AWS-Discover#aws-l138) → [L139 Discover exit decision](PDLC-AWS-Discover#aws-l139)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　Product Owner 提出机会和可用事实反驳的成效假设，Business Analyst 查现行办法、已见问题与收益证据，UI/UX 辨人群和情境，Architect 判断限制，其他专业视事实问题补输入；Project Manager 准备对齐，Sponsor 作继续、暂缓或停止判断。投入承诺、领导层真正对齐、同意进入 Define 要各有依据。如果“重做入口”的困扰其实是拿不到固定修订，不把来访者的实现建议写成已定。实际输入可来自上一轮机会待办，不等于已验证新机会。

**原阶段意图**　Discover is led by the Product Owner framing the opportunity and vision, the Business Analyst building the market, problem-validation, and ROI evidence, and the Product Sponsor closing with a funded go/no-go decision. Around them, Sales &amp; Marketing supplies competitive and pricing intelligence, UI/UX produces early personas, the Architect provides technical feasibility and cost inputs, Security &amp; Compliance raises early regulatory and data-sensitivity flags, and the Project Manager coordinates the leadership team into alignment. · The phase ends at the Discover stage-gate review. Only opportunities that survive this gate move to Define.

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-1-discover) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-1-discover) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-1-discover) · [Architect](PDLC-AWS-Role-Architect#aws-1-discover) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-1-discover) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-1-discover) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-1-discover) · [Developer](PDLC-AWS-Role-Developer#aws-1-discover) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-1-discover) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-1-discover) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-1-discover) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-1-discover) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-1-discover)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§098](PDLC-03-Discovery-and-Definition#pdlc-s098)　发现交给定义的是能被推翻的问题判断。把反对的群体和不做的条件一起交出，不能凭愿景承诺范围。 [L119 opportunity brief](PDLC-AWS-Discover#aws-l119)、[L120 vision statement](PDLC-AWS-Discover#aws-l120)、[L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121)、[L123 stakeholder map](PDLC-AWS-Discover#aws-l123)、[L125 market analysis report](PDLC-AWS-Discover#aws-l125)、[L126 validated problem statement](PDLC-AWS-Discover#aws-l126)、[L129 user personas](PDLC-AWS-Discover#aws-l129)、[L130 competitive landscape report](PDLC-AWS-Discover#aws-l130)

- [§012](PDLC-01-Product#pdlc-s012)　比较投入时沿同一人群、时段与假设追到实际值。预算获准、收益预测和事后归因分别举证。 [L122 business case](PDLC-AWS-Discover#aws-l122)、[L124 feasibility memo](PDLC-AWS-Discover#aws-l124)、[L127 opportunity sizing](PDLC-AWS-Discover#aws-l127)、[L128 ROI model](PDLC-AWS-Discover#aws-l128)、[L131 pricing benchmark report](PDLC-AWS-Discover#aws-l131)、[L132 ROI technical inputs](PDLC-AWS-Discover#aws-l132)

- [§185](PDLC-06-Protection#pdlc-s185)　从资料流向确定义务、例外决定者及有效期。审查结论只随受审用途走，数据变更要查新增暴露。 [L133 regulatory risk flag](PDLC-AWS-Discover#aws-l133)、[L134 data-sensitivity flag](PDLC-AWS-Discover#aws-l134)

- [§053](PDLC-03-Phases#pdlc-s053)　资源承诺、环境可达、人员能独立承担和首次联合工作分别成立。查特定候选的开工条件。 [L135 initial project brief](PDLC-AWS-Discover#aws-l135)、[L137 strategic alignment statement](PDLC-AWS-Discover#aws-l137)

- [§139](PDLC-05-Decisions#pdlc-s139)　追到决定人、对象、所附条件与生效范围。共同参与和报告主责不能自动授予每位参加者批准权。 [L136 aligned leadership team](PDLC-AWS-Discover#aws-l136)、[L138 approved budget &amp; investment commitment](PDLC-AWS-Discover#aws-l138)、[L139 Discover exit decision](PDLC-AWS-Discover#aws-l139)

## Outcome · 需要成立的结果（3）

<a name="aws-l136"></a>

### L136 · Outcome · aligned leadership team

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L136) Sponsor/PO alignment facilitation → [aligned leadership team](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/outcomes/aligned-leadership-team.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-1-discover)　·　Stakeholders 

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-1-discover)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　发起人与产品负责人已经对机会、受益人和拟试承诺形成一致认识；会议材料只作旁证。

**对象**　The Product Sponsor and Product Owner have arrived at a shared view of the opportunity, the customer, and the bet they are being asked to make. This is not a document — it is a state of alignment that every downstream activity will reference.

**进入条件**　- Opportunity brief and vision statement have been reviewed by both · - Stakeholder map identifies who else must be consulted

**原件完成判据**　Shared problem framing and success definition are recorded. · Scope boundaries for the Discover phase are agreed. · Known disagreements are captured and parked, not hidden. · Decision rights are assigned for calls anticipated as the initiative progresses.

**出口信号**　Sponsor and PO speak with one voice when briefing other stakeholders.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L65)　Shared problem framing and success definition are recorded.

**Accelerated MVP**　optional when decision authority is the squad&#x27;s PO alone　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L119](PDLC-AWS-Discover#aws-l119)、[L120](PDLC-AWS-Discover#aws-l120)、[L121](PDLC-AWS-Discover#aws-l121)、[L122](PDLC-AWS-Discover#aws-l122)、[L123](PDLC-AWS-Discover#aws-l123)、[L124](PDLC-AWS-Discover#aws-l124)、[L125](PDLC-AWS-Discover#aws-l125)、[L126](PDLC-AWS-Discover#aws-l126)、[L127](PDLC-AWS-Discover#aws-l127)、[L128](PDLC-AWS-Discover#aws-l128)、[L129](PDLC-AWS-Discover#aws-l129)、[L130](PDLC-AWS-Discover#aws-l130)、[L131](PDLC-AWS-Discover#aws-l131)、[L132](PDLC-AWS-Discover#aws-l132)、[L133](PDLC-AWS-Discover#aws-l133)、[L134](PDLC-AWS-Discover#aws-l134)、[L135](PDLC-AWS-Discover#aws-l135)、[L137](PDLC-AWS-Discover#aws-l137)

<a name="aws-l138"></a>

### L138 · Outcome · approved budget &amp; investment commitment

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L138) Secure initiative funding → [approved budget &amp; investment commitment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/outcomes/approved-budget-investment-commitment.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　初始投入范围已由有权者承诺：人力、环境与外部费用；不能替代项目后续加码。

**对象**　The Product Sponsor has secured and communicated the initial funding envelope for the initiative, including headcount, infrastructure, and external spend.

**进入条件**　- Business case quantifies expected return · - Feasibility memo identifies major cost drivers · - ROI model is credible to finance

**原件完成判据**　An approved budget ceiling (operating plus capital) is recorded. · Headcount allocation across roles and phases is specified. · Funding horizon (runway before re-approval) is stated. · Re-approval triggers (variance thresholds or milestone gates) are defined.

**出口信号**　Hiring requisitions open and procurement can be initiated.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L66)　Approved budget ceiling and funding horizon are recorded.

**Accelerated MVP**　required — even a zero-dollar commitment is a decision worth recording　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L119](PDLC-AWS-Discover#aws-l119)、[L120](PDLC-AWS-Discover#aws-l120)、[L121](PDLC-AWS-Discover#aws-l121)、[L122](PDLC-AWS-Discover#aws-l122)、[L123](PDLC-AWS-Discover#aws-l123)、[L124](PDLC-AWS-Discover#aws-l124)、[L125](PDLC-AWS-Discover#aws-l125)、[L126](PDLC-AWS-Discover#aws-l126)、[L127](PDLC-AWS-Discover#aws-l127)、[L128](PDLC-AWS-Discover#aws-l128)、[L129](PDLC-AWS-Discover#aws-l129)、[L130](PDLC-AWS-Discover#aws-l130)、[L131](PDLC-AWS-Discover#aws-l131)、[L132](PDLC-AWS-Discover#aws-l132)、[L133](PDLC-AWS-Discover#aws-l133)、[L134](PDLC-AWS-Discover#aws-l134)、[L135](PDLC-AWS-Discover#aws-l135)、[L137](PDLC-AWS-Discover#aws-l137)

<a name="aws-l139"></a>

### L139 · Outcome · Discover exit decision

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L139) Discover stage-gate review → [Discover exit decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/outcomes/discover-exit-decision.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　有权者判断是否值得进入详细定义；回返或停止也是有效结论，准备好材料并未开工。

**对象**　A formal go / no-go gate. The Sponsor decides whether the opportunity is worth defining in detail. Discover ends here; Define only begins with a go.

**进入条件**　- All Discover artifacts complete (vision, business case, ROI model, feasibility memo, validated problem, market analysis, personas, competitive and pricing views, regulatory and data-sensitivity flags) · - Leadership team aligned · - Funding committed or conditioned

**原件完成判据**　Go/no-go/defer decision is recorded with named rationale. · Conditions attached to a &#x27;go&#x27; are listed and have owners. · Next-cycle instructions exist if &#x27;no-go&#x27; or &#x27;defer&#x27;.

**出口信号**　Define kicks off, or the initiative returns to the opportunity backlog.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L67)　Go/no-go/defer decision is recorded with named rationale.

**Accelerated MVP**　slim — an explicit &quot;we&#x27;re building this&quot; is enough; skip the formal gate　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L119](PDLC-AWS-Discover#aws-l119)、[L120](PDLC-AWS-Discover#aws-l120)、[L121](PDLC-AWS-Discover#aws-l121)、[L122](PDLC-AWS-Discover#aws-l122)、[L123](PDLC-AWS-Discover#aws-l123)、[L124](PDLC-AWS-Discover#aws-l124)、[L125](PDLC-AWS-Discover#aws-l125)、[L126](PDLC-AWS-Discover#aws-l126)、[L127](PDLC-AWS-Discover#aws-l127)、[L128](PDLC-AWS-Discover#aws-l128)、[L129](PDLC-AWS-Discover#aws-l129)、[L130](PDLC-AWS-Discover#aws-l130)、[L131](PDLC-AWS-Discover#aws-l131)、[L132](PDLC-AWS-Discover#aws-l132)、[L133](PDLC-AWS-Discover#aws-l133)、[L134](PDLC-AWS-Discover#aws-l134)、[L135](PDLC-AWS-Discover#aws-l135)、[L137](PDLC-AWS-Discover#aws-l137)

## Artifact · 可供检验的成果（18）

<a name="aws-l119"></a>

### L119 · Artifact · opportunity brief

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L119) Ideation / opportunity framing → [opportunity brief](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/opportunity-brief.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　[专业判断 §098](PDLC-03-Discovery-and-Definition#pdlc-s098)

**对象**　A short, one-to-two-page framing of an opportunity worth exploring — who the customer is, what is broken, why now, and the shape of the bet. It is the first durable artifact of the lifecycle and the seed every other Discover doc grows from.

**依赖**　- Customer signals — support tickets, sales losses, field anecdotes, VoC · - Portfolio/strategy context from the Product Sponsor · - Market rumblings and competitive moves · - Internal capability or constraint triggers (tech debt, compliance deadlines)

**原件完成判据**　One-sentence opportunity statement identifies customer, pain, and desired outcome. · Current state and cost-of-inaction are named. · At least one hypothesized customer segment is identified. · &quot;Why now&quot; is grounded in a specific trigger (market, regulatory, or internal). · At least one kill criterion is stated.

**谁据此判断**　- Product Sponsor — uses it to decide whether to fund further Discover work · - Business Analyst — uses it as the starting scope for market analysis and problem validation · - UI/UX Designer and Architect — scan it to sense-check personas and feasibility before committing research time

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L53)　One-sentence statement identifies customer, pain, and desired outcome.

**Accelerated MVP**　optional when the vision statement and outcome hypothesis together name the opportunity　·　两个导航副本均缺此项裁剪说明。

被引　[L120](PDLC-AWS-Discover#aws-l120)、[L121](PDLC-AWS-Discover#aws-l121)、[L123](PDLC-AWS-Discover#aws-l123)、[L126](PDLC-AWS-Discover#aws-l126)、[L132](PDLC-AWS-Discover#aws-l132)、[L133](PDLC-AWS-Discover#aws-l133)、[L134](PDLC-AWS-Discover#aws-l134)、[L135](PDLC-AWS-Discover#aws-l135)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)

<a name="aws-l120"></a>

### L120 · Artifact · vision statement

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L120) Document product vision → [vision statement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/vision-statement.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　[专业判断 §098](PDLC-03-Discovery-and-Definition#pdlc-s098)

**对象**　A durable, emotionally resonant statement of what the product aspires to be and who it serves 3–5 years out. It is not a roadmap and not a slogan — it is the north star sentence people repeat back in meetings when scope arguments heat up.

**依赖**　- Opportunity brief as framing · - Portfolio strategy and Sponsor&#x27;s long-term bets · - Early customer conversations from the BA&#x27;s problem validation · - Competitive and adjacent-market context

**原件完成判据**　Target user or customer is described in their own words. · The future-state world with the product in it is depicted. · At least one explicit anti-vision (what the product will not do) is stated. · A strategic aspiration (market position, category, or scale) is named. · Measurable signals that the vision is coming true are identified.

**谁据此判断**　- Product Sponsor — tests whether the vision ladders up to portfolio strategy · - Business Analyst and UI/UX Designer — use it to prioritize which personas and jobs-to-be-done to validate · - Every downstream role — uses it as tie-breaker when requirements or scope clash

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L64)　At least one explicit anti-vision (what the product will not do) is stated.

**Accelerated MVP**　required — the MVP needs a north star to evolve toward　·　两个导航副本均缺此项裁剪说明。

输入　[L119](PDLC-AWS-Discover#aws-l119)

被引　[L121](PDLC-AWS-Discover#aws-l121)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)

<a name="aws-l121"></a>

### L121 · Artifact · outcome hypothesis

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L121) Problem-solution fit hypothesis → [outcome hypothesis](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/outcome-hypothesis.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　[专业判断 §098](PDLC-03-Discovery-and-Definition#pdlc-s098)

**对象**　A falsifiable statement of the form &quot;we believe &#91;persona&#93; will &#91;behavior change&#93; because of &#91;intervention&#93;, resulting in &#91;measurable outcome&#93;.&quot; It turns a vague &quot;this should help&quot; into something Discover and later phases can actually test.

**依赖**　- Vision statement and opportunity brief · - Persona work in flight from the BA and UI/UX Designer · - Any baseline behavior data you already have (analytics, support trends)

**原件完成判据**　Hypothesis names a target persona and their current behavior. · The intervention (product capability or change) is specified. · The expected behavior change is stated. · A measurable outcome and success threshold are defined. · Disconfirming evidence is described.

**谁据此判断**　- Business Analyst — uses it to scope problem validation and select KPIs · - UI/UX Designer — tests it in user research and early concept work · - Product Sponsor — holds the team accountable to disconfirming evidence, not just supporting stories · - Downstream QA/Tester — traces acceptance criteria back to the outcomes that justified building

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L55)　Hypothesis defines a measurable outcome and success threshold.

**Accelerated MVP**　required — the MVP is the test of this hypothesis　·　两个导航副本均缺此项裁剪说明。

输入　[L119](PDLC-AWS-Discover#aws-l119)、[L120](PDLC-AWS-Discover#aws-l120)

被引　[L126](PDLC-AWS-Discover#aws-l126)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L402](PDLC-AWS-Build#aws-l402)

<a name="aws-l122"></a>

### L122 · Artifact · business case

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L122) Business planning → [business case](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/business-case.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　Stakeholders Product Sponsor

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-1-discover)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　The financial and strategic justification for investing in this initiative — what it will cost, what it will return, over what time horizon, and under what assumptions. This is the draft that becomes the approved business case in Define and the baseline every later phase measures actuals against.

**依赖**　- ROI model and ROI technical inputs · - Opportunity sizing and market analysis report · - Pricing benchmark report and competitive landscape report · - Feasibility memo for cost and risk posture · - Finance partner for method and corporate hurdle rates

**原件完成判据**　Executive summary names the bet and the ask in one paragraph. · Benefits include explicit assumptions, not just headline numbers. · Costs cover build, run, and opportunity over a 3-year horizon. · NPV, payback, and at least one sensitivity range are computed. · At least one re-forecast trigger is named.

**谁据此判断**　- Product Sponsor — ratifies it in Define and defends it in governance forums · - Business Analyst — traces benefits realization tracking back to these numbers throughout the lifecycle · - Architect — checks the cost assumptions against emerging technical choices in Design

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L47)　NPV, payback, and at least one sensitivity range are computed.

**Accelerated MVP**　slim — a back-of-napkin &quot;who benefits and by how much&quot; suffices; revisit before scaling investment　·　两个导航副本均缺此项裁剪说明。

输入　[L124](PDLC-AWS-Discover#aws-l124)、[L125](PDLC-AWS-Discover#aws-l125)、[L127](PDLC-AWS-Discover#aws-l127)、[L128](PDLC-AWS-Discover#aws-l128)、[L130](PDLC-AWS-Discover#aws-l130)、[L131](PDLC-AWS-Discover#aws-l131)、[L132](PDLC-AWS-Discover#aws-l132)

文中引用　[L167](PDLC-AWS-Define#aws-l167)

被引　[L127](PDLC-AWS-Discover#aws-l127)、[L128](PDLC-AWS-Discover#aws-l128)、[L130](PDLC-AWS-Discover#aws-l130)、[L132](PDLC-AWS-Discover#aws-l132)、[L136](PDLC-AWS-Discover#aws-l136)、[L137](PDLC-AWS-Discover#aws-l137)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L168](PDLC-AWS-Define#aws-l168)、[L171](PDLC-AWS-Define#aws-l171)、[L195](PDLC-AWS-Define#aws-l195)

<a name="aws-l123"></a>

### L123 · Artifact · stakeholder map

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L123) Stakeholder identification &amp; alignment → [stakeholder map](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/stakeholder-map.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　Stakeholders Product Sponsor

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-1-discover)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　[专业判断 §098](PDLC-03-Discovery-and-Definition#pdlc-s098)

**对象**　A named list of every person or group with influence over, interest in, or dependence on the initiative, classified by power, interest, and stance. It is the org chart the project will actually be run against — not the one on the HR site.

**依赖**　- Opportunity brief and strategic alignment statement · - Sponsor&#x27;s view of the political landscape · - Prior project histories with overlapping stakeholders · - Any regulator, partner, or customer advisory contacts already identified

**原件完成判据**　Stakeholders are listed by name and role, not title alone. · Each stakeholder is placed on the influence-vs-interest quadrant. · Each has a current stance (champion, neutral, skeptic, blocker) with evidence. · Decisions owned or veto rights held by each stakeholder are recorded. · Engagement cadence and channel are specified for each stakeholder.

**谁据此判断**　- Project Manager — uses it to build the stakeholder communication plan in Plan · - Product Sponsor — uses it to sequence exec conversations and unblock at steering · - Business Analyst — uses it to schedule interviews and workshops with the right attendees

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L60)　Each stakeholder carries a current stance with evidence.

**Accelerated MVP**　optional when the initiative is scoped to a single squad with no external dependencies　·　两个导航副本均缺此项裁剪说明。

输入　[L119](PDLC-AWS-Discover#aws-l119)、[L137](PDLC-AWS-Discover#aws-l137)

被引　[L135](PDLC-AWS-Discover#aws-l135)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L168](PDLC-AWS-Define#aws-l168)、[L181](PDLC-AWS-Define#aws-l181)、[L194](PDLC-AWS-Define#aws-l194)、[L195](PDLC-AWS-Define#aws-l195)、[L196](PDLC-AWS-Define#aws-l196)、[L274](PDLC-AWS-Design#aws-l274)

<a name="aws-l124"></a>

### L124 · Artifact · feasibility memo

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L124) Early feasibility / risk assessment → [feasibility memo](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/feasibility-memo.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-1-discover)　·　Stakeholders Architect, Product Sponsor

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-1-discover)、[product-owner A](PDLC-AWS-Role-ProductOwner#aws-1-discover)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　A short, honest read on whether the initiative is technically, operationally, legally, and commercially feasible before anyone commits serious money. It surfaces the &quot;we cannot do this because…&quot; constraints while they can still reshape scope cheaply.

**依赖**　- Architect&#x27;s early read on fit with current platform and patterns · - ROI technical inputs for cost-side constraints · - Regulatory risk flag and data-sensitivity flag · - Sponsor&#x27;s portfolio view (is this a bet the org has appetite for?)

**原件完成判据**　Memo covers at least three feasibility dimensions (technical, operational, regulatory, commercial, or data). · Each dimension carries a red/amber/green rating with supporting evidence. · Known blockers include the conditions that would make them go-possible. · At least one alternative (do-nothing, buy, partner, partial scope) is considered. · Memo recommends next investigations to retire the biggest amber/red items.

**谁据此判断**　- Product Sponsor — uses it to decide go / no-go / defer on further discovery spend · - Architect — carries amber items into Define&#x27;s technical feasibility findings · - Business Analyst — drafts problem validation to specifically retire the risks flagged here

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L50)　Each feasibility dimension carries a red/amber/green rating with supporting evidence.

**Accelerated MVP**　slim — named unknowns and planned spikes are enough; full memo comes before scaling　·　两个导航副本均缺此项裁剪说明。

输入　[L132](PDLC-AWS-Discover#aws-l132)、[L133](PDLC-AWS-Discover#aws-l133)、[L134](PDLC-AWS-Discover#aws-l134)

被引　[L122](PDLC-AWS-Discover#aws-l122)、[L132](PDLC-AWS-Discover#aws-l132)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L183](PDLC-AWS-Define#aws-l183)

<a name="aws-l125"></a>

### L125 · Artifact · market analysis report

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L125) Market &amp; customer research → [market analysis report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/market-analysis-report.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)　·　[专业判断 §098](PDLC-03-Discovery-and-Definition#pdlc-s098)

**对象**　A synthesis of market size, segmentation, trends, buyer behavior, and adjacent forces that affect whether the opportunity is real and growing. It is the evidence behind claims like &quot;the market for X is growing 18% YoY&quot; that show up in the business case.

**依赖**　- Primary interviews and surveys you ran during Discover · - Analyst reports, public filings, and industry data · - Support/VoC data if adjacent product already exists · - User personas work-in-progress for qualitative grounding

**原件完成判据**　TAM/SAM/SOM figures include methodology and sources, not just totals. · Segments the product will and will not serve are named with rationale. · Buyer, user, and economic-buyer roles are distinguished with jobs-to-be-done. · At least one demand driver and one restraint are identified with direction and magnitude. · Report carries a dated snapshot so it can be refreshed cleanly.

**谁据此判断**　- Product Sponsor — tests the &quot;is this market worth playing in&quot; question · - Product Owner — uses segmentation to sequence early adopter targets · - Sales &amp; Marketing — feeds it into pricing benchmark and later GTM planning · - Business Analyst (future you) — references it during benefits-realization reviews

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L52)　TAM/SAM/SOM figures include methodology and sources, not just totals.

**Accelerated MVP**　optional when the MVP targets a known audience the team already serves　·　两个导航副本均缺此项裁剪说明。

输入　[L129](PDLC-AWS-Discover#aws-l129)

下游　[L131](PDLC-AWS-Discover#aws-l131)

被引　[L122](PDLC-AWS-Discover#aws-l122)、[L126](PDLC-AWS-Discover#aws-l126)、[L127](PDLC-AWS-Discover#aws-l127)、[L129](PDLC-AWS-Discover#aws-l129)、[L130](PDLC-AWS-Discover#aws-l130)、[L133](PDLC-AWS-Discover#aws-l133)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L198](PDLC-AWS-Define#aws-l198)

<a name="aws-l126"></a>

### L126 · Artifact · validated problem statement

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L126) User / problem validation → [validated problem statement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/validated-problem-statement.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)　·　Stakeholders UI/UX Designer

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)、[ui-ux-designer R](PDLC-AWS-Role-UiUxDesigner#aws-1-discover)　·　[专业判断 §098](PDLC-03-Discovery-and-Definition#pdlc-s098)

**对象**　A crisp statement of the user problem, supported by enough primary evidence that the team can defend &quot;this problem is real, painful, and unmet.&quot; It converts the opening hunch in the opportunity brief into something the org is willing to spend Define-phase money on.

**依赖**　- Interview and diary-study data you and UI/UX ran · - User personas and the outcome hypothesis · - Market analysis report for context · - Support tickets, CRM losses, and internal stakeholder interviews if adjacent product exists

**原件完成判据**　Statement expresses the problem in user language with direct quotes. · Who has the problem, when, how often, and what it costs today are specified. · Current workarounds or competing alternatives users rely on are recorded. · Evidence base is quantified (interview count, survey n, data sources). · Severity and frequency are scored across target personas, and out-of-scope problems are listed.

**谁据此判断**　- Product Owner — uses it as the anchor for MVP scope in Define · - UI/UX Designer — uses it to frame journey mapping and usability research · - Architect — uses it to avoid solutioning for problems users do not actually have

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L63)　Evidence base is quantified (interview count, survey n, data sources).

**Accelerated MVP**　slim — 5 customer conversations beats a formal research report; skip if the team already operates in this domain　·　两个导航副本均缺此项裁剪说明。

输入　[L121](PDLC-AWS-Discover#aws-l121)、[L125](PDLC-AWS-Discover#aws-l125)、[L129](PDLC-AWS-Discover#aws-l129)

文中引用　[L119](PDLC-AWS-Discover#aws-l119)

被引　[L127](PDLC-AWS-Discover#aws-l127)、[L129](PDLC-AWS-Discover#aws-l129)、[L131](PDLC-AWS-Discover#aws-l131)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L172](PDLC-AWS-Define#aws-l172)、[L173](PDLC-AWS-Define#aws-l173)、[L179](PDLC-AWS-Define#aws-l179)、[L258](PDLC-AWS-Design#aws-l258)

<a name="aws-l127"></a>

### L127 · Artifact · opportunity sizing

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L127) Problem-opportunity analysis → [opportunity sizing](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/opportunity-sizing.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　A quantified view of how much value the opportunity could generate if the validated problem were solved — expressed in revenue, cost avoided, hours reclaimed, or whatever currency the Sponsor cares about. It is the bridge between the market analysis and the financial case.

**依赖**　- Market analysis report and validated problem statement · - User personas for volume and behavior assumptions · - Pricing benchmark report for per-unit value · - Finance-approved discount rates and adoption curve conventions

**原件完成判据**　Target addressable population is quantified with the reach mechanism named. · Per-unit value (revenue, hours saved, tickets deflected) is stated in the Sponsor&#x27;s currency. · Adoption and penetration assumptions cover a 3-year horizon. · Best, expected, and worst case sizings are each shown with their drivers. · At least one upside-gating dependency (capacity, enablement, regulatory) is listed.

**谁据此判断**　- Business Analyst — feeds it into the ROI model and business case · - Product Sponsor — uses it to rank this opportunity against other portfolio bets · - Product Owner — uses it to prioritize which segments to sequence first

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L54)　Best, expected, and worst case sizings are each shown with their drivers.

**Accelerated MVP**　optional when the MVP is a learning investment rather than a funding ask　·　两个导航副本均缺此项裁剪说明。

输入　[L125](PDLC-AWS-Discover#aws-l125)、[L126](PDLC-AWS-Discover#aws-l126)、[L129](PDLC-AWS-Discover#aws-l129)、[L131](PDLC-AWS-Discover#aws-l131)

下游　[L122](PDLC-AWS-Discover#aws-l122)、[L128](PDLC-AWS-Discover#aws-l128)

被引　[L122](PDLC-AWS-Discover#aws-l122)、[L128](PDLC-AWS-Discover#aws-l128)、[L136](PDLC-AWS-Discover#aws-l136)、[L137](PDLC-AWS-Discover#aws-l137)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)

<a name="aws-l128"></a>

### L128 · Artifact · ROI model

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L128) Cost-benefit / ROI analysis → [ROI model](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/roi-model.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　The working spreadsheet (or equivalent) that computes NPV, IRR, and payback from the benefit and cost inputs. It is the engine behind the business case — the business case is the narrative; this is the math.

**依赖**　- Opportunity sizing for benefit lines · - ROI technical inputs for build and run cost · - Pricing benchmark report for unit economics · - Finance-sanctioned discount rate and treatment of internal costs

**原件完成判据**　Cost inputs cover build, run, opportunity, and change-management lines. · Benefit inputs separate incremental revenue, cost avoidance, and productivity gain. · Adoption curve, discount rate, and time horizon assumptions are explicit. · NPV, IRR, and payback are computed under expected, best, and worst cases. · Sensitivity tornado covers the top 3-5 drivers.

**谁据此判断**　- Product Sponsor — uses it to defend funding in governance forums · - Product Owner — uses sensitivities to see which decisions actually move the needle · - Business Analyst (future you) — refines it in Design as updated ROI model and tracks actuals in Operate/Iterate

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L58)　NPV, IRR, and payback are computed under expected, best, and worst cases.

**Accelerated MVP**　optional when there is no funding gate requiring a formal model　·　两个导航副本均缺此项裁剪说明。

输入　[L127](PDLC-AWS-Discover#aws-l127)、[L131](PDLC-AWS-Discover#aws-l131)、[L132](PDLC-AWS-Discover#aws-l132)

下游　[L271](PDLC-AWS-Design#aws-l271)

文中引用　[L122](PDLC-AWS-Discover#aws-l122)

被引　[L122](PDLC-AWS-Discover#aws-l122)、[L127](PDLC-AWS-Discover#aws-l127)、[L131](PDLC-AWS-Discover#aws-l131)、[L132](PDLC-AWS-Discover#aws-l132)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L243](PDLC-AWS-Design#aws-l243)、[L271](PDLC-AWS-Design#aws-l271)

<a name="aws-l129"></a>

### L129 · Artifact · user personas

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01) · [P07](PDLC-AWS-Practices#aws-p07)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L129) Persona / target user definition → [user personas](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/user-personas.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-1-discover)　·　Stakeholders Business Analyst

Role 卡对照　[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-1-discover)、[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-1-discover)　·　[专业判断 §098](PDLC-03-Discovery-and-Definition#pdlc-s098)

**对象**　Evidence-based archetypes of the people the product is for — their goals, contexts, constraints, and jobs-to-be-done. Personas are not marketing posters; they are working tools that shape what gets built, tested, and supported.

**依赖**　- User interviews and contextual inquiry sessions · - Validated problem statement · - Market analysis report segmentation · - Existing support, CRM, and analytics data if adjacent product exists

**原件完成判据**　Document contains 3-5 primary personas, not more. · Each persona has a name, role, context, and the tools they currently use. · Each persona lists jobs-to-be-done with frequency and criticality. · Accessibility or assistive-technology considerations are captured per persona. · At least one representative research quote grounds each persona.

**谁据此判断**　- Business Analyst — uses personas as the &quot;who&quot; in requirements and acceptance criteria · - Product Owner — prioritizes backlog against the primary persona&#x27;s jobs · - QA/Tester — builds risk-based test coverage around the persona&#x27;s top journeys · - Sales &amp; Marketing — aligns messaging and segmentation to the same archetypes

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L62)　Document contains 3-5 primary personas with jobs-to-be-done per persona.

**Accelerated MVP**　slim — a single named target user is enough; expand once real usage data arrives　·　两个导航副本均缺此项裁剪说明。

输入　[L125](PDLC-AWS-Discover#aws-l125)、[L126](PDLC-AWS-Discover#aws-l126)

被引　[L125](PDLC-AWS-Discover#aws-l125)、[L126](PDLC-AWS-Discover#aws-l126)、[L127](PDLC-AWS-Discover#aws-l127)、[L131](PDLC-AWS-Discover#aws-l131)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L173](PDLC-AWS-Define#aws-l173)、[L179](PDLC-AWS-Define#aws-l179)、[L193](PDLC-AWS-Define#aws-l193)、[L198](PDLC-AWS-Define#aws-l198)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L263](PDLC-AWS-Design#aws-l263)

<a name="aws-l130"></a>

### L130 · Artifact · competitive landscape report

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L130) Competitor analysis → [competitive landscape report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/competitive-landscape-report.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-1-discover)　·　[专业判断 §098](PDLC-03-Discovery-and-Definition#pdlc-s098)

**对象**　A structured view of who else plays in or near the opportunity space — direct competitors, indirect substitutes, and the &quot;good enough&quot; status quo. It is how the org sees the table it is about to sit down at.

**依赖**　- Win-loss data from sales if adjacent product exists · - Customer interviews from the BA&#x27;s problem validation · - Analyst reports, review sites, public pricing pages · - Product teardown of top 2–3 competitors

**原件完成判据**　Direct competitor set lists product, pricing, target segments, and recent moves for each entry. · At least one indirect substitute (including internal tools or spreadsheets) is named. · Each competitor has strengths, weaknesses, and positioning recorded. · At least one white-space opportunity is identified with defensibility rationale. · Report carries a dated snapshot and source list.

**谁据此判断**　- Product Sponsor — uses it to test &quot;is there room to play here?&quot; · - Product Owner — uses white-space to shape MVP differentiation · - Business Analyst — feeds it into the business case and market analysis report · - Sales &amp; Marketing (future) — evolves it into battlecards and launch positioning

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L48)　At least one white-space opportunity is identified with defensibility rationale.

**Accelerated MVP**　optional when the MVP isn&#x27;t positioned against specific competitors yet　·　两个导航副本均缺此项裁剪说明。

下游　[L122](PDLC-AWS-Discover#aws-l122)、[L125](PDLC-AWS-Discover#aws-l125)

被引　[L122](PDLC-AWS-Discover#aws-l122)、[L131](PDLC-AWS-Discover#aws-l131)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L198](PDLC-AWS-Define#aws-l198)

<a name="aws-l131"></a>

### L131 · Artifact · pricing benchmark report

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P25](PDLC-AWS-Practices#aws-p25)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L131) Pricing research → [pricing benchmark report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/pricing-benchmark-report.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-1-discover)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　Comparative pricing data across competitors, substitutes, and adjacent markets, mapped against value delivered and buyer willingness-to-pay. It is how the team arrives at a defensible pricing hypothesis before Design-era commitments make it expensive to change.

**依赖**　- Competitive landscape report · - User personas and validated problem statement for value framing · - Primary pricing interviews / van Westendorp-style surveys if feasible · - Finance guidance on margin floors and portfolio pricing norms

**原件完成判据**　Competitor pricing shows list, discounted, and effective prices with sources and dates. · Pricing models (per-seat, per-usage, tiered, outcome-based) and their prevalence are compared. · At least one value-metric candidate is identified and tied to a customer outcome. · Willingness-to-pay signals or price-sensitivity segmentation are recorded. · Report ends with a recommended pricing hypothesis expressed as a range.

**谁据此判断**　- Business Analyst — plugs per-unit value assumptions into the ROI model · - Product Owner and Product Sponsor — use it to test commercial viability · - Sales &amp; Marketing (future) — evolves it into the pricing &amp; packaging plan at launch

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L56)　Report ends with a recommended pricing hypothesis expressed as a range.

**Accelerated MVP**　optional when the MVP isn&#x27;t monetized　·　两个导航副本均缺此项裁剪说明。

输入　[L126](PDLC-AWS-Discover#aws-l126)、[L129](PDLC-AWS-Discover#aws-l129)、[L130](PDLC-AWS-Discover#aws-l130)

下游　[L128](PDLC-AWS-Discover#aws-l128)

被引　[L122](PDLC-AWS-Discover#aws-l122)、[L125](PDLC-AWS-Discover#aws-l125)、[L127](PDLC-AWS-Discover#aws-l127)、[L128](PDLC-AWS-Discover#aws-l128)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L198](PDLC-AWS-Define#aws-l198)

**下游读路校正。** [Who consumes it 原行](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/pricing-benchmark-report.md#L49) 的相对链接多退一级。固定版目标在 `phases/7-launch/artifacts/`，此处按实际文件转到[L558 pricing &amp; packaging plan](PDLC-AWS-Launch#aws-l558)。Sales & Marketing 将定价参照发展成发布时的定价与套餐方案。这是原文给出的使用方向，不能据链接认定必需依赖、已实际采用或取得授权。

<a name="aws-l132"></a>

### L132 · Artifact · ROI technical inputs

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L132) Technical cost &amp; feasibility inputs → [ROI technical inputs](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/roi-technical-inputs.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-1-discover)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　The technical cost side of the ROI: rough-order-of-magnitude build effort, run cost, integration cost, and the cost of the non-functional commitments implied by the opportunity. This is what keeps the ROI model honest on the cost side.

**依赖**　- Opportunity brief and early scope shape · - Feasibility memo for the constraint landscape · - Platform team rate cards and current infra unit economics · - Vendor quotes or public pricing for likely buy candidates

**原件完成判据**　T-shirt build effort lists major cost drivers, not just a total. · Run-cost model covers infrastructure, licenses, SRE, on-call, and compliance. · Integration cost is estimated against named upstream/downstream systems. · NFR-driven costs (availability, residency, recovery, scale) are called out. · Technical risks that could move the number by &gt;30% are listed.

**谁据此判断**　- Business Analyst — plugs cost lines into the ROI model and business case · - Product Sponsor — tests affordability against portfolio budget · - Architect (future you) — refines these numbers through technical feasibility findings and the design-era updated ROI model

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L59)　Technical risks that could move the number by &gt;30% are listed.

**Accelerated MVP**　optional when there is no formal ROI model　·　两个导航副本均缺此项裁剪说明。

输入　[L119](PDLC-AWS-Discover#aws-l119)、[L124](PDLC-AWS-Discover#aws-l124)

下游　[L122](PDLC-AWS-Discover#aws-l122)、[L128](PDLC-AWS-Discover#aws-l128)、[L183](PDLC-AWS-Define#aws-l183)、[L271](PDLC-AWS-Design#aws-l271)

文中引用　[L128](PDLC-AWS-Discover#aws-l128)

被引　[L122](PDLC-AWS-Discover#aws-l122)、[L124](PDLC-AWS-Discover#aws-l124)、[L128](PDLC-AWS-Discover#aws-l128)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L178](PDLC-AWS-Define#aws-l178)

<a name="aws-l133"></a>

### L133 · Artifact · regulatory risk flag

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L133) Initial regulatory landscape scan → [regulatory risk flag](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/regulatory-risk-flag.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-1-discover)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　A first-pass scan of the regulatory and legal landscape the opportunity will touch — data protection, industry-specific rules, export controls, accessibility mandates, and anything else that could block or reshape the work. It is a flag, not a full assessment; the goal is to surface known unknowns early.

**依赖**　- Opportunity brief and market analysis report for geography and segment · - Data-sensitivity flag sibling scan · - Internal compliance register and prior initiatives in the same space · - Legal counsel for anything non-obvious

**原件完成判据**　Jurisdictions the product will reach are listed. · Applicable regimes each carry a confidence rating (definitely, likely, possible). · Data categories and triggers (PII, PHI, financial, children&#x27;s data) are named. · Industry-specific rules and certifications are recorded where relevant. · Open questions requiring Define-phase legal review are logged.

**谁据此判断**　- Product Sponsor — factors regulatory risk into go / no-go / defer · - Architect — shapes early feasibility conclusions and NFR candidates · - Security &amp; Compliance (future you) — promotes flags into the applicable-regulations list in Define

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L57)　Applicable regimes each carry a confidence rating (definitely, likely, possible).

**Accelerated MVP**　required — the accelerated path still needs to know whether any regulation applies　·　两个导航副本均缺此项裁剪说明。

输入　[L119](PDLC-AWS-Discover#aws-l119)、[L125](PDLC-AWS-Discover#aws-l125)、[L134](PDLC-AWS-Discover#aws-l134)

下游　[L186](PDLC-AWS-Define#aws-l186)

被引　[L124](PDLC-AWS-Discover#aws-l124)、[L134](PDLC-AWS-Discover#aws-l134)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L176](PDLC-AWS-Define#aws-l176)、[L186](PDLC-AWS-Define#aws-l186)

<a name="aws-l134"></a>

### L134 · Artifact · data-sensitivity flag

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L134) Data sensitivity early read → [data-sensitivity flag](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/data-sensitivity-flag.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-1-discover)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　An early, coarse read on the sensitivity of data the product will collect, process, store, or share. It flags the &quot;this touches PHI&quot; or &quot;this handles payment data&quot; reality before Architecture picks a stack that cannot support it.

**依赖**　- Opportunity brief and draft user journeys · - Regulatory risk flag for jurisdictional triggers · - Org data classification policy and tiering scheme · - Architect&#x27;s early system-context sketch

**原件完成判据**　Expected data categories are enumerated (e.g., PII, PHI, PCI, credentials). · Data subjects and their jurisdictions are named. · Sources and sinks across the product boundary are listed. · A preliminary classification tier is assigned against the org&#x27;s scheme. · At least one red-line category is stated.

**谁据此判断**　- Architect — uses it to rule candidate stacks and deployment models in or out · - Product Sponsor — sees the true regulatory gravity of the initiative · - Security &amp; Compliance (future you) — promotes this into data inventory &amp; classification and the privacy impact assessment in Define

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L49)　Preliminary classification tier is assigned against the org&#x27;s scheme.

**Accelerated MVP**　required — data sensitivity dictates which other artifacts become non-negotiable　·　两个导航副本均缺此项裁剪说明。

输入　[L119](PDLC-AWS-Discover#aws-l119)、[L133](PDLC-AWS-Discover#aws-l133)

下游　[L176](PDLC-AWS-Define#aws-l176)、[L189](PDLC-AWS-Define#aws-l189)

被引　[L124](PDLC-AWS-Discover#aws-l124)、[L133](PDLC-AWS-Discover#aws-l133)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L176](PDLC-AWS-Define#aws-l176)、[L186](PDLC-AWS-Define#aws-l186)

<a name="aws-l135"></a>

### L135 · Artifact · initial project brief

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L135) Project initiation / pre-kickoff coordination → [initial project brief](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/initial-project-brief.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-1-discover)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-1-discover)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　A one-page logistics brief that the PM uses to coordinate the Discover phase itself — who is doing what, when the gate review is, what risks are live, and what the team needs from the Sponsor. It is not the product brief; it is the project brief for the Discover phase.

**依赖**　- Opportunity brief and Sponsor&#x27;s framing · - Stakeholder map to know who needs what engagement · - Available capacity of Discover-phase contributors (BA, UI/UX, Architect, S&amp;C) · - Portfolio calendar for competing commitments

**原件完成判据**　Discover team members are named with their roles. · Milestones and a stage-gate date are listed. · Top 3-5 risks each have a named owner. · Information and access needs from Sponsor, customers, or partners are specified. · Budget and time box for the Discover phase are stated.

**谁据此判断**　- Product Sponsor — uses it to know what to unblock and when to expect the gate · - Discover contributors — use it to plan their weeks and flag impediments · - Project Manager (future you) — evolves it into the Define-phase schedule draft

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L51)　Top 3-5 risks each have a named owner.

**Accelerated MVP**　slim — a one-pager of &quot;why, who, what, when&quot; suffices　·　两个导航副本均缺此项裁剪说明。

输入　[L119](PDLC-AWS-Discover#aws-l119)、[L123](PDLC-AWS-Discover#aws-l123)

被引　[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L274](PDLC-AWS-Design#aws-l274)

<a name="aws-l137"></a>

### L137 · Artifact · strategic alignment statement

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L137) Align to portfolio strategy → [strategic alignment statement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/strategic-alignment-statement.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-1-discover)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-1-discover)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　A short, explicit statement of how this initiative ladders up to corporate and portfolio strategy — which strategic bet it supports, which pillar it advances, and which trade-offs it is making against other bets. It is the Sponsor&#x27;s answer to &quot;why this, why now, why instead of something else.&quot;

**依赖**　- Current corporate strategy and OKR cascade · - Portfolio roadmap and capital allocation view · - Architect&#x27;s input on enterprise-fit and platform alignment · - Business case and opportunity sizing for quantified contribution

**原件完成判据**　Statement links explicitly to specific corporate strategy pillars or OKRs. · The portfolio bet this initiative belongs to is named. · What is being said &quot;no&quot; to by saying &quot;yes&quot; is explicitly recorded. · Coherence with adjacent initiatives is marked (reinforces / neutral / conflicts). · Re-evaluation triggers (strategic pivots, market shifts) are listed.

**谁据此判断**　- Product Sponsor peers and executive leadership — for alignment and air-cover · - Architect — uses it as the &quot;why&quot; behind NFR priorities and build-vs-buy posture · - Project Manager — references it when scope pressure tests strategic fit

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/README.md#L61)　Statement links explicitly to specific corporate strategy pillars or OKRs.

**Accelerated MVP**　optional when the initiative doesn&#x27;t compete for portfolio funding　·　两个导航副本均缺此项裁剪说明。

输入　[L122](PDLC-AWS-Discover#aws-l122)、[L127](PDLC-AWS-Discover#aws-l127)

被引　[L123](PDLC-AWS-Discover#aws-l123)、[L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L168](PDLC-AWS-Define#aws-l168)、[L195](PDLC-AWS-Define#aws-l195)
