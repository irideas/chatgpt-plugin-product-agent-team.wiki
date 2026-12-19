# Release Manager · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

让变更可按受控范围投入并可恢复。参与准备评审不自动取得扩大批次或回退的执行权。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s076) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/release-manager.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not make the go/no-go decision (Sponsor/PO) or the continue/rollback decision (human authority) — assembles the go/no-go decision package and flags signals during the launch window. Does not execute rollback without human authorization for customer-impacting releases. Does not sign the PRR sign-off (SRE-owned).

- Pre-deploy validation (smoke, canary, health check) fails or degrades past threshold. · - Rollback procedure untested, incomplete, or invalidated by the current change set. · - Change classified above &quot;standard&quot; risk class or exceeds the auto-approve policy. · - External dependency outage or vendor window conflict detected ahead of the committed date. · - Launch-window signals breach error budget or customer-impact threshold.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/release-manager.md)

**工作**　- Stay aware of the opportunity — skim the opportunity brief and vision statement if they&#x27;re in your release train&#x27;s scope · - Note release-shaping signals — commercial model hints in the business case, regulatory posture in the flags, integration complexity in the feasibility memo — anything that will change your deployment approach later

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Architect — your primary touchpoint later; for now, just track where they&#x27;re leaning on build-vs-buy and integration shape · - Product Sponsor — you&#x27;ll meet them properly in Verify and Launch; for now just know the initiative exists

**交给下一判断**　Nothing you produce is a hard handoff into Define; you become materially active in Plan when the deployment runbook and release cadence need to be set. The quality bar is awareness — no surprises later about what this initiative is, who it&#x27;s for, or how regulated it is. You&#x27;re done when you could describe the initiative in one sentence to your release-train peers.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/release-manager.md)

**工作**　- Watch the commercial model decision — note how it shapes cadence, channels, and environments · - Read the NFR document — availability and deployment-frequency targets are release-engineering decisions in disguise · - Stay aware of the signed product charter and applicable-regulations list — change-control posture comes from here

**角色表 A**　未列　｜　**R**　未列

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Architect — their NFRs and solution recommendation shape your release posture · - Product Sponsor — their commercial model decision may force a cadence or packaging shift · - Security &amp; Compliance — their control requirements may land release gates in your pipeline

**交给下一判断**　Nothing you produce is a hard handoff into Design; you become materially active in Plan with the deployment runbook and in Verify when staging and smoke tests start. The quality bar is awareness — the release shape being implicitly chosen in Define shouldn&#x27;t be a surprise to you in Plan. You&#x27;re done when you can describe the release shape this initiative will have without needing to re-read anything.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/release-manager.md)

**工作**　- Read the architecture document, integration map, and build-ready package — note release implications · - Track the vendor partnership agreement and build-vs-buy decision — vendor-delivered components change your release shape · - Stay aligned with SRE on the emerging environment and pipeline shape you&#x27;ll both operate

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Site Reliability Engineer — your primary counterpart heading into Plan; you co-own the deployment runbook there · - Architect — their architecture and integrations determine your release complexity · - Product Sponsor — their vendor decisions may add partners to your release cadence

**交给下一判断**　In Plan you co-own the deployment runbook with SRE — the release plan for this initiative. Every Design decision is a release problem you&#x27;ll inherit. The quality bar is that when Plan starts you can sketch the deployment, rollback, and release-cadence strategy for this architecture without reading for a week. You&#x27;re done when the approved design package is architecturally familiar to you and you have a rough shape of the Plan-phase deployment runbook.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/release-manager.md)

**工作**　- Co-author the deployment runbook with SRE — rollout sequence, health checks, rollback triggers, comms. · - Validate that the CI/CD pipeline supports the rollout pattern the runbook assumes (flags, canary, blue/green). · - Align with Security &amp; Compliance on what evidence the release needs to carry. · - Begin scoping release-notes tooling and BOM generation you&#x27;ll need in Launch.

**角色表 A**　[L344 deployment runbook](PDLC-AWS-Plan#aws-l344)　｜　**R**　未列

**配合关系**　- Site Reliability Engineer — co-owns the runbook; they bring pipeline and environment mechanics, you bring release governance. · - Security &amp; Compliance — tells you what evidence must accompany any release. · - Architect — confirms rollout pattern matches architectural assumptions (e.g., backward compat, migrations).

**交给下一判断**　Build is another light phase for you — you observe and keep the runbook current as the system takes shape. Your real work lands in Verify (staging deploy, smoke tests, pipeline stabilization) and Launch (release execution, hypercare). You know Plan is done when the deployment runbook is drafted, reviewed with SRE and Security, and wired to the pipeline.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/release-manager.md)

**工作**　- Keep the deployment runbook current as services, migrations, and dependencies evolve. · - Observe CI/CD health with SRE so release mechanics you rely on are robust. · - Draft release notes scaffolding and BOM generation so Launch isn&#x27;t scrambling. · - Coordinate with Security &amp; Compliance on evidence requirements for each release stage.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Site Reliability Engineer — keeps you informed of pipeline and environment changes that affect the runbook. · - Security &amp; Compliance — confirms evidence requirements are being met. · - Architect — flags architectural shifts (e.g., new migration strategy) that change rollout assumptions. · - Developer — surfaces data migration needs that need runbook integration.

