# Operate（运行）· 哪些责任真的有人承担，证据从哪里来？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md)　·　[回到本书的判断](PDLC-07-Operations#pdlc-s229a)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

从服务义务找受影响范围，从真实首行动查接手，用使用者所得而非工单终态判断恢复，留下存量责任。

**近邻反证**　接手者拿到看板却没有业务原件，不能认定已能独立处置。

**可对读的原项**　[L608 monitoring dashboards &amp; alerts](PDLC-AWS-Operate#aws-l608) → [L627 customer resolution](PDLC-AWS-Operate#aws-l627) → [L629 escalated issue ticket](PDLC-AWS-Operate#aws-l629) → [L639 steady-state operating handoff](PDLC-AWS-Operate#aws-l639) → [L632 business review decisions](PDLC-AWS-Operate#aws-l632)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　常态移交在 Operate，PM 主责；上线稳定和运行节奏可查是前件。SRE 证明技术运行，Customer Support 查实际人和个案进展，Security & Compliance 核控制及通知责任，Sponsor 依据真实经营复查选择。柜机恢复服务，积压的取件授权却已过期，可报服务恢复、不可报每个人得到补救。告警仍发到上一班，不凭监测绿灯判定有人接任。

**原阶段意图**　Operate runs the product as a commercial service. Reliability, security, compliance, and unit economics run alongside customer onboarding, renewals, and expansion. This is where the business case actually gets earned — the service has to stay up, customers have to adopt, and the P&amp;L has to work. · Operations is owned day-to-day by the SRE (monitoring, incident investigation, RCA, on-call, DR testing, cost &amp; capacity, production issue triage), Customer Support (onboarding/activation, health scoring, QBRs, triage, troubleshooting, known issues, user escalations, ticket tagging, renewals), and Security &amp; Compliance (audit evidence, security patching, SIEM operations, security incident response, periodic audits, access reviews). The Architect monitors architectural health, reviews capacity/scale, and evolves architecture from production learnings. Sales &amp; Marketing runs win/loss analysis and manages renewals with CS. The Technical Writer curates customer documentation. The Product Owner leads business reviews with the Sponsor. The Product Sponsor reviews operational KPIs &amp; SLO performance, approves Sev-1 external comms, tracks revenue/ARR, and reviews unit economics and margin. The Business Analyst runs the business-metric reporting cadence, tracks value realization, and analyzes support data. The Developer participates in RCA and security patching. The Project Manager transitions from project mode to steady-state and coordinates the operating cadence. · Operate is the longest phase — it runs until Iterate decides what&#x27;s next. Healthy Operate = SLOs met, compliance current, customers retained/expanding, and unit economics on plan.

[L627 customer resolution](PDLC-AWS-Operate#aws-l627)　个案所要求的确认若缺，保留缺项。本人反馈缺失不能推翻已有权威交付证据，也不能据此断定满意。

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-8-operate) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-8-operate) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-8-operate) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-8-operate) · [Architect](PDLC-AWS-Role-Architect#aws-8-operate) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-8-operate) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-8-operate) · [Developer](PDLC-AWS-Role-Developer#aws-8-operate) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-8-operate) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-8-operate) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-8-operate) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-8-operate) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-8-operate)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§182](PDLC-06-Quality-and-Reliability#pdlc-s182)　从最迟可恢复点倒查能否及时接管。计划、演练与现场恢复针对不同证据，撤回实现不消除既有影响。 [L604 operational performance review](PDLC-AWS-Operate#aws-l604)、[L608 monitoring dashboards &amp; alerts](PDLC-AWS-Operate#aws-l608)、[L609 incident investigation report](PDLC-AWS-Operate#aws-l609)、[L610 root cause analysis report](PDLC-AWS-Operate#aws-l610)、[L611 incident postmortem](PDLC-AWS-Operate#aws-l611)、[L612 DR test results](PDLC-AWS-Operate#aws-l612)、[L613 cost &amp; capacity report](PDLC-AWS-Operate#aws-l613)、[L614 prioritized prod issue log](PDLC-AWS-Operate#aws-l614)

- [§229a](PDLC-07-Operations#pdlc-s229a)　接收者须拿到对象、权限和工作条件。由接手后的正确行动核接续，不能只数回执。 [L605 approved incident comms](PDLC-AWS-Operate#aws-l605)、[L639 steady-state operating handoff](PDLC-AWS-Operate#aws-l639)

- [§012](PDLC-01-Product#pdlc-s012)　比较投入时沿同一人群、时段与假设追到实际值。预算获准、收益预测和事后归因分别举证。 [L606 revenue report](PDLC-AWS-Operate#aws-l606)、[L607 margin &amp; CAC/LTV report](PDLC-AWS-Operate#aws-l607)、[L625 win-loss insights](PDLC-AWS-Operate#aws-l625)

- [§185](PDLC-06-Protection#pdlc-s185)　**资料使用。** 从资料流向确定义务、例外决定者及有效期。审查结论只随受审用途走，数据变更要查新增暴露。 **控制核验。** 将保护条件映射到实际覆盖的对象与配置。发现问题、处置、复验和剩余风险的接受分别有据。 [L615 audit evidence](PDLC-AWS-Operate#aws-l615)、[L616 patched dependencies](PDLC-AWS-Operate#aws-l616)、[L617 security monitoring alerts](PDLC-AWS-Operate#aws-l617)、[L618 security incident postmortems](PDLC-AWS-Operate#aws-l618)、[L619 audit report / attestation](PDLC-AWS-Operate#aws-l619)、[L620 access review results](PDLC-AWS-Operate#aws-l620)

- [§088](PDLC-03-Discovery-and-Definition#pdlc-s088)　接触、可达、采用和续用分开观察。对外承诺还要核具体合同权和交付责任。 [L621 activated customers](PDLC-AWS-Operate#aws-l621)、[L622 health scores &amp; at-risk list](PDLC-AWS-Operate#aws-l622)、[L623 renewal &amp; expansion pipeline](PDLC-AWS-Operate#aws-l623)、[L624 renewal &amp; expansion bookings](PDLC-AWS-Operate#aws-l624)

- [§068](PDLC-03-Roles#pdlc-s068)　指明适用版本与真正受影响者。说明可读、获得答复、拿到结果及本人反馈须分别举证。 [L626 triaged ticket queue](PDLC-AWS-Operate#aws-l626)、[L627 customer resolution](PDLC-AWS-Operate#aws-l627)、[L628 known-issues list](PDLC-AWS-Operate#aws-l628)、[L629 escalated issue ticket](PDLC-AWS-Operate#aws-l629)、[L630 customer-facing knowledge base](PDLC-AWS-Operate#aws-l630)、[L634 support/VoC trend analysis](PDLC-AWS-Operate#aws-l634)、[L635 tagged support-ticket dataset](PDLC-AWS-Operate#aws-l635)

- [§238](PDLC-07-Operations#pdlc-s238)　先认清观察单位、分母、缺失与反事实。采集通路可用不说明用户受益，结果变化也可能来自覆盖改变。 [L631 business performance report](PDLC-AWS-Operate#aws-l631)、[L633 ongoing benefits tracking](PDLC-AWS-Operate#aws-l633)

- [§235](PDLC-07-Operations#pdlc-s235)　反馈可能改变方案、原假设或继续投入的决定。哪一层要重开，取决于反证针对哪一项。 [L632 business review decisions](PDLC-AWS-Operate#aws-l632)

- [§158](PDLC-06-Architecture-and-Data#pdlc-s158)　设计假设要回到运行组合。接口相同仍可能语义变更，局部可行性不能推出受支持路径成立。 [L636 architectural health report](PDLC-AWS-Operate#aws-l636)、[L637 scale-readiness report](PDLC-AWS-Operate#aws-l637)、[L638 architecture updates](PDLC-AWS-Operate#aws-l638)

- [§055](PDLC-03-Phases#pdlc-s055)　核对基线、变化、剩余补救时间和实际承接。通报送达不表示阻碍已经解除。 [L640 operating review meetings](PDLC-AWS-Operate#aws-l640)

## Outcome · 需要成立的结果（3）

<a name="aws-l605"></a>

### L605 · Outcome · approved incident comms

本书的实践关联　[P21](PDLC-AWS-Practices#aws-p21) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L605) Approve Sev-1 external comms → [approved incident comms](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/outcomes/approved-incident-comms.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　[专业判断 §229a](PDLC-07-Operations#pdlc-s229a)

**用途与限制**　针对重大事故的外部说明由有权人针对内容、对象及时间批准；不能替事故调查与受影响人补救。

**对象**　For Sev-1 incidents, the Sponsor approves the external customer communication before it is sent.

**进入条件**　- Incident response underway · - Scope, cause, and mitigations known at time of comm

**原件完成判据**　Draft and approved comm versions are both recorded. · A delivery record confirms the comm reached customers within the stated SLA. · Regulatory or legal notifications triggered are listed with status. · Sponsor approval is captured before delivery.

**出口信号**　Customers receive accurate, approved communication within the stated SLA.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L81)　A delivery record confirms the comm reached customers within the stated SLA.

**Accelerated MVP**　required when a customer-impacting incident occurs; otherwise skip　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L604](PDLC-AWS-Operate#aws-l604)、[L606](PDLC-AWS-Operate#aws-l606)、[L607](PDLC-AWS-Operate#aws-l607)、[L608](PDLC-AWS-Operate#aws-l608)、[L609](PDLC-AWS-Operate#aws-l609)、[L610](PDLC-AWS-Operate#aws-l610)、[L611](PDLC-AWS-Operate#aws-l611)、[L612](PDLC-AWS-Operate#aws-l612)、[L613](PDLC-AWS-Operate#aws-l613)、[L614](PDLC-AWS-Operate#aws-l614)、[L615](PDLC-AWS-Operate#aws-l615)、[L616](PDLC-AWS-Operate#aws-l616)、[L617](PDLC-AWS-Operate#aws-l617)、[L618](PDLC-AWS-Operate#aws-l618)、[L619](PDLC-AWS-Operate#aws-l619)、[L620](PDLC-AWS-Operate#aws-l620)、[L621](PDLC-AWS-Operate#aws-l621)、[L622](PDLC-AWS-Operate#aws-l622)、[L623](PDLC-AWS-Operate#aws-l623)、[L624](PDLC-AWS-Operate#aws-l624)、[L625](PDLC-AWS-Operate#aws-l625)、[L626](PDLC-AWS-Operate#aws-l626)、[L627](PDLC-AWS-Operate#aws-l627)、[L628](PDLC-AWS-Operate#aws-l628)、[L629](PDLC-AWS-Operate#aws-l629)、[L630](PDLC-AWS-Operate#aws-l630)、[L631](PDLC-AWS-Operate#aws-l631)、[L633](PDLC-AWS-Operate#aws-l633)、[L634](PDLC-AWS-Operate#aws-l634)、[L635](PDLC-AWS-Operate#aws-l635)、[L636](PDLC-AWS-Operate#aws-l636)、[L637](PDLC-AWS-Operate#aws-l637)、[L638](PDLC-AWS-Operate#aws-l638)、[L640](PDLC-AWS-Operate#aws-l640)

<a name="aws-l632"></a>

### L632 · Outcome · business review decisions

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L632) Business review meeting → [business review decisions](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/outcomes/business-review-decisions.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　Stakeholders Product Owner

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-8-operate)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　[专业判断 §235](PDLC-07-Operations#pdlc-s235)

**用途与限制**　基于经营与实际使用证据确认继续投资、价格、扩展或纠偏；产出日报不等于做了此取舍。

**对象**　Decisions made in the recurring business review (Sponsor + PO + BA): on investment, pricing, expansion, or course-correction.

**进入条件**　- Business performance report current · - Operational performance review current

**原件完成判据**　Each decision has a named owner and a follow-up action. · Any resulting forecast or plan update is recorded alongside the decision. · Decisions are dated and attributable to a specific business review. · Decisions deferred or escalated are captured explicitly, not left implicit.

**出口信号**　The product evolves through deliberate decisions, not default inertia.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L82)　Each decision has a named owner and a follow-up action.

**Accelerated MVP**　optional when decisions happen in-squad　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L604](PDLC-AWS-Operate#aws-l604)、[L606](PDLC-AWS-Operate#aws-l606)、[L607](PDLC-AWS-Operate#aws-l607)、[L608](PDLC-AWS-Operate#aws-l608)、[L609](PDLC-AWS-Operate#aws-l609)、[L610](PDLC-AWS-Operate#aws-l610)、[L611](PDLC-AWS-Operate#aws-l611)、[L612](PDLC-AWS-Operate#aws-l612)、[L613](PDLC-AWS-Operate#aws-l613)、[L614](PDLC-AWS-Operate#aws-l614)、[L615](PDLC-AWS-Operate#aws-l615)、[L616](PDLC-AWS-Operate#aws-l616)、[L617](PDLC-AWS-Operate#aws-l617)、[L618](PDLC-AWS-Operate#aws-l618)、[L619](PDLC-AWS-Operate#aws-l619)、[L620](PDLC-AWS-Operate#aws-l620)、[L621](PDLC-AWS-Operate#aws-l621)、[L622](PDLC-AWS-Operate#aws-l622)、[L623](PDLC-AWS-Operate#aws-l623)、[L624](PDLC-AWS-Operate#aws-l624)、[L625](PDLC-AWS-Operate#aws-l625)、[L626](PDLC-AWS-Operate#aws-l626)、[L627](PDLC-AWS-Operate#aws-l627)、[L628](PDLC-AWS-Operate#aws-l628)、[L629](PDLC-AWS-Operate#aws-l629)、[L630](PDLC-AWS-Operate#aws-l630)、[L631](PDLC-AWS-Operate#aws-l631)、[L633](PDLC-AWS-Operate#aws-l633)、[L634](PDLC-AWS-Operate#aws-l634)、[L635](PDLC-AWS-Operate#aws-l635)、[L636](PDLC-AWS-Operate#aws-l636)、[L637](PDLC-AWS-Operate#aws-l637)、[L638](PDLC-AWS-Operate#aws-l638)、[L640](PDLC-AWS-Operate#aws-l640)

<a name="aws-l639"></a>

### L639 · Outcome · steady-state operating handoff

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P20](PDLC-AWS-Practices#aws-p20) · [P27](PDLC-AWS-Practices#aws-p27) · [P30](PDLC-AWS-Practices#aws-p30)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L639) Hypercare transition to steady-state → [steady-state operating handoff](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/outcomes/steady-state-operating-handoff.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-8-operate)　·　Stakeholders 

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-8-operate)　·　[专业判断 §229a](PDLC-07-Operations#pdlc-s229a)

**用途与限制**　常态运行方实际接到原件、权限、值守与未了事项，能正确开始；结项与移交可以不同步。

**对象**　The PM formally transitions the initiative from project-mode (with governance, RAID log, change control) to steady-state operations.

**进入条件**　- Launch stabilized · - Operating cadence running

**原件完成判据**　Steady-state owners are named for each operational area. · The operating cadence (meetings, reports, escalations) is documented and running. · Project-era artifacts (RAID log, change control, governance) are archived, not active. · The PM has a recorded sign-off closing the project.

**出口信号**　The PM can close the project and the product runs on operational rhythms.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L83)　Steady-state owners are named for each operational area.

**Accelerated MVP**　optional when the squad never stops operating the MVP　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L604](PDLC-AWS-Operate#aws-l604)、[L606](PDLC-AWS-Operate#aws-l606)、[L607](PDLC-AWS-Operate#aws-l607)、[L608](PDLC-AWS-Operate#aws-l608)、[L609](PDLC-AWS-Operate#aws-l609)、[L610](PDLC-AWS-Operate#aws-l610)、[L611](PDLC-AWS-Operate#aws-l611)、[L612](PDLC-AWS-Operate#aws-l612)、[L613](PDLC-AWS-Operate#aws-l613)、[L614](PDLC-AWS-Operate#aws-l614)、[L615](PDLC-AWS-Operate#aws-l615)、[L616](PDLC-AWS-Operate#aws-l616)、[L617](PDLC-AWS-Operate#aws-l617)、[L618](PDLC-AWS-Operate#aws-l618)、[L619](PDLC-AWS-Operate#aws-l619)、[L620](PDLC-AWS-Operate#aws-l620)、[L621](PDLC-AWS-Operate#aws-l621)、[L622](PDLC-AWS-Operate#aws-l622)、[L623](PDLC-AWS-Operate#aws-l623)、[L624](PDLC-AWS-Operate#aws-l624)、[L625](PDLC-AWS-Operate#aws-l625)、[L626](PDLC-AWS-Operate#aws-l626)、[L627](PDLC-AWS-Operate#aws-l627)、[L628](PDLC-AWS-Operate#aws-l628)、[L629](PDLC-AWS-Operate#aws-l629)、[L630](PDLC-AWS-Operate#aws-l630)、[L631](PDLC-AWS-Operate#aws-l631)、[L633](PDLC-AWS-Operate#aws-l633)、[L634](PDLC-AWS-Operate#aws-l634)、[L635](PDLC-AWS-Operate#aws-l635)、[L636](PDLC-AWS-Operate#aws-l636)、[L637](PDLC-AWS-Operate#aws-l637)、[L638](PDLC-AWS-Operate#aws-l638)、[L640](PDLC-AWS-Operate#aws-l640)

## Artifact · 可供检验的成果（34）

<a name="aws-l604"></a>

### L604 · Artifact · operational performance review

本书的实践关联　[P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L604) Review operational KPIs &amp; SLO performance → [operational performance review](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/operational-performance-review.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The Sponsor&#x27;s periodic review of how the product is actually performing in production — SLO attainment, error-budget burn, incident trends, cost trajectory, and reliability health — rolled up to a level that supports portfolio decisions.

**依赖**　- Monitoring dashboards &amp; alerts from SRE · - Incident postmortems and root cause analyses · - Cost &amp; capacity report · - Architectural health report · - Approved incident comms log (for customer-visible events)

**原件完成判据**　SLO attainment is reported by service with error-budget status. · Incident count, severity mix, and MTTR trend are shown. · Cost and capacity trajectory is compared to plan. · Top reliability risks include current remediation status. · Decisions required from the Sponsor are explicitly listed.

**谁据此判断**　- Sponsor and exec peers — resource and prioritization calls · - SRE and Architect — mandate for reliability or architecture work · - Product Owner — reconcile roadmap against reliability debt · - Finance — cost trajectory and commit planning

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L67)　SLO attainment is reported by service with error-budget status.

**Accelerated MVP**　optional when the MVP is reviewed inside the squad cadence　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l606"></a>

### L606 · Artifact · revenue report

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P25](PDLC-AWS-Practices#aws-p25)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L606) Revenue / ARR tracking → [revenue report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/revenue-report.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　Stakeholders Sales &amp; Marketing

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-8-operate)、[sales-marketing R](PDLC-AWS-Role-SalesMarketing#aws-8-operate)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　The recurring commercial view of the product — ARR/MRR, new/expansion/contraction/churn components, pipeline coverage, win rates, and billing vs. booked revenue reconciliation. The top-line the business case promised and the board tracks.

**依赖**　- Live sales processes CRM data · - Renewal &amp; expansion bookings from Customer Support · - Pricing &amp; packaging plan and actual realized discount · - Win/loss insights · - Finance and RevOps source systems

**原件完成判据**　ARR/MRR, bookings, and revenue are broken down by segment and plan. · Net retention is stated with both gross retention and expansion components. · Pipeline coverage is reported against target. · Billing-to-revenue reconciliation is documented. · Variance is measured vs. both the business case and the current plan.

**谁据此判断**　- Sponsor and CEO/CFO — portfolio and resource decisions · - Sales leadership — territory and comp conversations · - Business Analyst — feeds profitability assessment in Iterate · - Board — investor-level rollups

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L72)　Variance is measured vs. both the business case and the current plan.

**Accelerated MVP**　optional when the MVP isn&#x27;t monetized　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l607"></a>

### L607 · Artifact · margin &amp; CAC/LTV report

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L607) Unit-economics / margin review → [margin &amp; CAC/LTV report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/margin-cac-ltv-report.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　Stakeholders Business Analyst, Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-8-operate)、[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-8-operate)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-8-operate)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　Unit economics for the product — gross margin, cost of goods sold composition, customer acquisition cost, lifetime value, and payback period — measured and compared to the assumptions baked into the original business case.

**依赖**　- Revenue report and renewal &amp; expansion bookings · - Cost &amp; capacity report (infra COGS) · - Customer Support ticket cost and triaged ticket dataset · - Sales &amp; Marketing spend (CAC) · - Architectural health and scale-readiness inputs

**原件完成判据**　Gross margin is broken down by plan and segment. · COGS is decomposed across infra, support, licensing, and payment processing. · CAC is shown by channel with a trend; LTV and payback period are calculated. · Variance is measured against the original business-case assumptions. · Top margin-improvement levers each have a named owner.

**谁据此判断**　- Sponsor and CFO — profitability and investment posture · - Architect — targets architecture/cost work that moves the needle · - Business Analyst — inputs to profitability assessment in Iterate · - Product Owner — prioritizes features that improve margin

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L63)　Variance is measured against the original business-case assumptions.

**Accelerated MVP**　optional when the MVP isn&#x27;t monetized　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l608"></a>

### L608 · Artifact · monitoring dashboards &amp; alerts

本书的实践关联　[P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L608) Application monitoring → [monitoring dashboards &amp; alerts](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/monitoring-dashboards-alerts.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The dashboards and paging rules SRE maintains to observe production — SLI dashboards per service, error-budget burn views, saturation and cost views, and the alerts that actually wake someone up. Curated, not generated.

**依赖**　- Service-level objectives and NFRs · - Telemetry plan and instrumented code · - Incident history and postmortems (what should have paged sooner) · - Architecture document and integration map · - Cost &amp; capacity targets

**原件完成判据**　Every service has SLI dashboards covering latency, availability, saturation, and correctness. · Error-budget burn-rate views are present and tied to SLO targets. · Each alert rule has severity, routing, and a linked runbook. · Dependency and partner health panels cover the external services named in the architecture. · Quiet-hours, dedup, and escalation policies are documented.

**谁据此判断**　- On-call engineers — respond to alerts, investigate incidents · - Product Owner and Sponsor — input to operational performance review · - Architect — feeds architectural health and scale-readiness reports · - Support — triage customer reports against current system state

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L64)　Each alert rule has severity, routing, and a linked runbook.

**Accelerated MVP**　required — you don&#x27;t get to skip &quot;is it up&quot;　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l609"></a>

### L609 · Artifact · incident investigation report

本书的实践关联　[P21](PDLC-AWS-Practices#aws-p21)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L609) Investigate production errors → [incident investigation report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/incident-investigation-report.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The structured write-up of a single production incident — what happened, who was affected, how it was detected, what was tried, and how it was resolved. Created contemporaneously during or immediately after the incident.

**依赖**　- Monitoring dashboards &amp; alerts data during the incident · - Chat/ops transcripts and pager history · - Deployment and config-change history · - Tickets and customer reports flowing through Support · - Vendor/partner status updates

**原件完成判据**　Timeline entries carry UTC timestamps and the actor responsible. · Detection source is identified (alert, user report, monitoring). · Customer impact is measured: who, what, and for how long. · Every mitigation attempt and its effect is documented. · Final resolution state and any open follow-ups for the postmortem are recorded.

**谁据此判断**　- Root cause analysis and postmortem writers · - Security &amp; Compliance — if the incident touched controlled data · - Customer Support — to inform customer-facing comms · - Business Analyst — feeds incident-trend analysis

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L60)　Customer impact is measured: who, what, and for how long.

**Accelerated MVP**　required when incidents occur; otherwise skip　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l610"></a>

### L610 · Artifact · root cause analysis report

本书的实践关联　[P21](PDLC-AWS-Practices#aws-p21)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L610) Root cause analysis → [root cause analysis report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/root-cause-analysis-report.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　Stakeholders Developer, Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-8-operate)、[developer R](PDLC-AWS-Role-Developer#aws-8-operate)、[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The post-incident analysis that traces an outage back to its contributing causes (plural, usually) and identifies the systemic conditions that allowed it to happen. More than &quot;the bug was here&quot; — it is the &quot;why did our system let this bug reach customers?&quot;

**依赖**　- Incident investigation report(s) · - Change history (deploys, config, migrations) · - Prior postmortems for related causes · - Architecture document and threat model · - Telemetry deep-dives during the incident window

**原件完成判据**　Contributing causes are enumerated across technical, process, and organisational dimensions. · Latent conditions that enabled the incident are traced on a timeline. · Detection and mitigation delays are explained, not just described. · Action items have owners and deadlines. · Incident class and recurrence history are identified.

**谁据此判断**　- Architect — inputs to architecture updates and scale-readiness report · - Developer — concrete code and design action items · - Sponsor — operational performance review context · - Security &amp; Compliance — if controls failed or need strengthening

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L73)　Contributing causes are enumerated across technical, process, and organisational dimensions.

**Accelerated MVP**　required for Sev-1 postmortems; otherwise skip　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l611"></a>

### L611 · Artifact · incident postmortem

本书的实践关联　[P21](PDLC-AWS-Practices#aws-p21) · [P30](PDLC-AWS-Practices#aws-p30)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L611) Incident response / on-call → [incident postmortem](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/incident-postmortem.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The shareable, blameless narrative of an incident — what happened, impact, causes, response effectiveness, and follow-up actions — written for the broader engineering org to read and learn from. One per incident above severity threshold.

**依赖**　- Incident investigation report and RCA · - Customer communications sent during incident · - Any Sev-1 approved incident comms · - Postmortem review session notes · - Related past postmortems

**原件完成判据**　Summary is written for a wide engineering audience (blameless, shareable). · Customer impact and incident duration are stated. · Contributing causes and detection/response analysis are documented. · &quot;What went well&quot; is called out alongside what didn&#x27;t. · Action items carry owners, due dates, and status; the investigation report and RCA are linked.

**谁据此判断**　- Engineering org — learning and onboarding material · - Sponsor — input to operational performance review · - Security &amp; Compliance — evidence of incident handling discipline · - Customer Success — conversations with affected customers

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L61)　Action items carry owners, due dates, and status.

**Accelerated MVP**　required for incidents above the team&#x27;s bar; otherwise skip　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l612"></a>

### L612 · Artifact · DR test results

本书的实践关联　[P20](PDLC-AWS-Practices#aws-p20) · [P21](PDLC-AWS-Practices#aws-p21)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L612) Backup &amp; disaster-recovery testing → [DR test results](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/dr-test-results.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The evidence from periodic disaster-recovery and backup-restoration exercises — actual RTO/RPO measured against target, procedural gaps found, and remediation taken. Not a theoretical review; a live drill.

**依赖**　- IR plan &amp; runbook · - Backup configuration and inventory · - Architecture document (especially cross-region design) · - Previous DR test results (trend) · - Compliance requirements that mandate testing frequency

**原件完成判据**　Test scope (service, region, dataset) is explicitly stated. · Measured RTO and RPO are reported against target. · Step-by-step observations and any deviations from the runbook are logged. · Data integrity is verified after restore. · Defects found have a remediation plan and the next test is scheduled.

**谁据此判断**　- Security &amp; Compliance — audit evidence · - Architect — feeds scale-readiness report and architecture updates · - Sponsor — operational performance review · - Enterprise sales and deal teams — customer due diligence answers

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L57)　Measured RTO and RPO are reported against target.

**Accelerated MVP**　optional when the MVP&#x27;s data-loss risk is acceptable for the first iteration　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l613"></a>

### L613 · Artifact · cost &amp; capacity report

本书的实践关联　[P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L613) Cost / capacity monitoring → [cost &amp; capacity report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/cost-capacity-report.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-8-operate)、[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　Joint SRE/Architect view of what the product costs to run and how close it is to capacity ceilings — spend by service, unit-cost trend, headroom at current growth, and optimization opportunities. Produced on an operating cadence.

**依赖**　- Monitoring dashboards &amp; alerts (utilization data) · - Architecture document and integration map · - Business case unit-cost assumptions · - Vendor and cloud billing data · - Capacity test and scale-readiness inputs

**原件完成判据**　Spend is broken down by service, environment, and cost type. · Unit-cost trend is reported against at least one KPI (e.g. cost per user or per transaction). · Capacity headroom is stated at both current and projected growth. · Top drivers of cost increase are named with supporting data. · Optimization candidates list estimated savings and an owner.

**谁据此判断**　- Architect — targets architecture updates and modernization plan · - Sponsor and Finance — margin and CAC/LTV report inputs · - Product Owner — prioritizes cost-reducing product changes · - Iterate phase — inputs to profitability assessment vs. business case

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L54)　Unit-cost trend is reported against at least one KPI.

**Accelerated MVP**　slim — a weekly glance at the cloud bill is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l614"></a>

### L614 · Artifact · prioritized prod issue log

本书的实践关联　[P21](PDLC-AWS-Practices#aws-p21) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L614) Triage &amp; log production issues for developer fixes → [prioritized prod issue log](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/prioritized-prod-issue-log.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The ordered queue of production issues SRE has triaged and handed to engineering — bugs, reliability gaps, toil items, and follow-ups from incidents. Each has a severity, owner, and fix-or-defer status.

**依赖**　- Incident investigation and RCA reports · - Monitoring alerts and error-budget burns · - Escalated support tickets · - Architectural conformance findings · - Vulnerability scan reports

**原件完成判据**　Every entry has a description, severity, and customer-impact note. · Source (incident, RCA, alert, support, scan) is identified. · A proposed owner and target release are assigned. · Current status is set (open, in-flight, done, or deferred with rationale). · Related incidents and postmortems are linked for traceability.

**谁据此判断**　- Developer — next work to pull · - Product Owner — negotiates with feature backlog · - Architect — patterns across issues feed architecture updates · - Sponsor — signal on reliability investment needs

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L69)　A proposed owner and target release are assigned.

**Accelerated MVP**　slim — a shared bug board suffices　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l615"></a>

### L615 · Artifact · audit evidence

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L615) Compliance audit evidence collection → [audit evidence](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/audit-evidence.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The continuously-collected pool of control evidence that demonstrates the product is operated in line with regulatory and contractual commitments — access reviews, change approvals, backup tests, vulnerability scans, training completion, and more. Organized by control and framework.

**依赖**　- Evidence collection plan from Plan phase · - Access review results and patched dependencies · - DR test results and security monitoring alerts · - Security incident postmortems · - Applicable-regulations list and control-to-test coverage map

**原件完成判据**　Each evidence item is mapped to at least one control and framework. · Access reviews, change approvals, and patch records are captured for the period. · Backup/DR test results and vulnerability scan/remediation records are included. · Training and awareness completion rates are recorded. · Incident response documentation is linked for every in-scope incident.

**谁据此判断**　- External auditors — validate control operation · - Legal/Privacy and enterprise sales — customer security questionnaires · - Audit report / attestation authors · - Sponsor — risk posture readouts

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L51)　Each evidence item is mapped to at least one control and framework.

**Accelerated MVP**　required when audits apply; otherwise skip　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l616"></a>

### L616 · Artifact · patched dependencies

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L616) Security patching → [patched dependencies](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/patched-dependencies.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　Stakeholders Developer, Site Reliability Engineer

Role 卡对照　[developer R](PDLC-AWS-Role-Developer#aws-8-operate)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)、[site-reliability-engineer R](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The ongoing record that vulnerable dependencies, OS packages, base images, and libraries are being patched on cadence against the agreed remediation SLAs — what got patched, when, in response to which CVE, and what still needs work.

**依赖**　- Vulnerability scan reports (SCA, SAST, container) · - SBOM and dependency inventory · - Security monitoring alerts · - Triaged vulnerabilities from Build phase process · - CVE feeds and threat intelligence

**原件完成判据**　Each CVE is recorded with severity and the affected components. · Patch status, production version, and deploy date are captured per item. · Remediation-SLA compliance is measured, not just set. · Exceptions include rationale and compensating controls. · Pending items have named owners and due dates.

**谁据此判断**　- Security &amp; Compliance — audit evidence · - Developer and SRE — work queue · - Architect — feeds modernization plan · - Customer security questionnaires — enterprise sales

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L68)　Remediation-SLA compliance is measured, not just set.

**Accelerated MVP**　required — known CVEs don&#x27;t get a pass　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l617"></a>

### L617 · Artifact · security monitoring alerts

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L617) Security monitoring &amp; SIEM operations → [security monitoring alerts](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/security-monitoring-alerts.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　Stakeholders Site Reliability Engineer

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)、[site-reliability-engineer R](PDLC-AWS-Role-SiteReliabilityEngineer#aws-8-operate)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The detection rules and alert stream from SIEM, EDR, CSPM, WAF, and identity platforms — tuned to catch abuse, intrusion, misconfiguration, and data-exfiltration patterns relevant to this product. Paged to the security on-call, not broadcast.

**依赖**　- Threat model and applicable-regulations list · - Telemetry plan and instrumented code · - Vendor detection rules and threat intel feeds · - Previous security incident postmortems · - Access review results (abnormal-access detection)

**原件完成判据**　Every alert rule has severity and routing defined. · Active alerts carry a current triage state. · False-positive rate and tuning history are tracked per rule. · Detection coverage is mapped against the threat model. · Each alert class has a playbook and integration status is recorded for SIEM/EDR/identity/WAF.

**谁据此判断**　- Security on-call — investigates alerts · - SRE — coordinates when alerts overlap with reliability events · - Security incident postmortems — evaluates detection effectiveness · - Audit — coverage evidence

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L76)　Detection coverage is mapped against the threat model.

**Accelerated MVP**　required when data-sensitive; otherwise slim to platform defaults　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l618"></a>

### L618 · Artifact · security incident postmortems

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11) · [P21](PDLC-AWS-Practices#aws-p21)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L618) Security incident response → [security incident postmortems](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/security-incident-postmortems.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The post-incident write-ups for security events — detected abuse, attempted intrusion, data exposure, misconfiguration, insider misuse. Sister document to reliability postmortems, with tighter confidentiality handling and compliance-driven reporting.

**依赖**　- IR plan &amp; runbook · - Security monitoring alerts and SIEM evidence · - Threat model and control-to-test coverage map · - Legal/Privacy guidance on disclosure · - Forensic logs and chain-of-custody records

**原件完成判据**　Incident classification and affected data scope are recorded. · Detection, containment, eradication, and recovery milestones are timestamped. · Affected data subjects and regulators are identified. · Notification obligations and their current status are documented. · Failed or missing controls are named with remediation owners and deadlines.

**谁据此判断**　- Security leadership and CISO · - Legal and Privacy — disclosure and regulator communication · - Sponsor and board — material risk events · - Audit — evidence of mature response process

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L75)　Notification obligations and their current status are documented.

**Accelerated MVP**　required when a security incident occurs　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l619"></a>

### L619 · Artifact · audit report / attestation

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L619) Periodic compliance audit → [audit report / attestation](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/audit-report-attestation.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The formal audit report or third-party attestation (SOC 2 Type II, ISO 27001, PCI, HIPAA, FedRAMP) covering the product — scope, controls tested, exceptions found, management response, and any follow-up commitments.

**依赖**　- Audit evidence pool · - Access review results · - Security monitoring and incident postmortems · - Patched dependencies and DR test results · - Applicable-regulations list

**原件完成判据**　Scope (systems, services, locations, time period) is explicitly stated. · Controls tested and the testing methodology are documented. · Every exception has a management response and a dated remediation commitment. · The auditor&#x27;s opinion is clearly recorded. · Period-over-period trend is shown against the prior attestation.

**谁据此判断**　- Enterprise customers under NDA — vendor due diligence · - Sales and deal teams — security questionnaire responses · - Board and Sponsor — risk posture · - Next audit cycle — baseline

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L52)　Every exception has a management response and a dated remediation commitment.

