# Plan → Build → Verify：从可说明的 Design 到同一候选可核

前一章的 [Discover → Define → Design](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Opportunity-Commitment-and-Design) 只比较办法。接下来要解决的是另一件事：**实施者是否真能按一个有效约定开工，核验者能否拿到确切组合，并用同一笔的权威事实判断承诺能否兑现。** 用得上的不是三份同名材料，而是下一位能拿来工作的不同依据：Plan 交条件，Build 交确切候选，Verify 交覆盖明确的判断。

**下面另设一个合成分支，不是前一章研究 Mandate 的自然延续。** 假设有权者已经把“适格本人能在约定入口和时限内查到同一笔更正的权威终态”采纳为隔离核验的 Requirements Baseline `R1`；Owner 另行批准在隔离环境 Build 并 Verify 这个候选，不准向真实居民开放或修改真实记录。外部运营方仍保留裁定 Authority，并另行允许核验者在本用途内查独立的沙盒登记；其中的终态只作为合成样本的 Authoritative Source。这里假设这些条件有效，**不**把研究读权延伸为产品运行、披露或 Launch 许可，也不保证外方将来会对真实服务作同样承诺。

## Plan：把有效的 Design 变成有人可以开展的工作

实施者需要的不是“采用查询方案”这句话。Design 要交出同一笔更正怎样识别及授权、哪个外部节点决定终态、怎样区分本入口 Receipt 与外方事实、终态在何时可供本人查询，以及不能查到时怎样如实说明。Plan 接到的是这套注明依赖的候选 Design 与已适用的 `R1`。外方联验若在未来才能做，不能从“走这个方案”读出实际联通已完成，也不能把“现在展示 Receipt”改作终态的 Acceptance Criteria。

**用实际承担者和工作所需时点拆开准备。** Chief 从需要共同交验的路径倒排安排，让担任相应 Worker Post 的 Member 核能否取到适用 Specification、候选接口约定、隔离环境和可用的交付入口；Delegate 核 Owner 授权及跨方依赖，把仍缺的保证及其影响准确交还给有权者。投入获准、具备开工条件、实际开始分别举证。预定的验证人员尚未取得沙盒登记读权时，不能开始依赖该原件的端到端 Verify；已有明确的接口约定及许可，开发仍可先实现受控输入下的显示逻辑。若连对方状态字段的有效含义都不清楚，依赖它的集成不得当作已具备条件。对等待的依赖说清谁补、最迟在哪项工作前需要、丢失后哪一结论受限；不扣住不依赖它而已获准的工作。

**先让判据有真实可找的观察点。** 在样本 `K` 上，保留原请求身份、本人资格、同一次交互的初始 Receipt、外部运营方登记及终态生效时间、同一入口实际向测试用户显示的结果和时间。用受控样本覆盖“更正确已生效”“权威拒绝”“终态暂不可核”及“不具资格者查询”。拒绝是一种可正确提供的终态，未知不是拒绝。若外方终态已成立且到达约定应可查的时点，页面只显示本入口收件，准确的收件提示也未兑现查询义务。只给模拟输入可以核页面会如何响应，却不能证明真实联验能辨认同一笔、取得外方原据。缺少其中一个观察点，要按受影响的判断补，不以增加通过用例数代替。测试和运行人员还应辨认本轮需要的恢复或异步重试条件；没有相应风险，不机械铺开所有环境和测试类别。

