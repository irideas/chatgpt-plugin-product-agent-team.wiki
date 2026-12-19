# Build（建设）· 改变已经形成什么可用增量？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md)　·　[回到本书的判断](PDLC-06-Architecture-and-Data#pdlc-s160)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

在同一候选上关联需求、实际构建、联合观察和接受范围。有权者可接受一项结果并拒绝下一项，代码合并本身不切换用户。

**近邻反证**　测试使用前一配置，即使代码完全相同，也只能沿用能证明不受影响的证据。

**可对读的原项**　[L402 MVP](PDLC-AWS-Build#aws-l402) → [L406 merged code in main branch](PDLC-AWS-Build#aws-l406) → [L411 integration test results](PDLC-AWS-Build#aws-l411) → [L398 accepted increments](PDLC-AWS-Build#aws-l398) → [L394 scope-change decisions](PDLC-AWS-Build#aws-l394)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　Developer 让代码、配置、样本及可测组合能一次取到，QA 用共同候选核对实际交互；Architect 处置技术阻碍，Sponsor/PM 解跨组织依赖，安全及运行给出各自的准备条件。PO 主责接受增量，源件亦由 PM 参与并留接受者与日期；不是 Verify 通过，更不是放行。README 的范围活动、成果卡完整版及精简配置对 PO 与 Sponsor 的分工不全同；应查真实权源，不能把较宽的描述移成公共规则。MVP 原件对实际核心旅程有要求，Developer 主责而 PO 是相关方，不能因角色卡未独列条目就删除。真实入口还指到旧路由时，留下两端分开的通过证据，但不能声称组合交件有效。

**原阶段意图**　Build is where the product materializes: code, tests, instrumentation, security scanning, peer review, and incremental acceptance. Quality is designed into the delivery cadence — not inspected in at the end. Leadership stays active to hold scope, re-validate the business case as reality emerges, and unblock cross-org dependencies. · Build is centered on Developers (feature code, review, merge, static analysis, telemetry, API docs) and QA/Testers (automated tests, integration testing, raising requirements questions). The Architect provides design guidance, conformance review, ADR updates, and resolves technical blockers. Security &amp; Compliance runs security scanning and vulnerability triage; code reviews include security. The SRE reviews incoming changes before they hit production. The Product Owner accepts increments and makes scope-change decisions. The Project Manager runs process improvement reviews, status reports, change control, cross-team sync, budget tracking, and the RAID log. The Product Sponsor checkpoints progress, unblocks cross-org dependencies, re-validates the business case, engages design partners, and briefs steering. The Business Analyst clarifies requirements, tracks in-flight benefits, and analyzes scope changes. · Build ends when increments meet the Definition of Done with stakeholder acceptance, automated test coverage, and instrumented telemetry — ready for rigorous verification.

[L402 MVP](PDLC-AWS-Build#aws-l402)　根册的 MVP 由 Developer 主责，Product Owner 相关。阶段退出条目另要求标记首个迭代且必需项端到端可用。十四份角色表未列这条，两个打包内容目录也都少它。不能由缺页免掉可用性。

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-5-build) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-5-build) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-5-build) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-5-build) · [Architect](PDLC-AWS-Role-Architect#aws-5-build) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-5-build) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-5-build) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-5-build) · [Developer](PDLC-AWS-Role-Developer#aws-5-build) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-5-build) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-5-build) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-5-build) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-5-build) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-5-build)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§055](PDLC-03-Phases#pdlc-s055)　核对基线、变化、剩余补救时间和实际承接。通报送达不表示阻碍已经解除。 [L392 executive status update](PDLC-AWS-Build#aws-l392)、[L397 governance briefing](PDLC-AWS-Build#aws-l397)、[L422 weekly/biweekly status report](PDLC-AWS-Build#aws-l422)、[L424 updated RAID log](PDLC-AWS-Build#aws-l424)、[L425 cross-team sync notes](PDLC-AWS-Build#aws-l425)

- [§160](PDLC-06-Architecture-and-Data#pdlc-s160)　追到具体组合、用户可取得的增量及旧能力。合并代码或解除单项障碍不能代替组合核验。 [L393 unblocked dependencies](PDLC-AWS-Build#aws-l393)、[L398 accepted increments](PDLC-AWS-Build#aws-l398)、[L402 MVP](PDLC-AWS-Build#aws-l402)、[L403 implemented workitems](PDLC-AWS-Build#aws-l403)、[L404 feature code](PDLC-AWS-Build#aws-l404)、[L405 reviewed code](PDLC-AWS-Build#aws-l405)、[L406 merged code in main branch](PDLC-AWS-Build#aws-l406)、[L407 lint/static-analysis report](PDLC-AWS-Build#aws-l407)、[L417 resolved technical blockers](PDLC-AWS-Build#aws-l417)

- [§139](PDLC-05-Decisions#pdlc-s139)　追到决定人、对象、所附条件与生效范围。共同参与和报告主责不能自动授予每位参加者批准权。 [L394 scope-change decisions](PDLC-AWS-Build#aws-l394)

- [§012](PDLC-01-Product#pdlc-s012)　比较投入时沿同一人群、时段与假设追到实际值。预算获准、收益预测和事后归因分别举证。 [L395 business-case reconfirmation or reset](PDLC-AWS-Build#aws-l395)、[L426 budget burn report](PDLC-AWS-Build#aws-l426)

- [§088](PDLC-03-Discovery-and-Definition#pdlc-s088)　接触、可达、采用和续用分开观察。对外承诺还要核具体合同权和交付责任。 [L396 committed design partners](PDLC-AWS-Build#aws-l396)

- [§125](PDLC-04-Practices#pdlc-s125)　区分问题纠正、经验归档、另一采用者实际取用和复验。归档不解除遗留责任。 [L399 process improvement actions](PDLC-AWS-Build#aws-l399)

- [§185](PDLC-06-Protection#pdlc-s185)　将保护条件映射到实际覆盖的对象与配置。发现问题、处置、复验和剩余风险的接受分别有据。 [L400 vulnerability scan report](PDLC-AWS-Build#aws-l400)、[L401 triaged vulnerabilities](PDLC-AWS-Build#aws-l401)

- [§238](PDLC-07-Operations#pdlc-s238)　先认清观察单位、分母、缺失与反事实。采集通路可用不说明用户受益，结果变化也可能来自覆盖改变。 [L408 instrumented code](PDLC-AWS-Build#aws-l408)

- [§068](PDLC-03-Roles#pdlc-s068)　指明适用版本与真正受影响者。说明可读、获得答复、拿到结果及本人反馈须分别举证。 [L409 generated API docs](PDLC-AWS-Build#aws-l409)

- [§172](PDLC-06-Quality-and-Reliability#pdlc-s172)　按适用判据核对候选、条件和反例。招募完成、脚本具备或测试报告获接收都不能单独证明产品通过。 [L410 automated test suite](PDLC-AWS-Build#aws-l410)、[L411 integration test results](PDLC-AWS-Build#aws-l411)

- [§149](PDLC-06-Requirements#pdlc-s149)　核要求如何分配给业务方、系统与软件。可追到条文仍须查其有效版本、外部保证与相容性。 [L412 clarified requirements](PDLC-AWS-Build#aws-l412)、[L413 change impact report](PDLC-AWS-Build#aws-l413)、[L414 assumptions &amp; benefits-tracking log](PDLC-AWS-Build#aws-l414)、[L415 requirements questions log](PDLC-AWS-Build#aws-l415)

- [§158](PDLC-06-Architecture-and-Data#pdlc-s158)　设计假设要回到运行组合。接口相同仍可能语义变更，局部可行性不能推出受支持路径成立。 [L416 architecture status report](PDLC-AWS-Build#aws-l416)、[L418 technical impact analysis](PDLC-AWS-Build#aws-l418)、[L419 design guidance sessions](PDLC-AWS-Build#aws-l419)、[L420 conformance findings](PDLC-AWS-Build#aws-l420)

- [§135](PDLC-05-Decisions#pdlc-s135)　把决定理由、适用条款与实际落实分开。局部替代不抹除其余依据，也不重写历史。 [L421 updated ADRs](PDLC-AWS-Build#aws-l421)、[L423 change control package](PDLC-AWS-Build#aws-l423)、[L428 reviewed change log](PDLC-AWS-Build#aws-l428)

- [§230](PDLC-07-Operations#pdlc-s230)　比较自建与依赖供方时核对保证、替换成本和未尽义务。选中供方不等于供方已履行。 [L427 managed vendor deliverables](PDLC-AWS-Build#aws-l427)

## Outcome · 需要成立的结果（6）

<a name="aws-l393"></a>

### L393 · Outcome · unblocked dependencies

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L393) Unblock cross-org dependencies → [unblocked dependencies](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/unblocked-dependencies.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　Stakeholders Project Manager

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-5-build)、[project-manager R](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**用途与限制**　他方已经采取真实行动，当前对象所需的跨组织依赖可用；收到承诺不自动解阻。

**对象**　A record of cross-organizational dependencies the Sponsor and PM have cleared — the other teams, vendors, or platforms the project needed to lean on.

**进入条件**　- Dependency list current · - Escalation policy in force

**原件完成判据**　Each entry names the dependency, the blocker, and who unblocked it · Follow-up commitments from the other team are recorded · Resolution is traceable to a date and decision owner

**出口信号**　Engineering velocity is not limited by external waits for more than the policy&#x27;s escalation SLA.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L83)　Each entry names the dependency, the blocker, and who unblocked it.

**Accelerated MVP**　required — blocks still need breaking　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L392](PDLC-AWS-Build#aws-l392)、[L397](PDLC-AWS-Build#aws-l397)、[L399](PDLC-AWS-Build#aws-l399)、[L400](PDLC-AWS-Build#aws-l400)、[L401](PDLC-AWS-Build#aws-l401)、[L403](PDLC-AWS-Build#aws-l403)、[L404](PDLC-AWS-Build#aws-l404)、[L405](PDLC-AWS-Build#aws-l405)、[L406](PDLC-AWS-Build#aws-l406)、[L407](PDLC-AWS-Build#aws-l407)、[L408](PDLC-AWS-Build#aws-l408)、[L409](PDLC-AWS-Build#aws-l409)、[L410](PDLC-AWS-Build#aws-l410)、[L411](PDLC-AWS-Build#aws-l411)、[L412](PDLC-AWS-Build#aws-l412)、[L413](PDLC-AWS-Build#aws-l413)、[L414](PDLC-AWS-Build#aws-l414)、[L415](PDLC-AWS-Build#aws-l415)、[L416](PDLC-AWS-Build#aws-l416)、[L418](PDLC-AWS-Build#aws-l418)、[L419](PDLC-AWS-Build#aws-l419)、[L420](PDLC-AWS-Build#aws-l420)、[L421](PDLC-AWS-Build#aws-l421)、[L422](PDLC-AWS-Build#aws-l422)、[L423](PDLC-AWS-Build#aws-l423)、[L424](PDLC-AWS-Build#aws-l424)、[L425](PDLC-AWS-Build#aws-l425)、[L426](PDLC-AWS-Build#aws-l426)、[L427](PDLC-AWS-Build#aws-l427)、[L428](PDLC-AWS-Build#aws-l428)

<a name="aws-l394"></a>

### L394 · Outcome · scope-change decisions

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02) · [P16](PDLC-AWS-Practices#aws-p16) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L394) Scope discipline / change control → [scope-change decisions](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/scope-change-decisions.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　Stakeholders Product Owner

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-5-build)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　构建期增减范围的取舍归有权方，依影响、理由、对象和何时生效记录。

**对象**　A record of every scope change the Sponsor and PO have decided on during build: add, drop, reshape — with rationale and impact.

**进入条件**　- Change-control process active (set up in Plan) · - BA scope-change impact analysis complete per change

**原件完成判据**　Every change request links to its impact analysis and decision · The updated scope boundary is explicit · Comms to affected stakeholders are recorded per decision

**出口信号**　The scope being built is explicitly different from the original, not accidentally different.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L82)　Every change request links to its impact analysis and decision.

**Accelerated MVP**　slim — PO calls on scope changes, captured in the backlog　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L392](PDLC-AWS-Build#aws-l392)、[L397](PDLC-AWS-Build#aws-l397)、[L399](PDLC-AWS-Build#aws-l399)、[L400](PDLC-AWS-Build#aws-l400)、[L401](PDLC-AWS-Build#aws-l401)、[L403](PDLC-AWS-Build#aws-l403)、[L404](PDLC-AWS-Build#aws-l404)、[L405](PDLC-AWS-Build#aws-l405)、[L406](PDLC-AWS-Build#aws-l406)、[L407](PDLC-AWS-Build#aws-l407)、[L408](PDLC-AWS-Build#aws-l408)、[L409](PDLC-AWS-Build#aws-l409)、[L410](PDLC-AWS-Build#aws-l410)、[L411](PDLC-AWS-Build#aws-l411)、[L412](PDLC-AWS-Build#aws-l412)、[L413](PDLC-AWS-Build#aws-l413)、[L414](PDLC-AWS-Build#aws-l414)、[L415](PDLC-AWS-Build#aws-l415)、[L416](PDLC-AWS-Build#aws-l416)、[L418](PDLC-AWS-Build#aws-l418)、[L419](PDLC-AWS-Build#aws-l419)、[L420](PDLC-AWS-Build#aws-l420)、[L421](PDLC-AWS-Build#aws-l421)、[L422](PDLC-AWS-Build#aws-l422)、[L423](PDLC-AWS-Build#aws-l423)、[L424](PDLC-AWS-Build#aws-l424)、[L425](PDLC-AWS-Build#aws-l425)、[L426](PDLC-AWS-Build#aws-l426)、[L427](PDLC-AWS-Build#aws-l427)、[L428](PDLC-AWS-Build#aws-l428)

<a name="aws-l395"></a>

### L395 · Outcome · business-case reconfirmation or reset

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L395) Re-validate business case vs. emerging reality → [business-case reconfirmation or reset](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/business-case-reconfirmation-or-reset.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　Stakeholders Business Analyst

Role 卡对照　[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-5-build)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**用途与限制**　构建新事实重新检验一开始的商业论证；认可继续、缩小或重设均要留下依据。

**对象**　Mid-build, the Sponsor — informed by the BA&#x27;s in-flight benefits tracking — either re-confirms that the business case remains valid, or resets it to reflect what reality now shows.

**进入条件**　- Assumptions &amp; benefits-tracking log current · - Actual costs and timelines visible

**原件完成判据**　Updated assumptions are compared line-by-line to Define-phase assumptions · A revised benefits forecast is recorded when the case is reset · The decision explicitly states continue, adjust scope, or escalate

**出口信号**　The team is either executing the original plan or an explicitly updated one — never a ghost plan.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L79)　The decision explicitly states continue, adjust scope, or escalate.

**Accelerated MVP**　slim — a line in the retro noting whether the premise still holds　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L392](PDLC-AWS-Build#aws-l392)、[L397](PDLC-AWS-Build#aws-l397)、[L399](PDLC-AWS-Build#aws-l399)、[L400](PDLC-AWS-Build#aws-l400)、[L401](PDLC-AWS-Build#aws-l401)、[L403](PDLC-AWS-Build#aws-l403)、[L404](PDLC-AWS-Build#aws-l404)、[L405](PDLC-AWS-Build#aws-l405)、[L406](PDLC-AWS-Build#aws-l406)、[L407](PDLC-AWS-Build#aws-l407)、[L408](PDLC-AWS-Build#aws-l408)、[L409](PDLC-AWS-Build#aws-l409)、[L410](PDLC-AWS-Build#aws-l410)、[L411](PDLC-AWS-Build#aws-l411)、[L412](PDLC-AWS-Build#aws-l412)、[L413](PDLC-AWS-Build#aws-l413)、[L414](PDLC-AWS-Build#aws-l414)、[L415](PDLC-AWS-Build#aws-l415)、[L416](PDLC-AWS-Build#aws-l416)、[L418](PDLC-AWS-Build#aws-l418)、[L419](PDLC-AWS-Build#aws-l419)、[L420](PDLC-AWS-Build#aws-l420)、[L421](PDLC-AWS-Build#aws-l421)、[L422](PDLC-AWS-Build#aws-l422)、[L423](PDLC-AWS-Build#aws-l423)、[L424](PDLC-AWS-Build#aws-l424)、[L425](PDLC-AWS-Build#aws-l425)、[L426](PDLC-AWS-Build#aws-l426)、[L427](PDLC-AWS-Build#aws-l427)、[L428](PDLC-AWS-Build#aws-l428)

<a name="aws-l396"></a>

### L396 · Outcome · committed design partners

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L396) Design-partner / early-customer engagement → [committed design partners](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/committed-design-partners.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　Stakeholders Sales &amp; Marketing

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-5-build)、[sales-marketing R](PDLC-AWS-Role-SalesMarketing#aws-5-build)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**用途与限制**　候选先行使用方作出实际参与承诺；不等于已实用或允许对全体用户开放。

**对象**　Early customers, partners, or internal teams have formally committed to be the first real users of the product.

**进入条件**　- Sponsor/Sales&amp;Marketing engagement underway · - Product maturity sufficient to demo or test

**原件完成判据**　Each partner is named with a commitment level · Scope of participation is stated as beta, reference, or co-development · Expectations in return are recorded for each partner

**出口信号**　Recruitment for UAT/beta in Verify is a named pipeline, not a cold start.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L80)　Scope of participation is stated as beta, reference, or co-development.

**Accelerated MVP**　optional when the MVP has no external design partners　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L392](PDLC-AWS-Build#aws-l392)、[L397](PDLC-AWS-Build#aws-l397)、[L399](PDLC-AWS-Build#aws-l399)、[L400](PDLC-AWS-Build#aws-l400)、[L401](PDLC-AWS-Build#aws-l401)、[L403](PDLC-AWS-Build#aws-l403)、[L404](PDLC-AWS-Build#aws-l404)、[L405](PDLC-AWS-Build#aws-l405)、[L406](PDLC-AWS-Build#aws-l406)、[L407](PDLC-AWS-Build#aws-l407)、[L408](PDLC-AWS-Build#aws-l408)、[L409](PDLC-AWS-Build#aws-l409)、[L410](PDLC-AWS-Build#aws-l410)、[L411](PDLC-AWS-Build#aws-l411)、[L412](PDLC-AWS-Build#aws-l412)、[L413](PDLC-AWS-Build#aws-l413)、[L414](PDLC-AWS-Build#aws-l414)、[L415](PDLC-AWS-Build#aws-l415)、[L416](PDLC-AWS-Build#aws-l416)、[L418](PDLC-AWS-Build#aws-l418)、[L419](PDLC-AWS-Build#aws-l419)、[L420](PDLC-AWS-Build#aws-l420)、[L421](PDLC-AWS-Build#aws-l421)、[L422](PDLC-AWS-Build#aws-l422)、[L423](PDLC-AWS-Build#aws-l423)、[L424](PDLC-AWS-Build#aws-l424)、[L425](PDLC-AWS-Build#aws-l425)、[L426](PDLC-AWS-Build#aws-l426)、[L427](PDLC-AWS-Build#aws-l427)、[L428](PDLC-AWS-Build#aws-l428)

<a name="aws-l398"></a>

### L398 · Outcome · accepted increments

本书的实践关联　[P18](PDLC-AWS-Practices#aws-p18) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L398) Progress review &amp; increment acceptance → [accepted increments](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/accepted-increments.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-5-build)　·　Stakeholders Project Manager

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-5-build)、[project-manager R](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**用途与限制**　同一有效候选满足约定接受条件，且由真实有权接收者处理；主责、共同检查和最终效力须查组织授权。

**对象**　Work delivered during an iteration has been inspected against acceptance criteria and formally accepted by the Product Owner and Project Manager.

**进入条件**　- Increment meets Definition of Done · - Acceptance criteria are testable and met

**原件完成判据**　Accepted items list the date and reviewer · Rejected items cite the reason and return path to backlog · Stakeholder demo record is attached or linked

**出口信号**　Accepted increments count toward scope complete; rejected items return to the backlog.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L78)　Accepted items list the date and reviewer.

**Accelerated MVP**　required — someone has to say &quot;this is the MVP, we&#x27;re done for now&quot;　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L392](PDLC-AWS-Build#aws-l392)、[L397](PDLC-AWS-Build#aws-l397)、[L399](PDLC-AWS-Build#aws-l399)、[L400](PDLC-AWS-Build#aws-l400)、[L401](PDLC-AWS-Build#aws-l401)、[L403](PDLC-AWS-Build#aws-l403)、[L404](PDLC-AWS-Build#aws-l404)、[L405](PDLC-AWS-Build#aws-l405)、[L406](PDLC-AWS-Build#aws-l406)、[L407](PDLC-AWS-Build#aws-l407)、[L408](PDLC-AWS-Build#aws-l408)、[L409](PDLC-AWS-Build#aws-l409)、[L410](PDLC-AWS-Build#aws-l410)、[L411](PDLC-AWS-Build#aws-l411)、[L412](PDLC-AWS-Build#aws-l412)、[L413](PDLC-AWS-Build#aws-l413)、[L414](PDLC-AWS-Build#aws-l414)、[L415](PDLC-AWS-Build#aws-l415)、[L416](PDLC-AWS-Build#aws-l416)、[L418](PDLC-AWS-Build#aws-l418)、[L419](PDLC-AWS-Build#aws-l419)、[L420](PDLC-AWS-Build#aws-l420)、[L421](PDLC-AWS-Build#aws-l421)、[L422](PDLC-AWS-Build#aws-l422)、[L423](PDLC-AWS-Build#aws-l423)、[L424](PDLC-AWS-Build#aws-l424)、[L425](PDLC-AWS-Build#aws-l425)、[L426](PDLC-AWS-Build#aws-l426)、[L427](PDLC-AWS-Build#aws-l427)、[L428](PDLC-AWS-Build#aws-l428)

<a name="aws-l417"></a>

### L417 · Outcome · resolved technical blockers

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09) · [P14](PDLC-AWS-Practices#aws-p14)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L417) Resolve technical blockers → [resolved technical blockers](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/resolved-technical-blockers.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-5-build)　·　Stakeholders 

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-5-build)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**用途与限制**　原技术阻碍对应的条件已解决且可继续，保留受影响对象与复验，不凭一条“已处理”。

**对象**　A running log of technical blockers the Architect has resolved during build — the pattern clarifications, dependency unblocks, and design-intent guidance that kept engineering moving.

**进入条件**　- Engineering teams raising blockers visibly · - Architect available in the build cadence

**原件完成判据**　Every blocker entry identifies the team impacted and the resolution · Resulting ADR updates are linked · Pattern reuse opportunities uncovered are recorded

**出口信号**　Engineering experience of architecture is &#x27;helpful&#x27; rather than &#x27;gatekeeper&#x27;.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L81)　Every blocker entry identifies the team impacted and the resolution.

**Accelerated MVP**　required — blockers are blockers　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L392](PDLC-AWS-Build#aws-l392)、[L397](PDLC-AWS-Build#aws-l397)、[L399](PDLC-AWS-Build#aws-l399)、[L400](PDLC-AWS-Build#aws-l400)、[L401](PDLC-AWS-Build#aws-l401)、[L403](PDLC-AWS-Build#aws-l403)、[L404](PDLC-AWS-Build#aws-l404)、[L405](PDLC-AWS-Build#aws-l405)、[L406](PDLC-AWS-Build#aws-l406)、[L407](PDLC-AWS-Build#aws-l407)、[L408](PDLC-AWS-Build#aws-l408)、[L409](PDLC-AWS-Build#aws-l409)、[L410](PDLC-AWS-Build#aws-l410)、[L411](PDLC-AWS-Build#aws-l411)、[L412](PDLC-AWS-Build#aws-l412)、[L413](PDLC-AWS-Build#aws-l413)、[L414](PDLC-AWS-Build#aws-l414)、[L415](PDLC-AWS-Build#aws-l415)、[L416](PDLC-AWS-Build#aws-l416)、[L418](PDLC-AWS-Build#aws-l418)、[L419](PDLC-AWS-Build#aws-l419)、[L420](PDLC-AWS-Build#aws-l420)、[L421](PDLC-AWS-Build#aws-l421)、[L422](PDLC-AWS-Build#aws-l422)、[L423](PDLC-AWS-Build#aws-l423)、[L424](PDLC-AWS-Build#aws-l424)、[L425](PDLC-AWS-Build#aws-l425)、[L426](PDLC-AWS-Build#aws-l426)、[L427](PDLC-AWS-Build#aws-l427)、[L428](PDLC-AWS-Build#aws-l428)

## Artifact · 可供检验的成果（31）

<a name="aws-l392"></a>

### L392 · Artifact · executive status update

本书的实践关联　[P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L392) Executive checkpoint review → [executive status update](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/executive-status-update.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The Sponsor&#x27;s concise, recurring briefing to executive peers — board, executive staff, portfolio steering — on what&#x27;s happening in Build. Progress against baseline, emerging risks, decisions needed, and asks for air-cover. Shorter than the PM&#x27;s status report, pitched one level higher.

**依赖**　- Weekly/biweekly status report and feature/epic status report · - Risk register and RAID log · - Budget burn report · - Change control package and scope-change decisions · - Business-case reconfirmation signals

**原件完成判据**　Headline sentence states on track / at risk / off track with the why · Progress against committed baseline and major milestones is shown · Top 2-3 risks are listed with mitigations in flight · Decisions or air-cover requests are explicitly named · Material scope, budget, or timeline changes since last update are listed

**谁据此判断**　- Board and executive staff — portfolio-level governance · - Peer Sponsors — coordinate cross-initiative impacts · - Finance — tracks commitment against authorization · - PMO — rolls up to portfolio dashboards

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L57)　Headline sentence states on track / at risk / off track with the why.

**Accelerated MVP**　optional when there is no executive audience　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l397"></a>

### L397 · Artifact · governance briefing

本书的实践关联　[P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L397) Steering / board progress briefing → [governance briefing](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/governance-briefing.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-5-build)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　A formal briefing artifact for steering committees, boards, or portfolio reviews — deeper than the executive status update, with the strategic narrative, investment posture, and any portfolio-level decisions the initiative needs.

**依赖**　- Executive status update · - Business-case reconfirmation or reset · - Budget burn report and feature/epic status report · - Risk register and RAID log · - Commercial signals from Sales &amp; Marketing (design partners, early pipeline)

**原件完成判据**　Strategic recap states the bet, why now, and expected outcome · Milestones hit and milestones at risk are listed with reasoning · Investment posture compares burn to commitment · Each material risk names the decision-owner and the ask · Explicit recommendations and decisions sought are stated

**谁据此判断**　- Board and steering committee — portfolio-level decisions · - CFO and Finance partners — investment oversight · - Other Sponsors in the portfolio — coordinate overlapping bets · - PMO — ensures the record reflects decisions taken

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L60)　Explicit recommendations and decisions sought are stated.

**Accelerated MVP**　optional when there is no governance forum　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l399"></a>

### L399 · Artifact · process improvement actions

本书的实践关联　[P30](PDLC-AWS-Practices#aws-p30)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L399) Process improvement review → [process improvement actions](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/process-improvement-actions.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §125](PDLC-04-Practices#pdlc-s125)

**对象**　The running list of delivery-process improvements generated from retrospectives and team observations during Build — specific, owned actions to reduce friction, not a retro-notes dump. Each item has an owner, a target date, and a success signal.

**依赖**　- Retrospective notes from iteration ceremonies · - Cross-team sync notes · - Updated RAID log entries · - Budget burn and velocity trends · - Voice-of-the-team signals (surveys, 1:1 themes)

**原件完成判据**　Every action item carries an owner, target date, and success signal · Each entry cites the source retro or observation · Status and changes since last review are recorded · Experiments in progress state what they are measuring · Retired actions capture the outcome

**谁据此判断**　- Delivery team — executes the actions · - Engineering Manager — supports actions needing investment · - Product Owner — sees where process pain affects throughput · - Business Analyst — captures which actions later feed lessons learned

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L68)　Every action item carries an owner, target date, and success signal.

**Accelerated MVP**　optional when retros drive improvement directly　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l400"></a>

### L400 · Artifact · vulnerability scan report

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L400) Security scanning (SAST/SCA) → [vulnerability scan report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/vulnerability-scan-report.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-5-build)　·　Stakeholders Developer

Role 卡对照　[developer R](PDLC-AWS-Role-Developer#aws-5-build)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-5-build)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The current state of findings from automated security tooling — SAST, SCA, secret scanning, container/image scans — aggregated across the codebase and pipeline runs, with severity, status, and owner per finding.

**依赖**　- Working CI/CD pipeline and pipeline security controls · - Threat model for severity calibration · - Reviewed code metadata · - Dependency and SBOM data · - Product Security team feedback

**原件完成判据**　Findings inventory lists tool, severity, and confidence · Trend over time separates new, resolved, and aged counts · Ownership is assigned by component or team for every finding · False-positive triage state records a suppression rationale · SLA status identifies which findings are past the remediation window

**谁据此判断**　- Developers — remediate assigned findings · - Triaged vulnerabilities artifact consumes these entries for active management · - Release Manager — references SLA status at promotion gates · - Auditors — use report as evidence of scanning coverage and follow-through

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L76)　SLA status identifies which findings are past the remediation window.

**Accelerated MVP**　required — automated scans are free and non-negotiable　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l401"></a>

### L401 · Artifact · triaged vulnerabilities

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L401) Vulnerability triage &amp; remediation SLA tracking → [triaged vulnerabilities](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/triaged-vulnerabilities.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-5-build)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The actively-managed subset of scan findings — decided, owned, and on a remediation clock. Each entry has a call (fix, suppress, accept), an owner, an SLA by severity, and a visible aging indicator.

**依赖**　- Vulnerability scan report · - Threat model and exploit-context for severity calibration · - Developer and architect input on feasibility/cost of fix · - Applicable regulations for mandatory patching SLAs · - Reviewed code status (what&#x27;s already been addressed)

**原件完成判据**　Every finding has a decision of fix, suppress, or accept and a decision-maker · Severity, owner, and remediation-by date are captured per entry · Aging against SLA is shown and overdues are flagged · Each entry links to a remediation PR or waiver record · Summary metrics cover counts by severity and SLA compliance

**谁据此判断**　- Developers — work remediation against the queue · - Release Manager — gates promotion on SLA-compliant posture · - Product Sponsor — sees summary when risk-acceptance needs approval · - Auditors — evidence of active vulnerability management

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L73)　Every finding has a decision of fix, suppress, or accept and a decision-maker.

**Accelerated MVP**　required — someone has to decide fix, defer, or accept　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l402"></a>

### L402 · Artifact · MVP

本书的实践关联　[P14](PDLC-AWS-Practices#aws-p14)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L402) MVP delivery → [MVP](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/mvp.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders Product Owner

Role 卡对照　角色分配表未单列此件，见本页说明。　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**对象**　The first iteration of the product — a working, end-to-end slice that realizes the MVP scope statement and acts as the starting point to evolve from. It is not a prototype and not a feature-complete release: it is the smallest coherent version that a real user can use and that the team can learn from. · The MVP is a composite artifact — it is assembled from feature code, automated test suite, instrumented code, and related Build outputs — but it is tracked distinctly because &quot;is the first iteration ready?&quot; is a different question from &quot;is each component ready?&quot;

**依赖**　- MVP scope statement — the agreed boundary of this first iteration · - outcome hypothesis and KPI definitions — what this iteration is meant to learn or move · - build-ready package and the Design artifacts it carries · - prioritized backlog sequenced so the earliest items compose into an end-to-end slice

**原件完成判据**　Every must-have from the MVP scope statement is implemented end-to-end · A real user can complete the core journey in a non-local environment without dev assistance · Telemetry emits the signals the team needs to learn from first-iteration use · Known limitations are documented so stakeholders can set expectations · The MVP is tagged or versioned so later iterations can diff against it

**谁据此判断**　- Product Owner — accepts the first iteration and sequences what evolves next · - QA/Tester — validates end-to-end behavior under real-world conditions in Verify · - UI/UX Designer — tests usability assumptions against actual use · - Business Analyst — compares observed behavior to the outcome hypothesis · - Sponsor — uses it to reconfirm or reset the business case

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L67)　First iteration is tagged and every must-have from the MVP scope statement is working end-to-end.

**Accelerated MVP**　required — this is the artifact the accelerated path delivers　·　两个导航副本均缺本卡。

输入　[L121](PDLC-AWS-Discover#aws-l121)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L266](PDLC-AWS-Design#aws-l266)、[L325](PDLC-AWS-Plan#aws-l325)

文中引用　[L172](PDLC-AWS-Define#aws-l172)、[L404](PDLC-AWS-Build#aws-l404)、[L408](PDLC-AWS-Build#aws-l408)、[L410](PDLC-AWS-Build#aws-l410)、[L411](PDLC-AWS-Build#aws-l411)

<a name="aws-l403"></a>

### L403 · Artifact · implemented workitems

本书的实践关联　[P14](PDLC-AWS-Practices#aws-p14)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L403) Review &amp; code workitems → [implemented workitems](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/implemented-workitems.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-5-build)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**对象**　Work items taken from the backlog through to code-complete — committed, reviewed, and satisfying their acceptance criteria. The daily output of Build, tracked at the item level rather than the code level.

**依赖**　- Delivery-ready work items and clarified requirements · - Design specifications and API specifications · - Automated test suite and test plan · - Reviewed code status · - Definition of Done

**原件完成判据**　Each closed item links to its commits, PRs, and tests · Deviations from original acceptance criteria carry a rationale · DoD checklist is completed per item · Handoffs to QA, Tech Writer, or other roles are recorded where relevant · Follow-up items spawned during implementation are captured as new items

**谁据此判断**　- QA/Tester — picks up items for verification · - Product Owner — accepts at iteration review · - Project Manager — rolls up into feature/epic status · - Release Manager — composes release content from closed items

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L61)　DoD checklist is completed per item.

**Accelerated MVP**　required — these are the MVP　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l404"></a>

### L404 · Artifact · feature code

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10) · [P14](PDLC-AWS-Practices#aws-p14)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L404) New feature development → [feature code](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/feature-code.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-5-build)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**对象**　The actual application code that implements a feature — source, tests, migrations, config, and documentation as-code. The primary output of the Build phase and the medium in which most decisions ultimately live.

**依赖**　- Design specification and API specification · - Architecture document, ADRs, and enabler backlog · - Telemetry plan and feature flag plan · - Testable acceptance criteria and test plan · - Reviewed code and prior related patterns in the repo

**原件完成判据**　Production source implements the stated acceptance criteria · Unit and integration tests accompany the change · Schema migrations and risky config changes sit behind flags · Telemetry and structured logging match the telemetry plan · The commit or PR links to the originating work item

**谁据此判断**　- Reviewers — evaluate for correctness, maintainability, and NFR fit · - QA/Tester — tests the running behavior · - SRE — operates the service this code becomes · - Future developers — extend, debug, and maintain

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L58)　Unit and integration tests accompany the change.

**Accelerated MVP**　required — the MVP is code　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L402](PDLC-AWS-Build#aws-l402)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l405"></a>

### L405 · Artifact · reviewed code

本书的实践关联　[P15](PDLC-AWS-Practices#aws-p15)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L405) Code review → [reviewed code](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/reviewed-code.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders Security &amp; Compliance

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-5-build)、[security-compliance R](PDLC-AWS-Role-SecurityCompliance#aws-5-build)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**对象**　Code that&#x27;s been reviewed by a peer (and Security where risk warrants) against the team&#x27;s review standard — correctness, maintainability, security, NFR conformance, test adequacy — with review comments resolved or explicitly deferred.

**依赖**　- Feature code and supporting tests · - Changelog review process and merge-gate rules · - Approved security patterns and conformance findings · - Architecture document and ADRs · - Lint/static-analysis report

**原件完成判据**　Every review comment is resolved or carries a deferral rationale · Required approvers for the change class are evidenced · Security review outcome is present where risk or classification demands it · Items intentionally out of scope link to follow-ups · Merge decision records the approvers

**谁据此判断**　- Author — integrates feedback and merges · - Security &amp; Compliance — verifies sensitive changes met review requirements · - Architect — uses patterns to spot conformance issues · - Future engineers — review history as context when revisiting the code

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L71)　Every review comment is resolved or carries a deferral rationale.

**Accelerated MVP**　required — every change gets a second pair of eyes　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l406"></a>

### L406 · Artifact · merged code in main branch

本书的实践关联　[P14](PDLC-AWS-Practices#aws-p14) · [P15](PDLC-AWS-Practices#aws-p15) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L406) Merge code → [merged code in main branch](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/merged-code-in-main-branch.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-5-build)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**对象**　Reviewed code integrated into the main branch through the merge process — all gates passed, pipeline green, changelog entry captured. The state of main is the canonical build-ready snapshot at any moment.

**依赖**　- Reviewed code · - Working CI/CD pipeline · - Changelog review process · - Feature flag plan (for gating incomplete features behind flags) · - Lint/static-analysis and vulnerability scan outcomes

**原件完成判据**　Merged commits use conventional messages that survive tooling · Pipeline record shows green tests, scans, and artifact signing · Changelog entry references the originating work item · Branch protection evidence (required reviewers, checks) is present · A tag or build artifact is produced by the merge

**谁据此判断**　- SRE and Release Manager — promote from main to environments · - QA/Tester — tests against main-built artifacts · - Developers — rebase and build on top of current main · - Audit tooling — uses merge history for change traceability

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L66)　Pipeline record shows green tests, scans, and artifact signing.

**Accelerated MVP**　required — trunk is where the MVP lives　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l407"></a>

### L407 · Artifact · lint/static-analysis report

本书的实践关联　[P15](PDLC-AWS-Practices#aws-p15)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L407) Static analysis / linting → [lint/static-analysis report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/lint-static-analysis-report.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-5-build)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**对象**　The output of lint, formatter, type-checker, and non-security static-analysis tooling across the codebase — surfacing code-quality and maintainability issues, style violations, and known-bug patterns. Typically produced automatically in CI and consumed per PR.

**依赖**　- Working CI/CD pipeline · - Rule-set decisions made during Plan (style, formatter, type-check strictness) · - Reviewed code rules (what blocks merge) · - Architecture and API specifications (for architectural linters) · - Developer tooling (IDE integration)

**原件完成判据**　Findings list file, severity, and rule-id · Delta from previous run distinguishes new from pre-existing · Every suppression carries a rationale · Rule-set version and any project-local tuning are recorded · Metrics cover warning density and trend

**谁据此判断**　- Developers — fix findings before merge · - Architect — reviews new architectural-rule violations · - Engineering leads — watch trend and tighten rules over time · - Reviewers — use clean reports as a baseline expectation

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L64)　Delta from previous run distinguishes new from pre-existing.

**Accelerated MVP**　slim — in-CI static analysis is the report　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l408"></a>

### L408 · Artifact · instrumented code

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04) · [P14](PDLC-AWS-Practices#aws-p14) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L408) Telemetry implementation → [instrumented code](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/instrumented-code.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-5-build)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　Feature code that emits the events, metrics, logs, and traces called for by the telemetry plan — correctly named, correctly tagged, and verified at test time. Not &quot;we&#x27;ll add logging later&quot; — first-class output alongside functional code.

**依赖**　- Telemetry plan and event catalog · - SLO and KPI definitions · - Data model and classification · - Logging and tracing libraries from the platform · - Correlation-ID conventions

**原件完成判据**　Structured log statements cover the meaningful events in the telemetry plan · Metrics are registered and emitted with correct labels and dimensions · Trace spans wrap cross-service calls and critical units · PII and classification handling matches policy · Tests assert emission shape for the key signals

**谁据此判断**　- SRE — builds dashboards and alerts from emitted signals · - Business Analyst — maps events to KPI dashboards · - Customer Support — diagnoses issues with logs and traces · - Verified KPI telemetry artifact in Verify confirms emission against this output

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L62)　Structured log statements cover the meaningful events in the telemetry plan.

**Accelerated MVP**　required — the MVP without telemetry is a prototype　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L402](PDLC-AWS-Build#aws-l402)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l409"></a>

### L409 · Artifact · generated API docs

本书的实践关联　[P23](PDLC-AWS-Practices#aws-p23)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L409) Inline / API code documentation → [generated API docs](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/generated-api-docs.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-5-build)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　Machine-generated API reference — OpenAPI/Swagger, GraphQL schema, protobuf docs, or equivalent — plus the inline code documentation it derives from. Updated automatically with code changes so drift is impossible.

**依赖**　- API specification (design-time source of truth) · - Feature code with doc-comments · - Docs toolchain in the CI pipeline · - Style conventions (naming, example formats) · - API governance rules

**原件完成判据**　Every published endpoint or operation has a generated reference entry · Request and response schemas include examples · Auth requirements and error model are documented · Versioning and deprecation markers are present where applicable · The build artifact is published to the docs portal per commit

**谁据此判断**　- Consumers of the API (internal and external developers) · - Technical Writer — layers narrative docs on top of the reference · - QA/Tester — uses generated schemas for contract and fuzz tests · - Sales &amp; Marketing — uses API surface in battlecards for technical buyers

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L59)　Every published endpoint or operation has a generated reference entry.

**Accelerated MVP**　slim when the API surface is small — generated docs on the endpoints that exist　·　两个导航副本均缺此项裁剪说明。

被引　[L254](PDLC-AWS-Design#aws-l254)、[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l410"></a>

### L410 · Artifact · automated test suite

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L410) Develop tests → [automated test suite](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/automated-test-suite.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-5-build)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　The living, versioned collection of automated tests — unit, integration, contract, end-to-end, and specialist checks (a11y, perf smoke, resilience) — that runs in CI and produces the regression signal every PR relies on.

**依赖**　- Test plan and testable acceptance criteria · - Feature code and API specification · - Design specification (for UI-level tests) · - Security test plan (SAST/DAST hooks into suite) · - Pipeline stages and runtime budgets

**原件完成判据**　Tests are organized by level and risk area · Every test file or package has a named owner · Flaky tests are identified and tracked in a quarantine process · Runtime budgets are stated per suite and pipeline stage · Acceptance criteria coverage is traceable via a test-to-requirement map

**谁据此判断**　- Developers — get fast local and PR feedback · - Release Manager — uses green suite as a promotion gate · - Integration test results artifact aggregates its runs · - QA/Tester leads — monitor coverage and flakiness metrics

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L49)　Acceptance criteria coverage is traceable via a test-to-requirement map.

**Accelerated MVP**　required — the MVP&#x27;s regression safety net　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L402](PDLC-AWS-Build#aws-l402)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l411"></a>

### L411 · Artifact · integration test results

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10) · [P14](PDLC-AWS-Practices#aws-p14) · [P16](PDLC-AWS-Practices#aws-p16) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L411) Integration testing → [integration test results](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/integration-test-results.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-5-build)　·　Stakeholders Developer

Role 卡对照　[developer R](PDLC-AWS-Role-Developer#aws-5-build)、[qa-tester A](PDLC-AWS-Role-QaTester#aws-5-build)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　The running record of integration-test outcomes — cross-service, cross-system, and contract tests — per build, per environment, with pass rates, flakiness, and top failure clusters. Owned by QA with heavy developer participation.

**依赖**　- Automated test suite and test plan · - Provisioned environments and integration map · - Feature code and API specifications · - Working CI/CD pipeline · - Telemetry for diagnosing intermittent failures

**原件完成判据**　Run history shows pass/fail counts per suite · Failure clusters are grouped by root cause · Every run is tagged with environment and build · Flaky tests are identified and their quarantine state is recorded · Evidence links (logs, traces) are attached for failed runs

**谁据此判断**　- Developers — fix regressions and triage flake · - Release Manager — gates promotion on integration stability · - QA/Tester leads — monitor coverage of integration points · - SRE — sees integration signals that correlate with production risk

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L63)　Every run is tagged with environment and build.

**Accelerated MVP**　required — the integration points the MVP uses have to work　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L402](PDLC-AWS-Build#aws-l402)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l412"></a>

### L412 · Artifact · clarified requirements

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L412) Requirements clarification support → [clarified requirements](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/clarified-requirements.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-5-build)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The ongoing answers to the requirements-questions-log — what the team asked during Build, how it was clarified, and how the underlying requirements or acceptance criteria changed as a result. Maintains the single source of truth even as nuance emerges.

**依赖**　- Requirements questions log (from Developer/QA) · - Approved requirements and testable acceptance criteria · - Design specification and API specification · - Product Owner direction on priority trade-offs · - Stakeholder input where the change alters scope

**原件完成判据**　Each clarification records the date and asker · Updated acceptance criteria or requirement text is captured · Rationale names the approver for each decision · Impact notes identify tests to update and stakeholders to notify · Links connect the originating work item to the updated requirement

**谁据此判断**　- Developers and QA — build and test to the updated criteria · - Product Owner — confirms decisions and scope implications · - Traceability matrix maintenance for updated links · - Auditors — evidence of managed requirements change

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L53)　Rationale names the approver for each decision.

**Accelerated MVP**　slim — questions answered in-thread, linked from the work item　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l413"></a>

### L413 · Artifact · change impact report

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L413) Scope-change impact analysis → [change impact report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/change-impact-report.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-5-build)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The BA&#x27;s analysis of a proposed scope change — what it affects across requirements, tests, data, processes, and downstream consumers, plus the benefits and risks of doing or not doing it. Feeds the change-control package.

**依赖**　- Traceability matrix and approved requirements · - Technical impact analysis (architecture-side) · - Security control requirements and privacy impact assessment · - Stakeholder comms plan (who must be notified) · - Benefits plan (benefit implications of the change)

**原件完成判据**　Change statement identifies the requester · Affected requirements are classified as new, modified, or retired with traceability impact · Downstream systems, processes, and teams affected are named · Benefits and risks of approving vs. deferring are both stated · Recommendation includes written rationale

**谁据此判断**　- Product Owner and Sponsor — approve/reject through change control · - Project Manager — folds into the change control package · - Architect and Security — respond to technical and control impacts · - QA/Tester — updates test plan and coverage

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L52)　Benefits and risks of approving vs. deferring are both stated.

**Accelerated MVP**　optional when the MVP is contained to its own codebase　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l414"></a>

### L414 · Artifact · assumptions &amp; benefits-tracking log

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L414) In-flight benefits &amp; assumptions tracking → [assumptions &amp; benefits-tracking log](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/assumptions-benefits-tracking-log.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-5-build)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The running check on the business-case assumptions and expected benefits as Build reveals new information — which assumptions still hold, which have broken, and what that means for the ROI commitment. Sits under the benefits plan but gets active maintenance through Build.

