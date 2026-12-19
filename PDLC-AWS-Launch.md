# Launch（发布）· 许可实际影响了哪些人和入口？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md)　·　[回到本书的判断](PDLC-07-Operations#pdlc-s245)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

把决定与执行分开，保留所指批次、可撤回点和现场结果。窗口稳定不能覆盖尚未切换的人群。

**近邻反证**　同一放行决定下某入口仍通旧版，不能称该群体已取得新能力。

**可对读的原项**　[L546 go/no-go decision package](PDLC-AWS-Launch#aws-l546) → [L547 go/no-go decision](PDLC-AWS-Launch#aws-l547) → [L551 released product in production](PDLC-AWS-Launch#aws-l551) → [L552 production validation](PDLC-AWS-Launch#aws-l552) → [L539 continue/rollback decision](PDLC-AWS-Launch#aws-l539) → [L553 stabilized launch window](PDLC-AWS-Launch#aws-l553)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　原件要求决策包、合规和生产就绪。Product Owner 主责 go/no-go；Release Manager 组织真实部署及稳定窗口，QA、SRE 从真实端取证，Sponsor 主责继续或回退取舍。Architect 的迁移可逆判断不是现场回退许可。放行决定、部署的实际走向与用户能否使用，要分别取证。如果账单候选测对但正式入口仍走旧费率，保留部署事实，撤回“按规费率已真实提供”的判断；有害扣款单独处置。

**原阶段意图**　Launch goes live. The product ships to its first real customers, teams get enabled, markets get notified, and the team stays in command of the launch window until the service stabilizes. Baseline metrics are captured so Iterate can measure lift against the business case. · Launch is executed by the Release Manager (deploy, release notes, post-deploy smoke tests, launch war room / hypercare) alongside the SRE (live ops, monitoring, launch signals). The Product Sponsor runs the board and internal launch briefings, watches real-time metrics, holds rollback authority, engages analysts/press, and recognizes the team. The Product Owner owns the go/no-go decision with the Release Manager. Security &amp; Compliance signs off on legal and compliance. The Technical Writer publishes feature documentation and user guides. Sales &amp; Marketing executes the marketing push, launch event, pricing &amp; packaging decision, enablement, customer communications, and the sales process cutover. Customer Support executes the support process cutover. The Business Analyst sets up the live launch KPI dashboard and rolls out process changes to impacted teams. The Architect reviews rollback safety and monitors architectural launch signals. The Project Manager runs the launch day command center, executes launch comms, and coordinates the stage gate. The Developer publishes sample data, demos, and wires KPI events. · Launch ends when the product is live, the go/no-go decision has executed, hypercare stabilizes the service, and baseline metrics are captured. The team shifts into Operate.

[L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)　卡头以 Product Owner 为 Primary owner，卡文又指出 Sponsor、Product Owner、Release Manager 共同承担。保留两处口径。本地须另取有效决定，集齐放行包仍可被拒绝。

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-7-launch) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-7-launch) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-7-launch) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-7-launch) · [Architect](PDLC-AWS-Role-Architect#aws-7-launch) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-7-launch) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-7-launch) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-7-launch) · [Developer](PDLC-AWS-Role-Developer#aws-7-launch) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-7-launch) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-7-launch) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-7-launch) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-7-launch) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-7-launch)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§088](PDLC-03-Discovery-and-Definition#pdlc-s088)　接触、可达、采用和续用分开观察。对外承诺还要核具体合同权和交付责任。 [L536 board/investor launch narrative](PDLC-AWS-Launch#aws-l536)、[L537 internal launch announcement](PDLC-AWS-Launch#aws-l537)、[L540 analyst/press coverage](PDLC-AWS-Launch#aws-l540)、[L541 recognized team &amp; captured wins](PDLC-AWS-Launch#aws-l541)、[L556 marketing collateral](PDLC-AWS-Launch#aws-l556)、[L557 launch announcement](PDLC-AWS-Launch#aws-l557)、[L558 pricing &amp; packaging plan](PDLC-AWS-Launch#aws-l558)、[L559 trained sales &amp; support teams](PDLC-AWS-Launch#aws-l559)、[L560 launch announcement emails/notices](PDLC-AWS-Launch#aws-l560)、[L561 demo assets](PDLC-AWS-Launch#aws-l561)、[L564 rolled-out process changes](PDLC-AWS-Launch#aws-l564)、[L566 live sales processes](PDLC-AWS-Launch#aws-l566)

- [§055](PDLC-03-Phases#pdlc-s055)　核对基线、变化、剩余补救时间和实际承接。通报送达不表示阻碍已经解除。 [L538 live launch-day status](PDLC-AWS-Launch#aws-l538)、[L544 launch run-of-show](PDLC-AWS-Launch#aws-l544)、[L545 executed launch comms](PDLC-AWS-Launch#aws-l545)

- [§182](PDLC-06-Quality-and-Reliability#pdlc-s182)　从最迟可恢复点倒查能否及时接管。计划、演练与现场恢复针对不同证据，撤回实现不消除既有影响。 [L539 continue/rollback decision](PDLC-AWS-Launch#aws-l539)、[L542 rollback safety sign-off](PDLC-AWS-Launch#aws-l542)

- [§158](PDLC-06-Architecture-and-Data#pdlc-s158)　设计假设要回到运行组合。接口相同仍可能语义变更，局部可行性不能推出受支持路径成立。 [L543 architectural launch signals](PDLC-AWS-Launch#aws-l543)

- [§142](PDLC-05-Decisions#pdlc-s142)　确认准备、许可、实际部署与运行接手分别由谁证明。即使同一批放行，也要分入口核对真实生效。 [L546 go/no-go decision package](PDLC-AWS-Launch#aws-l546)、[L551 released product in production](PDLC-AWS-Launch#aws-l551)、[L552 production validation](PDLC-AWS-Launch#aws-l552)、[L553 stabilized launch window](PDLC-AWS-Launch#aws-l553)

- [§139](PDLC-05-Decisions#pdlc-s139)　追到决定人、对象、所附条件与生效范围。共同参与和报告主责不能自动授予每位参加者批准权。 [L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)

- [§185](PDLC-06-Protection#pdlc-s185)　从资料流向确定义务、例外决定者及有效期。审查结论只随受审用途走，数据变更要查新增暴露。 [L548 legal approval](PDLC-AWS-Launch#aws-l548)

- [§238](PDLC-07-Operations#pdlc-s238)　先认清观察单位、分母、缺失与反事实。采集通路可用不说明用户受益，结果变化也可能来自覆盖改变。 [L549 pre-launch metrics baseline](PDLC-AWS-Launch#aws-l549)、[L562 live launch KPI dashboard](PDLC-AWS-Launch#aws-l562)、[L563 connected KPI data pipeline](PDLC-AWS-Launch#aws-l563)

- [§068](PDLC-03-Roles#pdlc-s068)　指明适用版本与真正受影响者。说明可读、获得答复、拿到结果及本人反馈须分别举证。 [L550 release notes](PDLC-AWS-Launch#aws-l550)、[L554 feature documentation](PDLC-AWS-Launch#aws-l554)、[L555 user guides](PDLC-AWS-Launch#aws-l555)、[L565 live support processes](PDLC-AWS-Launch#aws-l565)

## Outcome · 需要成立的结果（9）

<a name="aws-l538"></a>

### L538 · Outcome · live launch-day status

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L538) Real-time launch metrics monitoring → [live launch-day status](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/live-launch-day-status.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**用途与限制**　投放窗口内关键运行证据可实时读到；被观察的信号及缺失范围可能不同于实际受影响者。

**对象**　Real-time metrics and health signals visible to the Sponsor and launch team during the go-live window.

**进入条件**　- KPI dashboard wired · - Telemetry verified in Verify

**原件完成判据**　Connected KPI dashboard is live and visible to the Sponsor and launch team. · Operational health view shows SLOs, errors, and latency in real time. · Customer adoption signal view is accessible during the go-live window.

**出口信号**　The team can make live decisions rather than relying on post-hoc analysis.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L73)　Connected KPI dashboard is live and visible to the Sponsor and launch team.

**Accelerated MVP**　required — someone has to watch it go out　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

<a name="aws-l539"></a>

### L539 · Outcome · continue/rollback decision

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P21](PDLC-AWS-Practices#aws-p21) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L539) Launch rollback decision authority → [continue/rollback decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/continue-rollback-decision.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　Stakeholders Release Manager

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-7-launch)、[release-manager R](PDLC-AWS-Role-ReleaseManager#aws-7-launch)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**用途与限制**　依据实际投放信号作继续或回退取舍；回退命令发出、实际恢复和既有影响处理应分别核验。

**对象**　A live decision, owned by the Sponsor and Release Manager, made during or immediately after deployment: continue the rollout or roll back.

**进入条件**　- Deploy executed · - Real-time launch metrics visible · - Rollback runbook tested

**原件完成判据**　Decision is recorded with timestamp and the trigger signals that drove it. · Communication issued to teams and customers is captured or linked. · Follow-up actions for rollforward or recovery are assigned to named owners.

**出口信号**　The product either moves into hypercare or rollback, with no ambiguity in between.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L69)　Decision is recorded with timestamp and the trigger signals that drove it.

**Accelerated MVP**　required — even the accelerated path needs a fallback call　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

<a name="aws-l541"></a>

### L541 · Outcome · recognized team &amp; captured wins

本书的实践关联　[P30](PDLC-AWS-Practices#aws-p30)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L541) Team recognition &amp; celebration → [recognized team &amp; captured wins](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/recognized-team-captured-wins.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**用途与限制**　确认有效贡献及保留可复用经验，不把一次顺利包装为方法普遍有效。

**对象**　Explicit, Sponsor-led recognition of the team&#x27;s contribution and capture of what went well for future reuse.

**进入条件**　- Launch executed

**原件完成判据**　Recognition artifact (email, ceremony, or award) is produced and delivered. · Brief capture of what worked is written down for reuse on future launches. · Contributing teams and individuals are explicitly named in the recognition.

**出口信号**　The team moves into Operate and the next cycle with morale intact.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L75)　Recognition artifact is produced and delivered, with contributors named.

**Accelerated MVP**　optional when the squad celebrates in-squad　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

<a name="aws-l542"></a>

### L542 · Outcome · rollback safety sign-off

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10) · [P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L542) Architectural rollback safety review → [rollback safety sign-off](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/rollback-safety-sign-off.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-7-launch)　·　Stakeholders 

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-7-launch)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**用途与限制**　对同版数据、在途义务及下游影响核回退是否会造成破坏；还需验证真实恢复能力。

**对象**　The Architect&#x27;s sign-off that a rollback, if needed, will not corrupt data, break downstream systems, or create irreversible state.

**进入条件**　- Migration dress rehearsal complete · - Rollback runbook tested

**原件完成判据**　Rollback scenarios are validated end-to-end with results recorded. · Data-migration reversibility is attested by the Architect in writing. · Any non-reversible changes are named with an accompanying mitigation.

**出口信号**　The Sponsor can exercise rollback authority without uncertainty.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L76)　Data-migration reversibility is attested by the Architect in writing.

**Accelerated MVP**　required — rollback is a first-iteration safety net　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

<a name="aws-l546"></a>

### L546 · Outcome · go/no-go decision package

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L546) Launch stage-gate coordination → [go/no-go decision package](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/go-no-go-decision-package.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-7-launch)　·　Stakeholders 

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-7-launch)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**用途与限制**　Project Manager 汇集同一候选的就绪、遗留、风险和回退依据，供有权者作决定。这里的 Outcome 是材料已足供评议。它以 [L499 状态包](PDLC-AWS-Verify#aws-l499) 就绪等为进入条件，不能替代 [L547 放行决定](#aws-l547)。

**对象**　The PM-assembled package that the go/no-go meeting reviews: status, readiness evidence, known issues, risk posture, rollback plan.

**进入条件**　- Verify phase complete · - Launch-readiness status pack ready

**原件完成判据**　Readiness summary enumerates open items with owners. · Risk posture is documented alongside the mitigation for each risk. · Support, ops, and comms readiness attestations are captured from each function.

**出口信号**　The go/no-go meeting can make a crisp decision.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L70)　Support, ops, and comms readiness attestations are captured from each function.

**Accelerated MVP**　optional when the go-no-go is a PO and tech-lead conversation　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

<a name="aws-l547"></a>

### L547 · Outcome · go/no-go decision

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P26](PDLC-AWS-Practices#aws-p26) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L547) Launch readiness review / go-no-go → [go/no-go decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/go-no-go-decision.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-7-launch)　·　Stakeholders Release Manager, Product Sponsor

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-7-launch)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-7-launch)、[release-manager R](PDLC-AWS-Role-ReleaseManager#aws-7-launch)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　决定值是 **go（放行）、no-go（不放行）或 conditional（附条件）**。出口信号记载部署实际执行、延后或取消。二者没有固定的一一对应关系。即使已放行，部署也可能因窗口变化而延后。附条件决定还要查清条件满足即生效，还是只允许重新提交。即使部署完成，也须在指定人群的实际入口证明已经开放。

**对象**　The final decision — go, no-go, or conditional — on whether to execute the launch. Owned by Sponsor, PO, and Release Manager.

**进入条件**　- Decision package complete · - Compliance go/no-go and PRR sign-off in hand

**原件完成判据**　Decision is recorded with its rationale. · Conditions or caveats attached to the decision are written down. · Communications triggered by each outcome are specified.

**出口信号**　Deploy executes, slips, or cancels — explicitly.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L71)　Decision is recorded with its rationale.

