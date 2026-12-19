# Formats 与分发 · 为什么手册里有，执行者却可能没拿到

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

## 一个入口可以同时携带不同效力的内容

以下按 [Formats](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/formats.md) 的原名对读。Fully covers 指典型表达可承担的内容，仍须核实手上这一版的范围和生效依据。Partially covers 需要定位缺口，Typically missing 是待查项。旧产品从实际配置和有效规格接续，新机会可从已有论证起步。材料同名不构成重复批准，分享就绪条件也不许可向特定人披露。见[规格对象与表达边界](PDLC-06-Requirements#pdlc-s149a)、[事实源与写回](PDLC-04-Practices#pdlc-s110a)。

### PRFAQ (press release + FAQ)

- **Fully covers:** [L119 opportunity brief](PDLC-AWS-Discover#aws-l119), [L120 vision statement](PDLC-AWS-Discover#aws-l120), [L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121).
- **Partially covers:** [L126 validated problem statement](PDLC-AWS-Discover#aws-l126), [L122 business case](PDLC-AWS-Discover#aws-l122), [L129 user personas](PDLC-AWS-Discover#aws-l129) (implicit in the customer voice).
- **Typically missing:** [L128 ROI model](PDLC-AWS-Discover#aws-l128), [L125 market analysis report](PDLC-AWS-Discover#aws-l125), [L124 feasibility memo](PDLC-AWS-Discover#aws-l124), [L123 stakeholder map](PDLC-AWS-Discover#aws-l123).

### PRD (product requirements document)

- **Fully covers:** [L173 requirements document](PDLC-AWS-Define#aws-l173).
- **Partially covers:** [L172 MVP scope statement](PDLC-AWS-Define#aws-l172), [L184 NFR document](PDLC-AWS-Define#aws-l184), [L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175), [L171 KPI definitions](PDLC-AWS-Define#aws-l171).
- **Typically missing:** [L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121), [L170 product roadmap](PDLC-AWS-Define#aws-l170), [L191 effort estimates](PDLC-AWS-Define#aws-l191), [L185 dependency list](PDLC-AWS-Define#aws-l185).

### 6-pager / executive memo

- **Fully covers:** [L119 opportunity brief](PDLC-AWS-Discover#aws-l119), [L137 strategic alignment statement](PDLC-AWS-Discover#aws-l137).
- **Partially covers:** [L122 business case](PDLC-AWS-Discover#aws-l122), [L128 ROI model](PDLC-AWS-Discover#aws-l128), [L130 competitive landscape report](PDLC-AWS-Discover#aws-l130).
- **Typically missing:** [L126 validated problem statement](PDLC-AWS-Discover#aws-l126), [L129 user personas](PDLC-AWS-Discover#aws-l129), [L124 feasibility memo](PDLC-AWS-Discover#aws-l124).

### Lean canvas / business model canvas

- **Fully covers:** [L127 opportunity sizing](PDLC-AWS-Discover#aws-l127).
- **Partially covers:** [L122 business case](PDLC-AWS-Discover#aws-l122), [L129 user personas](PDLC-AWS-Discover#aws-l129), [L131 pricing benchmark report](PDLC-AWS-Discover#aws-l131).
- **Typically missing:** [L120 vision statement](PDLC-AWS-Discover#aws-l120), [L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121), [L126 validated problem statement](PDLC-AWS-Discover#aws-l126), [L128 ROI model](PDLC-AWS-Discover#aws-l128).

### Opportunity canvas / Jobs-to-be-Done statement

- **Fully covers:** [L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121), [L126 validated problem statement](PDLC-AWS-Discover#aws-l126) (hypothesized form).
- **Partially covers:** [L119 opportunity brief](PDLC-AWS-Discover#aws-l119), [L129 user personas](PDLC-AWS-Discover#aws-l129).
- **Typically missing:** [L122 business case](PDLC-AWS-Discover#aws-l122), [L120 vision statement](PDLC-AWS-Discover#aws-l120), [L128 ROI model](PDLC-AWS-Discover#aws-l128).

### Wireframes / design mocks

- **Fully covers:** [L261 visual design mockups](PDLC-AWS-Design#aws-l261).
- **Partially covers:** [L259 IA spec](PDLC-AWS-Design#aws-l259), [L262 interactive prototype](PDLC-AWS-Design#aws-l262), [L260 design specification](PDLC-AWS-Design#aws-l260).
- **Typically missing:** [L258 journey map / service blueprint](PDLC-AWS-Design#aws-l258), [L263 usability findings](PDLC-AWS-Design#aws-l263), [L264 accessibility design report](PDLC-AWS-Design#aws-l264).

### User story map

- **Fully covers:** [L170 product roadmap](PDLC-AWS-Define#aws-l170).
- **Partially covers:** [L172 MVP scope statement](PDLC-AWS-Define#aws-l172), the backlog entries consumed in Plan.
- **Typically missing:** [L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175), [L184 NFR document](PDLC-AWS-Define#aws-l184), [L191 effort estimates](PDLC-AWS-Define#aws-l191).

### ADR / RFC

- **Fully covers:** An entry in [L250 architecture document](PDLC-AWS-Design#aws-l250), [L276 decision log from design reviews](PDLC-AWS-Design#aws-l276).
- **Partially covers:** [L250 architecture document](PDLC-AWS-Design#aws-l250) (one decision's worth), [L242 build-vs-buy decision](PDLC-AWS-Design#aws-l242).
- **Typically missing:** The broader design package (API spec, data model, threat model).

### OKRs / objectives document

- **Fully covers:** [L171 KPI definitions](PDLC-AWS-Define#aws-l171) (lagging measures), approximations of the [L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121) (leading).
- **Partially covers:** [L122 business case](PDLC-AWS-Discover#aws-l122) success framing, [L137 strategic alignment statement](PDLC-AWS-Discover#aws-l137).
- **Typically missing:** Everything about *how* — requirements, scope, roadmap, plan, and the per-phase handoffs.

---

## 按收件用途组合

同一份材料可被多个组合使用。一个 Bundle 满足本身的分享条件，仍要查版本相容、目标读者权限和实际接收。

### Vision bundle

**Intended reader:** Executive sponsors deciding whether to fund further Discover.

- [L119 opportunity brief](PDLC-AWS-Discover#aws-l119)
- [L122 business case](PDLC-AWS-Discover#aws-l122)
- [L128 ROI model](PDLC-AWS-Discover#aws-l128)
- [L137 strategic alignment statement](PDLC-AWS-Discover#aws-l137)
- [L126 validated problem statement](PDLC-AWS-Discover#aws-l126)

**Ready to share when:** every artifact's Definition of Done is green and the business case references the ROI model by version.

### Kickoff bundle

**Intended reader:** An incoming delivery team at Plan start.

- [L168 signed product charter](PDLC-AWS-Define#aws-l168)
- [L170 product roadmap](PDLC-AWS-Define#aws-l170)
- [L172 MVP scope statement](PDLC-AWS-Define#aws-l172)
- [L171 KPI definitions](PDLC-AWS-Define#aws-l171)
- [L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175)
- [L338 risk register](PDLC-AWS-Plan#aws-l338)
- [L185 dependency list](PDLC-AWS-Define#aws-l185)

**Ready to share when:** the charter is signed, the MVP scope is stable, and KPIs are instrumented (or explicitly planned for instrumentation in Build).

### Build-start bundle

**Intended reader:** Engineering, QA, and design partners starting Build.

- [L265 approved design package](PDLC-AWS-Design#aws-l265)
- [L266 build-ready package](PDLC-AWS-Design#aws-l266)
- [L254 API specification](PDLC-AWS-Design#aws-l254)
- [L253 data model](PDLC-AWS-Design#aws-l253)
- [L184 NFR document](PDLC-AWS-Define#aws-l184)
- [L339 test plan](PDLC-AWS-Plan#aws-l339)
- [L329 feature flag plan](PDLC-AWS-Plan#aws-l329)
- [L328 telemetry plan](PDLC-AWS-Plan#aws-l328)

**Ready to share when:** the Design exit checklist passes.

### Design-partner bundle

**Intended reader:** Early customers invited to co-create or validate.

- [L120 vision statement](PDLC-AWS-Discover#aws-l120)
- [L129 user personas](PDLC-AWS-Discover#aws-l129)
- [L262 interactive prototype](PDLC-AWS-Design#aws-l262)
- [L258 journey map / service blueprint](PDLC-AWS-Design#aws-l258)

**Ready to share when:** the prototype is shareable in the target environment and the vision is stable enough to survive customer feedback.

### Launch-readiness bundle

**Intended reader:** Go/no-go reviewers at the Launch gate.

- [L472 launch-readiness assessment](PDLC-AWS-Verify#aws-l472)
- [L495 verified KPI telemetry](PDLC-AWS-Verify#aws-l495)
- [L475 approved known-issues &amp; risk acceptance](PDLC-AWS-Verify#aws-l475)
- [L542 rollback safety sign-off](PDLC-AWS-Launch#aws-l542)
- [L546 go/no-go decision package](PDLC-AWS-Launch#aws-l546)

**Ready to share when:** the Verify exit checklist passes.

### Board / investor bundle

**Intended reader:** Board or investor update. Use sparingly — high-stakes, high-visibility.

- [L536 board/investor launch narrative](PDLC-AWS-Launch#aws-l536)
- [L606 revenue report](PDLC-AWS-Operate#aws-l606)
- [L604 operational performance review](PDLC-AWS-Operate#aws-l604)
- [L687 updated roadmap](PDLC-AWS-Iterate#aws-l687)

**Ready to share when:** metrics are current within the board's reporting window and the narrative references them by date.

---

## 两种委托与四层证据

**从构想到 Plan。** [product-ideation-to-planning](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/plugin/commands/product-ideation-to-planning.md) 从愿景或待澄清的起点展开，组织 Discover 至 Plan 的多种专业输入。**从存量到指定目标。** [drive-product-phase](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/plugin/commands/drive-product-phase.md) 先判断既有产品、材料和缺口，再按目标补齐工作。两者均是样例约束。若现成论证只适用于旧授权，就局部重开；若已有可复用的组合证据，无须为符合文件顺序重做。

**源资料。** 根册记录角色、阶段、成果和裁剪。[安装包导引](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/plugin/README.md) 用约数描述规模，不能据此否定固定 Git 中的对象。[Navigator](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/plugin/skills/ai-pdlc-navigator/SKILL.md) 支持查阅、规划和评估，角色配置规定了该例的分工。组织中的 Chief 与 Worker 不由这组文件名产生。

**分发物。** 比较两个内容树和根册。两个导航树的总流程入口都是符号链接。各自都缺 [L402 MVP](PDLC-AWS-Build#aws-l402)，另 285 张成果卡去掉根卡的 Accelerated MVP 说明后才与副本逐字节一致。例如 [L119 opportunity brief](PDLC-AWS-Discover#aws-l119) 在满足条件时可由其他材料覆盖。只读副本可能把可合载误当成必须另写。相反，找不到 MVP 卡也不能免除核心旅程真实可用的要求。

**装载与运行。** [打包定义](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/Makefile) 对插件源树解引用并检查结果。解引用能使已有链接成为实物，不能自动创造缺页。即使内置材料相同，仍要核当前会话取用的版本、有效配置、可用工具和真实数据权。[看板](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/templates/dashboard/README.md) 汇集状态。人工待审登记可以证明留有待决项，不能代签、证明看板已同步，或证明接手人已能处置。

**实际后果。** 同一包部署两次，若一处仍读取旧摘要，先定位分发、装载与实际取用的差别，不能直接归咎于共同规则。若二者均正确取用且在同样适用条件下都掩盖同类反例，才有理由重查规则。见[从源文件到实际采用](PDLC-04-Practices#pdlc-s123a)、[实际承接](PDLC-07-Operations#pdlc-s229a)。本附录没有验证任何宿主的安装、自动派工或持续运行。