**Accelerated MVP**　optional when no formal audit applies　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l620"></a>

### L620 · Artifact · access review results

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L620) Access reviews → [access review results](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/access-review-results.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-8-operate)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The periodic (usually quarterly) review of who has access to what — production systems, data stores, admin consoles, privileged roles — with manager sign-off on continued need and removal of stale access.

**依赖**　- Identity provider and access management system exports · - HR roster (joiners, movers, leavers) · - Applicable-regulations list (SOX, SOC 2, HIPAA drive scope) · - Threat model (which privileges matter most) · - Previous review results

**原件完成判据**　Every in-scope system lists current access roster and review frequency. · Each account has a manager attestation recorded as kept, modified, or revoked. · Orphaned or anomalous access findings are identified with disposition. · Privileged access usage is summarised for the review period. · Completion rate and any exceptions (with rationale) are captured.

**谁据此判断**　- Security &amp; Compliance — feeds audit evidence · - System owners — remove stale access · - Audit and legal — evidence of least-privilege operation · - Incident response — lookup during investigations

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L47)　Each account has a manager attestation recorded as kept, modified, or revoked.

**Accelerated MVP**　slim — quarterly access review is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l621"></a>

### L621 · Artifact · activated customers

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L621) Customer onboarding / activation → [activated customers](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/activated-customers.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The operational record of customers successfully onboarded to the product — who hit activation milestones, when, and where they stalled. Tracked per cohort so onboarding improvements can be measured.

**依赖**　- User personas and journey maps · - Telemetry plan and activation events · - User guides and knowledge base · - Live support processes and support playbooks · - Live sales processes (handoff from Sales)

**原件完成判据**　Activation milestones are defined per persona or plan with meaningful first-value criteria. · Time-to-value is reported per cohort, not as a single aggregate. · Onboarding touchpoints delivered are logged against each account. · Stuck accounts are listed with the reason they stalled. · Handoffs to Customer Success and feedback loops to Product are documented.

**谁据此判断**　- Customer Success — identifies accounts needing intervention · - Business Analyst — activation input to ongoing benefits tracking · - Product Owner — prioritizes onboarding friction in Iterate · - Revenue and Finance — forecast expansion candidates

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L48)　Time-to-value is reported per cohort, not as a single aggregate.

