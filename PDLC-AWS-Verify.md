# Verify（验证）· 谁能依据什么对这一组对象给出结论？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md)　·　[回到本书的判断](PDLC-05-Decisions#pdlc-s142)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

回归、用户验收、生产准备与合规有不同判定者和反证。按适用要求共同支持开放判断，不能相互代签。

**近邻反证**　同一份准确的不合格报告可以被接收，受检组合仍不能据此声称合格。

**可对读的原项**　[L487 regression test results](PDLC-AWS-Verify#aws-l487) → [L491 UAT coordination &amp; results](PDLC-AWS-Verify#aws-l491) → [L484 UAT/beta sign-off](PDLC-AWS-Verify#aws-l484) → [L481 PRR sign-off](PDLC-AWS-Verify#aws-l481) → [L483 compliance go/no-go](PDLC-AWS-Verify#aws-l483) → [L499 launch-readiness status pack](PDLC-AWS-Verify#aws-l499)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　用同一候选、样本、环境和要求分别查功能、质量、迁移、恢复、合规、观测和真实使用。UAT/beta 由 QA/Tester 承担相关证据，PRR 由 SRE 提供生产可操作性评审，合规由 Security & Compliance 判适用范围。Project Manager 定期汇编[就绪状态包](#aws-l499)，Release Manager 据此跟踪发布窗口。汇编和跟踪都不能替专业人员签认，风险另由有权者处理。售票功能通过、恢复保不住已扣款车票时，可保留功能证据，不签运行准备。具备测试证据和获准人群的候选仍未正式开放。

**原阶段意图**　Verify gathers the evidence that the product is safe to launch and that the business is ready to measure it. Code-complete is not done — launch readiness is functional, non-functional, operational, regulatory, and informational. Findings here cost 10x less to fix than findings after launch.

**数字的适用范围。** “10x” 是固定样例在此处的断言。该段未给出可比项目、缺陷范围及成本口径。本书不把它当成一般规律，也不据此估算节省。要比较本产品的修复代价，须在同类缺陷和相同成本范围内核对实际投入。

**原阶段分工节录**　Verify is led by QA/Tester (feature readiness, UAT/beta, performance, accessibility, regression, defect triage). The SRE runs chaos/resilience tests, operational readiness review, KPI telemetry verification, and performance testing. The Release Manager executes staging deployments, smoke tests, build/deploy stabilization, and the launch-readiness status pack. Security &amp; Compliance leads security testing, pen testing, and the compliance readiness review. The UI/UX Designer validates visual fidelity and runs accessibility testing. The Technical Writer reviews documentation. The Architect validates architecture in the verify environment and assesses architectural risk. The Business Analyst coordinates UAT with business users and assesses benefits readiness. Customer Support and Sales &amp; Marketing recruit and onboard UAT/beta cohorts. The Developer runs data migration dress rehearsals. The Product Sponsor reviews launch-readiness metrics, approves the beta cohort, launch window, risk posture, and analyst briefings. The Project Manager coordinates the verify phase, reports readiness status, and runs defect governance. · Verify ends with multiple sign-offs in hand: PRR sign-off, UAT/beta sign-off, compliance go/no-go, approved known-issues &amp; risk acceptance, and a committed launch date.

[L481 PRR sign-off](PDLC-AWS-Verify#aws-l481)　生产准备卡要求 Site Reliability Engineer、Release Manager、Architect 的签认。人类专业角色与角色页中的 AI teammate 范例有不同限度，后者不能代签。

[L491 UAT coordination &amp; results](PDLC-AWS-Verify#aws-l491)　UAT 的组织和报告由 QA 承担，意见和签认仍须认回作出它的接收方。

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-6-verify) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-6-verify) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-6-verify) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-6-verify) · [Architect](PDLC-AWS-Role-Architect#aws-6-verify) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-6-verify) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-6-verify) · [Developer](PDLC-AWS-Role-Developer#aws-6-verify) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-6-verify) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-6-verify) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-6-verify) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-6-verify) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-6-verify)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§142](PDLC-05-Decisions#pdlc-s142)　确认准备、许可、实际部署与运行接手分别由谁证明。即使同一批放行，也要分入口核对真实生效。 [L472 launch-readiness assessment](PDLC-AWS-Verify#aws-l472)、[L481 PRR sign-off](PDLC-AWS-Verify#aws-l481)、[L482 readiness assessment](PDLC-AWS-Verify#aws-l482)、[L488 validated staging environment](PDLC-AWS-Verify#aws-l488)、[L489 stable build/deploy pipeline](PDLC-AWS-Verify#aws-l489)

- [§139](PDLC-05-Decisions#pdlc-s139)　追到决定人、对象、所附条件与生效范围。共同参与和报告主责不能自动授予每位参加者批准权。 [L473 approved launch cohort](PDLC-AWS-Verify#aws-l473)、[L474 committed launch date](PDLC-AWS-Verify#aws-l474)、[L475 approved known-issues &amp; risk acceptance](PDLC-AWS-Verify#aws-l475)、[L484 UAT/beta sign-off](PDLC-AWS-Verify#aws-l484)

- [§088](PDLC-03-Discovery-and-Definition#pdlc-s088)　接触、可达、采用和续用分开观察。对外承诺还要核具体合同权和交付责任。 [L476 warmed market &amp; analyst briefings](PDLC-AWS-Verify#aws-l476)

- [§198](PDLC-06-Web#pdlc-s198)　从真实任务看路径能否走完。原型或外观评议只支持所观察的状况，须再核受支持入口的实际反馈。 [L477 visual QA report](PDLC-AWS-Verify#aws-l477)

- [§185](PDLC-06-Protection#pdlc-s185)　**资料使用。** 从资料流向确定义务、例外决定者及有效期。审查结论只随受审用途走，数据变更要查新增暴露。 **控制核验。** 将保护条件映射到实际覆盖的对象与配置。发现问题、处置、复验和剩余风险的接受分别有据。 [L478 security test report](PDLC-AWS-Verify#aws-l478)、[L483 compliance go/no-go](PDLC-AWS-Verify#aws-l483)

- [§182](PDLC-06-Quality-and-Reliability#pdlc-s182)　从最迟可恢复点倒查能否及时接管。计划、演练与现场恢复针对不同证据，撤回实现不消除既有影响。 [L479 resilience test results](PDLC-AWS-Verify#aws-l479)

- [§165](PDLC-06-Architecture-and-Data#pdlc-s165)　追查存量权利与过渡期。局部切换成功并不终止旧路径支持。 [L480 migration runbook validation](PDLC-AWS-Verify#aws-l480)

- [§172](PDLC-06-Quality-and-Reliability#pdlc-s172)　按适用判据核对候选、条件和反例。招募完成、脚本具备或测试报告获接收都不能单独证明产品通过。 [L485 performance test report](PDLC-AWS-Verify#aws-l485)、[L487 regression test results](PDLC-AWS-Verify#aws-l487)、[L491 UAT coordination &amp; results](PDLC-AWS-Verify#aws-l491)、[L492 recruited UAT cohort](PDLC-AWS-Verify#aws-l492)、[L493 triaged UAT defects](PDLC-AWS-Verify#aws-l493)

- [§195](PDLC-06-Protection#pdlc-s195)　按承诺人群与完整任务查可访问性。早期设计意见、自动检查和真实辅助技术下的可用性不互代。 [L486 accessibility audit report](PDLC-AWS-Verify#aws-l486)

- [§068](PDLC-03-Roles#pdlc-s068)　指明适用版本与真正受影响者。说明可读、获得答复、拿到结果及本人反馈须分别举证。 [L490 verified docs](PDLC-AWS-Verify#aws-l490)

- [§238](PDLC-07-Operations#pdlc-s238)　先认清观察单位、分母、缺失与反事实。采集通路可用不说明用户受益，结果变化也可能来自覆盖改变。 [L494 benefits-readiness report](PDLC-AWS-Verify#aws-l494)、[L495 verified KPI telemetry](PDLC-AWS-Verify#aws-l495)

- [§158](PDLC-06-Architecture-and-Data#pdlc-s158)　设计假设要回到运行组合。接口相同仍可能语义变更，局部可行性不能推出受支持路径成立。 [L496 architecture validation report](PDLC-AWS-Verify#aws-l496)、[L497 architectural risk report](PDLC-AWS-Verify#aws-l497)

- [§055](PDLC-03-Phases#pdlc-s055)　核对基线、变化、剩余补救时间和实际承接。通报送达不表示阻碍已经解除。 [L498 verify execution plan](PDLC-AWS-Verify#aws-l498)、[L499 launch-readiness status pack](PDLC-AWS-Verify#aws-l499)、[L500 defect status &amp; triage cadence](PDLC-AWS-Verify#aws-l500)

## Outcome · 需要成立的结果（7）

<a name="aws-l473"></a>

### L473 · Outcome · approved launch cohort

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L473) Approve beta / early-access cohort → [approved launch cohort](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/approved-launch-cohort.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-6-verify)　·　Stakeholders Product Owner

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-6-verify)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-6-verify)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　批准实际首批接收者和可覆盖条件；扩到其他人群须重新查授权与证据。

**对象**　The Sponsor and PO approve the specific customers, partners, or user groups who will be the first to receive the product.

**进入条件**　- UAT/beta results indicate readiness · - Customer Support and Sales are enabled for this cohort

**原件完成判据**　Named cohort is listed with rationale · Criteria for expansion to the next wave are defined · Opt-out / rollback plan for the cohort is documented · Sponsor and Product Owner approval is recorded

**出口信号**　Launch execution targets a known audience with a known communication plan.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L70)　Criteria for expansion to the next wave are defined.

**Accelerated MVP**　slim — naming the beta users is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L472](PDLC-AWS-Verify#aws-l472)、[L477](PDLC-AWS-Verify#aws-l477)、[L478](PDLC-AWS-Verify#aws-l478)、[L479](PDLC-AWS-Verify#aws-l479)、[L480](PDLC-AWS-Verify#aws-l480)、[L482](PDLC-AWS-Verify#aws-l482)、[L485](PDLC-AWS-Verify#aws-l485)、[L486](PDLC-AWS-Verify#aws-l486)、[L487](PDLC-AWS-Verify#aws-l487)、[L488](PDLC-AWS-Verify#aws-l488)、[L489](PDLC-AWS-Verify#aws-l489)、[L490](PDLC-AWS-Verify#aws-l490)、[L491](PDLC-AWS-Verify#aws-l491)、[L492](PDLC-AWS-Verify#aws-l492)、[L493](PDLC-AWS-Verify#aws-l493)、[L494](PDLC-AWS-Verify#aws-l494)、[L495](PDLC-AWS-Verify#aws-l495)、[L496](PDLC-AWS-Verify#aws-l496)、[L497](PDLC-AWS-Verify#aws-l497)、[L498](PDLC-AWS-Verify#aws-l498)、[L499](PDLC-AWS-Verify#aws-l499)、[L500](PDLC-AWS-Verify#aws-l500)

<a name="aws-l474"></a>

### L474 · Outcome · committed launch date

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L474) Approve launch window / date → [committed launch date](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/committed-launch-date.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-6-verify)　·　Stakeholders Release Manager

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-6-verify)、[release-manager R](PDLC-AWS-Role-ReleaseManager#aws-6-verify)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　时间已由有权人承诺，可用于安排后续通知或承接；候选是否就绪另有条件。

**对象**　The Sponsor and Release Manager commit to a specific launch date, making the internal and external commitments that follow it possible.

**进入条件**　- Launch-readiness assessment positive · - Operational readiness review underway or complete

**原件完成判据**　Date is stated with time zone and go-live window · Conditions under which the date can slip are specified · Authority to slip names who decides · Sponsor and Release Manager commitment is recorded

**出口信号**　All launch-day plans are coordinated against a single date.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L71)　Date is stated with time zone and go-live window.

**Accelerated MVP**　required — a date forces completion　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L472](PDLC-AWS-Verify#aws-l472)、[L477](PDLC-AWS-Verify#aws-l477)、[L478](PDLC-AWS-Verify#aws-l478)、[L479](PDLC-AWS-Verify#aws-l479)、[L480](PDLC-AWS-Verify#aws-l480)、[L482](PDLC-AWS-Verify#aws-l482)、[L485](PDLC-AWS-Verify#aws-l485)、[L486](PDLC-AWS-Verify#aws-l486)、[L487](PDLC-AWS-Verify#aws-l487)、[L488](PDLC-AWS-Verify#aws-l488)、[L489](PDLC-AWS-Verify#aws-l489)、[L490](PDLC-AWS-Verify#aws-l490)、[L491](PDLC-AWS-Verify#aws-l491)、[L492](PDLC-AWS-Verify#aws-l492)、[L493](PDLC-AWS-Verify#aws-l493)、[L494](PDLC-AWS-Verify#aws-l494)、[L495](PDLC-AWS-Verify#aws-l495)、[L496](PDLC-AWS-Verify#aws-l496)、[L497](PDLC-AWS-Verify#aws-l497)、[L498](PDLC-AWS-Verify#aws-l498)、[L499](PDLC-AWS-Verify#aws-l499)、[L500](PDLC-AWS-Verify#aws-l500)

<a name="aws-l475"></a>

### L475 · Outcome · approved known-issues &amp; risk acceptance

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L475) Approve launch risk posture → [approved known-issues &amp; risk acceptance](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/approved-known-issues-risk-acceptance.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-6-verify)　·　Stakeholders Product Owner, Security &amp; Compliance

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-6-verify)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-6-verify)、[security-compliance R](PDLC-AWS-Role-SecurityCompliance#aws-6-verify)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　有权主体明确接受要带入发布的已知问题，代偿条件与受影响人可核；非一揽子免责。

**对象**　The Sponsor, PO, and Security &amp; Compliance have formally accepted the list of known issues the product will launch with, and the compensating mitigations.

**进入条件**　- Verify testing complete · - Defect triage outcomes available

**原件完成判据**　Known-issue list records severity and customer impact for each item · Mitigations in place (workarounds, comms, monitoring) are documented per issue · Planned fix timeline is assigned to every issue · Sponsor, Product Owner, and Security &amp; Compliance acceptance is recorded

**出口信号**　Launch can proceed with eyes open; Support is prepared for the named issues.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L69)　Sponsor, PO, and Security &amp; Compliance acceptance is recorded.

**Accelerated MVP**　required — shipping with known issues is a decision　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L472](PDLC-AWS-Verify#aws-l472)、[L477](PDLC-AWS-Verify#aws-l477)、[L478](PDLC-AWS-Verify#aws-l478)、[L479](PDLC-AWS-Verify#aws-l479)、[L480](PDLC-AWS-Verify#aws-l480)、[L482](PDLC-AWS-Verify#aws-l482)、[L485](PDLC-AWS-Verify#aws-l485)、[L486](PDLC-AWS-Verify#aws-l486)、[L487](PDLC-AWS-Verify#aws-l487)、[L488](PDLC-AWS-Verify#aws-l488)、[L489](PDLC-AWS-Verify#aws-l489)、[L490](PDLC-AWS-Verify#aws-l490)、[L491](PDLC-AWS-Verify#aws-l491)、[L492](PDLC-AWS-Verify#aws-l492)、[L493](PDLC-AWS-Verify#aws-l493)、[L494](PDLC-AWS-Verify#aws-l494)、[L495](PDLC-AWS-Verify#aws-l495)、[L496](PDLC-AWS-Verify#aws-l496)、[L497](PDLC-AWS-Verify#aws-l497)、[L498](PDLC-AWS-Verify#aws-l498)、[L499](PDLC-AWS-Verify#aws-l499)、[L500](PDLC-AWS-Verify#aws-l500)

<a name="aws-l476"></a>

### L476 · Outcome · warmed market &amp; analyst briefings

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L476) Analyst / press / reference pre-briefing → [warmed market &amp; analyst briefings](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/warmed-market-analyst-briefings.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-6-verify)　·　Stakeholders Sales &amp; Marketing

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-6-verify)、[sales-marketing R](PDLC-AWS-Role-SalesMarketing#aws-6-verify)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**用途与限制**　在约定保密与授权范围内进行外部预沟通；沟通与正式发布是不同动作。

**对象**　Analysts, press, and reference customers have been pre-briefed by the Sponsor and Sales &amp; Marketing, under embargo, so that launch-day coverage is informed rather than cold.

**进入条件**　- Launch narrative and positioning ready · - Legal-approved messaging

**原件完成判据**　List of briefed analysts, press, and reference customers is recorded · Feedback from briefings and resulting narrative adjustments are documented · Sponsor and Sales &amp; Marketing delivery of briefings under embargo is confirmed

**出口信号**　Launch-day coverage starts on the right foot, not from scratch.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L75)　Feedback from briefings and resulting narrative adjustments are documented.

**Accelerated MVP**　optional when the MVP is private　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L472](PDLC-AWS-Verify#aws-l472)、[L477](PDLC-AWS-Verify#aws-l477)、[L478](PDLC-AWS-Verify#aws-l478)、[L479](PDLC-AWS-Verify#aws-l479)、[L480](PDLC-AWS-Verify#aws-l480)、[L482](PDLC-AWS-Verify#aws-l482)、[L485](PDLC-AWS-Verify#aws-l485)、[L486](PDLC-AWS-Verify#aws-l486)、[L487](PDLC-AWS-Verify#aws-l487)、[L488](PDLC-AWS-Verify#aws-l488)、[L489](PDLC-AWS-Verify#aws-l489)、[L490](PDLC-AWS-Verify#aws-l490)、[L491](PDLC-AWS-Verify#aws-l491)、[L492](PDLC-AWS-Verify#aws-l492)、[L493](PDLC-AWS-Verify#aws-l493)、[L494](PDLC-AWS-Verify#aws-l494)、[L495](PDLC-AWS-Verify#aws-l495)、[L496](PDLC-AWS-Verify#aws-l496)、[L497](PDLC-AWS-Verify#aws-l497)、[L498](PDLC-AWS-Verify#aws-l498)、[L499](PDLC-AWS-Verify#aws-l499)、[L500](PDLC-AWS-Verify#aws-l500)

<a name="aws-l481"></a>

### L481 · Outcome · PRR sign-off

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L481) Operational readiness review → [PRR sign-off](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/prr-sign-off.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify)　·　Stakeholders Release Manager, Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-6-verify)、[release-manager R](PDLC-AWS-Role-ReleaseManager#aws-6-verify)、[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**用途与限制**　运行与发布专业确认可操作的生产组合、值守、信号和恢复准备；并非发布动作本身。

**对象**　The Production Readiness Review sign-off from SRE, Release Manager, and Architect — the operations side of launch readiness.

**进入条件**　- Staging deployment validated · - Chaos / resilience tests run · - SLOs and runbooks in place

**原件完成判据**　PRR checklist outcome is recorded with any open actions · SLOs, runbooks, on-call, and observability are attested · Rollback and failure-mode readiness is confirmed · SRE, Release Manager, and Architect sign-offs are captured

**出口信号**　Operations is ready to own the service the moment it goes live.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L73)　SLOs, runbooks, on-call, and observability are attested.

