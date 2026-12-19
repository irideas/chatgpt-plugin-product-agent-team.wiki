# Site Reliability Engineer (SRE) · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

把服务目标落到观测、容量、值守及恢复条件。共同签认准备不证明运行方已经接手。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s077) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/site-reliability-engineer.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not sign off on the PRR sign-off automatically — AI prepares, human signs. Does not approve the go/no-go decision or continue/rollback decision. Does not take action on production systems during a live incident without human authorization beyond pre-approved runbook steps.

- SLO breach or error-budget burn exceeds policy threshold. · - Sev-2 or higher incident, or suspected data loss/corruption. · - Production DB migration, schema change, or destructive data operation proposed. · - Capacity headroom drops below threshold or cost anomaly exceeds policy. · - Chaos/DR test exposes unmitigated single-point-of-failure.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/site-reliability-engineer.md)

**工作**　- Track what&#x27;s being funded — skim the opportunity brief, vision statement, and feasibility memo as they form · - Be reachable for the Architect — your operational view of similar systems may sharpen the ROI technical inputs around run cost, observability, and scale · - Note reliability concerns early — flag anything in the business case that will cost materially more to operate than it looks on paper

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Architect — your primary touchpoint; their cost inputs benefit from your operational perspective on similar systems · - Product Sponsor — you&#x27;ll meet them properly in later phases; for now just be aware of their portfolio-level reliability commitments

**交给下一判断**　Nothing you produce is a hard handoff into Define, but the run-cost assumptions baked into the business case become your NFR problem later. The quality bar is that you&#x27;ve caught obviously under-costed operational assumptions before they&#x27;re approved. You&#x27;re done when the Architect has the reliability input they need and you know roughly what you&#x27;ll inherit if this initiative moves forward.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/site-reliability-engineer.md)

**工作**　- Input on the NFR document — bring operational reality to availability, latency, throughput, and cost targets · - Contribute to the technical feasibility findings — flag anything that&#x27;s reliability- or on-call-hostile · - Begin scoping the environments, pipeline, and SLOs you&#x27;ll build in Plan

**角色表 A**　未列　｜　**R**　未列

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Architect — your primary touchpoint; their NFR document becomes your SLO target · - Security &amp; Compliance — their control requirements may drive your observability and pipeline design later

**交给下一判断**　In Design you&#x27;ll co-own the security/compliance approval with Architect and Security, so your posture here sets you up to weigh in credibly on architecture fit for operations. The quality bar is that the NFRs leaving Define are ones you can plausibly deliver SLOs against without heroic effort. You&#x27;re done when you believe the NFRs are honest and you have a clear picture of what Plan-phase work will be needed.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/site-reliability-engineer.md)

**工作**　- Co-own the security/compliance approval with the Architect and Security &amp; Compliance — your signature says the design is operable within the security posture · - Pressure-test the architecture document and integration map for observability, capacity, and failure-domain clarity · - Input into the technical options assessment on run-cost and operability trade-offs · - Start sketching environments, pipeline shape, and SLO targets for Plan

