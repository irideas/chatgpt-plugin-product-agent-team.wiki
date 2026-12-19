# 跨 Phase 的 Work Product 专业参照

在 AWS 的样例中，打开“已在生产环境发布的产品”（released product in production）这一项，读到的是一份经签认的部署记录。发布人员能据它查出某批次安装了哪些制品，客服能否据它答复“您刚才查到的就是新版结果”？还差两项事实。这个人的入口当时实际连到了哪个组合，那次查询又向他显示了什么？

**工作产物的价值，取决于接手者能用它分清哪两种会导致不同处置的情况。** 本篇沿三条线索，考察原始材料怎样成为可用的约束，设计怎样落实到能复验的组合，以及部署以后谁在提供和支持服务。

## 这组参照怎样读

[AWS Samples 的 AI-PDLC 活动总表（固定修订 55797ac）](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md)在每个阶段先列活动，再在题为 Artifacts 的清单中重列成果。按活动所链原件的目录计一次，共 286 项。其中 **233 项 Artifact** 包括可检查的材料、代码、环境和已配置的服务等。另有 **53 项 Outcome**，如指定要求获准、作出放行决定、运行责任已移交。《AI-PDLC 九阶段的 Activity 与成果》已逐项解释后者。

一项活动可能同时留下记录、形成决定并改变现场。样例按一项主要成果归档，不能按题名里的“结果”或“已完成”猜类别。例如，研讨结论归在工作产物中，能查到分歧和决定内容。某版要求是否因此取得效力，仍取决于决定权、指向的修订及生效条件。

下文链接指向同一修订的 **20 件代表性工作产物**。中文名按用途概括，文中选述样例里的主责和部分完成条件。哪些证据可以合用、哪些仍不足，按下文的产品约定推演。样例中的角色分工不授予本产品的决定权。相同依据可以服务多个阶段，已有的有效原件可以直接引用。哪些工作能合并、并行或省去，取决于还需要作什么判断和已经承担了哪些义务。

沿用一个假设的配送查询服务。配送方承担受理后 24 小时内由收件人签收的义务。查询产品负责让获准用户看清同一件货物的真实进度。两方共用签收事实，各自承担的结果不同。假设产品还希望提高自助查明率，原定分母是所有有可核实查询需要的用户，含直接求助客服的人，分子是其中无需人工帮助便查明正确进度的人。

## 一、从原始材料到可适用的约束

### Discover｜来电能说明问题出在哪里吗

业务分析师在[经核实的问题陈述](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/validated-problem-statement.md)中保留用户原话、受影响人群、发生频率、现有替代办法和取样依据。产品负责人用它决定首版值得解决哪个困难，再用[成效假设](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/outcome-hypothesis.md)说明拟改变的行为、观察口径和什么证据会推翻设想。体验研究人员由此知道还应找哪些人求证。

“查不到签收”可能指入口难找，也可能指页面把受理查询当成已签收。前者值得比较入口改进，后者要核状态含义。例如，把查询入口放入发货通知后，更多人进入页面，自助查明率却没有提高，就要重查“只要更容易找到入口便能解决问题”的假设。若材料只有来电次数，还分不清这两种问题。已有能还原当时页面与货物状态的支持记录，可以直接用于这一判断，无须重做同一调查。

**同名材料的误用。** 去年的《问题陈述》来自能正常进入页面的人。它能揭示进页后的误读，却不能说明今年直接打电话的人也能找到入口。少来电也可能源于求助渠道关闭，不能单独证明用户已能自行查明进度。

### Define｜哪句话可以成为测试预期

项目经理的[研讨结论](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/stakeholder-workshop-outcomes.md)保留出席与缺席情况、决定人、生效时间、未解决的分歧和要改动的原件。业务分析师据此核对具有决定权的来源，把已采用的要求写成[可检验的接受条件](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/testable-acceptance-criteria.md)。测试人员据同一修订推导正例、反例和边界，开发人员据此辨认必须实现的行为。

例如，配送方的受理记录确定计时起点，签收凭据确定终点。假设有效规则包含恰满 24 小时的情形。第 20 小时发出、第 30 小时签收，配送逾期。查询页在第 20 小时显示“已发出”可以完全正确。查不到权威记录时，页面应说明尚不能核实，不能把缺证显示成肯定未签收。

**同名材料的误用。** 两版《接受条件》都写“24 小时内完成”。研讨草案以发出为终点，获准版以签收为终点，同一件货物因此有相反结论。若有权者尚未解决分歧，两种预期可以供比较，不能任选一种签认。若现行协议已有明确答案，直接引用适用条款即可，不要求再组织一次研讨。

