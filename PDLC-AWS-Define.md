# Define（定义）· 谁应取得哪种可以复核的结果？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md)　·　[回到本书的判断](PDLC-06-Requirements#pdlc-s149)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

组织能办不表示软件必须代办。把必要外方保证、可拒绝条件和无法确定时的行为交给设计。跨岗签认用来暴露承接冲突，不能代替业务方采纳条款。

**近邻反证**　两份一致的规格如都缺外方确认权，不能靠共同签字把代办改成终局决定。

**可对读的原项**　[L182 capability gap report](PDLC-AWS-Define#aws-l182) → [L173 requirements document](PDLC-AWS-Define#aws-l173) → [L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175) → [L174 approved requirements](PDLC-AWS-Define#aws-l174) → [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) → [L200 Define exit decision](PDLC-AWS-Define#aws-l200)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　Business Analyst 和 Product Owner 组织要求、范围、价值和追溯；Architect、QA、Security & Compliance 查系统、测试和控制；Sponsor 核章程或商业取舍。要求批准、各专业确实能承接、进入 Design 的判断是三项。源单件由 BA 担纲取得批准的专业工作，不能据此说 BA 有批准权。L200 的 Accelerated MVP 说明用 “ready to build” 表达精简条件。阶段原文和同一原件的 Exit signal 指向 Design。若只批准进入设计，不能据此跳过尚未满足的设计和策划条件直接开工。即使获准查看送审稿，也要查明撤权以后怎样处理已取得的副本。

**原阶段意图**　Define is where a validated opportunity becomes a signed contract: what the product must do, for whom, within what budget, against what KPIs, under which regulations, and sold through which commercial model. Every later phase will reference the documents produced here. Ambiguity that survives Define becomes a defect at launch. · Define is led by the Business Analyst (drafting and iterating requirements, traceability, process models, and change-impact analysis), the Product Owner (ratifying roadmap, success metrics, and MVP scope), and the Architect (NFRs, dependency mapping, technical feasibility, system context). The Product Sponsor formally ratifies the business case, approves the charter, and commits to the commercial model. Security &amp; Compliance derives regulatory scope into testable controls and confirms data classification. QA/Tester maps test cases to requirements. Sales &amp; Marketing drafts the initial GTM plan. Customer Support defines the support process model. Project Manager facilitates the charter, runs stakeholder workshops, drafts the schedule, and identifies affected audiences. Developer provides effort estimates. · The phase ends at the Define stage-gate review. Only initiatives with approved requirements, ratified business case, decided commercial model, and cross-role sign-off move to Design.

[L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199)　总索引的 All roles 在对象卡中限定为实际执行这些要求的角色。按参与范围分别确认，记录条件和争议。不能把所有十四岗机械设为签字人。

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-2-define) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-2-define) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-2-define) · [Architect](PDLC-AWS-Role-Architect#aws-2-define) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-2-define) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-2-define) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-2-define) · [Developer](PDLC-AWS-Role-Developer#aws-2-define) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-2-define) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-2-define) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-2-define) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-2-define) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-2-define)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§012](PDLC-01-Product#pdlc-s012)　比较投入时沿同一人群、时段与假设追到实际值。预算获准、收益预测和事后归因分别举证。 [L167 approved business case](PDLC-AWS-Define#aws-l167)、[L169 commercial model decision](PDLC-AWS-Define#aws-l169)

- [§053](PDLC-03-Phases#pdlc-s053)　资源承诺、环境可达、人员能独立承担和首次联合工作分别成立。查特定候选的开工条件。 [L168 signed product charter](PDLC-AWS-Define#aws-l168)、[L195 charter draft](PDLC-AWS-Define#aws-l195)、[L196 stakeholder workshop outcomes](PDLC-AWS-Define#aws-l196)、[L197 draft project schedule](PDLC-AWS-Define#aws-l197)

- [§051](PDLC-03-Phases#pdlc-s051)　排序要能说明哪个改变受保护、哪个推迟。进入待办或路线图不改变当前用户的有效义务。 [L170 product roadmap](PDLC-AWS-Define#aws-l170)、[L172 MVP scope statement](PDLC-AWS-Define#aws-l172)

- [§238](PDLC-07-Operations#pdlc-s238)　先认清观察单位、分母、缺失与反事实。采集通路可用不说明用户受益，结果变化也可能来自覆盖改变。 [L171 KPI definitions](PDLC-AWS-Define#aws-l171)

- [§149](PDLC-06-Requirements#pdlc-s149)　核要求如何分配给业务方、系统与软件。可追到条文仍须查其有效版本、外部保证与相容性。 [L173 requirements document](PDLC-AWS-Define#aws-l173)、[L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175)、[L177 traceability matrix](PDLC-AWS-Define#aws-l177)、[L179 process models](PDLC-AWS-Define#aws-l179)、[L180 system-to-process map](PDLC-AWS-Define#aws-l180)、[L181 change impact assessment](PDLC-AWS-Define#aws-l181)、[L182 capability gap report](PDLC-AWS-Define#aws-l182)、[L184 NFR document](PDLC-AWS-Define#aws-l184)、[L192 test-to-requirement coverage map](PDLC-AWS-Define#aws-l192)、[L193 support process model](PDLC-AWS-Define#aws-l193)

- [§139](PDLC-05-Decisions#pdlc-s139)　追到决定人、对象、所附条件与生效范围。共同参与和报告主责不能自动授予每位参加者批准权。 [L174 approved requirements](PDLC-AWS-Define#aws-l174)、[L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199)、[L200 Define exit decision](PDLC-AWS-Define#aws-l200)

- [§185](PDLC-06-Protection#pdlc-s185)　**资料使用。** 从资料流向确定义务、例外决定者及有效期。审查结论只随受审用途走，数据变更要查新增暴露。 **控制核验。** 将保护条件映射到实际覆盖的对象与配置。发现问题、处置、复验和剩余风险的接受分别有据。 [L176 data inventory &amp; classification](PDLC-AWS-Define#aws-l176)、[L186 applicable-regulations list](PDLC-AWS-Define#aws-l186)、[L187 security control requirements](PDLC-AWS-Define#aws-l187)、[L188 control-to-test coverage map](PDLC-AWS-Define#aws-l188)、[L189 privacy impact assessment](PDLC-AWS-Define#aws-l189)、[L190 confirmed data classification](PDLC-AWS-Define#aws-l190)

- [§158](PDLC-06-Architecture-and-Data#pdlc-s158)　设计假设要回到运行组合。接口相同仍可能语义变更，局部可行性不能推出受支持路径成立。 [L178 solution recommendation](PDLC-AWS-Define#aws-l178)、[L183 technical feasibility findings](PDLC-AWS-Define#aws-l183)、[L185 dependency list](PDLC-AWS-Define#aws-l185)

- [§055](PDLC-03-Phases#pdlc-s055)　核对基线、变化、剩余补救时间和实际承接。通报送达不表示阻碍已经解除。 [L191 effort estimates](PDLC-AWS-Define#aws-l191)

- [§088](PDLC-03-Discovery-and-Definition#pdlc-s088)　接触、可达、采用和续用分开观察。对外承诺还要核具体合同权和交付责任。 [L194 affected-audiences list](PDLC-AWS-Define#aws-l194)、[L198 draft GTM plan](PDLC-AWS-Define#aws-l198)

## Outcome · 需要成立的结果（6）

<a name="aws-l167"></a>

### L167 · Outcome · approved business case

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L167) Ratify business case → [approved business case](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/approved-business-case.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**用途与限制**　初步商业论证成为后续取舍与效果比较的依据；变动须有现行批准。

**对象**　The business case drafted in Discover is now formally ratified by the Product Sponsor as the financial contract for the initiative. All future decisions (scope, pricing, sunset) will be judged against this.

**进入条件**　- ROI model refined with Discover-era evidence · - Unit economics assumptions documented · - Finance has signed off on the method

**原件完成判据**　ROI model lists its assumptions and sensitivity ranges · Continue / pivot / kill thresholds are stated with numeric values · A named owner is assigned for tracking actuals against the plan · Sponsor ratification is recorded against the ratified version

**出口信号**　Benefits realization tracking can begin, and any scope change now triggers business-case impact review.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L75)　Continue / pivot / kill thresholds are stated with numeric values.

**Accelerated MVP**　slim — re-confirming the back-of-napkin case is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L168](PDLC-AWS-Define#aws-l168)、[L170](PDLC-AWS-Define#aws-l170)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L176](PDLC-AWS-Define#aws-l176)、[L177](PDLC-AWS-Define#aws-l177)、[L178](PDLC-AWS-Define#aws-l178)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L181](PDLC-AWS-Define#aws-l181)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)、[L185](PDLC-AWS-Define#aws-l185)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L188](PDLC-AWS-Define#aws-l188)、[L189](PDLC-AWS-Define#aws-l189)、[L191](PDLC-AWS-Define#aws-l191)、[L192](PDLC-AWS-Define#aws-l192)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)、[L195](PDLC-AWS-Define#aws-l195)、[L196](PDLC-AWS-Define#aws-l196)、[L197](PDLC-AWS-Define#aws-l197)、[L198](PDLC-AWS-Define#aws-l198)

被引　[L122](PDLC-AWS-Discover#aws-l122)、[L243](PDLC-AWS-Design#aws-l243)、[L271](PDLC-AWS-Design#aws-l271)

<a name="aws-l169"></a>

### L169 · Outcome · commercial model decision

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P25](PDLC-AWS-Practices#aws-p25)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L169) Commercial / delivery model decision → [commercial model decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/commercial-model-decision.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　Stakeholders Product Owner, Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-2-define)、[product-owner R](PDLC-AWS-Role-ProductOwner#aws-2-define)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**用途与限制**　决定采用何种服务供给、计价和销售关系；不能从技术架构反推商业取舍已经批准。

**对象**　The Sponsor, PO, and Architect have decided how the product will be sold and delivered: SaaS vs. on-prem vs. hybrid, usage-based vs. subscription, direct vs. partner channel.

**进入条件**　- Pricing benchmark and competitive landscape reviewed · - Architect can articulate technical implications of each option

**原件完成判据**　Deployment model is selected (SaaS / self-hosted / hybrid) · Pricing model family is selected (per-seat / per-unit / tiered / outcome-based) · Channel strategy is named (direct / partner / marketplace) · Commercial assumptions feeding the business case are documented · Sponsor, Product Owner, and Architect are recorded as aligned on the decision

**出口信号**　Architecture, pricing, GTM, and legal all work against a single commercial target.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L77)　Deployment model, pricing family, and channel strategy are all selected.

**Accelerated MVP**　optional when the MVP isn&#x27;t commercialized　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L168](PDLC-AWS-Define#aws-l168)、[L170](PDLC-AWS-Define#aws-l170)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L176](PDLC-AWS-Define#aws-l176)、[L177](PDLC-AWS-Define#aws-l177)、[L178](PDLC-AWS-Define#aws-l178)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L181](PDLC-AWS-Define#aws-l181)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)、[L185](PDLC-AWS-Define#aws-l185)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L188](PDLC-AWS-Define#aws-l188)、[L189](PDLC-AWS-Define#aws-l189)、[L191](PDLC-AWS-Define#aws-l191)、[L192](PDLC-AWS-Define#aws-l192)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)、[L195](PDLC-AWS-Define#aws-l195)、[L196](PDLC-AWS-Define#aws-l196)、[L197](PDLC-AWS-Define#aws-l197)、[L198](PDLC-AWS-Define#aws-l198)

被引　[L178](PDLC-AWS-Define#aws-l178)

<a name="aws-l174"></a>

### L174 · Outcome · approved requirements

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L174) Review &amp; iterate on requirements → [approved requirements](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/approved-requirements.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders 

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　经相关方质疑和有权批准后，此版要求成为规定对象、义务与范围的依据。

**对象**　The requirements draft has been iterated with stakeholders and formally approved. It is now the authoritative description of what the product must do.

**进入条件**　- Requirements draft exists · - Stakeholders have reviewed and raised concerns · - BA has resolved or documented each concern

**原件完成判据**　Every functional requirement has at least one linked acceptance criterion · NFRs are linked back to the NFR document and covered · An explicit out-of-scope list is published alongside the approved set · A change-control procedure specifies how requirements may be modified after approval · Approval sign-off is recorded against a specific version of the document

**出口信号**　Design can begin with confidence about what it must satisfy.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L76)　Every functional requirement has at least one linked acceptance criterion.

**Accelerated MVP**　slim — PO acceptance of the backlog is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L168](PDLC-AWS-Define#aws-l168)、[L170](PDLC-AWS-Define#aws-l170)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L176](PDLC-AWS-Define#aws-l176)、[L177](PDLC-AWS-Define#aws-l177)、[L178](PDLC-AWS-Define#aws-l178)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L181](PDLC-AWS-Define#aws-l181)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)、[L185](PDLC-AWS-Define#aws-l185)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L188](PDLC-AWS-Define#aws-l188)、[L189](PDLC-AWS-Define#aws-l189)、[L191](PDLC-AWS-Define#aws-l191)、[L192](PDLC-AWS-Define#aws-l192)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)、[L195](PDLC-AWS-Define#aws-l195)、[L196](PDLC-AWS-Define#aws-l196)、[L197](PDLC-AWS-Define#aws-l197)、[L198](PDLC-AWS-Define#aws-l198)

<a name="aws-l190"></a>

### L190 · Outcome · confirmed data classification

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L190) Data classification confirmation → [confirmed data classification](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/confirmed-data-classification.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　Stakeholders 

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**用途与限制**　有依据核定实际处理的数据种类和敏感等级，供后续保护要求和环境选择使用。

**对象**　Security &amp; Compliance has confirmed the sensitivity tier of every data element the product handles — personal, financial, health, confidential, public.

**进入条件**　- BA has drafted data requirements &amp; classification · - Applicable-regulations list is current · - Privacy / DPIA assessment is in flight or complete

**原件完成判据**　Every element in the data inventory has a confirmed classification tier · Regulatory triggers are named per tier (GDPR / HIPAA / PCI / etc.) · Handling, retention, and residency requirements are specified per tier · Security &amp; Compliance sign-off is recorded against the confirmed classification

**出口信号**　Architect can design storage, access, and transfer paths that satisfy the classification.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L78)　Handling, retention, and residency requirements are specified per tier.

**Accelerated MVP**　required — downstream decisions depend on it　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L168](PDLC-AWS-Define#aws-l168)、[L170](PDLC-AWS-Define#aws-l170)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L176](PDLC-AWS-Define#aws-l176)、[L177](PDLC-AWS-Define#aws-l177)、[L178](PDLC-AWS-Define#aws-l178)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L181](PDLC-AWS-Define#aws-l181)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)、[L185](PDLC-AWS-Define#aws-l185)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L188](PDLC-AWS-Define#aws-l188)、[L189](PDLC-AWS-Define#aws-l189)、[L191](PDLC-AWS-Define#aws-l191)、[L192](PDLC-AWS-Define#aws-l192)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)、[L195](PDLC-AWS-Define#aws-l195)、[L196](PDLC-AWS-Define#aws-l196)、[L197](PDLC-AWS-Define#aws-l197)、[L198](PDLC-AWS-Define#aws-l198)

<a name="aws-l199"></a>

### L199 · Outcome · cross-role requirements sign-off

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P18](PDLC-AWS-Practices#aws-p18) · [P26](PDLC-AWS-Practices#aws-p26) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L199) Review requirements → [cross-role requirements sign-off](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/cross-role-requirements-sign-off.md)　·　主责 [All roles，限适用执行者](PDLC-AWS-Responsibilities#aws-shared)　·　Stakeholders 

Role 卡对照　集合签认，见本页说明。　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　实际承担方确认同一组要求能由各自职责接住；不能替代要求本身的批准或下游结果检查。

**对象**　Every role that will execute against these requirements — engineering, QA, SRE, security, support, sales — has reviewed and agreed they can deliver their part.

**进入条件**　- Approved requirements exist · - NFRs and regulatory scope are known · - Dependencies and estimates are on the table

**原件完成判据**　Each executing role has a named sign-off with date · Caveats or conditions attached to each sign-off are captured · Concerns raised during review show a resolution or an accepted disposition · No required role is missing a sign-off entry

**出口信号**　The Define stage-gate can proceed without lingering doubt that &#x27;someone downstream&#x27; will push back.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L79)　Each executing role has a named sign-off with date.

**Accelerated MVP**　slim — PO plus tech lead sign-off is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L168](PDLC-AWS-Define#aws-l168)、[L170](PDLC-AWS-Define#aws-l170)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L176](PDLC-AWS-Define#aws-l176)、[L177](PDLC-AWS-Define#aws-l177)、[L178](PDLC-AWS-Define#aws-l178)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L181](PDLC-AWS-Define#aws-l181)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)、[L185](PDLC-AWS-Define#aws-l185)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L188](PDLC-AWS-Define#aws-l188)、[L189](PDLC-AWS-Define#aws-l189)、[L191](PDLC-AWS-Define#aws-l191)、[L192](PDLC-AWS-Define#aws-l192)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)、[L195](PDLC-AWS-Define#aws-l195)、[L196](PDLC-AWS-Define#aws-l196)、[L197](PDLC-AWS-Define#aws-l197)、[L198](PDLC-AWS-Define#aws-l198)

被引　[L196](PDLC-AWS-Define#aws-l196)

<a name="aws-l200"></a>

### L200 · Outcome · Define exit decision

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L200) Define stage-gate review → [Define exit decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/define-exit-decision.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-2-define)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　决定当前定义是否足以投入后续设计及计划；不等于方案已存在或全部实施获准。

**对象**　The Define stage-gate. Sponsor and Architect decide whether the initiative is ready to move into detailed design and planning, or whether more discovery or refinement is needed.

**进入条件**　- All Define artifacts complete · - Cross-role requirements sign-off in hand · - Business case ratified and commercial model decided

**原件完成判据**　Decision is recorded as go / no-go / defer with rationale · Any pre-conditions for Design to begin are listed · Risk and dependency view is refreshed as of the gate date · Sponsor and Architect are recorded as decision participants

**出口信号**　Design work is authorized with scope, budget, and constraints understood.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L80)　Decision is recorded as go / no-go / defer with rationale.

**Accelerated MVP**　slim — an explicit &quot;ready to build&quot; is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L168](PDLC-AWS-Define#aws-l168)、[L170](PDLC-AWS-Define#aws-l170)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L176](PDLC-AWS-Define#aws-l176)、[L177](PDLC-AWS-Define#aws-l177)、[L178](PDLC-AWS-Define#aws-l178)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L181](PDLC-AWS-Define#aws-l181)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)、[L185](PDLC-AWS-Define#aws-l185)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L188](PDLC-AWS-Define#aws-l188)、[L189](PDLC-AWS-Define#aws-l189)、[L191](PDLC-AWS-Define#aws-l191)、[L192](PDLC-AWS-Define#aws-l192)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)、[L195](PDLC-AWS-Define#aws-l195)、[L196](PDLC-AWS-Define#aws-l196)、[L197](PDLC-AWS-Define#aws-l197)、[L198](PDLC-AWS-Define#aws-l198)

## Artifact · 可供检验的成果（28）

<a name="aws-l168"></a>

### L168 · Artifact · signed product charter

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L168) Approve product charter → [signed product charter](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/signed-product-charter.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　Stakeholders Product Owner

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-2-define)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　A short, formally approved document that names the initiative, its sponsor, its scope boundaries, its decision rights, and its success criteria. It is the authorizing document the org recognizes — &quot;this is a real initiative; these people can spend this money to do this work.&quot;

**依赖**　- Charter draft prepared by the PM · - Business case from Discover · - Strategic alignment statement · - Stakeholder map for decision rights

**原件完成判据**　Charter names the initiative, sponsor, product owner, and core team · Business outcome, success metrics, and explicit non-goals are stated · Scope boundaries and out-of-scope items are listed · Decision rights for scope, budget, and trade-offs are assigned to named roles · Budget envelope, schedule envelope, and governance cadence are specified

**谁据此判断**　- Product Owner and Project Manager — the daily authority reference · - Architect and Security &amp; Compliance — use it to understand scope boundaries · - Finance and the PMO — use it for portfolio and budget tracking

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L66)　Decision rights for scope, budget, and trade-offs are assigned to named roles.

**Accelerated MVP**　optional when the team is a single squad without cross-org commitments　·　两个导航副本均缺此项裁剪说明。

输入　[L122](PDLC-AWS-Discover#aws-l122)、[L123](PDLC-AWS-Discover#aws-l123)、[L137](PDLC-AWS-Discover#aws-l137)、[L195](PDLC-AWS-Define#aws-l195)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L170](PDLC-AWS-Define#aws-l170)、[L172](PDLC-AWS-Define#aws-l172)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L195](PDLC-AWS-Define#aws-l195)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)

<a name="aws-l170"></a>

### L170 · Artifact · product roadmap

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L170) Create &amp; manage product roadmap → [product roadmap](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/product-roadmap.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-2-define)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　A time-bounded sequence of outcome-oriented bets the product will pursue over the next 3–4 quarters, grouped by theme. It is not a dated feature list; it is a communication of intent with enough concreteness to plan around.

**依赖**　- Signed product charter and MVP scope statement · - KPI definitions to ensure themes map to measurable movement · - Capability gap report and dependency view from Architect · - Sponsor&#x27;s portfolio context and competitor moves

**原件完成判据**　Roadmap is organized into Now / Next / Later (or named quarters) by theme · Each theme states a problem, a hypothesis, and a target KPI movement · Each theme carries a confidence level and what would change its sequence · An explicit &quot;not on the roadmap&quot; list with rationale is included · Document carries a version number and last-updated stamp

**谁据此判断**　- Product Sponsor — uses it for portfolio-level sequencing conversations · - Business Analyst — aligns requirements and benefits tracking to roadmap themes · - Sales &amp; Marketing — previews to customers and builds GTM pipeline around it · - Architect — sequences platform and enabler work against it

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L63)　Each theme states a problem, a hypothesis, and a target KPI movement.

**Accelerated MVP**　slim — the MVP itself plus the next one-to-two iterations is enough　·　两个导航副本均缺此项裁剪说明。

输入　[L168](PDLC-AWS-Define#aws-l168)、[L171](PDLC-AWS-Define#aws-l171)、[L172](PDLC-AWS-Define#aws-l172)、[L182](PDLC-AWS-Define#aws-l182)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L172](PDLC-AWS-Define#aws-l172)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L195](PDLC-AWS-Define#aws-l195)、[L198](PDLC-AWS-Define#aws-l198)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)

<a name="aws-l171"></a>

### L171 · Artifact · KPI definitions

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L171) Success metrics / KPI definition → [KPI definitions](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/kpi-definitions.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-2-define)　·　Stakeholders Product Sponsor

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-2-define)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The precise, implementable definitions of the metrics the product will be judged by — formula, data source, cadence, owner, and target. Definitions at this level let engineers instrument, analysts compute, and everyone argue about the right thing.

**依赖**　- Outcome hypothesis and business case · - User personas for segmentation dimensions · - Existing analytics stack and data-model constraints · - Finance and Sponsor agreement on North-Star candidate

**原件完成判据**　Each KPI has a name, plain-language description, and exact formula with numerator, denominator, and filters · Data source and required events are named per KPI · Cadence and refresh-latency tolerance are specified · Targets and green/yellow/red thresholds are stated · Each KPI names an owner and a sign-off authority for definition changes

**谁据此判断**　- Architect and Developer — drive telemetry planning (in Plan) and instrumentation (in Build) · - Business Analyst — owns the traceability from KPI to requirement to test · - Product Sponsor — governs against these numbers at every gate and in Operate · - Sales &amp; Marketing — aligns commercial KPIs (ARR, pipeline) with product KPIs

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L58)　Each KPI has an exact formula with numerator, denominator, and filters.

**Accelerated MVP**　required — the MVP cannot be evaluated without named metrics　·　两个导航副本均缺此项裁剪说明。

输入　[L121](PDLC-AWS-Discover#aws-l121)、[L122](PDLC-AWS-Discover#aws-l122)、[L129](PDLC-AWS-Discover#aws-l129)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L170](PDLC-AWS-Define#aws-l170)、[L174](PDLC-AWS-Define#aws-l174)、[L184](PDLC-AWS-Define#aws-l184)、[L190](PDLC-AWS-Define#aws-l190)、[L193](PDLC-AWS-Define#aws-l193)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L402](PDLC-AWS-Build#aws-l402)

<a name="aws-l172"></a>

### L172 · Artifact · MVP scope statement

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L172) MVP / scope decision → [MVP scope statement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/mvp-scope-statement.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-2-define)　·　Stakeholders Product Sponsor

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-2-define)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-2-define)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　A written articulation of the minimum viable scope — the smallest coherent slice that can test the outcome hypothesis with real users. It is the line between &quot;first release&quot; and &quot;nice-to-have,&quot; and the stake in the ground for scope discipline through Build.

