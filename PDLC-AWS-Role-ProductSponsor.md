# Product Sponsor (VP Product / CPO / GM / Executive Sponsor) · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

把经营目的、投入边界和风险容忍联系起来。预算能否承诺取决于本地投资权，整理商业论证不能代替作出决定。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s061) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/product-sponsor.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

- Funding and investment commitments — approved budget &amp; investment commitment, approved resource commitment, baselined schedule &amp; budget commitment, reforecast decision. · - Kill / pivot / double-down calls — portfolio investment decision, portfolio priority decision, business-case reconfirmation or reset. · - Risk acceptance — ratified risk decisions, approved known-issues &amp; risk acceptance, escalation policy. · - Launch authority — go/no-go decision, continue/rollback decision, committed launch date, approved launch cohort. · - Incident comms approval — approved incident comms. · - Commercial commitments — commercial model decision, build-vs-buy decision, vendor partnership agreement. · - Executive review sign-off — steering checkpoint, architecture executive approval, approved business case, Define exit decision. · Why: These decisions commit the organization — capital, reputation, customer trust, regulatory posture — in ways that require an accountable human signer. AI informs the decision with sharper analysis, better-framed options, and continuous monitoring; it doesn&#x27;t make the decision. This is the premise of the HITL framework applied at its most cautious end.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/product-sponsor.md)

**工作**　- Align to portfolio strategy — co-author the strategic alignment statement with the Architect so the initiative ladders up to a corporate bet · - Secure initiative funding — commit budget and staffing air-cover, producing the approved budget &amp; investment commitment · - Run the Discover stage-gate review — issue the Discover exit decision with recorded rationale · - Pressure-test the business case and feasibility memo with the Product Owner — the evidence has to convince governance, not just the team · - Validate the stakeholder map and use your air-cover to unlock the executives the PO cannot reach

