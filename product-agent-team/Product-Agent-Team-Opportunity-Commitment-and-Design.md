# Discover → Define → Design：从想法到可以依赖的约定

一次专业工作需要把三种判断接起来：**值不值得研究，Product 准备承担什么，候选 Design 能不能做到。** 如果 Define 接不到 Discover 的事实，只会把第一种想法写得更像一条命令；如果 Design 接不到已经明确的 Scope 与 Acceptance Criteria，就可能把一个好演示当成可依赖的结果。反过来，Design 找到的实际限制也应改变可选的承诺，而不是等到 Verify 才发现从未得到兑现条件。

下面是一组说明用的合成情境，不代表实际的产品、外部契约、个案或试验。社区器材可由居民领用；记录有误的人，需要知道同一笔更正最后是否成立。提出构想的 Owner 只给了**研究 Mandate**：可在获准的样本和范围内比较办法，不能开始 Build、变更记录或向居民作服务承诺。外部运营方保留业务裁定及更新记录的 Authority。两案的同一演示界面都显示“已提交”，其实际观察点只证明本入口接到同一笔。**两案拟议的 Product Goal 和 Scope 一样，两案比较同一候选、同一份样本及同一研究范围；唯一变化是当前获准的途径能否为该样本提供可核的权威终态。**

## Discover：按钮不是 Opportunity

“做一个更正查询页”是一个解决办法，不是已经查实的问题。把它改成可研究的提问：哪些合资格居民拿不到同一笔更正的答案？他们现有的办法是什么？多问一次是因为送不出去、外方还未决定，还是已经有结果且居民无法取得？这三种原因可能在日常叙述里都叫“查不到”，却不支持同样的投入。

可先查获准的实际样本和旧服务记录，分用户真实想做的事、改正流程和谁控制关键节点；没有覆盖柜台或支持需要的人群，就说结论指向了谁，不据线上人数代所有人。把“若本人可以从原入口取得准确状态，重复追问会减少而错误报告不会增加”写成 **Outcome Hypothesis**。一次原型上有人看懂提示，不证目标群体已经获得终态，也不决定应自行建设；已有可信转接或由外方提供查看口，都是可比较的办法。