**依赖**　- Signed product charter and outcome hypothesis · - User personas and validated problem statement · - Product roadmap for where excluded items land · - Technical feasibility findings for what&#x27;s achievable in the window

**原件完成判据**　Statement names the outcome hypothesis the MVP will test · Statement identifies the primary persona and the one or two journeys that must work · Included capabilities are distinguished from explicit exclusions with rationale · Quality bar specifies performance, reliability, and accessibility thresholds · Success criteria define the keep-building / pivot / kill decision

**谁据此判断**　- Business Analyst — authors requirements inside this scope, not beyond it · - Architect and Developer — plan to build only what the MVP demands · - QA/Tester — focuses risk-based coverage on the MVP journeys · - Sales &amp; Marketing — sequences launch and enablement around MVP capabilities

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L59)　Success criteria define the keep-building / pivot / kill decision.

**Accelerated MVP**　required — this is the spec the accelerated path delivers against　·　两个导航副本均缺此项裁剪说明。

输入　[L121](PDLC-AWS-Discover#aws-l121)、[L126](PDLC-AWS-Discover#aws-l126)、[L129](PDLC-AWS-Discover#aws-l129)、[L168](PDLC-AWS-Define#aws-l168)、[L170](PDLC-AWS-Define#aws-l170)、[L183](PDLC-AWS-Define#aws-l183)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L170](PDLC-AWS-Define#aws-l170)、[L173](PDLC-AWS-Define#aws-l173)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L195](PDLC-AWS-Define#aws-l195)、[L198](PDLC-AWS-Define#aws-l198)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L402](PDLC-AWS-Build#aws-l402)

<a name="aws-l173"></a>

### L173 · Artifact · requirements document

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L173) Draft requirements → [requirements document](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/requirements-document.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The structured catalog of functional requirements for the initiative — each requirement uniquely identified, stated in outcome language, and tied back to a user job and a business benefit. This is the raw material every downstream team will consume.

**依赖**　- MVP scope statement for inclusion boundaries · - Validated problem statement and user personas · - Process models for behavior in context · - Stakeholder workshop outputs and prior discovery interviews

**原件完成判据**　Every requirement has a unique ID, title, and outcome-language statement · Each requirement names an originating persona and job-to-be-done · Each requirement carries a priority (MoSCoW or equivalent) and an MVP-inclusion flag · Assumptions, dependencies, and constraints are captured per requirement · Each requirement links to its acceptance criteria, relevant NFRs, and source evidence

**谁据此判断**　- Architect — derives design decisions and NFR responses · - Developer — estimates, implements, and references during code review · - QA/Tester — builds test-to-requirement coverage map · - Business Analyst (future you) — maintains the traceability matrix linking requirements → design → tests → benefits

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L64)　Every requirement has a unique ID and outcome-language statement.

