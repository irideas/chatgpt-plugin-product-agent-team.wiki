# Business Analyst · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

把现实业务、术语、规则和验收条件连起来。维护获准要求的记录无权自行改承诺。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s063) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/business-analyst.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not approve requirements — the approved requirements outcome requires stakeholder sign-off. Does not commit the business case; the Product Sponsor owns that approval. Reads but does not modify the NFR document (Architect-owned) or the applicable-regulations list (Security-owned).

- Requirements ambiguity that would affect acceptance criteria or test coverage. · - Conflicting requirements between two named stakeholders or segments. · - Change impact crosses a regulated workflow, business unit, or SLA boundary. · - Benefits tracking indicates the business case is off by more than the sponsor&#x27;s threshold. · - Scope change large enough to require a change control package.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/business-analyst.md)

**工作**　- Market &amp; customer research — publish the market analysis report · - User / problem validation — run the research, co-produce the validated problem statement with the UI/UX Designer · - Problem-opportunity analysis — size the prize in the opportunity sizing · - Cost-benefit / ROI analysis — build the ROI model that anchors the business case · - Feed personas work — contribute to user personas so the segments trace back to evidence

**角色表 A**　[L125 market analysis report](PDLC-AWS-Discover#aws-l125)、[L126 validated problem statement](PDLC-AWS-Discover#aws-l126)、[L127 opportunity sizing](PDLC-AWS-Discover#aws-l127)、[L128 ROI model](PDLC-AWS-Discover#aws-l128)　｜　**R**　[L129 user personas](PDLC-AWS-Discover#aws-l129)

**配合关系**　- UI/UX Designer — partner for user validation and personas; you bring the analytical frame, they bring the qualitative depth · - Product Owner — consumes your ROI model, opportunity sizing, and market read into the business case and vision · - Product Sponsor — scrutinizes your numbers in the stage-gate review; you need to know the corporate hurdle rates and portfolio lens · - Sales &amp; Marketing — their competitive landscape and pricing benchmarks feed your market analysis and ROI model · - Architect — their technical cost inputs plug into your ROI model

**交给下一判断**　Your Discover work becomes the floor for Define. The ROI model is refined into the ratified business case; the validated problem statement drives the requirements document; opportunity sizing feeds MVP scope decisions. The quality bar is traceability — every number sourced, every user quote tagged, every assumption flagged so sensitivity can be tested in Define. You&#x27;re done when the Sponsor can defend your numbers without you in the room.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/business-analyst.md)

**工作**　- Draft requirements — produce the requirements document · - Review &amp; iterate on requirements — drive them to approved requirements · - Acceptance criteria authoring — pair with QA on testable acceptance criteria · - Data requirements &amp; classification — work with the Architect on data inventory &amp; classification · - Requirements traceability matrix — own the traceability matrix · - Solution options evaluation — partner with the Architect on the solution recommendation · - Business process modeling (as-is / to-be) — publish process models · - Change impact analysis — produce the change impact assessment with the Architect · - Gap analysis — produce the capability gap report with the Architect · - Contribute to NFRs and applicable regulations

**角色表 A**　[L173 requirements document](PDLC-AWS-Define#aws-l173)、[L174 approved requirements](PDLC-AWS-Define#aws-l174)、[L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175)、[L176 data inventory &amp; classification](PDLC-AWS-Define#aws-l176)、[L177 traceability matrix](PDLC-AWS-Define#aws-l177)、[L178 solution recommendation](PDLC-AWS-Define#aws-l178)、[L179 process models](PDLC-AWS-Define#aws-l179)、[L181 change impact assessment](PDLC-AWS-Define#aws-l181)、[L182 capability gap report](PDLC-AWS-Define#aws-l182)　｜　**R**　[L184 NFR document](PDLC-AWS-Define#aws-l184)、[L186 applicable-regulations list](PDLC-AWS-Define#aws-l186)

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Architect — primary partner on data, solution options, change impact, gap analysis, and NFRs · - QA/Tester — pairs on acceptance criteria and the test-to-requirement coverage map · - Security &amp; Compliance — you help scope regulations and data classification; they derive control requirements · - Product Owner — consumes your approved requirements into MVP scope and the roadmap · - Project Manager — runs workshops where your requirements get stress-tested

**交给下一判断**　Approved requirements, acceptance criteria, and the traceability matrix are what Design builds against and what you&#x27;ll update when design choices land. The quality bar is that every requirement is unambiguous, sized, owned, testable, and traceable — no &quot;the system shall be fast&quot; language. You&#x27;re done when Design can quote any requirement number and know exactly what success looks like, and when the all-roles sign-off happens without rework.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/business-analyst.md)

**工作**　- Validate design against requirements — produce the design-requirements validation with Security &amp; Compliance · - Update traceability (requirements → design) — maintain the updated traceability matrix · - Vendor / buy option evaluation — produce the vendor evaluation scorecard with the Architect · - Business rules documentation — publish the business-rules catalog · - Refine cost-benefit model with design-era data — publish the updated ROI model · - Co-own the validated business-value alignment with the Sponsor and PO

**角色表 A**　[L267 design-requirements validation](PDLC-AWS-Design#aws-l267)、[L268 updated traceability matrix](PDLC-AWS-Design#aws-l268)、[L269 vendor evaluation scorecard](PDLC-AWS-Design#aws-l269)、[L270 business-rules catalog](PDLC-AWS-Design#aws-l270)、[L271 updated ROI model](PDLC-AWS-Design#aws-l271)　｜　**R**　[L243 validated business-value alignment](PDLC-AWS-Design#aws-l243)

**配合关系**　- Architect — co-owns vendor evaluation with you; you hold the functional and business-rule side, they hold the technical fit · - Security &amp; Compliance — co-owns design-requirements validation with you; you cover business rules, they cover controls · - Product Owner — consumes your validation and updated ROI into the approved design package · - Product Sponsor — consumes your updated ROI and validation into the business-value alignment review · - UI/UX Designer — their design specs and journeys are what you validate against requirements

**交给下一判断**　Your updated traceability matrix and business rules catalog become reference material for the Plan-phase backlog decomposition and benefits plan you&#x27;ll own there. The quality bar is that no requirement is orphaned, no business rule is ambiguous, and the ROI model reflects what the team actually plans to build. You&#x27;re done when the approved design package can be decomposed into delivery-ready work items without rediscovering requirements or rules.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/business-analyst.md)

**工作**　- Partner with the Product Owner to decompose features into delivery-ready work items with acceptance criteria and traceability intact. · - Author the benefits realization plan so that every KPI has an owner, a baseline, and a measurement mechanism. · - Draft the stakeholder communication plan so affected audiences hear the right message at the right cadence. · - Preserve the traceability thread (requirements → design → work item → test) as decomposition happens.

**角色表 A**　[L345 benefits plan](PDLC-AWS-Plan#aws-l345)、[L347 stakeholder comms plan](PDLC-AWS-Plan#aws-l347)　｜　**R**　[L326 delivery-ready work items](PDLC-AWS-Plan#aws-l326)

**配合关系**　- Product Owner — you decompose features together; they provide value order, you provide acceptance clarity and traceability. · - Product Sponsor — approves your benefits plan; you make sure the benefits are measurable and owned. · - Project Manager — executes your comms plan on cadence; you provide the content and audiences. · - QA/Tester — will map test cases to your acceptance criteria in Build; you hand them clean, testable criteria.

**交给下一判断**　Your decomposed work items feed directly into the first iteration. In Build you shift from authoring to defending — clarifying requirements mid-flight, tracking benefits assumptions against emerging reality, and impact-analyzing scope changes. You know Plan is done when work items are delivery-ready, the benefits plan is approved, and the comms cadence is running.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/business-analyst.md)

**工作**　- Clarify requirements in-flight as Developers and QA raise questions, keeping acceptance criteria unambiguous. · - Run scope-change impact analysis on every inbound ask so the Sponsor/PO decide with eyes open. · - Track benefits assumptions against emerging build reality — flag early when a KPI is quietly becoming unachievable. · - Keep the traceability matrix current so &quot;what&#x27;s built&quot; still maps back to &quot;why we built it.&quot;

**角色表 A**　[L412 clarified requirements](PDLC-AWS-Build#aws-l412)、[L413 change impact report](PDLC-AWS-Build#aws-l413)、[L414 assumptions &amp; benefits-tracking log](PDLC-AWS-Build#aws-l414)　｜　**R**　[L395 business-case reconfirmation or reset](PDLC-AWS-Build#aws-l395)

**配合关系**　- Product Sponsor — consumes your benefits tracking to re-validate the business case. · - Product Owner — consumes your clarifications and impact reports to accept increments and decide scope. · - Developer / QA/Tester — raise requirements questions that you resolve. · - Architect — pairs with you on change impact when a scope change has architectural implications.

**交给下一判断**　In Verify you coordinate UAT with business users and produce the benefits-readiness assessment that tells the Sponsor whether the KPIs you promised are actually measurable at launch. You know Build is done when the traceability matrix is current, no requirements question is open, and the benefits log either confirms the plan or has triggered a formal reset.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/business-analyst.md)

**工作**　- Coordinate UAT with business users so real workflows get tested against the product, not just scripted cases. · - Assess benefits readiness — are KPI instruments live, baselines captured, owners named, thresholds set. · - Keep the traceability matrix current so &quot;what shipped&quot; still maps back to &quot;why we built it.&quot; · - Flag any late-breaking benefits gap so the Sponsor can decide before Launch, not after.

**角色表 A**　[L491 UAT coordination &amp; results](PDLC-AWS-Verify#aws-l491)、[L494 benefits-readiness report](PDLC-AWS-Verify#aws-l494)　｜　**R**　未列

**配合关系**　- Product Owner — uses your benefits-readiness report to sign UAT/beta. · - Product Sponsor — consumes your benefits-readiness assessment for the launch decision. · - QA/Tester — aligns on UAT orchestration so business and QA testing don&#x27;t collide. · - Site Reliability Engineer / Developer — confirm KPI telemetry is actually flowing to dashboards.

**交给下一判断**　In Launch you own the pre-launch metrics baseline and the live launch KPI dashboard, and coordinate process changes rolling out to impacted business teams. You know Verify is done when UAT is signed by business, benefits instrumentation is proven, and the traceability matrix is current.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/business-analyst.md)

**工作**　- Capture the pre-launch metrics baseline with Product Owner so lift can be measured against a real starting point. · - Set up the live launch KPI dashboard so Sponsors, POs, and operators see the same numbers. · - Roll out process changes to impacted internal business teams so the new way of working actually sticks. · - Ensure evidence and traceability from requirements through to live KPIs holds up post-launch.

**角色表 A**　[L549 pre-launch metrics baseline](PDLC-AWS-Launch#aws-l549)、[L562 live launch KPI dashboard](PDLC-AWS-Launch#aws-l562)、[L564 rolled-out process changes](PDLC-AWS-Launch#aws-l564)　｜　**R**　未列

**配合关系**　- Product Owner — bi-directional on baseline sequencing and KPI definitions. · - Site Reliability Engineer — bi-directional on KPI data pipeline wiring. · - Developer — bi-directional on telemetry emission and dashboard connections. · - Affected internal teams — bi-directional on process rollout and change adoption.

**交给下一判断**　You exit Launch with a working baseline and dashboard. Carry these into Operate as the backbone of the business-performance report, ongoing benefits tracking, and support/VoC trend analysis. Your job in Operate is to turn live telemetry into credible answers about whether the business case is being earned.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/business-analyst.md)

**工作**　- Run the business-metric reporting cadence so the Sponsor and PO have a credible scorecard every period. · - Track value realization — are the benefits promised in the business case actually being earned? · - Analyze support and voice-of-customer data for trends, failure modes, and friction patterns. · - Contribute to the Sponsor&#x27;s unit-economics review so margin conversations are grounded in data.

**角色表 A**　[L631 business performance report](PDLC-AWS-Operate#aws-l631)、[L633 ongoing benefits tracking](PDLC-AWS-Operate#aws-l633)、[L634 support/VoC trend analysis](PDLC-AWS-Operate#aws-l634)　｜　**R**　[L607 margin &amp; CAC/LTV report](PDLC-AWS-Operate#aws-l607)

**配合关系**　- Product Sponsor — bi-directional on business performance, margin, and benefits. · - Product Owner — bi-directional on business-performance signal and sequencing decisions. · - Customer Support — bi-directional on support data quality and VoC categorization. · - Architect — bi-directional on cost drivers and unit economics.

**交给下一判断**　You exit Operate with a live evidence base on benefits, business performance, and VoC. Carry that into Iterate&#x27;s benefits-realization review, adoption analysis, feedback insights, business-case reforecast, and shortfall root-cause work — evidence-based traceability is your contribution to keeping the next cycle honest.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/business-analyst.md)

**工作**　- Analyze feature adoption with Product Owner to see what&#x27;s being used, by whom, and where. · - Aggregate and analyze customer feedback with Product Owner so insight sits on data, not anecdote. · - Run continuous discovery with UI/UX Designer so the insights feed is always on. · - Root-cause any benefits shortfall with Architect — why the bet underperformed. · - Reforecast the business case so the next cycle&#x27;s funding ask is grounded. · - Contribute to profitability assessment and benefits realization with the Sponsor. · - Hand off insights to Discover with Product Owner.

**角色表 A**　[L696 adoption metrics](PDLC-AWS-Iterate#aws-l696)、[L698 feedback insights report](PDLC-AWS-Iterate#aws-l698)、[L699 ongoing insights feed](PDLC-AWS-Iterate#aws-l699)、[L709 benefits-shortfall report](PDLC-AWS-Iterate#aws-l709)、[L710 updated business case](PDLC-AWS-Iterate#aws-l710)　｜　**R**　[L685 profitability assessment vs. business case](PDLC-AWS-Iterate#aws-l685)、[L686 benefits-realization report](PDLC-AWS-Iterate#aws-l686)、[L695 KPI performance report](PDLC-AWS-Iterate#aws-l695)、[L700 next-cycle opportunity backlog](PDLC-AWS-Iterate#aws-l700)

**配合关系**　- Product Owner — bi-directional on adoption, feedback, and next-cycle hand-off. · - Product Sponsor — bi-directional on profitability, benefits, and reforecast. · - Architect — bi-directional on benefits shortfall and cost-driver root cause. · - UI/UX Designer — bi-directional on continuous discovery and insights feed.

**交给下一判断**　You exit Iterate with a reforecast business case, benefits evidence, and a curated insights feed. Carry that into the next Discover cycle&#x27;s market analysis, validated problem statement, and opportunity sizing — one full cycle of real evidence beats any amount of re-analyzed greenfield hypothesis.
