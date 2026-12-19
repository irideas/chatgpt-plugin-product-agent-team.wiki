# Plan（策划）· 哪些依赖已可兑现，哪些条件仍约束开工？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md)　·　[回到本书的判断](PDLC-03-Phases#pdlc-s050)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

资源承诺需落到承担者、环境和时间，测试计划与收益计划分别保护候选质量与投用后的价值判断。

**近邻反证**　同一计划若把意向排期当有效资源承诺，仍无法证明按期组合可得。

**可对读的原项**　[L318 approved resource commitment](PDLC-AWS-Plan#aws-l318) → [L321 baselined schedule &amp; budget commitment](PDLC-AWS-Plan#aws-l321) → [L326 delivery-ready work items](PDLC-AWS-Plan#aws-l326) → [L330 provisioned environments](PDLC-AWS-Plan#aws-l330) → [L331 working CI/CD pipeline](PDLC-AWS-Plan#aws-l331) → [L339 test plan](PDLC-AWS-Plan#aws-l339) → [L346 approved benefits plan](PDLC-AWS-Plan#aws-l346)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　PM 确认资源、依赖、预算、计划及风险，PO 排价值，BA 和 QA 维持可验证的接受依据，SRE 准备可用环境、流水线及运行目标，Release Manager 确认投放与回退安排。批准资源及排期形成相应基准，人员能否实际承接、环境能否用及恢复能否实演另证。例如，关键岗位只有读权限，研究可继续，要求写入的工作直到有获准的实际路径才开始。样例使用同名平台的测试办法是示例，可由能给出相同证据的手段替代。

**原阶段意图**　Plan stands up everything engineering needs to begin productively on day one: the team, environments, pipeline, test strategy, SLOs, governance, a decomposed work-ready backlog, and a baselined schedule. A strong Plan turns &#x27;we have a design&#x27; into &#x27;we&#x27;re shipping by Friday.&#x27; A weak Plan means engineering spends its first sprint building scaffolding instead of product. · Plan is coordinated primarily by the Project Manager (iteration planning, workitem management, feature/epic tracking, resource scheduling, risk register, governance cadence, RAID log). The Site Reliability Engineer provisions environments, sets up CI/CD, defines SLOs, and establishes the change-review process. The Architect plans analytics/telemetry, feature flags, technical enablers, and skills requirements. The QA/Tester drafts the test strategy. The Product Owner manages and decomposes the backlog. The Business Analyst authors the benefits realization and stakeholder communication plans. The Release Manager drafts the rollout &amp; rollback plan. Security &amp; Compliance defines pipeline security controls, compliance evidence plan, security test plan, and incident response plan. The Product Sponsor approves staffing, delivery baseline, escalation policy, benefits plan, and announces the kickoff. · Plan ends when the team has a baselined schedule &amp; budget commitment and approved resource commitment. Build can begin.

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-4-plan) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-4-plan) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-4-plan) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-4-plan) · [Architect](PDLC-AWS-Role-Architect#aws-4-plan) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-4-plan) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan) · [Developer](PDLC-AWS-Role-Developer#aws-4-plan) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-4-plan) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-4-plan) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-4-plan) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-4-plan) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-4-plan)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§053](PDLC-03-Phases#pdlc-s053)　资源承诺、环境可达、人员能独立承担和首次联合工作分别成立。查特定候选的开工条件。 [L318 approved resource commitment](PDLC-AWS-Plan#aws-l318)、[L319 skills requirement input](PDLC-AWS-Plan#aws-l319)、[L321 baselined schedule &amp; budget commitment](PDLC-AWS-Plan#aws-l321)、[L324 internal kickoff announcement](PDLC-AWS-Plan#aws-l324)、[L330 provisioned environments](PDLC-AWS-Plan#aws-l330)、[L331 working CI/CD pipeline](PDLC-AWS-Plan#aws-l331)、[L333 onboarded team](PDLC-AWS-Plan#aws-l333)、[L337 resource schedule](PDLC-AWS-Plan#aws-l337)

- [§051](PDLC-03-Phases#pdlc-s051)　排序要能说明哪个改变受保护、哪个推迟。进入待办或路线图不改变当前用户的有效义务。 [L320 portfolio priority decision](PDLC-AWS-Plan#aws-l320)、[L325 prioritized backlog](PDLC-AWS-Plan#aws-l325)、[L326 delivery-ready work items](PDLC-AWS-Plan#aws-l326)、[L327 enabler backlog](PDLC-AWS-Plan#aws-l327)、[L334 iteration plan](PDLC-AWS-Plan#aws-l334)

- [§055](PDLC-03-Phases#pdlc-s055)　核对基线、变化、剩余补救时间和实际承接。通报送达不表示阻碍已经解除。 [L322 technical milestone plan](PDLC-AWS-Plan#aws-l322)、[L323 escalation policy](PDLC-AWS-Plan#aws-l323)、[L335 assigned workitems &amp; daily status](PDLC-AWS-Plan#aws-l335)、[L336 feature/epic status report](PDLC-AWS-Plan#aws-l336)、[L338 risk register](PDLC-AWS-Plan#aws-l338)、[L347 stakeholder comms plan](PDLC-AWS-Plan#aws-l347)、[L348 executed comms per cadence](PDLC-AWS-Plan#aws-l348)、[L349 RAID log](PDLC-AWS-Plan#aws-l349)、[L350 governance calendar](PDLC-AWS-Plan#aws-l350)

- [§238](PDLC-07-Operations#pdlc-s238)　先认清观察单位、分母、缺失与反事实。采集通路可用不说明用户受益，结果变化也可能来自覆盖改变。 [L328 telemetry plan](PDLC-AWS-Plan#aws-l328)、[L345 benefits plan](PDLC-AWS-Plan#aws-l345)、[L346 approved benefits plan](PDLC-AWS-Plan#aws-l346)

- [§142](PDLC-05-Decisions#pdlc-s142)　确认准备、许可、实际部署与运行接手分别由谁证明。即使同一批放行，也要分入口核对真实生效。 [L329 feature flag plan](PDLC-AWS-Plan#aws-l329)、[L344 deployment runbook](PDLC-AWS-Plan#aws-l344)

- [§182](PDLC-06-Quality-and-Reliability#pdlc-s182)　从最迟可恢复点倒查能否及时接管。计划、演练与现场恢复针对不同证据，撤回实现不消除既有影响。 [L332 service-level objectives](PDLC-AWS-Plan#aws-l332)、[L343 IR plan &amp; runbook](PDLC-AWS-Plan#aws-l343)

- [§172](PDLC-06-Quality-and-Reliability#pdlc-s172)　按适用判据核对候选、条件和反例。招募完成、脚本具备或测试报告获接收都不能单独证明产品通过。 [L339 test plan](PDLC-AWS-Plan#aws-l339)

- [§185](PDLC-06-Protection#pdlc-s185)　将保护条件映射到实际覆盖的对象与配置。发现问题、处置、复验和剩余风险的接受分别有据。 [L340 security test plan](PDLC-AWS-Plan#aws-l340)、[L341 pipeline security controls](PDLC-AWS-Plan#aws-l341)、[L342 evidence collection plan](PDLC-AWS-Plan#aws-l342)

- [§135](PDLC-05-Decisions#pdlc-s135)　把决定理由、适用条款与实际落实分开。局部替代不抹除其余依据，也不重写历史。 [L351 changelog review process](PDLC-AWS-Plan#aws-l351)

## Outcome · 需要成立的结果（6）

<a name="aws-l318"></a>

### L318 · Outcome · approved resource commitment

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L318) Approve staffing &amp; resourcing plan → [approved resource commitment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/approved-resource-commitment.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**用途与限制**　相关人员、环境和资金真的按约可用；计划写到了不说明已可开始。

**对象**　The Sponsor has formally committed the people, environments, and money the delivery plan requires — not just in theory, but on the floor of the organization.

**进入条件**　- Staffing &amp; resourcing plan drafted · - Technical skills requirement input from Architect

**原件完成判据**　Every staffed role lists a named person and start date · Environment and infrastructure commitments are recorded · Conditional resources are paired with an explicit trigger · Sponsor approval is captured against the commitment

**出口信号**　Team onboarding can begin against a real roster.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L76)　Every staffed role lists a named person and start date.

**Accelerated MVP**　required — knowing who is committed matters even for a squad　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L319](PDLC-AWS-Plan#aws-l319)、[L322](PDLC-AWS-Plan#aws-l322)、[L325](PDLC-AWS-Plan#aws-l325)、[L326](PDLC-AWS-Plan#aws-l326)、[L327](PDLC-AWS-Plan#aws-l327)、[L328](PDLC-AWS-Plan#aws-l328)、[L329](PDLC-AWS-Plan#aws-l329)、[L330](PDLC-AWS-Plan#aws-l330)、[L331](PDLC-AWS-Plan#aws-l331)、[L332](PDLC-AWS-Plan#aws-l332)、[L333](PDLC-AWS-Plan#aws-l333)、[L334](PDLC-AWS-Plan#aws-l334)、[L335](PDLC-AWS-Plan#aws-l335)、[L336](PDLC-AWS-Plan#aws-l336)、[L337](PDLC-AWS-Plan#aws-l337)、[L338](PDLC-AWS-Plan#aws-l338)、[L339](PDLC-AWS-Plan#aws-l339)、[L340](PDLC-AWS-Plan#aws-l340)、[L341](PDLC-AWS-Plan#aws-l341)、[L342](PDLC-AWS-Plan#aws-l342)、[L343](PDLC-AWS-Plan#aws-l343)、[L344](PDLC-AWS-Plan#aws-l344)、[L345](PDLC-AWS-Plan#aws-l345)、[L347](PDLC-AWS-Plan#aws-l347)、[L348](PDLC-AWS-Plan#aws-l348)、[L349](PDLC-AWS-Plan#aws-l349)、[L350](PDLC-AWS-Plan#aws-l350)、[L351](PDLC-AWS-Plan#aws-l351)

<a name="aws-l320"></a>

### L320 · Outcome · portfolio priority decision

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L320) Resolve cross-portfolio priority conflicts → [portfolio priority decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/portfolio-priority-decision.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-4-plan)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**用途与限制**　有权者取舍多个举措争用的资源与先后；其他原有义务仍要另行结清。

**对象**　The Sponsor resolves conflicts where this initiative and other portfolio work compete for the same scarce resources (shared platforms, senior talent, regulatory bandwidth).

**进入条件**　- Dependencies and shared-platform needs identified · - Architect has flagged cross-portfolio conflicts

**原件完成判据**　Each conflict is named with the chosen resolution · Impact to each affected initiative is documented · Re-visit triggers are specified in case circumstances change · Sponsor decision is recorded with date

**出口信号**　The project plan is consistent with the rest of the portfolio, not competing with it.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L80)　Each conflict is named with the chosen resolution.

**Accelerated MVP**　optional when there is no portfolio-level contention　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L319](PDLC-AWS-Plan#aws-l319)、[L322](PDLC-AWS-Plan#aws-l322)、[L325](PDLC-AWS-Plan#aws-l325)、[L326](PDLC-AWS-Plan#aws-l326)、[L327](PDLC-AWS-Plan#aws-l327)、[L328](PDLC-AWS-Plan#aws-l328)、[L329](PDLC-AWS-Plan#aws-l329)、[L330](PDLC-AWS-Plan#aws-l330)、[L331](PDLC-AWS-Plan#aws-l331)、[L332](PDLC-AWS-Plan#aws-l332)、[L333](PDLC-AWS-Plan#aws-l333)、[L334](PDLC-AWS-Plan#aws-l334)、[L335](PDLC-AWS-Plan#aws-l335)、[L336](PDLC-AWS-Plan#aws-l336)、[L337](PDLC-AWS-Plan#aws-l337)、[L338](PDLC-AWS-Plan#aws-l338)、[L339](PDLC-AWS-Plan#aws-l339)、[L340](PDLC-AWS-Plan#aws-l340)、[L341](PDLC-AWS-Plan#aws-l341)、[L342](PDLC-AWS-Plan#aws-l342)、[L343](PDLC-AWS-Plan#aws-l343)、[L344](PDLC-AWS-Plan#aws-l344)、[L345](PDLC-AWS-Plan#aws-l345)、[L347](PDLC-AWS-Plan#aws-l347)、[L348](PDLC-AWS-Plan#aws-l348)、[L349](PDLC-AWS-Plan#aws-l349)、[L350](PDLC-AWS-Plan#aws-l350)、[L351](PDLC-AWS-Plan#aws-l351)

<a name="aws-l321"></a>

### L321 · Outcome · baselined schedule &amp; budget commitment

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L321) Approve delivery baseline → [baselined schedule &amp; budget commitment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/baselined-schedule-budget-commitment.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　Stakeholders Project Manager

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-4-plan)、[project-manager R](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**用途与限制**　形成当前有效的范围、里程碑与投入比较依据；后续偏差按有权变更判断。

**对象**　The Sponsor and PM have formally baselined the plan: schedule, milestones, and budget. Any deviation now goes through change control.

**进入条件**　- Draft schedule complete · - Estimation credible · - Resources confirmed

**原件完成判据**　Critical-path schedule is baselined and recorded · Budget baseline includes a spend plan · Change-control thresholds and process are documented · Sponsor and PM sign-off are captured against the baseline

**出口信号**　Every weekly status report compares actual to baseline, not to a moving target.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L77)　Critical-path schedule is baselined and recorded.

**Accelerated MVP**　slim — a committed first-iteration window is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L319](PDLC-AWS-Plan#aws-l319)、[L322](PDLC-AWS-Plan#aws-l322)、[L325](PDLC-AWS-Plan#aws-l325)、[L326](PDLC-AWS-Plan#aws-l326)、[L327](PDLC-AWS-Plan#aws-l327)、[L328](PDLC-AWS-Plan#aws-l328)、[L329](PDLC-AWS-Plan#aws-l329)、[L330](PDLC-AWS-Plan#aws-l330)、[L331](PDLC-AWS-Plan#aws-l331)、[L332](PDLC-AWS-Plan#aws-l332)、[L333](PDLC-AWS-Plan#aws-l333)、[L334](PDLC-AWS-Plan#aws-l334)、[L335](PDLC-AWS-Plan#aws-l335)、[L336](PDLC-AWS-Plan#aws-l336)、[L337](PDLC-AWS-Plan#aws-l337)、[L338](PDLC-AWS-Plan#aws-l338)、[L339](PDLC-AWS-Plan#aws-l339)、[L340](PDLC-AWS-Plan#aws-l340)、[L341](PDLC-AWS-Plan#aws-l341)、[L342](PDLC-AWS-Plan#aws-l342)、[L343](PDLC-AWS-Plan#aws-l343)、[L344](PDLC-AWS-Plan#aws-l344)、[L345](PDLC-AWS-Plan#aws-l345)、[L347](PDLC-AWS-Plan#aws-l347)、[L348](PDLC-AWS-Plan#aws-l348)、[L349](PDLC-AWS-Plan#aws-l349)、[L350](PDLC-AWS-Plan#aws-l350)、[L351](PDLC-AWS-Plan#aws-l351)

被引　[L197](PDLC-AWS-Define#aws-l197)

<a name="aws-l323"></a>

### L323 · Outcome · escalation policy

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L323) Set risk appetite &amp; escalation thresholds → [escalation policy](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/escalation-policy.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**用途与限制**　具备哪些事实需要谁在多长时间内干预的可执行条件；通知不等于解决。

**对象**　An explicit policy: which risks and issues reach the Sponsor, how fast, through whom. Sets the risk appetite for the initiative.

**进入条件**　- Risk register exists · - Governance cadence set up

**原件完成判据**　Severity levels are defined with response SLAs · Escalation path is specified by role · Risk appetite statement names what&#x27;s acceptable without escalating · Sponsor approval is recorded against the policy

**出口信号**　The team knows exactly when to involve the Sponsor, and the Sponsor knows what demands their attention.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L78)　Severity levels are defined with response SLAs.

**Accelerated MVP**　slim — &quot;who to call when&quot; in one paragraph is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L319](PDLC-AWS-Plan#aws-l319)、[L322](PDLC-AWS-Plan#aws-l322)、[L325](PDLC-AWS-Plan#aws-l325)、[L326](PDLC-AWS-Plan#aws-l326)、[L327](PDLC-AWS-Plan#aws-l327)、[L328](PDLC-AWS-Plan#aws-l328)、[L329](PDLC-AWS-Plan#aws-l329)、[L330](PDLC-AWS-Plan#aws-l330)、[L331](PDLC-AWS-Plan#aws-l331)、[L332](PDLC-AWS-Plan#aws-l332)、[L333](PDLC-AWS-Plan#aws-l333)、[L334](PDLC-AWS-Plan#aws-l334)、[L335](PDLC-AWS-Plan#aws-l335)、[L336](PDLC-AWS-Plan#aws-l336)、[L337](PDLC-AWS-Plan#aws-l337)、[L338](PDLC-AWS-Plan#aws-l338)、[L339](PDLC-AWS-Plan#aws-l339)、[L340](PDLC-AWS-Plan#aws-l340)、[L341](PDLC-AWS-Plan#aws-l341)、[L342](PDLC-AWS-Plan#aws-l342)、[L343](PDLC-AWS-Plan#aws-l343)、[L344](PDLC-AWS-Plan#aws-l344)、[L345](PDLC-AWS-Plan#aws-l345)、[L347](PDLC-AWS-Plan#aws-l347)、[L348](PDLC-AWS-Plan#aws-l348)、[L349](PDLC-AWS-Plan#aws-l349)、[L350](PDLC-AWS-Plan#aws-l350)、[L351](PDLC-AWS-Plan#aws-l351)

<a name="aws-l324"></a>

### L324 · Outcome · internal kickoff announcement

本书的实践关联　[P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L324) Initiative kickoff &amp; internal announcement → [internal kickoff announcement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/internal-kickoff-announcement.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**用途与限制**　已按内部治理通知目标、安排和实际承担者；不从一份公告推断团队完成接任。

**对象**　An internal announcement that the initiative is officially underway, signed by the Sponsor, that names the team, goals, and governance.

**进入条件**　- Resources approved · - Baseline committed · - Stakeholder comms plan in place

**原件完成判据**　Announcement states what is being built and why · Team, Sponsor, PO, and core roles are named · Engagement path for other teams to raise dependencies is specified · Sponsor signature is captured on the announcement

**出口信号**　Other teams know the initiative exists and where to go with questions.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L79)　Team, Sponsor, PO, and core roles are named.

**Accelerated MVP**　optional when the squad is already aligned　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L319](PDLC-AWS-Plan#aws-l319)、[L322](PDLC-AWS-Plan#aws-l322)、[L325](PDLC-AWS-Plan#aws-l325)、[L326](PDLC-AWS-Plan#aws-l326)、[L327](PDLC-AWS-Plan#aws-l327)、[L328](PDLC-AWS-Plan#aws-l328)、[L329](PDLC-AWS-Plan#aws-l329)、[L330](PDLC-AWS-Plan#aws-l330)、[L331](PDLC-AWS-Plan#aws-l331)、[L332](PDLC-AWS-Plan#aws-l332)、[L333](PDLC-AWS-Plan#aws-l333)、[L334](PDLC-AWS-Plan#aws-l334)、[L335](PDLC-AWS-Plan#aws-l335)、[L336](PDLC-AWS-Plan#aws-l336)、[L337](PDLC-AWS-Plan#aws-l337)、[L338](PDLC-AWS-Plan#aws-l338)、[L339](PDLC-AWS-Plan#aws-l339)、[L340](PDLC-AWS-Plan#aws-l340)、[L341](PDLC-AWS-Plan#aws-l341)、[L342](PDLC-AWS-Plan#aws-l342)、[L343](PDLC-AWS-Plan#aws-l343)、[L344](PDLC-AWS-Plan#aws-l344)、[L345](PDLC-AWS-Plan#aws-l345)、[L347](PDLC-AWS-Plan#aws-l347)、[L348](PDLC-AWS-Plan#aws-l348)、[L349](PDLC-AWS-Plan#aws-l349)、[L350](PDLC-AWS-Plan#aws-l350)、[L351](PDLC-AWS-Plan#aws-l351)

<a name="aws-l346"></a>

### L346 · Outcome · approved benefits plan

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L346) Approve benefits realization plan → [approved benefits plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/approved-benefits-plan.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-4-plan)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**用途与限制**　有权者认可预期收益、如何测量、何时查和由谁持续负责；不能报为收益已实现。

**对象**　The Sponsor approves the BA&#x27;s benefits realization plan — what benefits, when, and how they&#x27;ll be measured — as the commitment against which the initiative will be judged.

**进入条件**　- KPI definitions in place · - Benefits plan drafted by BA

**原件完成判据**　Benefits list records metrics and target values for each benefit · Measurement cadence and owner are named per benefit · Dependencies on upstream activities (telemetry, dashboards) are captured · Sponsor approval is recorded against the plan

**出口信号**　Every benefit is owned, measured, and tied to a review cadence.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L75)　Sponsor approval is recorded against the plan.

**Accelerated MVP**　optional when the benefits plan itself is optional　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L319](PDLC-AWS-Plan#aws-l319)、[L322](PDLC-AWS-Plan#aws-l322)、[L325](PDLC-AWS-Plan#aws-l325)、[L326](PDLC-AWS-Plan#aws-l326)、[L327](PDLC-AWS-Plan#aws-l327)、[L328](PDLC-AWS-Plan#aws-l328)、[L329](PDLC-AWS-Plan#aws-l329)、[L330](PDLC-AWS-Plan#aws-l330)、[L331](PDLC-AWS-Plan#aws-l331)、[L332](PDLC-AWS-Plan#aws-l332)、[L333](PDLC-AWS-Plan#aws-l333)、[L334](PDLC-AWS-Plan#aws-l334)、[L335](PDLC-AWS-Plan#aws-l335)、[L336](PDLC-AWS-Plan#aws-l336)、[L337](PDLC-AWS-Plan#aws-l337)、[L338](PDLC-AWS-Plan#aws-l338)、[L339](PDLC-AWS-Plan#aws-l339)、[L340](PDLC-AWS-Plan#aws-l340)、[L341](PDLC-AWS-Plan#aws-l341)、[L342](PDLC-AWS-Plan#aws-l342)、[L343](PDLC-AWS-Plan#aws-l343)、[L344](PDLC-AWS-Plan#aws-l344)、[L345](PDLC-AWS-Plan#aws-l345)、[L347](PDLC-AWS-Plan#aws-l347)、[L348](PDLC-AWS-Plan#aws-l348)、[L349](PDLC-AWS-Plan#aws-l349)、[L350](PDLC-AWS-Plan#aws-l350)、[L351](PDLC-AWS-Plan#aws-l351)

## Artifact · 可供检验的成果（28）

<a name="aws-l319"></a>

### L319 · Artifact · skills requirement input

本书的实践关联　[P27](PDLC-AWS-Practices#aws-p27)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L319) Technical skills &amp; roles requirement → [skills requirement input](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/skills-requirement-input.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-4-plan)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　A role-by-role breakdown of the technical skills the approved architecture needs — languages, frameworks, platforms, specialist disciplines — mapped against when in the plan each skill must be on-seat. It&#x27;s the Architect&#x27;s input to staffing decisions, not a generic job-requisition doc.

**依赖**　- Approved architecture document and ADRs from Design · - Technical milestone plan sequencing · - Current headcount and skills inventory from Engineering Management · - Vendor/partner commitments from Design phase · - NFR document (perf, security, reliability targets drive specialist needs)

**原件完成判据**　Skill taxonomy is tied to the architectural components that need it · Quantity and proficiency level (lead vs. contributor) are specified per skill · Timing is captured for when each skill must be on-seat · Current-bench gaps are listed with a proposed remedy (hire, contract, upskill, partner) · Cross-team dependencies on scarce skills are called out · Risks where single-threaded skills threaten the critical path are flagged

**谁据此判断**　- Product Sponsor — uses it to approve resource commitment and unlock budget · - Project Manager — folds it into the resource schedule and iteration plan · - Engineering Manager / Director — executes hiring, contracting, or reassignment · - HR / Talent Acquisition — sources candidates against concrete requirements

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L69)　Current-bench gaps are listed with a proposed remedy.

**Accelerated MVP**　optional when the existing squad covers the MVP　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l322"></a>

### L322 · Artifact · technical milestone plan

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L322) Technical milestone sequencing → [technical milestone plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/technical-milestone-plan.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　A sequenced view of the technical milestones that have to land — in order — for the architecture to come together: platform foundations, integration points, data pipeline cutover, security controls, scale rehearsals. It&#x27;s the engineering &quot;build order&quot; behind the PM&#x27;s schedule.

**依赖**　- Approved architecture document and integration map · - Dependency list and vendor commitments · - Enabler backlog (many milestones are enablers) · - Estimation from engineering on component-level effort · - External team roadmaps where handshakes exist

**原件完成判据**　Milestones are ordered with clear technical acceptance criteria · Dependencies between milestones show what blocks what · Integration/handshake dates with external teams or vendors are captured · Infrastructure-readiness gates (environments, networking, data) are listed · NFR verification milestones (perf baseline, load, failover drill) are included · Risk-reduction spikes are timed before commitments lock

**谁据此判断**　- Project Manager — lays it into the iteration plan and critical path · - Developer leads — use it to plan technical work per iteration · - SRE — aligns environment provisioning and pipeline readiness to the sequence · - Product Sponsor — sees it as the spine of the baselined schedule

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L71)　Risk-reduction spikes are timed before commitments lock.

**Accelerated MVP**　slim — the MVP milestones are the iterations themselves　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l325"></a>

### L325 · Artifact · prioritized backlog

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L325) Manage product backlog → [prioritized backlog](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/prioritized-backlog.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-4-plan)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　The ordered queue of everything the team might build, ranked by value and sequenced for delivery. It is the single source of truth for &quot;what&#x27;s next&quot; — features, enablers, tech debt, and fixes all live here with explicit priority.

**依赖**　- Approved requirements and MVP scope statement · - Effort estimates from developers · - Enabler backlog from the Architect · - Stakeholder input from workshops and the stakeholder map · - KPI definitions — what outcomes each item moves

**原件完成判据**　Items are ordered with value rationale captured for the top slice · Acceptance criteria (or links to them) exist for near-term items · Sizing/estimates from engineering are attached to ready items · Dependencies and enablers are flagged inline · Stakeholder commitments and dates are recorded where they exist · Each item&#x27;s refinement state (raw, groomed, ready, in progress) is visible

**谁据此判断**　- Developers — pull top items into iteration planning · - Project Manager — uses it to shape iteration plans and feature/epic status · - Business Analyst — maintains traceability from requirements to backlog items · - Stakeholders — see where their asks sit and what&#x27;s been committed

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L62)　Items are ordered with value rationale captured for the top slice.