**Accelerated MVP**　required — the explicit call to ship is needed　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

<a name="aws-l548"></a>

### L548 · Outcome · legal approval

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L548) Legal &amp; compliance final sign-off → [legal approval](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/legal-approval.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-7-launch)　·　Stakeholders Product Owner

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-7-launch)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-7-launch)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**用途与限制**　具备法律专业授权的主体就特定投放范围确认适用义务；相关资料仍不足以作全面法律结论。

**对象**　Legal and Security &amp; Compliance&#x27;s final written approval that the product meets legal, regulatory, and contractual obligations at launch.

**进入条件**　- Compliance readiness review complete · - Pricing &amp; packaging decided

**原件完成判据**　Approval scope and limitations are stated explicitly. · Every launch-blocking item is listed with its resolution status. · Open legal items name owners and deadlines.

**出口信号**　The product can be sold and used without legal surprise.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L72)　Every launch-blocking item is listed with its resolution status.

**Accelerated MVP**　required when regulated or contracted; otherwise skip　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

<a name="aws-l553"></a>

### L553 · Outcome · stabilized launch window

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P20](PDLC-AWS-Practices#aws-p20) · [P21](PDLC-AWS-Practices#aws-p21)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L553) Launch war room / hypercare → [stabilized launch window](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/stabilized-launch-window.md)　·　主责 [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-7-launch)　·　Stakeholders Site Reliability Engineer

Role 卡对照　[release-manager A](PDLC-AWS-Role-ReleaseManager#aws-7-launch)、[site-reliability-engineer R](PDLC-AWS-Role-SiteReliabilityEngineer#aws-7-launch)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**用途与限制**　实地信号支持逐步解除投放加强值守；应有接续方和残余问题处理。

**对象**　The product is live and operating within expected bounds; the hypercare team stands down gradually as signals stabilize.

**进入条件**　- Deploy executed · - Hypercare team engaged · - Launch-day monitoring in place

**原件完成判据**　SLO performance across the launch window is captured against target. · Incident summary lists each incident with severity and resolution status. · Transition-to-steady-state criteria are documented and confirmed met.

**出口信号**　Operate becomes the home phase; hypercare wraps.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L77)　Transition-to-steady-state criteria are documented and confirmed met.

**Accelerated MVP**　slim — a short hypercare window with an on-call person is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

<a name="aws-l562"></a>

### L562 · Outcome · live launch KPI dashboard

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L562) Launch KPI dashboard setup → [live launch KPI dashboard](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/live-launch-kpi-dashboard.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-7-launch)　·　Stakeholders 

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-7-launch)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**用途与限制**　正式环境的收益指标有有效定义、数据与访问入口；看板绿灯不能代替人实际取到结果。