**Accelerated MVP**　slim — a list of users who actually logged in and used it is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l622"></a>

### L622 · Artifact · health scores &amp; at-risk list

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L622) Customer health scoring → [health scores &amp; at-risk list](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/health-scores-at-risk-list.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　A composite score per customer account — usage, support sentiment, NPS, billing health, executive engagement — that predicts renewal probability. Paired with an at-risk list triaged into save-plays.

**依赖**　- Product usage telemetry and activation events · - Support ticket volume and sentiment · - NPS and customer feedback · - Renewal dates from CRM · - Executive sponsor engagement logs

**原件完成判据**　Score components and their weights are documented. · Every account in scope has a current health score and trend direction. · At-risk accounts have a named CSM and action owner. · Each at-risk account has a save-play status and next step. · Renewals within the next two quarters are flagged on the list.

**谁据此判断**　- CSM team — prioritize outreach and save-plays · - Sales — coordinate on expansion plays with healthy accounts · - Business Analyst — input to churn and retention analysis · - Product Owner — segments that churn at higher rates feed Iterate

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L59)　Each at-risk account has a save-play status and next step.

**Accelerated MVP**　optional when the cohort is small enough to track in-head　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l623"></a>

### L623 · Artifact · renewal &amp; expansion pipeline

本书的实践关联　[P25](PDLC-AWS-Practices#aws-p25)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L623) QBRs / customer check-ins → [renewal &amp; expansion pipeline](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/renewal-expansion-pipeline.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The forward-looking commercial pipeline of renewal and expansion opportunities across the customer base — whose contract is up when, which accounts are expansion candidates, and the work committed to close each one.

**依赖**　- Health scores &amp; at-risk list · - Activated customers and adoption data · - Contract and renewal data from CRM · - Product usage telemetry · - Customer feedback and NPS

**原件完成判据**　Every account lists renewal date and amount. · Expansion opportunities have estimated ARR and a confidence weighting. · QBR cadence and next QBR date are recorded per account. · Executive sponsors on both sides are named. · Blockers, product asks, and a single owner are captured per opportunity.

**谁据此判断**　- Sales &amp; Marketing — expansion bookings · - Sponsor — net retention forecast · - Business Analyst — retention cohort analysis · - Product Owner — product asks that unlock revenue

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L71)　Expansion opportunities have estimated ARR and a confidence weighting.