**Accelerated MVP**　required — there has to be a &quot;next thing&quot;　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)、[L402](PDLC-AWS-Build#aws-l402)

<a name="aws-l326"></a>

### L326 · Artifact · delivery-ready work items

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02) · [P06](PDLC-AWS-Practices#aws-p06)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L326) Backlog decomposition (features → work items) → [delivery-ready work items](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/delivery-ready-work-items.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-4-plan)　·　Stakeholders Business Analyst

Role 卡对照　[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-4-plan)、[product-owner A](PDLC-AWS-Role-ProductOwner#aws-4-plan)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　Features broken down to the grain engineering can actually pull into an iteration — small, independently valuable, with acceptance criteria and dependencies resolved. The output of backlog decomposition, not the raw backlog.

**依赖**　- Prioritized backlog (what to decompose next) · - Testable acceptance criteria from the BA · - Design specifications and interactive prototype · - Effort estimates from developers · - Enabler backlog for technical prerequisites

**原件完成判据**　Every item has a clear title and problem statement at story/task grain · Each item lists testable acceptance criteria · Each item carries an engineering size estimate · Dependencies (upstream items, external teams, data, design) are called out · Each item links back to parent feature/epic and source requirement · Definition-of-ready signoff state is recorded

**谁据此判断**　- Developers — pull these into iterations and implement · - QA/Tester — derive test cases from the acceptance criteria · - Project Manager — uses count and size for iteration planning · - Business Analyst — maintains traceability and clarifies intent during Build

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L50)　Every item has testable acceptance criteria and an engineering size estimate.

**Accelerated MVP**　required — items must be actionable　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l327"></a>

### L327 · Artifact · enabler backlog

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L327) Architecture runway / technical enablers → [enabler backlog](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/enabler-backlog.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-4-plan)　·　Stakeholders Developer

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-4-plan)、[developer R](PDLC-AWS-Role-Developer#aws-4-plan)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　The backlog of technical work that has no direct user-facing value but must exist before feature work can land cleanly — auth scaffolding, shared libraries, schema migrations, platform upgrades, observability plumbing, security primitives. It&#x27;s architecture runway, tracked like stories.

**依赖**　- Approved architecture document and ADRs · - Integration map and data model · - NFR document — many enablers exist to meet NFRs · - Current technical state / debt inventory · - Developer input on friction and slow-downs

**原件完成判据**　Each enabler has a problem statement and target capability · Acceptance criteria are stated (via developer-velocity or NFR signals where applicable) · Dependencies on vendors, platform teams, or other enablers are listed · Each enabler carries an engineering size estimate · Sequencing rationale names the feature work each enabler unblocks · Risk flags mark enablers with compounding cost if deferred

**谁据此判断**　- Product Owner — interleaves enablers with feature stories in the prioritized backlog · - Developers — implement the enablers · - SRE — takes platform-side enablers into their own queue · - Project Manager — reflects runway work in schedule and capacity

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L52)　Sequencing rationale names the feature work each enabler unblocks.