**对象**　The actual live dashboard that shows the product&#x27;s success metrics in production from launch day forward.

**进入条件**　- KPI definitions approved · - Telemetry emitted and verified · - Data pipeline wired

**原件完成判据**　Every KPI from the approved KPI definitions is rendered live on the dashboard. · Segmentation by cohort is available wherever the KPI definition calls for it. · Pre-launch baseline snapshot is displayed alongside the live value for comparison.

**出口信号**　Anyone in the org can see whether the launch is succeeding.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L74)　Every KPI from the approved KPI definitions is rendered live on the dashboard.

**Accelerated MVP**　required — MVP evaluation happens here　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L543](PDLC-AWS-Launch#aws-l543)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L549](PDLC-AWS-Launch#aws-l549)、[L550](PDLC-AWS-Launch#aws-l550)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L563](PDLC-AWS-Launch#aws-l563)、[L564](PDLC-AWS-Launch#aws-l564)、[L565](PDLC-AWS-Launch#aws-l565)、[L566](PDLC-AWS-Launch#aws-l566)

## Artifact · 可供检验的成果（22）

<a name="aws-l536"></a>

### L536 · Artifact · board/investor launch narrative

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L536) Board / investor launch briefing → [board/investor launch narrative](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/board-investor-launch-narrative.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The narrative the Sponsor delivers to the board, investors, or executive committee at launch — what shipped, why it matters to the portfolio, and what performance to expect over the next one to four quarters. It frames the bet in strategic terms, not feature terms.

**依赖**　- Approved business case and any in-flight reforecast · - Pre-launch metrics baseline and launch KPI dashboard design · - Go/no-go decision and rollback safety sign-off · - Pricing &amp; packaging plan and GTM readiness from Sales &amp; Marketing · - Executive-level talking points from Product Owner

**原件完成判据**　Thesis restatement names the problem, the bet, and the strategic fit in plain language. · Launch scope summary separates what is live, what is deferred, and what is next. · KPIs to watch are listed with the cadence of future board updates. · Commercial model, pricing, and ramp expectations are stated with reference to business-case assumptions. · Top risks and mitigations — including rollback posture — are documented.

**谁据此判断**　- Board members and investors — approve continued investment posture · - CEO and executive peers — align messaging across the portfolio · - Product Owner and Sales &amp; Marketing — borrow the language for downstream comms · - Finance — reconcile narrative against forecast and budget

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L49)　Top risks and mitigations — including rollback posture — are documented.

