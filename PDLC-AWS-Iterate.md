# Iterate（迭代）· 现有证据要求改变哪一层决定？

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

[阶段原文](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md)　·　[回到本书的判断](PDLC-07-Operations#pdlc-s235)　·　[转段的成立条件](PDLC-03-Phases#pdlc-s043)

查指标口径与替代解释。假设、方案和继续投入分别可变，工程经验要由下一次实际采用检验。对局部退出保留迁移责任。

**近邻反证**　若只改变可观察人群，表面成功率上升不能证明原有群体受益。

**可对读的原项**　[L686 benefits-realization report](PDLC-AWS-Iterate#aws-l686) → [L697 experiment results](PDLC-AWS-Iterate#aws-l697) → [L700 next-cycle opportunity backlog](PDLC-AWS-Iterate#aws-l700) → [L703 deprecation plan](PDLC-AWS-Iterate#aws-l703) → [L710 updated business case](PDLC-AWS-Iterate#aws-l710) → [L684 portfolio investment decision](PDLC-AWS-Iterate#aws-l684)。箭头表示本文对读顺序，依赖强度须按用途判断。

**专业之间如何交接**　BA 查收益、成本与真实采用，QA 提交可复现的反证，Architect、Developer、Security & Compliance 说明维持、现代化或更改的风险。Sponsor 管投资和重预测，Product Owner 把有依据的机会交给 Discover。调度或 Roadmap 有提案不等于获准实施；已发生的义务另处置。医院服务若把改期重约计作完成导致改善指标上涨，先重判分母留实证，再谈是否加码。源不同文件以继续优化、转向或有序退出等不同语境解释，不将一个枚举硬加作本书第十阶段。

**原阶段意图**　Iterate closes the loop. Actual performance gets measured against the business case, learning gets synthesized, and leadership decides whether to iterate, pivot, double-down — or sunset when warranted. The validated learning feeds the next Discover cycle so every cycle compounds what came before. · Iterate is led by the Product Sponsor making the portfolio investment decision, running the commercial performance review and benefits realization review, and approving any business-case reforecast. The Product Owner refreshes the roadmap, tracks KPIs, runs experiments, prioritizes bug fixes, hands insights to the next Discover cycle, and owns any sunset/deprecation. The Business Analyst aggregates feedback, analyzes feature adoption, runs continuous discovery, produces the benefits-shortfall report, and reforecasts the business case. The Architect refreshes the architecture roadmap and plans technology modernization. Security &amp; Compliance reviews security posture and monitors regulatory change. The Developer ships bug fixes. The QA/Tester documents bugs with reproduction details. Customer Support and Sales &amp; Marketing document user feedback and run NPS/health check-ins. The Project Manager facilitates lessons learned, closes the project, and coordinates benefits realization reviews. · Iterate ends when the Sponsor makes a portfolio investment decision — iterate, pivot, double-down, or sunset — and the accumulated insights become the next cycle&#x27;s opportunity backlog.

## 从专业分工查回

[Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-9-iterate) · [Product Owner](PDLC-AWS-Role-ProductOwner#aws-9-iterate) · [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate) · [UI/UX Designer](PDLC-AWS-Role-UiUxDesigner#aws-9-iterate) · [Architect](PDLC-AWS-Role-Architect#aws-9-iterate) · [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-9-iterate) · [Site Reliability Engineer](PDLC-AWS-Role-SiteReliabilityEngineer#aws-9-iterate) · [Project Manager](PDLC-AWS-Role-ProjectManager#aws-9-iterate) · [Developer](PDLC-AWS-Role-Developer#aws-9-iterate) · [QA / Tester](PDLC-AWS-Role-QaTester#aws-9-iterate) · [Release Manager](PDLC-AWS-Role-ReleaseManager#aws-9-iterate) · [Technical Writer](PDLC-AWS-Role-TechnicalWriter#aws-9-iterate) · [Sales & Marketing](PDLC-AWS-Role-SalesMarketing#aws-9-iterate) · [Customer Support / Success](PDLC-AWS-Role-CustomerSupport#aws-9-iterate)

## 从专业问题查到原项

每组是本书归并的读路。原活动、完成判据和缩减条件保留在下方。阶段出口对每件只摘出一个观察点，另要求各主责成果满足单件完成定义。若摘要为真而单件仍缺一项必要条件，应保留缺项。没有明示引用不表示可以省去依赖，被引也不表示前置或已经采用。

- [§235](PDLC-07-Operations#pdlc-s235)　反馈可能改变方案、原假设或继续投入的决定。哪一层要重开，取决于反证针对哪一项。 [L684 portfolio investment decision](PDLC-AWS-Iterate#aws-l684)、[L697 experiment results](PDLC-AWS-Iterate#aws-l697)、[L700 next-cycle opportunity backlog](PDLC-AWS-Iterate#aws-l700)

- [§012](PDLC-01-Product#pdlc-s012)　比较投入时沿同一人群、时段与假设追到实际值。预算获准、收益预测和事后归因分别举证。 [L685 profitability assessment vs. business case](PDLC-AWS-Iterate#aws-l685)、[L710 updated business case](PDLC-AWS-Iterate#aws-l710)、[L711 reforecast decision](PDLC-AWS-Iterate#aws-l711)

- [§238](PDLC-07-Operations#pdlc-s238)　先认清观察单位、分母、缺失与反事实。采集通路可用不说明用户受益，结果变化也可能来自覆盖改变。 [L686 benefits-realization report](PDLC-AWS-Iterate#aws-l686)、[L694 scheduled benefits reviews](PDLC-AWS-Iterate#aws-l694)、[L695 KPI performance report](PDLC-AWS-Iterate#aws-l695)、[L696 adoption metrics](PDLC-AWS-Iterate#aws-l696)、[L709 benefits-shortfall report](PDLC-AWS-Iterate#aws-l709)

- [§051](PDLC-03-Phases#pdlc-s051)　排序要能说明哪个改变受保护、哪个推迟。进入待办或路线图不改变当前用户的有效义务。 [L687 updated roadmap](PDLC-AWS-Iterate#aws-l687)、[L688 updated architecture roadmap](PDLC-AWS-Iterate#aws-l688)、[L689 modernization plan](PDLC-AWS-Iterate#aws-l689)、[L701 prioritized bug list](PDLC-AWS-Iterate#aws-l701)、[L702 prioritized tech-debt list](PDLC-AWS-Iterate#aws-l702)

- [§185](PDLC-06-Protection#pdlc-s185)　**资料使用。** 从资料流向确定义务、例外决定者及有效期。审查结论只随受审用途走，数据变更要查新增暴露。 **控制核验。** 将保护条件映射到实际覆盖的对象与配置。发现问题、处置、复验和剩余风险的接受分别有据。 [L690 security posture report](PDLC-AWS-Iterate#aws-l690)、[L691 regulatory change impact](PDLC-AWS-Iterate#aws-l691)

- [§125](PDLC-04-Practices#pdlc-s125)　区分问题纠正、经验归档、另一采用者实际取用和复验。归档不解除遗留责任。 [L692 lessons-learned repository](PDLC-AWS-Iterate#aws-l692)、[L693 closed project &amp; archive](PDLC-AWS-Iterate#aws-l693)、[L708 retrospective report](PDLC-AWS-Iterate#aws-l708)

- [§068](PDLC-03-Roles#pdlc-s068)　指明适用版本与真正受影响者。说明可读、获得答复、拿到结果及本人反馈须分别举证。 [L698 feedback insights report](PDLC-AWS-Iterate#aws-l698)、[L699 ongoing insights feed](PDLC-AWS-Iterate#aws-l699)、[L706 user feedback log](PDLC-AWS-Iterate#aws-l706)

- [§165](PDLC-06-Architecture-and-Data#pdlc-s165)　追查存量权利与过渡期。局部切换成功并不终止旧路径支持。 [L703 deprecation plan](PDLC-AWS-Iterate#aws-l703)、[L704 patched application release](PDLC-AWS-Iterate#aws-l704)

- [§172](PDLC-06-Quality-and-Reliability#pdlc-s172)　按适用判据核对候选、条件和反例。招募完成、脚本具备或测试报告获接收都不能单独证明产品通过。 [L705 bug reports](PDLC-AWS-Iterate#aws-l705)

- [§088](PDLC-03-Discovery-and-Definition#pdlc-s088)　接触、可达、采用和续用分开观察。对外承诺还要核具体合同权和交付责任。 [L707 NPS &amp; health scores](PDLC-AWS-Iterate#aws-l707)

## Outcome · 需要成立的结果（2）

<a name="aws-l684"></a>

### L684 · Outcome · portfolio investment decision

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L684) Kill / pivot / double-down decision → [portfolio investment decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/outcomes/portfolio-investment-decision.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　[专业判断 §235](PDLC-07-Operations#pdlc-s235)

**用途与限制**　以实际成效和旧承诺为依据，对后续投资作继续、转向或停止决定；不自动清除产品余责。

**对象**　The Sponsor&#x27;s decision on future investment in this product: kill, pivot, or double-down — informed by real performance vs. the business case.

**进入条件**　- Commercial performance review complete · - Benefits realization report available · - Roadmap refresh in hand

**原件完成判据**　A kill, pivot, or double-down decision is stated with rationale · The decision cites referenced evidence (performance vs. business case) · Updated roadmap and funding posture are captured · A communication plan for affected teams and customers is included

**出口信号**　The next Discover cycle begins with a clear mandate — or the product sunsets gracefully.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L73)　A kill, pivot, or double-down decision is stated with rationale.

**Accelerated MVP**　required — &quot;iterate, pivot, double-down, or sunset&quot; is the Iterate decision　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L685](PDLC-AWS-Iterate#aws-l685)、[L686](PDLC-AWS-Iterate#aws-l686)、[L687](PDLC-AWS-Iterate#aws-l687)、[L688](PDLC-AWS-Iterate#aws-l688)、[L689](PDLC-AWS-Iterate#aws-l689)、[L690](PDLC-AWS-Iterate#aws-l690)、[L691](PDLC-AWS-Iterate#aws-l691)、[L692](PDLC-AWS-Iterate#aws-l692)、[L693](PDLC-AWS-Iterate#aws-l693)、[L694](PDLC-AWS-Iterate#aws-l694)、[L695](PDLC-AWS-Iterate#aws-l695)、[L696](PDLC-AWS-Iterate#aws-l696)、[L697](PDLC-AWS-Iterate#aws-l697)、[L698](PDLC-AWS-Iterate#aws-l698)、[L699](PDLC-AWS-Iterate#aws-l699)、[L700](PDLC-AWS-Iterate#aws-l700)、[L701](PDLC-AWS-Iterate#aws-l701)、[L702](PDLC-AWS-Iterate#aws-l702)、[L703](PDLC-AWS-Iterate#aws-l703)、[L704](PDLC-AWS-Iterate#aws-l704)、[L705](PDLC-AWS-Iterate#aws-l705)、[L706](PDLC-AWS-Iterate#aws-l706)、[L707](PDLC-AWS-Iterate#aws-l707)、[L708](PDLC-AWS-Iterate#aws-l708)、[L709](PDLC-AWS-Iterate#aws-l709)、[L710](PDLC-AWS-Iterate#aws-l710)

<a name="aws-l711"></a>

### L711 · Outcome · reforecast decision

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03) · [P26](PDLC-AWS-Practices#aws-p26)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L711) Approve reforecast decision → [reforecast decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/outcomes/reforecast-decision.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　Stakeholders 

Role 卡对照　[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**用途与限制**　表现偏离时选择新的预测、范围或投入；把实际发生、未来假设和生效决定分开。

**对象**　When actual performance diverges from the original business case, the Sponsor decides whether to accept the BA&#x27;s reforecast, adjust scope, or kill.

**进入条件**　- Benefits shortfall report in hand · - Updated business case drafted

**原件完成判据**　A decision (accept reforecast, adjust scope, or kill) is recorded · The new baseline is defined if the reforecast is accepted · Any scope or investment changes triggered by the decision are documented

**出口信号**　The team operates against a truthful plan — original or updated.

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L74)　The new baseline is defined if the reforecast is accepted.

**Accelerated MVP**　optional when there was no formal forecast　·　两个导航副本均缺此项裁剪说明。

同阶段支持　[L685](PDLC-AWS-Iterate#aws-l685)、[L686](PDLC-AWS-Iterate#aws-l686)、[L687](PDLC-AWS-Iterate#aws-l687)、[L688](PDLC-AWS-Iterate#aws-l688)、[L689](PDLC-AWS-Iterate#aws-l689)、[L690](PDLC-AWS-Iterate#aws-l690)、[L691](PDLC-AWS-Iterate#aws-l691)、[L692](PDLC-AWS-Iterate#aws-l692)、[L693](PDLC-AWS-Iterate#aws-l693)、[L694](PDLC-AWS-Iterate#aws-l694)、[L695](PDLC-AWS-Iterate#aws-l695)、[L696](PDLC-AWS-Iterate#aws-l696)、[L697](PDLC-AWS-Iterate#aws-l697)、[L698](PDLC-AWS-Iterate#aws-l698)、[L699](PDLC-AWS-Iterate#aws-l699)、[L700](PDLC-AWS-Iterate#aws-l700)、[L701](PDLC-AWS-Iterate#aws-l701)、[L702](PDLC-AWS-Iterate#aws-l702)、[L703](PDLC-AWS-Iterate#aws-l703)、[L704](PDLC-AWS-Iterate#aws-l704)、[L705](PDLC-AWS-Iterate#aws-l705)、[L706](PDLC-AWS-Iterate#aws-l706)、[L707](PDLC-AWS-Iterate#aws-l707)、[L708](PDLC-AWS-Iterate#aws-l708)、[L709](PDLC-AWS-Iterate#aws-l709)、[L710](PDLC-AWS-Iterate#aws-l710)

## Artifact · 可供检验的成果（26）

<a name="aws-l685"></a>

### L685 · Artifact · profitability assessment vs. business case

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L685) Commercial performance review → [profitability assessment vs. business case](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/profitability-assessment-vs-business-case.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　Stakeholders Business Analyst, Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-9-iterate)、[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　The structured comparison of actual commercial performance — revenue, margin, CAC, LTV, payback — against the forecasts and assumptions baked into the approved business case at Discover/Define. Owned by Sponsor; authored with BA and Architect.

**依赖**　- Revenue report and margin &amp; CAC/LTV report from Operate · - Approved business case and any prior reforecast · - Benefits-realization report · - Win-loss insights · - Architectural health and cost/capacity trajectory

**原件完成判据**　Revenue actual vs. forecast is broken down by segment and plan · Margin actual vs. target is reported with COGS decomposition · CAC, LTV, and payback are compared to business-case assumptions · Commercial-model validity (pricing, packaging, channels) is assessed · A scenario view and recommendation feeding the portfolio investment decision are included

**谁据此判断**　- Sponsor — feeds portfolio investment decision · - CFO and Finance — reforecast · - Product Owner — updated roadmap priorities · - Board — investor-grade review

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L64)　CAC, LTV, and payback are compared to business-case assumptions.

**Accelerated MVP**　optional when the MVP isn&#x27;t monetized　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l686"></a>

### L686 · Artifact · benefits-realization report

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L686) Benefits realization review → [benefits-realization report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/benefits-realization-report.md)　·　主责 [Product Sponsor](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　Stakeholders Business Analyst

Role 卡对照　[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)、[product-sponsor A](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The evidence-based answer to &quot;did the promised benefits happen?&quot; Each benefit from the approved benefits plan gets a realized/partial/shortfall verdict with attribution, confounders, and sustainability assessment.

**依赖**　- Approved benefits plan and ongoing benefits tracking · - Pre-launch metrics baseline and current KPIs · - Connected KPI data pipeline and business performance report · - Support/VoC trend analysis · - Customer and user feedback

**原件完成判据**　Every committed benefit from the approved benefits plan has a realized/partial/shortfall verdict with cited evidence · Attribution model and confidence are stated for each verdict · Confounders (positive and negative) affecting outcomes are identified · Sustainability of realized benefits is assessed · Shortfall items link to the benefits-shortfall analysis

**谁据此判断**　- Sponsor — input to portfolio investment decision · - Business Analyst — feeds updated business case and reforecast · - PMO and Finance — credibility check on future business cases · - Next Discover cycle — calibrated expectations

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L48)　Every committed benefit has a realized/partial/shortfall verdict with cited evidence.

**Accelerated MVP**　slim — did the MVP move the KPI: yes, no, or unclear　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l687"></a>

### L687 · Artifact · updated roadmap

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L687) Roadmap refresh → [updated roadmap](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/updated-roadmap.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　Stakeholders Product Sponsor

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-9-iterate)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　The revised product roadmap informed by what actually happened post-launch — what to continue, accelerate, pivot, or kill, and the sequencing of the next one to three cycles. Aligned with the Sponsor&#x27;s portfolio investment decision.

**依赖**　- KPI performance report and adoption metrics · - Feedback insights report and NPS &amp; health scores · - Benefits-realization and profitability assessments · - Updated architecture roadmap and modernization plan · - Portfolio investment decision

**原件完成判据**　Themes and outcomes for the next 1-3 cycles are articulated · Bets are sequenced with dependencies and fit within the per-quarter budget · Killed or deferred items are listed with rationale · Items reference the benefits-realization and feedback-insights evidence that drove changes · A communication plan and target review cadence are included

**谁据此判断**　- Sponsor — alignment with portfolio posture · - Engineering and Design — future capacity planning · - Sales and Customer Success — customer conversations on what&#x27;s coming · - Next Discover cycle — seeds the opportunity backlog

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L71)　Items reference the benefits-realization and feedback-insights evidence that drove changes.

**Accelerated MVP**　required — the MVP&#x27;s evolution has to be planned　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l688"></a>

### L688 · Artifact · updated architecture roadmap

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L688) Architecture roadmap refresh → [updated architecture roadmap](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/updated-architecture-roadmap.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-9-iterate)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　The forward-looking architectural plan, refreshed from production learnings and the updated product roadmap. What needs to evolve, consolidate, or retire over the next cycles to keep the system fit-for-enterprise on cost, scale, evolvability, and compliance.

**依赖**　- Architectural health report and scale-readiness report · - Architecture updates from Operate · - Cost &amp; capacity report · - Updated product roadmap · - Modernization plan (if separate)

**原件完成判据**　Themes for architectural evolution (scale, modernization, consolidation) are defined · Initiatives are sequenced with stated business value · Cost and risk of inaction are quantified · A retirement list for deprecated patterns, platforms, or services is included · Dependencies on the product roadmap are explicit

**谁据此判断**　- Sponsor — input to investment decisions on architecture work · - Developer — anticipates future patterns · - SRE — platform and tooling planning · - Next Discover cycle — seeds architecture feasibility conversations

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L69)　Cost and risk of inaction are quantified.

**Accelerated MVP**　slim — ADRs covering the next moves are enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l689"></a>

### L689 · Artifact · modernization plan

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L689) Technology refresh / modernization planning → [modernization plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/modernization-plan.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-9-iterate)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　The specific plan to migrate off end-of-life dependencies, replace underperforming components, and move to newer platforms or patterns where the ROI justifies the effort. The tactical counterpart to the architecture roadmap.

**依赖**　- Updated architecture roadmap · - Scale-readiness and architectural health reports · - Vendor lifecycle announcements · - Patched dependencies and SBOM · - Cost &amp; capacity report

**原件完成判据**　Items nearing end-of-life or support sunset are listed · Replacement target and migration approach are specified for each · Sequencing and dependencies across items are documented · Cost, risk, and business impact per item are quantified · Success criteria and cutover plan are defined

**谁据此判断**　- Sponsor — funds the work · - Developer — executes migrations · - SRE — validates operational impact of cutovers · - Iterate and next Discover cycles — slots modernization into the roadmap

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L57)　Cost, risk, and business impact per item are quantified.

**Accelerated MVP**　optional when the MVP is new code in a new space　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l690"></a>

### L690 · Artifact · security posture report

本书的实践关联　[P11](PDLC-AWS-Practices#aws-p11)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L690) Security posture review → [security posture report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/security-posture-report.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-9-iterate)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　The periodic assessment of the product&#x27;s overall security posture — control maturity, residual risk, incident trend, audit standing, and recommended investments. Written for the Sponsor and executive leadership, not just the security team.

**依赖**　- Audit evidence and audit report / attestation · - Security monitoring alerts and security incident postmortems · - Patched dependencies and access review results · - Threat model (updated) · - Regulatory change impact

**原件完成判据**　Control maturity is scored against the chosen framework · Residual risk heatmap with top risks is included · Incident and vulnerability trend is reported · Audit findings and remediation status are listed · Investment asks are stated with business impact framing

**谁据此判断**　- Sponsor and CISO — investment and risk-acceptance decisions · - Architect — feeds architecture roadmap and modernization plan · - Sales — enterprise deal security responses · - Next Discover cycle — security considerations for new bets

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L68)　Control maturity is scored against the chosen framework.

**Accelerated MVP**　slim — the MVP&#x27;s threat-model check-in is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l691"></a>

### L691 · Artifact · regulatory change impact

本书的实践关联　[P12](PDLC-AWS-Practices#aws-p12)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L691) Regulatory change monitoring → [regulatory change impact](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/regulatory-change-impact.md)　·　主责 [Security & Compliance](PDLC-AWS-Role-SecurityCompliance#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[security-compliance A](PDLC-AWS-Role-SecurityCompliance#aws-9-iterate)　·　[专业判断 §185](PDLC-06-Protection#pdlc-s185)

**对象**　An assessment of emerging or changing regulations that affect the product — AI rules, data-residency mandates, privacy changes, industry-specific obligations — and the work required to stay compliant.

**依赖**　- Applicable-regulations list from Define · - Threat model and data inventory &amp; classification · - Legal and privacy counsel · - Audit report / attestation findings · - External intelligence and industry bodies

**原件完成判据**　Each regulation or guidance is named with its effective date · Jurisdiction and applicability to this product are assessed · Impact on controls, data flows, and features is specified · Required work is described with a rough effort estimate · Options and a recommended posture are stated, with tracking until compliant

**谁据此判断**　- Sponsor — prioritization vs. feature work · - Architect — feeds architecture and modernization plans · - Product Owner — slots regulatory work into roadmap · - Legal and Privacy — aligns customer-contract commitments

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L65)　Options and a recommended posture are stated, with tracking until compliant.

**Accelerated MVP**　required when regulated; otherwise skip　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l692"></a>

### L692 · Artifact · lessons-learned repository

本书的实践关联　[P30](PDLC-AWS-Practices#aws-p30)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L692) Lessons-learned facilitation → [lessons-learned repository](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/lessons-learned-repository.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-9-iterate)　·　[专业判断 §125](PDLC-04-Practices#pdlc-s125)

**对象**　The organization-wide, searchable repository of lessons captured from this initiative — what worked, what didn&#x27;t, what surprised the team — tagged by phase, role, and theme so future projects can pull from it.

**依赖**　- Retrospective report from this project · - RCAs and incident postmortems · - Process improvement actions from Build · - Stakeholder feedback from closure interviews · - Prior-project lessons that applied (or didn&#x27;t)

**原件完成判据**　Each lesson is tagged by phase, role, and topic · Context (what was attempted, what happened) is captured per lesson · A recommendation for future projects is stated · Status (adopted into standards, still open) is tracked · Source retrospective or RCA is linked for each entry

**谁据此判断**　- Future project teams — check before key decisions · - PMO and engineering leadership — feed into standards and templates · - Onboarding — reading list for new leads · - Next Discover cycle — calibrate feasibility claims

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L56)　Status (adopted into standards, still open) is tracked per lesson.

**Accelerated MVP**　slim — a retro doc per iteration is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l693"></a>

### L693 · Artifact · closed project &amp; archive

本书的实践关联　[P27](PDLC-AWS-Practices#aws-p27) · [P30](PDLC-AWS-Practices#aws-p30)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L693) Project closure → [closed project &amp; archive](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/closed-project-archive.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-9-iterate)　·　[专业判断 §125](PDLC-04-Practices#pdlc-s125)

**对象**　The formal closure package: final budget and schedule reconciliation, artifact archive, open-item handoff to steady-state owners, and the signed closure approval. The moment &quot;the project&quot; ends as an organizational entity.

**依赖**　- Budget burn report and final project schedule · - Steady-state operating handoff · - RAID log resolution status · - Lessons-learned repository entries · - Retrospective report

**原件完成判据**　Final budget and schedule reconciliation is included · Outstanding items are listed with named steady-state owners · Artifact and repository archive location and retention are recorded · Closure sign-off from Sponsor and PMO is captured · Final status communication is attached

**谁据此判断**　- PMO and Finance — close the books · - Sponsor — formal mark-complete · - Future auditors — traceable project record · - Teams taking over residual work — clear ownership handoff

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L51)　Closure sign-off from Sponsor and PMO is captured.

**Accelerated MVP**　optional when the MVP is ongoing work rather than a closed project　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l694"></a>

### L694 · Artifact · scheduled benefits reviews

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L694) Benefits realization coordination → [scheduled benefits reviews](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/scheduled-benefits-reviews.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[project-manager A](PDLC-AWS-Role-ProjectManager#aws-9-iterate)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The calendar of post-launch benefits-review checkpoints the PM coordinates — at 30, 90, 180 days and beyond — with inputs required, attendees, and decisions expected. Holds the org to its benefits-realization commitments.

**依赖**　- Approved benefits plan · - Ongoing benefits tracking from Operate · - Benefits-realization report · - Governance calendar from Plan phase · - Portfolio investment decision timing

**原件完成判据**　Review calendar lists dates and named owners · Inputs required per review (KPIs, telemetry, BA analysis) are specified · Attendees and decision rights are defined · Escalation path when targets are missed is documented · Exit criteria for the last scheduled review are stated

**谁据此判断**　- Sponsor — attends the reviews and exercises decision rights · - Business Analyst — prepares inputs · - PMO — ensures discipline across projects · - Finance — calibrates reforecasting

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L67)　Escalation path when targets are missed is documented.

**Accelerated MVP**　optional when benefits review happens in the KPI cadence　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l695"></a>

### L695 · Artifact · KPI performance report

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L695) KPI / success-metric tracking → [KPI performance report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/kpi-performance-report.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　Stakeholders Business Analyst

Role 卡对照　[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)、[product-owner A](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The PO&#x27;s and BA&#x27;s joint rollup of product KPIs — adoption, retention, activation, revenue-per-user, task completion — against targets set in Define. Narrated, not just graphed.

**依赖**　- KPI definitions and approved business case · - Connected KPI data pipeline · - Adoption metrics and feedback insights · - Experiment results · - Business performance report from Operate

**原件完成判据**　KPI actuals are reported against the targets set in Define · Segment and cohort breakdowns are included · Trend and inflection points are identified · Drivers, confounders, and qualitative context (releases, market, campaigns) are narrated · Recommended actions for the roadmap are stated

**谁据此判断**　- Sponsor — portfolio decisions · - Product Owner — updates the roadmap · - Business Analyst — profitability and benefits analyses · - Design, Engineering, Sales — shared view of outcomes

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L55)　KPI actuals are reported against the targets set in Define.

**Accelerated MVP**　required — this is the primary MVP learning　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l696"></a>

### L696 · Artifact · adoption metrics

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04) · [P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L696) Feature adoption analysis → [adoption metrics](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/adoption-metrics.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)　·　Stakeholders Product Owner

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)、[product-owner R](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　Feature-level adoption — who uses what, how often, in what workflows, and with what stickiness. Sliced by persona, segment, and cohort so low adoption can be diagnosed (discovery, friction, fit) rather than just observed.

**依赖**　- Telemetry plan and instrumented events · - Pre-launch metrics baseline and KPI definitions · - User personas and journey maps · - Support/VoC trend analysis · - Experiment results

**原件完成判据**　Active-user counts and trend are reported per feature · Adoption funnel stages (discovery, first use, repeat use) are quantified · Cohort curves and retention of adopters are included · Actuals are compared to the adoption targets set in Define · Each low-adoption feature has an attached hypothesis for the cause

**谁据此判断**　- Product Owner — prune, promote, or promote-in-UI decisions · - UI/UX Designer — surfaces friction signals for redesign · - Marketing — adoption for messaging emphasis · - Iterate phase — input to updated roadmap and next-cycle backlog

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L47)　Actuals are compared to the adoption targets set in Define.

**Accelerated MVP**　required — adoption is the MVP&#x27;s signal　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l697"></a>

### L697 · Artifact · experiment results

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01) · [P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L697) A/B testing / experimentation → [experiment results](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/experiment-results.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　Stakeholders Developer

Role 卡对照　[developer R](PDLC-AWS-Role-Developer#aws-9-iterate)、[product-owner A](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　[专业判断 §235](PDLC-07-Operations#pdlc-s235)

**对象**　The results of A/B and multivariate experiments run on the live product — hypothesis, design, sample size, stat significance, and decision (ship, kill, iterate). A living record of what the team learned empirically.

**依赖**　- Telemetry plan and instrumented code · - Feature flag infrastructure from Plan · - Adoption metrics and KPI definitions · - User research and feedback insights (hypothesis seed) · - Analytics platform

**原件完成判据**　Each experiment records hypothesis and success metric · Design, sample size, and duration are captured · Results report effect size and confidence, including segment-level outcomes · Decision (ship, kill, iterate) and rationale are stated · Linked feature flags and release changes are referenced

**谁据此判断**　- Product Owner — prioritization and roadmap · - UI/UX Designer — iterates on findings · - Business Analyst — feeds benefits analysis · - Next Discover cycle — validated patterns inform new bets

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L53)　Decision (ship, kill, iterate) and rationale are stated.

**Accelerated MVP**　slim — a short writeup of what shipped and what moved is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l698"></a>

### L698 · Artifact · feedback insights report

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L698) Aggregate &amp; analyze feedback → [feedback insights report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/feedback-insights-report.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)　·　Stakeholders Product Owner

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)、[product-owner R](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The synthesized analysis across all customer-feedback streams — support tickets, NPS, interviews, win/loss, sales field notes, community — distilled into themes, severity, and opportunity. The organization&#x27;s unified Voice of Customer.

**依赖**　- Tagged support-ticket dataset and support/VoC trend analysis · - NPS &amp; health scores and user feedback log · - Win-loss insights · - User research and continuous discovery (ongoing insights feed) · - Adoption metrics

**原件完成判据**　Themes include frequency, severity, and segment weighting · Representative verbatims accompany each theme · Quantitative signal (CSAT, NPS) is presented alongside qualitative themes · Recommendations are tied to specific roadmap themes · Trend versus the prior period is reported

**谁据此判断**　- Product Owner — feeds updated roadmap and next-cycle opportunity backlog · - UI/UX Designer — redesign priorities · - Sales &amp; Marketing — messaging refresh · - Sponsor — portfolio narrative

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L54)　Recommendations are tied to specific roadmap themes.

**Accelerated MVP**　slim — categorized user feedback is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l699"></a>

### L699 · Artifact · ongoing insights feed

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L699) Continuous discovery → [ongoing insights feed](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/ongoing-insights-feed.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)　·　Stakeholders UI/UX Designer

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)、[ui-ux-designer R](PDLC-AWS-Role-UiUxDesigner#aws-9-iterate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The continuous-discovery practice output — a running stream of research notes, user interview takeaways, behavioral observations, and hypotheses curated as they come in, not batched for quarterly deep-dives.

**依赖**　- Scheduled interview cadence · - Support/VoC trend analysis · - Adoption metrics and usage analytics · - UX research plan and tools · - Customer Success observations

**原件完成判据**　Research sessions are logged with summaries · User observations and quotes are captured · Emerging hypotheses are recorded with their supporting evidence · Surprises (expectation-vs-reality gaps) are called out · Entries are tagged by theme and persona and list proposed follow-up experiments or interviews

**谁据此判断**　- Product Owner — seeds the next-cycle opportunity backlog · - UI/UX Designer — informs ongoing design work · - Sponsor — calibrates strategic narrative · - Next Discover cycle — enters as validated signal

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L60)　Surprises (expectation-vs-reality gaps) are called out.

**Accelerated MVP**　slim — a shared channel or doc is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l700"></a>

### L700 · Artifact · next-cycle opportunity backlog

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L700) Hand off insights to Discover → [next-cycle opportunity backlog](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/next-cycle-opportunity-backlog.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　Stakeholders Business Analyst

Role 卡对照　[business-analyst R](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)、[product-owner A](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　[专业判断 §235](PDLC-07-Operations#pdlc-s235)

**对象**　The curated set of validated opportunities handed from Iterate back into Discover for the next cycle — each with enough evidence and framing to become a candidate opportunity brief. The live artifact that makes the PDLC an actual loop.

**依赖**　- Feedback insights report and ongoing insights feed · - Adoption metrics and experiment results · - Win-loss insights and support/VoC trend analysis · - Benefits-realization and shortfall reports · - Lessons-learned repository

**原件完成判据**　Each opportunity has a statement with supporting evidence attached · Persona, segment, and estimated value are included · Confidence in problem-solution fit is stated · Prior experiments or user research are referenced · A recommended Discover posture (investigate, fast-track, defer) is assigned per opportunity

**谁据此判断**　- Next Discover cycle — becomes opportunity briefs · - Sponsor — portfolio-level bet shaping · - Product Owner and BA — triage and prioritization · - Design — upstream context for discovery research

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L58)　A recommended Discover posture (investigate, fast-track, defer) is assigned per opportunity.

**Accelerated MVP**　required — learning has to feed the next iteration　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l701"></a>

### L701 · Artifact · prioritized bug list

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17) · [P21](PDLC-AWS-Practices#aws-p21)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L701) Prioritize bug fixes → [prioritized bug list](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/prioritized-bug-list.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　The PO-ordered backlog of customer-reported and internally-found bugs, ranked by impact, reach, and severity. The list engineering pulls from when capacity is allocated to fixes rather than new features.

**依赖**　- Bug reports from QA/Tester · - Known-issues list and customer resolutions · - Prioritized prod issue log · - Customer health scores (weight toward at-risk accounts) · - Escalated issue tickets

**原件完成判据**　Each entry has a bug description and reproduction reference · Customer impact is scored (severity x reach) · Suggested priority and target release are assigned · Workaround status is noted · Age and SLA compliance are tracked against each item

**谁据此判断**　- Developer — work queue · - Release Manager — release planning · - Customer Support — response to affected customers · - Iterate and Plan phases — capacity allocation

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L62)　Customer impact is scored (severity x reach).

**Accelerated MVP**　required — bugs are the first iteration&#x27;s debt　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l702"></a>

### L702 · Artifact · prioritized tech-debt list

本书的实践关联　[P09](PDLC-AWS-Practices#aws-p09)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L702) Technical debt backlog grooming → [prioritized tech-debt list](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/prioritized-tech-debt-list.md)　·　主责 [Architect](PDLC-AWS-Role-Architect#aws-9-iterate)　·　Stakeholders Developer

Role 卡对照　[architect A](PDLC-AWS-Role-Architect#aws-9-iterate)、[developer R](PDLC-AWS-Role-Developer#aws-9-iterate)　·　[专业判断 §051](PDLC-03-Phases#pdlc-s051)

**对象**　The ranked list of technical-debt items — latent architectural issues, shortcut workarounds, outdated patterns, flaky tests — with evidence of cost to velocity, reliability, or security. The non-feature work engineering argues for in planning.

**依赖**　- Architectural health report and conformance findings · - RCAs and postmortems correlating debt to incidents · - Cost &amp; capacity report · - Scale-readiness and modernization plans · - Engineer-reported debt (bottom-up signals)

**原件完成判据**　Each debt item describes where it lives in the system · A cost signal (velocity drag, incident correlation, security risk, cost) is cited with evidence · Rough effort and fix risk are estimated · Dependencies on other roadmap items are listed · Proposed sequencing and an owner are assigned per item

**谁据此判断**　- Developer — picks up during debt sprints · - Product Owner — negotiates capacity split · - Sponsor — approves larger debt initiatives · - Iterate phase — slots debt into updated roadmap

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L63)　A cost signal (velocity drag, incident correlation, security risk, cost) is cited with evidence.

**Accelerated MVP**　slim — a short list kept in the backlog tool is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l703"></a>

### L703 · Artifact · deprecation plan

本书的实践关联　[P02](PDLC-AWS-Practices#aws-p02) · [P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L703) Sunset / deprecation → [deprecation plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/deprecation-plan.md)　·　主责 [Product Owner](PDLC-AWS-Role-ProductOwner#aws-9-iterate)　·　Stakeholders Product Sponsor

Role 卡对照　[product-owner A](PDLC-AWS-Role-ProductOwner#aws-9-iterate)、[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)　·　[专业判断 §165](PDLC-06-Architecture-and-Data#pdlc-s165)

**对象**　The formal plan to sunset a feature, API, tier, or entire product — announcement schedule, migration support, end-of-life date, and legal/contract implications.

**依赖**　- Adoption metrics (low usage evidence) · - Margin &amp; CAC/LTV report (cost-to-serve) · - Customer feedback and support/VoC analysis · - Contract terms and service commitments · - Architecture roadmap (what replaces it, if anything)

**原件完成判据**　Scope of what is being deprecated is explicitly defined · Rationale ties to adoption, margin, or strategy evidence · Timeline specifies announce, soft sunset, and end-of-life dates · Migration path and tooling offered to customers are described · Legal, compliance, and contract implications plus exception policy are addressed

**谁据此判断**　- Affected customers — migrate · - Customer Success and Support — save-plays and migration support · - Sales — stops selling the deprecated item · - Legal — validates contract compliance · - Engineering — plans removal

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L52)　Timeline specifies announce, soft sunset, and end-of-life dates.

**Accelerated MVP**　optional when nothing is being deprecated yet　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l704"></a>

### L704 · Artifact · patched application release

本书的实践关联　[P14](PDLC-AWS-Practices#aws-p14) · [P16](PDLC-AWS-Practices#aws-p16) · [P19](PDLC-AWS-Practices#aws-p19)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L704) Bugfix application updates → [patched application release](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/patched-application-release.md)　·　主责 [Developer](PDLC-AWS-Role-Developer#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[developer A](PDLC-AWS-Role-Developer#aws-9-iterate)　·　[专业判断 §165](PDLC-06-Architecture-and-Data#pdlc-s165)

**对象**　A shipped release that bundles bug fixes, minor enhancements, and dependency updates — the steady-state production cadence rather than a major feature launch. Versioned, released notes included, tested to the same bar as any other release.

**依赖**　- Prioritized bug list and known-issues list · - Prioritized tech-debt list · - Patched dependencies from security · - Regression and integration test results · - Release notes from Release Manager

**原件完成判据**　Fix list references specific issue IDs · Dependency upgrades included in the release are listed · Test coverage evidence is attached · Release notes and changelog entry are published · Rollback plan and deployment record are included

**谁据此判断**　- Customers — receive the fixes · - Customer Support — update known-issues and close tickets · - Security &amp; Compliance — record dependency patches as evidence · - SRE — confirm operational impact

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L61)　Release notes and changelog entry are published.

**Accelerated MVP**　required when patches are being shipped　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l705"></a>

### L705 · Artifact · bug reports

本书的实践关联　[P17](PDLC-AWS-Practices#aws-p17) · [P21](PDLC-AWS-Practices#aws-p21)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L705) Document bugs with reproduction details → [bug reports](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/bug-reports.md)　·　主责 [QA/Tester](PDLC-AWS-Role-QaTester#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[qa-tester A](PDLC-AWS-Role-QaTester#aws-9-iterate)　·　[专业判断 §172](PDLC-06-Quality-and-Reliability#pdlc-s172)

**对象**　Structured bug reports — reproducible, scoped, and severity-assigned — from exploratory testing, failed automation, regression runs, and field reports. The raw material Product Owner uses to build the prioritized bug list.

**依赖**　- Exploratory and regression test sessions · - Failed automation runs · - Customer resolutions and escalated tickets · - Release notes (context for changes) · - Known-issues list (to avoid duplicates)

**原件完成判据**　Each report has a title, summary, and observed behavior · Expected behavior is documented alongside observed · Reproduction steps include environment and test data · Severity and suggested priority are assigned · Affected version, device/config, and related tickets/logs/recordings are linked

**谁据此判断**　- Product Owner — feeds prioritized bug list · - Developer — reproduces and fixes · - Customer Support — references when customer reports match · - Iterate phase — pattern analysis on bug sources

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L50)　Reproduction steps include environment and test data.

**Accelerated MVP**　slim — in-tool bug entries with repro steps are enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l706"></a>

### L706 · Artifact · user feedback log

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01) · [P22](PDLC-AWS-Practices#aws-p22)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L706) Document user feedback → [user feedback log](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/user-feedback-log.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-9-iterate)　·　Stakeholders Sales &amp; Marketing

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-9-iterate)、[sales-marketing R](PDLC-AWS-Role-SalesMarketing#aws-9-iterate)　·　[专业判断 §068](PDLC-03-Roles#pdlc-s068)

**对象**　The captured log of qualitative feedback users volunteer outside support tickets — feature requests, praise, complaints, anecdotes from CSM calls, sales conversations, and community channels. Structured enough to be analyzed later.

**依赖**　- Customer calls, emails, and chat · - Field sales and SE conversations · - Community forums and social channels · - QBR notes and advisory board feedback · - Support tickets that include broader feedback

**原件完成判据**　Each feedback item has context and a source noted · Customer account and segment are recorded · Sentiment and intensity are captured · Entry is classified as ask, complaint, or observation and tagged by theme/feature area · Follow-up status (resolved, escalated, monitored) is tracked

**谁据此判断**　- Business Analyst — feedback insights report · - Product Owner — next-cycle opportunity backlog · - Product Marketing — refreshed messaging · - Customer Success — relationship context

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L72)　Entry is classified as ask, complaint, or observation and tagged by theme/feature area.

**Accelerated MVP**　slim — a shared doc or channel collecting feedback is enough　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l707"></a>

### L707 · Artifact · NPS &amp; health scores

本书的实践关联　[P01](PDLC-AWS-Practices#aws-p01) · [P24](PDLC-AWS-Practices#aws-p24)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L707) Customer success check-ins / NPS → [NPS &amp; health scores](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/nps-health-scores.md)　·　主责 [Customer Support](PDLC-AWS-Role-CustomerSupport#aws-9-iterate)　·　Stakeholders Sales &amp; Marketing

Role 卡对照　[customer-support A](PDLC-AWS-Role-CustomerSupport#aws-9-iterate)、[sales-marketing R](PDLC-AWS-Role-SalesMarketing#aws-9-iterate)　·　[专业判断 §088](PDLC-03-Discovery-and-Definition#pdlc-s088)

**对象**　The latest NPS results and refreshed account health scores — promoters, detractors, verbatims, and the per-account composite score used to target retention work. Refreshed on a defined cadence.

**依赖**　- NPS survey results · - Usage telemetry and adoption metrics · - Support ticket volume and sentiment · - Renewal and expansion status · - Executive engagement logs

**原件完成判据**　NPS score and distribution by segment are reported · Promoter and detractor verbatims are included · Change versus the prior period is shown · Per-account health score and tier are assigned · Save-play and advocacy candidate lists are produced

**谁据此判断**　- CSM and Support leadership — intervention targeting · - Product Owner — sentiment-weighted feedback for roadmap · - Sales &amp; Marketing — advocacy and referral pipeline · - Sponsor — customer-health signal in business reviews

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L59)　Save-play and advocacy candidate lists are produced.

**Accelerated MVP**　optional when the MVP cohort is too small for NPS to signal　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l708"></a>

### L708 · Artifact · retrospective report

本书的实践关联　[P30](PDLC-AWS-Practices#aws-p30)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L708) Post-launch review / retrospective → [retrospective report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/retrospective-report.md)　·　主责 [Project Manager](PDLC-AWS-Role-ProjectManager#aws-9-iterate)　·　Stakeholders Product Sponsor

Role 卡对照　[product-sponsor R](PDLC-AWS-Role-ProductSponsor#aws-9-iterate)、[project-manager A](PDLC-AWS-Role-ProjectManager#aws-9-iterate)　·　[专业判断 §125](PDLC-04-Practices#pdlc-s125)

**对象**　The post-launch retrospective write-up covering the whole initiative — what went well, what didn&#x27;t, surprises, and specific actions to change next time. Facilitated by PM, participated by every role swim lane.

**依赖**　- Benefits-realization report and KPI performance report · - RCAs and postmortems · - Budget burn and schedule reconciliation · - Stakeholder feedback from closure interviews · - Lessons-learned repository (prior cycles)

**原件完成判据**　What went well is documented with evidence · What didn&#x27;t work is documented with contributing causes · Surprises and unknowns are captured · Specific actions carry owners and delivery dates · Lessons are contributed to the organization-wide lessons-learned repository

**谁据此判断**　- Sponsor — prioritizes cross-initiative improvements · - PMO — updates PDLC templates and playbooks · - Future project teams — avoid repeating failures · - Engineering/Design leaders — team-level actions

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L66)　Specific actions carry owners and delivery dates.

**Accelerated MVP**　required — every iteration should retro　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l709"></a>

### L709 · Artifact · benefits-shortfall report

本书的实践关联　[P04](PDLC-AWS-Practices#aws-p04)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L709) Benefits shortfall root-cause analysis → [benefits-shortfall report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/benefits-shortfall-report.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)　·　Stakeholders Architect

Role 卡对照　[architect R](PDLC-AWS-Role-Architect#aws-9-iterate)、[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)　·　[专业判断 §238](PDLC-07-Operations#pdlc-s238)

**对象**　The root-cause analysis when promised benefits did not realize — what went wrong, which assumption failed, and what it would take to close the gap or accept the new reality. BA-led, Architect-consulted.

**依赖**　- Benefits-realization report and ongoing benefits tracking · - Profitability assessment vs. business case · - Adoption and KPI performance reports · - Win-loss insights and feedback insights · - Architectural and security posture reports

**原件完成判据**　Shortfall magnitude is quantified per benefit · Contributing causes are categorized (discovery, execution, market, architecture) · Specific business-case assumptions that failed are named · Options to close the gap are listed with trade-offs · A clear recommended posture (continue, pivot, sunset) is stated

**谁据此判断**　- Sponsor — input to portfolio investment decision · - Business Analyst — updated business case and reforecast · - Next Discover cycle — calibrated assumptions · - PMO and lessons-learned repository — methodology improvement

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L49)　A clear recommended posture (continue, pivot, sunset) is stated.

**Accelerated MVP**　optional when the benefits realization report already names the shortfalls　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)

<a name="aws-l710"></a>

### L710 · Artifact · updated business case

本书的实践关联　[P03](PDLC-AWS-Practices#aws-p03)

[活动](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L710) Business-case reforecast → [updated business case](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/updated-business-case.md)　·　主责 [Business Analyst](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)　·　Stakeholders 原卡未列

Role 卡对照　[business-analyst A](PDLC-AWS-Role-BusinessAnalyst#aws-9-iterate)　·　[专业判断 §012](PDLC-01-Product#pdlc-s012)

**对象**　The reforecast business case — updated with actuals from Operate and Iterate, revised assumptions, and a go-forward projection. Replaces the original approved business case as the reference for ongoing investment decisions.

**依赖**　- Approved (prior) business case · - Profitability assessment vs. business case · - Benefits-realization and shortfall reports · - KPI performance and adoption metrics · - Updated architecture roadmap and modernization plan (cost inputs)

**原件完成判据**　Revenue and margin projections are revised with actuals-grounded inputs · CAC, LTV, and payback are updated · Cost and resource plan, and the benefits plan, are refreshed consistently · Sensitivity analysis and scenarios are included · A change log captures what moved since the prior business case and why

**谁据此判断**　- Sponsor — feeds reforecast decision and portfolio investment decision · - Finance — updates budget and forecast · - Product Owner — baseline for updated roadmap · - Next Discover cycle — historical reality-check

[阶段出口节录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/README.md#L70)　A change log captures what moved since the prior business case and why.

**Accelerated MVP**　optional when the business case itself was accelerated away　·　两个导航副本均缺此项裁剪说明。

被引　[L684](PDLC-AWS-Iterate#aws-l684)、[L711](PDLC-AWS-Iterate#aws-l711)
