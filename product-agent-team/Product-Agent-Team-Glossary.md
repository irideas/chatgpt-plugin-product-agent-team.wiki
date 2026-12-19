# Glossary

英文是本册的术语主称，首次出现附中文释义；相同英文在正文、图和案例中保持同一含义。下列定义是本册用法，注明来源处只借用相应的专业区别，不代替具体 Product 的制度、权源或实际证据。可从这页查词，也可沿每节的近邻判断检验自己是否区分了关键条件。

## 组织、任职与权力

- **Owner**（人类委托人）：在有效权源覆盖的范围内发出 Mandate、决定委托涉及的价值与关键承诺，并保留未授出的决定。发出委托不使其取得外部业务裁定权。AWS 样例的 **Product Owner** 是维护目标、Backlog 及次序的一种专业 Role；只知道该称谓，不能认定他就是本册的 Owner 或有权批准 Launch。
- **Personal Agent**（个人代理智能体）：为个人持续提供协助的智能体；能理解或提出建议不等于获准代表对方。**Delegate**（委托代理岗）是 Owner 一侧处理有界委托的 Post。获得有效任职的 Personal Agent，可在当期 Mandate 内主动澄清意图、准确交接、查明并推进纠正偏差；不能自行改承诺或替 Chief 审定专业工作。
- **Product Agent Team**（产品智能体团队）：围绕具体 Product 承担专业工作的组织。设一个 **Chief** Post 和至少一个 **Worker** Post。Chief 对组织、专业分工和整体交付负责；Worker 承担有界的专业职责。同一 Member 可以在条件相容时兼任，所需独立性另证。Owner 和 Delegate 不因此成为团队内部 Post；工具、模型和宿主不定义团队。
- **Role Family**（角色族）：便于查找和维护相近专业知识的集合，不是汇报层级。**Role**（专业角色）：抽象、可复用的一组专业职责。**Role Profile**（角色要求说明）：说明某类情形适用的职责、能力和限制，不设岗位、不任人。
- **Post**（岗位）：具体组织中独立于担任者的责任位置。**Member**（成员）：实际参与的人或智能体。成员身份、实际任职和本次能作哪些决定分别认定；同模型的另一实例不会承继先前 Member 的履职证据或具名授权。
- **Mandate**（委托）：对所求结果、范围、允许采取的行动和保留决定的有效安排。**Authority**（权力）：按有效依据对具体事项作决定或实施相应行动的权限，有对象、目的、时段及条件。**Decision Rights**（决策权分配）：谁能就哪一事项作哪类决定。**Delegation**（授权委托）：有权者授他人在界内代行，不当然转走全部权力或答责。
- **Responsibility**（职责）：应当承担的工作、结果及必要纠正。**Accountability**（答责）：就相应专业结果或决定说明并承担后果。同一项交件里，履行、答责与改变产品承诺可能分属不同主体。
- **Competence**（胜任）：在明确工作条件下有证据表明，某个 Member 能承担相应判断、履行和纠正；能运行 Tool、曾在提示后修正或偶然答对不覆盖所有职责。**Independence**（独立性）：针对一项判断，实际参与关系及自行取得、解释证据的方式，符合本次适用的独立要求。使用共用规格和工具不取消独立性；如果要求未参与实现，实现者改用另一个 Post 署名也不满足。