**Accelerated MVP**　optional when the MVP is not a board event　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l537"></a>

### L537 · Artifact · internal launch announcement

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L537) Internal all-hands launch communication → [internal launch announcement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/internal-launch-announcement.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The Sponsor&#x27;s all-hands message announcing launch to the company: what shipped, who built it, why it matters, and what every team should do next. It is equal parts recognition, alignment, and call-to-action.

**依赖**　- Released product in production and production validation result · - Release notes and marketing collateral · - Trained sales &amp; support teams confirmation · - Launch run-of-show from Project Manager · - Board/investor launch narrative for message consistency

**原件完成判据**　Plain-language summary names what is now live and the audiences it serves. · Teams and individuals who delivered the launch are named in the recognition section. · Each affected function has a stated action to take starting today. · Links to customer-facing assets, release notes, and support playbooks are embedded. · KPIs the company will watch and where to follow them are identified.

**谁据此判断**　- All employees — know what launched and what they owe the product · - Sales and Customer Support leaders — cascade into team standups · - Finance, Legal, and HR — reconcile internal systems and policies · - Future hires — read this as part of onboarding context

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L54)　Each affected function has a stated action to take starting today.

**Accelerated MVP**　slim — a short Slack or email to the company is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l540"></a>

### L540 · Artifact · analyst/press coverage

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L540) External analyst &amp; press engagement → [analyst/press coverage](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/analyst-press-coverage.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-7-launch)　·　Stakeholders Sales &amp; Marketing

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-7-launch)、[sales-marketing R](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The captured set of external analyst notes, press coverage, and influencer commentary produced around launch — quotes, briefing summaries, published articles, and any embargoed pieces releasing on launch day. It is the evidence that the market heard the message you intended.

**依赖**　- Warmed market &amp; analyst briefings from Verify · - Launch announcement and marketing collateral · - Pricing &amp; packaging plan (analysts always ask) · - Sales &amp; Marketing spokesperson availability · - Legal review of public statements

**原件完成判据**　Analyst briefing attendee list names every participant and lists the takeaway themes recorded from each briefing. · Every quote carries explicit clearance status for reuse in sales and marketing assets. · Press hits are logged with outlet, reach figure, and sentiment assessment. · Embargo status and scheduled publication date are stated for each piece. · Correction log captures every inaccurate coverage item and the correction status.

**谁据此判断**　- Sales &amp; Marketing — weave quotes into decks, battlecards, and website · - Product Owner — calibrate roadmap messaging against analyst takes · - Board/investor narrative — cites coverage as external validation · - Customer Support and Success — anticipate customer questions sourced from articles

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L47)　Every quote carries explicit clearance status for reuse in sales and marketing assets.

**Accelerated MVP**　optional when the MVP is not publicly announced　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l543"></a>

### L543 · Artifact · architectural launch signals

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L543) Architectural launch signals monitoring → [architectural launch signals](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/architectural-launch-signals.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-7-launch)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The focused set of architectural telemetry watched during launch — the signals that tell you whether the system is behaving the way the design assumed under real traffic. Not every dashboard, just the ones that would trigger a rollback or redesign if they broke.

**依赖**　- Architecture document and NFR targets · - Performance test report and resilience test results from Verify · - Monitoring dashboards &amp; alerts from SRE · - Capacity &amp; scale predictions and assumptions · - Threat model coverage for launch-day abuse vectors

**原件完成判据**　Watchlist names each architectural SLI tracked (latency percentiles, queue lag, DB contention, cache hit rates, partner API error rates). · Every signal has a threshold tied to a specific NFR or capacity model assumption. · Dashboard link and alert route are recorded for each signal on the watchlist. · Escalation path identifies the named owner and next step when a signal trips. · Known-unknowns being watched for the first time in production are explicitly listed.

**谁据此判断**　- Release Manager and SRE — use signals as inputs to continue/rollback calls · - Product Sponsor — referenced in rollback safety sign-off · - Post-launch Architect — feeds architectural health report in Operate · - Developer — targets for hotfix if a signal degrades

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L48)　Every signal has a threshold tied to a specific NFR or capacity model assumption.

**Accelerated MVP**　slim — the KPI and telemetry dashboard covers this　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l544"></a>

### L544 · Artifact · launch run-of-show

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L544) Launch day coordination / command center → [launch run-of-show](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/launch-run-of-show.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-7-launch)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The minute-by-minute choreography of launch day — who does what, in what order, with which decision points, from pre-launch checks to hypercare standdown. It is the script for the command center.

**依赖**　- Deployment runbook and rollback plan from Release Manager · - Go/no-go decision package · - Executed launch comms schedule · - Trained sales &amp; support team rosters and shift plans · - IR plan &amp; runbook for incident handling

**原件完成判据**　Timeline lists T-minus and T-plus steps with a named owner for each. · Command center roster documents shift coverage and communication channels. · Gated decision points (go/no-go, continue/rollback) are called out with the decider named. · Rollback procedure is documented and the authorizing role is identified. · Exit criteria for hypercare standdown are stated.

**谁据此判断**　- Release Manager — executes deploy steps per the timeline · - Sponsor, PO, and Release Manager — exercise the go/no-go and continue/rollback gates · - Sales, Support, and PMM — time comms and availability against it · - SRE — aligns on-call and war-room coverage

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L57)　Rollback procedure is documented and the authorizing role is identified.

