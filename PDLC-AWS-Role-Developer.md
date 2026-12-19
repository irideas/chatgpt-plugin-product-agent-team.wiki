# Developer · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

在确切配置中形成能组合的实现。缺少真实依赖时要保留模拟的限度，合并并非增量获接收。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s071) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/developer.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not own the API specification, data model, or architecture document — reads and contributes. Does not approve the security/compliance approval, the PRR sign-off, or the go/no-go decision. Does not merge code that fails policy gates (test, SAST, lint, reviewer).

- No approved design artifact linked to the work item. · - Security-sensitive code path touched (authn/authz, crypto, PII, payment, regulated data). · - Breaking change to a published API specification or data model. · - Production database migration proposed. · - Acceptance-criteria ambiguity detected during implementation.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/developer.md)

**工作**　- Stay aware of the opportunity — skim the opportunity brief and vision statement if they cross your team&#x27;s space · - Be reachable for the Architect — if a throwaway prototype or rough estimate would materially improve the feasibility memo or ROI technical inputs, you may be asked

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Architect — your only real touchpoint in Discover; they may pull you in for a quick feasibility spike

**交给下一判断**　Nothing you produce is a hard handoff into Define, but you should expect to be pulled in for estimation as soon as Define opens. The quality bar is awareness — when the team asks you to size work in Define, you already have enough context to do it well. You&#x27;re done when you know what&#x27;s coming and can start fast if Discover gets a go.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/developer.md)

**工作**　- Estimation / sizing — produce the effort estimates with the Project Manager · - Read the requirements document, testable acceptance criteria, and NFR document carefully — challenge anything unsizable · - Flag missing enablers, unknown integrations, and risky NFRs early so they surface in Architect&#x27;s feasibility findings

