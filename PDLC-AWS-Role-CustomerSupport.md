# Customer Support / Success · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

追到用户实际解决与未尽服务责任。续约事实的登记不产生谈判权，缺反馈也不推翻权威交付凭据。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s068) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/customer-support.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not negotiate, commit, or close renewals or expansions — contributes to the renewal &amp; expansion pipeline but not the renewal &amp; expansion bookings (Sales-owned). Does not promise product changes, issue goodwill credits, or extend SLAs to customers. Does not send customer-facing responses above the team&#x27;s confidence/risk threshold without human review.

- Sev-1/Sev-2 customer issue, suspected data breach, or customer-impacting outage. · - At-risk account crossing a churn-probability threshold or a named strategic account flagged. · - Ticket involves pricing, contract, legal, or regulatory commitment. · - Response would commit the company to a product change, SLA exception, or refund. · - VoC theme reaches the threshold defined in the feedback policy (escalate to Product).

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/customer-support.md)

**工作**　- Stay aware of the opportunity — skim the vision statement, user personas, and validated problem statement · - Notice the support shape — self-serve vs. high-touch, B2B vs. B2C, regulated vs. not — what you hear in Discover will determine the support process you&#x27;ll model in Define

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- UI/UX Designer — personas they define here become the customer segments you&#x27;ll serve · - Sales &amp; Marketing — their commercial model hints (pricing, packaging, GTM) shape what support looks like

**交给下一判断**　Nothing you produce is a hard handoff into Define, but you own the support process model in Define, so you should arrive already knowing who the customer is and what the renewal/expansion motion is likely to look like. The quality bar is that when the support process conversation starts, you&#x27;re not playing catch-up. You&#x27;re done when you could describe the likely cost-to-serve shape of this initiative in a sentence.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/customer-support.md)

**工作**　- Support process definition — own the support process model · - Watch the commercial model decision — pricing and packaging dictate support tier and SLA expectations · - Stay in sync with Sales &amp; Marketing on the draft GTM plan — launch posture sets activation expectations

**角色表 A**　[L193 support process model](PDLC-AWS-Define#aws-l193)　｜　**R**　未列

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Sales &amp; Marketing — their commercial model and GTM plan set support tiers and handoffs · - Product Owner — needs to know what support workload this scope implies · - Business Analyst — their process models and your support process model have to be internally consistent

**交给下一判断**　You don&#x27;t own artifacts in Design, and you become materially active in Verify when you recruit UAT cohorts and in Launch when support processes go live. The quality bar is that the support process model is costed into the business case rather than discovered at launch. You&#x27;re done when someone could estimate support staffing for MVP launch from your document.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/customer-support.md)

**工作**　- Read the journey map / service blueprint, IA spec, and design specification — predict where support tickets will come from · - Refine your Define-era support process model in light of the approved design · - Flag friction visible in the design or usability findings so it gets fixed pre-build

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- UI/UX Designer — their journey maps and usability findings tell you where trouble will be · - Technical Writer — customer-facing docs and your knowledge base have to align · - Sales &amp; Marketing — their GTM plan and your support model must be consistent on expectations

**交给下一判断**　You become materially active in Verify (UAT cohort recruitment) and Launch (support cutover). The quality bar in Design is that your support process model anticipates the friction visible in the approved design. You&#x27;re done when you know what the ticket shape will likely look like and you&#x27;ve flagged high-friction flows for the designer while it&#x27;s still cheap to change them.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/customer-support.md)

**工作**　- Track the baselined schedule so support readiness (training, KB seeding, runbooks) tracks to the launch window. · - Begin identifying UAT / beta recruitment candidates with Sales &amp; Marketing. · - Refresh the support process model from Define against any scope changes. · - Align with the Technical Writer on what user-facing docs need to exist for support to be effective.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Sales &amp; Marketing — joint planning for UAT / beta cohort recruitment. · - Technical Writer — align on what docs you need to deflect tickets at launch. · - Project Manager — you&#x27;re on the governance calendar so support readiness stays tracked. · - Product Owner — you flag known product gaps that will hit support at launch.

**交给下一判断**　In Build you stay aligned as the product takes shape. In Verify you recruit and onboard the UAT / beta cohort with Sales &amp; Marketing — your first real producer moment. In Launch you cut over support processes. You know Plan is done when cohort candidates are identified, the support process model is current, and training scope is understood.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/customer-support.md)

**工作**　- Seed the knowledge base with draft articles against merged features. · - Draft support runbooks for the product as it takes shape. · - Absorb design-partner feedback that Sales &amp; Marketing is collecting, so you know what&#x27;s coming. · - Refine the UAT / beta recruitment pipeline with Sales &amp; Marketing so Verify can move fast.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Sales &amp; Marketing — joint UAT / beta recruitment pipeline; shared visibility on design-partner feedback. · - Technical Writer — aligns on deflection-oriented content you need in the KB. · - Product Owner — you flag product gaps or UX friction design partners are hitting. · - Project Manager — keeps your readiness milestones tracked.

**交给下一判断**　In Verify you recruit and onboard the UAT / beta cohort with Sales &amp; Marketing — your first producer moment. You know Build is done when KB drafts exist for every accepted increment, cohort pipeline is healthy, and you&#x27;re confident you can onboard a real user without surprises.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/customer-support.md)