**Accelerated MVP**　slim — SRE plus Architect thumbs-up on the runbook is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L472](PDLC-AWS-Verify#aws-l472)、[L477](PDLC-AWS-Verify#aws-l477)、[L478](PDLC-AWS-Verify#aws-l478)、[L479](PDLC-AWS-Verify#aws-l479)、[L480](PDLC-AWS-Verify#aws-l480)、[L482](PDLC-AWS-Verify#aws-l482)、[L485](PDLC-AWS-Verify#aws-l485)、[L486](PDLC-AWS-Verify#aws-l486)、[L487](PDLC-AWS-Verify#aws-l487)、[L488](PDLC-AWS-Verify#aws-l488)、[L489](PDLC-AWS-Verify#aws-l489)、[L490](PDLC-AWS-Verify#aws-l490)、[L491](PDLC-AWS-Verify#aws-l491)、[L492](PDLC-AWS-Verify#aws-l492)、[L493](PDLC-AWS-Verify#aws-l493)、[L494](PDLC-AWS-Verify#aws-l494)、[L495](PDLC-AWS-Verify#aws-l495)、[L496](PDLC-AWS-Verify#aws-l496)、[L497](PDLC-AWS-Verify#aws-l497)、[L498](PDLC-AWS-Verify#aws-l498)、[L499](PDLC-AWS-Verify#aws-l499)、[L500](PDLC-AWS-Verify#aws-l500)

<a name="aws-l483"></a>

### L483 · Outcome · compliance go/no-go

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L483) Compliance readiness review → [compliance go/no-go](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/compliance-go-no-go.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-6-verify)　·　Stakeholders 

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-6-verify)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**用途与限制**　专业合规方对实际用途、数据及适用义务给出是否就绪的判断；不能替替代商业或运行决定。

