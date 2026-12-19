# Security & Compliance · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

识别适用义务并把控制与核验证据相连。缺口处置、风险接受和法律决定需分别取权。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s073) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/security-compliance.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not give security/compliance approval, compliance go/no-go, legal approval, ratified risk decisions, or confirmed data classification — these are human sign-off outcomes for which AI prepares the package. Does not accept security risk, decide jurisdiction-specific legal interpretation, or approve approved incident comms.

- Critical/High CVE in a production-path component or supply-chain compromise indicator. · - Regulated data (PII, PHI, financial, regulated telemetry) crosses a new boundary or jurisdiction. · - Control gap or failed evidence on a control required for a live attestation scope. · - Active security incident at Sev-2 or above, or suspected data exfiltration. · - Regulatory change that alters the obligations in the applicable-regulations list.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/security-compliance.md)

**工作**　- Initial regulatory landscape scan — publish the regulatory risk flag · - Data sensitivity early read — publish the data-sensitivity flag

**角色表 A**　[L133 regulatory risk flag](PDLC-AWS-Discover#aws-l133)、[L134 data-sensitivity flag](PDLC-AWS-Discover#aws-l134)　｜　**R**　未列

**配合关系**　- Product Owner — consumes your flags into the business case and feasibility memo · - Architect — your flags change their cost and NFR read materially · - Product Sponsor — needs your honest read on regulatory risk appetite · - Business Analyst — their market analysis may surface regulated segments you need to flag

**交给下一判断**　Your two flags become the triggers for real work in Define — regulatory scope assessment, control requirements derivation, DPIA, and data classification confirmation. The quality bar is that nothing material surfaces in Define that you didn&#x27;t flag in Discover. You&#x27;re done when the Sponsor knows whether this initiative carries regulatory or data risk that changes the funding posture, and the Architect has enough signal to cost the controls correctly.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/security-compliance.md)

**工作**　- Regulatory / compliance scope assessment — produce the applicable-regulations list with the BA · - Security &amp; compliance requirements derivation — publish security control requirements · - Map security controls to test cases — pair with QA on the control-to-test coverage map · - Privacy / DPIA assessment — produce the privacy impact assessment · - Data classification confirmation — produce the confirmed data classification

**角色表 A**　[L186 applicable-regulations list](PDLC-AWS-Define#aws-l186)、[L187 security control requirements](PDLC-AWS-Define#aws-l187)、[L188 control-to-test coverage map](PDLC-AWS-Define#aws-l188)、[L189 privacy impact assessment](PDLC-AWS-Define#aws-l189)、[L190 confirmed data classification](PDLC-AWS-Define#aws-l190)　｜　**R**　未列

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Business Analyst — they anchor regulatory scope in business reality; you translate it into controls · - QA/Tester — they operationalize your controls as tests · - Architect — consumes your control requirements into the NFR document and Design-phase architecture · - Product Sponsor — needs to know the compliance posture to ratify the business case

**交给下一判断**　Your Define outputs drive the Design threat model, security patterns, and security/compliance review you&#x27;ll co-own with the Architect and SRE. The quality bar is that every control has an owner, a design path, and a test. You&#x27;re done when the Architect can start architecture with clear guardrails, QA can plan control-validation coverage, and no regulatory ambiguity remains for the Sponsor&#x27;s exit decision.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/security-compliance.md)

**工作**　- Threat modeling — produce the threat model with the Architect · - Secure design pattern selection — issue the approved security patterns with the Architect · - Security &amp; compliance review — issue the security/compliance approval with the Architect and SRE · - Vendor security &amp; compliance assessment — own the vendor risk assessment · - Co-own the ratified risk decisions with the Sponsor · - Contribute to the design-requirements validation with the BA

**角色表 A**　[L255 threat model](PDLC-AWS-Design#aws-l255)、[L256 approved security patterns](PDLC-AWS-Design#aws-l256)、[L257 security/compliance approval](PDLC-AWS-Design#aws-l257)、[L273 vendor risk assessment](PDLC-AWS-Design#aws-l273)　｜　**R**　[L246 ratified risk decisions](PDLC-AWS-Design#aws-l246)、[L267 design-requirements validation](PDLC-AWS-Design#aws-l267)

**配合关系**　- Architect — your primary partner this phase; threat model, patterns, and approval are joint · - Site Reliability Engineer — co-owns security/compliance approval with you; their posture shapes detection and response · - Product Sponsor — co-owns risk ratification with you · - Business Analyst — partners on design-requirements validation

**交给下一判断**　Your Design outputs drive the Plan-phase security test plan, pipeline security controls, evidence collection plan, and IR runbook you&#x27;ll own there. The quality bar is that every control has a design owner, a pattern, and a test path. You&#x27;re done when Plan can wire security into the pipeline and Build can pick up secure-by-default patterns without re-litigating the controls.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/security-compliance.md)

**工作**　- Contribute to the security test plan so QA coverage includes threat-model-derived cases, not just functional ones. · - Define security &amp; compliance controls in the pipeline — SAST, SCA, secrets, IaC scanning, gating thresholds. · - Author the compliance evidence collection plan so audit artifacts accumulate automatically, not retroactively. · - Write the incident response plan &amp; runbook so on-call knows what to do when (not if) something fires.

**角色表 A**　[L340 security test plan](PDLC-AWS-Plan#aws-l340)、[L341 pipeline security controls](PDLC-AWS-Plan#aws-l341)、[L342 evidence collection plan](PDLC-AWS-Plan#aws-l342)、[L343 IR plan &amp; runbook](PDLC-AWS-Plan#aws-l343)　｜　**R**　未列

**配合关系**　- QA/Tester — co-owns the security test plan; you provide threat-model-derived cases, they integrate into the overall test strategy. · - Site Reliability Engineer — wires your pipeline controls into the CI/CD pipeline they&#x27;re setting up. · - Developer — will be the one whose commits hit your controls in Build; you make sure failure modes are clear. · - Architect — aligns your controls with the approved security patterns.

**交给下一判断**　In Build you shift from planning controls to operating them — scanning every build, triaging vulnerabilities against SLA, and reviewing code for security issues. You know Plan is done when pipeline controls are running green on sample commits, IR runbooks are rehearsed at least once, and the evidence collection plan is generating data.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/security-compliance.md)

**工作**　- Run security scanning (SAST/SCA) with Developers so every build produces a current vulnerability picture. · - Triage vulnerabilities against remediation SLAs so &quot;known risk&quot; is a decision, not a backlog. · - Participate in code review on security-sensitive changes so authz, crypto, secrets, and input handling stay correct. · - Keep the evidence collection plan running so audit prep isn&#x27;t a separate project at Launch.

**角色表 A**　[L400 vulnerability scan report](PDLC-AWS-Build#aws-l400)、[L401 triaged vulnerabilities](PDLC-AWS-Build#aws-l401)　｜　**R**　[L405 reviewed code](PDLC-AWS-Build#aws-l405)

**配合关系**　- Developer — co-owns scanning; they triage alongside you and fix against SLA. · - Architect — pairs with you when a finding suggests an architectural pattern miss. · - Site Reliability Engineer — keeps pipeline controls running and reports failures. · - QA/Tester — aligns on which security tests run in Build vs. wait for Verify.

**交给下一判断**　In Verify you co-own security testing / pen test with QA and drive the compliance go/no-go. You know Build is done when open vulnerabilities are within policy, the evidence log is current, and no critical/high is heading into Verify without a decision.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/security-compliance.md)

**工作**　- Run security testing / pen test jointly with QA/Tester so the application is tested the way attackers test it. · - Conduct the compliance readiness review and issue the go/no-go so the Sponsor can commit to launch. · - Co-own launch risk posture with Sponsor and Product Owner so known issues are accepted with eyes open. · - Validate the evidence collection plan actually produced the audit artifacts you said it would.

**角色表 A**　[L478 security test report](PDLC-AWS-Verify#aws-l478)、[L483 compliance go/no-go](PDLC-AWS-Verify#aws-l483)　｜　**R**　[L475 approved known-issues &amp; risk acceptance](PDLC-AWS-Verify#aws-l475)、[L482 readiness assessment](PDLC-AWS-Verify#aws-l482)

**配合关系**　- QA/Tester — co-owns security testing; they run the harness, you interpret and direct. · - Product Sponsor / Product Owner — co-own risk posture with you; you bring the risks, they accept or defer. · - Architect — pairs with you when a finding suggests design-level remediation. · - Release Manager — confirms evidence is attached to the release package.

**交给下一判断**　In Launch you co-own the legal approval with the Product Owner. You know Verify is done when the security test report is triaged and accepted or closed, the compliance go/no-go is issued, and known security/compliance issues have formal risk acceptance.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/security-compliance.md)

**工作**　- Deliver the final legal &amp; compliance sign-off with the Product Owner before release executes. · - Confirm approved known-issues and risk-acceptance posture match what actually ships. · - Keep audit evidence collection running through the launch window. · - Stay reachable on launch day for any security or compliance anomaly that surfaces.

**角色表 A**　[L548 legal approval](PDLC-AWS-Launch#aws-l548)　｜　**R**　未列

**配合关系**　- Product Owner — bi-directional on legal sign-off and residual-risk acceptance. · - Product Sponsor — bi-directional when risk posture intersects the continue/rollback call. · - Release Manager — bi-directional on the readiness gate and compliance go/no-go inputs. · - Architect — bi-directional on any late security or privacy architectural questions.

**交给下一判断**　You exit Launch with controls live and approvals on record. Carry that forward into Operate&#x27;s audit evidence collection, periodic compliance audit, security monitoring, and patch cadence — controls only hold up over time if they&#x27;re exercised, and Operate is where that happens.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/security-compliance.md)

**工作**　- Collect compliance audit evidence so audits are routine, not fire drills. · - Drive security patching with Developer and Site Reliability Engineer on SLA-defined cadence. · - Run security monitoring and SIEM operations with Site Reliability Engineer. · - Respond to security incidents — triage, contain, post-mortem, improve. · - Execute periodic compliance audits and deliver the attestations. · - Run access reviews so least-privilege actually holds up.

**角色表 A**　[L615 audit evidence](PDLC-AWS-Operate#aws-l615)、[L616 patched dependencies](PDLC-AWS-Operate#aws-l616)、[L617 security monitoring alerts](PDLC-AWS-Operate#aws-l617)、[L618 security incident postmortems](PDLC-AWS-Operate#aws-l618)、[L619 audit report / attestation](PDLC-AWS-Operate#aws-l619)、[L620 access review results](PDLC-AWS-Operate#aws-l620)　｜　**R**　未列

**配合关系**　- Developer — bi-directional on patching, secure code, and security incident fixes. · - Site Reliability Engineer — bi-directional on monitoring, patching, and access control. · - Product Sponsor — bi-directional on Sev-1 security incidents and comms approval. · - Architect — bi-directional on architectural security evolution.

**交给下一判断**　You exit Operate with a live controls posture and audit-ready evidence. Carry that into Iterate&#x27;s security posture review and regulatory change monitoring — the posture you report is the baseline for next-cycle investment, and regulatory change is the highest-signal input into Discover for new controls work.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/security-compliance.md)

**工作**　- Deliver the security posture review — vulnerability classes, incident trends, control effectiveness. · - Monitor regulatory change so the next cycle starts with current obligations. · - Translate posture findings into concrete next-cycle controls work. · - Feed regulatory and posture insights into the Iterate portfolio decision.

**角色表 A**　[L690 security posture report](PDLC-AWS-Iterate#aws-l690)、[L691 regulatory change impact](PDLC-AWS-Iterate#aws-l691)　｜　**R**　未列

**配合关系**　- Product Sponsor — bi-directional on posture findings that affect portfolio decisions. · - Architect — bi-directional on security roadmap and modernization. · - Developer — bi-directional on posture-driven remediation and secure pattern adoption. · - Project Manager — bi-directional on lessons-learned capture for controls and response.

**交给下一判断**　You exit Iterate with a calibrated posture view and a regulatory-change impact summary. Carry that into the next Discover cycle&#x27;s regulatory risk flag and data-sensitivity early read — knowing what&#x27;s changed is how each cycle avoids re-learning expensive compliance lessons.
