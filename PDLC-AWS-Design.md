# Design（设计）· 哪一种组合能承担约定结果？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md)　·　[回到本书的判断](PDLC-03-Phases#pdlc-s053)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

把设计选择、假设与可反驳条件交给实现和测试。可接受的设计包、可用于开工的输入及可实际调用的资源有不同来源。

**近邻反证**　设计已签认而供方只准试读，需真实写入的工作未具备条件。

**可对读的原项**　[L249 technical options assessment](PDLC-AWS-Design#aws-l249) → [L250 architecture document](PDLC-AWS-Design#aws-l250) → [L254 API specification](PDLC-AWS-Design#aws-l254) → [L265 approved design package](PDLC-AWS-Design#aws-l265) → [L266 build-ready package](PDLC-AWS-Design#aws-l266) → [L272 design-aligned test designs](PDLC-AWS-Design#aws-l272)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　UI/UX 描述实际旅程和界面，Architect 确认数据、接口、集成和质量约束，Security & Compliance 和 QA 各用自己的条件质疑，PM 组织真实决定，Sponsor 对架构治理和投入变动承担对应取舍。原型、可供工程用的设计包、架构执行层批准、范围预算仍成立是不同工作。源阶段描述说工程可按设计构建，下一阶段仍是 Plan，不能从设计判断推出资源、访问、依赖和进入施工的许可。如果界面能显示送审第二稿、接口按文档号却始终返回最新版，两端各自正确也必须改联合方案。

**原阶段意图**　Design turns approved requirements into a build-ready package — UX, solution architecture, data model, API contracts, threat model, and a vendor decision if applicable. It&#x27;s the last cheap phase to change direction. Discovering at Plan or Build that the design can&#x27;t scale, can&#x27;t meet NFRs, or can&#x27;t be audited is an expensive mistake. · Design is carried jointly by the Architect (solution architecture, ADRs, data model, APIs, integration map, feasibility), UI/UX Designer (journey map, IA, specs, visual design, prototype, usability findings, accessibility review), and Security &amp; Compliance (threat modeling, secure patterns, vendor security review). The Business Analyst validates design against requirements and maintains traceability. The Product Sponsor ratifies architecture, build-vs-buy, risk appetite, budget, and any vendor partnership. QA/Tester updates test designs against the approved design. Project Manager coordinates design reviews, vendor selection, and the decision log. · Design ends with an approved design package and architecture executive approval. Engineering must be signed off to build.

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-3-design) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-3-design) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-3-design) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design) · [Architect](PDLC-AWS-Role-Architect#aws-3-design) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-3-design) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-3-design) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-3-design) · [Developer](PDLC-AWS-Role-Developer#aws-3-design) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-3-design) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-3-design) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-3-design) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-3-design) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-3-design)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§230](PDLC-07-Operations#pdlc-s230)　比较自建与依赖供方时核对保证、替换成本和未尽义务。选中供方不等于供方已履行。 [L242 build-vs-buy decision](PDLC-AWS-Design#aws-l242)、[L247 vendor partnership agreement](PDLC-AWS-Design#aws-l247)、[L269 vendor evaluation scorecard](PDLC-AWS-Design#aws-l269)、[L273 vendor risk assessment](PDLC-AWS-Design#aws-l273)、[L275 vendor selection process outputs](PDLC-AWS-Design#aws-l275)

- [§012](PDLC-01-Product#pdlc-s012)　比较投入时沿同一人群、时段与假设追到实际值。预算获准、收益预测和事后归因分别举证。 [L243 validated business-value alignment](PDLC-AWS-Design#aws-l243)、[L271 updated ROI model](PDLC-AWS-Design#aws-l271)

- [§139](PDLC-05-Decisions#pdlc-s139)　追到决定人、对象、所附条件与生效范围。共同参与和报告主责不能自动授予每位参加者批准权。 [L244 architecture executive approval](PDLC-AWS-Design#aws-l244)、[L245 confirmed scope/budget or change request](PDLC-AWS-Design#aws-l245)、[L246 ratified risk decisions](PDLC-AWS-Design#aws-l246)、[L265 approved design package](PDLC-AWS-Design#aws-l265)

- [§053](PDLC-03-Phases#pdlc-s053)　资源承诺、环境可达、人员能独立承担和首次联合工作分别成立。查特定候选的开工条件。 [L248 steering checkpoint](PDLC-AWS-Design#aws-l248)、[L274 design-phase plan](PDLC-AWS-Design#aws-l274)

- [§158](PDLC-06-Architecture-and-Data#pdlc-s158)　设计假设要回到运行组合。接口相同仍可能语义变更，局部可行性不能推出受支持路径成立。 [L249 technical options assessment](PDLC-AWS-Design#aws-l249)、[L250 architecture document](PDLC-AWS-Design#aws-l250)、[L252 integration map](PDLC-AWS-Design#aws-l252)、[L253 data model](PDLC-AWS-Design#aws-l253)、[L254 API specification](PDLC-AWS-Design#aws-l254)

- [§135](PDLC-05-Decisions#pdlc-s135)　把决定理由、适用条款与实际落实分开。局部替代不抹除其余依据，也不重写历史。 [L251 decision log](PDLC-AWS-Design#aws-l251)、[L276 decision log from design reviews](PDLC-AWS-Design#aws-l276)

- [§185](PDLC-06-Protection#pdlc-s185)　**资料使用。** 从资料流向确定义务、例外决定者及有效期。审查结论只随受审用途走，数据变更要查新增暴露。 **控制核验。** 将保护条件映射到实际覆盖的对象与配置。发现问题、处置、复验和剩余风险的接受分别有据。 [L255 threat model](PDLC-AWS-Design#aws-l255)、[L256 approved security patterns](PDLC-AWS-Design#aws-l256)、[L257 security/compliance approval](PDLC-AWS-Design#aws-l257)

- [§198](PDLC-06-Web#pdlc-s198)　从真实任务看路径能否走完。原型或外观评议只支持所观察的状况，须再核受支持入口的实际反馈。 [L258 journey map / service blueprint](PDLC-AWS-Design#aws-l258)、[L259 IA spec](PDLC-AWS-Design#aws-l259)、[L260 design specification](PDLC-AWS-Design#aws-l260)、[L261 visual design mockups](PDLC-AWS-Design#aws-l261)、[L262 interactive prototype](PDLC-AWS-Design#aws-l262)、[L263 usability findings](PDLC-AWS-Design#aws-l263)

- [§195](PDLC-06-Protection#pdlc-s195)　按承诺人群与完整任务查可访问性。早期设计意见、自动检查和真实辅助技术下的可用性不互代。 [L264 accessibility design report](PDLC-AWS-Design#aws-l264)

- [§160](PDLC-06-Architecture-and-Data#pdlc-s160)　追到具体组合、用户可取得的增量及旧能力。合并代码或解除单项障碍不能代替组合核验。 [L266 build-ready package](PDLC-AWS-Design#aws-l266)

- [§149](PDLC-06-Requirements#pdlc-s149)　核要求如何分配给业务方、系统与软件。可追到条文仍须查其有效版本、外部保证与相容性。 [L267 design-requirements validation](PDLC-AWS-Design#aws-l267)、[L268 updated traceability matrix](PDLC-AWS-Design#aws-l268)、[L270 business-rules catalog](PDLC-AWS-Design#aws-l270)

- [§172](PDLC-06-Quality-and-Reliability#pdlc-s172)　按适用判据核对候选、条件和反例。招募完成、脚本具备或测试报告获接收都不能单独证明产品通过。 [L272 design-aligned test designs](PDLC-AWS-Design#aws-l272)

## Outcome · 需要成立的结果（11）

<a name="aws-l242"></a>

### L242 · Outcome · build-vs-buy decision

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09) · [P13](PDLC-AWS-Practices#aws-p13)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L242) Approve build-vs-buy &amp; vendor decisions → [build-vs-buy decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/build-vs-buy-decision.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-3-design)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　[专业判断 §230](PDLC-07-Operations#pdlc-s230)

**用途与限制**　在内部构建、外采、合作或复用之间有依据作出选择；供应关系是否真实成立另证。

**对象**　The decision to build a capability in-house, buy it from a vendor, partner for it, or use an existing enterprise capability — with the rationale recorded.

**进入条件**　- Vendor evaluation scorecard complete · - Vendor security &amp; compliance assessment complete · - Refined ROI model includes both build and buy scenarios

**原件完成判据**　A build / buy / partner / reuse decision is recorded for every material capability. · Rationale cites TCO, strategic control, and speed-to-market. · Any &quot;buy&quot; choice names the lock-in and exit considerations. · Sponsor ratification is recorded alongside the decision.

**出口信号**　Vendor contracting or internal build can begin without further debate about direction.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L74)　A build / buy / partner / reuse decision is recorded for every material capability.

**Accelerated MVP**　required — the decision is real even when the write-up is slim　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

被引　[L178](PDLC-AWS-Define#aws-l178)、[L249](PDLC-AWS-Design#aws-l249)、[L269](PDLC-AWS-Design#aws-l269)

<a name="aws-l244"></a>

### L244 · Outcome · architecture executive approval

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L244) Architecture strategic review → [architecture executive approval](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/architecture-executive-approval.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-3-design)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　架构经过相应治理取舍，能服务战略、成本和组织生态；技术判断与投资权仍应分开。

**对象**　The Sponsor, together with the Architect, has executively approved the solution architecture as fit for strategy, cost, and enterprise ecosystem.

**进入条件**　- Solution architecture drafted · - Integration map and data model in place · - Threat model addressed

**原件完成判据**　Architecture document and ADRs are approved and version-locked. · Cost-at-scale model is attached. · Alignment with enterprise architecture standards is explicitly confirmed. · Any waivers carry an expiration date.

**出口信号**　Engineering can build against the approved architecture without fearing executive reversal.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L73)　Architecture document and ADRs are approved and version-locked.

**Accelerated MVP**　optional when there is no executive review layer　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

<a name="aws-l245"></a>

### L245 · Outcome · confirmed scope/budget or change request

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L245) Budget &amp; scope reality check → [confirmed scope/budget or change request](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/confirmed-scope-budget-or-change-request.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　Stakeholders Product Owner, Project Manager

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-3-design)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-3-design)、[project-manager R](PDLC-AWS-Role-ProjectManager#aws-3-design)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　设计揭示新增复杂性后确认原投入与范围仍成立，或提出受控变更；提案不自动生效。

**对象**　After the reality of design surfaces cost and complexity, the Sponsor confirms the original scope and budget, or triggers a formal change request.

**进入条件**　- Architecture and design-era cost model available · - Estimation refresh completed · - Business case re-run with design-era numbers

**原件完成判据**　The document states clearly whether scope/budget are confirmed or changed. · If changed, a new scope, new budget, and decision rationale are attached. · A communication plan for affected stakeholders is included. · Sponsor sign-off is recorded on the outcome.

**出口信号**　Plan begins with a realistic baseline — not an aspirational one.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L75)　The document states clearly whether scope/budget are confirmed or changed.

**Accelerated MVP**　slim — PO-confirmed scope is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

被引　[L243](PDLC-AWS-Design#aws-l243)

<a name="aws-l246"></a>

### L246 · Outcome · ratified risk decisions

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L246) Risk appetite ratification → [ratified risk decisions](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/ratified-risk-decisions.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　Stakeholders Security &amp; Compliance

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-3-design)、[security-compliance R](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　明确接受、缓解、转移或回避何种风险，分别留下专业意见和承担决定。

**对象**　The Sponsor, with Security &amp; Compliance input, has ratified the risk posture for the initiative: which risks to accept, mitigate, transfer, or avoid.

**进入条件**　- Risk register exists · - Security &amp; Compliance has surfaced their risk concerns

**原件完成判据**　Every risk has a classification and chosen response (accept / mitigate / transfer / avoid). · Mitigations have named owners and deadlines where relevant. · Residual risk is explicitly accepted at the executive level. · Sponsor ratification is recorded on the outcome.

**出口信号**　Teams execute knowing which risks are watched, mitigated, or accepted.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L78)　Every risk has a classification and chosen response (accept / mitigate / transfer / avoid).

**Accelerated MVP**　required — accepting a risk is a decision to record　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

<a name="aws-l247"></a>

### L247 · Outcome · vendor partnership agreement

本书的实践关联　[P13](PDLC-AWS-Practices#aws-p13)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L247) Vendor / partner executive alignment → [vendor partnership agreement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/vendor-partnership-agreement.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　[专业判断 §230](PDLC-07-Operations#pdlc-s230)

**用途与限制**　外部供应关系已通过有效承诺建立，商业、法律和实际接续条件可确认，不只是选定供应者。

**对象**　A signed or committed agreement with the vendor/partner chosen in the build-vs-buy decision — the commercial, legal, and operational relationship is real.

**进入条件**　- Build-vs-buy decision made · - Vendor risk assessment complete · - Legal review complete

**原件完成判据**　Commercial terms (price, SLA, exit, data) are captured. · Vendor&#x27;s security and compliance commitments are documented. · Integration and support touchpoints are named on both sides. · The agreement is signed or formally committed, not verbal.

**出口信号**　The team can engage the vendor as a working partner, not just a sales prospect.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L81)　The agreement is signed or formally committed, not verbal.

**Accelerated MVP**　optional when there is no vendor in scope　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

被引　[L273](PDLC-AWS-Design#aws-l273)、[L275](PDLC-AWS-Design#aws-l275)

<a name="aws-l248"></a>

### L248 · Outcome · steering checkpoint

本书的实践关联　[P26](PDLC-AWS-Practices#aws-p26) · [P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L248) Steering committee review → [steering checkpoint](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/steering-checkpoint.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**用途与限制**　有权协调方已审真实进展、跨项目约束及支持条件；会议时间不证明已解除阻碍。

**对象**　A scheduled steering committee review where cross-functional executives check progress, surface cross-portfolio issues, and confirm continued support.

**进入条件**　- Design-phase status and risks summarized · - Cross-portfolio dependencies identified

**原件完成判据**　Portfolio view shows status against plan. · Decisions made or escalated at the steering level are recorded. · Next-review date is scheduled. · Continuation (or redirection) of the initiative is stated explicitly.

**出口信号**　The initiative has explicit steering continuation (or redirection).

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L80)　Continuation (or redirection) of the initiative is stated explicitly.

**Accelerated MVP**　optional when there is no steering committee　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

<a name="aws-l251"></a>

### L251 · Outcome · decision log

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L251) Architecture decision records → [decision log](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/decision-log.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-3-design)　·　Stakeholders 

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-3-design)　·　[专业判断 §135](PDLC-05-Decisions#pdlc-s135)

**用途与限制**　关键架构决定的理由、约束与替换条件可复原；一条历史记录不必仍为现行依据。

**对象**　Architecture Decision Records — the narrative of why the architecture looks the way it does.

**进入条件**　- Architect has begun documenting solution architecture

**原件完成判据**　Every significant architecture decision has its own ADR entry. · Each ADR captures context, decision, and consequences. · Superseded ADRs are retained (not deleted) and marked as superseded. · The log is discoverable from the architecture document.

**出口信号**　Every meaningful design choice is traceable to an ADR.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L77)　Every significant architecture decision has its own ADR entry.

**Accelerated MVP**　required — future-you needs to know why the MVP looks the way it does　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

被引　[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)

<a name="aws-l256"></a>

### L256 · Outcome · approved security patterns

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L256) Secure design pattern selection → [approved security patterns](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/approved-security-patterns.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-3-design)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**用途与限制**　安全与架构确认适用的保护方式和具体边界；有模式名称不意味着实际控制已经落实。

**对象**　Security &amp; Compliance and Architecture have agreed which of the enterprise&#x27;s paved-road security patterns apply to this product (auth, secrets, encryption, network, logging).

**进入条件**　- Threat model drafted · - Data classification confirmed · - Applicable regulations identified

**原件完成判据**　Selected patterns are named and linked to the enterprise catalog. · Every deviation or custom pattern has a written justification. · Expected controls and the evidence shape are listed per pattern. · Security &amp; Compliance and Architecture have both signed off.

**出口信号**　Developers and SREs know which templates and libraries to use and what the pipeline will enforce.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L72)　Every deviation or custom pattern has a written justification.

**Accelerated MVP**　slim — &quot;we&#x27;re using the platform&#x27;s defaults&quot; is a valid approved pattern　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

被引　[L187](PDLC-AWS-Define#aws-l187)、[L255](PDLC-AWS-Design#aws-l255)

<a name="aws-l257"></a>

### L257 · Outcome · security/compliance approval

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L257) Security &amp; compliance review → [security/compliance approval](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/security-compliance-approval.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　Stakeholders Architect, Site Reliability Engineer

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-3-design)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-3-design)、[site-reliability-engineer R](PDLC-AWS-Role-SiteReliabilityEngineer#aws-3-design)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**用途与限制**　在明确适用规范与范围内对设计保护做专业批准；不能提前证明生产环境实际履行。

**对象**　Security &amp; Compliance approves the design, threat model, and pattern choices as sufficient to meet the applicable regulations and the organization&#x27;s security bar.

**进入条件**　- Threat model complete · - Security patterns selected · - Regulatory scope and data classification confirmed

**原件完成判据**　The approval states explicitly what was reviewed. · Conditions and required mitigations before launch are listed. · Audit-evidence plan is linked. · Security &amp; Compliance sign-off is recorded on the outcome.

**出口信号**　Engineering can proceed knowing the design passes security review.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L79)　Conditions and required mitigations before launch are listed.

**Accelerated MVP**　required when the applicable-regulations list is non-empty; otherwise slim　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

被引　[L255](PDLC-AWS-Design#aws-l255)

<a name="aws-l265"></a>

### L265 · Outcome · approved design package

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07) · [P18](PDLC-AWS-Practices#aws-p18)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L265) Design review &amp; sign-off → [approved design package](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/approved-design-package.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders Product Owner

Role 卡对照　[product-owner R](PDLC-AWS-Role-ProductOwner#aws-3-design)、[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §139](PDLC-05-Decisions#pdlc-s139)

**用途与限制**　体验方案足以交给工程并经有权人认定；保留未决项与责任，不等于实现已合格。

**对象**　The UX design — journey, IA, specs, visual design, prototype, accessibility — has been reviewed and approved by Design leadership and the Product Owner as ready for engineering.

**进入条件**　- Design specs, visual design, prototype complete · - Usability findings integrated · - Accessibility design review done

**原件完成判据**　All UX artifacts are at review-ready quality, not draft. · Accessibility conformance notes are attached. · Every open issue has a named owner and resolution plan. · Design leadership and the Product Owner have signed off in writing.

**出口信号**　Engineering can reference the design package as the definition of the UI/UX surface.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L71)　Design leadership and the Product Owner have signed off in writing.

**Accelerated MVP**　slim — PO plus designer thumbs-up is enough　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

被引　[L266](PDLC-AWS-Design#aws-l266)

<a name="aws-l276"></a>

### L276 · Outcome · decision log from design reviews

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L276) Design review scheduling &amp; minutes → [decision log from design reviews](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/decision-log-from-design-reviews.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-3-design)　·　Stakeholders 

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-3-design)　·　[专业判断 §135](PDLC-05-Decisions#pdlc-s135)

**用途与限制**　设计中多专业决定的实际取舍、权源、备选和触发条件可回查；不是有会便有决定。

**对象**　A dated record of decisions made during design reviews: what was decided, who decided, what alternatives were considered, and what triggered the decision.

**进入条件**　- Design review cadence established · - Minutes template in use

**原件完成判据**　Each entry has a unique ID, date, owner, and context recorded. · Options considered and why the chosen option won are documented. · Affected artifacts and follow-up actions are linked. · The log is kept as a single canonical source, not scattered across minutes.

**出口信号**　New team members and future phases can trust the log as the canonical &#x27;why&#x27; for the design.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L76)　Log is kept as a single canonical source, not scattered across minutes.

**Accelerated MVP**　slim — ADR updates cover this　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L243](PDLC-AWS-Design#aws-l243)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L269](PDLC-AWS-Design#aws-l269)、[L270](PDLC-AWS-Design#aws-l270)、[L271](PDLC-AWS-Design#aws-l271)、[L272](PDLC-AWS-Design#aws-l272)、[L273](PDLC-AWS-Design#aws-l273)、[L274](PDLC-AWS-Design#aws-l274)、[L275](PDLC-AWS-Design#aws-l275)

## Artifact · 可供检验的成果（24）

<a name="aws-l243"></a>

### L243 · Artifact · validated business-value alignment

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02) · [P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L243) Design-to-business-case alignment review → [validated business-value alignment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/validated-business-value-alignment.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　Stakeholders Product Owner, Business Analyst

Role 卡对照　[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)、[product-owner R](PDLC-AWS-Role-ProductOwner#aws-3-design)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-3-design)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　A Design-phase review that confirms the emerging UX, architecture, scope, and cost are still consistent with the approved business case — or surfaces the delta before Build commitment. It is the checkpoint that prevents the build team from faithfully delivering a product whose economics no longer work.

**依赖**　- Approved business case · - Updated ROI model and updated traceability matrix · - Confirmed scope/budget or change request · - Architect&#x27;s emerging cost view from technical options assessment

**原件完成判据**　Current scope is compared explicitly to the approved MVP / charter. · Updated ROI model is compared to the original with delta drivers called out. · Target KPIs and success thresholds are confirmed or revised. · Risks materialized or retired since Define are listed. · A decision (continue / resize / re-baseline / kill) is recorded.

**谁据此判断**　- Product Sponsor peers and portfolio leadership — for reallocation decisions · - Product Owner and Business Analyst — adjust scope and benefits plan · - Project Manager — updates baseline commitments for Plan

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L66)　A decision (continue / resize / re-baseline / kill) is recorded.

**Accelerated MVP**　optional when the squad confirms alignment in a working session　·　两个导航副本均缺此项裁剪说明。

输入　[L167](PDLC-AWS-Define#aws-l167)、[L245](PDLC-AWS-Design#aws-l245)、[L249](PDLC-AWS-Design#aws-l249)、[L268](PDLC-AWS-Design#aws-l268)、[L271](PDLC-AWS-Design#aws-l271)

文中引用　[L128](PDLC-AWS-Discover#aws-l128)、[L271](PDLC-AWS-Design#aws-l271)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L271](PDLC-AWS-Design#aws-l271)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l249"></a>

### L249 · Artifact · technical options assessment

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L249) Research technical options → [technical options assessment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/technical-options-assessment.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-3-design)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　A structured evaluation of the viable technical approaches for the solution — stacks, patterns, deployment models, build-vs-buy options — scored against NFRs, cost, time-to-value, and strategic fit. It is the decision artifact that precedes the architecture document.

**依赖**　- Solution recommendation and NFR document · - Technical feasibility findings · - Platform and security pattern libraries · - Vendor pricing and reference customer input for buy candidates

**原件完成判据**　At least three credible options are evaluated, not just preferred vs. straw-man. · Evaluation criteria and weights are set before scoring. · Each score cites the evidence behind it. · Spike or POC results are recorded for the riskiest option(s). · Recommendation states its conditions and attached risks.

**谁据此判断**　- Product Sponsor — ratifies via build-vs-buy decision · - Architect (future you) — carries the chosen approach into architecture document and decision log · - Business Analyst — updates vendor evaluation scorecard for buy options · - Security &amp; Compliance — pressure-tests against security control requirements

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L61)　At least three credible options are evaluated, not just preferred vs. straw-man.

**Accelerated MVP**　slim — an ADR comparing the shortlist suffices　·　两个导航副本均缺此项裁剪说明。

输入　[L178](PDLC-AWS-Define#aws-l178)、[L183](PDLC-AWS-Define#aws-l183)、[L184](PDLC-AWS-Define#aws-l184)

下游　[L187](PDLC-AWS-Define#aws-l187)、[L242](PDLC-AWS-Design#aws-l242)、[L250](PDLC-AWS-Design#aws-l250)、[L251](PDLC-AWS-Design#aws-l251)、[L269](PDLC-AWS-Design#aws-l269)

被引　[L178](PDLC-AWS-Define#aws-l178)、[L183](PDLC-AWS-Define#aws-l183)、[L242](PDLC-AWS-Design#aws-l242)、[L243](PDLC-AWS-Design#aws-l243)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L250](PDLC-AWS-Design#aws-l250)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L269](PDLC-AWS-Design#aws-l269)、[L275](PDLC-AWS-Design#aws-l275)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l250"></a>

### L250 · Artifact · architecture document

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L250) Document solution architecture → [architecture document](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/architecture-document.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-3-design)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The authoritative description of the solution architecture — components, responsibilities, interactions, data flows, deployment topology, and the NFRs each decision honors. It is the diagram-and-narrative pack an engineer can build from.

**依赖**　- Technical options assessment and integration map · - NFR document and security control requirements · - Data model and API specification · - Platform standards and reference architectures

**原件完成判据**　Context, container, and component views are all present with responsibilities named. · Each NFR has a named location where the design delivers it. · Deployment topology and environment strategy are documented. · Cross-cutting concerns (auth, observability, config, error handling) are addressed explicitly. · Every material decision links out to a decision-log / ADR entry with alternatives and trade-offs.

**谁据此判断**　- Developer — builds from it and references it at code review · - Security &amp; Compliance — drives threat model from it · - SRE — derives capacity, observability, and deployment plans · - Architect (future you) — maintains it through Build via updated ADRs and conformance findings

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L49)　Every material decision links out to a decision-log / ADR entry with alternatives and trade-offs.

**Accelerated MVP**　slim — a one-page overview plus ADRs is enough　·　两个导航副本均缺此项裁剪说明。

输入　[L184](PDLC-AWS-Define#aws-l184)、[L187](PDLC-AWS-Define#aws-l187)、[L249](PDLC-AWS-Design#aws-l249)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)

下游　[L255](PDLC-AWS-Design#aws-l255)、[L421](PDLC-AWS-Build#aws-l421)

文中引用　[L251](PDLC-AWS-Design#aws-l251)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L249](PDLC-AWS-Design#aws-l249)、[L251](PDLC-AWS-Design#aws-l251)、[L255](PDLC-AWS-Design#aws-l255)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L271](PDLC-AWS-Design#aws-l271)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l252"></a>

### L252 · Artifact · integration map

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L252) Integration / system context map → [integration map](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/integration-map.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-3-design)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The detailed view of integrations in and out of the product — protocols, data, directionality, ownership, SLAs, and failure modes. It is the Design-era evolution of the system-to-process map with enough specificity to build against.

**依赖**　- System-to-process map and dependency list · - Data inventory &amp; classification · - Counter-parties&#x27; API contracts and SLA commitments · - Platform / API gateway standards

**原件完成判据**　Every integration lists endpoint, protocol, payload, and directionality. · Each edge names an owning team and escalation contact on both sides. · SLA (contractual, not marketed) is recorded per integration. · Auth, rate-limit, and idempotency posture are stated per edge. · Failure modes and fallback / degradation strategy are documented per integration.

**谁据此判断**　- Developer — builds to it and handles the failure modes · - SRE — factors SLAs into overall service SLO math · - Security &amp; Compliance — uses it for threat model trust boundaries · - QA/Tester — designs integration and resilience tests from it

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L58)　Failure modes and fallback / degradation strategy are documented per integration.

**Accelerated MVP**　slim — a sketch of the systems the MVP talks to is enough　·　两个导航副本均缺此项裁剪说明。

输入　[L176](PDLC-AWS-Define#aws-l176)、[L180](PDLC-AWS-Define#aws-l180)、[L185](PDLC-AWS-Define#aws-l185)

下游　[L255](PDLC-AWS-Design#aws-l255)

文中引用　[L180](PDLC-AWS-Define#aws-l180)

被引　[L180](PDLC-AWS-Define#aws-l180)、[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L250](PDLC-AWS-Design#aws-l250)、[L251](PDLC-AWS-Design#aws-l251)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l253"></a>

### L253 · Artifact · data model

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L253) Data model / schema design → [data model](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/data-model.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-3-design)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The logical and physical data model — entities, attributes, relationships, keys, cardinality, constraints, retention, and the choice of store(s). It is the structural contract behind the product&#x27;s behavior, and the thing that is most expensive to change after Build.

**依赖**　- Data inventory &amp; classification and privacy impact assessment · - Requirements document and process models · - NFR document — especially scale, latency, residency · - Existing enterprise data standards and master-data decisions

**原件完成判据**　Every entity has keys, cardinality, and constraints defined. · PII/PHI classification markers are set at the attribute level. · Each entity has a named system-of-record and ownership. · Retention, archival, and purge policy is documented per entity. · Schema-evolution approach (migrations, versioning) is described.

**谁据此判断**　- Developer — implements schemas, migrations, and access patterns · - Security &amp; Compliance — validates classification-aware storage and access · - Architect (future you) — updates through Build in ADRs · - SRE — sizes storage, backup, and DR from it

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L52)　Every entity has keys, cardinality, and constraints defined.

**Accelerated MVP**　slim — the schemas the MVP actually creates and reads; formalize as scale grows　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L176](PDLC-AWS-Define#aws-l176)、[L179](PDLC-AWS-Define#aws-l179)、[L184](PDLC-AWS-Define#aws-l184)、[L189](PDLC-AWS-Define#aws-l189)

被引　[L176](PDLC-AWS-Define#aws-l176)、[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L250](PDLC-AWS-Design#aws-l250)、[L251](PDLC-AWS-Design#aws-l251)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L272](PDLC-AWS-Design#aws-l272)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l254"></a>

### L254 · Artifact · API specification

本书的实践关联　[P10](PDLC-AWS-Practices#aws-p10)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L254) API / interface contract design → [API specification](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/api-specification.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-3-design)　·　Stakeholders Developer

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-3-design)、[developer R](PDLC-AWS-Role-Developer#aws-3-design)　·　[专业判断 §158](PDLC-06-Architecture-and-Data#pdlc-s158)

**对象**　The formal contract for every API the product exposes — endpoints, operations, request/response shapes, error model, auth, versioning, and non-functional commitments. Typically an OpenAPI or AsyncAPI spec plus the narrative that humans read.

**依赖**　- Data model and integration map · - NFR document and security control requirements · - Platform API standards and reference specs · - Prospective consumer requirements (internal and partner)

**原件完成判据**　Spec is captured in a machine-readable source (OpenAPI / AsyncAPI), not narrative only. · Every operation has request, response, and error-envelope schemas defined. · Auth, tenancy, rate-limit, idempotency, and pagination rules are explicit. · Versioning and deprecation policy is stated, not deferred. · Every operation has at least one happy-path and one unhappy-path example that round-trips through the schema.

**谁据此判断**　- Developer — codes to it and mocks it for client work · - QA/Tester — generates contract and integration tests · - Security &amp; Compliance — assesses via threat model · - Technical Writer (later phases) — derives generated API docs from it

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L48)　Spec is captured in a machine-readable source (OpenAPI / AsyncAPI), not narrative only.

**Accelerated MVP**　slim — OpenAPI or equivalent for the MVP&#x27;s endpoints; full registry later　·　两个导航副本均缺此项裁剪说明。

输入　[L184](PDLC-AWS-Define#aws-l184)、[L187](PDLC-AWS-Define#aws-l187)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)

下游　[L255](PDLC-AWS-Design#aws-l255)、[L409](PDLC-AWS-Build#aws-l409)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L250](PDLC-AWS-Design#aws-l250)、[L251](PDLC-AWS-Design#aws-l251)、[L255](PDLC-AWS-Design#aws-l255)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L272](PDLC-AWS-Design#aws-l272)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l255"></a>

### L255 · Artifact · threat model

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L255) Threat modeling → [threat model](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/threat-model.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-3-design)、[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　A structured analysis of how the architecture could be attacked — assets, trust boundaries, entry points, threats (typically via STRIDE or similar), mitigations, and residual risk. It is how abstract security controls become concrete, in-context design decisions.

**依赖**　- Architecture document, data model, integration map, API specification · - Security control requirements and privacy impact assessment · - Org threat intelligence and prior incident patterns · - Secure design pattern library

**原件完成判据**　Assets and their protection goals are listed explicitly. · Data flow diagram shows trust boundaries. · Threats are enumerated by category with likelihood and impact scores. · Every threat has a mitigation or an explicit acceptance decision. · Residual risks each have a named owner.

**谁据此判断**　- Architect — updates design to resolve mitigations · - Developer — implements mitigations and attests to them · - Security &amp; Compliance (future you) — drives approved security patterns and security/compliance approval · - QA/Tester — designs security tests for the threats identified

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L62)　Every threat has a mitigation or an explicit acceptance decision.

**Accelerated MVP**　required when the MVP is external-facing or handles sensitive data; otherwise reduce to platform defaults　·　两个导航副本均缺此项裁剪说明。

输入　[L187](PDLC-AWS-Define#aws-l187)、[L189](PDLC-AWS-Define#aws-l189)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)

下游　[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)

被引　[L187](PDLC-AWS-Define#aws-l187)、[L189](PDLC-AWS-Define#aws-l189)、[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L250](PDLC-AWS-Design#aws-l250)、[L251](PDLC-AWS-Design#aws-l251)、[L252](PDLC-AWS-Design#aws-l252)、[L254](PDLC-AWS-Design#aws-l254)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L267](PDLC-AWS-Design#aws-l267)、[L273](PDLC-AWS-Design#aws-l273)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l258"></a>

### L258 · Artifact · journey map / service blueprint

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L258) Customer journey mapping → [journey map / service blueprint](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/journey-map-service-blueprint.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §198](PDLC-06-Web#pdlc-s198)

**对象**　Two paired artifacts: the user journey map (the experience from the user&#x27;s point of view, including pre- and post-product touchpoints) and the service blueprint (the front-stage, back-stage, and support processes that make the journey work). Together they show what the user experiences and what the org must do to deliver it.

**依赖**　- User personas and validated problem statement · - Process models and support process model · - Analytics and support data if an adjacent product exists · - Usability research from Discover

**原件完成判据**　Primary persona and scenario are named up front. · Every journey stage shows user goals and emotions. · Touchpoints are mapped across channels at each stage. · Front-stage and back-stage actions are both represented. · A success metric is named for each stage.

**谁据此判断**　- Product Owner — uses it to sequence MVP and identify gaps · - Business Analyst — validates that requirements cover every stage · - Customer Support — aligns the support blueprint with design intent · - UI/UX Designer (future you) — decomposes it into IA spec and design specification

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L60)　Front-stage and back-stage actions are both represented.

**Accelerated MVP**　optional when the MVP journey is a single happy path　·　两个导航副本均缺此项裁剪说明。

输入　[L126](PDLC-AWS-Discover#aws-l126)、[L129](PDLC-AWS-Discover#aws-l129)、[L179](PDLC-AWS-Define#aws-l179)、[L193](PDLC-AWS-Define#aws-l193)

下游　[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L259](PDLC-AWS-Design#aws-l259)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L265](PDLC-AWS-Design#aws-l265)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l259"></a>

### L259 · Artifact · IA spec

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L259) Information architecture → [IA spec](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/ia-spec.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §198](PDLC-06-Web#pdlc-s198)

**对象**　The information architecture of the product — navigation model, content hierarchy, taxonomy, labels, and search behavior. It is the skeleton on top of which visual design, content, and code all hang.

**依赖**　- Journey map / service blueprint · - Card sorts and tree tests with target users · - User personas for mental models · - Existing product IA if applicable and brand terminology standards

**原件完成判据**　Top-level navigation model is chosen with explicit rationale. · Taxonomy uses a controlled vocabulary with rationale per label. · Sitemap / screen hierarchy is complete for the MVP scope. · Search model (scope, facets, ranking) is specified. · URL / route structure is defined and accessibility landmarks / skip-links are covered.

**谁据此判断**　- UI/UX Designer (future you) — builds design specification and visual design mockups on it · - Technical Writer — aligns docs IA to product IA · - Developer — implements routing and navigation · - Customer Support — aligns knowledge-base taxonomy to product IA

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L57)　Sitemap / screen hierarchy is complete for the MVP scope.

**Accelerated MVP**　optional when the MVP has minimal navigation surface　·　两个导航副本均缺此项裁剪说明。

输入　[L129](PDLC-AWS-Discover#aws-l129)、[L258](PDLC-AWS-Design#aws-l258)

下游　[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L258](PDLC-AWS-Design#aws-l258)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L265](PDLC-AWS-Design#aws-l265)、[L266](PDLC-AWS-Design#aws-l266)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l260"></a>

### L260 · Artifact · design specification

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07) · [P08](PDLC-AWS-Practices#aws-p08)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L260) Create design specifications → [design specification](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/design-specification.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §198](PDLC-06-Web#pdlc-s198)

**对象**　The detailed, screen-by-screen (or flow-by-flow) specification of UX behavior — component usage, states, validation, empty/error/loading behavior, microcopy, motion, and accessibility requirements. It is the engineering-grade UX contract.

**依赖**　- IA spec and visual design mockups · - Requirements document and testable acceptance criteria · - Design system / component library · - Accessibility standards (WCAG level committed to)

**原件完成判据**　Component inventory references the design-system source for each item. · Every flow documents default, hover/focus, disabled, loading, empty, error, and success states. · Validation rules and every microcopy string are specified (no &quot;TBD&quot;). · Responsive behavior and breakpoints are defined. · Accessibility annotations (roles, labels, keyboard, contrast, focus order) are present per flow.

**谁据此判断**　- Developer — implements against it · - QA/Tester — builds visual and interaction test cases · - Technical Writer — aligns microcopy ownership · - UI/UX Designer (future you) — packages it into the build-ready package

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L56)　Every flow documents default, hover/focus, disabled, loading, empty, error, and success states.

**Accelerated MVP**　slim — component-level specs for the MVP screens only　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L259](PDLC-AWS-Design#aws-l259)、[L261](PDLC-AWS-Design#aws-l261)

下游　[L266](PDLC-AWS-Design#aws-l266)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L265](PDLC-AWS-Design#aws-l265)、[L266](PDLC-AWS-Design#aws-l266)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L272](PDLC-AWS-Design#aws-l272)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l261"></a>

### L261 · Artifact · visual design mockups

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L261) Create visual design → [visual design mockups](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/visual-design-mockups.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §198](PDLC-06-Web#pdlc-s198)

**对象**　Pixel-level visual designs for the primary screens and states of the product — in the agreed design tool, aligned to the design system, and at the fidelity engineering needs to build. Mockups show what it will look like; the specification says how it should behave.

**依赖**　- Design specification and IA spec · - Brand and design-system guidance · - Interactive prototype learnings · - Accessibility design report considerations

**原件完成判据**　Primary screens and their key variants are all present. · Mockups apply design-system tokens (color, type, spacing) rather than one-off values. · Imagery, iconography, and content are realistic (no lorem ipsum). · Light/dark and responsive variants are included where applicable. · Version stamp and change history are visible on the mockups.

**谁据此判断**　- Developer — builds to them; pairs them with the design spec · - Product Owner and Business Analyst — confirm the design honors intent · - Sales &amp; Marketing — extracts preview assets for Define-era GTM drafting · - QA/Tester — uses for visual regression and launch-phase visual QA

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L70)　Mockups apply design-system tokens rather than one-off values.

**Accelerated MVP**　slim — mid-fidelity is enough for a first iteration　·　两个导航副本均缺此项裁剪说明。

输入　[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L262](PDLC-AWS-Design#aws-l262)、[L264](PDLC-AWS-Design#aws-l264)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L264](PDLC-AWS-Design#aws-l264)、[L265](PDLC-AWS-Design#aws-l265)、[L266](PDLC-AWS-Design#aws-l266)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l262"></a>

### L262 · Artifact · interactive prototype

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L262) Prototyping → [interactive prototype](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/interactive-prototype.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §198](PDLC-06-Web#pdlc-s198)

**对象**　A clickable prototype — low- to mid-fidelity — that simulates the core flows closely enough to let users and stakeholders experience them before build. It is a research instrument, not a product, and its disposable nature is a feature.

**依赖**　- Design specification drafts and visual design mockups · - Journey map / service blueprint for which flows to prototype · - Usability test plan and recruit criteria

**原件完成判据**　Core happy-path flows are clickable end-to-end. · At least a few key alternate paths and error states are included. · Content is realistic, not placeholder / lorem ipsum. · Known gaps (flows not yet prototyped) are called out. · Version and what is being tested in each iteration are stamped on the prototype.

**谁据此判断**　- Target users — generate usability findings · - Product Owner and Sponsor — preview the product before build commitment · - Developer — sees motion and interaction intent · - Sales &amp; Marketing — sanity-tests the story the product will tell

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L59)　Core happy-path flows are clickable end-to-end.

**Accelerated MVP**　optional when engineers can stub the UI in-code faster than a prototype　·　两个导航副本均缺此项裁剪说明。

输入　[L258](PDLC-AWS-Design#aws-l258)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)

下游　[L263](PDLC-AWS-Design#aws-l263)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L261](PDLC-AWS-Design#aws-l261)、[L263](PDLC-AWS-Design#aws-l263)、[L265](PDLC-AWS-Design#aws-l265)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l263"></a>

### L263 · Artifact · usability findings

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L263) Usability testing (pre-build) → [usability findings](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/usability-findings.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §198](PDLC-06-Web#pdlc-s198)

**对象**　The evidence from usability tests on the interactive prototype — task success, errors, confusions, quotes, time-on-task — synthesized into findings and recommendations. Done pre-build so the design can still change cheaply.

**依赖**　- Interactive prototype and test scripts · - User personas for recruiting · - Journey map / service blueprint for task selection · - Accessibility testing partners for assistive-tech sessions

**原件完成判据**　Test plan names tasks, personas recruited, and n per segment. · Quantitative metrics (task success, errors, time-on-task, SUS-equivalent) are reported. · Qualitative themes include supporting user quotes. · Each issue has a severity rating. · Recommended design changes are listed with priority.

**谁据此判断**　- UI/UX Designer (future you) — applies changes to design specification and visual design mockups · - Product Owner — uses severity to decide what ships in MVP · - Business Analyst — revises requirements or acceptance criteria where behavior is wrong · - Developer — understands why certain patterns are non-negotiable

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L65)　Each issue has a severity rating with recommended design change.

**Accelerated MVP**　optional when the MVP is itself the usability test — real use beats lab sessions　·　两个导航副本均缺此项裁剪说明。

输入　[L129](PDLC-AWS-Discover#aws-l129)、[L258](PDLC-AWS-Design#aws-l258)、[L262](PDLC-AWS-Design#aws-l262)

下游　[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L262](PDLC-AWS-Design#aws-l262)、[L264](PDLC-AWS-Design#aws-l264)、[L265](PDLC-AWS-Design#aws-l265)、[L271](PDLC-AWS-Design#aws-l271)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l264"></a>

### L264 · Artifact · accessibility design report

本书的实践关联　[P08](PDLC-AWS-Practices#aws-p08)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L264) Accessibility design review → [accessibility design report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/accessibility-design-report.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §195](PDLC-06-Protection#pdlc-s195)

**对象**　A review of the design against the committed accessibility standard (typically WCAG 2.1 or 2.2 at AA) — findings, required changes, and the accessibility posture for build. It is accessibility-by-design, before the expensive audit in Verify.

**依赖**　- Design specification and visual design mockups · - Usability findings including assistive-tech sessions · - Org accessibility standard and legal obligations (ADA, EAA, Section 508) · - Design-system accessibility annotations

**原件完成判据**　Committed accessibility standard and conformance level are named up front. · Every finding cites the specific WCAG success criterion it relates to. · Assistive-technology walk-through results are captured, not just automated checks. · Each required change has a named owner. · Residual gaps include a mitigation plan and re-test date.

**谁据此判断**　- Developer — implements to the annotations · - QA/Tester — designs accessibility tests for the Verify-phase accessibility audit report · - Product Owner — accepts residual-gap decisions · - Security &amp; Compliance — includes accessibility obligations in regulatory scope

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L47)　Every finding cites the specific WCAG success criterion it relates to.

**Accelerated MVP**　required when the MVP is publicly accessible; otherwise address during Verify　·　两个导航副本均缺此项裁剪说明。

输入　[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L263](PDLC-AWS-Design#aws-l263)

下游　[L486](PDLC-AWS-Verify#aws-l486)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L261](PDLC-AWS-Design#aws-l261)、[L265](PDLC-AWS-Design#aws-l265)、[L266](PDLC-AWS-Design#aws-l266)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l266"></a>

### L266 · Artifact · build-ready package

本书的实践关联　[P07](PDLC-AWS-Practices#aws-p07)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L266) Design → engineering handoff review → [build-ready package](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/build-ready-package.md)　·　主责 [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　Stakeholders Architect, Developer

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-3-design)、[developer R](PDLC-AWS-Role-Developer#aws-3-design)、[ui-ux-designer A](PDLC-AWS-Role-UiUxDesigner#aws-3-design)　·　[专业判断 §160](PDLC-06-Architecture-and-Data#pdlc-s160)

**对象**　The curated set of design artifacts engineering needs to start building confidently — specs, mockups, tokens, acceptance criteria, and open-question log — packaged for handoff. It is the handoff moment between Design and the Plan / Build phases.

**依赖**　- All Design-phase UX artifacts · - Testable acceptance criteria from Define · - Accessibility design report · - Architect&#x27;s sign-off on feasibility

**原件完成判据**　Links point to the canonical, current versions of the design spec, mockups, and IA spec. · Component list references the design-system entries engineers will consume. · Design tokens, assets, and icons are present and ready to use. · Each screen / flow has acceptance criteria attached. · Open questions list names a change-management contact for each entry.

**谁据此判断**　- Developer — implements from it · - Architect — validates design fits the architecture · - QA/Tester — maps test coverage to it · - Product Owner — signs off on the approved design package

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L50)　Each screen / flow has acceptance criteria attached.

**Accelerated MVP**　slim — a shared folder with the screens, API spec, and ADRs is enough　·　两个导航副本均缺此项裁剪说明。

输入　[L175](PDLC-AWS-Define#aws-l175)、[L264](PDLC-AWS-Design#aws-l264)

下游　[L265](PDLC-AWS-Design#aws-l265)

文中引用　[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L260](PDLC-AWS-Design#aws-l260)、[L265](PDLC-AWS-Design#aws-l265)、[L276](PDLC-AWS-Design#aws-l276)、[L402](PDLC-AWS-Build#aws-l402)

<a name="aws-l267"></a>

### L267 · Artifact · design-requirements validation

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L267) Validate design against requirements → [design-requirements validation](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/design-requirements-validation.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　Stakeholders Security &amp; Compliance

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)、[security-compliance R](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　A cross-check that every committed requirement (functional, non-functional, regulatory) is actually addressed by the design — and that the design has not quietly added scope that isn&#x27;t in requirements. It is the reconciliation step before build commitment.

**依赖**　- Requirements document and NFR document · - Applicable-regulations list and security control requirements · - Architecture document, design specification, API specification · - Threat model for security-coverage check

**原件完成判据**　Every committed requirement has a coverage status in the design. · Every NFR is traced to the architecture or design artifact that delivers it. · Every regulatory control has a coverage status recorded. · Added scope (design beyond requirements) has rationale or a remove-it decision. · Removed scope (requirement not covered) has an explicit disposition.

**谁据此判断**　- Product Owner — signs off on scope at the approved design package · - Business Analyst (future you) — updates the updated traceability matrix · - Security &amp; Compliance — confirms all controls covered before approval · - Project Manager — turns unresolved issues into pre-build commitments

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L55)　Every committed requirement has a coverage status in the design.

**Accelerated MVP**　optional when acceptance criteria are the validation　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L184](PDLC-AWS-Define#aws-l184)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L250](PDLC-AWS-Design#aws-l250)、[L254](PDLC-AWS-Design#aws-l254)、[L255](PDLC-AWS-Design#aws-l255)、[L260](PDLC-AWS-Design#aws-l260)

下游　[L268](PDLC-AWS-Design#aws-l268)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L268](PDLC-AWS-Design#aws-l268)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l268"></a>

### L268 · Artifact · updated traceability matrix

本书的实践关联　[P06](PDLC-AWS-Practices#aws-p06) · [P16](PDLC-AWS-Practices#aws-p16)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L268) Update traceability (requirements → design) → [updated traceability matrix](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/updated-traceability-matrix.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The Define-era traceability matrix extended with design-artifact links — each requirement now traces to the specific design doc, component, or API that realizes it. It is the backbone of &quot;can we prove design covers requirements.&quot;

**依赖**　- Traceability matrix as the starting point · - Architecture document, design specification, API specification · - Design-requirements validation · - Design-aligned test designs in progress

**原件完成判据**　Every requirement links to the specific design artifact / section that realizes it. · Each requirement names the component, API, or screen that implements it. · Security-relevant requirements link to their threat-model entry. · Each requirement points to its Build-ready test design. · Coverage gaps are flagged with severity.

**谁据此判断**　- Security &amp; Compliance — audit evidence and DPIA support · - Architect — validates design completeness · - Project Manager — uses for change impact in Build · - QA/Tester — uses to align tests to requirements and design

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L64)　Every requirement links to the specific design artifact / section that realizes it.

**Accelerated MVP**　optional when the traceability matrix itself is optional　·　两个导航副本均缺此项裁剪说明。

输入　[L177](PDLC-AWS-Define#aws-l177)、[L250](PDLC-AWS-Design#aws-l250)、[L254](PDLC-AWS-Design#aws-l254)、[L260](PDLC-AWS-Design#aws-l260)、[L267](PDLC-AWS-Design#aws-l267)、[L272](PDLC-AWS-Design#aws-l272)

文中引用　[L177](PDLC-AWS-Define#aws-l177)

被引　[L177](PDLC-AWS-Define#aws-l177)、[L242](PDLC-AWS-Design#aws-l242)、[L243](PDLC-AWS-Design#aws-l243)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L267](PDLC-AWS-Design#aws-l267)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l269"></a>

### L269 · Artifact · vendor evaluation scorecard

本书的实践关联　[P13](PDLC-AWS-Practices#aws-p13)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L269) Vendor / buy option evaluation → [vendor evaluation scorecard](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/vendor-evaluation-scorecard.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-3-design)、[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　[专业判断 §230](PDLC-07-Operations#pdlc-s230)

**对象**　A structured scoring of candidate vendors for any buy / partner component of the solution — functional fit, NFR fit, commercial terms, security/compliance posture, and strategic fit. It is the evidence behind &quot;we picked vendor X&quot; that finance, procurement, and the Sponsor will scrutinize.

**依赖**　- Technical options assessment and NFR document · - Security control requirements and vendor risk assessment in progress · - Reference customers and analyst input · - Procurement&#x27;s contract-term expectations

**原件完成判据**　Candidate vendors are listed with shortlisting provenance. · Weighted criteria (functional, NFR, security, compliance, commercial, support, viability) are set before scoring. · Each score cites evidence (demo, reference, POC on your data). · TCO is computed over a 3–5 year horizon including exit cost. · Recommendation names a next-best alternative and any conditions.

**谁据此判断**　- Product Sponsor — ratifies via build-vs-buy decision · - Procurement / Finance — negotiates commercial terms · - Project Manager — sequences vendor activities via vendor selection process outputs · - Security &amp; Compliance — finalizes vendor risk assessment

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L67)　TCO is computed over a 3-5 year horizon including exit cost.

**Accelerated MVP**　optional when no vendor is in scope　·　两个导航副本均缺此项裁剪说明。

输入　[L184](PDLC-AWS-Define#aws-l184)、[L187](PDLC-AWS-Define#aws-l187)、[L249](PDLC-AWS-Design#aws-l249)、[L273](PDLC-AWS-Design#aws-l273)

下游　[L242](PDLC-AWS-Design#aws-l242)、[L273](PDLC-AWS-Design#aws-l273)、[L275](PDLC-AWS-Design#aws-l275)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L249](PDLC-AWS-Design#aws-l249)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L271](PDLC-AWS-Design#aws-l271)、[L273](PDLC-AWS-Design#aws-l273)、[L275](PDLC-AWS-Design#aws-l275)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l270"></a>

### L270 · Artifact · business-rules catalog

本书的实践关联　[P05](PDLC-AWS-Practices#aws-p05) · [P06](PDLC-AWS-Practices#aws-p06)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L270) Business rules documentation → [business-rules catalog](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/business-rules-catalog.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　[专业判断 §149](PDLC-06-Requirements#pdlc-s149)

**对象**　The catalog of business rules the product enforces — eligibility, pricing, calculation, routing, compliance — each identified, defined, owned, and versioned independently of the code that implements them. Rules are not requirements; they are the policy the code obeys.

**依赖**　- Requirements document for where rules fire · - Process models for context · - Applicable-regulations list for regulatory rules · - Legal, Finance, or Ops owners who set each rule

**原件完成判据**　Each rule has a unique ID, plain-language statement, and precise formulation. · Each rule cites its source (law, contract, policy, pricing plan). · Each rule has a named owner and change-approval path. · Effective dates and version history are recorded per rule. · Each rule has positive, negative, and boundary test cases.

**谁据此判断**　- Developer — implements rules in a maintainable way (ideally as data, not code) · - QA/Tester — derives boundary and negative tests · - Business Analyst (future you) — updates rules during Operate without reopening requirements · - Customer Support — consults when explaining outcomes to customers

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L51)　Each rule has a unique ID, plain-language statement, and precise formulation.

**Accelerated MVP**　optional when business rules live directly in tests and code　·　两个导航副本均缺此项裁剪说明。

输入　[L173](PDLC-AWS-Define#aws-l173)、[L179](PDLC-AWS-Define#aws-l179)、[L186](PDLC-AWS-Define#aws-l186)

被引　[L175](PDLC-AWS-Define#aws-l175)、[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l271"></a>

### L271 · Artifact · updated ROI model

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L271) Refine cost-benefit model with design-era data → [updated ROI model](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/updated-roi-model.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-3-design)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　The Discover-era ROI model refreshed with design-era evidence: more accurate build cost, real run-cost shape, vendor pricing, adoption-curve updates, and the current scope baseline. It is the financial model the organization re-ratifies before committing to Build.

**依赖**　- ROI model and approved business case · - Architecture document and vendor evaluation scorecard · - Effort estimates plus design-era refinements · - Usability findings for adoption-confidence updates

**原件完成判据**　Build cost is refreshed with design-era effort estimates. · Run-cost model reflects the chosen architecture decisions. · Vendor and licensing costs use negotiated (not list) pricing where known. · Sensitivity tornado is re-run against the updated inputs. · Delta vs. the approved business case is stated with rationale.

**谁据此判断**　- Product Sponsor — decides continue / resize / re-baseline at validated business-value alignment · - Finance — reconfirms treatment and depreciation · - Product Owner — uses deltas to defend scope choices · - Business Analyst (future you) — evolves it through Build and Iterate

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L63)　Delta vs. the approved business case is stated with rationale.

**Accelerated MVP**　optional when the ROI model itself is optional　·　两个导航副本均缺此项裁剪说明。

输入　[L128](PDLC-AWS-Discover#aws-l128)、[L167](PDLC-AWS-Define#aws-l167)、[L191](PDLC-AWS-Define#aws-l191)、[L250](PDLC-AWS-Design#aws-l250)、[L263](PDLC-AWS-Design#aws-l263)、[L269](PDLC-AWS-Design#aws-l269)

下游　[L243](PDLC-AWS-Design#aws-l243)

文中引用　[L128](PDLC-AWS-Discover#aws-l128)、[L191](PDLC-AWS-Define#aws-l191)、[L243](PDLC-AWS-Design#aws-l243)

被引　[L128](PDLC-AWS-Discover#aws-l128)、[L132](PDLC-AWS-Discover#aws-l132)、[L242](PDLC-AWS-Design#aws-l242)、[L243](PDLC-AWS-Design#aws-l243)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l272"></a>

### L272 · Artifact · design-aligned test designs

本书的实践关联　[P08](PDLC-AWS-Practices#aws-p08) · [P10](PDLC-AWS-Practices#aws-p10) · [P17](PDLC-AWS-Practices#aws-p17)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L272) Update test designs against approved design → [design-aligned test designs](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/design-aligned-test-designs.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-3-design)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　Test designs that reflect the now-concrete architecture, APIs, data model, and UX — not just the abstract requirements. It is the Design-era evolution of the test-to-requirement coverage map with enough specificity to automate and execute.

**依赖**　- Design specification, API specification, data model · - Testable acceptance criteria and NFR document · - Control-to-test coverage map for security tests · - Existing automation frameworks and CI/CD capabilities

**原件完成判据**　Test designs cover every flow, API, and NFR in the design package. · Each test states its type (unit, integration, contract, E2E, performance, security, accessibility). · Each test has an automation target (yes/no + tool) recorded. · Coverage map links each test back to requirements, design, and controls. · Exit criteria and pass/fail thresholds are named per test.

**谁据此判断**　- Developer — pairs implementation and test work · - QA/Tester (future you) — executes and maintains through Build and Verify · - Architect — confirms testability of design decisions · - Release Manager — uses for release gating in Verify

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L53)　Test designs cover every flow, API, and NFR in the design package.

**Accelerated MVP**　slim — acceptance-criteria-as-tests is enough　·　两个导航副本均缺此项裁剪说明。

输入　[L175](PDLC-AWS-Define#aws-l175)、[L184](PDLC-AWS-Define#aws-l184)、[L188](PDLC-AWS-Define#aws-l188)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L260](PDLC-AWS-Design#aws-l260)

文中引用　[L192](PDLC-AWS-Define#aws-l192)

被引　[L192](PDLC-AWS-Define#aws-l192)、[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L268](PDLC-AWS-Design#aws-l268)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l273"></a>

### L273 · Artifact · vendor risk assessment

本书的实践关联　[P13](PDLC-AWS-Practices#aws-p13)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L273) Vendor security &amp; compliance assessment → [vendor risk assessment](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/vendor-risk-assessment.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-3-design)　·　[专业判断 §230](PDLC-07-Operations#pdlc-s230)

**对象**　A security, privacy, and compliance assessment of each candidate (and selected) vendor — certifications, data handling, sub-processors, incident history, and contractual posture. It is the diligence record that makes &quot;we did our due diligence&quot; a defensible claim.

**依赖**　- Vendor evaluation scorecard · - Data inventory &amp; classification and applicable-regulations list · - Vendor&#x27;s questionnaire responses and evidence · - Security control requirements

**原件完成判据**　Certifications and last-audit dates are recorded per vendor. · Data categories handled and residency are documented. · Sub-processor chain is enumerated with each party&#x27;s attestations. · Required contract clauses (DPA, flow-down, audit rights, SLA, exit) are listed. · Residual risk and acceptance recommendation are stated.

**谁据此判断**　- Procurement / Legal — negotiates DPA and contract clauses · - Architect — understands trust-boundary implications for threat model · - Product Sponsor — ratifies at the vendor partnership agreement · - Security &amp; Compliance (future you) — monitors vendor posture in Operate

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L68)　Residual risk and acceptance recommendation are stated.

**Accelerated MVP**　required when a vendor is in scope; otherwise skip　·　两个导航副本均缺此项裁剪说明。

输入　[L176](PDLC-AWS-Define#aws-l176)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L269](PDLC-AWS-Design#aws-l269)

下游　[L247](PDLC-AWS-Design#aws-l247)、[L255](PDLC-AWS-Design#aws-l255)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L269](PDLC-AWS-Design#aws-l269)、[L275](PDLC-AWS-Design#aws-l275)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l274"></a>

### L274 · Artifact · design-phase plan

本书的实践关联　[P28](PDLC-AWS-Practices#aws-p28)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L274) Design-phase schedule &amp; resource coordination → [design-phase plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/design-phase-plan.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-3-design)　·　[专业判断 §053](PDLC-03-Phases#pdlc-s053)

**对象**　The PM&#x27;s working plan for running the Design phase — milestones, reviews, owners, dependencies, and risks — parallel to the Define-phase initial project brief but tuned for the Design-specific cadence.

**依赖**　- Draft project schedule and dependency list · - Contributor availability and portfolio calendar · - Stakeholder map for review attendance

**原件完成判据**　Every design track (UX, architecture, data, API, security, vendor) has a named lead. · Milestones have target dates and cross-stream dependencies mapped. · Review cadence (design, architecture, gate) is scheduled. · Design-specific risks are enumerated with owners. · Exit criteria for the Design gate are stated unambiguously.

**谁据此判断**　- Design-phase contributors — use it to plan their weeks · - Product Sponsor — sees the phase shape and gate date · - Architect, UI/UX Designer, Security &amp; Compliance — align their streams to it · - Project Manager (future you) — feeds it into the Plan-phase baseline

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L54)　Exit criteria for the Design gate are stated unambiguously.

**Accelerated MVP**　optional when design and build happen in the same iteration　·　两个导航副本均缺此项裁剪说明。

输入　[L123](PDLC-AWS-Discover#aws-l123)、[L185](PDLC-AWS-Define#aws-l185)、[L197](PDLC-AWS-Define#aws-l197)

文中引用　[L135](PDLC-AWS-Discover#aws-l135)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L276](PDLC-AWS-Design#aws-l276)

<a name="aws-l275"></a>

### L275 · Artifact · vendor selection process outputs

本书的实践关联　[P13](PDLC-AWS-Practices#aws-p13)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L275) Vendor selection process coordination → [vendor selection process outputs](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/vendor-selection-process-outputs.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-3-design)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-3-design)　·　[专业判断 §230](PDLC-07-Operations#pdlc-s230)

**对象**　The record of how the vendor-selection process was run — shortlisting, RFPs, demos, POCs, scoring, and decision. It is the process-governance artifact that makes the vendor choice defensible to procurement, finance, and (if things go wrong) legal.

**依赖**　- Vendor evaluation scorecard and vendor risk assessment · - Technical options assessment · - Procurement process standards · - Legal input on contract expectations

**原件完成判据**　Scope of the decision and success criteria are captured at the start. · Long-list and shortlisting rationale are recorded. · RFP/RFI documents and responses are attached along with demo and POC notes. · Reference-call outcomes are recorded, including any independent back-channels. · Final decision captures rationale and any dissents.

**谁据此判断**　- Product Sponsor — uses it for vendor partnership agreement · - Procurement / Legal — contract negotiation and record-keeping · - Internal auditor — when vendor spend crosses policy thresholds · - Project Manager (future you) — references in Build for vendor-deliverable management

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/README.md#L69)　Final decision captures rationale and any dissents.

**Accelerated MVP**　optional when no vendor is in scope　·　两个导航副本均缺此项裁剪说明。

输入　[L249](PDLC-AWS-Design#aws-l249)、[L269](PDLC-AWS-Design#aws-l269)、[L273](PDLC-AWS-Design#aws-l273)

下游　[L247](PDLC-AWS-Design#aws-l247)

文中引用　[L269](PDLC-AWS-Design#aws-l269)

被引　[L242](PDLC-AWS-Design#aws-l242)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L247](PDLC-AWS-Design#aws-l247)、[L248](PDLC-AWS-Design#aws-l248)、[L251](PDLC-AWS-Design#aws-l251)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L265](PDLC-AWS-Design#aws-l265)、[L269](PDLC-AWS-Design#aws-l269)、[L276](PDLC-AWS-Design#aws-l276)