**判法**：两份核验报告同样正确，一份独立发现了错配，另一份在他人指出错配后准确复现。两份都可能供同一决定参考，只有第一份能直接证明这次独立发现；两人的签认权仍另查。参照 [W3C ORG §§5.3.4–5.3.6](https://www.w3.org/TR/vocab-org/#class-membership) 的组织关系与 [AWS 固定版 Product Owner 角色卡](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/roles/product-owner.md)；两者都不授予本产品的业务权。

## Product、承诺与模型

- **Product**（产品）：为确定使用者持续提供可依赖结果与行为的对象；换版本不自动解除仍有效的承诺。**Project**（项目）是目的与终点明确的临时工作。**Development Cycle**（研发轮次）围绕一组可共同判定的研发结果组织，不等于发了一个版。**Initiative**（举措）是值得选择、比较或投入的行动方向，可以没有独立 Project。
- **Opportunity**（机会）：事实支持、值得进一步比较能否改善某种处境的问题，不是既定功能。**Vision**（愿景）是长期方向；**Product Goal**（产品目标）是可判的目标状态或使用效果；**Outcome Hypothesis**（结果假设）是对某项改变是否能带来目标效果的可检验解释。**Roadmap**（路线图）表达未来取舍与顺序，不由列入而产生承诺。
- **Scope**（范围）：界定受益者、对象、入口、情形和限制。长期定位、有效承诺、获准研究或试验的范围、真实开放范围、证据覆盖可以各不相同，不能用最小的一项倒推只欠用户这么多。
- **Business Capability**（业务能力）是组织在现实条件下可以持续取得的业务结果；**Product Capability**（产品能力）是使用者在给定条件下可依赖 Product 取得的结果或行为。**Feature**（产品特性）是相关方能够辨认其价值的产品特征。Feature 与 Product Capability 可以多对多；**Increment**（产品增量）是相对已知起点、在必要组合中可以共同使用的真实产品进展，不因能够交验就向用户开放。
- **Concept Model**（概念模型）说明词义和关系。**Domain Model**（领域模型）说明真正相关的对象、规则、事件、事实与业务权源；**Product Model**（产品模型）组织 Product 的价值、范围、能力与承诺；**Requirements Model**（需求模型）表达应满足的行为、约束和分支；**Design Model**（设计模型）说明方案怎样兑现；**Data Model**（数据模型）表达可区分、可关联和可维护的信息。后五者是专业视角，不要求五份文件；Concept Model 可以辅助说明。
- **Entity**（实体）需要跨变化认回同一业务对象；**Value Object**（值对象）在指定语境按值是否相等判断。**Business Rule**（业务规则）说明什么允许、禁止、必须或可由原事实推出；**Business Fact**（业务事实）是对该对象在相应范围及时点实际成立什么的断言。**Domain Event**（领域事件）是业务上可识别的一次发生。发生、生效、获知、通知和记录的时间可以各异，同一通知重复送达不因此增加业务事件。

**判法**：失去一个 Feature 以后，若另一入口在同一人群、同一对象和适用正反情形下仍能等效提供承诺，不能只凭按钮消失判定 Product Capability 丧失。反过来，保留了两个入口也不能证明其中任一能让丢失凭证的人查到结果。领域术语参照 [Eric Evans, DDD Reference 作者官网下载页](https://www.domainlanguage.com/ddd/reference/) 2015 年版印刷页 11–13：Entities、Value Objects、Domain Events。

## Requirements、基线与效力

- **Requirement**（要求）：对需要满足的行为、质量或约束的陈述内容。**Requirement Statement**（需求陈述）是直接表达方式。**Use Case**（用例）围绕外部参与者目标描述交互；**Scenario**（情景）说明在给定条件下出现的一条可能或实际路径；**User Story**（用户故事）从受益方展开需要和价值，**Job to Be Done**（情境中要达成的进展）聚焦人在处境中希望完成的事；都不能替代完整规则或义务。
- **Specification**（规格）：针对明确对象、有组织且可共同判定的一组要求。草案也可以是一份规格。**Current Specification**（现行规格）是对确切对象、用途和时点已经有效的完整要求，可来自采用的基线、直接适用的契约或制度、有效例外及过渡条件；不从文件名、批准日期或软件版本号猜。
- **Baseline**（基线）：可辨识、稳定并受变更控制的参照配置。**Requirements Baseline**（需求基线）：本册特指由有权者为明确用途正式核定的 Requirements 配置，保留确切修订与变更历史。单存评议快照或选一个测量比较起点，不是对 Requirements 的正式核定。IREB 定义强调稳定与变更控制；正式核定是本册的效力条件。已核定的 Requirements Baseline 何时、对谁、在何环境生效，仍须查实际 Adoption 条件。
- **Adoption**（采用）：有权方将确切规则、方法或条件纳入某个工作范围；得到一个版本、试用、当期生效和实际履行各有证据。不采用一套新的通用包，也不能解除本来就直接适用的义务。
- **Acceptance Criteria**（接受判据）：约定在哪些条件下、观察到什么能支持通过或反证；证据不足可以未知。**Definition of Done**（完成条件）针对确切交件规定什么才算完成，不能把完整流程或另一份合格报告当成交件本身满足条件。**Transition Requirement**（过渡要求）只为从旧条件安全过渡而适用；结束要证约定的退出条件，仍有效的历史查证、保护或支持独立持续。

**判法**：隔离环境已准按新基线核验，不表示正式服务的现行义务已改；晚收到决定不把它的生效日移晚，软件切换或回退也不使有效义务自行改变。参照 [IREB CPRE Glossary](https://cpre.ireb.org/en/downloads-and-resources/glossary) 与 [IIBA《Business Analysis Standard》§4.4.2](https://www.iiba.org/knowledgehub/the-business-analysis-standard/4-implementing-business-analysis/4-4-understanding-requirements-and-designs/)；按用途分需求，和按被规定的对象或系统义务性质划分，不是同一条分类轴。

## PDLC、制品与证据

- **PDLC**（Product Development Life Cycle，产品开发生命周期）在本册指从 **Discover** 到 **Iterate** 的专业范围。**Phase**（阶段）组织一类专业待判问题，**Stage Gate**（阶段决定点）由有效安排规定，并非阶段名称自带审批。阶段达到目的、评议完成、获准继续、下游具备开始条件和已开始是不同事实；Phase Exit Criteria 不证明获准开始后段。
- **Discover**（发现）判断问题和值得检验的效果；**Define**（定义）界定 Product 将承担什么以及如何判定；**Design**（设计）解释哪种方案和权责组合可以兑现。**Plan**（策划）查实际承担者、依赖、资源和可观察条件；**Build**（构建）形成可取得的确切组合；**Verify**（验证阶段）对该候选按现行判据取证。**Launch**（开放）查许可、部署和适格用户入口；**Operate**（运行）维持服务并处理真实偏差；**Iterate**（迭代）对照实际影响，分别纠正旧承诺偏差、重审新选择和保留可复用知识。本册范围到 Iterate。
- **Activity**（活动）是有目的的工作；**Artifact**（工作产物）是可辨认、可使用或维护的产出；**Outcome**（结果）是前述工作所要达到、可以独立判断的状态、效果或有权决定。它们并非一一对应；一份 Artifact 不因文件名称就使 Outcome 成立。
- **Candidate**（候选）是可辨识并可用于指定用途的组合。**Release Candidate**（拟发布候选）是拟用于正式开放判断的确切版本与相应条件，这个身份不证明已获批准或已开放；隔离候选不因验证通过自动变成 Release Candidate。**Actual Configuration**（实际配置）指某入口、环境和时点真正加载或生效的设置及依赖绑定；与软件制品、实际数据及外部来源一起辨认受检对象，不由计划、分支名或配置文件存在推定。
- **Dependency**（依赖）说明某项判断或行动为什么需要特定条件、材料或前序结果；缺项限制的是受它影响的工作，不必阻塞无关部分。**Work Environment**（工作环境）是可按约取得原件、使用工具并开展工作的实际条件；环境存在，不等于负责的 Member 有权进入或确实能处理对应对象。
- **Provenance**（生成来源证据）：说明确切 Artifact 由谁或由什么构建平台、依何种定义和已记载的输入形成。软件构建的 Provenance 不证明运行时实际装入何种配置、用户经哪条真实入口取得何种结果。**Evidence**（证据）是原件或事实与一项具体主张的支持关系；应能指出对象、时点、环境及所覆盖和缺失的条件。
- **Authoritative Source**（权威来源）：依适用规则或有效授权、就相应事实具有确认效力且能核对象、时点与范围的来源。转述可追到原件时，只在实际覆盖范围内支持取证；持副本、知道结果或负责支持都不转移裁定权。**Receipt**（回执）只支持其可核记录所指节点对相应交互的接收或受理；本入口回执不推后续节点、业务终态或用户取得结果。
- **Verification**（符合性核验）问指定对象对有效要求是否符合；**Validation**（适用性确认）问目标、方案或成品在相应使用情境中能否满足真实需要。核验保留符合、反证和未知；隔离核验不能把真实用户纳入证据覆盖，条件变化后的旧证能否沿用要查实际关联和有效规则。

**判法**：同一程序 B17，第一次真加载 C1 且可查权威终态，第二次变 C2 而只能看到 Receipt。旧结论对 C1 保留；不能宣布 C2 同样符合，也不能假装已观察到 C2 的具体错报。参照 [SLSA v1.1 Provenance 的 Purpose／Model（固定旧版）](https://slsa.dev/spec/v1.1/provenance#purpose)、[NASA Product Verification §5.3](https://www.nasa.gov/reference/5-3-product-verification/) 与 [Product Validation §5.4](https://www.nasa.gov/reference/5-4-product-validation/)。

## 接受、开放、接手与恢复

- **Approval**（批准）是有权者针对明确对象和范围给出许可；可已决定但未生效，也可能只是“条件齐再议”而尚未批准。**Acceptance**（接受）是有权接收方对确切对象、用途与已约定结果作出的有效接收。接受能如实证明不合格的报告、拒收 Candidate、未许可 Launch 可以同时成立。
- **Deployment**（部署）是确定制品与配置实际在环境生效。判定 **Launch** 实际成立，还须有对指定范围生效的许可，且适格用户能经约定真实入口取得相应服务。**Actual Access**（实际可达）不等于 **Actual Use**（实际使用），也不等于使用效果；服务已按约实际提供，适用的支持责任不等第一笔使用。
- **Handoff**（实际交接）是将未完工作、有效依据与明确处置责任交给后续承担者，且其真实取得合法入口、原件、资源和必要处置能力，并在范围内实际接下。安排已有效但新任取不到证据，是责任已归而履职受阻；已读消息、收到告警不算接手。原人继续履职而没有转移责任，不需虚构一次 Handoff。
- **Correction**（纠正）改变有错的行为、记录或判断，保留已发生的偏差。**Recovery**（恢复）须在具体现实入口以适用条件复验受影响行为已恢复；“修订已发”“组件重启”“状态改绿”均不足。实际已经受影响的人或在途事项是否得到补救、谁继续承担，各有独立事实。
- **Outcome Measure**（效果度量）要有可比较的观察单位、分母、人群、时段与来源。它回答某项 Product Goal 或 Outcome Hypothesis 能否得到实际证据；数字改善不证明由 Feature 造成，不能抵消一个确证违约，也不自行使新承诺生效。

**判法**：B 已部署且直连可用，正式人群入口仍指 A，就不能报 B 对这群人已经 Launch。收到故障告警只能报收件；发现同一正式入口已恢复，不代表每个受影响居民都得知了正确结果。

## 专业实践、裁剪与 AI 自主

- **Practice**（专业实践）：为反复出现的专业问题，组织可解释、复用、检验和改进的一组做法。**Method**（方法）在窄义上解释怎样取证、推理或构造以解决一项专业问题，宽义上可组织互补 Practices。**Technique**（专业手段）帮助解决具体难点，**Procedure**（规程）在适用条件下规定如何开展或交证，**Tool**（工具）支持动作。四者不构成固定的包含链；专业判断不由表格、脚本或工具名产生。
- **Policy / Principle / Standard / Guideline / Checklist / Template**（政策／原则／规范／指导／查项／模板）各可承载不同知识，约束效力须追生效依据。有效约定允许且证据能保护同一义务时可以等效换做法；有权准一次例外也不意味着实际符合或永久改约。
- **Generic Product Engineering System**（通用产品研发工程体系）：可跨 Product 持续维护、选择和采用的规则、实践、资产与适用知识，不等于运行工具、目录或已实例化的工作环境。它交付的是可采用、可检验的工程条件；产品团队的 Adoption、实际履行和用户结果各查其证。内容新发布、真实采用或发现方法失效，不会自动把旧产品的适用结论或既有义务一起改掉。
- **Autonomy**（自主程度）指一项明确工作中 AI 和人分别承担什么判断；**Coverage**（覆盖范围）指这种分工从单一角色、单一阶段、跨阶段实际交接，到 Discover–Iterate 相互衔接的范围。两轴相互独立。更多活动使用 AI 不等于其中某项更自主，参与比例和选定等级都不授予业务权力。
- AWS 样例的 **L0** 指该项工作全人工，**L1** 指 AI 起草、人完成实质定稿，**L2** 指 AI 交完整产物、人能在采用前有效复核，**L3** 指在限定条件内常规事项自主、达到事先可辨的例外时由有权且实际可接的人介入。L3 不是下放所有人类决定，也不是整个团队的一项永久评级。
- **Human Oversight**（人类监督）须能辨认应阻止的后果，及时取得原件并在效力发生前真正使限制生效。只收消息或事后才看见可以支持后续纠正，但不能报已经预防。约定要求逐项采用前复核时，工具机械校验不能替代该独立人判。

**判法**：下游实际取得并按约使用上游的 Artifact，而采用前仍由人有效复核：Coverage 可以扩大，仍是 L2。只发出材料不证跨阶段工作已接上。复用 Practice 时只带能说明条件的方法和获准资产，不沿用另一 Product 的通过、许可或角色签认。参照 [OMG Essence 1.2 Method §9.3.2.12](https://www.omg.org/spec/Essence/1.2/PDF#page=97)、[Practice §9.3.2.15](https://www.omg.org/spec/Essence/1.2/PDF#page=99) 与 [AWS 固定版 Autonomy／Coverage 两轴](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/adoption/maturity-model.md)；这些不是本 Product 的权限表。

## 独立预约案例用语

以下仅用于合成的会议室预约说明，不代表真实场地制度或已有产品。

- **User**（预约人）是提出和确认本人预约操作的适格使用者。**Venue Operator**（场地方）在本例保留分配、改期、取消与释放占用的最终业务裁定；其适用裁决及生效记录才是相应事实的 Authoritative Source。Product 可以合法转交、查询和回告，但不能以本地 Receipt 替代裁决。**Support**（支持方）只按实际接手、所获权限和同件依据处理争议。
- **Reservation**（预约）是在此例可跨改期识别的连续业务对象。**Arrangement**（安排）是这一预约中一次具体生效的房间和使用时段，拥有自己的身份与效期。**Operation**（原操作）是一笔可追查请求；重送原 Operation 不等于新的用户确认。

**判法**：B v1 改期后，B v3 又回到原时段，二者时段值相同但生效安排不同；仅覆盖 v1 的旧确认不能撤销 v3。若改的只是标题且确认对象、规则和效期均未改变，不能仅按记录修订号拒绝本来合法的操作。若只见 Receipt，应保留业务结果未知，而不是从未知推出已经拒绝或再次提交安全。

[回到本册读路](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team) · [查专业参考](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Reference) · [读独立预约案例](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-cases--meeting-room-reservation--External-Allocation-and-Late-Cancellation)