**Accelerated MVP**　slim — a one-page timeline is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l545"></a>

### L545 · Artifact · executed launch comms

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L545) Launch comms execution → [executed launch comms](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/executed-launch-comms.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-7-launch)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The record of launch-day communications that actually went out — internal all-hands, customer notices, status page updates, partner alerts, press releases, and social posts — with timestamps, audiences, and sign-off trail.

**依赖**　- Stakeholder comms plan and cadence from Plan phase · - Launch run-of-show with comms triggers · - Internal launch announcement and launch announcement emails/notices · - Board/investor launch narrative for exec-level alignment · - Legal approval on external claims

**原件完成判据**　Comms schedule lists owner, channel, audience, and send time for every planned item. · Approval status and legal or PMM sign-off are recorded per item. · Actual send timestamps are captured and any delta from plan is noted. · Content snapshots or links to canonical versions are attached for every sent message. · Amendments and corrections shipped during the day are logged.

**谁据此判断**　- Sponsor — confirms message discipline for the board · - Sales &amp; Marketing — mirrors comms into pipeline touches · - Customer Support — anticipates inbound triggered by each message · - Retrospective — post-launch audit of comms effectiveness

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L52)　Actual send timestamps are captured and any delta from plan is noted.

**Accelerated MVP**　optional when the MVP is a private beta　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l549"></a>

### L549 · Artifact · pre-launch metrics baseline

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L549) Launch baseline snapshot → [pre-launch metrics baseline](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/pre-launch-metrics-baseline.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-7-launch)　·　Stakeholders Product Owner

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-7-launch)、[product-owner R](PDLC-AWS-Role-ProductOwner#aws-7-launch)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　A frozen snapshot of KPI values as of the moment before launch — the numbers that define &quot;before&quot; so Iterate can legitimately claim &quot;after.&quot; Includes the baseline definition of each metric, source system, and measurement window.

**依赖**　- KPI definitions from Define phase · - Verified KPI telemetry from Verify phase · - Approved business case and benefits plan · - Pre-launch production data for the last stable period · - Data inventory &amp; classification (to cite authoritative sources)

**原件完成判据**　Each KPI is captured with its precise definition, formula, and source system. · Baseline value, measurement window, and sample size are recorded per KPI. · Segmentation baselines exist for every cohort, geo, or plan the business case cares about. · Known data caveats and exclusions are documented alongside the baseline. · Target trajectory from the approved business case is stated and linked.

**谁据此判断**　- Product Owner and Sponsor — anchor the board narrative and reforecast in Iterate · - Business Analyst — inputs to benefits-realization report and benefits-shortfall analysis · - Finance — reconciles commercial KPIs against forecast · - Product Marketing — fact-checks &quot;X% improvement&quot; claims in collateral

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L61)　Baseline value, measurement window, and sample size are recorded per KPI.

**Accelerated MVP**　required — MVP impact can&#x27;t be measured without a baseline　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l550"></a>

### L550 · Artifact · release notes

本书的实践关联　[P23](PDLC-AWS-Practices#aws-p23)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L550) Write release notes → [release notes](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/release-notes.md)　·　主责 [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[release-manager A](PDLC-AWS-Role-ReleaseManager#aws-7-launch)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The canonical, customer-facing statement of what changed in this release: new capabilities, fixes, breaking changes, deprecations, and known issues. Short, scannable, and precise enough to be the single source of truth for &quot;what shipped.&quot;

**依赖**　- Feature documentation and user guides from Technical Writer · - Triaged UAT defects and resolved/unresolved list from Verify · - Release bill-of-materials from the CI/CD pipeline · - Breaking-change decisions and deprecation plans · - Legal approval for any compliance language

**原件完成判据**　Version, release date, and deployment scope are stated at the top. · New features and enhancements link to corresponding documentation. · Bug fixes are mapped to issue IDs. · Breaking changes are called out with migration guidance. · Known issues are listed with workarounds and ETA.

**谁据此判断**　- Customers and channel partners — decide whether and how to upgrade · - Customer Support — anchors troubleshooting and reduces ticket volume · - Sales &amp; Marketing — sourcing for launch announcement and battlecards · - Auditors — trace what was in production when

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L64)　Breaking changes are called out with migration guidance.

**Accelerated MVP**　required — even a one-line &quot;v0.1: this exists&quot; note　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l551"></a>

### L551 · Artifact · released product in production

本书的实践关联　[P16](PDLC-AWS-Practices#aws-p16) · [P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L551) Deploy / release execution → [released product in production](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/released-product-in-production.md)　·　主责 [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[release-manager A](PDLC-AWS-Role-ReleaseManager#aws-7-launch)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**对象**　The signed-off record that the release bill-of-materials has been successfully deployed to production — what exact artifacts, which environments, at what time, under which feature-flag posture — and that the deploy is considered complete.

**依赖**　- Deployment runbook and rollback plan · - Stable build/deploy pipeline from Verify · - Go/no-go decision and rollback safety sign-off · - CI/CD release bill-of-materials · - Change-review approvals from governance process

**原件完成判据**　Release version and full bill-of-materials (services, images, migrations) are recorded. · Deployment timestamps are captured per environment and per wave. · Feature flag state at launch is documented. · Database migrations applied are listed with reversible or irreversible status. · Sign-off from Release Manager, SRE, and on-call engineer is captured.

**谁据此判断**　- SRE and on-call — authoritative &quot;what is running&quot; for incident response · - QA/Tester — baseline for production validation smoke tests · - Security &amp; Compliance — audit evidence that release went through controls · - Operate phase Architect — starting state for architectural health monitoring

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L65)　Sign-off from Release Manager, SRE, and on-call engineer is captured.

**Accelerated MVP**　required — the deploy is the point　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l552"></a>