**交给 Build 的是**实际可用的开始条件、被采用的 `R1` 与 Design、待确认事项，以及能够区分反例的取证安排；不是任何实测通过。AWS AI‑PDLC 固定样例中，[Test Plan](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/test-plan.md#L12-L46) 区分风险、覆盖、数据、环境与判据，[Provisioned Environments](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/4-plan/artifacts/provisioned-environments.md#L12-L46) 说明环境的实际配置、使用者与观测条件。本册借两者的配合，不要求照建样例的所有环境或采用一种固定工具。

## Build：交出别人取得并能重现的 Candidate

Build 消费 Plan 的有效条件，不消费一个“可以开工”的状态标签。对样本 `K`，实现者须把本人查询、接入的来源、状态含义和观察记录接成一条路径。例如，权限检查通过、接口按约返回、界面单独通过，都不足以证明三者组合后仍会显示这一个请求人的权威结果。外方拒绝和“本入口刚收到”可能先后出现在同一笔上；仅保留最后一张正确截图，也无法查第一次提示是否过早作了结论。结果与请求的对应要能由核验者查到，迟到、重复或另一笔的结果不能偷换当前对象。

**候选的身份包括实际组合。** 记录软件制品 `B17` 的源修订、构建及产物标识，并把它对应到实际加载的配置、外部源及访问范围、投入的测试数据、隔离环境 `E` 和指定入口。核验者要真能取得这套组合和 `R1`，辨认某次运行读了什么，不把预期配置、流水线绿灯或分支名当成实况。一次集成报告在相应构建、环境及数据上可成立，不能据此跨组合重判。候选已经留存而接收人暂取不到环境时，保留候选已形成，另记 Verify 尚不能开始的部分。若实现发现无法保证外部状态与本笔身份关联，明确是实现偏离、方案缺前提，还是 `R1` 有冲突；开发人员不能通过改状态文案降低已经采用的要求。

这一区别也适用于专业参照。AWS 固定样例的 [Integration Test Results](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/artifacts/integration-test-results.md#L12-L45) 把运行和构建、环境、失败及偶发现象对应；[NASA Systems Engineering Handbook §5.2](https://www.nasa.gov/reference/5-2-product-integration/) 在集成时同时关心接口、组成、可用环境和实际组装。在需要证明软件制品来源时，可参考 [SLSA v1.1 Provenance 的 Purpose 与 Model](https://slsa.dev/spec/v1.1/provenance#purpose) 追查由哪个构建平台、按何种构建定义产出指定制品；该固定文档已标作历史版本。即使来源证明可信，仍不能用它证明 `E` 当时加载哪份运行配置，更不能证明外方何时裁定、居民看到什么或 Product 已履约。本例不要求采用 SLSA，也不声称符合任何 SLSA 等级。

**Increment 和评议各有 Definition of Done。** 增量进入正常评议要满足自身完成要求及可观察的 Acceptance Criteria；评议归档另须能说明哪些被接受、哪些被退回及为何退回。AWS 的 [Accepted Increments 固定样例](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/5-build/outcomes/accepted-increments.md#L11-L36) 把这两层分别放在进入条件与结果的 Definition of Done，只有获接受部分计入相应范围。这里借它的判断区分，不移植样例的签认人。只有约定允许分开接收、且收件组件已独立证明符合其自身条件，才可计入相应内部交件；若本次承诺包括本人查到权威终态，收件组件不能代组合交付。一份如实的失败报告可以被接收，候选仍不合格；见到反证也不等于有权者已经作出正式退回。如果约定没有另设签认，或有效决定已覆盖该对象与用途，不增加同义批准。

## Verify：让同一份 Evidence 回到同一个判断对象

Verify 接手的不是“开发通过”，而是同一个 Candidate、采用的 `R1`、实际可用的环境及已发生的观察。核验者先独立推导适用的预期，再查该候选的行为是否与之相符：是否把权威终态、原申请、实际加载的状态处理与本人在约定入口看见的结果接成同一笔。分别保留**见到反证、缺少依据、符合所检条件**。报告若缺可复核的关键 Evidence，先找原件，不能只看结论栏宣布失败或通过；若已见有效反证，不用其他项目的绿灯抹去。可接受的剩余风险也须有权者在规则允准、对象和条件明确时才可处理，不能把不可豁免的要求改成以后再补。

实现者的自检可为独立核对提供原始材料。若本次明定要由未参与实现且具备相应资格、Authority 的 Member 作判断，就不能由实现者更换 Post 名义代签；核验者应自行核实对象、方法和反例。Chief 负责专业分工与整体交件。核验意见可在适用条件下用作定位或决策依据；约定须 Acceptance 时，由有权接收方就确切对象与用途决定，Delegate 不代签，也不要求每次引用都重新签认。**Verification** 要问指定组合是否满足 `R1`；**Validation** 另问它在有代表性的使用情境下能否满足居民的真实需要。一次隔离核验所能说明的限于当时的环境、数据和人群条件，不足以证明真实使用、运行成效或已经开放。这一对比借自 [NASA Systems Engineering Handbook §5.3：Product Verification](https://www.nasa.gov/reference/5-3-product-verification/) 和 [§5.4：Product Validation](https://www.nasa.gov/reference/5-4-product-validation/)，不移植其飞行工程程序。[AWS Regression Test Results 固定样例](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/6-verify/artifacts/regression-test-results.md#L12-L46) 则要求针对指定候选做完整回归；若本工作实际采用此规则，应对确切新候选照做。未规定全量时，仍须说明哪些旧 Evidence 的条件真实未变、规则允许沿用；受影响、影响不明或明定重验的部分须补当前证据。

### 只改一个条件：实际加载的配置

**题。** 同一软件制品 `B17`、同一环境 `E`、同一入口、同一有资格的测试账号和同一请求 `K`。外部登记都在规定窗口内证明 `K` 最终被拒，`R1`、人员、许可和外部数据完全不变。此前有权接收者已接受的核验报告与可复查原始记录均指向：实际加载 `C1` 时，测试账号在入口看到同一笔“未获更正”，且能与权威登记对应。现在拟交验的组合，唯一改变是实际加载 `C2`，它未启用权威终态的取用，只采用本入口 Receipt。看板仍显示 `B17` 的旧检查为绿，没有在 `C2` 重走入口。旧报告覆盖哪一项，是否足够接收？

**判。** 旧记录仍支持 `B17+C1` 在该条件下正确提供拒绝终态，不推出正向更正、其他样本或真实居民表现。对 `B17+C2`，已证实缺少该方案所需的终态输入，旧报告不能支持本人查回的符合性；也不能由此声称自己已经观察到新版页面误报。核验者按现行判据报告这处限制；若拟用不同办法而仍保持同一要求，回 Design 说明怎样取得同笔权威结果；若只是实现或配置偏离已选定的 Design，在权限内修正后以实际新组合复验。同一输入只能合法转交不能查回，且权威途径确实无法在 Scope 内成立时，才把改变承诺或新增外部保证的选择交回 Define 的有权者。环境或记录不可信时，先恢复取证。以上不改变已有报告的历史范围，也不把处理建议读成已经批准发布。这道题未运行；两种观察与场景为说明性的假设。

```mermaid
flowchart LR
  accTitle: Plan、Build、Verify 如何围绕同一确切对象衔接
  accDescr: Plan 接受有效 Requirements Baseline 和 Design，查实际条件；Build 交可复取的 Candidate；Verify 用同一配置和权威原件作限定判断。Verify 回给 Launch 的是 Evidence 不是 Approval。箭头表示依赖关系，不是固定审批顺序。
  R["Adopted Requirements Baseline + Design"] --> P["Plan · Authority / Readiness / Test Plan"]
  P -->|"有效条件、适用判据、观测安排"| B["Build · Candidate / Loaded Configuration"]
  B -->|"同一组合可取、可复验"| V["Verify · Scope / Evidence / Findings"]
  X["Authoritative Source · Same Request"] -->|"同一笔的独立依据"| V
  V -->|"已支持、反证、未知；不是 Approval"| L["Launch · Decision Basis"]
```

*图　只对已经实际核到的对象、条件及用途作判断。专业工作可交叉开展，图中不设统一审批或放行顺序。*

交给下一段的是**确切候选及其实际配置、适用范围、关联的 `R1`、可复验的支持/反证/未知，以及哪些专业意见和接收条件实际已具备**。这组依据可以拿去判断是否及如何 Launch；能否向目标人群开放、入口是否实际生效、服务方是否接下责任，要分别查自己的决定与事实。

[下一章：Launch → Operate → Iterate](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-From-Launch-to-Iteration) · [Glossary](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Glossary)
