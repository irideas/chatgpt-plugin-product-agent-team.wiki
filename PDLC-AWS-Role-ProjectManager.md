# Project Manager (Delivery) · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

整合依赖、资源与关键时限。跟踪风险并提出调整不改变外方的承诺或预算权。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s075) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/project-manager.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not approve the baselined schedule &amp; budget commitment, scope-change decisions, go/no-go decision, or escalation policy — Sponsor-owned. Does not accept increments or arbitrate product priority.

- Schedule slip or budget burn crosses the Sponsor-defined threshold. · - Cross-team dependency blocked and at risk of missing a named milestone. · - Risk promoted to Red, or realized issue with customer or regulatory impact. · - Scope change that requires a formal change control package. · - Vendor deliverable fails acceptance or triggers a contract issue.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/project-manager.md)

**工作**　- Project initiation / pre-kickoff coordination — publish the initial project brief so everyone enters Discover with shared context · - Sponsor/PO alignment facilitation — run the sessions that produce an aligned leadership team before the stage-gate · - Help schedule expert contributions — BA research, Architect feasibility, Security flags — so nothing stalls the stage-gate · - Track the artifacts landing in the Discover pack and flag gaps before the Sponsor&#x27;s review

**角色表 A**　[L135 initial project brief](PDLC-AWS-Discover#aws-l135)、[L136 aligned leadership team](PDLC-AWS-Discover#aws-l136)　｜　**R**　未列

**配合关系**　- Product Sponsor — you keep their gate meeting set up with a clean pack; they give you the escalation path · - Product Owner — you help them drive the artifact pack to completion; they give you decisions on ambition and timeline · - Architect — you schedule their feasibility slots around the stage-gate · - Business Analyst — you sync with them on research timelines so the ROI model is ready when the business case needs it

**交给下一判断**　Discover closes with a go/no-go; Define opens with a charter, schedule, and workshop cadence you will drive. The quality bar is that no one arrives at Define wondering who&#x27;s in, what the scope of ambition is, or when the next decision is due. You&#x27;re done when the Sponsor&#x27;s stage-gate runs on time with a complete pack, and leadership leaves the meeting aligned instead of with homework.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/project-manager.md)

**工作**　- Identify affected internal audiences — publish the affected-audiences list · - Charter development facilitation — produce the charter draft the Sponsor and PO sign · - Define-phase stakeholder workshops — run the sessions that produce stakeholder workshop outcomes · - Baseline schedule draft — put out the draft project schedule · - Co-own dependency mapping with the Architect and estimation timing with the Developer

**角色表 A**　[L194 affected-audiences list](PDLC-AWS-Define#aws-l194)、[L195 charter draft](PDLC-AWS-Define#aws-l195)、[L196 stakeholder workshop outcomes](PDLC-AWS-Define#aws-l196)、[L197 draft project schedule](PDLC-AWS-Define#aws-l197)　｜　**R**　[L185 dependency list](PDLC-AWS-Define#aws-l185)、[L191 effort estimates](PDLC-AWS-Define#aws-l191)

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Product Sponsor — you package the gate pack; they sign · - Product Owner — you drive the charter draft and schedule to completion with them · - Architect — co-owns dependency mapping with you · - Developer — co-owns estimation with you; their numbers flow into your schedule · - Business Analyst — drives the requirements workshops you&#x27;re facilitating

**交给下一判断**　Your Define outputs become the inputs to the Design-phase plan you&#x27;ll own there — design reviews, vendor selection coordination, design-phase schedule. The quality bar is that Design opens with a calendar, a dependency list, and a stakeholder map that everyone trusts. You&#x27;re done when the exit decision runs on time, the charter gets signed, and Design starts without scheduling friction.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/project-manager.md)

**工作**　- Design-phase schedule &amp; resource coordination — own the design-phase plan · - Vendor selection process coordination — manage the vendor selection process outputs · - Design review scheduling &amp; minutes — capture the decision log from design reviews · - Co-own the confirmed scope/budget or change request with the Sponsor and PO

**角色表 A**　[L274 design-phase plan](PDLC-AWS-Design#aws-l274)、[L275 vendor selection process outputs](PDLC-AWS-Design#aws-l275)、[L276 decision log from design reviews](PDLC-AWS-Design#aws-l276)　｜　**R**　[L245 confirmed scope/budget or change request](PDLC-AWS-Design#aws-l245)

**配合关系**　- Product Sponsor — you package steering material and run vendor selection for them · - Product Owner — co-owns the scope/budget reality check with you · - Architect — you schedule their reviews and coordinate vendor-technical evaluation · - UI/UX Designer — you coordinate their review cadence so the approved design package lands on time · - Security &amp; Compliance — you schedule their threat model, vendor risk, and approval reviews

**交给下一判断**　In Plan you become the operating heart — onboarded team, iteration plan, RAID log, governance calendar, communications cadence. Your Design-phase plan and decision log are the starting inventory. The quality bar is that every Design decision is captured, every review has minutes with owned actions, and no scope drift leaves the phase unlogged. You&#x27;re done when Plan can kick off with a calendar, RAID log, and clean handoff from vendor selection.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/project-manager.md)

**工作**　- Onboard and ramp the team so people know who they are, what they&#x27;re on, and how the team works. · - Plan iterations / milestones and assign work items so every day has a clear &quot;what are we doing.&quot; · - Track features/epics and resource schedule so progress and staffing are visible. · - Set up the RAID log, risk register, governance calendar, and comms cadence — the instrumentation of delivery. · - Execute the stakeholder communication cadence so the org hears progress on rhythm. · - Partner with the Sponsor on the delivery baseline so what you commit to is what you can deliver.

**角色表 A**　[L333 onboarded team](PDLC-AWS-Plan#aws-l333)、[L334 iteration plan](PDLC-AWS-Plan#aws-l334)、[L335 assigned workitems &amp; daily status](PDLC-AWS-Plan#aws-l335)、[L336 feature/epic status report](PDLC-AWS-Plan#aws-l336)、[L337 resource schedule](PDLC-AWS-Plan#aws-l337)、[L338 risk register](PDLC-AWS-Plan#aws-l338)、[L348 executed comms per cadence](PDLC-AWS-Plan#aws-l348)、[L349 RAID log](PDLC-AWS-Plan#aws-l349)、[L350 governance calendar](PDLC-AWS-Plan#aws-l350)　｜　**R**　[L321 baselined schedule &amp; budget commitment](PDLC-AWS-Plan#aws-l321)

**配合关系**　- Product Sponsor — co-owns baseline and risk register; you feed them schedule, budget, and top risks; they give you escalation thresholds. · - Product Owner — gives you the backlog your iteration plan pulls from. · - Architect — hands you the milestone plan that anchors your iteration sequencing. · - All role leads — you onboard, cadence, and track them.

**交给下一判断**　In Build your job shifts from setup to steady-state delivery management — weekly/biweekly status, scope-change impact coordination, RAID maintenance, budget burn tracking, cross-team sync, and vendor management. You know Plan is done when the first iteration is planned and running, RAID is live, the governance calendar is on every leader&#x27;s calendar, and the baseline is signed.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/project-manager.md)

**工作**　- Facilitate process improvement reviews so the team actually learns as it goes. · - Prepare the weekly/biweekly status report so Sponsor and PO have a current, honest read. · - Coordinate scope-change impact so decisions carry a complete package (cost, schedule, risk, dependencies). · - Maintain the RAID log continuously — new risks, assumptions, issues, dependencies as they emerge. · - Facilitate cross-team syncs so dependencies resolve before they become escalations. · - Track budget &amp; burn so the Sponsor isn&#x27;t surprised. · - Manage vendor &amp; contract deliverables so external dependencies don&#x27;t quietly slip. · - Co-own increment acceptance cadence with the Product Owner.

**角色表 A**　[L399 process improvement actions](PDLC-AWS-Build#aws-l399)、[L422 weekly/biweekly status report](PDLC-AWS-Build#aws-l422)、[L423 change control package](PDLC-AWS-Build#aws-l423)、[L424 updated RAID log](PDLC-AWS-Build#aws-l424)、[L425 cross-team sync notes](PDLC-AWS-Build#aws-l425)、[L426 budget burn report](PDLC-AWS-Build#aws-l426)、[L427 managed vendor deliverables](PDLC-AWS-Build#aws-l427)　｜　**R**　[L393 unblocked dependencies](PDLC-AWS-Build#aws-l393)、[L398 accepted increments](PDLC-AWS-Build#aws-l398)

**配合关系**　- Product Sponsor — receives your status, takes unblocks and scope-change packages you prepare. · - Product Owner — co-owns increment acceptance with you. · - Architect / SRE / Security &amp; Compliance / QA/Tester — feed your RAID and status with current-reality signals. · - Developer — you track work items and flag burndown / dependency risks early.

**交给下一判断**　In Verify you shift to verify-phase coordination, launch-readiness status reporting, and defect governance. You know Build is done when the RAID is cleared to baseline, budget burn is on plan (or deltas are documented), and you&#x27;ve got an honest status pack that says &quot;ready for Verify&quot; — or doesn&#x27;t.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/project-manager.md)

**工作**　- Coordinate Verify-phase execution across all testing streams so nothing blocks in silence. · - Produce the launch-readiness status pack so Sponsor and go/no-go signers have a single clear read. · - Run issue / defect governance — triage cadence, severity standards, owner assignment — so defects don&#x27;t pile up anonymously. · - Maintain the RAID log and governance cadence through Verify.

**角色表 A**　[L498 verify execution plan](PDLC-AWS-Verify#aws-l498)、[L499 launch-readiness status pack](PDLC-AWS-Verify#aws-l499)、[L500 defect status &amp; triage cadence](PDLC-AWS-Verify#aws-l500)　｜　**R**　未列

**配合关系**　- All testing stream owners (QA/Tester, SRE, Security &amp; Compliance, Architect, UI/UX, Tech Writer, BA) — you coordinate the cadence. · - Product Sponsor — consumes your status pack to make launch decisions. · - Product Owner — co-governs defect triage priority with you. · - Release Manager — aligns Verify execution with deployment rehearsals.

**交给下一判断**　In Launch you own the run-of-show, launch comms execution, and stage-gate (go/no-go) coordination. You know Verify is done when all streams are green or formally accepted, the status pack tells one coherent story, and defect governance has settled into the known-issues list the Sponsor has approved.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/project-manager.md)

**工作**　- Run the launch-day command center and own the run-of-show across all contributors. · - Execute the launch communications cadence internally and externally per plan. · - Package the go/no-go inputs so Product Owner, Release Manager, and Sponsor can decide on evidence. · - Track launch-day risks and escalate decisively when thresholds are crossed.

**角色表 A**　[L544 launch run-of-show](PDLC-AWS-Launch#aws-l544)、[L545 executed launch comms](PDLC-AWS-Launch#aws-l545)、[L546 go/no-go decision package](PDLC-AWS-Launch#aws-l546)　｜　**R**　未列

**配合关系**　- Product Owner — bi-directional on go/no-go inputs and command-center cadence. · - Release Manager — bi-directional on launch-day execution and war-room handoffs. · - Product Sponsor — bi-directional on executive updates through the launch window. · - Sales &amp; Marketing — bi-directional on external comms coordination.

**交给下一判断**　You exit Launch with a cleanly executed release and a run-of-show that teams can learn from. Hand the team into Operate&#x27;s steady-state handoff: convert hypercare energy into an operating cadence with predictable reviews, escalation paths, and ownership — closure discipline protects everything you just launched.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/project-manager.md)

**工作**　- Drive the hypercare-to-steady-state transition so operational ownership is explicit. · - Set up the operating cadence — regular reviews, escalation paths, decision forums. · - Keep dependencies visible and escalation thresholds honest through the steady state. · - Maintain the cross-functional coordination spine that keeps Operate predictable.

**角色表 A**　[L639 steady-state operating handoff](PDLC-AWS-Operate#aws-l639)、[L640 operating review meetings](PDLC-AWS-Operate#aws-l640)　｜　**R**　未列

**配合关系**　- Product Sponsor — bi-directional on operating cadence and executive reviews. · - Product Owner — bi-directional on business review coordination. · - Release Manager — bi-directional on handing release ownership to steady-state operations. · - Site Reliability Engineer — bi-directional on incident governance and operational health.

**交给下一判断**　You exit Operate with a steady operating rhythm and clean ownership boundaries. Carry that into Iterate&#x27;s lessons-learned facilitation, project closure, retrospective, and benefits-review coordination — closure discipline is how organizations actually learn, and Iterate is where that becomes institutional.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/project-manager.md)

**工作**　- Facilitate lessons-learned capture so the organization actually learns from this cycle. · - Close the project and archive artifacts so institutional memory is preserved. · - Coordinate benefits realization reviews on the scheduled cadence. · - Run the post-launch retrospective with the Product Sponsor. · - Hand team and capability learnings into the next cycle&#x27;s resourcing and planning.

**角色表 A**　[L692 lessons-learned repository](PDLC-AWS-Iterate#aws-l692)、[L693 closed project &amp; archive](PDLC-AWS-Iterate#aws-l693)、[L694 scheduled benefits reviews](PDLC-AWS-Iterate#aws-l694)、[L708 retrospective report](PDLC-AWS-Iterate#aws-l708)　｜　**R**　未列

**配合关系**　- Product Sponsor — bi-directional on retrospective and closure posture. · - Product Owner — bi-directional on lessons that feed the updated roadmap. · - Architect — bi-directional on technical lessons and modernization planning. · - All role leads — bi-directional on role-specific lessons-learned contributions.

**交给下一判断**　You exit Iterate with an archived cycle and captured lessons. Carry that into the next Discover cycle&#x27;s initial project brief and sponsor/PO alignment facilitation — predictable delivery is how each cycle gets easier, and closure discipline is how each team starts the next cycle with a sharper plan than the last.