**Accelerated MVP**　slim — only the enablers the MVP actually needs　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l328"></a>

### L328 · Artifact · telemetry plan

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L328) Analytics &amp; telemetry instrumentation planning → [telemetry plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/telemetry-plan.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-4-plan)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The design for what the product will emit — events, metrics, logs, traces — so you can answer product, operational, and business questions after launch. It names the events, their schemas, the systems that ingest them, and who consumes each stream.

**依赖**　- KPI definitions and SLOs · - Data model and privacy impact assessment (for PII/classification) · - Integration map (where events cross service boundaries) · - Security &amp; compliance requirements on logging · - Product questions stakeholders expect to answer post-launch

**原件完成判据**　Event catalog lists names, properties, and semantic definitions · Events are mapped to consumers (KPI dashboard, SLO alerts, billing, analytics) · Sampling rates, retention, and PII handling are specified per stream · Trace propagation and correlation ID strategy are documented · Ingestion architecture (collectors, pipelines, sinks) is described · Cost estimate and growth model are captured

**谁据此判断**　- Developers — implement instrumentation per the catalog during Build · - SRE — wires the ingestion and alerting off these streams · - Business Analyst — maps KPI definitions to event sources for dashboards · - QA/Tester — verifies emission in the verify phase against this spec

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L72)　Sampling rates, retention, and PII handling are specified per stream.

