# Product Owner · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

在可用证据下排定产品结果。批准一项增量不等于能独自批准开放，运行短缺可能重开顺序。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s062) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/product-owner.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not make the go/no-go decision alone — it&#x27;s A for PO but is a committed organizational decision with Sponsor and Security/Legal gates. Does not own business case approval, pricing &amp; packaging plan, or legal approval. Does not accept increments (accepted increments) without the evidence that the acceptance criteria were met.

- Scope change large enough to alter the MVP scope statement or baseline commitments. · - Experiment result that invalidates the outcome hypothesis. · - KPI trending past a threshold the business case depends on. · - Conflicting stakeholder priorities that require a cross-portfolio decision. · - Customer-facing copy or launch-visible content drafted for an external audience.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/product-owner.md)

**工作**　- Ideation / opportunity framing — write the opportunity brief that gets this on the portfolio radar · - Document product vision — publish the vision statement the team will anchor to · - Problem-solution fit hypothesis — state the outcome hypothesis as a falsifiable bet · - Business planning — co-author the business case with the Sponsor · - Stakeholder identification &amp; alignment — build the stakeholder map with the Sponsor · - Early feasibility / risk assessment — commission the feasibility memo with the Architect and Sponsor

**角色表 A**　[L119 opportunity brief](PDLC-AWS-Discover#aws-l119)、[L120 vision statement](PDLC-AWS-Discover#aws-l120)、[L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121)、[L122 business case](PDLC-AWS-Discover#aws-l122)、[L123 stakeholder map](PDLC-AWS-Discover#aws-l123)、[L124 feasibility memo](PDLC-AWS-Discover#aws-l124)　｜　**R**　未列

**配合关系**　- Product Sponsor — your primary partner; you need strategic framing, funding, and stakeholder access in return for a ratifiable business case · - Architect — you need early feasibility and cost reads; they need the problem shape and scale ambition · - Business Analyst — their market analysis, ROI model, and opportunity sizing feed your business case · - UI/UX Designer — their persona work and problem validation sharpen your vision · - Project Manager — they keep leadership aligned and the stage-gate on track

**交给下一判断**　Every Discover artifact you own becomes an input to Define. The business case gets ratified; the vision anchors the product charter; the outcome hypothesis decomposes into KPIs and MVP scope. The quality bar is that every claim in your pack is sourced — numbers trace to the ROI model, user pain traces to the validated problem statement, risks trace to the feasibility memo. You&#x27;re done when the Sponsor can sign the exit decision without caveats you can&#x27;t answer.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/product-owner.md)

**工作**　- Create &amp; manage product roadmap — publish the product roadmap · - Success metrics / KPI definition — define KPI definitions with the Sponsor · - MVP / scope decision — draw the MVP scope statement with the Sponsor · - Co-sign the product charter — own the Product Owner side of the signed product charter · - Input on the commercial / delivery model — contribute to the commercial model decision

**角色表 A**　[L170 product roadmap](PDLC-AWS-Define#aws-l170)、[L171 KPI definitions](PDLC-AWS-Define#aws-l171)、[L172 MVP scope statement](PDLC-AWS-Define#aws-l172)　｜　**R**　[L168 signed product charter](PDLC-AWS-Define#aws-l168)、[L169 commercial model decision](PDLC-AWS-Define#aws-l169)

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Product Sponsor — co-owns the charter, KPIs, MVP scope, and commercial model with you · - Business Analyst — their requirements document, acceptance criteria, and traceability matrix give your backlog real shape · - Architect — their technical feasibility findings, NFRs, and solution recommendation shape what&#x27;s possible in MVP · - Project Manager — runs the workshops and drafts the charter; your decisions land in their schedule and RAID

**交给下一判断**　Your roadmap, KPIs, MVP scope, and the signed charter anchor every Design decision — what to prototype, what to threat-model, what to defer. The quality bar is that the scope line is sharp enough that when Architect and UI/UX propose options, you can choose between them in minutes instead of weeks. You&#x27;re done when the charter is signed, the MVP line is defended, and Design has a prioritized roadmap they can plan against.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/product-owner.md)

**工作**　- Sign off on the approved design package with the UI/UX Designer — the formal gate for the design pack · - Co-own the validated business-value alignment with the Sponsor and BA · - Co-own the confirmed scope/budget or change request with the Sponsor and PM · - Hold the MVP scope line as architecture and UX land — push back on scope creep · - Stay engaged with usability findings, vendor evaluation, and integration decisions that shape what users actually get

**角色表 A**　未列　｜　**R**　[L243 validated business-value alignment](PDLC-AWS-Design#aws-l243)、[L245 confirmed scope/budget or change request](PDLC-AWS-Design#aws-l245)、[L265 approved design package](PDLC-AWS-Design#aws-l265)

**配合关系**　- UI/UX Designer — your co-signer on the design package; you trust their usability findings and accessibility review · - Product Sponsor — co-owner of the business-value alignment and scope/budget checks · - Business Analyst — co-owns the business-value alignment review and updates the traceability matrix · - Architect — you approve the architecture at the business-scope level; they own the technical side · - Project Manager — coordinates the design reviews and the scope/budget reality check with you

**交给下一判断**　Your approved design package and scope-confirmation feed directly into Plan, where you own the prioritized backlog and help set SLOs. The quality bar is that the design package is unambiguous enough for Plan to decompose into work items without you relitigating decisions. You&#x27;re done when the team can begin backlog decomposition against a design you&#x27;ve personally approved, without scope being re-opened.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/product-owner.md)

**工作**　- Manage the product backlog so it is clear, ordered, and reflective of current strategy and constraints. · - Decompose features into work items with the Business Analyst so stories are sized, testable, and ready to pull. · - Partner with the SRE on SLA/SLO definition so reliability targets are a product decision, not just a platform one. · - Sequence enablers against features so technical runway and user value move together. · - Hold the line on &quot;delivery-ready&quot; as the entry criteria for Build.

**角色表 A**　[L325 prioritized backlog](PDLC-AWS-Plan#aws-l325)、[L326 delivery-ready work items](PDLC-AWS-Plan#aws-l326)　｜　**R**　[L332 service-level objectives](PDLC-AWS-Plan#aws-l332)

**配合关系**　- Business Analyst — decomposes features into work items with you and carries acceptance criteria; you provide the value order. · - Site Reliability Engineer — co-defines SLOs; you bring user expectation, they bring operational reality. · - Architect — surfaces technical enablers that compete with features; you decide sequence. · - Project Manager — takes your backlog into iteration planning; you keep it refined ahead of their horizon. · - Product Sponsor — needs confidence your sequence matches the business case; you keep them informed of trade-offs.

**交给下一判断**　Build starts with the top of your backlog. You are done with Plan when the first two iterations&#x27; worth of work is delivery-ready, SLOs are signed, and the team knows what &quot;next&quot; looks like. In Build you&#x27;ll switch from planning value to accepting it — progress review and increment acceptance become your primary lever.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/product-owner.md)

**工作**　- Review progress and accept increments with the Project Manager so every delivered slice has a clear &quot;done&quot; and &quot;not done.&quot; · - Co-own scope-change decisions with the Sponsor so emergent asks don&#x27;t quietly bloat the build. · - Keep the backlog refined ahead of the team — the next two iterations always delivery-ready. · - Stay close to Business Analyst clarifications and Architect conformance findings so the product you&#x27;re accepting is the one you planned.

**角色表 A**　[L398 accepted increments](PDLC-AWS-Build#aws-l398)　｜　**R**　[L394 scope-change decisions](PDLC-AWS-Build#aws-l394)

补查 [L402 MVP](PDLC-AWS-Build#aws-l402)。对象原卡与活动总表保留此件，角色表未将其列为 A/R。

**配合关系**　- Project Manager — co-owns increment acceptance; they run the cadence, you make the calls. · - Product Sponsor — arbitrates scope changes you surface; you do the analysis, they pay the political cost. · - Business Analyst — keeps requirements clarified mid-flight so acceptance is unambiguous. · - Architect — flags conformance or technical-impact concerns on what you&#x27;re about to accept. · - QA/Tester — confirms &quot;works&quot; with evidence, not assertion.

**交给下一判断**　In Verify you co-sign UAT/beta, approve the launch cohort with the Sponsor, and help commit to the launch window. You know Build is done when all in-scope increments are accepted, the business case is still intact, and you&#x27;re ready to start approving risk (not just features). Your backlog discipline in Build determines whether Verify is validation or rescue.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/product-owner.md)

**工作**　- Co-sign UAT/beta pre-launch validation with QA/Tester so user acceptance is evidence-based, not wishful. · - Co-own the approved launch cohort with the Sponsor so who gets it first matches risk appetite. · - Co-own the known-issues risk acceptance with the Sponsor and Security &amp; Compliance — you represent user impact. · - Stay close to UAT defect triage so what ships is what you&#x27;d want to ship.

**角色表 A**　未列　｜　**R**　[L473 approved launch cohort](PDLC-AWS-Verify#aws-l473)、[L475 approved known-issues &amp; risk acceptance](PDLC-AWS-Verify#aws-l475)、[L484 UAT/beta sign-off](PDLC-AWS-Verify#aws-l484)

**配合关系**　- QA/Tester — co-signs UAT/beta sign-off; you bring user value perspective to their evidence. · - Product Sponsor — co-owns cohort and risk-posture with you. · - Business Analyst — hands you the benefits-readiness report so you know the bet is still measurable. · - Security &amp; Compliance — co-owns risk posture when compliance risk affects launch cohort decisions.

**交给下一判断**　In Launch you co-own the go/no-go decision with Release Manager and Sponsor, and co-own the pricing &amp; packaging plan. You know Verify is done when UAT is signed, the cohort is approved, known issues are accepted or fixed, and you&#x27;re ready to sign go/no-go with confidence — not hope.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/product-owner.md)

**工作**　- Chair the launch readiness review and make the go/no-go call with the Release Manager and Product Sponsor. · - Align with Business Analyst on the pre-launch metrics baseline so value delivery can be measured. · - Ratify pricing &amp; packaging with Sales &amp; Marketing and Product Sponsor so commercial terms match product value. · - Confirm legal &amp; compliance sign-off is in hand before release. · - Stay reachable on launch day for trade-off calls that emerge during hypercare.

**角色表 A**　[L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)　｜　**R**　[L548 legal approval](PDLC-AWS-Launch#aws-l548)、[L549 pre-launch metrics baseline](PDLC-AWS-Launch#aws-l549)、[L558 pricing &amp; packaging plan](PDLC-AWS-Launch#aws-l558)

**配合关系**　- Product Sponsor — bi-directional on go/no-go ratification and pricing posture. · - Release Manager — bi-directional on launch readiness and release sequencing. · - Business Analyst — bi-directional on baseline metrics and KPI wiring. · - Security &amp; Compliance — bi-directional on legal sign-off and launch risk posture. · - Sales &amp; Marketing — bi-directional on pricing, packaging, and launch narrative.

**交给下一判断**　You exit Launch with the product live, a baselined scorecard, and a backlog ready to absorb real-customer signal. Point the team at KPI performance and support trends so the next sequencing decisions are grounded in Operate-phase evidence, not launch-week enthusiasm.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/product-owner.md)

**工作**　- Co-chair the business review meeting with the Product Sponsor to align portfolio and operational signal. · - Absorb support, incident, and KPI signal so backlog sequencing tracks real-customer reality. · - Make trade-off calls on operate-phase work (reactive fixes vs. planned feature investment). · - Feed Operate-phase learning into the Iterate roadmap refresh.

**角色表 A**　未列　｜　**R**　[L632 business review decisions](PDLC-AWS-Operate#aws-l632)

**配合关系**　- Product Sponsor — bi-directional on business review and portfolio posture. · - Business Analyst — bi-directional on business performance and benefits tracking. · - Customer Support — bi-directional on customer signal and health. · - Site Reliability Engineer — bi-directional on SLO performance and prioritized prod issues. · - Architect — bi-directional on architectural evolution and technical debt posture.

**交给下一判断**　You exit Operate with live customer signal, operational evidence, and a backlog pressure-tested against real usage. Carry that into Iterate&#x27;s roadmap refresh, KPI performance tracking, experimentation, and the next-cycle opportunity backlog — this is where you translate operating reality into the next wave of sequencing decisions.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/product-owner.md)

**工作**　- Refresh the roadmap with the Product Sponsor so next-cycle investment is grounded in real performance. · - Track KPI performance with Business Analyst so sequencing decisions are evidence-driven. · - Run A/B tests and experiments with Developer to validate hypotheses cheaply. · - Hand off insights to Discover with Business Analyst so the next cycle inherits signal. · - Prioritize bug fixes so the quality backlog stays honest. · - Decide sunset / deprecation with the Product Sponsor when that&#x27;s the right call. · - Contribute to adoption analysis and feedback insights with Business Analyst.

**角色表 A**　[L687 updated roadmap](PDLC-AWS-Iterate#aws-l687)、[L695 KPI performance report](PDLC-AWS-Iterate#aws-l695)、[L697 experiment results](PDLC-AWS-Iterate#aws-l697)、[L700 next-cycle opportunity backlog](PDLC-AWS-Iterate#aws-l700)、[L701 prioritized bug list](PDLC-AWS-Iterate#aws-l701)、[L703 deprecation plan](PDLC-AWS-Iterate#aws-l703)　｜　**R**　[L696 adoption metrics](PDLC-AWS-Iterate#aws-l696)、[L698 feedback insights report](PDLC-AWS-Iterate#aws-l698)

**配合关系**　- Product Sponsor — bi-directional on roadmap, deprecation, and portfolio posture. · - Business Analyst — bi-directional on KPI, adoption, feedback, and next-cycle hand-off. · - Developer — bi-directional on experiments and bug-fix sequencing. · - Architect — bi-directional on roadmap architectural implications and tech-debt posture.

**交给下一判断**　You exit Iterate with a refreshed roadmap and a next-cycle opportunity backlog on record. Carry that into the next Discover cycle — your job there is to re-frame opportunity and re-validate problem-solution fit with the benefit of one full cycle of real-customer evidence. That&#x27;s how each loop gets cheaper and sharper than the last.