**Accelerated MVP**　optional when there is no commercial motion　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l624"></a>

### L624 · Artifact · renewal &amp; expansion bookings

本书的实践关联　[P25](PDLC-AWS-Practices#aws-p25)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L624) Renewal &amp; expansion management → [renewal &amp; expansion bookings](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/renewal-expansion-bookings.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders Sales &amp; Marketing

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)、[sales-marketing R](PDLC-AWS-Role-SalesMarketing#aws-8-operate)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The actual booked renewals and expansions — closed-won records with realized ARR, contract length, and discount. The &quot;did it happen&quot; counterpart to the renewal &amp; expansion pipeline.

**依赖**　- Renewal &amp; expansion pipeline · - Live sales processes (CPQ and CRM) · - Health scores &amp; at-risk list · - Customer feedback and win/loss data · - Finance billing data

**原件完成判据**　Renewed contracts include realized amount and term length. · Expansions and upsells record realized ARR. · Discounts granted have a documented reason. · Churn (non-renewals) has a reason code captured. · Forecast vs. actual variance is reported by CSM and segment.

**谁据此判断**　- Sponsor and CEO/CFO — net retention and revenue forecast · - Sales &amp; Marketing — co-owned compensation and credit · - Business Analyst — profitability assessment in Iterate · - CS leadership — coaching and performance management

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L70)　Churn (non-renewals) has a reason code captured.