**Accelerated MVP**　required — the MVP cannot be evaluated without telemetry　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l329"></a>

### L329 · Artifact · feature flag plan

本书的实践关联　[P16](PDLC-AWS-Practices#aws-p16) · [P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L329) Feature flag strategy → [feature flag plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/feature-flag-plan.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-4-plan)　·　Stakeholders Developer

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-4-plan)、[developer R](PDLC-AWS-Role-Developer#aws-4-plan)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**对象**　The strategy for how the team will use feature flags — which flagging platform, flag taxonomy (release, experiment, ops, permission), lifecycle, rollout patterns, and cleanup discipline. It&#x27;s the operating contract for trunk-based delivery and progressive rollout.

**依赖**　- Deployment runbook — flags are a rollback lever · - Telemetry plan — flag state is a key dimension on events · - Security control requirements — permission flags need extra rigor · - Existing enterprise flagging tooling (if any) · - Product plans for experimentation and beta cohorts

**原件完成判据**　Flag types and naming conventions are defined · Targeting-rule dimensions (cohort, percentage, geography, tenant) are specified · Lifecycle rules cover creation, ownership, and cleanup SLAs · Platform choice and integration pattern are documented · Default behavior on flag-service outage is specified · Audit and change-logging requirements are stated

**谁据此判断**　- Developers — build to the pattern when adding flags · - Release Manager — uses flags as a rollout and rollback tool · - SRE — configures the flag service, alerts on flag-service health · - QA/Tester — tests both flag states and edge transitions

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L56)　Lifecycle rules cover creation, ownership, and cleanup SLAs.

