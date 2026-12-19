# QA / Tester · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

按风险辨认可推翻要求的证据。组织用户验收、汇总结果和用户本人签认互有依赖，不能代签。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s072) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/qa-tester.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not own the UAT/beta sign-off outside of aggregating evidence — the human tester signs. Does not set SLOs or approve the PRR sign-off. Does not approve the security test report (Security-owned) or resilience test results (SRE-owned) — contributes evidence.

- Test reveals production data corruption risk, PII leak, or security regression. · - Coverage gap detected in a regulated or safety-critical path. · - Regression suite unstable (flake rate) above the team&#x27;s trust threshold. · - Acceptance-criteria ambiguity detected during test design. · - Performance or accessibility threshold breached in an SLA-bound workflow.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/qa-tester.md)

**工作**　- Stay aware of the opportunity — skim the opportunity brief, validated problem statement, and regulatory risk flag as they form · - Note early risk signals — regulated data, high-stakes workflows, or novel technology choices will shape your Define-phase test strategy

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Business Analyst — you&#x27;ll be their partner in Define; start tracking their research so requirements-to-tests tracing isn&#x27;t a cold start · - Security &amp; Compliance — their regulatory and data flags will drive your security test partnership in later phases

**交给下一判断**　Nothing you produce is a hard handoff into Define, but as soon as requirements start to take shape you&#x27;ll be pairing on acceptance criteria and mapping tests to requirements. The quality bar is that you arrive in Define already thinking about risk-based coverage rather than volume. You&#x27;re done when you know the shape of the bet well enough to propose a testing posture on day one of Define.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/qa-tester.md)

**工作**　- Map test cases to requirements — own the test-to-requirement coverage map · - Pair with the BA on testable acceptance criteria — push back on untestable language · - Pair with Security &amp; Compliance on the control-to-test coverage map — every control becomes a test