**Accelerated MVP**　optional when there is no commercial motion　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l625"></a>

### L625 · Artifact · win-loss insights

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P25](PDLC-AWS-Practices#aws-p25)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L625) Win/loss analysis → [win-loss insights](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/win-loss-insights.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-8-operate)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　Structured analysis of recent deals won and lost — why customers chose you or didn&#x27;t, which competitors showed up, which features mattered, which objections killed deals. Sourced from interviews and closed-opportunity data.

**依赖**　- CRM closed-opportunity data · - Win/loss interview program (internal or third-party) · - Competitive landscape report and battlecards · - Customer support / feedback data · - Pricing &amp; packaging plan

**原件完成判据**　Win/loss rate trend is reported by segment and deal size. · Top reasons to win and to lose are ranked with supporting evidence. · Competitor presence and win rate against each is captured. · Product gaps cited in losses are listed with frequency. · Verbatim customer quotes are included, not just narrative summaries.

**谁据此判断**　- Sales &amp; Marketing — refresh messaging and battlecards · - Product Owner — feeds Iterate next-cycle opportunity backlog · - Sponsor — portfolio positioning decisions · - Enablement — updated objection handlers

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L80)　Top reasons to win and to lose are ranked with supporting evidence.

**Accelerated MVP**　optional when there is no sales motion　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l626"></a>