**依赖**　- Approved benefits plan and ROI model · - Integration test results and telemetry emerging in test · - Market/customer intel from Sales &amp; Marketing · - Technical reality checks from Architect and Developer · - Scope-change decisions

**原件完成判据**　Every assumption shows a current status of holds, weakened, or broken · Each status change cites trigger evidence · Benefits at risk are named with magnitude · Recommended actions are listed for every weakened or broken assumption · Benefit re-baselining entries carry sign-off where needed

**谁据此判断**　- Product Sponsor — triggers business-case reconfirmation or reset · - Product Owner — adjusts backlog where benefits drivers have shifted · - Architect — reassesses technical choices driving economics · - Steering forum — uses the log in governance reviews

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L48)　Every assumption shows a current status of holds, weakened, or broken.

**Accelerated MVP**　slim — one doc listing &quot;assumptions holding or broken&quot; is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l415"></a>

### L415 · Artifact · requirements questions log

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L415) Raise requirements questions &amp; impediments → [requirements questions log](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/requirements-questions-log.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-5-build)　·　Stakeholders QA/Tester

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-5-build)、[qa-tester R](PDLC-AWS-Role-QaTester#aws-5-build)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The list of open questions raised by Devs and QA while implementing and testing — ambiguities, conflicts, edge cases, missing acceptance criteria — with who asked, when, who needs to answer, and the current state. The BA answers into clarified requirements.

**依赖**　- Testable acceptance criteria and delivery-ready work items · - Design specification and API specification · - Daily standups where questions surface · - Prior clarified-requirements decisions (often answer new questions)

**原件完成判据**　Each entry records question, context, and blocking status · Raised-by, raised-on, and target-responder are captured · Current state is tagged open, in discussion, answered, or closed · Each question links to the work item, design, or requirement in question · Resolved entries point to the clarified-requirements entry

**谁据此判断**　- Business Analyst — works the queue and produces clarified requirements · - Product Owner — decides priority and scope trade-offs · - Project Manager — tracks aging as an impediment signal · - QA/Tester — reuses answers to refine test cases

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L69)　Resolved entries point to the clarified-requirements entry.