**对象**　Security &amp; Compliance separately signs off (or withholds sign-off) on whether the product meets its compliance obligations and is ready to serve real customer data.

**进入条件**　- Compliance evidence collected per plan · - Security testing and audit evidence complete

**原件完成判据**　Compliance decision is stated with referenced controls and evidence · Any open compliance actions list owners and deadlines · Security &amp; Compliance sign-off (or withhold) is recorded

**出口信号**　Compliance has a standing record it can hand to auditors.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L72)　Compliance decision is stated with referenced controls and evidence.

**Accelerated MVP**　required when regulated; otherwise skip　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L472](PDLC-AWS-Verify#aws-l472)、[L477](PDLC-AWS-Verify#aws-l477)、[L478](PDLC-AWS-Verify#aws-l478)、[L479](PDLC-AWS-Verify#aws-l479)、[L480](PDLC-AWS-Verify#aws-l480)、[L482](PDLC-AWS-Verify#aws-l482)、[L485](PDLC-AWS-Verify#aws-l485)、[L486](PDLC-AWS-Verify#aws-l486)、[L487](PDLC-AWS-Verify#aws-l487)、[L488](PDLC-AWS-Verify#aws-l488)、[L489](PDLC-AWS-Verify#aws-l489)、[L490](PDLC-AWS-Verify#aws-l490)、[L491](PDLC-AWS-Verify#aws-l491)、[L492](PDLC-AWS-Verify#aws-l492)、[L493](PDLC-AWS-Verify#aws-l493)、[L494](PDLC-AWS-Verify#aws-l494)、[L495](PDLC-AWS-Verify#aws-l495)、[L496](PDLC-AWS-Verify#aws-l496)、[L497](PDLC-AWS-Verify#aws-l497)、[L498](PDLC-AWS-Verify#aws-l498)、[L499](PDLC-AWS-Verify#aws-l499)、[L500](PDLC-AWS-Verify#aws-l500)

<a name="aws-l484"></a>

### L484 · Outcome · UAT/beta sign-off

本书的实践关联　[P18](PDLC-AWS-Practices#aws-p18) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L484) Pre-launch validation — UAT / beta → [UAT/beta sign-off](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/uat-beta-sign-off.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-6-verify)　·　Stakeholders Product Owner

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-6-verify)、[qa-tester A](PDLC-AWS-Role-QaTester#aws-6-verify)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　指定场景下用户验收或试用证据支持候选预期用途；样本与正式覆盖范围不可互推。

**对象**　QA and the Product Owner sign off that user acceptance testing and/or beta validation shows the product meets its acceptance criteria under realistic use.

**进入条件**　- UAT/beta cohort recruited and onboarded · - Pre-launch validation executed

**原件完成判据**　UAT / beta results are documented against acceptance criteria · Defects found are classified as fixed, deferred, or accepted as known issues · QA and Product Owner sign-offs are recorded

**出口信号**　The Sponsor can approve the launch cohort and risk posture with real-user evidence behind it.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L74)　Defects found are classified as fixed, deferred, or accepted as known issues.

**Accelerated MVP**　slim — PO accepting the beta is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L472](PDLC-AWS-Verify#aws-l472)、[L477](PDLC-AWS-Verify#aws-l477)、[L478](PDLC-AWS-Verify#aws-l478)、[L479](PDLC-AWS-Verify#aws-l479)、[L480](PDLC-AWS-Verify#aws-l480)、[L482](PDLC-AWS-Verify#aws-l482)、[L485](PDLC-AWS-Verify#aws-l485)、[L486](PDLC-AWS-Verify#aws-l486)、[L487](PDLC-AWS-Verify#aws-l487)、[L488](PDLC-AWS-Verify#aws-l488)、[L489](PDLC-AWS-Verify#aws-l489)、[L490](PDLC-AWS-Verify#aws-l490)、[L491](PDLC-AWS-Verify#aws-l491)、[L492](PDLC-AWS-Verify#aws-l492)、[L493](PDLC-AWS-Verify#aws-l493)、[L494](PDLC-AWS-Verify#aws-l494)、[L495](PDLC-AWS-Verify#aws-l495)、[L496](PDLC-AWS-Verify#aws-l496)、[L497](PDLC-AWS-Verify#aws-l497)、[L498](PDLC-AWS-Verify#aws-l498)、[L499](PDLC-AWS-Verify#aws-l499)、[L500](PDLC-AWS-Verify#aws-l500)

## Artifact · 可供检验的成果（22）

<a name="aws-l472"></a>

### L472 · Artifact · launch-readiness assessment

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L472) Review launch-readiness metrics → [launch-readiness assessment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/launch-readiness-assessment.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-6-verify)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**对象**　The Sponsor&#x27;s consolidated view of whether the product is truly ready to launch — synthesizing functional, NFR, operational, commercial, security, and comms readiness against the business-case success conditions. Input to the committed launch date and eventual go/no-go.