**Accelerated MVP**　required — MVPs need a safe way to turn things off　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l330"></a>

### L330 · Artifact · provisioned environments

本书的实践关联　[P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L330) Infrastructure / environment provisioning → [provisioned environments](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/provisioned-environments.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　Working dev, test, staging, and prod environments — provisioned as code, with network, IAM, data, observability, and secrets wiring in place. The record captures what exists, how it was built, and how to rebuild it.

**依赖**　- Architecture document and integration map · - Security control requirements and data classification · - NFR document — drives staging sizing and data shape · - Enterprise platform standards (landing zones, approved regions) · - Cost estimates from the budget baseline

**原件完成判据**　Environment inventory lists every tier (dev, CI, staging, prod, sandbox/demo) · IaC repo links and module versions are captured per environment · Network, DNS, and IAM posture are documented per environment · Secrets and config management approach is specified · Observability agents, log routing, and alert endpoints are installed · Cost guardrails and auto-teardown policies are defined for ephemeral environments

**谁据此判断**　- Developers — deploy to dev/CI and debug against staging · - QA/Tester — runs test campaigns in staging and verify environments · - Release Manager — promotes through the environment chain · - Security &amp; Compliance — audits posture against control requirements

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L63)　Environment inventory lists every tier (dev, CI, staging, prod, sandbox/demo).

**Accelerated MVP**　required — the MVP has to run somewhere　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l331"></a>

### L331 · Artifact · working CI/CD pipeline

本书的实践关联　[P14](PDLC-AWS-Practices#aws-p14) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L331) CI/CD pipeline setup → [working CI/CD pipeline](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/working-ci-cd-pipeline.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　Stakeholders Developer

Role 卡对照　[developer R](PDLC-AWS-Role-Developer#aws-4-plan)、[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　A functional, trusted pipeline that takes a commit from main through build, test, security scanning, artifact signing, and promotion to each environment — with the stages, gates, and triggers documented.

**依赖**　- Provisioned environments and deployment targets · - Pipeline security controls from Security &amp; Compliance · - Test plan — stages align to test strategy · - Changelog review process for merge gating · - Developer feedback on acceptable cycle time

**原件完成判据**　Stage definitions (build, unit, integration, SAST/SCA, artifact publish, deploy) are documented · Trigger model per branch/environment (PR, merge, tag, scheduled) is specified · Quality gates (coverage thresholds, vuln severity, test results) are defined · Artifact signing and provenance (SBOM, attestations) are configured · Promotion strategy across environments is described · Pipeline observability and MTTR for pipeline failures are captured

**谁据此判断**　- Developers — push code and consume pipeline feedback hundreds of times a week · - Release Manager — uses the pipeline to execute releases · - Security &amp; Compliance — audits scan gates and evidence capture · - QA/Tester — hooks automated suites into stages

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L74)　Quality gates (coverage thresholds, vuln severity, test results) are defined.

**Accelerated MVP**　required — manual deploys scale to about one MVP　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l332"></a>

### L332 · Artifact · service-level objectives

本书的实践关联　[P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L332) SLA / SLO definition → [service-level objectives](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/service-level-objectives.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　Stakeholders Product Owner

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-4-plan)、[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The measurable reliability targets the service will commit to — SLIs (what you measure), SLOs (the target), error budgets (how much failure you tolerate), and any external SLA commitments that depend on them.

**依赖**　- KPI definitions and critical user journeys from the PO · - NFR document (perf, availability targets) · - Telemetry plan (ensures SLIs are measurable) · - Customer commitments from Sales &amp; Marketing · - Historical production data if an existing service is being extended

**原件完成判据**　SLIs are defined per critical user journey · Each SLI has an SLO target and time window · Error budget and burn policy are specified · External SLA commitments and margin to SLO are documented · Measurement source (telemetry events per SLI) is named · Reporting cadence and review cycle are defined

**谁据此判断**　- Developers — build to the latency and correctness targets · - Release Manager — consults error budget before permitting risky releases · - Product Owner — trades features against reliability work using the budget · - Architect — validates that the architecture can actually deliver the targets

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L68)　Error budget and burn policy are specified.

**Accelerated MVP**　slim — a single availability target plus an error-rate ceiling is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l333"></a>

### L333 · Artifact · onboarded team

本书的实践关联　[P27](PDLC-AWS-Practices#aws-p27)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L333) Team onboarding &amp; ramp-up → [onboarded team](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/onboarded-team.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　Evidence the full delivery team — engineers, QA, designers, and specialists — is in-seat, has access, knows the domain, and can start shipping on day one of Build. Captured as a checklist, not a narrative.

**依赖**　- Skills requirement input and approved resource commitment · - Provisioned environments (dev/CI readiness) · - Architecture and design package for context briefings · - Working CI/CD pipeline for the &quot;first green PR&quot; milestone · - HR/IT onboarding workflow commitments

**原件完成判据**　Roster lists roles, start dates, and allocation percentage for every member · Access checklist (repos, environments, ticketing, docs, comms, cloud) is complete per person · Required trainings (security, privacy, domain) are recorded as completed · Each member&#x27;s local dev environment is verified by a first green PR · Introductions to upstream and downstream teams are logged · Known risks on specific members (partial allocation, notice periods) are called out

**谁据此判断**　- Product Sponsor — sees team is materially ready before committing to baseline · - Engineering Manager — confirms each person is productive · - Security &amp; Compliance — verifies required trainings complete · - Release Manager and SRE — know who will be paged and when

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L60)　Each member&#x27;s local dev environment is verified by a first green PR.

**Accelerated MVP**　optional when the team already knows the domain and tools　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l334"></a>

### L334 · Artifact · iteration plan

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L334) Iteration / milestone planning → [iteration plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/iteration-plan.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　The near-term iteration schedule laid over the technical milestone plan — which iterations target which capabilities, capacity per iteration, demo and review cadence, and hand-off dates with other teams.

**依赖**　- Baselined schedule and technical milestone plan · - Prioritized backlog and delivery-ready work items · - Resource schedule and onboarded team · - Dependency list · - Effort estimates

**原件完成判据**　Iteration dates, length, and ceremonies are documented · Capacity per iteration is listed by role or skill · Target scope per iteration names features, enablers, and milestones · Demo audience and review cadence are specified · External hand-off or integration dates in-scope are captured · Known time-off, holidays, and capacity risks are flagged

**谁据此判断**　- Developers and Designers — plan work commitments in each iteration · - Product Owner — confirms sequence matches value priorities · - Project Manager — tracks iteration-on-iteration progress against the baseline · - Stakeholders — know when to expect demos and what&#x27;s on deck

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L59)　Target scope per iteration names features, enablers, and milestones.