**Accelerated MVP**　slim — threads on the work item or in a shared channel suffice　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l416"></a>

### L416 · Artifact · architecture status report

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L416) Architecture status input → [architecture status report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/architecture-status-report.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-5-build)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The Architect&#x27;s periodic status input to the PM&#x27;s status report — progress against the technical milestone plan, NFR posture, emerging technical risks, and architecture-level decisions needed. The engineering view the PM can&#x27;t generate alone.

**依赖**　- Technical milestone plan and integration map · - Conformance findings and updated ADRs · - Integration test results and performance trends · - Resolved technical blockers artifact · - Design guidance sessions

**原件完成判据**　Technical milestone progress is recorded with forecast dates · NFR trajectory covers perf, scale, and availability with measured values · Conformance posture names each material deviation from approved architecture · Technical risks list mitigation state for each entry · Every decision requested names the specific Sponsor, PO, or steering owner

**谁据此判断**　- Project Manager — rolls into weekly status report · - Product Sponsor — sees technical state in executive updates · - Architect peers and chief architect — portfolio technical view · - Steering or architecture review board — governance evidence

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L47)　NFR trajectory covers perf, scale, and availability with measured values.

**Accelerated MVP**　optional when architecture evolves inside the squad　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l418"></a>

### L418 · Artifact · technical impact analysis

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L418) Technical impact of scope changes → [technical impact analysis](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/technical-impact-analysis.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-5-build)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The Architect&#x27;s analysis of the technical consequences of a proposed scope change — what components, NFRs, integrations, and ADRs it touches, plus risk, effort, and sequence implications. Parallel to the BA&#x27;s change impact report but on the engineering side.