**依赖**　- Readiness assessment from QA and Security · - PRR sign-off from SRE and Release Manager · - UAT/beta sign-off · - Compliance go/no-go · - Performance and accessibility test reports · - Launch-readiness status pack from PM

**原件完成判据**　Readiness is stated across functional, NFR, security, ops, docs, GTM, and support dimensions · Each dimension has quantified status with source evidence cited · Known issues and accepted risks are enumerated · Open items list owners and required-by dates · Launch-cohort and rollout strategy confidence is recorded alongside an explicit recommendation (proceed, adjust, or delay)

**谁据此判断**　- Product Sponsor peers and executive committee · - Product Owner and Release Manager — confirm the launch plan · - Board or steering forums — investor-visible readiness signal · - Sales &amp; Marketing — alignment of external launch moves

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L52)　An explicit recommendation (proceed, adjust, or delay) is recorded.

**Accelerated MVP**　slim — a one-pager of green, yellow, red is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l477"></a>

### L477 · Artifact · visual QA report

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L477) Validate visual fidelity to design → [visual QA report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/visual-qa-report.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-6-verify)　·　[专业判断 §198](PDLC-06-Web#pdlc-s198)

**对象**　The systematic comparison of the built product against the approved visual design — spacing, typography, color, motion, states, responsive behavior — flagging drift for remediation before launch. Not pixel-perfect dogma; an evidence-based fidelity check.

**依赖**　- Visual design mockups and design specification · - Interactive prototype and design system tokens · - Implemented feature code in staging · - Accessibility audit report (often overlaps) · - Validated staging environment

**原件完成判据**　Findings per screen/component include expected vs. actual, severity, and evidence · States and breakpoints covered (loading, error, empty, responsive) are documented · Design-system deviation notes (off-palette colors, off-token spacing) are captured · Motion and interaction fidelity checks are recorded · Localization/copy-length checks (where applicable) and a remediation list with owners are included

**谁据此判断**　- Developers — fix flagged items · - Release Manager — gates launch on resolution of blocking items · - Product Owner — accepts or defers non-blocking drift · - Future designers — learn where drift tends to happen

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L68)　Findings include expected vs. actual, severity, and evidence per screen/component.

**Accelerated MVP**　optional when the MVP is utility, API, or internal-only　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l478"></a>