## 二、从设计到可重验的受检组合

### Design｜一次成功响应究竟确认了什么

架构师在[接口规格](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/api-specification.md)中明确操作、输入、响应、错误和版本约束。测试人员据[随设计修订的测试方案](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/design-aligned-test-designs.md)，把每项预期对应到用户路径、接口行为和能区分成败的观察点。接口提供方和调用方据此决定哪些字段可用于展示，哪些情况还须查询。测试人员判断设计有没有留下足够的核对依据。

本例有两次受理。配送方受理货物开始计时，查询服务受理查询只说明它接到了问题。页面若要显示“已签收”，还须让人能核对同一件货物、相应收件人及签收事实。只检查响应格式正确，连一个永远回答“查询已受理”的实现都可能通过。

**同名材料的误用。** 旧版《接口规格》中的成功表示已返回终态，新版允许先回查询凭号。沿用旧解释会误报。若服务还提供终态查询，可改调用方案并补延迟情形。若所有获准来源都无法证明签收，就要重议外方保证或承诺范围。没有独立服务接口的产品，可以在内部状态约定中表达同一限制，无须另造网络接口。

### Plan｜哪些检查现在就有条件做

测试人员的[测试计划](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/test-plan.md)说明风险、覆盖与排除项、各类测试所需的数据和环境。可靠性工程师提供的[已配置环境](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/provisioned-environments.md)让开发与验证人员实际取得入口、访问条件、依赖服务和观测渠道。两件产物合读，才能判断计划里的某种失败现在能否被发现。

模拟源能按指定顺序返回受理、超时和签收，足以检查页面对这些输入怎样反应。要判断真实上游会不会把另一件货物的结果关联过来，仍缺真实连接及能独立核对的样本。前一项可继续，后一项的结论保留。

**同名材料的误用。** 《联调环境》沿用旧名称，重建后只接固定成功响应。即使计划写了超时场景，也没有相应的取证条件。若本次仅比较两种提示是否易懂，受控样本可能更合用，无须把生产环境的全部配置搬进研究。

### Build｜哪次集成真正产生了这份结果

开发人员交出的[已合入主干的代码](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/merged-code-in-main-branch.md)可追到修订、评审、构建和产生的制品。测试人员的[集成测试结果](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/integration-test-results.md)把每次运行对应到构建、环境、成败、偶发异常和失败原件。开发人员用两者定位引入偏差的变化，验证人员则需要取得当时的制品、实际配置和相连服务，才能重现该组合。

假设主干构建 B 既可接同步服务，也可接先受理后返回结果的服务。要查“收到凭号就报签收”，最有用的是同一笔查询的中间响应、页面首次提示和当时的签收依据。只保留最后一张正确截图，无法判断页面是否曾经抢先报喜。

**同名材料的误用。** 两份《B 集成测试结果》都写通过，一份只接同步服务，另一份才接异步服务。前一份可支持同步组合，不能拿它补后一份缺失的观察。即使团队没有采用主干开发，只要能从实际制品还原来源和组合，仍可作同样的追溯。

### Verify｜旧观察在什么范围内还能用

发布经理交出的[经核实的预发布环境](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/validated-staging-environment.md)须能辨明部署的候选、与生产的配置差异、实际连通的端点及基本检查结果。测试人员在[回归结果](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/regression-test-results.md)中把确切构建、接受条件、运行记录、失败及尚未覆盖处对应起来。就绪评议者据此判断哪些结论覆盖拟开放组合，哪些仍欠复验。

**同名材料的误用。** 《B 回归结果》确实来自同一软件构建。唯一变化是正式配置将“查询已受理”映射成了“已签收”。旧运行未覆盖新映射。若已经核实映射错误，就有设计或配置偏差的证据。是否已有用户看见误报，仍要查现场。若仅知道配置不同而拿不到具体差异，则连错误是否存在都不能断言。

原判据、可用样本和复现办法可以沿用。只有覆盖关系有据、现行规则允许时，才能保留未受影响部分的结论。若约定要求每个确切组合完整回归或独立核验，就须取得相应证据。一份准确报告可以支持暂不开放，报告完整也不会授予放行权。

## 三、从部署到真实支持

### Launch｜什么已经装好，谁实际得到服务

发布经理的[正式部署记录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/released-product-in-production.md)列明制品与依赖、部署批次和时间、开关、数据迁移及签认。测试人员以此为起点，在[生产验证](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/production-validation.md)中核对关键入口、上下游连通性和逐项观察。客户支持交出的[已启用的支持流程](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/live-support-processes.md)则要让实际求助能按渠道和紧急程度到达有能力处置的人。现场负责人据这些事实判断继续还是恢复，客服据此说明谁现在能得到什么服务。