**依赖**　- Change impact report from the BA · - Architecture document, ADRs, and integration map · - Technical milestone plan · - Dependency list and vendor commitments · - Conformance findings (for areas already strained)

**原件完成判据**　Affected components and services are listed · NFR exposure across perf, scale, availability, and security is stated with magnitude · Integration or contract impact on other teams is named · ADRs to revisit are identified · Engineering effort estimate includes sequence disruption and mitigation options

**谁据此判断**　- Project Manager — includes it in the change control package · - Product Sponsor and PO — decide change under full information · - Developer leads — plan the work if approved · - Security — reviews for compensating control needs

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L72)　NFR exposure across perf, scale, availability, and security is stated with magnitude.

**Accelerated MVP**　slim — inline in the design guidance, not a separate doc　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l419"></a>

### L419 · Artifact · design guidance sessions

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L419) Technical design guidance &amp; pairing → [design guidance sessions](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/design-guidance-sessions.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-5-build)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The record of working sessions where the Architect engages directly with developers on implementation-level design — pairing, whiteboarding, pattern selection, reviewing non-trivial changes before they&#x27;re written. Lightweight notes, not formal documents.

**依赖**　- Architecture document and ADRs · - Feature code in progress and recent PRs · - Technical impact analyses · - Developer questions and impediment log · - Enabler backlog