### L478 · Artifact · security test report

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L478) Security testing / pen test → [security test report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/security-test-report.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-6-verify)　·　Stakeholders QA/Tester

Role 卡对照　[qa-tester R](PDLC-AWS-Role-QaTester#aws-6-verify)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-6-verify)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The consolidated outcome of security testing — pen test, DAST, abuse-case exercises, control verification — against the production-like environment. Every finding has severity, owner, reproducibility, and remediation state.

**依赖**　- Security test plan · - Threat model and security control requirements · - Validated staging environment · - Vulnerability scan outcomes from Build · - Applicable regulations

**原件完成判据**　Scope, methodology, and dates of testing are stated · Findings list severity, CVSS/custom scoring, and exploitability evidence · Threat-model coverage check and control-verification outcomes tied to requirements are recorded · Remediation state per finding (fixed, accepted, deferred) is documented · Retest results after fixes are attached

**谁据此判断**　- Product Sponsor — uses it in launch-risk acceptance · - Release Manager — gates on severity-based exit criteria · - Developers — remediate findings · - Auditors — evidence of pre-launch security verification

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L60)　Retest results after fixes are attached.

**Accelerated MVP**　required when the MVP is external-facing or data-sensitive; otherwise platform scans suffice　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l479"></a>

### L479 · Artifact · resilience test results

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L479) Chaos / resilience testing → [resilience test results](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/resilience-test-results.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify)　·　Stakeholders QA/Tester

Role 卡对照　[qa-tester R](PDLC-AWS-Role-QaTester#aws-6-verify)、[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The evidence that the system behaves correctly under failure — node loss, dependency outage, network partition, slow-dep, resource exhaustion. Captures scenarios run, observed behavior, and the gaps between design expectations and tested reality.

**依赖**　- Architecture document and integration map · - Service-level objectives and DR commitments · - Validated staging environment (prod-like) · - Threat model (for adversarial failure modes) · - Runbook and deployment runbook

**原件完成判据**　Scenario list maps directly to architecture failure modes · Before/during/after signals are captured as execution evidence · Automated fallback and alert verification outcomes are recorded · Recovery-time observations are compared to targets · Defects found have remediation state, and residual risks list owner and mitigation

**谁据此判断**　- PRR sign-off artifact consumes this as a key input · - Release Manager — gates launch on resolution of blocking gaps · - Architect — updates ADRs where resilience assumptions failed · - Product Sponsor — sees residual risk for launch-risk acceptance

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L59)　Recovery-time observations are compared to targets.

**Accelerated MVP**　slim — one chaos or load scenario representing the MVP&#x27;s worst case is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l480"></a>

### L480 · Artifact · migration runbook validation

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10) · [P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L480) Data migration dress rehearsal → [migration runbook validation](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/migration-runbook-validation.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-6-verify)　·　Stakeholders Site Reliability Engineer

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-6-verify)、[site-reliability-engineer R](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify)　·　[专业判断 §165](PDLC-06-Architecture-and-Data#pdlc-s165)

**对象**　Evidence from a full dress-rehearsal of the data migration — executed end-to-end against production-scale data in a prod-like environment, timed, measured, and validated against acceptance criteria. The migration runbook annotated with real observations.

**依赖**　- Deployment runbook and data-migration plan · - Data model and integration map · - Validated staging environment with representative data · - Telemetry and monitoring per the telemetry plan · - Change-control coverage for data changes

**原件完成判据**　Rehearsal scope and data-set characterization are recorded · Step-by-step execution log with timings is captured · Correctness verification queries and their results are attached · Rollback rehearsal outcome and observed performance/resource usage are documented · Required runbook updates prior to production execution are listed

**谁据此判断**　- SRE — operates the production migration window · - Release Manager — gates launch on successful rehearsal · - Architect — validates assumptions about data shape and volume · - QA/Tester — runs post-migration functional checks against expected shape

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L54)　Rollback rehearsal outcome is documented.

**Accelerated MVP**　required when the MVP migrates data; otherwise skip　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l482"></a>

### L482 · Artifact · readiness assessment

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L482) Assess feature readiness → [readiness assessment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/readiness-assessment.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-6-verify)　·　Stakeholders Security &amp; Compliance

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-6-verify)、[security-compliance R](PDLC-AWS-Role-SecurityCompliance#aws-6-verify)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**对象**　QA&#x27;s aggregated view of feature-level readiness across the Verify campaign — functional coverage, regression state, defect posture, and outstanding risk. The QA input that rolls up into the launch-readiness assessment.

**依赖**　- Test plan and test-to-requirement coverage map · - Regression, performance, accessibility, security test results · - Triaged UAT defects · - Automated test suite state · - Control-to-test coverage map

**原件完成判据**　Feature-by-feature coverage and pass rate are reported · Open defects are listed by severity with status and owner · Test-to-requirement coverage completion is shown · Known gaps, residual risks, and retest completion after remediation are recorded · Each feature has an explicit recommendation: ready / ready with caveats / not ready

**谁据此判断**　- Launch-readiness assessment consumes this directly · - UAT/beta sign-off uses it as a gate input · - Product Owner — scope decisions on features not ready · - Release Manager — uses per-feature readiness for release composition

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L56)　Each feature has an explicit recommendation: ready / ready with caveats / not ready.

**Accelerated MVP**　slim — a DoD checklist plus a go-ahead from QA is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l485"></a>

### L485 · Artifact · performance test report

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L485) Performance / load testing → [performance test report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/performance-test-report.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-6-verify)　·　Stakeholders Site Reliability Engineer, Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-6-verify)、[qa-tester A](PDLC-AWS-Role-QaTester#aws-6-verify)、[site-reliability-engineer R](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　The outcome of load, stress, soak, and spike tests against the production-like environment — latency distributions, throughput, resource saturation, and failure-mode behavior versus the NFR and SLO targets.

**依赖**　- NFR document and service-level objectives · - Validated staging environment sized close to prod · - Telemetry and monitoring per telemetry plan · - Expected traffic forecast from PO/Sales &amp; Marketing · - Test plan and perf-test scripts

**原件完成判据**　Workload model is described with its derivation from expected production traffic · Latency percentiles are reported per critical journey · Throughput and saturation curves are included · Observed failure modes at breaking point and comparison to NFR/SLO targets are documented · Bottlenecks identified have remediation state recorded

**谁据此判断**　- Architect — validates architectural assumptions and sizing · - SRE — calibrates capacity, autoscaling, and alerting · - Release Manager — gates on NFR pass · - Product Sponsor — includes in launch-risk acceptance

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L55)　Latency percentiles are reported per critical journey, with comparison to NFR/SLO targets.

**Accelerated MVP**　slim — &quot;can it handle the MVP cohort&quot; is the test　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l486"></a>

### L486 · Artifact · accessibility audit report