**角色表 A**　[L137 strategic alignment statement](PDLC-AWS-Discover#aws-l137)、[L138 approved budget &amp; investment commitment](PDLC-AWS-Discover#aws-l138)、[L139 Discover exit decision](PDLC-AWS-Discover#aws-l139)　｜　**R**　[L122 business case](PDLC-AWS-Discover#aws-l122)、[L123 stakeholder map](PDLC-AWS-Discover#aws-l123)、[L124 feasibility memo](PDLC-AWS-Discover#aws-l124)

**配合关系**　- Product Owner — you need a crisp business case, vision, and hypothesis; they need your strategic framing, funding, and stakeholder access · - Architect — you need a candid read on feasibility and cost; they need to know how much strategic cover they have for bold technical bets · - Project Manager — they coordinate leadership alignment and pre-kickoff logistics; you need a clean path to the stage-gate · - Business Analyst — their ROI model and market analysis feed your business case; you need to trust their numbers

**交给下一判断**　Your exit decision is the single gate between Discover and Define. Define cannot start until funding is committed, leadership is aligned, and the Discover artifacts hang together as a defensible bet. The quality bar is governance-ready: if a board member asked for the one-pager tomorrow, you could send it without flinching. You&#x27;re done when the PO can kick off Define with certainty about scope of ambition, not just permission to proceed.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/product-sponsor.md)

**工作**　- Ratify business case — convert the Discover draft into the approved business case · - Approve product charter — sign the signed product charter with the Product Owner · - Commercial / delivery model decision — make the call on pricing, packaging, and delivery with the Product Owner and Architect, producing the commercial model decision · - Co-author KPI definitions and MVP scope — make sure the definitions of success and of &quot;enough to ship&quot; are ambitious and honest · - Run the Define stage-gate review — issue the Define exit decision with the Architect

**角色表 A**　[L167 approved business case](PDLC-AWS-Define#aws-l167)、[L168 signed product charter](PDLC-AWS-Define#aws-l168)、[L169 commercial model decision](PDLC-AWS-Define#aws-l169)、[L200 Define exit decision](PDLC-AWS-Define#aws-l200)　｜　**R**　[L171 KPI definitions](PDLC-AWS-Define#aws-l171)、[L172 MVP scope statement](PDLC-AWS-Define#aws-l172)

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Product Owner — co-signs the charter and sets KPIs and MVP scope with you; your primary partner this phase · - Architect — partners on the commercial/delivery model and co-owns the exit decision; you need their read on enterprise fit · - Business Analyst — ratified business case rides on their numbers · - Project Manager — runs the workshops, charter draft, and schedule you sign off on

**交给下一判断**　Your ratified business case, signed charter, and commercial model decision are the inputs every Design artifact will reference. The quality bar is that when Design proposes architecture, the team can measure trade-offs against KPIs and scope that you&#x27;ve explicitly approved. You&#x27;re done when the exit decision is logged, Design can start without re-litigating scope, and every downstream commitment can be traced back to a number or decision you personally own.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/product-sponsor.md)

**工作**　- Approve build-vs-buy &amp; vendor decisions — produce the build-vs-buy decision with the Architect · - Design-to-business-case alignment review — co-own the validated business-value alignment with the PO and BA · - Architecture strategic review — issue the architecture executive approval with the Architect · - Budget &amp; scope reality check — produce the confirmed scope/budget or change request with the PO and PM · - Risk appetite ratification — produce the ratified risk decisions with Security &amp; Compliance · - Vendor / partner executive alignment — produce the vendor partnership agreement · - Steering committee review — chair the steering checkpoint

**角色表 A**　[L242 build-vs-buy decision](PDLC-AWS-Design#aws-l242)、[L243 validated business-value alignment](PDLC-AWS-Design#aws-l243)、[L244 architecture executive approval](PDLC-AWS-Design#aws-l244)、[L245 confirmed scope/budget or change request](PDLC-AWS-Design#aws-l245)、[L246 ratified risk decisions](PDLC-AWS-Design#aws-l246)、[L247 vendor partnership agreement](PDLC-AWS-Design#aws-l247)、[L248 steering checkpoint](PDLC-AWS-Design#aws-l248)　｜　**R**　未列

**配合关系**　- Architect — your primary partner this phase; they bring the technical options, you bring the strategic lens · - Product Owner — co-owns the business-value alignment review and the scope/budget reality check · - Security &amp; Compliance — co-owns the ratified risk decisions with you · - Project Manager — packages the steering material and coordinates vendor selection with you · - Business Analyst — co-owns the business-value alignment review with you and the PO

**交给下一判断**　Your Design-phase signatures are the foundation for Plan — approved resourcing, baselined schedule and budget, portfolio priority decisions, escalation policy, and initiative kickoff. The quality bar is that no major decision requires re-opening in Plan; vendor is chosen, scope is confirmed, risk is accepted, architecture is approved. You&#x27;re done when Plan can stand up the team, pipeline, and backlog against a design package you&#x27;ve personally ratified.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/product-sponsor.md)

**工作**　- Approve the staffing &amp; resourcing plan so the team exists on paper and in reality. · - Resolve cross-portfolio priority conflicts with the Architect so nothing critical is fighting for the same scarce capacity. · - Approve the delivery baseline (schedule &amp; budget) jointly with the Project Manager — this is what you will later measure Build against. · - Set risk appetite and escalation thresholds so the team knows what to handle locally and what must come up to you. · - Kick the initiative off internally and make sure the broader org knows it&#x27;s funded and moving. · - Approve the benefits realization plan so there is a clear definition of &quot;this worked.&quot;

**角色表 A**　[L318 approved resource commitment](PDLC-AWS-Plan#aws-l318)、[L320 portfolio priority decision](PDLC-AWS-Plan#aws-l320)、[L321 baselined schedule &amp; budget commitment](PDLC-AWS-Plan#aws-l321)、[L323 escalation policy](PDLC-AWS-Plan#aws-l323)、[L324 internal kickoff announcement](PDLC-AWS-Plan#aws-l324)、[L346 approved benefits plan](PDLC-AWS-Plan#aws-l346)　｜　**R**　[L338 risk register](PDLC-AWS-Plan#aws-l338)

**配合关系**　- Project Manager — baselines the schedule &amp; budget with you and surfaces risks for the register; you give them escalation thresholds and authority. · - Architect — brings portfolio-level technical conflicts and skills gaps; you arbitrate priorities and approve the fix. · - Product Owner — feeds you the sequenced backlog; you ensure value sequencing matches the business case. · - Business Analyst — authors the benefits plan you approve; you confirm benefits are measurable and owned.

**交给下一判断**　With staffing, baseline, risk appetite, and benefits plan approved, the team has air cover to start building. Your next job is holding scope discipline and re-validating the business case as reality emerges. You know Plan is done when the baseline is signed, the kickoff has landed, and the team is executing against a work-ready backlog.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/product-sponsor.md)

**工作**　- Run the executive checkpoint review so leadership has a current, honest read on progress. · - Unblock cross-org dependencies with the Project Manager — use your authority, not theirs. · - Hold scope discipline jointly with the Product Owner so every change gets an explicit yes/no. · - Re-validate the business case with the Business Analyst against emerging build reality — confirm, reset, or call it. · - Commit design partners / early customers with Sales &amp; Marketing so feedback starts flowing before Launch. · - Brief steering / board on progress so governance stays warm and supportive.

**角色表 A**　[L392 executive status update](PDLC-AWS-Build#aws-l392)、[L393 unblocked dependencies](PDLC-AWS-Build#aws-l393)、[L394 scope-change decisions](PDLC-AWS-Build#aws-l394)、[L395 business-case reconfirmation or reset](PDLC-AWS-Build#aws-l395)、[L396 committed design partners](PDLC-AWS-Build#aws-l396)、[L397 governance briefing](PDLC-AWS-Build#aws-l397)　｜　**R**　未列

**配合关系**　- Product Owner — co-owns scope-change decisions with you; they surface, you arbitrate. · - Project Manager — escalates unblocks, tracks dependencies, and produces your status pack. · - Business Analyst — tracks benefits assumptions and flags business-case drift. · - Sales &amp; Marketing — lines up design partners whose feedback you sanity-check the business case against.

**交给下一判断**　In Verify you move from &quot;is this still worth building?&quot; to &quot;is this safe to ship?&quot; — launch-readiness assessment, cohort approval, launch-window commitment, and risk-posture sign-off. You know Build is done when accepted increments meet the Definition of Done, the business case still stands (or has been formally reset), and the team can point at working, tested, instrumented software.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/product-sponsor.md)

**工作**　- Review launch-readiness metrics so you&#x27;re making decisions on evidence, not sentiment. · - Approve the beta / early-access cohort jointly with the Product Owner so launch scope matches risk posture. · - Approve the launch window / date jointly with the Release Manager so commitments are credible. · - Approve launch risk posture — what known issues and risks you&#x27;ll accept — jointly with PO and Security &amp; Compliance. · - Pre-brief analysts, press, and reference customers with Sales &amp; Marketing so launch-day lands warm.

**角色表 A**　[L472 launch-readiness assessment](PDLC-AWS-Verify#aws-l472)、[L473 approved launch cohort](PDLC-AWS-Verify#aws-l473)、[L474 committed launch date](PDLC-AWS-Verify#aws-l474)、[L475 approved known-issues &amp; risk acceptance](PDLC-AWS-Verify#aws-l475)、[L476 warmed market &amp; analyst briefings](PDLC-AWS-Verify#aws-l476)　｜　**R**　未列

**配合关系**　- Product Owner — co-owns cohort and risk-posture decisions; they bring value perspective, you bring portfolio risk. · - Release Manager — co-owns the launch-date commitment; you validate the readiness evidence that date stands on. · - Security &amp; Compliance — co-owns risk-posture with you; brings the compliance go/no-go. · - Sales &amp; Marketing — co-owns analyst briefings; you set the narrative altitude. · - Project Manager — produces the launch-readiness status pack you review.

**交给下一判断**　In Launch you own the board/investor narrative, live launch-day monitoring, continue/rollback authority, and celebration. You know Verify is done when readiness evidence is green (or known-issue acceptance is signed), the cohort and date are committed, and analysts are warmed. Any surprise on Launch day at this point is a Verify failure.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/product-sponsor.md)

**工作**　- Brief the board and investors on the launch so the narrative matches the business case you committed to. · - Deliver the internal all-hands launch communication that lines the company up behind the release. · - Monitor real-time launch metrics so the portfolio view stays tied to ground truth on launch day. · - Hold rollback decision authority with the Release Manager — you own the final continue-or-rollback call. · - Engage external analysts and press with Sales &amp; Marketing to shape third-party coverage. · - Recognize the team and capture wins so the organization learns what good looks like.

**角色表 A**　[L536 board/investor launch narrative](PDLC-AWS-Launch#aws-l536)、[L537 internal launch announcement](PDLC-AWS-Launch#aws-l537)、[L538 live launch-day status](PDLC-AWS-Launch#aws-l538)、[L539 continue/rollback decision](PDLC-AWS-Launch#aws-l539)、[L540 analyst/press coverage](PDLC-AWS-Launch#aws-l540)、[L541 recognized team &amp; captured wins](PDLC-AWS-Launch#aws-l541)　｜　**R**　[L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)、[L558 pricing &amp; packaging plan](PDLC-AWS-Launch#aws-l558)

**配合关系**　- Product Owner — bi-directional on go/no-go, launch narrative, and pricing posture. · - Release Manager — bi-directional on rollback authority and launch-day status. · - Sales &amp; Marketing — bi-directional on analyst/press engagement and external story. · - Project Manager — bi-directional on command-center status and executive updates.

**交给下一判断**　You exit Launch with the product live, an on-record narrative, and a team that knows it shipped. Carry the business-case expectations into Operate so the steady-state performance review you chair has a credible bar to measure against. Your posture shifts from launch-day authority to commercial accountability for revenue, margin, and SLO outcomes.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/product-sponsor.md)

**工作**　- Review operational KPIs and SLO performance so reliability stays tied to commercial expectation. · - Approve Sev-1 external comms — the voice the company speaks with when the product breaks publicly. · - Track revenue and ARR with Sales &amp; Marketing so the commercial engine stays on record. · - Review unit economics and margin with Business Analyst and Architect so the product is profitable, not just popular. · - Chair the business review meeting with Product Owner to convert operational signal into portfolio decisions.

**角色表 A**　[L604 operational performance review](PDLC-AWS-Operate#aws-l604)、[L605 approved incident comms](PDLC-AWS-Operate#aws-l605)、[L606 revenue report](PDLC-AWS-Operate#aws-l606)、[L607 margin &amp; CAC/LTV report](PDLC-AWS-Operate#aws-l607)、[L632 business review decisions](PDLC-AWS-Operate#aws-l632)　｜　**R**　未列

**配合关系**　- Product Owner — bi-directional on business review decisions and roadmap posture. · - Sales &amp; Marketing — bi-directional on revenue, pipeline, and retention. · - Business Analyst — bi-directional on margin, CAC/LTV, and benefits tracking. · - Architect — bi-directional on cost-to-serve and unit economics. · - Site Reliability Engineer — bi-directional on SLO performance and incident posture.

**交给下一判断**　You exit Operate with a hard-evidence read on performance vs. business case. Carry that into the Iterate portfolio investment decision — iterate, pivot, double-down, or sunset when warranted — and bring the reforecast discipline so the next cycle&#x27;s ask is grounded, not aspirational.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/product-sponsor.md)

**工作**　- Make the iterate / pivot / double-down (or sunset) call based on actual performance vs. business case. · - Chair the commercial performance review with Business Analyst and Architect so the decision is evidence-grounded. · - Drive the benefits realization review with Business Analyst. · - Approve the business-case reforecast so funding posture matches reality. · - Ratify the refreshed roadmap and any deprecation decisions with the Product Owner. · - Co-sponsor the post-launch retrospective with the Project Manager.

**角色表 A**　[L684 portfolio investment decision](PDLC-AWS-Iterate#aws-l684)、[L685 profitability assessment vs. business case](PDLC-AWS-Iterate#aws-l685)、[L686 benefits-realization report](PDLC-AWS-Iterate#aws-l686)、[L711 reforecast decision](PDLC-AWS-Iterate#aws-l711)　｜　**R**　[L687 updated roadmap](PDLC-AWS-Iterate#aws-l687)、[L703 deprecation plan](PDLC-AWS-Iterate#aws-l703)、[L708 retrospective report](PDLC-AWS-Iterate#aws-l708)

**配合关系**　- Product Owner — bi-directional on roadmap, deprecation, and next-cycle mandate. · - Business Analyst — bi-directional on profitability, benefits, and reforecast. · - Architect — bi-directional on commercial performance and modernization trade-offs. · - Project Manager — bi-directional on retrospective and project closure.

**交给下一判断**　You exit Iterate with a portfolio decision on record and a reforecast baseline. Carry that into the next Discover cycle as the executive mandate — &quot;keep investing, expand here, or graceful sunset&quot; — so opportunity framing and funding posture align from day one. Evidence-based portfolio discipline is how compound bets actually compound.