**交给 Define 的是问题、证据边界、要核的结果及仍可能推翻它的约束。** 如果只有限样本，不必把可能有价值说成已经证实；仍可建议下一项能消除不确定性的研究。若新证据显示居民真正卡在不能申请，而不是不能查询，就回 Discover 修正问题及样本，不只在现有稿里增加一项 Feature。[GOV.UK Service Manual：理解既有路径、约束和是否值得继续](https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works)；[AWS AI-PDLC 固定版：Validated Problem Statement](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/validated-problem-statement.md#L13-L38)、[Outcome Hypothesis](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/artifacts/outcome-hypothesis.md#L13-L43)。前者提供比较研究方式，后者提供专业交件的示例，都不替这个社区作实际决定。

Owner 的 Personal Agent 即使没获得 Mandate，也可以帮其理解比较材料；要代表 Owner 界定已授权研究，才是 Delegate 的职责。这里 Delegate 负责把“只研究、不动真实记录”交接给 Chief，暴露与外部运营方的约束、追到 Chief 给出可据以取舍的结论。Chief 负责安排胜任的 Member 在相应 Worker Post 履职、衔接专业材料并呈交完整结论；提出“这题值得进一步定义”不等于有权扩大 Owner 的 Mandate。AWS 样例用 [Discover Exit Decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/1-discover/outcomes/discover-exit-decision.md#L5-L34) 分开继续、不继续和暂缓，其加速做法可不办正式 Stage Gate。本册另分清建议与有效决定，不搬样例的批准角色或时序。

## Define：用一个共同对象把拟议承诺说清楚

拟议 Product 承担的是：在约定的账号、人群、入口和时限内，让具备资格的本人能查到**同一笔**申请的权威终态。个别情形暂不能确认时，应如实说明限制和适用的求助方式；这种保护不能替代可查义务。若终态已实际成立且到了约定应提供的时点，适格本人仍查不到，这是查知义务未履行的反证，提示正确不能抵消。终态尚未成立时仍须如实报告；有独立的处理时限约定才另判是否逾期。它**不**保证每次申请都会获准，也不把“能看到是否更正”写成 Product 自己有权更正。这只是可供研究的 Specification；没有当期有权者的采用，不能报正式承诺，不能用一张写全的文档抵外部 Authority。

围绕一笔申请先定几个有效的 **Acceptance Criteria**：

- 真实终态支持“已更正”时，适格本人能经约定入口取得和原请求对应的确切结果。同一个目录的别人更正过，或外方只是批准且尚未生效，都不能替这件事。
- 权威终态是拒绝时，仍可满足“查到结果”的承诺，但不得称记录已更正；如果只见起始节点受理、状态滞后、对象不能对齐或外方结果暂不可取，明确限于已知事实，不把它写成拒绝或成功。
- 另一人的记录不得被本请求人通过该查询取得。在没有可核的判断条件时保留不确定，不偷偷把无法取证的人群、时段或异常从 Scope 删除。性能时限与求助渠道应按采用的条件明定，不擅设数字。

**交给 Design 的是这组可分别推翻的判据和已经识别的依赖，不是一张指定实现图。** 把另一个备选“只转交并如实说明送到哪个节点”单独保留。它可能有用户价值，也可能依然不能解决追问痛点；选择它会改变承诺，不能写成对前一种承诺的同等实现。要求陈述表面清楚不等于选对需求，能测的决定也不因此已生效。[AWS AI-PDLC 固定版：Testable Acceptance Criteria](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/artifacts/testable-acceptance-criteria.md#L13-L43)、[Approved Requirements](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/2-define/outcomes/approved-requirements.md#L9-L33)；[NASA Systems Engineering Handbook §4.2：从期望到可核实要求与外部边界](https://www.nasa.gov/reference/4-2-technical-requirements-definition/)。这里借可观察条件、期望与要求不同以及外部依赖，未采用图示、表格或 NASA 工程审批。

## Design：沿同一笔查权威事实，判断方案何时要重议

候选方案至少要讲明同一笔的识别、哪个参与方作出业务裁定、谁依据何种授权读取、什么时候才算更正已经生效、居民从哪里真能取得。**Authoritative Source** 可以是根据有效规则对相应事实具有确认效力的记录、入口或授权主体，并不预设外部一定开放一个 API。接手支持或持有副本不使某人有权确认；能追到权威原件的转述可支持取证，却不转移裁定权。确定一个字段叫 `status` 既不赋予其业务效力，也不为团队取得使用范围。把现有可读原件、未来访问承诺和仅在示意界面里画出的状态分开。

- **能取得同笔权威终态。** 在第一案，外部运营方的真实决定/生效原件，能按本次研究已允许的用途对应到同一个样本。Chief 可以据此安排在 Mandate 内比较两种取证路径，例如获准读取同笔原件或把合格居民引到能提供权威答案的入口，并核对对象对应与状态含义。现在只证这个样本和此用途。要推荐能兑现拟议承诺的 Design，还需核向哪一类居民提供、何时能取得、错误/未知怎样处理以及未来覆盖和许可，不能把研究读权变成对外读权。尚未执行 Build，不谈已交付。
- **确证当前候选范围没有合法可靠的取得路径。** 在第二案，同一范围内已查明各项允许使用的候选来源都不能提供该样本的终态，因而现有 Design 至少不能兑现这一项已纳入的情形。不能用本入口 Receipt、猜测或未获准的副本补终态；也不由此推断外方未作决定或其他范围永远无路。如果获准的其他来源或路径能守住同一承诺，留在 Design 比较这些备选。如果取得终态必须新增外方承诺、权限或用途，而这些在当期无法取得，就带实情回 Define，由有权者在保留目标并核新条件、改为可靠转交、或暂缓该范围之间决定。只准研究的 Mandate 本身不随技术难题扩大；与此无关的交互理解、适格身份分析仍可继续。
- **没看到原件还不是证实无路。** 缺路径证据时，只能保留“终态与来源可用性未证”，在研究 Mandate 里查证对象、时点、回执层次和来源权限。不读出外方已拒绝，也不把遗漏当成已完成。两案的本地 Receipt 都一样；如果它是 HTTP `202 Accepted`，按 [IETF RFC 9110 §15.3.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3) 只说明响应节点接下待处理，不能由状态码推出另一方实际收件、裁定或履行。

[固定 AWS AI-PDLC：Integration Map](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/integration-map.md#L14-L43) 要明确真实的两侧依赖和故障条件，[API Specification](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/3-design/artifacts/api-specification.md#L13-L44) 表达接口契约和异常，不是生产观察。另据 [NASA Systems Engineering Handbook §§4.4.1.2.7–8](https://www.nasa.gov/reference/4-4-design-solution-definition/)，对 Design 依据要求进行核验，和对真正制成的 Product 取证，不在同一对象上；这是借鉴，不给任何界面赋权。

```mermaid
flowchart LR
  accTitle: Discover、Define、Design 的专业判断和返回路径
  accDescr: Owner 的 Mandate 限于研究。Discover 的获准事实与假设供 Define 约定拟议范围，后者供 Design 比较方案；若 Design 不能支撑承诺，带依赖证据回 Define，若问题理解有错回 Discover。外方事实并不授予业务决定或 Build 权。
  M["Owner · Research Mandate"] --> D["Delegate · 澄清、准确交接、追偏差"]
  D -->|"只在同一 Mandate 内"| C["Chief · Product Agent Team"]
  C -->|"安排专业履职；交可据决定的结论"| O["Discover · Opportunity / Outcome Hypothesis"]
  O -->|"事实、假设、证据边界"| R["Define · Scope / Acceptance Criteria"]
  R -->|"同一对象与适用范围"| S["Design · Candidate / Evidence"]
  X["Authoritative Source · 外部运营方"] -->|"只在有权用途核同笔实际结果"| S
  S -.->|"确认同范围无可行方案；带依赖证据"| R
  R -.->|"找到反证，原问题不成立"| O
```

*图　连线表示后一个判断依赖前一个什么结论，及证据不足时怎样回去复核，不表示依次审批。不论两案哪一种，Owner 的 Research Mandate 与外部运营方的 Authority 都未改变，Chief 的专业建议也没有替双方作决定。*

进入 Plan 前，后来的读者至少要能从同一个专业交件拿到：承诺是拟议还是已采用、适用对象、选用的候选和依据、仍需落实的外方条件、何种实际反例须重议。**如果委托只要研究结果，可靠的否定报告也可按其本身标准接受；Acceptance 这一报告不等于接收 Product 候选。** 这解释了为什么三段都能有专业价值，却不能拿这三段的完成替代之后的 Build、Verify 或 Launch。

[带着候选 Design 读 Plan → Build → Verify](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Verifiable-Increment) · [Glossary](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Glossary) · [回到本册读路](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team)