本书的实践关联　[P08](PDLC-AWS-Practices#aws-p08) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L486) Accessibility testing → [accessibility audit report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/accessibility-audit-report.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-6-verify)　·　Stakeholders UI/UX Designer

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-6-verify)、[ui-ux-designer R](PDLC-AWS-Role-UiUxDesigner#aws-6-verify)　·　[专业判断 §195](PDLC-06-Protection#pdlc-s195)

**对象**　The formal accessibility audit of the built product — WCAG (or equivalent) conformance, screen-reader flows, keyboard nav, contrast, motion, and assistive-tech compatibility — with findings, severity, and remediation state.

**依赖**　- Accessibility design report from Design · - Validated staging environment · - Design specification and visual design · - Implemented feature code · - Applicable regulations (ADA, EN 301 549, etc.)

**原件完成判据**　Audit scope and conformance target (e.g., WCAG 2.2 AA) are stated · Every finding lists severity and the specific WCAG criterion · Assistive-tech coverage names screen readers and devices tested · Keyboard-only and zoom-path results are documented · Remediation state and owner are recorded per finding, with residual gaps and accessibility-statement draft captured

**谁据此判断**　- UI/UX Designer — fixes design-level defects · - Developers — fix code-level defects · - Release Manager — gates on severity-based exit criteria · - Legal/Compliance — confirms accessibility statement posture

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L47)　Every finding lists severity and the specific WCAG criterion.

**Accelerated MVP**　required when the MVP is publicly accessible; otherwise defer　·　两个导航副本均缺此项裁剪说明。

被引　[L264](PDLC-AWS-Design#aws-l264)、[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l487"></a>

### L487 · Artifact · regression test results

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10) · [P16](PDLC-AWS-Practices#aws-p16) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L487) Regression testing → [regression test results](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/regression-test-results.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-6-verify)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　Full-regression-suite execution against the release candidate in a production-like environment — pass/fail, trend, flakiness, and any regressions introduced by late-Build or Verify-phase fixes.

**依赖**　- Automated test suite and test plan · - Validated staging environment · - Merged release candidate · - Triaged UAT defects that spawned late fixes · - Test-to-requirement coverage map

**原件完成判据**　Suite was executed against the exact release candidate and the build ID is recorded · Pass/fail is reported by test area with trend · Regressions introduced during the Verify window list owner and state · Flake isolation and quarantine decisions are documented · Coverage verification confirms every acceptance criterion was reached, with evidence artifacts (logs, screenshots, traces) attached

**谁据此判断**　- Readiness assessment aggregates these results · - Release Manager — gates on regression stability · - Developers — work regressions introduced during Verify · - Product Owner — sees per-feature regression posture

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L58)　Coverage verification confirms every acceptance criterion was reached.

**Accelerated MVP**　required — the test suite has to pass　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l488"></a>

### L488 · Artifact · validated staging environment