**原件完成判据**　Each session records topic, participants, decision, and rationale · Sketches, prototypes, or RFC drafts produced are linked · Follow-up items list ADR updates, enabler items, or pattern write-ups needed · Open questions parked for broader discussion are captured · Related work items affected are cross-linked

**谁据此判断**　- Developers in the session — implement to the agreed direction · - Broader team — learns patterns through notes and follow-up ADRs · - Architect — spots systemic patterns that need ADRs or training · - Architect peers — reuse decisions across teams

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L56)　Each session records topic, participants, decision, and rationale.

**Accelerated MVP**　slim — recorded decisions in ADRs or the work item　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l420"></a>

### L420 · Artifact · conformance findings

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09) · [P15](PDLC-AWS-Practices#aws-p15)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L420) Architecture conformance review → [conformance findings](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/conformance-findings.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-5-build)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　Findings from periodic architecture conformance reviews — where implementation has drifted from approved patterns, NFRs, data model, or integration contracts. Per finding: severity, what&#x27;s deviating, why, and the remediation plan.

**依赖**　- Architecture document and ADRs · - Reviewed code, PR history, and dependency graphs · - Integration test results and performance data · - Design guidance session notes · - Updated ADRs from Build

**原件完成判据**　Every finding names the component or location affected · Severity is classified as blocker, major, or minor with the NFR or pattern in question · Root-cause notes accompany each finding · Remediation plan lists an owner and target date · Risk-accepted items carry an expiry and rationale

**谁据此判断**　- Developers — remediate findings assigned to them · - Architect — uses findings to update ADRs or enabler backlog · - Product Owner — sees cost of conformance debt and prioritizes remediation · - Release Manager — gates high-risk deviations from release

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L54)　Remediation plan lists an owner and target date per finding.