**角色表 A**　[L192 test-to-requirement coverage map](PDLC-AWS-Define#aws-l192)　｜　**R**　[L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175)、[L188 control-to-test coverage map](PDLC-AWS-Define#aws-l188)

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Business Analyst — primary partner; requirements without testable acceptance criteria get kicked back · - Security &amp; Compliance — partners on mapping controls to tests · - Developer — their sizing picks up testing effort; you want them in the loop on how big test automation will be · - Product Owner — consumes your coverage view into MVP scope confidence

**交给下一判断**　In Design you&#x27;ll update test designs against the approved design, and by the time you get there the traceability you&#x27;re setting up now becomes what you update. The quality bar is that every approved requirement has at least one planned test and no control is orphaned. You&#x27;re done when a risk-based test strategy is sketch-able from your coverage maps, and when the BA&#x27;s approved requirements don&#x27;t include untestable &quot;shoulds&quot;.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/qa-tester.md)

**工作**　- Update test designs against approved design — produce the design-aligned test designs · - Read the design specification, API specification, data model, and threat model — update tests accordingly · - Keep the test-to-requirement traceability current against the BA&#x27;s updated traceability matrix

**角色表 A**　[L272 design-aligned test designs](PDLC-AWS-Design#aws-l272)　｜　**R**　未列

**配合关系**　- UI/UX Designer — their design specs, prototypes, and usability findings shape your UI test coverage · - Architect — their API spec and data model are your API and data-test substrate · - Security &amp; Compliance — their threat model and approved patterns drive your security test design · - Business Analyst — consumes your coverage back into the updated traceability matrix · - Developer — partner on what&#x27;s automatable vs. what needs exploratory coverage

**交给下一判断**　Your design-aligned test designs are the starting point for the Plan-phase test plan you&#x27;ll own there, and for the security test plan you&#x27;ll co-author with Security. The quality bar is that when Build starts, the team can write tests directly from your designs. You&#x27;re done when every element of the approved design has planned coverage and the BA&#x27;s traceability matrix lights up end-to-end.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/qa-tester.md)

**工作**　- Author the test strategy — scope, approach, environments, tooling, automation boundary, entry/exit criteria. · - Contribute to the security test plan with Security &amp; Compliance so threat-model-derived cases are covered. · - Align with Developers on how automated tests run in the CI/CD pipeline so integration testing is cheap from day one. · - Confirm traceability from requirements → acceptance criteria → tests is intact as decomposition happens.

**角色表 A**　[L339 test plan](PDLC-AWS-Plan#aws-l339)　｜　**R**　[L340 security test plan](PDLC-AWS-Plan#aws-l340)

**配合关系**　- Security &amp; Compliance — co-owns the security test plan; you integrate their cases into your overall strategy. · - Business Analyst — hands you testable acceptance criteria; you keep traceability intact. · - Developer — you agree on test harness, fixtures, and integration test boundaries in the pipeline. · - Site Reliability Engineer — you align on how tests run in the CI/CD pipeline and which environments you need.

**交给下一判断**　In Build you become a producer — automated test suites, integration testing with Developers, and a live requirements questions log. You know Plan is done when the test plan is signed, the automation harness runs in the pipeline, and every acceptance criterion has a test mapped to it. In Verify you&#x27;ll run the heavy artillery: UAT, performance, regression, accessibility.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/qa-tester.md)

**工作**　- Develop automated tests per the test plan — unit, integration, end-to-end where it pays for itself. · - Run integration testing with Developers continuously, not at the end. · - Keep traceability from acceptance criteria to test case to result intact. · - Raise requirements questions and impediments jointly with Developers so ambiguity gets resolved, not coded around. · - Prepare Verify-phase test scaffolding — performance harnesses, regression baselines, accessibility tooling.

**角色表 A**　[L410 automated test suite](PDLC-AWS-Build#aws-l410)、[L411 integration test results](PDLC-AWS-Build#aws-l411)　｜　**R**　[L415 requirements questions log](PDLC-AWS-Build#aws-l415)

**配合关系**　- Developer — primary counterpart; integration testing, requirements questions, test harness. · - Business Analyst — resolves requirements questions so acceptance criteria stay testable. · - Security &amp; Compliance — aligns on what security testing lives in Build vs. Verify. · - Site Reliability Engineer — keeps your test infra stable in the pipeline.

**交给下一判断**　Verify is your heavy phase — readiness assessment, UAT/beta sign-off, performance testing, accessibility testing, regression testing, defect triage. You know Build is done when integration is green, automation coverage maps cleanly to acceptance criteria, and your regression baseline is trusted enough to gate Verify.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/qa-tester.md)

**工作**　- Assess feature readiness with Security &amp; Compliance so the readiness picture is complete. · - Run pre-launch UAT / beta validation with the Product Owner — the user-facing gate. · - Run performance / load testing with SRE and Architect against SLOs. · - Run accessibility testing with UI/UX Designer against WCAG targets. · - Run regression testing so nothing that used to work has silently broken. · - Co-own security testing / pen test execution with Security &amp; Compliance. · - Co-own chaos / resilience testing with SRE. · - Co-own staging smoke tests with Release Manager. · - Co-own documentation review with Technical Writer — walking the product with the docs. · - Triage UAT defects with Developer — fix, defer, or accept.

**角色表 A**　[L482 readiness assessment](PDLC-AWS-Verify#aws-l482)、[L484 UAT/beta sign-off](PDLC-AWS-Verify#aws-l484)、[L485 performance test report](PDLC-AWS-Verify#aws-l485)、[L486 accessibility audit report](PDLC-AWS-Verify#aws-l486)、[L487 regression test results](PDLC-AWS-Verify#aws-l487)、[L493 triaged UAT defects](PDLC-AWS-Verify#aws-l493)　｜　**R**　[L478 security test report](PDLC-AWS-Verify#aws-l478)、[L479 resilience test results](PDLC-AWS-Verify#aws-l479)、[L488 validated staging environment](PDLC-AWS-Verify#aws-l488)、[L490 verified docs](PDLC-AWS-Verify#aws-l490)

**配合关系**　- Product Owner — co-signs UAT/beta with you. · - Developer — co-triages UAT defects with you; fixes what you find. · - Security &amp; Compliance — co-owns security testing and readiness. · - Site Reliability Engineer — co-owns chaos and performance. · - UI/UX Designer — co-owns accessibility. · - Release Manager — co-owns staging smoke tests. · - Technical Writer — co-owns documentation review.

**交给下一判断**　In Launch you own post-deploy production smoke tests. You know Verify is done when UAT/beta is signed, every test stream has issued its result, and the remaining defects are either fixed or on the approved known-issues list.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/qa-tester.md)

**工作**　- Execute post-deploy production smoke tests with the Release Manager to validate the release is healthy. · - Triage any launch-window defects for rapid fix-or-rollback decisions. · - Maintain quality signal through the launch window — what&#x27;s regressing, what&#x27;s holding. · - Document launch-phase findings for the Iterate bug backlog.

**角色表 A**　[L552 production validation](PDLC-AWS-Launch#aws-l552)　｜　**R**　未列

**配合关系**　- Release Manager — bi-directional on production validation and release health. · - Developer — bi-directional on rapid diagnosis and fix verification. · - Site Reliability Engineer — bi-directional on reliability signal and quality overlap. · - Customer Support — bi-directional on early customer-reported issues.

**交给下一判断**　You exit Launch with a validated release and a starting baseline of production quality. Carry that into Iterate&#x27;s bug-reporting discipline — real-user failures are your highest-leverage source of test-suite improvements, so capture reproduction details cleanly and prioritize coverage for what production actually breaks on.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/qa-tester.md)

**工作**　- Monitor live quality signal — incidents, support-identified defects, regression hot spots. · - Stay available to verify production fixes as SRE and Developer work the prod-issue queue. · - Mine support and incident data for test-coverage gaps. · - Keep the regression suite trustworthy so bug-fix releases can ship safely.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Site Reliability Engineer — bi-directional on incident signal and regression risk. · - Developer — bi-directional on fix verification and regression coverage. · - Customer Support — bi-directional on customer-found defects and reproduction signal. · - Security &amp; Compliance — bi-directional on security-patch verification.

**交给下一判断**　You exit Operate with a production-grounded view of what&#x27;s actually breaking. Carry that into Iterate&#x27;s bug reporting — your job is to produce reproducible, prioritized, coverage-aware bug records so the tech-debt and bug-fix backlogs aren&#x27;t guesswork.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/qa-tester.md)

**工作**　- Document bugs with reproduction details, severity, and reproducibility so fixes can be scoped. · - Feed coverage gaps surfaced in production into the regression suite. · - Contribute to prioritized bug list sequencing based on risk and reproducibility. · - Translate a cycle&#x27;s quality signal into next-cycle test strategy recommendations.

**角色表 A**　[L705 bug reports](PDLC-AWS-Iterate#aws-l705)　｜　**R**　未列

**配合关系**　- Product Owner — bi-directional on bug prioritization. · - Developer — bi-directional on reproduction, fix design, and verification. · - Customer Support — bi-directional on customer-reported defects and reproduction signal. · - Site Reliability Engineer — bi-directional on incident-linked quality issues.

**交给下一判断**　You exit Iterate with a cycle of real-world defect evidence. Carry that into the next Discover cycle&#x27;s feasibility and risk assessment — the bug patterns from this cycle are the highest-signal input you have into next-cycle test strategy, and into the Define-phase acceptance criteria that keep recurring classes of defects from shipping again.