### L552 · Artifact · production validation

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17) · [P19](PDLC-AWS-Practices#aws-p19) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L552) Post-deploy production smoke tests → [production validation](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/production-validation.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-7-launch)　·　Stakeholders Release Manager

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-7-launch)、[release-manager R](PDLC-AWS-Role-ReleaseManager#aws-7-launch)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**对象**　The post-deploy smoke-test result proving that critical paths work for real users on production configuration — login, core transactions, integrations, payment, telemetry emission. Short, targeted, non-destructive.

**依赖**　- Released product in production (BOM and deploy confirmation) · - Regression test results and validated staging environment · - Verified KPI telemetry from Verify · - Launch run-of-show for timing · - Access to production test accounts and synthetic data

**原件完成判据**　Smoke suite coverage is mapped to every critical user journey. · Integration health checks executed against each upstream and downstream partner. · KPI telemetry emission was spot-checked and the result recorded. · Pass/fail result per scenario is recorded with timestamp. · QA lead sign-off is captured.

**谁据此判断**　- Release Manager — input to stabilized launch window decision · - Product Sponsor and Product Owner — informs continue/rollback · - Customer Support — early warning of user-visible issues · - SRE — confirms observability is actually working

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L63)　QA lead sign-off is captured.

**Accelerated MVP**　required — the MVP has to actually work in prod　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l554"></a>

### L554 · Artifact · feature documentation

本书的实践关联　[P23](PDLC-AWS-Practices#aws-p23)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L554) Create feature documentation → [feature documentation](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/feature-documentation.md)　·　主责 [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[technical-writer A](PDLC-AWS-Role-TechnicalWriter#aws-7-launch)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　Reference-style documentation for each capability that is launching — what it does, how it is configured, constraints, permissions, and examples. Indexed for search and linked from in-product help.

**依赖**　- Design specification and API specification · - Generated API docs and inline code documentation from Developer · - Approved design package and UI copy from UI/UX Designer · - Verified docs review outputs from Verify · - Known-issues list and workarounds

**原件完成判据**　Every launching feature has its own page covering purpose, prerequisites, and outcomes. · Setup and configuration steps include screenshots or code samples per page. · Permissions and role requirements are stated on every page. · Limits, quotas, and edge-case behavior are documented for each feature. · Worked examples and common recipes appear on each feature page.

**谁据此判断**　- End users and administrators — resolve their own tasks · - Customer Support — first-line reference when triaging tickets · - Sales Engineering — demoing and scoping customer deployments · - Partners and integrators — build against documented behavior

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L53)　Every launching feature has its own page covering purpose, prerequisites, and outcomes.

**Accelerated MVP**　slim — what it does and how to use it, in one place　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l555"></a>

### L555 · Artifact · user guides

本书的实践关联　[P23](PDLC-AWS-Practices#aws-p23)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L555) Draft user guides → [user guides](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/user-guides.md)　·　主责 [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[technical-writer A](PDLC-AWS-Role-TechnicalWriter#aws-7-launch)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　Task-oriented, narrative guides that walk a user from zero to outcome — getting started, common workflows, troubleshooting. Complements feature documentation (which is reference) with flow-driven content.

**依赖**　- User personas and journey maps from Discover and Design · - Feature documentation for link-throughs · - Design partner and UAT feedback on pain points · - Known-issues list and workarounds · - Content style guide and design-system copy standards

**原件完成判据**　Getting started / quickstart path is published and linked from the product entry point. · End-to-end workflow guides exist for the top 3–7 jobs-to-be-done. · Troubleshooting decision trees cover the common failure modes. · Glossary of product-specific terms is included. · Headings and anchor links are structured for search discoverability.

**谁据此判断**　- New users and trial evaluators — self-serve onboarding · - Customer Support — link resolutions instead of writing tickets · - Customer Success — shape onboarding playbooks and QBRs · - Sales Engineering — hand to prospects in evaluation

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L68)　Getting started / quickstart path is published and linked from the product entry point.

**Accelerated MVP**　optional when the MVP is self-explanatory or internal　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l556"></a>

### L556 · Artifact · marketing collateral

**回查上游用途。** [L198 draft GTM plan](PDLC-AWS-Define#aws-l198) 的下游说明指向本件。附录已按固定版目录校正读路。是否实际采用这些输入，须查本次工作依据。

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L556) Create marketing resources &amp; battlecards → [marketing collateral](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/marketing-collateral.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The kit of sales-ready assets launching with the product — pitch deck, one-pagers, battlecards, demo scripts, objection handlers, website updates, and partner-facing collateral. Everything a seller or partner needs to explain and close.

**依赖**　- Pricing &amp; packaging plan · - Competitive landscape report from Discover · - Feature documentation and user guides · - Demo assets from Developer · - Analyst/press coverage quotes (if cleared)

**原件完成判据**　Positioning and messaging framework answers who, what, and why us in writing. · Pitch deck and modular slide library are published and accessible to the field. · Customer-facing one-pagers exist for each target persona or use case. · Battlecards cover each named key competitor. · Objection handlers and pricing-pushback responses are documented.

**谁据此判断**　- Account executives and SEs — run the sales motion · - Partners and resellers — co-sell in their ecosystems · - Customer Support and Success — share language when discussing value · - Product Marketing — evolves pieces as messaging lands in the field

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L60)　Battlecards cover each named key competitor.

**Accelerated MVP**　optional when the MVP is not externally marketed　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l557"></a>

### L557 · Artifact · launch announcement

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L557) Launch event → [launch announcement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/launch-announcement.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The external launch moment — press release, blog post, keynote, webinar, or event that publicly declares the product is live. The single piece of content the market points to when it says &quot;this launched.&quot;

**依赖**　- Pricing &amp; packaging plan (analysts will ask) · - Marketing collateral and demo assets · - Analyst/press coverage coordination and embargoes · - Board/investor launch narrative for message consistency · - Customer quotes from design partners and beta users

**原件完成判据**　Hero message is stated with its supporting proof points listed. · Press release includes quotes from customer, partner, and internal spokespeople. · Blog post or hub page links out to deeper assets. · Launch event plan names the format (live stream, webinar, keynote) and schedule. · Every claim carries Legal and Security &amp; Compliance review status.

**谁据此判断**　- Prospective customers — top-of-funnel demand signal · - Analysts and press — quote and amplify · - Partners and community — share in their channels · - Sales — use in outbound campaigns and nurture

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L56)　Every claim carries Legal and Security &amp; Compliance review status.