本书的实践关联　[P16](PDLC-AWS-Practices#aws-p16) · [P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L488) Staging deployment &amp; smoke tests → [validated staging environment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/validated-staging-environment.md)　·　主责 [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-6-verify)　·　Stakeholders QA/Tester

Role 卡对照　[qa-tester R](PDLC-AWS-Role-QaTester#aws-6-verify)、[release-manager A](PDLC-AWS-Role-ReleaseManager#aws-6-verify)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**对象**　A staging environment running the release candidate, confirmed via smoke tests to be operationally equivalent to the intended production state. Data, integrations, dependencies, and monitoring all live and behaving.

**依赖**　- Provisioned environments and working CI/CD pipeline · - Stable build/deploy pipeline · - Integration map · - Test data strategy from test plan · - Migration runbook validation (for data steps)

**原件完成判据**　Release candidate is deployed with build identifiers recorded · Configuration diff vs. the production target is captured · Integration endpoints are connected and verified · Smoke test suite outcome and representative data load are documented · Monitoring and alerting are active and wired to the correct channels

**谁据此判断**　- QA/Tester — runs campaigns against this env · - SRE — tests monitoring and alert wiring · - Security — runs pen-test and DAST here · - Stakeholders — conduct UAT here

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L64)　Monitoring and alerting are active and wired to the correct channels.

**Accelerated MVP**　required — the MVP has to survive a real deploy before prod　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l489"></a>

### L489 · Artifact · stable build/deploy pipeline

本书的实践关联　[P16](PDLC-AWS-Practices#aws-p16) · [P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L489) Troubleshoot build &amp; deploy activities → [stable build/deploy pipeline](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/stable-build-deploy-pipeline.md)　·　主责 [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[release-manager A](PDLC-AWS-Role-ReleaseManager#aws-6-verify)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**对象**　Evidence that the production deploy path — pipeline stages, artifact promotion, infrastructure changes, migration steps — is reliable under Verify-era load and can execute the launch deploy without novel surprises.

**依赖**　- Working CI/CD pipeline from Plan · - Changelog review process and pipeline security controls · - Validated staging environment · - Deployment runbook · - Migration runbook validation

**原件完成判据**　Recent pipeline run stability is reported (success rate, mean duration, anomalies) · Promotion gate verification confirms security, regression, and PRR evidence is captured · Rollback path has been rehearsed end-to-end with timings recorded · Release-candidate build reproducibility is demonstrated · Pipeline incident log, fix summary, and launch-window owners/on-call plan are documented

**谁据此判断**　- PRR sign-off artifact uses this as a key input · - Production validation in Launch will run against this pipeline · - SRE — operates the pipeline on launch day · - Architect — validates supply-chain controls held under change velocity

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L61)　Rollback path has been rehearsed end-to-end with timings recorded.

**Accelerated MVP**　required — repeatable deploys matter from day one　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l490"></a>

### L490 · Artifact · verified docs

本书的实践关联　[P23](PDLC-AWS-Practices#aws-p23)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L490) Documentation review → [verified docs](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/verified-docs.md)　·　主责 [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-6-verify)　·　Stakeholders QA/Tester

Role 卡对照　[qa-tester R](PDLC-AWS-Role-QaTester#aws-6-verify)、[technical-writer A](PDLC-AWS-Role-TechnicalWriter#aws-6-verify)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　Technical documentation — user guides, reference, tutorials, release notes drafts, support playbooks, in-product copy — reviewed for accuracy against the as-built product and proven by walking through each flow. Not style review; correctness review.

**依赖**　- Feature documentation and user guides drafts · - Generated API docs · - Design specification for UI-copy alignment · - Validated staging environment · - Release notes draft

**原件完成判据**　Doc inventory lists review status per piece · Walk-through evidence (screenshots, steps, observed results) is attached · Defects found (incorrect UI text, broken flows, stale references) are listed · In-product copy and error-message review outcomes are recorded · Localization status is recorded where applicable, with remediation list and owner per defect

**谁据此判断**　- Launch-readiness assessment — docs readiness is a dimension · - Customer Support — consumes verified docs into the KB · - Sales &amp; Marketing — uses accurate docs in collateral and demos · - Developers — fix product defects that docs surface

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L65)　Defects found (incorrect UI text, broken flows, stale references) are listed.

**Accelerated MVP**　slim — a README plus a short user note is enough for an MVP　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l491"></a>

### L491 · Artifact · UAT coordination &amp; results

本书的实践关联　[P18](PDLC-AWS-Practices#aws-p18)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L491) UAT coordination with business users → [UAT coordination &amp; results](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/uat-coordination-results.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-6-verify)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　The BA&#x27;s run of UAT with business users — planning, scenario coverage, session logs, findings, and the structured outcome that feeds UAT/beta sign-off. Evidence that real users, not just QA, validated the product against intent.

**依赖**　- Testable acceptance criteria and traceability matrix · - Benefits plan and KPI definitions · - Validated staging environment and test data · - Support process model · - Recruited UAT cohort

**原件完成判据**　UAT scope and participant roster are documented · Scenario catalog is tied to benefits and KPIs · Session logs, issues raised, and observations are recorded · Decisions on in/out-of-scope findings and process-change items for operate teams are captured · Sign-off status is recorded by participant segment

**谁据此判断**　- UAT/beta sign-off artifact consumes these results · - Product Owner — scope decisions on UAT-flagged items · - Customer Support and Sales &amp; Marketing — understand real-user confusion points · - Tech Writer — refines docs based on confusion observed

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L63)　Sign-off status is recorded by participant segment.

**Accelerated MVP**　optional when beta users self-serve　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l492"></a>

### L492 · Artifact · recruited UAT cohort

本书的实践关联　[P18](PDLC-AWS-Practices#aws-p18)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L492) Recruit &amp; onboard UAT / beta users → [recruited UAT cohort](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/recruited-uat-cohort.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-6-verify)　·　Stakeholders Sales &amp; Marketing

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-6-verify)、[sales-marketing R](PDLC-AWS-Role-SalesMarketing#aws-6-verify)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　The identified, agreed, and onboarded set of users participating in UAT and beta — with their profile mix, agreements signed, access provisioned, and onboarding complete. Customer Support leads the recruit; Sales &amp; Marketing often brings the accounts.

**依赖**　- Approved launch cohort direction from Sponsor/PO · - User personas and affected-audiences list · - Customer Support process model · - Legal approval for beta participation terms · - Sales &amp; Marketing account coordination

**原件完成判据**　Cohort roster shows segment/persona mix · Legal agreements (beta terms, NDA, data handling) are signed · Access and provisioning status is recorded per participant · Onboarding completion evidence (training, docs, channel invites) is attached · Expectations-setting summary and escalation channels/support coverage for beta issues are documented

**谁据此判断**　- Business Analyst — plans UAT coordination with this cohort · - Customer Support — covers their issues during the window · - Sales &amp; Marketing — nurtures beta users as launch-day references · - Product Owner — weighs cohort feedback in scope decisions

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L57)　Legal agreements (beta terms, NDA, data handling) are signed.

**Accelerated MVP**　optional when the MVP audience is pre-defined　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l493"></a>

### L493 · Artifact · triaged UAT defects

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17) · [P18](PDLC-AWS-Practices#aws-p18)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L493) UAT defect triage → [triaged UAT defects](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/triaged-uat-defects.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-6-verify)　·　Stakeholders Developer

Role 卡对照　[developer R](PDLC-AWS-Role-Developer#aws-6-verify)、[qa-tester A](PDLC-AWS-Role-QaTester#aws-6-verify)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　The defect queue from UAT and beta sessions — each finding triaged for severity, reproducibility, scope disposition (fix now, fix post-launch, won&#x27;t fix), and owner. The operational artifact of running UAT.

**依赖**　- UAT coordination &amp; results · - Test plan severity rubric · - Triaged vulnerabilities (for security-flavored findings) · - Integration test results for duplicates · - Product Owner priority input on scope calls

**原件完成判据**　Each finding includes description, steps, environment, and severity · Reproducibility state and attached evidence are recorded · Disposition (fix, defer, accept, won&#x27;t-fix) is stated with rationale · Owner and target fix date are listed for in-scope items · Retest status after fix and links to backlog items for deferred defects are captured

**谁据此判断**　- Developers — fix assigned defects · - Release Manager — uses severity distribution as a gate input · - Product Owner — weighs scope trade-offs · - Business Analyst — updates benefits/assumption log where defects change value

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L62)　Disposition (fix, defer, accept, won&#x27;t-fix) is stated with rationale.

**Accelerated MVP**　slim — an open-bug list with priorities is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l494"></a>

### L494 · Artifact · benefits-readiness report

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L494) Benefits-readiness assessment → [benefits-readiness report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/benefits-readiness-report.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-6-verify)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　Pre-launch check on whether the mechanics for realizing and measuring benefits are live — KPI telemetry wired, baselines captured, attribution method agreed, data owners named, and review cadence scheduled. Not the benefits themselves; the capability to track them.

**依赖**　- Benefits plan and approved benefits plan · - KPI definitions and verified KPI telemetry · - Telemetry plan and connected KPI data pipeline (plans) · - Pre-launch metrics baseline (if already captured) · - Data owner agreements

**原件完成判据**　Each benefit has a readiness state (KPI wired, baseline captured, reviews scheduled) · Evidence of KPI telemetry emission is attached · Pre-launch baseline values are captured · Attribution method is confirmed with Finance and the named data owner · Gaps with mitigation plan and an Operate cadence plan are documented

**谁据此判断**　- Product Sponsor — confirms before approving launch · - Project Manager — closes out Verify-phase coordination · - Business Analyst — owns the execution into Operate · - Finance — confirms attribution and measurement method

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L50)　Pre-launch baseline values are captured.

**Accelerated MVP**　optional when benefits are measured live in Operate　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l495"></a>

### L495 · Artifact · verified KPI telemetry

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L495) Verify KPI telemetry emission → [verified KPI telemetry](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/verified-kpi-telemetry.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify)　·　Stakeholders Developer

Role 卡对照　[developer R](PDLC-AWS-Role-Developer#aws-6-verify)、[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-6-verify)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　Evidence that every KPI-critical event, metric, or log is emitting correctly in staging, with the right shape, cardinality, and pipeline path — end-to-end from product code to the analytics sink. Not &quot;logs exist&quot;; &quot;KPI can be computed.&quot;

**依赖**　- Telemetry plan and KPI definitions · - Instrumented code from Build · - Validated staging environment · - Data model and privacy/classification rules · - Benefits plan (which KPIs matter most)

**原件完成判据**　Every KPI has an emission check comparing expected vs. observed event shape · Pipeline path is confirmed end-to-end (emit → collect → transform → store) · Sampling and retention behavior are validated · PII/classification handling is verified · Volume and cost sanity-check at representative load is captured, with defects and remediation state documented

**谁据此判断**　- Benefits-readiness report consumes this directly · - Business Analyst — confirms dashboards can be built off this data · - PRR sign-off — telemetry is a reliability prerequisite · - Architect — validates telemetry architecture held under test load

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L66)　Every KPI has an emission check comparing expected vs. observed event shape.

**Accelerated MVP**　required — MVP evaluation depends on it　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l496"></a>

### L496 · Artifact · architecture validation report

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L496) Architecture validation in verify env → [architecture validation report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/architecture-validation-report.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-6-verify)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The Architect&#x27;s confirmation that the as-built, as-deployed system matches the approved architecture — components, integrations, NFR posture, data model — as validated in the Verify environment under realistic load and failure scenarios.