- **许可**看有权者准许哪个组合、在哪个窗口向哪些人开放。
- **实际提供**看该人群的入口当时指向哪里，加载了什么配置，关键路径能否工作。
- **实际使用**看真实用户经该入口完成了哪次查询、取得什么结果。验证人员用受控账号成功走通，只支持所检路径。
- **运行接手**看责任安排何时生效，接手方是否已取得资料、访问与处置条件并实际承担。发布人员的签认不能替运行方接下未清事项。

**同名材料的误用。** 某部门的《生产验证》来自绕过统一入口的直连地址。直连 B 正常，员工入口却仍指向旧版。能确认 B 已部署，不能报该部门已切换。小范围服务可以沿用既有支持渠道，前提是这批人确实能求助，接件人也能处理新版问题。

### Operate｜故障恢复了，用户的问题解决了吗

若有效约定从开放时就要求提供支持，**即使第一位用户还没来，支持责任也已开始**。另有提前生效的准备义务，按其约定起算。常态接手尚未成立时，原责任方继续承担仍有效的部分。没有工单不能证明支持无须存在，也不必虚构一笔工单证明已值守。

可靠性工程师在[事件调查报告](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/incident-investigation-report.md)中还原发现来源、时间线、受影响人群、各次处置及效果。客户支持用它找到应联络的用户，再在[用户问题解决记录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/artifacts/customer-resolution.md)中保留原困难、诊断、所给办法、限制和用户确认。工程人员据前者判断故障是否受控，支持人员和产品负责人据后者判断还有哪些人受影响、哪些问题需要修正产品。

**同名材料的误用。** 上一次《事件调查报告》也叫“签收显示异常”，当时是页面缓存过期。这次业务源只返回受理，清缓存后页面仍误报。旧报告可以提供排查假设，不能直接沿用原因和结案意见。若恢复显示时员工已按错误提示停止追查，仍要核实货物去向并跟进补救。没有生产事件时，无须为平稳运行编一份事故报告。

### Iterate｜该修复已承诺的行为，还是调查新的机会

产品负责人用[指标表现报告](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/kpi-performance-report.md)把实际表现与定义时的目标、人群及观察期间对齐。测试人员的[缺陷报告](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/bug-reports.md)让开发人员按同一要求、版本、配置与数据复现已知偏差。业务分析师的[持续发现记录](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/ongoing-insights-feed.md)把用户观察、尚待检验的解释与后续问题分开，供产品负责人和体验研究人员判断下一项调查是否值得投入。

**同名材料的误用。** 本期《自助查明率》只算进入网页的人，上期还包括直接求助客服的人。两份比例不能直接比较。若无法恢复相同分母，可以保留各自范围内的观察，不能据此宣布改版见效。反过来，只要有一笔可信记录证明尚未签收时已报签收，就足以追究这项偏差，不必等到有总体发生率才处理。

若进度显示准确，用户仍希望在途中改派收件人，这是待评估的新能力，涉及新的业务权限。它可以进入下一轮发现，不能靠改写缺陷报告给产品增加改派权。即使不再追加研发投入，已经生效的查询和支持承诺仍按原约定处理。

## 回到同一次查询｜为什么告警到得晚，不能当作业务刚完成

假设两种情形中，监测系统都报出一条告警，记录带有相同的 `TraceId`，收集器都在 10:05 看到事件。两边均已排除时钟偏差，并能关联到同一件货物。决定判断的是收集器究竟看到了什么。

- **收到终态事实。** 同一件货物的权威记录证实，首次有效签收发生在 10:04；收集器在 10:05 观察到这条记录。若页面在 10:03 已报签收，确实报早了。若只见 10:04 新录入或复核了一笔签收，不能据此排除更早已经生效，还要查原事件及页面当时所依的依据。
- **受理记录迟到。** 收集器在 10:05 才看见查询服务 10:00 发出的“已受理查询”。这能说明早先的受理何时被观察到。没有签收依据，10:04 是否签收仍未知。相同告警和关联标识都补不上这项事实。

[OpenTelemetry 日志 Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)用 `Timestamp` 表达源端时钟记录的事件发生时间，源时间未知时可以缺省。`ObservedTimestamp` 表达采集系统观察到事件的时间。`TraceId` 可关联同一请求追踪中的记录。即使两个时间相等，也要先辨明事件语义。谁能确认签收、页面实际显示什么、用户困难是否解决，仍各有自己的依据。其他能保留这些区别的记录也可用，无须为此指定观测工具。

[回到 Professional Reference](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Reference) · [Glossary](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Glossary)