**Accelerated MVP**　optional when the MVP is private　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l558"></a>

### L558 · Artifact · pricing &amp; packaging plan

**回查上游用途。** [L131 pricing benchmark report](PDLC-AWS-Discover#aws-l131)、[L198 draft GTM plan](PDLC-AWS-Define#aws-l198) 的下游说明指向本件。附录已按固定版目录校正读路。是否实际采用这些输入，须查本次工作依据。

本书的实践关联　[P25](PDLC-AWS-Practices#aws-p25)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L558) Pricing &amp; packaging decision → [pricing &amp; packaging plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/pricing-packaging-plan.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　Stakeholders Product Owner, Product Sponsor

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-7-launch)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-7-launch)、[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The approved commercial model at launch: what bundles/tiers exist, list and floor prices, unit of value, add-ons, trial and discount policy, and how billing reconciles to usage. Owned jointly by PMM, PO, and Sponsor.

**依赖**　- Pricing benchmark report from Discover · - ROI model and business case assumptions · - Commercial model decision from Define · - Win/loss insights from earlier products (if comparable) · - Feasibility review from Finance/Revenue Ops on billing

**原件完成判据**　Tiers and bundles list included capabilities and limits for each. · List price, floor price, and discount matrix by segment are documented. · Billing unit and metering approach are specified for every SKU. · Trial, PLG, and freemium rules are written down. · Legal review status is recorded for terms and disclosures.

**谁据此判断**　- Sales — quote and negotiate with confidence · - Finance and RevOps — billing, invoicing, revenue recognition · - Customer Success — conversations about renewals and expansion · - Product Owner — informs roadmap of monetized vs. table-stakes features

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L62)　List price, floor price, and discount matrix by segment are documented.

**Accelerated MVP**　optional when the MVP isn&#x27;t monetized　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l559"></a>

### L559 · Artifact · trained sales &amp; support teams

本书的实践关联　[P22](PDLC-AWS-Practices#aws-p22) · [P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L559) Internal enablement / training → [trained sales &amp; support teams](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/trained-sales-support-teams.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　Stakeholders Customer Support

Role 卡对照　[customer-support R](PDLC-AWS-Role-CustomerSupport#aws-7-launch)、[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The evidence that the sales and support workforce is certified and ready to sell and service the new product — training completion records, certification scores, demo pass-offs, and role-specific readiness checklists.

**依赖**　- Marketing collateral and demo assets · - Pricing &amp; packaging plan · - Feature documentation and user guides · - Support process model and live support processes · - Known-issues list and escalation paths

**原件完成判据**　Curriculum is defined by role (AE, SE, SDR, CSM, support tiers). · Training completion rosters with scores are recorded. · Demo certification pass-offs are captured for every seller required to demo. · Battlecard and objection-handling quiz results are logged. · Remediation plan is documented for anyone not yet certified.

**谁据此判断**　- Sales leadership — confirm bench readiness before launch gate · - Customer Support leadership — validate tier-1 and tier-2 coverage · - Sponsor and Product Owner — input to go/no-go decision · - Enablement team — refresh content as field feedback arrives

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L67)　Demo certification pass-offs are captured for every seller required to demo.

**Accelerated MVP**　optional when no sales or support motion exists yet　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l560"></a>

### L560 · Artifact · launch announcement emails/notices

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L560) Customer communications → [launch announcement emails/notices](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/launch-announcement-emails-notices.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The segmented customer-facing messages announcing the launch — email campaigns, in-product banners, status page notices, and partner notifications. Targeted by segment (existing customer, trial, prospect, partner) and personalized where it matters.

**依赖**　- Release notes and known-issues list · - Pricing &amp; packaging plan (any billing-relevant changes) · - Stakeholder comms plan · - Legal approval on claims and required disclosures · - Segmentation from CRM and product analytics

**原件完成判据**　Segmented email templates exist with variants per persona or plan. · In-product announcement banners or modals are authored and ready to publish. · Status page and change-window notices are drafted for each affected surface. · Migration or action-required messages name the affected customer segments and the required action. · Send schedule and suppression rules are specified per audience.

**谁据此判断**　- Existing customers — discover and adopt new capability · - Prospects on nurture — move from awareness to pipeline · - Partners — relay to their end customers · - Support — anticipate questions triggered by the message

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L55)　Send schedule and suppression rules are specified per audience.

**Accelerated MVP**　optional when the MVP is private　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l561"></a>

### L561 · Artifact · demo assets

本书的实践关联　[P23](PDLC-AWS-Practices#aws-p23) · [P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L561) Create sample data &amp; demos → [demo assets](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/demo-assets.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　Purpose-built demo environments and sample data that make the product show well — seeded tenants, realistic example datasets, pre-configured dashboards, and scripted happy-path flows that reliably exercise the pitch story.

**依赖**　- Pitch deck and demo script from Sales &amp; Marketing · - Feature documentation and user guides · - Data inventory &amp; classification (no real customer data) · - API specification and test fixtures · - Approved design patterns for environment isolation

**原件完成判据**　Demo tenant(s) are provisioned with representative data and permissions in place. · Reset and re-seed scripts return the environment to a named, known state. · Sample datasets cover each key persona and use case on the pitch story. · Scripted demo flows align step-by-step with the pitch deck. · Ownership and refresh cadence are named for the demo environment.

**谁据此判断**　- Sales engineers — live demos in deals · - Product Marketing — recorded demos and explainer videos · - Training teams — hands-on certification exercises · - Partners — demo into their own pipelines

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L51)　Reset and re-seed scripts return the environment to a named, known state.

**Accelerated MVP**　optional when no external demos are planned　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l563"></a>

