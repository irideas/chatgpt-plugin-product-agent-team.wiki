# UI/UX Designer · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

把可完成的任务落实到反馈和恢复路径。原型行为要在真实入口再证，未知不能显示为失败。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s065) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/ui-ux-designer.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not sign the approved design package or publish design-system changes that bind other teams. Does not finalize accessibility sign-off where legal/regulatory obligations apply.

Accessibility regression against a committed target; user research surfacing a problem outside current scope; conflict between design intent and API specification or data model; pattern change that would affect the shared design system; research participant raises a safety or ethics concern.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/ui-ux-designer.md)

**工作**　- Persona / target user definition — own the user personas, with the BA supplying quantitative grounding · - Partner on user / problem validation research — contribute qualitative depth to the validated problem statement

**角色表 A**　[L129 user personas](PDLC-AWS-Discover#aws-l129)　｜　**R**　[L126 validated problem statement](PDLC-AWS-Discover#aws-l126)

**配合关系**　- Business Analyst — your primary partner; they bring market and numbers, you bring interviews and behavior · - Product Owner — consumes personas and the validated problem statement into the vision and business case · - Sales &amp; Marketing — shares competitive and segmentation signal you can use to prioritize personas

**交给下一判断**　Your personas become the anchor for every scope and UX decision in Define and especially for your own journey mapping and IA work in Design. The quality bar is that a stranger reading the personas could tell the team to drop a proposed feature because it doesn&#x27;t serve a primary persona. You&#x27;re done when the team argues about priorities through the lens of the personas rather than around them.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/ui-ux-designer.md)

**工作**　- Stay in the requirements reviews — sanity-check that the requirements document and testable acceptance criteria reflect your personas and validated problem · - Contribute to the process models — flag where to-be flows will demand new UX patterns · - Feed MVP scope statement conversations with UX risk signals — what can&#x27;t be shipped without prototyping · - Begin scoping the journeys and IA work you&#x27;ll own in Design

**角色表 A**　未列　｜　**R**　未列

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Business Analyst — they&#x27;re drafting requirements that describe user behavior; you keep those grounded in persona reality · - Product Owner — consumes your UX risk reads into MVP scope decisions · - Customer Support — their support process model and your journeys will need to be consistent later

**交给下一判断**　Define ends and you become the busiest role in Design — journey maps, IA, specs, mockups, prototypes, usability testing, accessibility review. The quality bar in Define is that when you start Design work, the requirements you&#x27;re designing for feel like the personas you validated. You&#x27;re done when you can sketch the journeys for the approved MVP without finding gaps in the requirements.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/ui-ux-designer.md)

**工作**　- Customer journey mapping — produce the journey map / service blueprint · - Information architecture — produce the IA spec · - Create design specifications — own the design specification · - Create visual design — produce the visual design mockups · - Prototyping — build the interactive prototype · - Usability testing (pre-build) — publish the usability findings · - Accessibility design review — publish the accessibility design report · - Design review &amp; sign-off — co-own the approved design package with the PO · - Design → engineering handoff review — co-own the build-ready package with Architect and Developer

**角色表 A**　[L258 journey map / service blueprint](PDLC-AWS-Design#aws-l258)、[L259 IA spec](PDLC-AWS-Design#aws-l259)、[L260 design specification](PDLC-AWS-Design#aws-l260)、[L261 visual design mockups](PDLC-AWS-Design#aws-l261)、[L262 interactive prototype](PDLC-AWS-Design#aws-l262)、[L263 usability findings](PDLC-AWS-Design#aws-l263)、[L264 accessibility design report](PDLC-AWS-Design#aws-l264)、[L265 approved design package](PDLC-AWS-Design#aws-l265)、[L266 build-ready package](PDLC-AWS-Design#aws-l266)　｜　**R**　未列

**配合关系**　- Product Owner — your co-signer on the approved design package; scope questions surface here · - Architect — co-owns the build-ready package with you; your design must align with architecture and data model · - Developer — co-owns the build-ready package with you; they&#x27;re your handoff audience · - Business Analyst — their requirements and business rules shape what you&#x27;re designing

**交给下一判断**　Your approved design package and build-ready handoff feed directly into Plan — backlog decomposition, delivery-ready work items, and the architecture runway. The quality bar is that a developer reading your specs and prototype can build the right thing without guessing, and that usability risks have been tested pre-build rather than discovered in Verify. You&#x27;re done when Plan can slice the design into work items and Build can pick them up without UX ambiguity.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/ui-ux-designer.md)

**工作**　- Stay available for developer clarifications on the approved design package. · - Confirm design assets and tokens are wired into the environment/pipeline so implementation stays faithful. · - Review decomposed work items as they land to catch UX drift before it becomes code. · - Begin scoping the visual QA and accessibility tests you&#x27;ll own in Verify.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Product Owner — you flag work items where decomposition is drifting from approved design. · - Developer — you answer implementation questions against the design spec and interactive prototype. · - Site Reliability Engineer — you confirm design assets / tokens are deployable through the new pipeline.

**交给下一判断**　You enter Build as a consultant to engineering, not a producer of new designs. You know Plan is done when decomposed stories trace cleanly back to the approved design package and your Verify-phase test plans (visual QA, accessibility) are scoped. In Build you&#x27;ll defend fidelity; in Verify you&#x27;ll validate it.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/ui-ux-designer.md)

**工作**　- Answer developer clarifications against the design spec and interactive prototype. · - Review in-flight UI work for fidelity — catch drift before it becomes merged code. · - Absorb build-time reality (platform constraints, technical trade-offs) and decide when to adapt the design vs. hold the line. · - Prepare for Verify — your visual QA, accessibility testing, and documentation-review cycles are coming.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Developer — your primary counterpart; you answer their questions, they implement your designs. · - Product Owner — flags UX-affecting scope questions to you before accepting increments. · - Architect — you escalate when an architectural constraint forces a design deviation. · - Technical Writer — aligns on in-product copy and terminology as content gets wired into the UI.

**交给下一判断**　In Verify you own the visual QA report and co-own accessibility testing with QA. You know Build is done when merged increments match the approved design, no design clarification is outstanding, and you have a clean scope for visual and accessibility verification.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/ui-ux-designer.md)

**工作**　- Validate visual fidelity to the approved design — layout, type, color, spacing, motion, edge cases. · - Co-own accessibility testing with QA/Tester against WCAG and your accessibility design report. · - Sanity-check in-product copy alongside the Technical Writer as documentation is verified. · - Flag any UX debt that should be a known issue rather than a blocker.

**角色表 A**　[L477 visual QA report](PDLC-AWS-Verify#aws-l477)　｜　**R**　[L486 accessibility audit report](PDLC-AWS-Verify#aws-l486)

**配合关系**　- QA/Tester — co-owns accessibility testing; primary counterpart on product validation. · - Technical Writer — aligns on in-product copy as docs get verified. · - Developer — receives your visual QA findings; fixes drift. · - Product Owner — decides when a UX gap is a known issue vs. a fix-before-ship.

**交给下一判断**　Launch is a quiet phase for you — you observe, support the team, and start scoping Iterate-phase continuous-discovery inputs. You know Verify is done when the visual QA report is clean or triaged, accessibility audit is signed, and your sign-off is on the design fidelity of what&#x27;s about to ship.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/ui-ux-designer.md)

**工作**　- Observe real-user behavior against the journeys you designed and flag anything that diverges meaningfully. · - Stay on call for urgent visual, copy, or accessibility fixes that surface during hypercare. · - Partner with Technical Writer and Sales &amp; Marketing on in-product copy and launch-day UI polish. · - Start collecting qualitative signal that will inform continuous discovery in Iterate.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Technical Writer — bi-directional on feature documentation and user guide accuracy. · - Sales &amp; Marketing — bi-directional on in-product UI copy and launch collateral visuals. · - Product Owner — bi-directional on any launch-week UX trade-offs. · - Customer Support — bi-directional on usability friction surfaced in early tickets.

**交给下一判断**　You exit Launch with early behavioral signal from real users. Carry that forward into Iterate&#x27;s continuous discovery feed — the first weeks of live traffic are your best chance to spot journey breakpoints, so observe hard and log patterns that will feed the next discovery cycle.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/ui-ux-designer.md)

**工作**　- Observe real-user behavior in production — heatmaps, session replays, drop-off points. · - Partner with Customer Support to understand where users get stuck and why. · - Stand by for urgent usability or accessibility fixes if signals warrant. · - Build the continuous-discovery muscle that feeds Iterate.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Customer Support — bi-directional on usability friction surfaced in tickets. · - Business Analyst — bi-directional on VoC and adoption signal. · - Product Owner — bi-directional on prioritization of UX-driven issues. · - Technical Writer — bi-directional on journey gaps surfaced in docs analytics.

**交给下一判断**　You exit Operate with a rich stream of real-user behavioral data. Carry that into Iterate&#x27;s continuous discovery feed and feedback insights work — the ongoing insights feed you co-own with Business Analyst is where usability evidence translates into the next discover cycle.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/ui-ux-designer.md)

**工作**　- Co-own continuous discovery with Business Analyst — synthesize behavioral and qualitative signal. · - Turn usability patterns into design-direction inputs for the next cycle. · - Feed usability friction into the bug and opportunity backlogs as warranted. · - Maintain the research-and-observation muscle across the operating cadence.

**角色表 A**　未列　｜　**R**　[L699 ongoing insights feed](PDLC-AWS-Iterate#aws-l699)

**配合关系**　- Business Analyst — bi-directional on continuous discovery and insights synthesis. · - Product Owner — bi-directional on roadmap and deprecation implications. · - Customer Support — bi-directional on qualitative customer signal. · - Developer — bi-directional on experimentation design where UX hypotheses are tested.

**交给下一判断**　You exit Iterate with a real-user research base, not a speculative one. Carry that into the next Discover cycle — user/problem validation, personas, and journey mapping are all sharper when they&#x27;re refinements of live evidence rather than new-ground hypotheses. That compounding insight is how design de-risks future bets.