**Accelerated MVP**　optional when the squad owns the architecture it&#x27;s conforming to　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l421"></a>

### L421 · Artifact · updated ADRs

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L421) Update architecture decision records → [updated ADRs](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/updated-adrs.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-5-build)　·　[专业判断 §135](PDLC-05-Decisions#pdlc-s135)

**对象**　Architecture Decision Records — added, updated, or superseded during Build — capturing material decisions, the context that drove them, and the consequences accepted. Versioned with the code they govern.

**依赖**　- Design guidance sessions and conformance findings · - Technical impact analyses · - Architecture document and integration map · - Test and production feedback that invalidates a prior decision · - Decision log from design reviews

**原件完成判据**　Each ADR carries a title, status, and date · Context that made the decision necessary is documented · Options considered and their trade-offs are listed · Chosen option states both positive and negative consequences · Author and approvers are named

**谁据此判断**　- Developers — consult before making aligned decisions · - Architect peers — review and carry decisions across teams · - Product Owner — sees technical trade-offs that affect timeline or capability · - Future engineers — inherit the reasoning, not just the code

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L74)　Chosen option states both positive and negative consequences.

**Accelerated MVP**　required — decisions change; ADRs track why　·　两个导航副本均缺此项裁剪说明。

被引　[L250](PDLC-AWS-Design#aws-l250)、[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l422"></a>

### L422 · Artifact · weekly/biweekly status report

本书的实践关联　[P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L422) Sponsor/PO status report preparation → [weekly/biweekly status report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/weekly-biweekly-status-report.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The PM&#x27;s recurring delivery status — progress against baseline, feature/epic state, top risks and issues, scope changes, budget burn, and help-needed. Written for the Sponsor and PO; detailed enough that the exec status update can be derived from it.

**依赖**　- Feature/epic status report · - RAID log and risk register · - Budget burn report · - Architecture status report and security/compliance inputs · - Iteration plan and assigned workitems

**原件完成判据**　Overall RAG includes a one-line rationale · Progress is shown against baseline milestones · Top 3-5 risks and issues list mitigation state · Budget and burn position is stated · Every help-needed ask names a decision owner

**谁据此判断**　- Product Sponsor — derives executive status update · - Product Owner — sees delivery health against backlog sequence · - Governance forums — PMO, steering · - Adjacent PMs — coordinate cross-initiative touchpoints

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L77)　Every help-needed ask names a decision owner.

**Accelerated MVP**　optional when status lives on the board and in demos　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l423"></a>

### L423 · Artifact · change control package

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L423) Scope-change impact coordination → [change control package](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/change-control-package.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §135](PDLC-05-Decisions#pdlc-s135)

**对象**　The bundled artifact presented to decision-makers for a scope, schedule, or budget change — consolidates the BA&#x27;s change impact report, Architect&#x27;s technical impact analysis, cost delta, risk posture, and recommended decision with alternatives.

**依赖**　- Change impact report and technical impact analysis · - Baselined schedule and budget burn report · - Security control requirements (if the change affects controls) · - RAID log and feature/epic status report · - Stakeholder comms plan for notification post-decision

**原件完成判据**　Change request summary identifies the requestor · Change impact report and technical impact analysis are attached · Schedule, cost, and scope deltas each state a confidence level · Recommendation is stated with at least one alternative · Decision record slot is populated with outcome, decider, and date

**谁据此判断**　- Product Sponsor and PO — make the call · - Architect and Security — attest to technical/control impact · - Finance — updates budget authorization · - Project Manager — updates baseline and downstream plans

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L51)　Decision record slot is populated with outcome, decider, and date.