### L626 · Artifact · triaged ticket queue

本书的实践关联　[P22](PDLC-AWS-Practices#aws-p22)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L626) Triage customer support issues → [triaged ticket queue](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/triaged-ticket-queue.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The operational support queue — incoming tickets categorized, prioritized, and routed to the right tier or specialist. The living artifact that Support manages in real time against SLAs.

**依赖**　- Support process model and live support processes · - Known-issues list and customer-facing knowledge base · - Customer health scores · - Product release notes (anticipate release-driven tickets) · - Trained support team and macros

**原件完成判据**　Every ticket shows severity, priority, and SLA clock. · Categorisation tags are applied against the canonical taxonomy. · Each ticket is assigned to a tier or agent. · Aging and escalation flags surface breaches before they age out. · Known-issue matches and workarounds applied are linked per ticket.

**谁据此判断**　- Support agents — work the queue · - Support leadership — SLA and staffing decisions · - Business Analyst — support/VoC trend analysis · - Product Owner — volume and category trends feed Iterate

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L79)　Aging and escalation flags surface breaches before they age out.

**Accelerated MVP**　slim — a shared channel for early-user issues is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l627"></a>

### L627 · Artifact · customer resolution

本书的实践关联　[P22](PDLC-AWS-Practices#aws-p22)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L627) Troubleshoot customer issues → [customer resolution](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/customer-resolution.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The record of a completed customer case — problem, investigation steps, resolution delivered, time to resolve, and customer confirmation. One per closed ticket; feeds CSAT and knowledge-base mining.

**依赖**　- Triaged ticket queue entry · - Known-issues list · - Customer-facing knowledge base · - Product release notes and user guides · - Engineering / escalation responses

**原件完成判据**　The problem is described in the customer&#x27;s own terms. · Diagnostic steps and findings are recorded, not just the final answer. · Resolution (or workaround with limits) is documented. · Time to first response and total resolution are captured. · Customer confirmation, CSAT, and tags for KB/product-feedback are recorded.

**谁据此判断**　- Tech Writer — knowledge-base updates · - Product Owner — frequent issues feed Iterate · - Business Analyst — ticket dataset for VoC trend analysis · - New agents — past resolutions as training material

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L56)　Time to first response and total resolution are captured.