**Accelerated MVP**　slim — a next-iteration plan plus a rough second is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L197](PDLC-AWS-Define#aws-l197)、[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l335"></a>

### L335 · Artifact · assigned workitems &amp; daily status

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L335) Assign &amp; manage workitems → [assigned workitems &amp; daily status](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/assigned-workitems-daily-status.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The live view of who owns what right now — work items assigned to people, their current state, and the daily standup notes that capture progress and blockers. It&#x27;s the signal you watch every day to keep the iteration on track.

**依赖**　- Iteration plan and delivery-ready work items · - Onboarded team and resource schedule · - RAID log for known blockers and dependencies · - Governance calendar for standup and review timing

**原件完成判据**　Every in-flight item lists exactly one owner · Each item records a current state (not started, in progress, blocked, in review, done) · Items exceeding expected time in a state carry an aging indicator · Daily standup notes capture blockers and help-needed items · Each item links to associated PRs, designs, and test artifacts

**谁据此判断**　- Developers and QA — see their queue and surface blockers · - Product Owner — tracks feature progress without interrupting engineers · - Engineering Manager — spots load imbalance and flight-risk items · - Project Manager — rolls up to the feature/epic status report

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L47)　Every in-flight item lists exactly one owner.

**Accelerated MVP**　optional when the squad uses a standup and a board directly　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l336"></a>

### L336 · Artifact · feature/epic status report

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L336) Track features &amp; epics → [feature/epic status report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/feature-epic-status-report.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　A rolled-up status view at the feature/epic level — progress against plan, forecast completion, confidence, and top risks per feature. Not a list of tickets; a narrative of where each major deliverable stands.

**依赖**　- Iteration plan and assigned workitems &amp; daily status · - Prioritized backlog and delivery-ready work items · - RAID log and risk register · - Baselined schedule · - Technical milestone plan for cross-cutting work

**原件完成判据**　Each feature/epic lists an owner and target iteration/milestone · RAG status is accompanied by reasoning, not just a color · A forecast completion date is compared against baseline per feature · Top risks and mitigations are named per feature · Blocking dependencies list owners and ETAs · Scope changes since the last report are captured

**谁据此判断**　- Product Owner — trades scope vs. time when a feature is at risk · - Product Sponsor — uses it as a primary input to executive updates · - Stakeholders — know what to tell their customers · - Release Manager — plans release composition around confident features

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L55)　RAG status is accompanied by reasoning, not just a color.

**Accelerated MVP**　optional when status lives on the board and in-person　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l337"></a>

### L337 · Artifact · resource schedule

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L337) Resource tracking &amp; scheduling → [resource schedule](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/resource-schedule.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　The time-phased allocation plan for people and specialist resources across iterations — who is on, at what percentage, when specialists rotate in, and where there are planned troughs or peaks.

**依赖**　- Approved resource commitment and skills requirement input · - Onboarded team · - Iteration plan and baselined schedule · - HR systems for time-off · - Vendor SOWs and partner commitments

**原件完成判据**　Allocation matrix covers each person across each iteration · Specialist and shared-resource bookings with other programs are captured · Time-off and holiday calendar is merged in · Ramp-up/ramp-down curves are noted for new hires and contractors · Gaps vs. skills requirement list a planned remedy · Vendor and partner resource commitments include dates

**谁据此判断**　- Engineering Manager — sees their team&#x27;s committed load · - Product Sponsor — approves when another initiative asks to borrow someone · - Release Manager and SRE — confirm on-call and launch-window coverage · - Project Manager — inputs to every schedule forecast

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L65)　Gaps vs. skills requirement list a planned remedy.

**Accelerated MVP**　optional when the squad is dedicated to the MVP　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l338"></a>

### L338 · Artifact · risk register

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L338) Risk identification &amp; escalation → [risk register](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/risk-register.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders Product Sponsor

Role 卡对照　[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-4-plan)、[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The living inventory of identified delivery risks — probability, impact, owner, mitigation, trigger, and status. Feeds into the RAID log as the &quot;R&quot; but is owned distinctly because it needs Sponsor visibility and active management.

**依赖**　- Feasibility memo and technical feasibility findings · - Dependency list and RAID log · - Security &amp; compliance risk items · - Lessons learned from comparable initiatives · - Daily standups and cross-team sync notes

**原件完成判据**　Each risk is stated in &quot;because X, there&#x27;s a chance of Y, leading to Z&quot; form · Probability and impact are scored per risk · Owner and review cadence are assigned per risk · Mitigation plan and escalation trigger are specified · Status history is preserved so the trend is visible · Risks tie to contingency budget or schedule reserve where applicable

**谁据此判断**　- Product Sponsor — uses top risks in executive updates and steering reviews · - Architect and SRE — own technical risks and drive mitigations · - Security &amp; Compliance — cross-reference compliance and security risks · - Project Manager — threads risks into status and change-control

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L66)　Mitigation plan and escalation trigger are specified per risk.

**Accelerated MVP**　slim — a short list of &quot;what could kill this&quot; is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l339"></a>

### L339 · Artifact · test plan

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L339) Test strategy → [test plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/test-plan.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-4-plan)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　The risk-based testing strategy for the initiative — what you&#x27;ll test, at which levels, using which techniques, in which environments, with which entry/exit criteria. It&#x27;s the operating contract between QA, engineering, and the rest of the team for how quality is built in and evidenced.

**依赖**　- Approved requirements and testable acceptance criteria · - NFR document and SLOs · - Architecture document and integration map · - Control-to-test coverage map from Security &amp; Compliance · - Test-to-requirement coverage map and traceability matrix

**原件完成判据**　Scope, assumptions, and out-of-scope items are documented · Risk-based coverage strategy differentiates exhaustive, sampled, and exploratory areas · Test levels (unit, integration, contract, E2E, perf, a11y, sec) list ownership per level · Environment needs, test data strategy, and refresh cadence are specified · Entry/exit criteria are defined per test type and for the overall verify stage · Automation strategy, tooling, and reporting approach are captured

**谁据此判断**　- Developers — build automation and in-stream tests aligned to the plan · - Release Manager — uses exit criteria to gate promotion · - Security &amp; Compliance — verifies control-test coverage matches requirements · - QA/Tester leads — plan campaigns against it during Build and Verify

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L73)　Entry/exit criteria are defined per test type and for the overall verify stage.

