# PDLC 各 Phase 的 Activity、Artifact 与 Outcome

一份验证报告如实记录了候选违反一项不可豁免的要求。测试人员完成了约定的检查，开发人员有了修正依据，放行人据此决定暂缓。**检查可以完成，评议可以办结，候选仍未达到开放要求。** 这三个结论各自回答一个问题。要判断一轮研发走到了哪里，关键在于哪一项承诺已经有了什么根据，谁可以据此作出下一项判断。

## 九阶段组织的是九类专业问题

**九个 Phase 不是九条批准。** [主线的三个连续读段](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team#%E4%B8%BB%E7%BA%BF%E5%B8%A6%E7%9D%80%E5%89%8D%E4%B8%80%E6%AE%B5%E6%88%90%E7%AB%8B%E7%9A%84%E5%88%A4%E6%96%AD%E5%BE%80%E4%B8%8B%E8%AF%BB) 解释每个判断需要前段的什么依据，新证据应退回哪里。已按约实际提供服务即承担已经生效的支持，旧承诺及实际使用分别取证。

九阶段的名称和活动参照 [AWS Samples 的 AI-PDLC 手册固定版本](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md)。该样例按新产品展开，涵盖商业、工程及运行工作。本章沿用其阶段划分，以 Product Agent Team 的视角解释各专业的贡献怎样共同支持一个结果。哪些贡献适用、谁有决定权、何时必须取得独立意见，取决于具体产品的承诺、采用的规范和有效授权。文中的情境均为合成例。

阶段按共同目的组织工作。活动空间（Activity Space）表示需要覆盖的某类工作，Practice 说明解决这类问题可以依靠什么方法。例如，同一项测试实践可以在定义时暴露歧义，在设计时揭示不可观察的状态，在构建时检查组件协作，在验证时对指定候选作出判断。四次贡献可以沿用同一个反例，各自取得的成果不同。能设计出揭露错误的试验，不代表试验已经执行。

### 从做过的工作到可以核实的结果

- **Activity**是为实现明确专业目的开展的工作。评审一版要求时，业务分析人员核对规则来源，测试人员用边界情形检验歧义，实施人员判断哪些外部保证尚未取得。这些贡献共同影响能否采用该版要求。
- **Artifact**是可取得、可检查的对象。规格、异议记录、可以运行的制品和可用的环境都属于这一类。它们有各自的版本、内容和使用条件。
- **Outcome**是与目的有关、能够核实的决定或状态。例如某版要求已获准用于设计，或者实施方已确认能在给定条件下承担其部分。一次评议可以同时取得这两个结果，也可能只取得其中之一。

本章用**成果**统称工作产物和过程结果。具体委托约定交给某方、可按条件核实的内容构成交付物。一次活动可形成多件产物，多项活动也可能共同促成一个结果。决定和记录可以同处一份文件，决定的效力取决于决定人、所指版本、范围及生效条件。原始观察在支持或反驳某个具体判断时成为证据，专业意见则说明依据这些证据能得出什么结论。

**Definition of Done（Definition of Done，DoD）**规定一项成果须具备哪些内容、质量、检查依据或必要签认，才能认定完成。**Acceptance Criteria**说明受评对象应当怎样满足约定用途。两者可以引用同一条规则。例如，配送服务承诺“受理后 24 小时内由收件人签收”。若双方对受理时点、有效签收和恰满 24 小时的处理已有一致依据，这条条件就可以用来区分按时与逾期。某件货物第 20 小时发出、第 30 小时签收，说明这一次逾期。验收活动可以据此形成明确的否定意见。接收方是否已正式退回该交付，仍取决于相应权限和实际决定。

## 专业目的达到以后，何时可以进入下一阶段

```mermaid
flowchart LR
  accTitle: Design 与 Plan 之间的依赖
  accDescr: Design 成果共同支持专业判断。有效 Authority 及实际接手条件是另外两项。三者都在同一范围内才证明可以开始，实际开始另证。
  D["Design · 一致的 Requirement 与方案"] --> S["Plan · 同一范围可开始"]
  A["Authority · 允许开始的动作"] --> S
  H["实际接手 · 输入、能力、权限与环境"] --> S
  S -.-> E["Evidence · 接收方真正开展专业工作"]
```

*图只连判断依据，不规定签认次序；Authority 可能早已对该动作生效。*

用一项合成情境检验图里的 Design 条件，界面允许取消一笔原申请，接口却只按资源和时段删除记录。如果原申请已撤销、同一时段又分给别人，重复送达的旧指令就可能删掉新记录。即便两份材料分别有完整签认，实施方仍无法据此安全实现，测试方若只能看见“成功”提示，也无法查明受影响的是哪一笔。**各自合格的材料必须共同解释同一对象的行为。**

判断整体时，必要条件中一项有确切反证，就足以推翻原范围的肯定结论。没有反证但缺少必要依据时，结论仍不确定。只有规则允许等效替代，才可用另一种已证实的办法满足同一要求。没有外部供方时，供方协议可以不适用。已经依赖外部服务却拿不到协议，仍须说明缺少哪项保证。允许保留的例外应有适用范围、依据、承担人和到期处置，不能靠其他项目的通过比例抵消。

### 五句话各自需要什么事实


- 专业目的已经达到｜足以支持它的事实：适用成果共同满足本次目的，关键对象、范围和前提相容，重大反证已经处置。
- 阶段按约完成｜足以支持它的事实：专业目的已经达到，属于该阶段的必要决定、记录和交接也已落实。若约定明确要求肯定的批准，暂缓不能满足该要求。
- 本次评议已经办结｜足以支持它的事实：有权者已对明确范围作出处置，理由、限制和余责可查。退回、暂缓或停止都可能办结评议。
- 可以开始某项后续工作｜足以支持它的事实：该项工作所需的上游结果已成立，继续的授权已生效，接收方已具备必要输入、能力、权限和环境。三者必须覆盖同一范围。
- 已按约开始｜足以支持它的事实：接收方在上述条件下实际使用了相应依据并开展实质工作。若有人提前操作，操作事实和缺少的条件都要保留。


**Phase Exit Criteria** 说明本段必须满足什么，**Checklist** 帮助逐项核对。进入条件要指明进入的是一次评议、某项活动还是后续阶段。Phase Exit Signal 描述选定分支应出现的后果。例如，定义评议可以在要求和必要意见齐备后召开，评议作出的决定才能补入最终记录。若本次决定暂缓，就不能从评议办结推出已获准进入设计。要求送审前已经取得本次评议将要作出的决定，会造成循环等待。

**Stage Gate**是有权者需要对一项继续承诺作出取舍的地方。AWS 样例将发现、定义的 Phase End Decision 单列，把正式放行放在发布阶段之内。设计则通过若干设计及架构意见支撑后续采用。已有授权完整覆盖时可直接引用，不能从九个阶段推出九次重新请批。

- **建议暂缓与正式暂缓。** 运行人员发现恢复能力缺少证明，可以建议暂缓。若证明该能力是继续的必要前提，证据不足已经限制受影响的工作。有权者明确决定暂缓，才意味着该项投入被正式搁置，后续按指定条件和时点复议。无人回复不能推断同意、暂缓或拒绝。能确认尚未决定和暂时查不到决定原件也有区别。
- **继续与已能开始。** 获准做隔离验证，测试人员却还取不到指定环境，可以继续获准的用例准备。环境可用且其他前提齐备，才可开始实测。已有使用该候选执行检查的记录，才支持验证实际开始。开始以后应补的观察，不能倒置为开始前就应取得的结果。
- **退回与停止。** 退回补充指向不成立或缺证的判断。能够独立划分、获准且不依赖该缺口的部分可以继续。决定停止或转向则改变后续投入，仍须保留已发生的影响和未解除的责任。若约定整组共同接受，局部结论不能代替整体放行。

## 从问题到可以实施的方案

### 01　Discover｜什么问题值得继续投入

产品负责人区分已明确的方向、拟采用的办法和希望观察到的变化。业务分析与体验研究对照受影响者的实际行为、当前替代办法和未遇到同一问题的人所处的条件，形成能被反例修正的问题陈述。架构人员估计技术代价和外部依赖，安全与合规人员辨认资料用途和限制。涉及商业取舍时，市场比较、价格与收益估算应当指向同一人群和问题。

发起方据机会说明、现状证据、成效假设和可行性意见，比较继续调查、进入定义、延后或停止。发起方和产品负责人对问题形成共识，定义方就有了明确的研究对象。能投入多少资源、获准研究到哪一步，还要看投入承诺和发现评议的实际选择。仅有探索经费，不能据此启动实施。

**反例。** 员工反复致电询问配送进度，有人据此建议再建查询页。若原入口已能查到进度，真正缺口在通知没有指向它，发现成果就应改变后续问题。可靠的否定证据可以支持结束这次探索。

### 02　Define｜产品承担什么，接受方凭什么判断

业务分析人员把现状与目标过程放在一起，辨认使用者、业务决定权、外部保证、人工接续及过渡义务。产品负责人据此取舍本期范围、排除项和成效口径。架构与合规人员把性能、数据等级和保护要求落实到适用对象，测试人员从正常、拒绝、边界和恢复情形检查接受条件能否分出对错。实施与运行方据此给出估算、依赖和保留意见。

设计方依据获准的需求版本与接受条件选择方案。测试方从同一要求独立推导预期，用覆盖关系查找遗漏。所需执行方的共同确认说明各自可承担的部分。若本期要求夜间支持而运行方还没有确认能承担这项工作，需求获批并不能补足这项承接依据。是否授权详细设计取决于相应决定。

**反例。** “一天内送达”在指标里指发出，在接受条件中指签收。第 20 小时发出、第 30 小时签收会产生相反答案。这个差异改变用户承诺，应由有权方确定口径。若争议仅是怎样呈现已确定的签收时间，设计方可在授权内选择。

### 03　Design｜不同方案合起来能否兑现同一承诺

体验设计用服务过程、原型和可用性观察说明入口、反馈与恢复，包括辅助技术使用者如何完成操作。架构和开发人员用接口契约、数据状态、权限及外部依赖说明哪些机制保证行为成立。可靠性与安全人员分析失败和保护条件。测试人员据有效要求检查设计是否留下可以独立辨认成败的观察点。

对重要取舍，方案比较和决定记录应能解释选择、前提及替代关系。选定采购只确定取得能力的方向，外方提供什么保证取决于实际协议。实施人员根据通过适用评议的同版设计组合估算工作，测试人员据它安排观察和反例。设计已足以估算时，后续所需环境仍可能尚未落实。

**反例。** 页面把承运方“已收到查询”解释成“收件人已签收”。若承运方另有可核验的签收凭据，问题在方案，可以更换查询办法。若获准使用的来源都无法提供签收事实，原承诺缺少成立条件，需要重新讨论外部保证或产品范围。改页面文字不能自行降低承诺。

## 从实施条件到候选是否就绪

### 04　Plan｜哪些工作现在具备现实条件

策划把设计中的依赖转成可核实的实施条件。产品负责人说明哪些增量必须共同交验，架构人员指出所需能力和技术先决条件，项目管理人员据人员、时段和投入承诺说明先后次序与可并行范围。资源争用时，有权者决定的优先次序和计划基准给后续判断偏差提供依据。

测试计划说明不同检查需要哪些数据、环境和独立性。运行与发布人员说明如何取得候选、采集可信信号、分批启用与恢复。对关键等待，责任人、最迟需要的时点和届时可采取的措施决定计划是否还有补救余地。实施方能否用现有权限取得正确源码、完成构建并交出制品，比启动公告更能说明是否具备开工条件。

**反例。** 若代表真实签收状态的受控样本只在正式验证时需要，已有可靠到位安排，可以先在授权内实现状态处理。若连构建必须引用的接口定义都无法取得，相应实现尚不具备条件。差异在于哪项工作现在就依赖这份输入。

### 05　Build｜验证方能否取得同一候选，重现完整路径

开发人员实现规则、评审变更并集成，保留能解释用户结果的观察信息。配置管理人员把源码修订、依赖、构建、配置和数据结构对应到实际制品。测试人员提供可重复的检查及集成观察，架构、安全和运行人员说明偏差、影响与尚待处理的限制。实现暴露出新的业务取舍时，技术影响分析可以支持变更提案，调整承诺范围须以相应决定的生效为准。

产品责任方依约辨明逐项接受和退回的增量。被退回的必要部分即使已有完整记录，仍欠交付。验证方需要能取到同一组合，复现关键路径，知道所据要求和已知限制。确切候选已经形成而验证环境不可达时，保留候选已形成的结论，单列尚不能验证的范围。

**反例。** 服务在单项检查中正确返回“已发出”，页面在模拟的“已签收”输入下也正确。若两者合用时页面把所有成功响应都显示为签收，两个单件的检查都可以成立，完整路径仍然错误。开发方应修正状态映射，再用新组合取得集成证据。

### 06　Verify｜这一个候选满足哪些开放条件

验证所指的对象包括确切构建、有效配置、相连服务、数据条件、目标环境及拟开放人群。测试人员从有效要求推导预期，检查功能、回归、负载和可访问性。发布与运行人员核对部署、迁移、恢复和观测信号，安全与合规人员评价适用控制。使用方依接受条件走实际路径，技术作者核对说明是否符合该版行为。试用观察、缺陷分类和指定人员的接受意见各有用途。

**自检可以提供证据，谁能代表独立复核方另有条件。** 若约定允许实现方举证，能复核的自检可以支持相应结论。若要求由未参与实现且有签认权的人独立评价，原始记录仍可供复查，独立评价者须自行核对象、判据、反例和未覆盖处，并形成自己的意见。实现者换一个岗位名称签字，实际参与关系没有改变，仍不能代作这项独立签认。独立性和签认资格也不能互相替代。

各专业针对同一候选的意见共同支持就绪评价，供放行人判断是否具备开放条件。已违反必要条件、尚无证据、允许例外且风险已获有效接受，后果各异。风险接受只在指定范围起作用，缺陷仍按实记录。准备发布材料的许可不包含生产变更权，除非决定本身已明确覆盖。

**反例。** 指定候选在发出后、签收前显示“已签收”，有同一件货物的权威记录可对照，足以否定该项就绪结论。若页面和签收记录无法对应到同一件货物，联合结论仍未知。换了候选只有旧报告时，受影响的判断也须补证。规则冲突回到定义，方案缺少必要机制回到设计，实现偏离回到构建，环境失真则先恢复取证条件。

## 从实际启用到下一次取舍

### 07　Launch｜获准使用的组合是否在真实入口生效

放行评议所需材料齐备，意味着有条件比较无附条件放行、附条件放行以及不放行的后果。架构与运行人员说明数据及配置能否恢复，专业责任方给出适用的合规意见。有权者结合当前候选、窗口、人群和剩余风险作出决定。附条件放行要分清启用前必须满足的条件与启用后仍应承担的义务。不放行可能延期、需重议，也可能明确取消；不能把取消当作条件补齐就能自行恢复。现场条件若改变了放行前提，原决定能否继续适用须重新判断；实际启用后的回退另按当时的授权和事实判断。

发布人员记录实际部署与配置，测试人员从正式入口辨认正在提供服务的版本，运行人员对照变更前基线和初期稳定条件判断异常。使用说明、必要告知、支持入口和仍在工作的旧渠道共同决定哪些人确实可以使用。现场负责人据这些事实在授权内决定继续或恢复。可转入常态交接时，仍须查明运行方何时真正接过责任。

**只改一个条件。** 假设同一候选已经验证、获准部署，部署记录相同。若指定用户的正式入口确实指向它，并能核到相符的行为，证据支持该入口已向相应人群提供这一组合，实际有多少人使用还需另查。只把入口改为仍指向旧版，部署事实不变，新版向该人群生效的结论便不成立。安全回退可以达到恢复目的，仍须核对已受影响的业务记录和用户，原定的新版发布目标也仍未实现。

### 08　Operate｜哪些实际表现足以支持改变判断

即使尚无第一笔使用，只要服务已按约实际提供，相应的运行支持义务就按有效约定承担。此前已生效的准备义务和仍有效的旧服务支持另按原安排持续。用户实际使用、支持安排已经生效和下游真正接手是三件事。常态运行方实际取得操作资料、访问和处置能力，接下约定范围并开始按安排承担，才有依据确认真实接手。交接前的支持责任按原有安排继续。某次交付的观察可以结束，产品服务仍在继续。

可靠性人员对照运行版本、实际配置、告警与业务记录确定影响和恢复情况。支持人员处理具体用户的困难，保留能核对问题是否解决的答复和使用记录。架构与安全人员从反复故障、容量和权限变化判断原方案前提是否仍成立。业务分析人员把使用机会、支持记录及表现与原目标按同一口径比较，供产品负责人决定是补观察、修正还是评估扩大范围。紧急影响应在当前责任和授权内处置，不等待下一轮评议。

**反例。** 过去一周无人投诉误报签收。若该版几乎没人查询在途货物，就没有足够机会观察这种错误。即使已有一件确证的误报足以要求修正，也不能由这一件推算全部用户的发生率。恢复页面显示、消除用户因误报受到的影响、证明原因已排除，分别需要当前入口、受影响者和复验的依据。

### 09　Iterate｜哪些责任仍在，哪些选择需要新决定

业务分析和产品人员用原来的对象、口径与观察期间比较成效，结合反馈、试验和替代解释辨认差距。若目标覆盖全部求助者，只统计进入网页的人就漏掉了直接转人工的人。测试与开发人员复现缺陷，架构人员比较技术改进和迁移代价，发起方据修订预测与实际影响取舍后续投入。预测获采纳只会改变未来比较的依据，过去的实绩仍然保留。

三类成果有不同的去向。

- **仍欠的结果。** 已承诺准确显示签收状态，误报就要追查原交付与持续支持各自的责任。开发人员从缺陷报告取得复现条件，修正仍要形成候选、核验并按权限发布。改变优先级不解除原义务。
- **新的选择。** 增加代收人改派涉及新的业务权力和使用范围。机会说明、影响估算和路线图让有权者比较是否继续研究或投入。只批准比较方案，不能据此实施改派。
- **可复用的经验。** “保留中间状态并用同一业务对象核对最终结果”可以成为其他产品的测试方法。方法维护者还须说明它依赖什么权威记录、在哪些情形会失效。这个产品的通过记录不能随方法转移。

若本次目的就是决定是否追加投入，有充分依据的停止决定也能实现目的。是否追加这一项投入与已生效的 Product 责任是两件事，必要通知和仍承诺的支持须有自身实际结果。后续工作可能只需补一条回归检查，也可能需要重新论证产品方向。研发中多次修改一个增量，并不意味着每次都重新作出了投资选择。

## 同一观察可以推翻什么，不能推翻什么

同一件货物第 20 小时发出、第 30 小时签收。假定计时起点、身份与记录可信，约定要求 24 小时内签收，查询产品只承担如实反馈进度。**配送逾期和查询产品准确可以同时成立。** 若页面在第 20 小时准确显示“已发出”，逾期证据指向配送履约。只改变一项观察，若第 20 小时页面已经显示“已签收”，这次查询也违反了准确反馈的要求。若协议约束的是配送方，查询页面也没有承诺能缩短运输时间，单凭逾期无法判定查询方案无效。

这也说明为何同一份记录会在多个阶段发挥不同作用。它可以使发现阶段修正问题陈述，使定义阶段明确责任边界，使设计和验证保留反例，也可以支持运行期对具体用户的补救。每次沿用都取决于待判问题、对象和前提是否相符。某一次判断成立的范围，正是下一项判断需要说明的起点。

## 专业参照｜AWS 样例的 53 项过程结果

固定版本的活动总表为每项活动列出一项主要成果。按所链正文的归类，九阶段共 286 项，其中 233 项是工作产物，53 项是过程结果。以下按阶段回到原条目，链接用中文概括，右两列为本体系对证据及其限度的解释。阶段标题下的活动表链接还可查同阶段的工作产物。[贯穿 AI-PDLC 的代表性工作产物](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Working-Products-Across-AI-PDLC)从中选了二十项，另外解释这些材料怎样被不同接收方用于判断。这份对照用来对比分别能证什么，不替代原条目的完整完成条件与不同处置分支的退出信号。

这份对照用于辨认不同判断，不能按行数推定文档份数或审批次数。例如，自研且不依赖采购的产品可以没有供方协议。一旦使用了供方保证，就须有适用于该服务的依据。同样，事件没有发生时无须虚构事件通报，已经发生时，文稿获准与实际送达又要分别核实。

### Discover · 3 项结果

[发现活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L119-L139)共 21 项，其中 18 项以工作产物为主要成果。


- [机会共识](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/outcomes/aligned-leadership-team.md)｜能据什么判断：发起方与产品负责人对用户、问题和投入意图的共同表述；仍须另证：经费是否获准
- [初始投入承诺](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/outcomes/approved-budget-investment-commitment.md)｜能据什么判断：有权承诺的额度、用途、期限及告知对象；仍须另证：资源是否到位、费用是否发生
- [发现评议决定](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/outcomes/discover-exit-decision.md)｜能据什么判断：针对哪项机会选择继续定义、延后或停止及理由；仍须另证：是否已授权实施


### Define · 6 项结果

[定义活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L167-L200)共 34 项，其中 28 项以工作产物为主要成果。


- [投入论证获采纳](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/approved-business-case.md)｜能据什么判断：发起人选用的论证修订及其假设；仍须另证：预期收益是否实现
- [商业及交付模式](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/commercial-model-decision.md)｜能据什么判断：选定安排、适用对象和承担条件；仍须另证：交付能力是否具备
- [需求获准](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/approved-requirements.md)｜能据什么判断：有权者采纳的版本、条款及生效范围；仍须另证：后来改写的条款是否有效
- [数据分类确定](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/confirmed-data-classification.md)｜能据什么判断：具体数据的等级、适用规则与例外；仍须另证：保护措施是否正确实施
- [执行方共同确认](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/cross-role-requirements-sign-off.md)｜能据什么判断：各方能承担的部分、保留条件和异议处理；仍须另证：是否仍有未清条件
- [定义评议决定](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/define-exit-decision.md)｜能据什么判断：继续设计、暂缓或否决所指的范围；仍须另证：设计方是否已实际开始


### Design · 11 项结果

[设计活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L242-L276)共 35 项，其中 24 项以工作产物为主要成果。


- [能力取得方式](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/build-vs-buy-decision.md)｜能据什么判断：自研、复用、采购或合作的选择及理由；仍须另证：合同是否生效
- [重大架构取舍获准](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/architecture-executive-approval.md)｜能据什么判断：经审方案、成本与技术边界及有权意见；仍须另证：实现是否遵守这些取舍
- [维持范围预算或提出变更](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/confirmed-scope-budget-or-change-request.md)｜能据什么判断：原约获确认，还是仅提出了变更请求；仍须另证：新范围是否已获采用
- [风险处置决定](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/ratified-risk-decisions.md)｜能据什么判断：逐项接受、缓解或规避的条件和权限；仍须另证：缓解措施是否奏效
- [供方承诺](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/vendor-partnership-agreement.md)｜能据什么判断：协议的有效范围、履行条件与责任；仍须另证：供方交件是否合格
- [重大事项评议](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/steering-checkpoint.md)｜能据什么判断：指导方选定的方向和保留事项；仍须另证：遗留问题是否解决
- [架构决定可追溯](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/decision-log.md)｜能据什么判断：关键选择、理由、版本和替代关系能否查回；仍须另证：历史决定今天是否仍适用
- [保护方案获认可](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/approved-security-patterns.md)｜能据什么判断：获准模式及适用约束；仍须另证：本次实现是否正确采用
- [设计合规意见](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/security-compliance-approval.md)｜能据什么判断：审查的设计、意见方向和附带限制；仍须另证：正式环境是否符合要求
- [体验设计获准](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/approved-design-package.md)｜能据什么判断：可供实施的交互修订、争议处置及确认；仍须另证：技术组合是否也已交齐
- [设计评议取舍可查](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/outcomes/decision-log-from-design-reviews.md)｜能据什么判断：各次评议选项、后果和负责人的对应；仍须另证：取舍是否已落实


### Plan · 6 项结果

[策划活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L318-L351)共 34 项，其中 28 项以工作产物为主要成果。


- [资源承诺](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/approved-resource-commitment.md)｜能据什么判断：承诺方、投入对象、可用时段；仍须另证：承担者是否具备能力和权限
- [稀缺资源优先次序](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/portfolio-priority-decision.md)｜能据什么判断：资源冲突的处置、适用团队及期间；仍须另证：资源是否实际交付
- [进度与预算基准](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/baselined-schedule-budget-commitment.md)｜能据什么判断：生效的费用、里程碑及变更权限；仍须另证：届时能否按期完成
- [升级规则生效](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/escalation-policy.md)｜能据什么判断：触发条件、时限及责任方对规则的理解；仍须另证：事件是否被及时发现
- [启动通告](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/internal-kickoff-announcement.md)｜能据什么判断：正式通知涵盖的范围、对象与发送事实；仍须另证：接收方是否具备开工条件
- [成效跟踪安排获准](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/outcomes/approved-benefits-plan.md)｜能据什么判断：观察口径、资料来源和承担者；仍须另证：收益是否出现


### Build · 6 项结果

[构建活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L392-L428)共 37 项，其中 31 项以工作产物为主要成果。


- [外部依赖解除](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/unblocked-dependencies.md)｜能据什么判断：依赖方能取得所需输入并可继续的事实；仍须另证：其他依赖是否也已解除
- [范围处置](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/scope-change-decisions.md)｜能据什么判断：有权者的选择、有效边界和受影响方获知情况；仍须另证：实现是否已符合新范围
- [投入理由复核](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/business-case-reconfirmation-or-reset.md)｜能据什么判断：原假设还成立或已被何种依据替代；仍须另证：其他变更是否一并获准
- [早期参与承诺](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/committed-design-partners.md)｜能据什么判断：哪一方愿以何种身份参与哪些试用；仍须另证：是否实际试用并接受
- [增量获接受](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/accepted-increments.md)｜能据什么判断：逐项被接受和退回的内容、版本与接收方；仍须另证：整组是否可以正式开放
- [技术阻碍解除](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/resolved-technical-blockers.md)｜能据什么判断：原受阻者复查指定问题后可继续的依据；仍须另证：整体交付条件是否齐备


### Verify · 7 项结果

[验证活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L472-L500)共 29 项，其中 22 项以工作产物为主要成果。


- [首批开放人群获准](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/approved-launch-cohort.md)｜能据什么判断：对象、限制、扩大和退出条件；仍须另证：是否已经开放
- [日期承诺](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/committed-launch-date.md)｜能据什么判断：各方同意的发布窗口及约束；仍须另证：窗口到来时是否具备条件
- [遗留风险获接受](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/approved-known-issues-risk-acceptance.md)｜能据什么判断：风险项、候选、授权、补偿条件及有效期；仍须另证：缺陷是否已修复
- [外部预沟通](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/warmed-market-analyst-briefings.md)｜能据什么判断：受众、说明范围与实际沟通记录；仍须另证：是否已经公开发布
- [生产就绪签认](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/prr-sign-off.md)｜能据什么判断：运行方针对恢复能力和遗留事项的意见；仍须另证：是否已经常态接管
- [合规评议结论](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/compliance-go-no-go.md)｜能据什么判断：受检对象、适用条款、同意或拒绝及限制；仍须另证：整体放行决定是什么
- [用户验收或试用签认](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/outcomes/uat-beta-sign-off.md)｜能据什么判断：接受条件、真实试用结果、遗留项与所需签认；仍须另证：其他人群是否也适用


### Launch · 9 项结果

[发布活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L536-L566)共 31 项，其中 22 项以工作产物为主要成果。


- [现场状态可见](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/live-launch-day-status.md)｜能据什么判断：现场当时能取得的信号、时点与覆盖；仍须另证：信号是否正常
- [继续或回退决定](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/continue-rollback-decision.md)｜能据什么判断：现场依据、选定分支及执行责任；仍须另证：恢复操作是否成功
- [贡献和经验获确认](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/recognized-team-captured-wins.md)｜能据什么判断：已沟通的贡献及留存的做法；仍须另证：经验能否移用于其他产品
- [回退安全意见](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/rollback-safety-sign-off.md)｜能据什么判断：版本组合、数据可逆性、条件和限制；仍须另证：是否决定执行回退
- [放行评议条件具备](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/go-no-go-decision-package.md)｜能据什么判断：候选、就绪意见、风险和恢复依据能否供评议；仍须另证：是否准予发布
- [放行决定：放行、附条件放行或不放行](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/go-no-go-decision.md)｜能据什么判断：决定人的权限、对象、理由、适用条件及分支安排；仍须另证：是否实际执行、延期或取消，目标入口是否已经切换
- [法律意见](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/legal-approval.md)｜能据什么判断：适用条款、范围与最终书面意见；仍须另证：其他发布条件是否成立
- [初期保障达到稳定条件](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/stabilized-launch-window.md)｜能据什么判断：观察区间、稳定判据及异常处置；仍须另证：后续责任是否已由运行方承担
- [生产指标可见](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/live-launch-kpi-dashboard.md)｜能据什么判断：来自真实入口的数据、口径和看板可用性；仍须另证：指标是否达到目标


### Operate · 3 项结果

[运行活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L604-L640)共 37 项，其中 34 项以工作产物为主要成果。


- [适用事故的获准客户沟通](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/outcomes/approved-incident-comms.md)｜能据什么判断：原稿和批准稿、发出前的批准、客户在约定时限内实际收到的投递依据，以及适用的监管或法律通知及其状态；仍须另证：只批稿或只发出，尚不能称已按约送达或完成该项；事故是否已解决也另证
- [经营评议决定](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/outcomes/business-review-decisions.md)｜能据什么判断：当期表现、取舍及生效范围；仍须另证：调整是否已落实
- [常态运行接管](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/outcomes/steady-state-operating-handoff.md)｜能据什么判断：交接确认、处置能力和新责任方实际承担的依据；仍须另证：本轮研发还有无未交义务


### Iterate · 2 项结果

[迭代活动表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md#L684-L711)共 28 项，其中 26 项以工作产物为主要成果。


- [后续投入取舍](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/outcomes/portfolio-investment-decision.md)｜能据什么判断：据实际表现决定是否继续这一轮投入、调整范围或提出下一项选择；仍须另证：下一轮是否获准并实际开工、既有承诺是否变更
- [预测调整决定](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/outcomes/reforecast-decision.md)｜能据什么判断：原估算、修订依据及有权者采纳的口径；仍须另证：未来实际表现如何


[回到 Professional Reference](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Reference) · [Glossary](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Glossary)