**Accelerated MVP**　slim — user stories or acceptance criteria in the backlog suffice　·　两个导航副本均缺此项裁剪说明。

输入　[L126](PDLC-AWS-Discover#aws-l126)、[L129](PDLC-AWS-Discover#aws-l129)、[L172](PDLC-AWS-Define#aws-l172)、[L179](PDLC-AWS-Define#aws-l179)

下游　[L177](PDLC-AWS-Define#aws-l177)、[L192](PDLC-AWS-Define#aws-l192)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L175](PDLC-AWS-Define#aws-l175)、[L177](PDLC-AWS-Define#aws-l177)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)、[L190](PDLC-AWS-Define#aws-l190)、[L191](PDLC-AWS-Define#aws-l191)、[L192](PDLC-AWS-Define#aws-l192)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L253](PDLC-AWS-Design#aws-l253)、[L260](PDLC-AWS-Design#aws-l260)、[L267](PDLC-AWS-Design#aws-l267)、[L270](PDLC-AWS-Design#aws-l270)

<a name="aws-l175"></a>

### L175 · Artifact · testable acceptance criteria

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P17](PDLC-AWS-Practices#aws-p17) · [P18](PDLC-AWS-Practices#aws-p18)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L175) Acceptance criteria authoring → [testable acceptance criteria](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/testable-acceptance-criteria.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders QA/Tester

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)、[qa-tester R](PDLC-AWS-Role-QaTester#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The unambiguous, observable conditions under which a requirement is considered done — typically written in Given / When / Then form, tied to requirement IDs, and pre-agreed with QA. &quot;Testable&quot; is the load-bearing word: if a criterion cannot be observed by a human or a test, it is not an acceptance criterion.

**依赖**　- Requirements document and process models · - NFR document for non-functional criteria · - Business rules drafts · - QA input on test feasibility and coverage strategy

**原件完成判据**　Every acceptance criterion links to a requirement ID and has its own ID · Each criterion is phrased in Given / When / Then (or equivalent) observable form · Positive, negative, and edge cases are covered per requirement · Data conditions, personas, and pre-state are specified · Expected outcome includes a tolerance or threshold where performance is involved

**谁据此判断**　- QA/Tester — builds test designs and automation against these · - Developer — uses as Definition-of-Done input · - Product Owner — uses for increment acceptance in Build · - Security &amp; Compliance — traces control-to-test coverage map back to these

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L73)　Each criterion is phrased in Given / When / Then (or equivalent) observable form.

**Accelerated MVP**　required — &quot;done&quot; needs to be verifiable even for an MVP　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L179](PDLC-AWS-Define#aws-l179)、[L184](PDLC-AWS-Define#aws-l184)、[L270](PDLC-AWS-Design#aws-l270)

下游　[L188](PDLC-AWS-Define#aws-l188)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L177](PDLC-AWS-Define#aws-l177)、[L190](PDLC-AWS-Define#aws-l190)、[L192](PDLC-AWS-Define#aws-l192)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L260](PDLC-AWS-Design#aws-l260)、[L266](PDLC-AWS-Design#aws-l266)、[L272](PDLC-AWS-Design#aws-l272)

<a name="aws-l176"></a>

### L176 · Artifact · data inventory &amp; classification

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L176) Data requirements &amp; classification → [data inventory &amp; classification](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/data-inventory-classification.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-2-define)、[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The catalogue of every data element the product will create, ingest, process, store, or share, each mapped to a classification tier and a lawful basis. This is the authoritative data register the architecture, security, and privacy work will anchor to.

**依赖**　- Data-sensitivity flag from Discover · - Regulatory risk flag and applicable-regulations list · - Process models and system-to-process map · - Org data classification policy and existing data catalog

**原件完成判据**　Each data element has a name, source, purpose, and named owner · Every element carries a classification tier per org policy · Personal-data flags (PII / PHI / PCI / children&#x27;s data / biometrics) are set where applicable · Lawful basis and retention period are stated per element · Residency and cross-border transfer constraints are captured

**谁据此判断**　- Architect — drives data model and residency decisions · - Security &amp; Compliance — drives privacy impact assessment and security control requirements · - Developer — uses it to honor classification-aware logging, masking, and retention

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L53)　Every element carries a classification tier per org policy.

**Accelerated MVP**　slim — list the personal/sensitive data the MVP touches; full inventory comes with scale　·　两个导航副本均缺此项裁剪说明。

输入　[L133](PDLC-AWS-Discover#aws-l133)、[L134](PDLC-AWS-Discover#aws-l134)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L186](PDLC-AWS-Define#aws-l186)

下游　[L187](PDLC-AWS-Define#aws-l187)、[L189](PDLC-AWS-Define#aws-l189)、[L253](PDLC-AWS-Design#aws-l253)

被引　[L134](PDLC-AWS-Discover#aws-l134)、[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L180](PDLC-AWS-Define#aws-l180)、[L184](PDLC-AWS-Define#aws-l184)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L189](PDLC-AWS-Define#aws-l189)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L273](PDLC-AWS-Design#aws-l273)

<a name="aws-l177"></a>

### L177 · Artifact · traceability matrix

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L177) Requirements traceability matrix → [traceability matrix](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/traceability-matrix.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　A table linking each requirement to its sources (persona, business rule, regulation), its design artifacts, its tests, and — in later phases — its release and benefits. Rows are requirement IDs; columns trace upstream and downstream relationships.

**依赖**　- Requirements document and testable acceptance criteria · - NFR document and applicable-regulations list · - Test-to-requirement coverage map and control-to-test coverage map

**原件完成判据**　Matrix includes columns for source, requirement ID, NFR links, design artifact, acceptance criteria, test case, release, and benefit · Every requirement ID appears as a row with upstream source populated · Links are navigable in both directions (requirement to test and test to requirement) · Compliance-critical rows are flagged for coverage · An exceptions register captures deferred, rejected, or out-of-scope requirements with rationale

**谁据此判断**　- Security &amp; Compliance — uses it for audit evidence and PIA support · - Architect — uses it to validate design covers every committed requirement; feeds the updated traceability matrix in Design · - Project Manager — uses it during change impact coordination in Build · - QA/Tester — uses it to justify regression scope

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L74)　Links are navigable in both directions (requirement to test and back).

**Accelerated MVP**　optional when the squad keeps traceability in the backlog tool itself　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L184](PDLC-AWS-Define#aws-l184)、[L186](PDLC-AWS-Define#aws-l186)、[L188](PDLC-AWS-Define#aws-l188)、[L192](PDLC-AWS-Define#aws-l192)

下游　[L268](PDLC-AWS-Design#aws-l268)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L173](PDLC-AWS-Define#aws-l173)、[L174](PDLC-AWS-Define#aws-l174)、[L186](PDLC-AWS-Define#aws-l186)、[L190](PDLC-AWS-Define#aws-l190)、[L192](PDLC-AWS-Define#aws-l192)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L268](PDLC-AWS-Design#aws-l268)

<a name="aws-l178"></a>

### L178 · Artifact · solution recommendation

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L178) Solution options evaluation → [solution recommendation](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/solution-recommendation.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-2-define)、[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　A reasoned recommendation of one option from a set of viable solution approaches — build, buy, partner, extend existing, or do nothing — with the evidence and trade-offs that led there. It is a decision-support artifact: the Sponsor signs, the team builds.

**依赖**　- Capability gap report and technical feasibility findings · - NFR document — options that cannot meet NFRs are out · - ROI technical inputs and vendor indicative pricing · - Commercial model decision framing

**原件完成判据**　At least three options (including &quot;do nothing&quot;) are evaluated with elimination rationale for rejects · Evaluation criteria and weights are stated · Each option has evidence-backed scores against the criteria · Total cost of ownership is estimated per viable option · Recommendation states the reasoning, a dissenting view, and attached conditions or risks

**谁据此判断**　- Product Sponsor — ratifies the build-vs-buy decision in Design · - Architect — refines the chosen approach through technical options assessment · - Project Manager — sequences dependencies around the chosen option · - Finance — uses TCO view for budget and depreciation treatment

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L67)　At least three options (including &quot;do nothing&quot;) are evaluated with elimination rationale.

**Accelerated MVP**　slim — a one-paragraph &quot;we chose X because Y&quot; is enough　·　两个导航副本均缺此项裁剪说明。

输入　[L132](PDLC-AWS-Discover#aws-l132)、[L169](PDLC-AWS-Define#aws-l169)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)

下游　[L242](PDLC-AWS-Design#aws-l242)、[L249](PDLC-AWS-Design#aws-l249)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L182](PDLC-AWS-Define#aws-l182)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L249](PDLC-AWS-Design#aws-l249)

<a name="aws-l179"></a>

### L179 · Artifact · process models

本书的实践关联　[P05](PDLC-AWS-Practices#aws-p05)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L179) Business process modeling (as-is / to-be) → [process models](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/process-models.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　As-is and to-be diagrams of the business processes the product participates in — who does what, in what order, with what inputs and outputs, and where the product fits. Typically BPMN or an equivalent lightweight swim-lane notation.

**依赖**　- Process interviews and observation sessions with operators · - Validated problem statement and user personas · - Existing SOPs, runbooks, and support playbooks · - Metrics on current cycle times and error rates if available

**原件完成判据**　Both as-is and to-be diagrams exist for each in-scope process · As-is includes current pain points, cycle times, and error paths · To-be shows measurable improvements against the as-is · Swim lanes are drawn for each actor (user, system, integration partner) · Happy path, alternate paths, and exception handling are each depicted

**谁据此判断**　- Architect — derives the system-to-process map from these · - Product Owner — uses to-be to validate scope and sequence · - Customer Support — uses to-be to shape the support process model · - Change management (if separate) — uses delta to plan affected-audiences communications

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L62)　Both as-is and to-be diagrams exist for each in-scope process.

**Accelerated MVP**　optional when the MVP doesn&#x27;t change existing business processes　·　两个导航副本均缺此项裁剪说明。

输入　[L126](PDLC-AWS-Discover#aws-l126)、[L129](PDLC-AWS-Discover#aws-l129)

下游　[L180](PDLC-AWS-Define#aws-l180)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L173](PDLC-AWS-Define#aws-l173)、[L174](PDLC-AWS-Define#aws-l174)、[L175](PDLC-AWS-Define#aws-l175)、[L176](PDLC-AWS-Define#aws-l176)、[L180](PDLC-AWS-Define#aws-l180)、[L181](PDLC-AWS-Define#aws-l181)、[L189](PDLC-AWS-Define#aws-l189)、[L190](PDLC-AWS-Define#aws-l190)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L253](PDLC-AWS-Design#aws-l253)、[L258](PDLC-AWS-Design#aws-l258)、[L270](PDLC-AWS-Design#aws-l270)

<a name="aws-l180"></a>

### L180 · Artifact · system-to-process map

本书的实践关联　[P05](PDLC-AWS-Practices#aws-p05)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L180) System context overlay on processes → [system-to-process map](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/system-to-process-map.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The overlay that shows which systems (current and planned) enact which steps of the business processes — and where the product under development fits in. It is the bridge from BA-owned process models to Architect-owned integration design.

**依赖**　- Process models as-is and to-be · - Enterprise application catalog and existing integration map · - Capability gap report and dependency list · - Data inventory &amp; classification

**原件完成判据**　Every process step is mapped to the system(s) that enact it · Data entering and leaving each system at each step is shown · Each step is classified manual or automated · System ownership (our org / partner / vendor) and SLA reality are captured · Systems are labelled in-scope for change versus out-of-scope

**谁据此判断**　- Architect (future you) — evolves this into the Design-phase integration map · - Business Analyst — validates that to-be processes are actually enactable · - Security &amp; Compliance — identifies systems-of-record for compliance data · - Developer — uses it to scope integration work early

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L70)　Every process step is mapped to the system(s) that enact it.

**Accelerated MVP**　optional when there is no process change to map　·　两个导航副本均缺此项裁剪说明。

输入　[L176](PDLC-AWS-Define#aws-l176)、[L179](PDLC-AWS-Define#aws-l179)、[L182](PDLC-AWS-Define#aws-l182)、[L185](PDLC-AWS-Define#aws-l185)

下游　[L252](PDLC-AWS-Design#aws-l252)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L176](PDLC-AWS-Define#aws-l176)、[L179](PDLC-AWS-Define#aws-l179)、[L181](PDLC-AWS-Define#aws-l181)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L185](PDLC-AWS-Define#aws-l185)、[L189](PDLC-AWS-Define#aws-l189)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L252](PDLC-AWS-Design#aws-l252)

<a name="aws-l181"></a>

### L181 · Artifact · change impact assessment

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L181) Change impact analysis → [change impact assessment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/change-impact-assessment.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-2-define)、[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　A structured analysis of who and what is affected by introducing the product — people, processes, systems, policies, partners — and what work is needed for each to absorb the change. This is distinct from the in-flight &quot;change control&quot; mechanism; it is pre-build impact scoping.

**依赖**　- Process models and system-to-process map · - Stakeholder map · - Affected-audiences list · - Support process model for support-side impact

**原件完成判据**　Assessment names affected groups with the nature of impact for each · Process changes show an explicit as-is to to-be delta · System changes are classified as new / changed / retired · Training and enablement needs are identified per affected group · Residual risks of un-absorbed change are listed with owners

**谁据此判断**　- Project Manager — uses it to shape the change / comms plan in Plan · - Business Analyst (future you) — maintains it through Build as scope evolves · - Customer Support and Sales &amp; Marketing — scope enablement from it · - Product Sponsor — tests &quot;is the org ready to absorb this?&quot; before committing budget

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L50)　Process changes show an explicit as-is to to-be delta.

**Accelerated MVP**　optional when the MVP has no downstream-system impact　·　两个导航副本均缺此项裁剪说明。

输入　[L123](PDLC-AWS-Discover#aws-l123)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L193](PDLC-AWS-Define#aws-l193)、[L194](PDLC-AWS-Define#aws-l194)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L194](PDLC-AWS-Define#aws-l194)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)

<a name="aws-l182"></a>

### L182 · Artifact · capability gap report

本书的实践关联　[P05](PDLC-AWS-Practices#aws-p05)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L182) Gap analysis → [capability gap report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/capability-gap-report.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-2-define)、[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　A gap analysis of required capabilities vs. what the organization, platform, and product already provide — categorized by build, buy, partner, or defer. It names the real work, not just the feature list.

**依赖**　- Requirements document and NFR document · - System-to-process map · - Enterprise capability model if one exists · - Technical feasibility findings

**原件完成判据**　Required capabilities are derived from specific requirements or to-be process steps · Each capability carries a gap classification (missing / partial / duplicative / undersized) · Each gap has a disposition (build / buy / partner / defer / reuse-with-extension) · Each gap carries an effort and time-to-capability estimate · Dependencies on other initiatives&#x27; capability work are named

**谁据此判断**　- Architect — drives solution recommendation and build-vs-buy · - Product Owner — uses it to sequence the roadmap realistically · - Project Manager — derives dependency list and risks · - Product Sponsor — sees the true scope of the initiative beyond the product itself

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L49)　Each gap has a disposition (build / buy / partner / defer / reuse-with-extension).

**Accelerated MVP**　optional when the MVP lives within existing capability　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L180](PDLC-AWS-Define#aws-l180)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)

下游　[L178](PDLC-AWS-Define#aws-l178)、[L185](PDLC-AWS-Define#aws-l185)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L170](PDLC-AWS-Define#aws-l170)、[L174](PDLC-AWS-Define#aws-l174)、[L178](PDLC-AWS-Define#aws-l178)、[L180](PDLC-AWS-Define#aws-l180)、[L183](PDLC-AWS-Define#aws-l183)、[L185](PDLC-AWS-Define#aws-l185)、[L190](PDLC-AWS-Define#aws-l190)、[L191](PDLC-AWS-Define#aws-l191)、[L197](PDLC-AWS-Define#aws-l197)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)

<a name="aws-l183"></a>

### L183 · Artifact · technical feasibility findings

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L183) Requirements technical feasibility review → [technical feasibility findings](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/technical-feasibility-findings.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-2-define)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The Architect&#x27;s deeper read on whether each requirement and NFR can be met with the available platform, patterns, and time budget. It promotes ambers from the Discover feasibility memo into explicit findings, and surfaces new ones discovered in Define.

**依赖**　- Requirements document and NFR document · - System-to-process map and current architecture · - Capability gap report · - Platform team input on capacity, roadmap, and known constraints

**原件完成判据**　Each requirement or NFR carries a feasibility rating with rationale · Findings name the specific platform, integration, or data constraints that drive them · Spike results or prototypes are cited for items that were de-risked · Where a requirement is infeasible as written, a recommended edit is proposed · Remaining amber or red risks list their mitigation posture

**谁据此判断**　- Business Analyst — edits requirements and acceptance criteria where needed · - Project Manager — updates risk register and sequence · - Product Owner — sees which scope items carry real delivery risk · - Architect (future you) — carries open questions into technical options assessment

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L71)　Each requirement or NFR carries a feasibility rating with rationale.

**Accelerated MVP**　slim — name the riskiest assumption and how the MVP tests it　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L180](PDLC-AWS-Define#aws-l180)、[L182](PDLC-AWS-Define#aws-l182)、[L184](PDLC-AWS-Define#aws-l184)

下游　[L249](PDLC-AWS-Design#aws-l249)

文中引用　[L124](PDLC-AWS-Discover#aws-l124)

被引　[L132](PDLC-AWS-Discover#aws-l132)、[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L172](PDLC-AWS-Define#aws-l172)、[L174](PDLC-AWS-Define#aws-l174)、[L178](PDLC-AWS-Define#aws-l178)、[L182](PDLC-AWS-Define#aws-l182)、[L190](PDLC-AWS-Define#aws-l190)、[L191](PDLC-AWS-Define#aws-l191)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L249](PDLC-AWS-Design#aws-l249)

<a name="aws-l184"></a>

### L184 · Artifact · NFR document

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P09](PDLC-AWS-Practices#aws-p09) · [P17](PDLC-AWS-Practices#aws-p17) · [P20](PDLC-AWS-Practices#aws-p20)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L184) Non-functional requirements definition → [NFR document](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/nfr-document.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-2-define)　·　Stakeholders Business Analyst

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-2-define)、[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The catalog of non-functional requirements — performance, availability, scalability, security, privacy, maintainability, observability, portability, usability, accessibility — each quantified with a target, a measurement method, and a rationale. NFRs are requirements too, just the kind that usually determine build cost.

**依赖**　- Requirements document for functional context · - Applicable-regulations list and data inventory &amp; classification · - KPI definitions and Sponsor&#x27;s appetite for cost · - Platform team&#x27;s current SLIs / SLOs and cost baselines

**原件完成判据**　Each NFR has a unique ID, category, and quantified target with tolerance · Each NFR specifies a measurement method and data source · Each NFR ties its target to a business need or regulatory obligation · Applicability scope (services / tiers / personas / geographies) is stated per NFR · Trade-offs between competing NFRs are captured

**谁据此判断**　- Architect (future you) — derives architecture, API, and data-model decisions · - Developer — uses as Definition-of-Done input for code and instrumentation · - QA/Tester — designs performance, resilience, and security tests · - Security &amp; Compliance — traces security control requirements and derives DPIA input

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L60)　Each NFR has a unique ID, category, and quantified target with tolerance.

**Accelerated MVP**　slim — define only the NFRs the MVP&#x27;s traffic and data sensitivity actually stress　·　两个导航副本均缺此项裁剪说明。

输入　[L171](PDLC-AWS-Define#aws-l171)、[L173](PDLC-AWS-Define#aws-l173)、[L176](PDLC-AWS-Define#aws-l176)、[L186](PDLC-AWS-Define#aws-l186)

下游　[L187](PDLC-AWS-Define#aws-l187)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L175](PDLC-AWS-Define#aws-l175)、[L177](PDLC-AWS-Define#aws-l177)、[L178](PDLC-AWS-Define#aws-l178)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L187](PDLC-AWS-Define#aws-l187)、[L190](PDLC-AWS-Define#aws-l190)、[L191](PDLC-AWS-Define#aws-l191)、[L192](PDLC-AWS-Define#aws-l192)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L267](PDLC-AWS-Design#aws-l267)、[L269](PDLC-AWS-Design#aws-l269)、[L272](PDLC-AWS-Design#aws-l272)

<a name="aws-l185"></a>

### L185 · Artifact · dependency list

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09) · [P10](PDLC-AWS-Practices#aws-p10) · [P13](PDLC-AWS-Practices#aws-p13)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L185) Dependency mapping → [dependency list](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/dependency-list.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-2-define)　·　Stakeholders Project Manager

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-2-define)、[project-manager R](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The register of everything the initiative depends on being true, delivered, or available — other teams&#x27; outputs, vendor commitments, platform capabilities, regulatory approvals, contract signatures — with owners, dates, and contingency posture.

**依赖**　- System-to-process map and capability gap report · - Portfolio and platform roadmaps for upstream commitments · - Vendor contracts and SLAs · - Applicable-regulations list for regulatory dependencies

**原件完成判据**　Each dependency has an ID, title, and type · Every dependency names a specific internal owner and counterpart, not a team · Each entry states a need-by date with current confidence · Each dependency specifies what the initiative cannot progress past without it · Each dependency carries a fallback or contingency statement

**谁据此判断**　- Project Manager — drives it into the RAID log and escalation in Plan and Build · - Product Sponsor — uses it for air-cover and cross-portfolio unblocks · - Architect (future you) — refines dependencies as design detail lands · - Release Manager — sequences integration testing around critical dependencies

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L54)　Each dependency carries a fallback or contingency statement.

**Accelerated MVP**　required — unknown dependencies kill MVPs　·　两个导航副本均缺此项裁剪说明。

输入　[L180](PDLC-AWS-Define#aws-l180)、[L182](PDLC-AWS-Define#aws-l182)、[L186](PDLC-AWS-Define#aws-l186)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L180](PDLC-AWS-Define#aws-l180)、[L182](PDLC-AWS-Define#aws-l182)、[L190](PDLC-AWS-Define#aws-l190)、[L197](PDLC-AWS-Define#aws-l197)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L252](PDLC-AWS-Design#aws-l252)、[L274](PDLC-AWS-Design#aws-l274)

<a name="aws-l186"></a>

### L186 · Artifact · applicable-regulations list

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L186) Regulatory / compliance scope assessment → [applicable-regulations list](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/applicable-regulations-list.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　Stakeholders Business Analyst

Role 卡对照　[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-2-define)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The definitive list of laws, regulations, standards, and contractual obligations the product must comply with, promoted from the Discover regulatory risk flag. For each, it names the specific controls, evidence, and audit cadence implied.

**依赖**　- Regulatory risk flag and data-sensitivity flag · - Data inventory &amp; classification · - Legal counsel for ambiguous scope · - Corporate control framework or compliance register

**原件完成判据**　Each entry names the regulation or standard, its jurisdiction, and the applicability trigger · Specific clauses or controls that apply are distinguished from those that do not · Attestation or audit requirements include a cadence · Third-party and vendor flow-down obligations are captured · Open questions and pending legal determinations are listed with the required decision

**谁据此判断**　- Security &amp; Compliance (future you) — derives security control requirements and the privacy impact assessment · - Architect — factors residency, encryption, and logging into design · - Business Analyst — adds compliance-derived rows to the traceability matrix · - Product Sponsor — sees the regulatory cost on the bet

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L48)　Each entry names the regulation, jurisdiction, and applicability trigger.

**Accelerated MVP**　required — compliance scope doesn&#x27;t get to be accelerated　·　两个导航副本均缺此项裁剪说明。

输入　[L133](PDLC-AWS-Discover#aws-l133)、[L134](PDLC-AWS-Discover#aws-l134)、[L176](PDLC-AWS-Define#aws-l176)

下游　[L177](PDLC-AWS-Define#aws-l177)、[L187](PDLC-AWS-Define#aws-l187)、[L189](PDLC-AWS-Define#aws-l189)

文中引用　[L133](PDLC-AWS-Discover#aws-l133)

被引　[L133](PDLC-AWS-Discover#aws-l133)、[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L176](PDLC-AWS-Define#aws-l176)、[L177](PDLC-AWS-Define#aws-l177)、[L184](PDLC-AWS-Define#aws-l184)、[L185](PDLC-AWS-Define#aws-l185)、[L187](PDLC-AWS-Define#aws-l187)、[L189](PDLC-AWS-Define#aws-l189)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L267](PDLC-AWS-Design#aws-l267)、[L270](PDLC-AWS-Design#aws-l270)、[L273](PDLC-AWS-Design#aws-l273)

<a name="aws-l187"></a>

### L187 · Artifact · security control requirements

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L187) Security &amp; compliance requirements derivation → [security control requirements](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/security-control-requirements.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The specific security controls the product must implement, derived from regulations, data classification, threat exposure, and the org&#x27;s control framework. Each control is expressed as a testable requirement the rest of the team can design and verify against.

**依赖**　- Applicable-regulations list and data inventory &amp; classification · - NFR document and draft privacy impact assessment · - Org&#x27;s control framework (ISO 27001, SOC2, NIST, internal) and secure pattern library · - Early threat sketches (pre-formal threat model)

**原件完成判据**　Each control has an ID, title, and a testable statement · Each control identifies its source (regulation / standard / internal policy / threat) · Implementation guidance (pattern, library, or standard) is named per control · Evidence required to prove the control and its verification method are specified · Each control names an owner role and a residual-risk statement if weakened

**谁据此判断**　- Architect — selects patterns and stack choices to meet controls · - Developer — implements and attests to controls in code · - QA/Tester — builds security test cases via the control-to-test coverage map · - Security &amp; Compliance (future you) — carries controls into threat model and approved security patterns

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L65)　Each control has an ID, title, and a testable statement.

**Accelerated MVP**　required when the data-sensitivity flag fires; otherwise slim to &quot;standard platform controls&quot;　·　两个导航副本均缺此项裁剪说明。

输入　[L176](PDLC-AWS-Define#aws-l176)、[L184](PDLC-AWS-Define#aws-l184)、[L186](PDLC-AWS-Define#aws-l186)、[L189](PDLC-AWS-Define#aws-l189)

下游　[L188](PDLC-AWS-Define#aws-l188)、[L255](PDLC-AWS-Design#aws-l255)、[L256](PDLC-AWS-Design#aws-l256)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L176](PDLC-AWS-Define#aws-l176)、[L184](PDLC-AWS-Define#aws-l184)、[L186](PDLC-AWS-Define#aws-l186)、[L188](PDLC-AWS-Define#aws-l188)、[L189](PDLC-AWS-Define#aws-l189)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L267](PDLC-AWS-Design#aws-l267)、[L269](PDLC-AWS-Design#aws-l269)、[L273](PDLC-AWS-Design#aws-l273)

<a name="aws-l188"></a>

### L188 · Artifact · control-to-test coverage map

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L188) Map security controls to test cases → [control-to-test coverage map](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/control-to-test-coverage-map.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　Stakeholders QA/Tester

Role 卡对照　[qa-tester R](PDLC-AWS-Role-QaTester#aws-2-define)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　A matrix mapping each security control to the test case(s) that verify it — automated, manual, or attestation-based. Rows are controls, columns are the tests that prove them, and gaps are things the audit will find if you don&#x27;t fix them first.

**依赖**　- Security control requirements · - Test-to-requirement coverage map for deduplication · - QA&#x27;s test strategy and automation capability · - CI/CD pipeline capability for automated evidence

**原件完成判据**　Every control ID traces to a control in the security control requirements · Each control row names at least one test case with its type (unit / integration / SAST / DAST / manual / attestation) · Each test row has an execution cadence stated · Evidence artifact location is specified per control · Coverage gaps are flagged with a named remediation plan

**谁据此判断**　- QA/Tester — authors or automates the tests and maintains the coverage view · - Security &amp; Compliance — uses it for audit and for the evidence collection plan · - Release Manager — validates controls are green before release · - Auditor — follows it to evidence-of-control

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L52)　Coverage gaps are flagged with a named remediation plan.

**Accelerated MVP**　optional when security controls reduce to platform defaults　·　两个导航副本均缺此项裁剪说明。

输入　[L187](PDLC-AWS-Define#aws-l187)、[L192](PDLC-AWS-Define#aws-l192)

下游　[L342](PDLC-AWS-Plan#aws-l342)

文中引用　[L187](PDLC-AWS-Define#aws-l187)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L175](PDLC-AWS-Define#aws-l175)、[L177](PDLC-AWS-Define#aws-l177)、[L187](PDLC-AWS-Define#aws-l187)、[L190](PDLC-AWS-Define#aws-l190)、[L192](PDLC-AWS-Define#aws-l192)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L272](PDLC-AWS-Design#aws-l272)

<a name="aws-l189"></a>

### L189 · Artifact · privacy impact assessment

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L189) Privacy / DPIA assessment → [privacy impact assessment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/privacy-impact-assessment.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-2-define)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　A structured assessment of how the product collects, uses, shares, retains, and safeguards personal data, and the residual risks to data subjects. Under GDPR and similar regimes, a DPIA (data protection impact assessment) is a legal requirement for higher-risk processing.

**依赖**　- Data inventory &amp; classification and applicable-regulations list · - Process models and system-to-process map · - Security control requirements · - DPO or Privacy Counsel for jurisdictional specifics

**原件完成判据**　Processing description covers data categories, subjects, purposes, and lawful basis · Data flow diagram highlights cross-border transfers · Necessity and proportionality are assessed, not just asserted · Risks to data subjects are listed with severity and mitigations mapped to controls · Residual risk statement is signed off by a named risk owner

**谁据此判断**　- Security &amp; Compliance (future you) — drives the threat model and carries DPIA into audit evidence · - Architect — translates mitigations into design choices · - Product Owner — sees where data minimization decisions are needed · - Regulator / auditor — examines on request

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L61)　Residual risk statement is signed off by a named risk owner.

**Accelerated MVP**　required when the MVP processes personal data　·　两个导航副本均缺此项裁剪说明。

输入　[L176](PDLC-AWS-Define#aws-l176)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)

下游　[L255](PDLC-AWS-Design#aws-l255)

被引　[L134](PDLC-AWS-Discover#aws-l134)、[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L176](PDLC-AWS-Define#aws-l176)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L253](PDLC-AWS-Design#aws-l253)、[L255](PDLC-AWS-Design#aws-l255)

<a name="aws-l191"></a>

### L191 · Artifact · effort estimates

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L191) Estimation / sizing → [effort estimates](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/effort-estimates.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-2-define)　·　Stakeholders Project Manager

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-2-define)、[project-manager R](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　[专业判断 §055](PDLC-03-Phases#pdlc-s055)

**对象**　Engineering sizing of the requirements and enabler work, expressed in whatever currency the team uses (points, T-shirt sizes, days, cost), with confidence bands. It is what turns the requirements document into a plannable body of work.

**依赖**　- Requirements document and NFR document · - Technical feasibility findings and capability gap report · - Historical throughput data from comparable work · - Team composition and realistic availability

**原件完成判据**　Each requirement or epic has an estimate with a confidence band, not a single point · Assumptions behind each estimate are documented · Explicit exclusions (integration, migration, enablement, hardening) are listed · Spike candidates are named where uncertainty is too high to size · Total envelope rolls up with a stated contingency rationale

**谁据此判断**　- Project Manager — baselines schedule and budget from it · - Product Sponsor — ratifies the envelope in Define exit and the Plan-phase commitment · - Business Analyst — uses precision to prune or resequence requirements · - Architect — sees where spike investment is required

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L57)　Each estimate has a confidence band, not a single point.

**Accelerated MVP**　slim — t-shirt sizing on the MVP scope items is enough　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L182](PDLC-AWS-Define#aws-l182)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L197](PDLC-AWS-Define#aws-l197)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L271](PDLC-AWS-Design#aws-l271)

<a name="aws-l192"></a>

### L192 · Artifact · test-to-requirement coverage map

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L192) Map test cases to requirements → [test-to-requirement coverage map](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/test-to-requirement-coverage-map.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　A matrix showing which test cases cover which requirements and acceptance criteria, with a coverage score. It is how QA shows the team exactly where confidence is earned and where risk still lives.

**依赖**　- Requirements document and testable acceptance criteria · - NFR document for non-functional coverage · - Control-to-test coverage map to avoid duplication · - QA strategy and automation capability

**原件完成判据**　Every requirement ID and acceptance criterion ID appears in the map · Each row lists covering test case IDs with test type · Each row carries a coverage status (covered / partial / uncovered / exempt) · Uncovered rows have a risk rating · Environment and data requirements are stated per test

**谁据此判断**　- Business Analyst — feeds it into the traceability matrix · - Developer — uses it to catch missing tests before merge · - Release Manager — gates release on critical-path coverage · - QA/Tester (future you) — evolves it into Design-era design-aligned test designs

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L72)　Each row carries a coverage status (covered / partial / uncovered / exempt).

**Accelerated MVP**　optional when acceptance criteria are embedded in the tests themselves　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L184](PDLC-AWS-Define#aws-l184)、[L188](PDLC-AWS-Define#aws-l188)

下游　[L177](PDLC-AWS-Define#aws-l177)、[L272](PDLC-AWS-Design#aws-l272)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L173](PDLC-AWS-Define#aws-l173)、[L174](PDLC-AWS-Define#aws-l174)、[L177](PDLC-AWS-Define#aws-l177)、[L188](PDLC-AWS-Define#aws-l188)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L272](PDLC-AWS-Design#aws-l272)

<a name="aws-l193"></a>

### L193 · Artifact · support process model

本书的实践关联　[P05](PDLC-AWS-Practices#aws-p05) · [P22](PDLC-AWS-Practices#aws-p22)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L193) Support process definition → [support process model](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/support-process-model.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-2-define)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The end-to-end model of how customers will get help with the product — tiers, channels, SLAs, triage paths, escalation routes, knowledge-base structure, and staffing implications. It is the support equivalent of an architecture diagram.

**依赖**　- User personas and expected support volume · - Process models and to-be customer journey · - KPI definitions for support-side metrics · - Existing support stack and team capacity

**原件完成判据**　Support tiers (T1/T2/T3) are defined with responsibility boundaries · Intake channels and triage rules are specified · SLA targets are listed by severity and contract tier · Escalation path includes named hand-offs to Engineering and SRE · Staffing model and training implications are stated

**谁据此判断**　- Project Manager — includes support readiness in Plan and launch readiness · - Technical Writer — aligns documentation plan with support&#x27;s KB taxonomy · - Product Owner — sees where product gaps will drive avoidable tickets · - Customer Support (future you) — operates it in live support processes and evolves it in Operate

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L69)　SLA targets are listed by severity and contract tier.

**Accelerated MVP**　optional when the MVP has no external support motion　·　两个导航副本均缺此项裁剪说明。

输入　[L129](PDLC-AWS-Discover#aws-l129)、[L171](PDLC-AWS-Define#aws-l171)、[L179](PDLC-AWS-Define#aws-l179)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L179](PDLC-AWS-Define#aws-l179)、[L181](PDLC-AWS-Define#aws-l181)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L258](PDLC-AWS-Design#aws-l258)

**下游读路校正。** [Who consumes it 原行](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/support-process-model.md#L51) 的相对链接多退一级。固定版目标在 `phases/7-launch/artifacts/`，此处按实际文件转到[L565 live support processes](PDLC-AWS-Launch#aws-l565)。Customer Support 将支持模型用于实际支持流程，并在 Operate 中继续改进。这是原文给出的使用方向，不能据链接认定必需依赖、已实际采用或取得授权。

<a name="aws-l194"></a>

### L194 · Artifact · affected-audiences list

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L194) Identify affected internal audiences → [affected-audiences list](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/affected-audiences-list.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The list of internal audiences whose work will be affected by the initiative — sales, support, finance, legal, operations, field teams — with the nature of the impact and the first-draft communication posture. It is the seed for the Plan-phase communication plan.

**依赖**　- Change impact assessment · - Stakeholder map · - Process models to-be for operational impact · - Prior launches into the same audience landscape

**原件完成判据**　Each audience entry includes name, function, and approximate size · Every audience has a nature-of-impact label (tool / process / comp / policy change) · Each audience carries a sentiment-risk rating (welcome / neutral / resist) · Each audience has a first-draft cadence (inform / consult / involve / partner) · Each audience names a specific liaison or sponsor, not a team placeholder

**谁据此判断**　- Project Manager (future you) — develops the stakeholder comms plan · - Business Analyst — sizes change-management effort for the business case · - Sales &amp; Marketing, Customer Support — plan internal enablement · - Product Sponsor — sees which audiences need air-cover

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L47)　Each audience names a specific liaison or sponsor, not a team placeholder.

**Accelerated MVP**　optional when the MVP&#x27;s audience is a defined design-partner cohort　·　两个导航副本均缺此项裁剪说明。

输入　[L123](PDLC-AWS-Discover#aws-l123)、[L179](PDLC-AWS-Define#aws-l179)、[L181](PDLC-AWS-Define#aws-l181)

下游　[L347](PDLC-AWS-Plan#aws-l347)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L179](PDLC-AWS-Define#aws-l179)、[L181](PDLC-AWS-Define#aws-l181)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)

<a name="aws-l195"></a>

### L195 · Artifact · charter draft

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L195) Charter development facilitation → [charter draft](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/charter-draft.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　The pre-approval working draft of the product charter — content substantially complete, stakeholders consulted, Sponsor walk-through staged. It becomes the signed product charter once it lands the Sponsor&#x27;s signature.

**依赖**　- Business case and strategic alignment statement · - MVP scope statement and product roadmap · - Stakeholder map · - Sponsor preferences on governance format

**原件完成判据**　Draft names the initiative, sponsor, owner, and core team · Scope statement includes explicit non-goals · Success metrics and business outcome are stated · Budget and schedule envelope are included · Pre-sign stakeholder consultation log identifies who was walked through the draft

**谁据此判断**　- Product Sponsor — reviews and signs (or sends back with edits) · - Product Owner — co-signs and confirms ownership · - Architect and Security &amp; Compliance — sanity-check scope and risk statements · - Project Manager (future you) — maintains the charter as the authoritative reference

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L51)　Scope statement includes explicit non-goals.

**Accelerated MVP**　optional when the product charter itself is optional　·　两个导航副本均缺此项裁剪说明。

输入　[L122](PDLC-AWS-Discover#aws-l122)、[L123](PDLC-AWS-Discover#aws-l123)、[L137](PDLC-AWS-Discover#aws-l137)、[L170](PDLC-AWS-Define#aws-l170)、[L172](PDLC-AWS-Define#aws-l172)

文中引用　[L168](PDLC-AWS-Define#aws-l168)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L168](PDLC-AWS-Define#aws-l168)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)

<a name="aws-l196"></a>

### L196 · Artifact · stakeholder workshop outcomes

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P29](PDLC-AWS-Practices#aws-p29)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L196) Define-phase stakeholder workshops → [stakeholder workshop outcomes](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/stakeholder-workshop-outcomes.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　The consolidated record from Define-phase stakeholder workshops — decisions made, disagreements parked, action items owned, and open questions captured. It is the evidence that requirements and charter were co-produced, not imposed.

**依赖**　- Workshop agendas and pre-reads · - Stakeholder map for attendance strategy · - In-flight artifacts being reviewed (requirements, charter draft, roadmap) · - Prior workshop outcomes to avoid re-litigation

**原件完成判据**　Workshop date, attendees, and absentees are recorded · Decisions are listed with owner and effective date · Unresolved disagreements are captured with parking-lot dispositions · Action items name an owner and due date · Artifact delta list specifies which charter, requirements, or plan changes follow

**谁据此判断**　- Business Analyst and Architect — apply artifact deltas to their docs · - Product Owner and Sponsor — confirm decisions align with intent · - Project Manager (future you) — drives action items to closure and feeds the cross-role requirements sign-off

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L68)　Decisions are listed with owner and effective date.

**Accelerated MVP**　optional when stakeholder alignment happens in working sessions with the squad　·　两个导航副本均缺此项裁剪说明。

输入　[L123](PDLC-AWS-Discover#aws-l123)

下游　[L199](PDLC-AWS-Define#aws-l199)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)

<a name="aws-l197"></a>

### L197 · Artifact · draft project schedule

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L197) Baseline schedule draft → [draft project schedule](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/draft-project-schedule.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-2-define)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　The first pass at a project schedule — phases, major milestones, critical path, and handoffs — based on current effort estimates and dependencies. It is the input to the Plan-phase baselined schedule, not yet the commitment.

**依赖**　- Effort estimates and capability gap report · - Dependency list · - Portfolio calendar and resource availability · - Sponsor&#x27;s target windows (launch events, regulatory deadlines)

**原件完成判据**　Schedule lists phases with expected durations · Major milestones have rough target dates · Critical path through the work is identified · Dependency-driven handoffs name owners · Schedule risks and their drivers are listed

**谁据此判断**　- Product Sponsor — tests &quot;is this achievable in the desired window?&quot; · - Architect — sees where technical sequencing will bottleneck · - Business Analyst — sequences requirements refinement around it · - Project Manager (future you) — baselines it into the iteration plan and the Plan-phase baselined schedule

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L56)　Critical path through the work is identified.

**Accelerated MVP**　slim — a next-two-iterations sequence is enough　·　两个导航副本均缺此项裁剪说明。

输入　[L182](PDLC-AWS-Define#aws-l182)、[L185](PDLC-AWS-Define#aws-l185)、[L191](PDLC-AWS-Define#aws-l191)

下游　[L321](PDLC-AWS-Plan#aws-l321)、[L334](PDLC-AWS-Plan#aws-l334)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L274](PDLC-AWS-Design#aws-l274)

<a name="aws-l198"></a>

### L198 · Artifact · draft GTM plan

本书的实践关联　[P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L198) GTM planning — initial → [draft GTM plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/draft-gtm-plan.md)　·　主责 [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-2-define)　·　Stakeholders 原卡未列

Role 卡对照　[sales-marketing A](PDLC-AWS-Role-SalesMarketing#aws-2-define)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The first pass at go-to-market strategy — positioning, target segments, channels, pricing posture, launch sequence, and sales-readiness plan. It is a draft so product-marketing decisions can shape (and be shaped by) Design, not arrive as a fait accompli before launch.

**依赖**　- Pricing benchmark report and competitive landscape report · - User personas and market analysis report · - MVP scope statement and product roadmap · - Corporate brand and demand-generation capacity

**原件完成判据**　Draft includes a positioning statement and primary messaging pillars · Target segments are named with sequencing (early adopters first) · Channel strategy specifies direct / partner / self-serve / hybrid · Pricing hypothesis and packaging approach are stated · Assumptions and items to validate before final GTM are listed

**谁据此判断**　- Product Owner — shapes MVP and packaging choices around GTM · - Product Sponsor — tests commercial viability of the chosen sequence · - Customer Support — previews launch volume and training needs · - Sales &amp; Marketing (future you) — evolves into launch marketing collateral and pricing &amp; packaging plan

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/README.md#L55)　Assumptions and items to validate before final GTM are listed.

**Accelerated MVP**　optional when the MVP is a private beta or internal release　·　两个导航副本均缺此项裁剪说明。

输入　[L125](PDLC-AWS-Discover#aws-l125)、[L129](PDLC-AWS-Discover#aws-l129)、[L130](PDLC-AWS-Discover#aws-l130)、[L131](PDLC-AWS-Discover#aws-l131)、[L170](PDLC-AWS-Define#aws-l170)、[L172](PDLC-AWS-Define#aws-l172)

被引　[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L174](PDLC-AWS-Define#aws-l174)、[L190](PDLC-AWS-Define#aws-l190)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)

**下游读路校正。** [Who consumes it 原行](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/draft-gtm-plan.md#L52) 的相对链接多退一级。固定版目标在 `phases/7-launch/artifacts/`，此处按实际文件转到[L556 marketing collateral](PDLC-AWS-Launch#aws-l556)、[L558 pricing &amp; packaging plan](PDLC-AWS-Launch#aws-l558)。Sales & Marketing 从市场进入草案发展出营销材料。Sales & Marketing 从市场进入草案发展出定价与套餐方案。这是原文给出的使用方向，不能据链接认定必需依赖、已实际采用或取得授权。
