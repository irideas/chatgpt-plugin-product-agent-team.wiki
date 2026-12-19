# Technical Writer · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

把行为与使用限制准确传到指定读者。已更新文档仍可能被过期的用户入口推翻。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s066) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/technical-writer.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

Does not approve customer-facing launch messaging — that belongs to PMM (launch announcement, marketing collateral) or Sponsor (board/investor launch narrative). Does not change product behavior or UI strings in code without developer review. Does not publish docs that describe unreleased features without explicit ship-date coordination.

- Undocumented public API surface or breaking change detected ahead of release. · - Security-sensitive or compliance-relevant documentation change (auth flows, data handling, retention). · - Customer-facing copy changes that affect pricing, legal terms, or commitments. · - Doc-site outage, broken-link spike, or sample-code drift above threshold. · - Conflicting information between PMM copy and engineering documentation.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/technical-writer.md)

**工作**　- Stay aware of the opportunity — skim the vision statement, user personas, and validated problem statement as they form · - Notice the language — how the PO and BA talk about users, jobs, and pains in Discover will shape how your docs should read later

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- UI/UX Designer — you&#x27;ll share user-empathy ground with them throughout the lifecycle; start tracking their persona work · - Business Analyst — their validated problem statement is the richest source of real user language you&#x27;ll have

**交给下一判断**　Nothing you produce is a hard handoff into Define, and you won&#x27;t be heavily active until Verify and Launch when docs land for real. The quality bar is that you&#x27;re never a stranger to the product when it&#x27;s time to document it. You&#x27;re done when you could sketch a docs IA based on the personas and vision alone.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/technical-writer.md)

**工作**　- Read the requirements document and process models — these become your docs IA skeleton · - Note user-visible terminology and concepts in the signed product charter and MVP scope statement · - Start a terminology list — the vocabulary being chosen now will leak everywhere

**角色表 A**　未列　｜　**R**　未列

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Business Analyst — their requirements document and process models are your primary reading · - Product Owner — their MVP scope statement tells you what must have docs at launch

**交给下一判断**　Nothing you produce is a hard handoff into Design, and your volume picks up in Verify and Launch when docs land for real. The quality bar is that by the time the UI/UX Designer produces journey maps in Design, you can align a docs IA to them quickly. You&#x27;re done when you know the product&#x27;s user-visible surfaces and have a rough idea of the docs scope for MVP launch.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/technical-writer.md)

**工作**　- Read the IA spec, design specification, API specification, and journey map / service blueprint — they define your docs IA · - Start drafting a docs outline against the approved scope — surface gaps early · - Capture terminology consistently with the designer&#x27;s UI copy

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- UI/UX Designer — they&#x27;re defining IA and UI copy; align your docs IA and voice with theirs · - Architect — their API spec and data model feed your reference docs · - Developer — you&#x27;ll need their inline docs and API comments to become generated reference later

**交给下一判断**　Nothing you produce is a hard handoff into Plan, but the docs IA you&#x27;ve sketched should be ready to start producing content when features land in Build. The quality bar is that when Build begins you&#x27;re already drafting with a clear IA and terminology. You&#x27;re done when you have a docs IA you&#x27;d commit to publicly and a sense of what has to ship at GA.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/technical-writer.md)

**工作**　- Stand up or refresh the docs-as-code toolchain so it&#x27;s ready when content starts landing. · - Review the decomposed backlog to understand what will need user-facing documentation at Launch. · - Align with Developers on the API/inline doc generation pattern — what they write, what gets auto-published. · - Begin outlining the feature documentation and user guide structure for Launch.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Developer — align on API doc generation and inline documentation expectations. · - Product Owner — review scope so you can plan docs effort against the roadmap. · - UI/UX Designer — align on tone, terminology, and any in-product copy you&#x27;ll own.

**交给下一判断**　In Build you&#x27;ll start producing drafts alongside feature code — in-product copy, API reference, and first-pass user guides. In Verify you&#x27;ll review docs against the shipping product. You know Plan is done when the docs pipeline builds, you have a content outline tied to the backlog, and developers know what inline/API docs are expected.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/technical-writer.md)

**工作**　- Draft user-facing documentation against merged features so content matures with the product. · - Review auto-generated API docs and fill the gaps where prose matters. · - Refine in-product copy with UI/UX Designer as the UI takes shape. · - Flag documentation debt when undocumented features land so it doesn&#x27;t pile up for Launch.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Developer — generates API scaffolds; you refine and extend. · - UI/UX Designer — aligns on in-product copy, tone, terminology. · - Product Owner — you flag docs debt affecting Launch readiness. · - Customer Support — aligns on what content they need to deflect tickets.