### L563 · Artifact · connected KPI data pipeline

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L563) Wire KPI events into dashboard → [connected KPI data pipeline](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/connected-kpi-data-pipeline.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-7-launch)　·　Stakeholders Developer

Role 卡对照　[developer R](PDLC-AWS-Role-Developer#aws-7-launch)、[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-7-launch)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The live data path from product instrumentation into the KPI dashboard — event emission, ingestion, transformation, and rendering. Proven end-to-end with real production events, not mocks.

**依赖**　- KPI definitions and verified KPI telemetry from Verify · - Telemetry plan and instrumentation code · - Monitoring dashboards &amp; alerts for pipeline observability · - Data inventory &amp; classification (PII handling) · - Data model and storage architecture

**原件完成判据**　Event schema and contract are defined for every KPI the pipeline delivers. · Pipeline topology documents each ingestion and transformation stage end-to-end. · Freshness, completeness, and latency SLIs are stated with target values. · Backfill and replay procedures are documented and runnable. · Access controls on raw and aggregated data are specified.

**谁据此判断**　- Business Analyst — trusts the dashboard as source for benefits tracking · - Product Sponsor — live launch KPI dashboard for board and operate reviews · - Product Owner — in-flight calibration on adoption and activation · - Finance and RevOps — reconcile commercial metrics

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L50)　Freshness, completeness, and latency SLIs are stated with target values.

**Accelerated MVP**　required — the dashboard has to be fed　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l564"></a>

### L564 · Artifact · rolled-out process changes

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L564) Process change rollout to impacted business teams → [rolled-out process changes](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/rolled-out-process-changes.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　Evidence that the to-be business processes documented in Define have actually been rolled out to the internal teams affected — billing, legal, ops, support, finance. The product changed; the company&#x27;s operating procedures followed.

**依赖**　- Process models (as-is / to-be) from Define · - Change impact assessment and affected-audiences list · - Support process model and live support processes · - Pricing &amp; packaging plan (billing/finance implications) · - Stakeholder comms plan and executed comms per cadence

**原件完成判据**　Each impacted function has an updated SOP with a change summary. · Training completion is recorded per team and role. · New system access and permissions are verified in place. · Cutover dates and any parallel-run windows are documented. · Steady-state owner is named for every rolled-out process.

**谁据此判断**　- Impacted internal teams — operate the new way from day one · - Customer Support and Success — coordinate handoffs under new process · - Finance and RevOps — reconcile bookings and revenue correctly · - Iterate-phase benefits review — attributes outcomes to process or product

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L66)　Steady-state owner is named for every rolled-out process.

**Accelerated MVP**　optional when the MVP doesn&#x27;t change business processes　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l565"></a>

### L565 · Artifact · live support processes

**回查上游用途。** [L193 support process model](PDLC-AWS-Define#aws-l193) 的下游说明指向本件。附录已按固定版目录校正读路。是否实际采用这些输入，须查本次工作依据。

本书的实践关联　[P22](PDLC-AWS-Practices#aws-p22) · [P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L565) Execute support process cutover → [live support processes](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/live-support-processes.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-7-launch)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The support operation running live for the new product on launch day — staffed queues, routing rules, SLAs, escalation paths, tagging taxonomy, and knowledge-base links. Proof that support is open for business.

**依赖**　- Support process model from Define · - Trained sales &amp; support teams · - Customer-facing knowledge base and user guides · - Known-issues list with workarounds · - IR plan &amp; runbook for security incidents

**原件完成判据**　Routing and priority rules for the new product are configured in the ticketing system. · Tagging taxonomy is documented so tickets can be analyzed later. · SLA targets are stated by severity and channel. · Escalation paths into engineering and the hypercare war room are named. · Knowledge base articles and macros are published and linked from day one.

**谁据此判断**　- Support agents — execute triage and resolution · - Customer Success — coordinate on at-risk accounts · - Product Owner and Engineering — consume escalated-issue tickets · - Business Analyst — tagged tickets feed VoC analysis in Operate

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L59)　Knowledge base articles and macros are published and linked from day one.

**Accelerated MVP**　optional when there is no formal support motion　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)

<a name="aws-l566"></a>

### L566 · Artifact · live sales processes

本书的实践关联　[P25](PDLC-AWS-Practices#aws-p25)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L566) Execute sales process cutover → [live sales processes](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/live-sales-processes.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　Stakeholders 原卡未列

Role 卡对照　[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-7-launch)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The sales motion running live on launch day — CRM updated with new products and SKUs, quoting/CPQ configured, deal-desk rules in place, compensation plans signed, and the pipeline engine pointing the right opportunities at the right reps.

**依赖**　- Pricing &amp; packaging plan · - Marketing collateral and battlecards · - Trained sales &amp; support teams confirmation · - Commercial model decision from Define · - Finance and RevOps configuration of revenue recognition

**原件完成判据**　Product, SKU, and pricing catalog entries exist and are live in CRM/CPQ. · Quote templates and approval workflows are configured end-to-end. · Deal-desk rules and the discount authority matrix are published. · Compensation plan covering the new SKUs is signed and in effect. · Pipeline reports and dashboards isolate the new product.

**谁据此判断**　- Account executives and managers — run the new motion · - Finance and RevOps — forecast and book revenue correctly · - Partners and resellers — quote through their channels · - Product Sponsor — validates pipeline health in operate reviews

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/README.md#L58)　Product, SKU, and pricing catalog entries exist and are live in CRM/CPQ.

**Accelerated MVP**　optional when there is no sales motion　·　两个导航副本均缺此项裁剪说明。

被引　[L538](PDLC-AWS-Launch#aws-l538)、[L539](PDLC-AWS-Launch#aws-l539)、[L541](PDLC-AWS-Launch#aws-l541)、[L542](PDLC-AWS-Launch#aws-l542)、[L546](PDLC-AWS-Launch#aws-l546)、[L547](PDLC-AWS-Launch#aws-l547)、[L548](PDLC-AWS-Launch#aws-l548)、[L553](PDLC-AWS-Launch#aws-l553)、[L562](PDLC-AWS-Launch#aws-l562)