**Accelerated MVP**　slim — answering users directly is the resolution　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l628"></a>

### L628 · Artifact · known-issues list

本书的实践关联　[P22](PDLC-AWS-Practices#aws-p22)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L628) Identify known issues → [known-issues list](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/known-issues-list.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The living register of recurring customer-facing issues with status, workaround, and fix ETA. Both an internal support tool and the public-facing &quot;known issues&quot; customers can check before filing a ticket.

**依赖**　- Customer resolutions and tagged support-ticket dataset · - Incident investigation reports · - Prioritized prod issue log · - Release notes and prioritized bug list · - Escalated issue tickets

**原件完成判据**　Each issue has a customer-facing description with symptoms. · Affected versions, plans, or regions are scoped. · Workaround (with any limits) and fix ETA are captured. · Status reflects current investigation state and links to the ticket or PR. · First-seen and last-updated dates are recorded; fixed items are retired.

**谁据此判断**　- Customers — self-serve before filing tickets · - Support agents — resolution shortcut · - Sales engineers — pre-empt objections in deals · - Product Owner — frequent issues shape Iterate priorities

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L62)　Workaround (with any limits) and fix ETA are captured.

**Accelerated MVP**　slim — a short shared doc of &quot;what doesn&#x27;t work yet&quot; is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l629"></a>

### L629 · Artifact · escalated issue ticket

本书的实践关联　[P21](PDLC-AWS-Practices#aws-p21) · [P22](PDLC-AWS-Practices#aws-p22)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L629) Escalate user issues → [escalated issue ticket](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/escalated-issue-ticket.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　A ticket Support has decided cannot be resolved at its tier and is handing to engineering, security, or leadership. Structured with reproduction steps, impact assessment, and the support context so the receiving team can act immediately.

**依赖**　- Triaged ticket queue and support playbooks · - Release notes and known-issues list · - Customer health score (for impact weighting) · - Support process model escalation paths · - Product support-matrix and version data

**原件完成判据**　Customer and account context are captured, including revenue implication if any. · Reproduction steps include environment and product version. · Observed vs. expected behaviour is stated explicitly. · Support steps already tried are listed so engineering does not repeat them. · Recommended receiving team and severity are named.

**谁据此判断**　- Developer and SRE — receive and investigate · - Product Owner — visibility into escalation pattern · - Security &amp; Compliance — for security-flagged tickets · - Engineering management — tracks escalation load

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L58)　Support steps already tried are listed so engineering does not repeat them.

**Accelerated MVP**　optional when escalation equals Slacking the squad　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l630"></a>

### L630 · Artifact · customer-facing knowledge base

本书的实践关联　[P22](PDLC-AWS-Practices#aws-p22) · [P23](PDLC-AWS-Practices#aws-p23)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L630) Curate documentation for customers → [customer-facing knowledge base](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/customer-facing-knowledge-base.md)　·　主责 [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[technical-writer A](PDLC-AWS-Role-TechnicalWriter#aws-8-operate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The curated, searchable knowledge base customers hit first when they have questions — how-tos, troubleshooting articles, FAQs, video walkthroughs, and the embedded help that deflects tickets. Continuously fed from support resolutions and product changes.

**依赖**　- Feature documentation and user guides · - Tagged support-ticket dataset and customer resolutions · - Release notes and known-issues list · - Support/VoC trend analysis · - In-product help content hooks

**原件完成判据**　How-to articles cover the common tasks for each persona or plan. · Troubleshooting content is structured as decision trees, not flat prose. · FAQs are grouped by topic or persona with a consistent taxonomy. · Search and navigation are tuned against the content taxonomy. · Per-article analytics (views, helpful-rating, deflection) are recorded.

**谁据此判断**　- Customers — self-serve resolution · - Support agents — quick-link to resolution articles · - Sales engineers — share with prospects in trials · - Customer Success — reference during onboarding

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L55)　Per-article analytics (views, helpful-rating, deflection) are recorded.

**Accelerated MVP**　optional when the MVP&#x27;s user base is small enough for direct help　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l631"></a>

### L631 · Artifact · business performance report

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L631) Business-metric reporting cadence → [business performance report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/business-performance-report.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-8-operate)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The recurring BA-authored rollup of business KPIs — adoption, activation, retention, revenue, and support metrics — measured against targets with commentary on drivers and anomalies. The analytical narrative that sits under Finance and Sponsor dashboards.

**依赖**　- Connected KPI data pipeline and dashboards · - Revenue report and renewal &amp; expansion bookings · - Activated customers and adoption data · - Support/VoC trend analysis · - Approved business case for target comparison

**原件完成判据**　Every KPI on the scorecard has an actual vs. target value. · Trend analysis compares the current period to at least one prior period. · Results are broken down by segment or cohort, not just headline aggregate. · Anomalies are surfaced with a suspected driver. · Data-quality caveats and open questions for leadership are stated explicitly.

**谁据此判断**　- Sponsor — input to operational performance review · - Product Owner — iteration priorities · - Finance and RevOps — cross-check commercial reports · - Iterate phase — inputs to profitability assessment

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L53)　Every KPI on the scorecard has an actual vs. target value.

**Accelerated MVP**　optional when business performance is the KPI dashboard　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l633"></a>

### L633 · Artifact · ongoing benefits tracking

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L633) Value-realization tracking → [ongoing benefits tracking](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/ongoing-benefits-tracking.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-8-operate)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The BA&#x27;s continuous measurement of realized benefits against the approved benefits plan — each committed outcome tracked with actuals, attribution assumptions, and variance. Feeds benefits realization in Iterate.

**依赖**　- Approved benefits plan and business case · - Pre-launch metrics baseline · - Connected KPI data pipeline · - Rolled-out process changes (for internal-benefits tracking) · - Support/VoC trend analysis

**原件完成判据**　Every committed benefit has a baseline, target, and current actual. · An attribution model is stated with known confounders called out. · Variance analysis and trend are shown per benefit. · An &quot;assumptions still valid?&quot; check is documented for the underlying premises. · Risks to realization and the benefits-review schedule are recorded.

**谁据此判断**　- Sponsor — input to operational performance review · - Iterate phase — feeds benefits-realization report and benefits-shortfall report · - Product Owner — signals which bets are earning, which aren&#x27;t · - Finance — validates the business case forecast

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L65)　Every committed benefit has a baseline, target, and current actual.