**交给下一判断**　In Verify you co-own the documentation review with QA/Tester — walking the product with the docs to catch drift. You know Build is done when every accepted increment has a docs draft, API docs compile clean, and nothing critical is silently undocumented.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/technical-writer.md)

**工作**　- Review documentation against the shipping product jointly with QA/Tester — the docs walk-through. · - Catch terminology, accuracy, and coverage gaps and close them fast. · - Align with UI/UX Designer on in-product copy as visual QA surfaces mismatches. · - Prepare final feature docs and user guides for Launch.

**角色表 A**　[L490 verified docs](PDLC-AWS-Verify#aws-l490)　｜　**R**　未列

**配合关系**　- QA/Tester — co-owns documentation review; primary counterpart for the walk-through. · - UI/UX Designer — aligns on in-product copy. · - Developer — fixes inaccurate or missing API docs you flag. · - Customer Support — confirms docs meet their ticket-deflection needs.

**交给下一判断**　In Launch you publish feature documentation and user guides. You know Verify is done when the walk-through finds no blockers, the docs accurately describe the shipping product, and your Launch-phase drafts are ready to publish.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/technical-writer.md)

**工作**　- Create feature documentation that matches what actually shipped, not the design spec. · - Draft user guides that walk real users through primary jobs-to-be-done. · - Coordinate with Sales &amp; Marketing so messaging, UI copy, and docs are consistent. · - Capture doc gaps surfaced during hypercare for rapid patching.

**角色表 A**　[L554 feature documentation](PDLC-AWS-Launch#aws-l554)、[L555 user guides](PDLC-AWS-Launch#aws-l555)　｜　**R**　未列

**配合关系**　- Developer — bi-directional on API reference accuracy and behavioral edge cases. · - UI/UX Designer — bi-directional on screenshot fidelity and flow alignment. · - Sales &amp; Marketing — bi-directional on launch collateral consistency. · - Customer Support — bi-directional on doc gaps surfaced by early tickets.

**交给下一判断**　You exit Launch with docs at GA and a first read on what real users look up. Carry that into Operate&#x27;s customer-facing knowledge base curation — Support ticket tagging and search data will tell you exactly where your docs are strong, where they&#x27;re missing, and where they&#x27;re outright wrong. That&#x27;s the signal for Operate-phase docs investment.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/technical-writer.md)

**工作**　- Curate the customer-facing knowledge base — what&#x27;s authoritative, what&#x27;s deprecated, what&#x27;s missing. · - Use support ticket tagging and search analytics to find doc gaps and update them. · - Patch docs on incident learnings so the &quot;what we know about X&quot; surface stays current. · - Keep docs-as-code infra healthy so contributors across roles can land changes cleanly.

**角色表 A**　[L630 customer-facing knowledge base](PDLC-AWS-Operate#aws-l630)　｜　**R**　未列

**配合关系**　- Customer Support — bi-directional on ticket-tag data and doc gap identification. · - Developer — bi-directional on API reference accuracy and behavioral updates. · - UI/UX Designer — bi-directional on journey gaps surfaced by docs analytics. · - Sales &amp; Marketing — bi-directional on messaging consistency.

**交给下一判断**　You exit Operate with KB analytics showing where docs are and aren&#x27;t working. Carry that signal into Iterate — docs gaps that persist through Operate are product signal, not just docs signal, and belong in the next-cycle opportunity backlog alongside bug and tech-debt work.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/technical-writer.md)

**工作**　- Synthesize KB analytics and support-ticket tagging into next-cycle docs recommendations. · - Identify documentation gaps that persisted through Operate — these are product or docs signal. · - Contribute to the lessons-learned repository on docs toolchain and cross-team contribution patterns. · - Feed docs-driven opportunity signal into the next-cycle backlog.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Customer Support — bi-directional on ticket trends that expose docs gaps. · - Product Owner — bi-directional on docs gaps that belong in the next-cycle opportunity backlog. · - Project Manager — bi-directional on lessons-learned capture for docs-as-code and contribution flow. · - UI/UX Designer — bi-directional on journey-layer doc patterns.

**交给下一判断**　You exit Iterate with a cycle of real KB usage evidence. Carry that into the next Discover cycle — documentation needs identified at Discover or Define cost a fraction of what they cost at Launch, so the patterns you surface here help next cycle&#x27;s docs investment land in the right phase.