**Accelerated MVP**　optional when change control is the PO&#x27;s call　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l424"></a>

### L424 · Artifact · updated RAID log

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L424) RAID log maintenance → [updated RAID log](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/updated-raid-log.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The Build-phase evolution of the RAID log set up in Plan — Risks, Assumptions, Issues, Dependencies maintained with fresh state as the initiative progresses. Evidence that governance is active, not just installed.

**依赖**　- Original RAID log from Plan · - Cross-team sync notes and daily standups · - Architecture status, security findings, and incident signals · - Scope-change decisions · - Vendor and dependency updates

**原件完成判据**　Items updated this cycle show state changes with evidence · New items list owner, trigger, and mitigation · Retired items record the outcome · Aging indicators flag items stuck too long · Summary metrics cover open, overdue, and aging counts

**谁据此判断**　- Product Sponsor — reviews top items in steering and exec updates · - Architect and Security — own their technical/compliance items · - PMO and governance forums — cadence reviews · - Adjacent PMs — coordinate cross-initiative dependencies

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L75)　Items updated this cycle show state changes with evidence.

**Accelerated MVP**　slim — the RAID log itself is already slim　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l425"></a>

### L425 · Artifact · cross-team sync notes

本书的实践关联　[P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L425) Cross-team sync facilitation → [cross-team sync notes](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/cross-team-sync-notes.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　Running notes from dependency and cross-team sync meetings — commitments made, dates exchanged, blockers surfaced, risks raised. Captures the inter-team operating contract that the RAID log and status depend on.

**依赖**　- Dependency list and integration map · - RAID log and risk register · - Feature/epic status and technical milestone plan · - Other teams&#x27; schedules and published commitments

**原件完成判据**　Meeting date, attendees, and agenda are recorded · Each commitment names the party, date, and confidence · Decisions list the alternatives considered · Every action item carries an owner and due date · Dependency changes to record in the RAID log are flagged

**谁据此判断**　- Project Manager — updates RAID and status based on sync outcomes · - Architect and Developers — execute to the technical commitments · - Product Owner — sees scope implications of dependency slips · - Other teams — confirm or dispute the record before it hardens

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L55)　Each commitment names the party, date, and confidence.