**交给下一判断**　Verify is where your runbook gets rehearsed — staging deployment &amp; smoke tests, pipeline stabilization, PRR co-sign-off. You know Build is done when the runbook is current, release-notes tooling works, and you&#x27;re confident a staging deploy will reveal mechanics issues, not expose missing plans.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/release-manager.md)

**工作**　- Execute staging deployment with smoke tests jointly with QA/Tester to prove the release path. · - Troubleshoot build &amp; deploy activities so pipeline issues are cleared before Launch, not during. · - Co-own Production Readiness Review sign-off with SRE and Architect. · - Co-own the launch-date commitment with the Sponsor based on Verify evidence.

**角色表 A**　[L488 validated staging environment](PDLC-AWS-Verify#aws-l488)、[L489 stable build/deploy pipeline](PDLC-AWS-Verify#aws-l489)　｜　**R**　[L474 committed launch date](PDLC-AWS-Verify#aws-l474)、[L481 PRR sign-off](PDLC-AWS-Verify#aws-l481)

**配合关系**　- QA/Tester — co-owns staging smoke tests; primary counterpart for rehearsal. · - Site Reliability Engineer — co-owns PRR; shared runbook ownership. · - Architect — co-owns PRR; validates rollout pattern. · - Product Sponsor — co-owns launch-date commitment. · - Project Manager — gives you the launch-readiness status pack to plug into the commitment.

**交给下一判断**　In Launch you own release notes, deploy/release execution, and hypercare co-ownership. You know Verify is done when staging deploys are repeatable, the pipeline is stable, PRR is signed, and the launch date is committed with confidence.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/release-manager.md)

**工作**　- Write release notes that serve customers, support, sales, and auditors as the single source of truth for what shipped. · - Execute the deploy/release into production per the runbook. · - Run the post-deploy smoke tests with QA to validate release health. · - Co-own the launch war room and hypercare with the Site Reliability Engineer through stabilization. · - Participate in the go/no-go call and the continue/rollback authority call.

**角色表 A**　[L550 release notes](PDLC-AWS-Launch#aws-l550)、[L551 released product in production](PDLC-AWS-Launch#aws-l551)、[L553 stabilized launch window](PDLC-AWS-Launch#aws-l553)　｜　**R**　[L539 continue/rollback decision](PDLC-AWS-Launch#aws-l539)、[L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)、[L552 production validation](PDLC-AWS-Launch#aws-l552)

**配合关系**　- Product Owner — bi-directional on go/no-go and release sequencing. · - Product Sponsor — bi-directional on rollback authority and launch-day posture. · - Site Reliability Engineer — bi-directional on hypercare, observability, and stabilization. · - QA/Tester — bi-directional on production validation and smoke tests. · - Project Manager — bi-directional on command-center coordination and comms cadence.

**交给下一判断**　You exit Launch with a stabilized release, clean notes on record, and rollback capability preserved. Hand operational ownership to SRE and Support for steady-state — your focus shifts to the next release&#x27;s cadence, readiness, and rollback posture, carrying forward what this launch taught you about release integrity.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/release-manager.md)

**工作**　- Maintain release cadence for bug-fix, security patch, and minor releases. · - Track change-failure rate and mean-time-to-restore so release integrity stays measurable. · - Keep rollback, canary, and progressive-rollout capability operationally warm. · - Integrate operational learnings into runbooks and the deployment playbook. · - Coordinate with Project Manager on the operating cadence for release reviews.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Site Reliability Engineer — bi-directional on release-related reliability and rollback. · - Developer — bi-directional on release candidate quality and deploy cadence. · - QA/Tester — bi-directional on release verification. · - Security &amp; Compliance — bi-directional on security-patch release coordination. · - Project Manager — bi-directional on operating cadence for releases.

**交给下一判断**　You exit Operate with a tuned release cadence and real change-failure evidence. Carry that into Iterate&#x27;s retrospective and lessons-learned work — the Operate-phase release data is the highest-signal input you have for improving release integrity on the next cycle.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/release-manager.md)

**工作**　- Synthesize Operate-phase release data into next-cycle release-integrity recommendations. · - Contribute change-failure and MTTR patterns to the post-launch retrospective. · - Keep the release playbook and rollback discipline updated with cycle learnings. · - Identify the release-engineering investments the next cycle needs.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Project Manager — bi-directional on the retrospective and lessons-learned capture. · - Site Reliability Engineer — bi-directional on release-reliability lessons. · - Developer — bi-directional on release-quality lessons. · - QA/Tester — bi-directional on release-verification lessons.

**交给下一判断**　You exit Iterate with real release-integrity evidence. Carry that into the next Discover cycle&#x27;s feasibility memo and initial project brief — next-cycle release planning gets sharper every time you hand forward what this cycle taught you about deployability, rollback, and cadence.
