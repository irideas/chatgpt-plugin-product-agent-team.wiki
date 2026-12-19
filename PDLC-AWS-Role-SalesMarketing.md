# Sales & Marketing (Product Marketing + Sales Enablement) · 从责任读到交接

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

连接目标人群、商业条件和实际采用。对外措辞必须受真实可用范围和有效承诺约束。 [正文中的职责与授权](PDLC-03-Roles#pdlc-s067) · [固定角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/sales-marketing.md)

[Discover](#aws-1-discover) · [Define](#aws-2-define) · [Design](#aws-3-design) · [Plan](#aws-4-plan) · [Build](#aws-5-build) · [Verify](#aws-6-verify) · [Launch](#aws-7-launch) · [Operate](#aws-8-operate) · [Iterate](#aws-9-iterate)

## AI 协作边界

这里摘取原卡对 AI 助手的示例限制与交还条件。它们不改写真人承担者的职责，也不证明本地某成员已获授权。

- Pricing ratification — the final pricing &amp; packaging plan must be signed by a human with pricing authority. AI models scenarios; it doesn&#x27;t commit the company to a price. · - Launch-visible announcements and external-audience copy — launch announcement, launch announcement emails/notices, marketing collateral — ship only with human sign-off. · - Analyst and press engagement — warmed market &amp; analyst briefings, analyst/press coverage — the human AR/PR lead owns the relationship and the talking points. · - Revenue and commercial commitments — closed deals in the live sales processes, renewal negotiations, and the revenue report numbers are owned and signed by humans. · - Messaging or positioning that contradicts a Sponsor-approved narrative or a Legal/Compliance constraint. · Why: This role&#x27;s outputs commit the company to customers and the market — pricing sets the value exchange, launch messaging sets expectations, analyst engagement shapes long-cycle narrative. The cost of a wrong commitment is high and often irreversible (see the HITL framework on reversibility and customer-facing blast radius). AI sharpens options and scales preparation; a human with commercial authority signs what goes to the market.

<a name="aws-1-discover"></a>

## Discover · [Discover](PDLC-AWS-Discover) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/sales-marketing.md)

**工作**　- Competitor analysis — publish the competitive landscape report · - Pricing research — publish the pricing benchmark report · - Feed the business case — your competitive and pricing views plug directly into the PO/Sponsor ROI model and positioning

**角色表 A**　[L130 competitive landscape report](PDLC-AWS-Discover#aws-l130)、[L131 pricing benchmark report](PDLC-AWS-Discover#aws-l131)　｜　**R**　未列

**配合关系**　- Business Analyst — your competitive and pricing data plug into their ROI model and market analysis · - Product Owner — consumes your reports into the vision and business case; they need to know which competitor segments they&#x27;re targeting · - Product Sponsor — will ask hard questions about positioning and price realism at the stage-gate

**交给下一判断**　Your reports become the foundation for the draft GTM plan you&#x27;ll own in Define and the pricing and packaging decisions that follow. The quality bar is that the PO can defend pricing assumptions in the business case by pointing to your benchmark rather than to gut feel. You&#x27;re done when the team can articulate not just &quot;what this is&quot; but &quot;who we beat and how we&#x27;re priced&quot; — the revenue shape of the bet is visible.

<a name="aws-2-define"></a>

## Define · [Define](PDLC-AWS-Define) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/sales-marketing.md)

**工作**　- GTM planning — initial — publish the draft GTM plan · - Feed the commercial model decision with pricing, packaging, and competitive reads · - Stay in sync with the PO and Sponsor on the signed product charter — positioning starts with the charter

**角色表 A**　[L198 draft GTM plan](PDLC-AWS-Define#aws-l198)　｜　**R**　未列

是否须参加 [L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199) 取决于是否实际执行所涉要求。

**配合关系**　- Product Sponsor — commercial model decision rides on your pricing and market reads · - Product Owner — consumes your GTM plan into roadmap sequencing and MVP scope · - Customer Support — your GTM plan shapes the support process model they&#x27;re writing

**交给下一判断**　You don&#x27;t own artifacts in Design, but your draft GTM plan becomes the foundation for the marketing collateral, launch announcement, and pricing/packaging plan you&#x27;ll produce in Launch. The quality bar is that the GTM plan is specific enough to brief an analyst on, not so generic it could apply to any product. You&#x27;re done when the commercial model is committed and the team knows what kind of launch this is.

<a name="aws-3-design"></a>

## Design · [Design](PDLC-AWS-Design) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/sales-marketing.md)

**工作**　- Read the approved design package as it comes together — positioning and demo design start here · - Track the build-vs-buy decision and vendor partnership agreement — vendor co-branding and commercial terms change messaging · - Update your draft GTM plan with the design-era clarity

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Product Owner — approved design package tells you what you&#x27;ll be selling · - Product Sponsor — their build-vs-buy and vendor decisions change the commercial narrative · - Customer Support — your evolving GTM plan and their support process model have to stay aligned

**交给下一判断**　You&#x27;re largely off-stage in Plan as well; your heavy work is in Launch. The quality bar is that when Launch starts, the GTM plan reflects the real product rather than the Discover-era framing. You&#x27;re done when you have a clear view of what will ship and a refreshed GTM direction to work from.

<a name="aws-4-plan"></a>

## Plan · [Plan](PDLC-AWS-Plan) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/sales-marketing.md)

**工作**　- Track the baselined schedule so GTM milestones (analyst briefings, battlecards, enablement) align to the launch window. · - Begin identifying design partners / early-access candidates you&#x27;ll formally engage in Build. · - Refresh positioning and messaging against any scope changes that emerged in Design / Plan. · - Align with Customer Support on joint onboarding readiness for the eventual beta/GA cohort.

**角色表 A**　未列　｜　**R**　未列

**配合关系**　- Product Sponsor — confirms commercial model and launch window commitment. · - Product Owner — keeps you informed of scope changes that affect positioning. · - Customer Support — joint planning for beta / early-access onboarding. · - Project Manager — you&#x27;re on the governance calendar so GTM prep stays in sync with delivery.

**交给下一判断**　In Build you formally commit design partners with the Sponsor and begin producing launch assets. In Verify you recruit the UAT / beta cohort with Customer Support. In Launch you execute. You know Plan is done when GTM milestones are on the governance calendar, early-partner candidates are identified, and positioning is current.

<a name="aws-5-build"></a>

## Build · [Build](PDLC-AWS-Build) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/sales-marketing.md)

**工作**　- Commit design partners / early-access customers with the Sponsor so feedback is real. · - Refine positioning and messaging against what&#x27;s actually being built. · - Begin drafting battlecards, demo scripts, launch comms, and enablement material. · - Stay close to the Product Owner so you know which features will and won&#x27;t be in the launch cohort.

**角色表 A**　未列　｜　**R**　[L396 committed design partners](PDLC-AWS-Build#aws-l396)

**配合关系**　- Product Sponsor — co-owns design-partner commitments; uses executive relationships to close. · - Product Owner — tells you what&#x27;s in/out so positioning stays honest. · - Customer Support — joint planning so design partners get a real onboarding experience. · - Project Manager — keeps GTM prep visible on the governance calendar.

**交给下一判断**　In Verify you co-recruit the UAT / beta cohort with Customer Support and pre-brief analysts/press with the Sponsor. You know Build is done when design partners are committed, positioning is current against the committed scope, and the Launch asset backlog is in flight.

<a name="aws-6-verify"></a>

## Verify · [Verify](PDLC-AWS-Verify) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/sales-marketing.md)

**工作**　- Pre-brief analysts, press, and reference customers jointly with the Sponsor so launch-day coverage is warm. · - Recruit and onboard the UAT / beta cohort jointly with Customer Support. · - Finalize launch collateral, battlecards, demo scripts, and internal enablement materials. · - Stay close to the Product Owner and launch-readiness status pack so positioning matches what&#x27;s actually shipping.

**角色表 A**　未列　｜　**R**　[L476 warmed market &amp; analyst briefings](PDLC-AWS-Verify#aws-l476)、[L492 recruited UAT cohort](PDLC-AWS-Verify#aws-l492)

**配合关系**　- Customer Support — co-owns UAT cohort recruitment and onboarding. · - Product Sponsor — co-owns analyst briefings; sets the narrative altitude. · - Product Owner — confirms shipping scope so positioning stays honest. · - Technical Writer — aligns on launch assets that reference user-facing documentation.

**交给下一判断**　In Launch you own the announcement, marketing collateral, customer communications, training, and sales-process cutover. You know Verify is done when analysts are warmed, the UAT cohort is active, and launch assets are approved and staged for release.

<a name="aws-7-launch"></a>

## Launch · [Launch](PDLC-AWS-Launch) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/sales-marketing.md)

**工作**　- Create marketing resources and battlecards so the field can sell from day one. · - Run the launch event — the external announcement with positioning, proof, and demos. · - Set pricing &amp; packaging with Product Owner and Product Sponsor so commercial terms match product value. · - Deliver internal enablement and training with Customer Support so both teams are certified at GA. · - Execute customer communications — announcement emails and in-product notices. · - Cut over sales processes to the new motion so revenue can actually be booked. · - Co-engage analysts and press with the Product Sponsor.

**角色表 A**　[L556 marketing collateral](PDLC-AWS-Launch#aws-l556)、[L557 launch announcement](PDLC-AWS-Launch#aws-l557)、[L558 pricing &amp; packaging plan](PDLC-AWS-Launch#aws-l558)、[L559 trained sales &amp; support teams](PDLC-AWS-Launch#aws-l559)、[L560 launch announcement emails/notices](PDLC-AWS-Launch#aws-l560)、[L566 live sales processes](PDLC-AWS-Launch#aws-l566)　｜　**R**　[L540 analyst/press coverage](PDLC-AWS-Launch#aws-l540)

**配合关系**　- Product Sponsor — bi-directional on pricing posture and analyst/press narrative. · - Product Owner — bi-directional on pricing, packaging, and launch sequencing. · - Customer Support — bi-directional on field enablement and cutover readiness. · - Technical Writer — bi-directional on messaging, collateral, and doc consistency. · - UI/UX Designer — bi-directional on in-product copy and visual assets.

**交给下一判断**　You exit Launch with a certified field, live sales motion, and launched narrative in-market. Carry that into Operate&#x27;s revenue/ARR tracking, win-loss analysis, and renewal/expansion motion — Launch was the opening; Operate is where pipeline, win rate, and NRR get earned quarter after quarter.

<a name="aws-8-operate"></a>

## Operate · [Operate](PDLC-AWS-Operate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/sales-marketing.md)

**工作**　- Drive revenue and ARR tracking with the Product Sponsor so the commercial scorecard is trustworthy. · - Run win/loss analysis to figure out why deals win or slip — and route learnings back to Product. · - Co-drive renewal and expansion management with Customer Support so retention is proactive. · - Maintain field enablement — battlecards, pricing, competitive intel — through the operating cadence.

**角色表 A**　[L625 win-loss insights](PDLC-AWS-Operate#aws-l625)　｜　**R**　[L606 revenue report](PDLC-AWS-Operate#aws-l606)、[L624 renewal &amp; expansion bookings](PDLC-AWS-Operate#aws-l624)

**配合关系**　- Product Sponsor — bi-directional on revenue, pipeline, and commercial posture. · - Customer Support — bi-directional on renewal, expansion, and customer health. · - Product Owner — bi-directional on win/loss signal and roadmap implications. · - Business Analyst — bi-directional on margin, CAC/LTV, and benefits work.

**交给下一判断**　You exit Operate with commercial evidence — revenue trajectory, win/loss patterns, retention posture. Carry that into Iterate&#x27;s user feedback log, NPS work, and feedback insights — the field signal you carry is high-leverage input into the next cycle&#x27;s opportunity backlog.

<a name="aws-9-iterate"></a>

## Iterate · [Iterate](PDLC-AWS-Iterate) · [阶段卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/sales-marketing.md)

**工作**　- Document user feedback with Customer Support — the structured VoC record. · - Run customer-success check-ins and NPS with Customer Support so retention signal is quantified. · - Feed win/loss and competitive patterns into the next-cycle opportunity backlog. · - Refine positioning, pricing, and competitive stance based on a cycle&#x27;s worth of field evidence.

**角色表 A**　未列　｜　**R**　[L706 user feedback log](PDLC-AWS-Iterate#aws-l706)、[L707 NPS &amp; health scores](PDLC-AWS-Iterate#aws-l707)

**配合关系**　- Customer Support — bi-directional on VoC, NPS, and retention signal. · - Product Owner — bi-directional on field learnings that belong in the updated roadmap. · - Business Analyst — bi-directional on feedback insights and trend analysis. · - Product Sponsor — bi-directional on commercial posture and portfolio decisions.

**交给下一判断**　You exit Iterate with a cycle of commercial and customer evidence. Carry that into the next Discover cycle&#x27;s market analysis, competitive landscape, and pricing benchmark work — field signal is where positioning and pricing hypotheses get pressure-tested before the next cycle invests in them.