**Accelerated MVP**　optional when the MVP is single-squad　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l426"></a>

### L426 · Artifact · budget burn report

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L426) Budget &amp; burn tracking → [budget burn report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/budget-burn-report.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　A period view of actuals vs. baseline spend — people, cloud/infra, vendor, tooling — with forecast to completion and variance commentary. The financial companion to the feature/epic status report.

**依赖**　- Baselined budget and resource schedule · - Actuals from finance systems, cloud billing, vendor invoices · - Change control package outcomes · - Resource schedule changes · - Vendor SOW and partner commitments

**原件完成判据**　Spend to date is shown by category against plan · Forecast to completion includes a stated confidence level · Material variances carry a written explanation · Commitments and actuals are separated (POs issued vs. invoices received) · Reserve drawdown status is current

**谁据此判断**　- Product Sponsor — uses it in executive updates and steering · - Finance — reconciles against authorization and accruals · - Product Owner — trades scope vs. spend where forecast moves · - Procurement — aligns vendor commitments to actual need

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L50)　Forecast to completion includes a stated confidence level.

**Accelerated MVP**　optional when the MVP has no separate budget line　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l427"></a>

### L427 · Artifact · managed vendor deliverables

本书的实践关联　[P13](PDLC-AWS-Practices#aws-p13)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L427) Vendor &amp; contract management → [managed vendor deliverables](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/managed-vendor-deliverables.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-5-build)　·　[专业判断 §230](PDLC-07-Operations#pdlc-s230)

**对象**　The tracked set of vendor and partner deliverables on the critical path — SOW milestones, acceptance state, invoice and payment status, escalation history, and risks. Makes external work as visible and managed as internal work.

**依赖**　- Vendor SOWs and master agreements · - Procurement records and budget burn · - Vendor selection process outputs · - RAID log entries for vendor risks · - Security &amp; Compliance vendor risk assessment

**原件完成判据**　Each vendor entry references the SOW and names a primary contact · Milestone table shows committed date, current forecast, and actuals · Acceptance status and sign-off evidence are recorded per milestone · Invoice and PO status is tied to milestones · Escalation history is current and contractual remedies are identified

**谁据此判断**　- Project Manager — decides when to escalate or replace · - Product Sponsor — steps in when executive pressure is required · - Architect and Security — validate deliverable acceptance technically · - Procurement and Finance — handle commercial consequences

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L65)　Acceptance status and sign-off evidence are recorded per milestone.

**Accelerated MVP**　optional when no vendor is in scope　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)

<a name="aws-l428"></a>

### L428 · Artifact · reviewed change log

本书的实践关联　[P15](PDLC-AWS-Practices#aws-p15) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L428) Review incoming changes (changelog) → [reviewed change log](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/reviewed-change-log.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-5-build)　·　Stakeholders 原卡未列

Role 卡对照　[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-5-build)　·　[专业判断 §135](PDLC-05-Decisions#pdlc-s135)

**对象**　The SRE-reviewed, curated changelog from upstream merges — classified by risk, tagged for operational impact, and readied for inclusion in release notes and deployment runbooks. The operational cut of what engineering produced.

**依赖**　- Merged code in main and its commit/PR metadata · - Changelog review process from Plan · - Working CI/CD pipeline outputs (build/test signals) · - Feature flag plan state · - Architecture status and conformance findings

**原件完成判据**　Changes since previous review are grouped by service or component · Every change has a risk classification of routine, elevated, or emergency · Operational notes cover new alerts, migrations, flag toggles, or new dependencies · Items needing deployment-runbook updates are flagged · Items requiring stakeholder or customer-visible notice are identified

**谁据此判断**　- Release Manager — drafts release notes from the curated log · - SRE on-call — uses it during incident correlation · - Security &amp; Compliance — audits for controls impact · - Support and Docs — prepare user-facing change information

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/README.md#L70)　Every change has a risk classification of routine, elevated, or emergency.

**Accelerated MVP**　slim — PR reviews cover this for the MVP　·　两个导航副本均缺此项裁剪说明。

被引　[L393](PDLC-AWS-Build#aws-l393)、[L394](PDLC-AWS-Build#aws-l394)、[L395](PDLC-AWS-Build#aws-l395)、[L396](PDLC-AWS-Build#aws-l396)、[L398](PDLC-AWS-Build#aws-l398)、[L417](PDLC-AWS-Build#aws-l417)