**依赖**　- Architecture document, integration map, and ADRs · - Performance, resilience, and security test reports · - Conformance findings from Build · - Validated staging environment · - Verified KPI telemetry

**原件完成判据**　Component-by-component conformance is documented against the architecture document · Integration-point verification references the integration map · NFR attainment is supported by measured evidence (perf, scale, availability, security) · Data model and schema confirmation is captured · Deviations from ADRs list accepted-risk status, and required pre-launch remediation items are identified

**谁据此判断**　- PRR sign-off — architectural fitness is a key input · - Launch-readiness assessment — Sponsor-facing summary · - Architect peers and chief architect — portfolio posture · - Developers — own remediation items

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L49)　NFR attainment is supported by measured evidence (perf, scale, availability, security).

**Accelerated MVP**　optional when the squad is its own architecture reviewer　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l497"></a>

### L497 · Artifact · architectural risk report

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L497) Architectural risk assessment → [architectural risk report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/architectural-risk-report.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-6-verify)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The Architect&#x27;s honest inventory of residual architectural risk at the cusp of launch — areas where the architecture is working but strained, known technical debt that amplifies incidents, and the &quot;we got lucky&quot; patterns that should be watched.

**依赖**　- Architecture validation report · - Performance and resilience test results · - Conformance findings from Build · - Incident-response plan · - Enabler backlog and tech-debt signals

**原件完成判据**　Residual risks are inventoried with description and context · Each risk has a blast-radius and probability score · Mitigation, contingency plans, and watch conditions (with alert tie-ins) are recorded per risk · Remediation backlog for Iterate/post-launch is listed · Dependencies on external teams or vendors are identified

**谁据此判断**　- Approved known-issues &amp; risk acceptance outcome consumes this · - Product Sponsor — weighs residuals in launch-risk acceptance · - SRE — feeds into monitoring and runbooks · - Product Owner — prioritizes follow-on remediation in Iterate

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L48)　Each risk has a blast-radius and probability score.

**Accelerated MVP**　optional when risks are in the risk register already　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l498"></a>

### L498 · Artifact · verify execution plan

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L498) Verify-phase coordination → [verify execution plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/verify-execution-plan.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-6-verify)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The PM&#x27;s sequenced plan for the Verify phase — which test campaigns run when, environment contention, defect-fix windows, readiness checkpoint dates, and the path to launch-date commitment. Coordinates many roles whose work overlaps tightly.

**依赖**　- Test plan, security test plan, and NFR document · - Baselined schedule and iteration plan · - Validated staging environment availability · - Provisioned environments · - Dependencies on external teams or vendors

**原件完成判据**　Campaign calendar covers functional, perf, security, UAT, a11y, and resilience · Environment allocation and contention plan are documented · Defect-fix windows and retest cycles are scheduled · Readiness checkpoint dates (readiness assessment, PRR, compliance go/no-go) and go/no-go and launch-date decision checkpoints are calendared · Owners per activity and escalation paths are named

**谁据此判断**　- All Verify-phase role owners — execute to it · - Release Manager — coordinates release-window from its output · - Product Sponsor — sees path-to-launch clarity · - Business Analyst — plans UAT coordination in context

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L67)　Go/no-go and launch-date decision checkpoints are calendared.

**Accelerated MVP**　slim — a checklist of what gets tested when is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l499"></a>

### L499 · Artifact · launch-readiness status pack

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P28](PDLC-AWS-Practices#aws-p28) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L499) Launch-readiness status reporting → [launch-readiness status pack](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/launch-readiness-status-pack.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-6-verify)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**谁编发，谁使用。** [阶段概述](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L13)把同名包列在 Release Manager 一侧。就本件的编发责任，本书采用单件卡及[项目管理分工](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/project-manager.md#L8)的细分口径。Project Manager 定期汇编并发布各项进展、待签事项和阻碍。[Release Manager](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/release-manager.md#L32) 取用这份包，跟踪能否承诺发布窗口。若一项签认仍待取得，包可以准确报告这一事实，使用者不能把它读成已经签认。

**这份包改变谁的判断。** Product Sponsor 用 L499 等证据形成 [L472 就绪评估](#aws-l472)，说明是否建议继续、调整或延后。进入 Launch 时，Project Manager 为 [L546 决策包](PDLC-AWS-Launch#aws-l546) 汇齐本次评议所需的依据。[L547 放行决定](PDLC-AWS-Launch#aws-l547) 才记录有权者的选择及条件。评估给出积极建议时，决定者仍可因未解决的风险不予放行。

**对象**　The rolled-up readiness pack the PM publishes on cadence through Verify — campaign progress, sign-offs landed and pending, top issues and defects, and the call-out for each role&#x27;s blocking items. Feeds the Sponsor&#x27;s launch-readiness assessment.

**依赖**　- Readiness assessment, security test report, performance test report · - PRR sign-off and compliance go/no-go state · - UAT/beta sign-off status · - Triaged UAT defects and regression test results · - Verify execution plan

**原件完成判据**　Readiness RAG is reported per dimension (functional, perf, sec, ops, docs, GTM, support) · Sign-off tracker shows owners and dates for each gate · Top defects and risks are listed with owners · Decision checkpoint dates and expected deliverables at each are documented · Per-role asks for the cycle and an overall recommendation with launch-date confidence are stated

**谁据此判断**　- Product Sponsor — uses it to prep executive and board briefings · - Role leads — see what&#x27;s blocking whom · - Release Manager — tracks path to launch-window commitment · - Adjacent PMs — coordinate cross-initiative launch impact

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L53)　Sign-off tracker shows owners and dates for each gate.

**Accelerated MVP**　optional when there is no governance audience　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)

<a name="aws-l500"></a>

### L500 · Artifact · defect status &amp; triage cadence

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L500) Issue / defect governance → [defect status &amp; triage cadence](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/defect-status-triage-cadence.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-6-verify)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-6-verify)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The governance cadence for defect management through Verify — how often triage runs, who chairs, decision rights, severity calibration, and the reporting that keeps the defect pipeline healthy during the highest-volume window of the initiative.

**依赖**　- Test plan severity rubric · - Triaged UAT defects and regression results · - Triaged vulnerabilities · - Readiness assessment · - Change-control escalation policy

**原件完成判据**　Triage meeting cadence and chair are named · Severity rubric and escalation rules are defined · Decision rights (fix-now, defer, accept) are assigned by role, with SLA by severity · Queue health metrics (inflow, close rate, aging) are specified · Escape policy for launch known-issues is documented

**谁据此判断**　- QA/Tester and Developers — operate within the cadence · - Release Manager — uses queue health as a readiness signal · - Product Owner — aligns scope decisions with triage output · - Security &amp; Compliance — routes vulnerabilities through a compatible rubric

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/README.md#L51)　Decision rights (fix-now, defer, accept) are assigned by role.

**Accelerated MVP**　slim — a shared bug board is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L476](PDLC-AWS-Verify#aws-l476)、[L481](PDLC-AWS-Verify#aws-l481)、[L483](PDLC-AWS-Verify#aws-l483)、[L484](PDLC-AWS-Verify#aws-l484)