**Accelerated MVP**　slim — a one-page &quot;what we test at which layer&quot; is enough; TDD covers the rest　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l340"></a>

### L340 · Artifact · security test plan

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L340) Security test plan contribution → [security test plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/security-test-plan.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-4-plan)　·　Stakeholders QA/Tester

Role 卡对照　[qa-tester R](PDLC-AWS-Role-QaTester#aws-4-plan)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-4-plan)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The slice of the test plan focused on security: threat-model-driven test cases, SAST/DAST/SCA/IAST tooling, pen-test scope and timing, abuse-case testing, and the controls that must be verified before launch. Owned by Security, executed jointly with QA.

**依赖**　- Threat model and approved security patterns from Design · - Security control requirements and applicable regulations · - Test plan for integration points · - Architecture document and data classification · - Pipeline security controls for automated gating

**原件完成判据**　Security test scope and out-of-scope items are explicit · Tool inventory (SAST, SCA, secrets, container, DAST, IAST) names run points · Abuse-case and negative-path catalogs exist per threat · Pen-test engagement scope, timing, and retest plan are defined · Compliance controls are mapped to verification tests · Vulnerability severity rubric and remediation SLAs are stated

**谁据此判断**　- QA/Tester — executes joint campaigns and integrates with main test reporting · - Developers — consume scan findings and remediate · - Release Manager — uses exit criteria to gate launch on security · - Internal auditors — evidence of test-based control verification

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L67)　Vulnerability severity rubric and remediation SLAs are stated.

**Accelerated MVP**　required when applicable regulations or a threat model exist; otherwise slim　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l341"></a>

### L341 · Artifact · pipeline security controls

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L341) Define security &amp; compliance controls in pipeline → [pipeline security controls](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/pipeline-security-controls.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-4-plan)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The concrete set of security controls embedded in the CI/CD pipeline — scan types, thresholds, signing, attestations, secret detection, branch protection — and the automation that enforces them without human effort per PR.

**依赖**　- Working CI/CD pipeline from SRE · - Security control requirements and applicable regulations · - Threat model · - Existing enterprise security tooling and policy · - Evidence collection plan

**原件完成判据**　Control catalog maps each control back to its source requirement · Tool configuration (rules, severity thresholds, allowlists) is specified per control · Pipeline enforcement points (pre-merge, post-merge, pre-deploy) are named · Artifact signing and provenance attestation requirements are stated · Exception/waiver process and review cadence are defined · Evidence-capture path for audit is documented

**谁据此判断**　- SRE and Developers — operate in the pipeline these controls govern · - Release Manager — gates on the controls at promotion points · - Internal/external auditors — use captured evidence for attestation · - Security team members — operate waivers and investigate exceptions

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L61)　Pipeline enforcement points (pre-merge, post-merge, pre-deploy) are named.

**Accelerated MVP**　required — SAST and SCA in CI are cheap insurance　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l342"></a>

### L342 · Artifact · evidence collection plan

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L342) Compliance evidence plan → [evidence collection plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/evidence-collection-plan.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-4-plan)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The plan for which compliance controls need evidenced, what evidence satisfies each, where it&#x27;s produced, and how it&#x27;s captured and retained — so audits (internal or external) don&#x27;t turn into archaeology.

**依赖**　- Applicable regulations list and security control requirements · - Pipeline security controls · - Working CI/CD pipeline and provisioned environments · - Existing GRC or evidence-management tooling · - Audit-scheme requirements (SOC2, ISO, PCI, HIPAA)

**原件完成判据**　Each control lists evidence requirements (what, how often, who produces) · Source system is named per evidence stream · Retention period and storage location are specified per evidence type · Automation status is marked per control, with a gap plan where manual · Evidence review cadence and sign-off are defined · Audit-export format and responsible party are captured

**谁据此判断**　- Internal auditors — map evidence to controls during audits · - External auditors and customers — receive compiled evidence packages · - Developers and SRE — know which artifacts must be preserved · - Release Manager — gates releases on required evidence

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L53)　Automation status is marked per control, with a gap plan where manual.

**Accelerated MVP**　required when regulated; otherwise skip　·　两个导航副本均缺此项裁剪说明。

被引　[L188](PDLC-AWS-Define#aws-l188)、[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l343"></a>

### L343 · Artifact · IR plan &amp; runbook

本书的实践关联　[P21](PDLC-AWS-Practices#aws-p21)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L343) Incident response plan → [IR plan &amp; runbook](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/ir-plan-runbook.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-4-plan)　·　[专业判断 §182](PDLC-06-Quality-and-Reliability#pdlc-s182)

**对象**　The security incident response plan and its operational runbook — roles, severities, detection-to-containment steps, comms, legal and regulator notification paths, and evidence preservation. Written before you need it, rehearsed before launch.

**依赖**　- Threat model and applicable regulations · - Architecture document and data classification · - Security monitoring and SIEM capabilities · - SRE incident-management process (for shared tooling) · - Legal and comms partner commitments

**原件完成判据**　Severity taxonomy defines criteria for each level · Roles and paging tree (incident commander, comms, legal, exec) are named · Runbooks cover each incident class with step-by-step procedures · Regulatory notification clocks and templates are captured · Evidence-preservation and chain-of-custody guidance are documented · Post-incident review and learning-loop procedure is defined

**谁据此判断**　- Security operators and on-call responders — follow the runbook live · - SRE — coordinates technical response and uses shared tooling · - Legal and Comms — trigger notification workflows · - Product Sponsor — owns external comms approval for Sev-1

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L58)　Runbooks cover each incident class with step-by-step procedures.

**Accelerated MVP**　slim — &quot;who pages whom, where the runbook lives&quot; in one page is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l344"></a>

### L344 · Artifact · deployment runbook

本书的实践关联　[P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L344) Rollout &amp; rollback plan → [deployment runbook](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/deployment-runbook.md)　·　主责 [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-4-plan)　·　Stakeholders Site Reliability Engineer

Role 卡对照　[release-manager A](PDLC-AWS-Role-ReleaseManager#aws-4-plan)、[site-reliability-engineer R](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　[专业判断 §142](PDLC-05-Decisions#pdlc-s142)

**对象**　The operational playbook for rolling out the release — pre-deploy checks, deploy steps, progressive rollout controls (flags, canaries, rings), health signals to watch, and explicit rollback procedures. Executable under pressure by whoever is on-call.

**依赖**　- Working CI/CD pipeline and provisioned environments · - Service-level objectives and monitoring dashboards · - Feature flag plan · - Database migration strategy and integration map · - Change advisory or approval process

**原件完成判据**　Pre-deploy checklist and readiness gates are documented · Deploy sequence lists timing, owner, and expected duration per step · Progressive rollout plan specifies canary thresholds and promotion criteria · Health signals and stop/rollback triggers are defined · Rollback procedure has been tested in staging · Comms plan covers internal and customer-facing notifications

**谁据此判断**　- SRE on-call — executes deploy and monitors health · - Developers — participate in rollout windows and halt conditions · - Release Manager — runs the release using the runbook · - Product Owner and Sponsor — consulted on no-go/stop calls during high-risk rollouts

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L51)　Rollback procedure has been tested in staging.

**Accelerated MVP**　required — the MVP has to ship the same way twice　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l345"></a>

### L345 · Artifact · benefits plan

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L345) Benefits realization plan → [benefits plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/benefits-plan.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-4-plan)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The plan for how the benefits claimed in the business case will be measured, attributed, and reviewed after launch — metric definitions, baselines, cadence, accountable owners, and the decision mechanism if benefits fall short.

**依赖**　- Approved business case and ROI model · - KPI definitions · - Telemetry plan and KPI instrumentation · - Data classification and access constraints · - Stakeholder commitments on what &quot;success&quot; looks like

