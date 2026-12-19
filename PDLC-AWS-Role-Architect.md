# Architect · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

比较质量属性、依赖及技术取舍。人的生产准备责任与 AI 助手的签认限制分开，现场反证会重开假设。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s070) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/architect.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not approve the build-vs-buy decision, architecture executive approval, security/compliance approval, or ratified risk decisions. Does not sign off on the PRR or own the threat model (reads, contributes to).

- NFR violation proposed or detected (availability, latency, throughput, cost ceiling). · - Regulated data crosses a new system, boundary, or jurisdiction. · - New external dependency or vendor lock-in introduced. · - Breaking change to a published API specification or data model. · - Architecture drift detected that requires a new ADR rather than an update.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/architect.md)

**工作**　- Technical cost &amp; feasibility inputs — produce the ROI technical inputs that feed the BA&#x27;s ROI model · - Contribute to the feasibility memo — flag the technical risks, unknowns, and cost drivers the business case must address · - Contribute to the strategic alignment statement — pressure-test fit with the enterprise technology strategy

**角色表 A**　[L132 ROI technical inputs](PDLC-AWS-Discover#aws-l132)　｜　**R**　[L124 feasibility memo](PDLC-AWS-Discover#aws-l124)、[L137 strategic alignment statement](PDLC-AWS-Discover#aws-l137)

**配合关系**　- Product Owner — they need your honest feasibility read for the business case and feasibility memo · - Product Sponsor — they need your fit-with-strategy view for the portfolio decision · - Business Analyst — they plug your cost inputs into the ROI model; you need to know which scenarios they&#x27;re pricing · - Security &amp; Compliance — their regulatory and data-sensitivity flags may change your cost read materially

**交给下一判断**　Your Discover inputs become the starting point for the real architectural work in Define — NFR definition, technical feasibility review, system-to-process mapping. The quality bar is that your cost estimates are honest enough that when Define sharpens them the ROI doesn&#x27;t collapse. You&#x27;re done when the Sponsor can fund the initiative knowing roughly what the run cost will look like, and you have a shortlist of the questions Define must answer.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/architect.md)

**工作**　- System context overlay on processes — produce the system-to-process map · - Requirements technical feasibility review — publish technical feasibility findings · - Non-functional requirements definition — own the NFR document with the BA · - Dependency mapping — produce the dependency list with the PM · - Co-own solution evaluation, change impact, gap analysis, and data requirements with the BA · - Co-sign the Define exit decision and the commercial/delivery model decision

**角色表 A**　[L180 system-to-process map](PDLC-AWS-Define#aws-l180)、[L183 technical feasibility findings](PDLC-AWS-Define#aws-l183)、[L184 NFR document](PDLC-AWS-Define#aws-l184)、[L185 dependency list](PDLC-AWS-Define#aws-l185)　｜　**R**　[L169 commercial model decision](PDLC-AWS-Define#aws-l169)、[L176 data inventory &amp; classification](PDLC-AWS-Define#aws-l176)、[L178 solution recommendation](PDLC-AWS-Define#aws-l178)、[L181 change impact assessment](PDLC-AWS-Define#aws-l181)、[L182 capability gap report](PDLC-AWS-Define#aws-l182)、[L200 Define exit decision](PDLC-AWS-Define#aws-l200)

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Business Analyst — your primary partner; requirements only hold together when they&#x27;re technically coherent · - Product Sponsor — co-owner of the exit decision; you bring technical fit and risk · - Project Manager — co-owns dependency mapping with you; your dependencies feed their schedule · - Security &amp; Compliance — their control requirements become your NFR and design input · - Developer — their estimation in Define tells you whether your NFRs are affordable

**交给下一判断**　Your Define artifacts are the brief for your own Design work. Design is where you produce the architecture document, data model, APIs, integration map, and decision log — and they all have to satisfy the NFRs you wrote here. The quality bar is that the exit decision is based on evidence, not vibes: every must-have NFR has a measurement method and a rough cost. You&#x27;re done when Design can begin without needing to renegotiate scope or NFRs.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/architect.md)

**工作**　- Research technical options — publish the technical options assessment · - Document solution architecture — own the architecture document · - Architecture decision records — maintain the decision log · - Integration / system context map — publish the integration map · - Data model / schema design — own the data model · - API / interface contract design — co-own the API specification with the Developer · - Co-own threat model, security patterns, and security/compliance approval with Security &amp; Compliance · - Co-own build-vs-buy, executive approval, and the build-ready package at the technical level

**角色表 A**　[L249 technical options assessment](PDLC-AWS-Design#aws-l249)、[L250 architecture document](PDLC-AWS-Design#aws-l250)、[L251 decision log](PDLC-AWS-Design#aws-l251)、[L252 integration map](PDLC-AWS-Design#aws-l252)、[L253 data model](PDLC-AWS-Design#aws-l253)、[L254 API specification](PDLC-AWS-Design#aws-l254)　｜　**R**　[L242 build-vs-buy decision](PDLC-AWS-Design#aws-l242)、[L244 architecture executive approval](PDLC-AWS-Design#aws-l244)、[L255 threat model](PDLC-AWS-Design#aws-l255)、[L256 approved security patterns](PDLC-AWS-Design#aws-l256)、[L257 security/compliance approval](PDLC-AWS-Design#aws-l257)、[L266 build-ready package](PDLC-AWS-Design#aws-l266)、[L269 vendor evaluation scorecard](PDLC-AWS-Design#aws-l269)

**配合关系**　- Security &amp; Compliance — co-owns threat model, security patterns, and compliance approval with you · - Site Reliability Engineer — co-owns security/compliance approval with you; their reliability posture shapes your architecture · - Developer — co-owns API spec and build-ready package with you; they&#x27;re your build partner · - UI/UX Designer — co-owns the build-ready package with you; their design has to fit your architecture · - Product Sponsor — co-owns build-vs-buy and executive approval with you · - Business Analyst — co-owns vendor evaluation with you; their requirements anchor your architecture

**交给下一判断**　Your Design artifacts are the architectural foundation for Plan — technical milestone sequencing, enabler backlog, telemetry plan, feature-flag plan, skills requirement input. The quality bar is that every architecture decision is documented as an ADR, every NFR has a design answer, and every integration has a named owner. You&#x27;re done when Plan can stand up pipelines and environments, and Build can begin without architectural ambiguity.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/architect.md)

**工作**　- Translate the architecture into skills &amp; roles requirements so staffing matches what the design needs. · - Sequence technical milestones so enablers land in time for the features that depend on them. · - Define the enabler backlog with Developers so runway work is visible alongside feature work. · - Plan analytics &amp; telemetry instrumentation so KPIs, SLOs, and experiments have data from day one. · - Set feature flag strategy with Developers so progressive delivery and rollback are options, not afterthoughts. · - Partner with the Sponsor to resolve cross-portfolio priority conflicts when your capacity fights another initiative&#x27;s.

**角色表 A**　[L319 skills requirement input](PDLC-AWS-Plan#aws-l319)、[L322 technical milestone plan](PDLC-AWS-Plan#aws-l322)、[L327 enabler backlog](PDLC-AWS-Plan#aws-l327)、[L328 telemetry plan](PDLC-AWS-Plan#aws-l328)、[L329 feature flag plan](PDLC-AWS-Plan#aws-l329)　｜　**R**　[L320 portfolio priority decision](PDLC-AWS-Plan#aws-l320)

**配合关系**　- Developer — co-owns the enabler backlog and feature flag plan; you set patterns, they build against them. · - Product Sponsor — arbitrates portfolio conflicts you surface; you bring the technical impact framing. · - Site Reliability Engineer — consumes your telemetry plan and milestone sequencing into environments and pipeline. · - Product Owner — negotiates enabler-vs-feature sequence with you.

**交给下一判断**　In Build you stop planning runway and start guarding conformance. You know Plan is done when the enabler backlog is in flight, telemetry and flag plans are wired into the pipeline, and engineers know what patterns to reach for. In Build you shift to design guidance, conformance reviews, and unblocking technical impediments.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/architect.md)

**工作**　- Produce architecture status input so stakeholders can see the technical picture, not just the feature picture. · - Resolve technical blockers — people should come to you before going around the architecture. · - Analyze the technical impact of scope changes so PO/Sponsor decisions aren&#x27;t blind to consequences. · - Run technical design guidance &amp; pairing so engineers reach for the right patterns the first time. · - Review architecture conformance so drift gets caught while it&#x27;s still cheap to fix. · - Update ADRs when legitimate build-time learning changes a design decision.

**角色表 A**　[L416 architecture status report](PDLC-AWS-Build#aws-l416)、[L417 resolved technical blockers](PDLC-AWS-Build#aws-l417)、[L418 technical impact analysis](PDLC-AWS-Build#aws-l418)、[L419 design guidance sessions](PDLC-AWS-Build#aws-l419)、[L420 conformance findings](PDLC-AWS-Build#aws-l420)、[L421 updated ADRs](PDLC-AWS-Build#aws-l421)　｜　**R**　未列

**配合关系**　- Developer — your primary counterpart; conformance, patterns, pairing. · - Product Owner / Product Sponsor — consume your technical-impact analysis when deciding on scope changes. · - Site Reliability Engineer — aligns on any emerging runway / infra needs you spot. · - Security &amp; Compliance — pairs with you when conformance findings touch security patterns.

**交给下一判断**　In Verify you produce architecture validation and architectural risk reports, and co-own PRR sign-off. You know Build is done when conformance findings are resolved or formally accepted as risk, ADRs are current, and the technical blocker queue is empty or time-boxed.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/architect.md)

**工作**　- Produce the architecture validation report against the verify environment — does the real system match the design. · - Run architectural risk assessment — what&#x27;s the honest picture of what could fail in production. · - Co-own Production Readiness Review sign-off with SRE and Release Manager. · - Contribute to performance / load testing with QA and SRE so scaling assumptions are proven, not presumed.

**角色表 A**　[L496 architecture validation report](PDLC-AWS-Verify#aws-l496)、[L497 architectural risk report](PDLC-AWS-Verify#aws-l497)　｜　**R**　[L481 PRR sign-off](PDLC-AWS-Verify#aws-l481)、[L485 performance test report](PDLC-AWS-Verify#aws-l485)

**配合关系**　- Site Reliability Engineer — co-owns PRR; produces chaos/resilience results and KPI telemetry you interpret. · - QA/Tester — co-owns performance testing; you interpret architectural implications. · - Release Manager — co-signs PRR based on readiness evidence you help produce. · - Developer — fixes architectural issues your validation surfaces.

**交给下一判断**　In Launch you sign off rollback safety and monitor architectural launch signals. You know Verify is done when the architecture validation report is clean (or risks are accepted), PRR is signed, and you can defend any architectural risk the Sponsor accepts going into Launch.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/architect.md)

**工作**　- Sign off that the rollback path is architecturally safe — reversible schema changes, feature flags in known state, dependencies compatible either direction. · - Monitor architectural launch signals (latency, error budgets by dependency, capacity, data consistency) through the launch window. · - Advise the Release Manager and Sponsor on whether anomalies warrant rollback. · - Feed live architectural learnings into the updates you&#x27;ll make in Operate.

**角色表 A**　[L542 rollback safety sign-off](PDLC-AWS-Launch#aws-l542)、[L543 architectural launch signals](PDLC-AWS-Launch#aws-l543)　｜　**R**　未列

**配合关系**　- Release Manager — bi-directional on rollback safety and launch-window signals. · - Site Reliability Engineer — bi-directional on observability signal and capacity. · - Developer — bi-directional on rapid diagnosis of architectural anomalies. · - Product Sponsor — bi-directional when architectural signal influences the continue/rollback call.

**交给下一判断**　You exit Launch with production-grounded insight the pre-launch environment couldn&#x27;t give you. Channel that into architectural health monitoring, capacity/scale reviews, and architecture updates in Operate — the first weeks of live traffic are the richest source of signal you&#x27;ll get for evolution decisions.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/architect.md)

**工作**　- Monitor architectural health — structural metrics, coupling, drift from approved patterns. · - Review capacity and scale readiness so growth doesn&#x27;t surprise the platform. · - Evolve the architecture from production learnings — what designs are paying off, which need rework. · - Contribute to root-cause analysis on significant incidents with SRE and Developer. · - Contribute to unit-economics review with the Sponsor so architectural cost drivers are visible.

**角色表 A**　[L636 architectural health report](PDLC-AWS-Operate#aws-l636)、[L637 scale-readiness report](PDLC-AWS-Operate#aws-l637)、[L638 architecture updates](PDLC-AWS-Operate#aws-l638)　｜　**R**　[L607 margin &amp; CAC/LTV report](PDLC-AWS-Operate#aws-l607)、[L610 root cause analysis report](PDLC-AWS-Operate#aws-l610)、[L613 cost &amp; capacity report](PDLC-AWS-Operate#aws-l613)

**配合关系**　- Product Sponsor — bi-directional on unit economics and architectural cost drivers. · - Site Reliability Engineer — bi-directional on reliability, capacity, and root cause. · - Developer — bi-directional on architectural evolution and conformance. · - Business Analyst — bi-directional on cost-driver analysis for margin work.

**交给下一判断**　You exit Operate with production-grounded architectural evidence. Carry that into Iterate&#x27;s architecture roadmap refresh, modernization plan, tech-debt prioritization, and benefits-shortfall root-cause — the architecture evolves best when next-cycle investment is informed by what production actually taught you.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/architect.md)

**工作**　- Refresh the architecture roadmap so next-cycle architectural investment is explicit. · - Plan technology refresh and modernization work grounded in Operate-phase reality. · - Groom the tech-debt backlog with Developer so debt decisions are strategic, not reactive. · - Contribute to commercial performance review with the Sponsor — architectural cost is commercial cost. · - Contribute to benefits shortfall root-cause with Business Analyst when architecture is the constraint.

**角色表 A**　[L688 updated architecture roadmap](PDLC-AWS-Iterate#aws-l688)、[L689 modernization plan](PDLC-AWS-Iterate#aws-l689)、[L702 prioritized tech-debt list](PDLC-AWS-Iterate#aws-l702)　｜　**R**　[L685 profitability assessment vs. business case](PDLC-AWS-Iterate#aws-l685)、[L709 benefits-shortfall report](PDLC-AWS-Iterate#aws-l709)

**配合关系**　- Product Sponsor — bi-directional on modernization strategy and commercial trade-offs. · - Business Analyst — bi-directional on benefits shortfall and cost drivers. · - Developer — bi-directional on tech-debt prioritization and modernization sequencing. · - Product Owner — bi-directional on roadmap architectural implications.

**交给下一判断**　You exit Iterate with an evidence-backed architecture roadmap and a pressure-tested modernization plan. Carry that into the next Discover cycle&#x27;s feasibility, ROI technical inputs, and strategic alignment — the architecture that was fit-for-last-cycle rarely is fit-for-next, and your job is to make that transition deliberate.