**Accelerated MVP**　slim — the KPI dashboard is the benefits tracker　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l634"></a>

### L634 · Artifact · support/VoC trend analysis

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01) · [P22](PDLC-AWS-Practices#aws-p22)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L634) Support data analysis → [support/VoC trend analysis](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/support-voc-trend-analysis.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-8-operate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The analytical view over the tagged support-ticket dataset — trends by category, severity, persona, and release; emerging issues; deflection rate; themes extracted from verbatims. Turns the ticket stream into Voice of Customer signal for Product.

**依赖**　- Tagged support-ticket dataset · - Customer resolutions and escalated tickets · - NPS and customer feedback · - Release notes (correlate releases to volume shifts) · - Health scores &amp; at-risk list

**原件完成判据**　Ticket-volume trends are reported by category and release. · Top drivers of new tickets are named with supporting numbers. · Deflection rate and KB effectiveness are measured. · Severity distribution and escalation rate are included. · Thematic analysis of verbatims ends in recommendations with named owners.

**谁据此判断**　- Product Owner — iteration priorities and next-cycle opportunity backlog · - Technical Writer — KB article gaps · - Customer Support leadership — staffing and training priorities · - Sales &amp; Marketing — messaging and objection refinement

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L77)　Thematic analysis of verbatims ends in recommendations with named owners.

**Accelerated MVP**　optional when VoC volume is low enough to read　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l635"></a>

### L635 · Artifact · tagged support-ticket dataset

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01) · [P22](PDLC-AWS-Practices#aws-p22)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L635) Tag / categorize support tickets → [tagged support-ticket dataset](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/tagged-support-ticket-dataset.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-8-operate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The support ticket corpus enriched with consistent tags — product area, feature, persona, severity, root-cause class, sentiment — so that analysis can slice the data reliably. The dataset behind the VoC trend analysis.

**依赖**　- Triaged ticket queue and customer resolutions · - Support process model · - Taxonomy decisions and annotation guidelines · - NPS and customer feedback data · - Product feature map

**原件完成判据**　A canonical tag taxonomy with definitions is documented. · Tickets carry version, plan, and segment fields. · Tagging QA and inter-agent consistency are measured. · Sentiment or CSAT is recorded per ticket. · Root-cause classification and a link to customer account for revenue weighting are present.

**谁据此判断**　- Business Analyst — support/VoC trend analysis · - Product Owner — backlog and Iterate priorities · - Technical Writer — KB article gap identification · - Customer Success — account-level issue history

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L78)　A canonical tag taxonomy with definitions is documented.

**Accelerated MVP**　optional when ticket volume is low　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l636"></a>

### L636 · Artifact · architectural health report

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L636) Architectural health monitoring → [architectural health report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/architectural-health-report.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-8-operate)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The Architect&#x27;s view of how the system is holding up under real load — NFR attainment, coupling and drift from intended architecture, hot spots, and emerging debt. The periodic architectural check-in on steady-state behavior.

**依赖**　- Monitoring dashboards &amp; alerts and SLIs · - Incident and RCA trend data · - Cost &amp; capacity report · - Conformance findings from Build phase · - Updated ADRs

**原件完成判据**　NFR attainment is reported with specific numbers for latency, availability, throughput, and cost. · Drift from intended architectural patterns is identified with evidence. · Coupling, fan-out, and dependency health are characterised per service. · Hot spots and technical debt accumulation are named with supporting telemetry. · Recommendations include rough sizing so prioritisation conversations can start.

**谁据此判断**　- Sponsor — input to operational performance review · - Architect — feeds architecture updates and modernization plan · - Developer and SRE — work queue for conformance fixes · - Iterate phase — inputs to updated architecture roadmap

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L49)　NFR attainment is reported with specific numbers for latency, availability, throughput, and cost.

**Accelerated MVP**　optional when the squad is its own architect　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l637"></a>

### L637 · Artifact · scale-readiness report

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L637) Capacity &amp; scale architecture review → [scale-readiness report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/scale-readiness-report.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-8-operate)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The forward-looking architectural analysis of whether the system will hold up at projected customer, traffic, and data growth — with specific ceilings, bottlenecks, and investments required before they bite.

**依赖**　- Cost &amp; capacity report · - Architectural health report · - Performance test report and resilience test results · - Pipeline and forecast inputs from Sales &amp; Finance · - Vendor and cloud capacity constraints

**原件完成判据**　Growth is projected for customers, RPS, and data volume. · Current and projected saturation are stated per tier. · Each identified bottleneck has a ceiling and timing estimate. · Options analysis includes cost/benefit, not just options. · Recommended investments are sequenced and paired with risk-of-inaction.

**谁据此判断**　- Sponsor — investment decisions on scale work · - SRE — aligns capacity planning · - Developer — picks up scale-related work · - Iterate phase — feeds modernization plan

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L74)　Each identified bottleneck has a ceiling and timing estimate.

**Accelerated MVP**　optional when the MVP isn&#x27;t near scale　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l638"></a>

### L638 · Artifact · architecture updates

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L638) Evolve architecture from production learnings → [architecture updates](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/architecture-updates.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-8-operate)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　Concrete architectural changes introduced as a result of production learning — refined patterns, replaced components, new ADRs, updated NFR targets. Not a greenfield redesign; targeted evolutions to the system of record.

**依赖**　- Architectural health report · - RCAs and incident postmortems · - Scale-readiness report · - Cost &amp; capacity report · - Conformance findings

**原件完成判据**　Every architectural change lands as a new or superseding ADR. · Architecture document sections are updated to reflect the changes. · Revised NFR targets are stated with measurable thresholds. · Deprecated patterns have a migration plan with sequencing. · Each change cross-references the RCA, incident, or report that prompted it.

**谁据此判断**　- Developer — new guardrails and patterns to follow · - SRE — updated operating expectations · - Iterate phase — feeds updated architecture roadmap and modernization plan · - Future engineers — onboarding context

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L50)　Every architectural change lands as a new or superseding ADR.

**Accelerated MVP**　slim — ADR updates as learnings arrive　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)

<a name="aws-l640"></a>

### L640 · Artifact · operating review meetings

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L640) Operating cadence coordination → [operating review meetings](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/operating-review-meetings.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-8-operate)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-8-operate)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The cadence of steady-state review meetings the PM coordinates — operational performance review, business review, renewal forecast, security posture — with agendas, inputs, attendees, and decision logs.

**依赖**　- Operational performance review and business performance report · - Margin &amp; CAC/LTV report and revenue report · - Architectural health and security posture reports · - Governance calendar carried forward from Plan · - Steady-state ownership from the operating handoff

**原件完成判据**　The meeting calendar lists purpose, frequency, and attendees per meeting. · Each meeting has a standard agenda and named required inputs. · A decision-log template and archive are in place. · Action items are tracked across meetings with owners. · Escalation triggers between meetings and links to performance reports are documented.

**谁据此判断**　- Sponsor, PO, and role leads — participate and decide · - New team members — understand the rhythm · - Iterate phase — retrospective inputs · - Auditors — evidence of governance cadence

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/README.md#L66)　A decision-log template and archive are in place.

**Accelerated MVP**　optional when ops reviews happen in the squad&#x27;s own cadence　·　两个导航副本均缺此项裁剪说明。

被引　[L605](PDLC-AWS-Operate#aws-l605)、[L632](PDLC-AWS-Operate#aws-l632)、[L639](PDLC-AWS-Operate#aws-l639)