**角色表 A**　未列　｜　**R**　[L257 security/compliance approval](PDLC-AWS-Design#aws-l257)

**配合关系**　- Architect — your primary partner; their architecture has to be operable · - Security &amp; Compliance — co-signers on the security/compliance approval with you · - Release Manager — the release shape implied by this design will land on you both in Plan

**交给下一判断**　Plan is your heavy phase — you&#x27;ll own provisioned environments, CI/CD, SLOs, deployment runbook, and the changelog review process. Everything you sign off here in Design is what you&#x27;ll operate against. The quality bar is that you can commit to SLOs against the approved architecture without asking for re-design. You&#x27;re done when the security/compliance approval is signed with confidence and you have a clear shape for Plan.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/site-reliability-engineer.md)

**工作**　- Provision infrastructure and environments so dev, test, staging, and prod (or equivalent) exist and are isolated. · - Stand up the CI/CD pipeline with Developers so build, test, scan, and deploy run on every commit. · - Define SLAs/SLOs jointly with the Product Owner so reliability is a product promise, not just an ops target. · - Set up the change-review process so every change hitting shared environments is reviewed before it lands. · - Contribute to the deployment runbook with the Release Manager so rollout and rollback are planned, not improvised.

**角色表 A**　[L330 provisioned environments](PDLC-AWS-Plan#aws-l330)、[L331 working CI/CD pipeline](PDLC-AWS-Plan#aws-l331)、[L332 service-level objectives](PDLC-AWS-Plan#aws-l332)、[L351 changelog review process](PDLC-AWS-Plan#aws-l351)　｜　**R**　[L344 deployment runbook](PDLC-AWS-Plan#aws-l344)

**配合关系**　- Developer — co-owns the CI/CD pipeline; they need it to go fast and fail loud. · - Product Owner — co-owns SLOs; they bring user expectation, you bring operational reality and cost. · - Release Manager — owns the deployment runbook you contribute to; you agree on progressive rollout mechanics. · - Security &amp; Compliance — hands you pipeline security controls to wire in. · - Architect — provides telemetry plan and milestone sequence you operationalize.

**交给下一判断**　In Build you become the guardian of the change stream — reviewing every incoming change against the changelog review process. You know Plan is done when engineers can open a PR and see it land in staging through the pipeline, SLOs are signed, and the change-review process is running with at least one dry-run change. In Verify you&#x27;ll own chaos/resilience testing and PRR.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/site-reliability-engineer.md)

**工作**　- Review incoming changes against the changelog review process you set up in Plan. · - Keep the CI/CD pipeline healthy — fix flakes, tighten feedback loops, expand observability. · - Partner with Developers when telemetry implementation surfaces infra gaps. · - Prepare for Verify — chaos/resilience testing, PRR, KPI telemetry verification are coming.

**角色表 A**　[L428 reviewed change log](PDLC-AWS-Build#aws-l428)　｜　**R**　未列

**配合关系**　- Developer — you keep the pipeline healthy so they can ship; they flag infra gaps from telemetry work. · - Security &amp; Compliance — their pipeline controls fire through your pipeline; you coordinate on false positives and tool health. · - Release Manager — keeps the runbook current against changes you&#x27;re seeing land. · - Architect — you surface observability / capacity signals that might affect their status view.

**交给下一判断**　In Verify you shift to producer mode — chaos/resilience testing, operational readiness review, KPI telemetry verification. You know Build is done when the change log is clean, the pipeline is green and fast, and you&#x27;re confident the environments can take the Verify-phase load you&#x27;re about to apply.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/site-reliability-engineer.md)

**工作**　- Run chaos / resilience testing jointly with QA/Tester so failure modes are known, not discovered in prod. · - Lead the Production Readiness Review with Release Manager and Architect so the operational picture is honest. · - Verify KPI telemetry emission with Developers so dashboards are wired before Launch, not after. · - Contribute to performance / load testing so capacity and cost assumptions are validated. · - Contribute to the data migration dress rehearsal so migration runbooks are proven, not theoretical.

**角色表 A**　[L479 resilience test results](PDLC-AWS-Verify#aws-l479)、[L481 PRR sign-off](PDLC-AWS-Verify#aws-l481)、[L495 verified KPI telemetry](PDLC-AWS-Verify#aws-l495)　｜　**R**　[L480 migration runbook validation](PDLC-AWS-Verify#aws-l480)、[L485 performance test report](PDLC-AWS-Verify#aws-l485)

**配合关系**　- QA/Tester — co-owns resilience testing and pairs on performance testing. · - Release Manager — co-owns PRR; together you certify the system is operable. · - Architect — co-owns PRR; interprets architectural implications of your findings. · - Developer — verifies KPI telemetry with you; fixes observability gaps.

**交给下一判断**　In Launch you co-own the stabilized launch window / hypercare with Release Manager, and wire KPI events into dashboards with Developer. You know Verify is done when PRR is signed, KPI telemetry is flowing, chaos results are acceptable, and you&#x27;re confident on-call can carry this service from day one.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/site-reliability-engineer.md)

**工作**　- Wire KPI events into the launch dashboard with Developer so every signal is live and accurate from go-live. · - Co-own the hypercare war room with the Release Manager to stabilize the launch window. · - Watch SLI/SLO burn and capacity headroom through the launch window. · - Keep on-call rotations loaded and escalation paths hot for Sev-1/Sev-2 events.

**角色表 A**　[L563 connected KPI data pipeline](PDLC-AWS-Launch#aws-l563)　｜　**R**　[L553 stabilized launch window](PDLC-AWS-Launch#aws-l553)

**配合关系**　- Release Manager — bi-directional on hypercare, war-room posture, and rollback triggers. · - Developer — bi-directional on telemetry wiring and rapid fixes. · - Architect — bi-directional on architectural launch signals and capacity calls. · - Security &amp; Compliance — bi-directional on any security telemetry anomalies.

**交给下一判断**　You exit Launch with a stabilized service and live signal flowing. Carry that into Operate&#x27;s monitoring dashboards, incident investigation cadence, DR testing, and cost/capacity monitoring — reliability is a continuous discipline, and Operate is where SLOs earn their keep against real demand.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/site-reliability-engineer.md)

**工作**　- Run application monitoring — dashboards, alerts, SLI/SLO burn. · - Investigate production errors and lead incident response / on-call rotations. · - Drive root cause analysis with Developer and Architect on significant incidents. · - Run backup and disaster-recovery testing so DR claims are real, not theoretical. · - Monitor cost and capacity with Architect so the service stays efficient at scale. · - Triage and log production issues into the developer backlog. · - Partner with Security on SIEM operations and patching.

**角色表 A**　[L608 monitoring dashboards &amp; alerts](PDLC-AWS-Operate#aws-l608)、[L609 incident investigation report](PDLC-AWS-Operate#aws-l609)、[L610 root cause analysis report](PDLC-AWS-Operate#aws-l610)、[L611 incident postmortem](PDLC-AWS-Operate#aws-l611)、[L612 DR test results](PDLC-AWS-Operate#aws-l612)、[L613 cost &amp; capacity report](PDLC-AWS-Operate#aws-l613)、[L614 prioritized prod issue log](PDLC-AWS-Operate#aws-l614)　｜　**R**　[L616 patched dependencies](PDLC-AWS-Operate#aws-l616)、[L617 security monitoring alerts](PDLC-AWS-Operate#aws-l617)

**配合关系**　- Developer — bi-directional on incidents, RCA, and production fixes. · - Architect — bi-directional on capacity, cost, and architectural root-cause. · - Security &amp; Compliance — bi-directional on SIEM, patching, and security incidents. · - Product Sponsor — bi-directional on SLO performance and Sev-1 comms posture. · - Release Manager — bi-directional on release-related reliability and rollback readiness.

**交给下一判断**　You exit Operate with real reliability, capacity, and cost evidence. Feed that into Iterate&#x27;s architecture roadmap refresh, tech-debt grooming, and post-launch retrospective — the patterns you saw in production are the highest-leverage input to the next cycle&#x27;s reliability investment.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/site-reliability-engineer.md)

**工作**　- Synthesize Operate-phase reliability, capacity, and cost evidence into next-cycle recommendations. · - Feed SLO performance, error-budget patterns, and incident learnings into the retrospective. · - Contribute to architecture roadmap refresh and modernization planning with Architect. · - Contribute to tech-debt prioritization where reliability debt is material. · - Identify the reliability and observability investments the next cycle needs.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Architect — bi-directional on architecture roadmap, capacity, and modernization. · - Developer — bi-directional on reliability-debt prioritization. · - Project Manager — bi-directional on retrospective and lessons-learned around incidents. · - Product Sponsor — bi-directional when reliability economics affect the portfolio decision.

**交给下一判断**　You exit Iterate with a cycle&#x27;s worth of reliability-economics evidence. Carry that into the next Discover cycle&#x27;s feasibility memo and ROI technical inputs — real operating signal beats estimates every time, and your job is to make sure the next bet is scoped with that evidence, not against it.