**角色表 A**　[L191 effort estimates](PDLC-AWS-Define#aws-l191)　｜　**R**　未列

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Project Manager — co-owns estimation with you; their schedule rides on your numbers · - Business Analyst — you size their requirements; ambiguity becomes your risk · - Architect — their NFRs and technical feasibility findings shape the scope you&#x27;re estimating · - QA/Tester — their acceptance criteria and test plan hooks inform the work you estimate

**交给下一判断**　In Design you partner with the Architect on API specs and sign off on the build-ready package. Your Define estimates are what Plan baselines against and what you&#x27;ll be held to. The quality bar is that your estimates have honest confidence intervals and that every unknown is flagged rather than guessed. You&#x27;re done when the PM has a schedule that stands up to Sponsor scrutiny and you know what you&#x27;ll be building.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/developer.md)

**工作**　- Co-own the API specification with the Architect — the contracts you&#x27;ll implement · - Co-own the build-ready package with the Architect and UI/UX Designer — the handoff you&#x27;ll pick up in Build · - Review the architecture document, data model, and integration map — flag anything unbuildable · - Challenge the design specs and prototypes on buildability, performance, and maintainability

**角色表 A**　未列　｜　**R**　[L254 API specification](PDLC-AWS-Design#aws-l254)、[L266 build-ready package](PDLC-AWS-Design#aws-l266)

**配合关系**　- Architect — your primary partner on API spec and build-ready package · - UI/UX Designer — their design specs and prototype have to be translatable into code · - QA/Tester — their design-aligned test designs are what you&#x27;ll be testing against

**交给下一判断**　Plan is where you co-own the feature flag plan, enabler backlog, and CI/CD pipeline — and then Build is where you deliver. The quality bar in Design is that when you see the build-ready package, you can estimate it and start implementation without re-opening design questions. You&#x27;re done when you&#x27;ve signed the build-ready package knowing it&#x27;s buildable and when Plan can decompose it into work items cleanly.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/developer.md)

**工作**　- Co-own the CI/CD pipeline with SRE — you&#x27;ll be living in it, so build it for fast feedback and loud failures. · - Co-own the enabler backlog with the Architect so technical runway work is visible and sequenced. · - Co-own the feature flag strategy with the Architect so progressive delivery is the default pattern. · - Review decomposed work items for buildability and flag ambiguity back to PO/BA before Build starts. · - Dry-run the pipeline on a throwaway change to validate scanning, lint, test, and deploy stages.

**角色表 A**　未列　｜　**R**　[L327 enabler backlog](PDLC-AWS-Plan#aws-l327)、[L329 feature flag plan](PDLC-AWS-Plan#aws-l329)、[L331 working CI/CD pipeline](PDLC-AWS-Plan#aws-l331)

**配合关系**　- Site Reliability Engineer — builds the pipeline with you. · - Architect — hands you patterns, enabler sequencing, and flag strategy; you feedback what&#x27;s buildable. · - Product Owner / Business Analyst — you flag work-item ambiguity back to them before Build. · - QA/Tester — you align on how tests run in the pipeline so integration testing works from sprint one. · - Security &amp; Compliance — you confirm scanning gates are failing loud enough and fast enough.

**交给下一判断**　In Build you become the primary producer — feature code, code review, merges, static analysis, telemetry, inline docs, all flowing through the pipeline you helped stand up. You know Plan is done when you can push a test commit through the full pipeline green, enablers are in flight, and you understand the patterns and flags you&#x27;re expected to use.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/developer.md)

**工作**　- Review and code work items so backlog items become implemented software. · - Develop new features against the approved design and architecture. · - Review code with peers and Security &amp; Compliance so no merge is a surprise. · - Merge code into main so integration stays continuous. · - Run static analysis / linting so style and obvious defects are caught pre-review. · - Implement telemetry per the plan so the product is observable from day one. · - Produce inline and API documentation as code — auto-generated where possible. · - Raise requirements questions and impediments with QA/Tester so ambiguity doesn&#x27;t get coded in. · - Co-own integration testing with QA/Tester. · - Participate in security scanning triage with Security &amp; Compliance.

**角色表 A**　[L403 implemented workitems](PDLC-AWS-Build#aws-l403)、[L404 feature code](PDLC-AWS-Build#aws-l404)、[L405 reviewed code](PDLC-AWS-Build#aws-l405)、[L406 merged code in main branch](PDLC-AWS-Build#aws-l406)、[L407 lint/static-analysis report](PDLC-AWS-Build#aws-l407)、[L408 instrumented code](PDLC-AWS-Build#aws-l408)、[L409 generated API docs](PDLC-AWS-Build#aws-l409)、[L415 requirements questions log](PDLC-AWS-Build#aws-l415)　｜　**R**　[L400 vulnerability scan report](PDLC-AWS-Build#aws-l400)、[L411 integration test results](PDLC-AWS-Build#aws-l411)

补查 [L402 MVP](PDLC-AWS-Build#aws-l402)。对象原卡与活动总表保留此件，角色表未将其列为 A/R。

**配合关系**　- QA/Tester — integration testing partner; your primary counterpart on quality. · - Security &amp; Compliance — code review on security-sensitive changes; vulnerability triage. · - Architect — design guidance, conformance findings, pattern coaching. · - Business Analyst — answers requirements questions you raise. · - UI/UX Designer — answers design-spec clarifications. · - Site Reliability Engineer — keeps your pipeline fast and green.

**交给下一判断**　In Verify you co-own data migration dress rehearsal with SRE, support UAT defect triage with QA, and help verify KPI telemetry with SRE. You know Build is done when code meets the Definition of Done, integration tests are green, no requirements question is open, and the instrumented feature is visible in staging telemetry.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/developer.md)

**工作**　- Co-rehearse data migration with SRE — prove the migration runbook works on real-shaped data. · - Triage UAT defects with QA/Tester — decide what to fix, what to defer, what to document as known. · - Co-verify KPI telemetry with SRE so dashboards at Launch will show the right signals. · - Stay available for fast bugfixing as performance, security, and accessibility testing surface defects.

**角色表 A**　[L480 migration runbook validation](PDLC-AWS-Verify#aws-l480)　｜　**R**　[L493 triaged UAT defects](PDLC-AWS-Verify#aws-l493)、[L495 verified KPI telemetry](PDLC-AWS-Verify#aws-l495)

**配合关系**　- Site Reliability Engineer — co-rehearses migrations; co-verifies KPI telemetry. · - QA/Tester — co-owns defect triage; your primary counterpart for test-driven fixes. · - Security &amp; Compliance — fix pen-test findings you own. · - UI/UX Designer — fix visual-fidelity drift surfaced by their report.

**交给下一判断**　In Launch you create demo assets and wire KPI events into dashboards with SRE. You know Verify is done when migration is rehearsed clean, KPI telemetry is verified, and the UAT defect queue is at acceptable-known-issue level or cleared.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/developer.md)

**工作**　- Create sample data and demos so Sales and Support can show the product credibly on day one. · - Wire KPI events into the dashboard with the Site Reliability Engineer so telemetry is live and accurate. · - Stand by the hypercare war room for rapid diagnosis and fixes. · - Capture defects and anomalies encountered during launch for triage into Iterate.

**角色表 A**　[L561 demo assets](PDLC-AWS-Launch#aws-l561)　｜　**R**　[L563 connected KPI data pipeline](PDLC-AWS-Launch#aws-l563)

**配合关系**　- Site Reliability Engineer — bi-directional on KPI pipeline wiring and war-room response. · - Sales &amp; Marketing — bi-directional on demo assets and field enablement. · - QA/Tester — bi-directional on production smoke tests and hypercare defect triage. · - Architect — bi-directional on architectural signal and rapid fix design.

**交给下一判断**　You exit Launch with a stabilized product and live signal telling you what users actually do. Carry that into Operate&#x27;s incident response, root-cause analysis, security patching, and bug-fix cycles — the operate-what-you-build loop starts the moment customers are real.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/developer.md)

**工作**　- Investigate production errors with Site Reliability Engineer and drive fixes back into main. · - Contribute to root cause analysis so fixes address systemic issues, not just symptoms. · - Drive security patching with Security &amp; Compliance and Site Reliability Engineer. · - Work the prioritized prod issue log so production issues don&#x27;t rot. · - Keep telemetry, logs, and observability honest enough that incidents resolve fast.

**角色表 A**　未列　｜　**R**　[L610 root cause analysis report](PDLC-AWS-Operate#aws-l610)、[L616 patched dependencies](PDLC-AWS-Operate#aws-l616)

**配合关系**　- Site Reliability Engineer — bi-directional on incidents, RCA, and production fixes. · - Security &amp; Compliance — bi-directional on patching and vulnerability remediation. · - Architect — bi-directional on architectural fixes and conformance. · - QA/Tester — bi-directional on regression signal when fixes ship.

**交给下一判断**　You exit Operate with a backlog of real production lessons — what breaks, what&#x27;s expensive, what needs refactoring. Carry that into Iterate&#x27;s tech-debt grooming, bug-fix cycles, and A/B experimentation — Operate gives you the evidence; Iterate gives you the room to act on it.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/developer.md)

**工作**　- Ship bug-fix application updates so the quality backlog actually drains. · - Run A/B tests and experiments with Product Owner to validate hypotheses. · - Groom the tech-debt backlog with Architect so debt decisions are intentional. · - Feed code-level lessons into the next cycle&#x27;s backlog and design decisions.

**角色表 A**　[L704 patched application release](PDLC-AWS-Iterate#aws-l704)　｜　**R**　[L697 experiment results](PDLC-AWS-Iterate#aws-l697)、[L702 prioritized tech-debt list](PDLC-AWS-Iterate#aws-l702)

**配合关系**　- Product Owner — bi-directional on experiments and bug-fix sequencing. · - Architect — bi-directional on tech-debt and modernization prioritization. · - QA/Tester — bi-directional on bug-report quality and fix verification. · - Site Reliability Engineer — bi-directional on reliability-debt lessons.

**交给下一判断**　You exit Iterate with a cycle&#x27;s worth of code-level evidence — what broke, what paid off, what needs rework. Carry that into the next Discover cycle&#x27;s feasibility memo and early technical inputs — the operate-what-you-build loop is how engineering signal compounds into sharper hypotheses next time around.