**原件完成判据**　Each benefit has a measurement definition with baseline and target values · Attribution method is stated per benefit · Measurement source and data owner are named per benefit · Review cadence and sign-off rubric are defined · A shortfall trigger and path to business-case reforecast are specified

**谁据此判断**　- Product Sponsor — approves the plan and uses it in portfolio reviews · - Product Owner — aligns roadmap to benefit drivers · - Business Analyst — produces the ongoing benefits tracking in Operate · - Finance — reconciles claimed benefits to ledger impact

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L48)　Each benefit has a measurement definition with baseline and target values.

**Accelerated MVP**　optional when benefits are measured directly from KPI telemetry　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l347"></a>

### L347 · Artifact · stakeholder comms plan

本书的实践关联　[P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L347) Stakeholder communication plan → [stakeholder comms plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/stakeholder-comms-plan.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The plan for who needs to know what, when, and through which channel across the initiative. Each audience has message goals, cadence, format, and an owner. Drives the actual comms the PM executes.

**依赖**　- Stakeholder map and affected-audiences list · - Governance calendar · - Benefits plan and KPI definitions (what you&#x27;ll brief) · - Risk register (what you&#x27;ll disclose) · - Change-control and escalation policy

**原件完成判据**　Audience segments list interest, influence, and information needs · Message objectives are stated per audience · Channel, format, and frequency are specified per audience · Each comms thread has an owner and backup · Escalation triggers that change cadence or audience are defined · Templates for recurring comms are referenced

**谁据此判断**　- Project Manager — executes the cadence and logs executed comms · - Product Owner and Sponsor — use it to shape their own stakeholder messaging · - Business Analyst — refines the plan as scope and risks evolve · - Sales, Support, and Marketing — know how and when product info reaches them

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L70)　Escalation triggers that change cadence or audience are defined.

**Accelerated MVP**　optional when stakeholders are inside the squad　·　两个导航副本均缺此项裁剪说明。

被引　[L194](PDLC-AWS-Define#aws-l194)、[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l348"></a>

### L348 · Artifact · executed comms per cadence

本书的实践关联　[P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L348) Execute stakeholder communication cadence → [executed comms per cadence](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/executed-comms-per-cadence.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The archive of communications actually delivered against the stakeholder comms plan — meeting invites and minutes, status emails, briefing decks, memos — tied to the cadence they were intended to satisfy.

**依赖**　- Stakeholder comms plan · - Governance calendar · - Feature/epic status report and weekly status content · - RAID log updates needing disclosure · - Source comms artifacts from PO, Sponsor, and BA

**原件完成判据**　Log entries record date, audience, channel, topic, and artifact link for each comm · Meeting minutes capture decisions and follow-ups · Deck and email snapshots are retained in a central location · Gaps against planned comms are marked with a recovery note · Stakeholder feedback is captured against the relevant entries · Each entry links back to the stakeholder comms plan item it fulfills

**谁据此判断**　- Business Analyst — refines the comms plan based on what worked · - Product Sponsor — knows the organization is informed at the right altitude · - Auditors and governance reviewers — trace disclosures to dates · - Incoming PMs — onboard faster with an auditable comms trail

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L54)　Log entries record date, audience, channel, topic, and artifact link.

**Accelerated MVP**　optional when the comms plan itself is optional　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l349"></a>

### L349 · Artifact · RAID log

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L349) Dependency / RAID management setup → [RAID log](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/raid-log.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The consolidated Risks, Assumptions, Issues, and Dependencies log — one place where anything that could alter the plan is tracked with owner, date, and state. Sits alongside the risk register but captures the broader set.

**依赖**　- Risk register and dependency list · - Stakeholder workshop outcomes · - Cross-team sync notes and status updates · - RAID entries surfaced in daily standups · - Change-control package inputs

**原件完成判据**　Risks section summarizes entries traced to the risk register · Assumptions list validation status and owner per entry · Issues record remediation plan and ETA · Dependencies capture direction, counterparty, committed date, and confidence · Each entry has a change history · Entries link to the decisions, meetings, or artifacts they tie to

**谁据此判断**　- Product Sponsor — sees top issues and cross-team dependencies · - Architect and Security — track technical/compliance items they own · - PMO or governance forums — review cadence · - Incoming PMs — onboard from the RAID log as their primary handover artifact

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L64)　Each entry has a change history and links to decisions or artifacts.

**Accelerated MVP**　slim — the risk register plus an open-issues list is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l350"></a>

### L350 · Artifact · governance calendar

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L350) Governance cadence setup → [governance calendar](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/governance-calendar.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-4-plan)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　The schedule of governance and delivery ceremonies — standups, iteration reviews, stage gates, steering, architecture/security reviews, release windows — with attendees, purpose, and artifacts produced by each.

**依赖**　- Baselined schedule and iteration plan · - Stakeholder comms plan · - Escalation policy and change-control process · - Security/architecture review cadences already in use enterprise-wide · - Release Manager&#x27;s release-window constraints

**原件完成判据**　Every ceremony lists cadence and duration · Attendees, chair, and decision authority are named per ceremony · Standing agenda and required pre-reads are specified · Input and output artifacts are listed per ceremony · Gates and approval checkpoints are called out explicitly · Calendar integration and timezone handling are documented

**谁据此判断**　- All delivery roles — schedule their work around the cadence · - Product Sponsor — knows when decisions are requested of them · - Governance/PMO functions — track ceremony completion · - Joiners to the initiative — onboard to the rhythm quickly

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L57)　Gates and approval checkpoints are called out explicitly.

**Accelerated MVP**　optional when the squad&#x27;s own cadence is the only cadence　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)

<a name="aws-l351"></a>

### L351 · Artifact · changelog review process

本书的实践关联　[P15](PDLC-AWS-Practices#aws-p15) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L351) Change-review process setup → [changelog review process](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/changelog-review-process.md)　·　主责 [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　Stakeholders 原卡未列

Role 卡对照　[site-reliability-engineer A](PDLC-AWS-Role-SiteReliabilityEngineer#aws-4-plan)　·　[专业判断 §135](PDLC-05-Decisions#pdlc-s135)

**对象**　The defined process for reviewing changes flowing toward production — how PRs, infra changes, and dependency updates are classified, who reviews, what SLAs apply, and how changelogs are curated for release notes and audit.

**依赖**　- Working CI/CD pipeline and pipeline security controls · - Deployment runbook · - Release Manager&#x27;s cadence and release-window constraints · - Enterprise change-management policy (if applicable) · - Feature flag plan (flags change release-risk profile)

**原件完成判据**　Change classifications and routing rules are defined · Review SLAs and minimum-reviewer requirements are specified per class · Merge-gate criteria and pipeline enforcement mechanisms are documented · Changelog format and capture automation are specified · Emergency-change procedure and post-hoc review steps are captured · Process-health metrics (review time, escape rate) are named

**谁据此判断**　- Developers — operate within the process on every PR · - Release Manager — consumes curated changelog for release notes · - Security &amp; Compliance — audits change controls and emergency changes · - SRE on-call — references changelog during incidents for recent-change correlation

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/README.md#L49)　Merge-gate criteria and pipeline enforcement mechanisms are documented.

**Accelerated MVP**　slim — &quot;every PR gets a reviewer&quot; is the review process　·　两个导航副本均缺此项裁剪说明。

被引　[L318](PDLC-AWS-Plan#aws-l318)、[L320](PDLC-AWS-Plan#aws-l320)、[L321](PDLC-AWS-Plan#aws-l321)、[L323](PDLC-AWS-Plan#aws-l323)、[L324](PDLC-AWS-Plan#aws-l324)、[L346](PDLC-AWS-Plan#aws-l346)