**工作**　- Recruit and onboard the UAT / beta cohort jointly with Sales &amp; Marketing. · - Run real support on the UAT / beta cohort — this is your dress rehearsal. · - Tighten the knowledge base and runbooks against the issues actually arising. · - Align with Technical Writer on deflection-oriented content gaps.

**角色表 A**　[L492 recruited UAT cohort](PDLC-AWS-Verify#aws-l492)　｜　**R**　未列

**配合关系**　- Sales &amp; Marketing — co-owns cohort recruitment; shared ownership of the beta experience. · - Technical Writer — KB and deflection content gaps you spot. · - Product Owner — flags product issues that will create support load at Launch. · - QA/Tester — aligns on defects that surface through real support vs. UAT testing.

**交给下一判断**　In Launch you cut over support processes, train alongside Sales, and go live. You know Verify is done when the cohort is active, your KB deflects the top questions they&#x27;re asking, and you&#x27;re confident support can absorb the Launch-day spike without losing service quality.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/customer-support.md)

**工作**　- Execute the support process cutover so the new product is fully supported from go-live. · - Participate in internal enablement and training with Sales &amp; Marketing — you&#x27;re certified at GA. · - Staff the hypercare ticket queue and escalate launch-window issues cleanly. · - Start capturing early user feedback and known issues for the Iterate feedback loop.

**角色表 A**　[L565 live support processes](PDLC-AWS-Launch#aws-l565)　｜　**R**　[L559 trained sales &amp; support teams](PDLC-AWS-Launch#aws-l559)

**配合关系**　- Sales &amp; Marketing — bi-directional on enablement, training, and customer comms. · - Technical Writer — bi-directional on docs gaps surfaced by early tickets. · - Release Manager — bi-directional on hypercare escalations. · - Product Owner — bi-directional on early customer signal and launch-window trade-offs.

**交给下一判断**　You exit Launch with support live and the first tickets flowing. Carry that forward into Operate&#x27;s customer onboarding/activation, health scoring, renewal &amp; expansion management, and triage discipline — retention is earned one ticket and one QBR at a time, and Operate is where cost-to-serve is managed against retention goals.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/customer-support.md)

**工作**　- Drive customer onboarding and activation so users hit value milestones. · - Score customer health and maintain the at-risk list. · - Run QBRs and customer check-ins, building the renewal and expansion pipeline. · - Manage renewals and expansion with Sales &amp; Marketing so retention is proactive. · - Triage support tickets, troubleshoot customer issues, and resolve or escalate. · - Maintain the known-issues list so Sales, Support, and Product speak from the same baseline. · - Tag and categorize support tickets so the dataset is analyzable by Business Analyst.

**角色表 A**　[L621 activated customers](PDLC-AWS-Operate#aws-l621)、[L622 health scores &amp; at-risk list](PDLC-AWS-Operate#aws-l622)、[L623 renewal &amp; expansion pipeline](PDLC-AWS-Operate#aws-l623)、[L624 renewal &amp; expansion bookings](PDLC-AWS-Operate#aws-l624)、[L626 triaged ticket queue](PDLC-AWS-Operate#aws-l626)、[L627 customer resolution](PDLC-AWS-Operate#aws-l627)、[L628 known-issues list](PDLC-AWS-Operate#aws-l628)、[L629 escalated issue ticket](PDLC-AWS-Operate#aws-l629)、[L635 tagged support-ticket dataset](PDLC-AWS-Operate#aws-l635)　｜　**R**　未列

**配合关系**　- Sales &amp; Marketing — bi-directional on renewal, expansion, and customer comms. · - Business Analyst — bi-directional on ticket tagging quality and VoC trend analysis. · - Technical Writer — bi-directional on doc gaps and knowledge-base curation. · - Developer — bi-directional on escalation of reproducible bugs. · - Site Reliability Engineer — bi-directional on incident comms to customers.

**交给下一判断**　You exit Operate with the richest real-customer signal in the company. Carry that into Iterate&#x27;s user feedback log, NPS work, and the next-cycle opportunity backlog — your customers&#x27; unfiltered experience is the single most valuable input to the next discover cycle.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/customer-support.md)

**工作**　- Document user feedback with Sales &amp; Marketing — the structured VoC record. · - Run customer success check-ins and NPS with Sales &amp; Marketing. · - Feed churn-risk, activation-gap, and known-issue patterns into the next-cycle opportunity backlog. · - Translate support and CS reality into input for roadmap and deprecation decisions.

**角色表 A**　[L706 user feedback log](PDLC-AWS-Iterate#aws-l706)、[L707 NPS &amp; health scores](PDLC-AWS-Iterate#aws-l707)　｜　**R**　未列

**配合关系**　- Sales &amp; Marketing — bi-directional on VoC, NPS, and customer health. · - Product Owner — bi-directional on retention-driving roadmap signal. · - Business Analyst — bi-directional on VoC trend analysis and feedback insights. · - UI/UX Designer — bi-directional on qualitative usability signal.

**交给下一判断**　You exit Iterate with the most honest customer evidence the company has. Carry that into the next Discover cycle&#x27;s validated problem statement, user personas, and opportunity sizing — next-cycle discovery that&#x27;s grounded in your evidence is sharper, faster, and less speculative than one that starts from scratch. That&#x27;s how GRR and NRR compound cycle over cycle.
