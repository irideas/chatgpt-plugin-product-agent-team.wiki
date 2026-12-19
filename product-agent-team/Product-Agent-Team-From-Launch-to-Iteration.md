# Launch → Operate → Iterate：让证据走到真实使用和下一次研发

前段 [Plan → Build → Verify](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Verifiable-Increment) 交来的是一个可复查的组合、适用的 Requirements、实测范围，以及仍欠的 Evidence。它足以让下一位有权者看清哪些条件已满足，不会让 Product 自动出现在用户面前。到了 Launch，要识别拟正式提供的确切 Release 组合，并判断隔离证据哪些仍可用、哪些必须补；到了 Operate，要看提供服务和承担责任是否真的持续；到了 Iterate，要分清哪些结果必须纠正，什么问题仍值得新投入，以及什么知识可以让另一项研发借用。

以下承接前文的合成社区更正情境，但这是一个**另有正式实施条件与限域开放许可的假设分支**。起初的 Research Mandate 与随后准许隔离 Build／Verify 的安排，均不授予正式 Launch。隔离版用的权威样本和访问范围，不自动变成正式服务的可用来源；这个分支也不说明有关服务真实运行过。

## Launch：已获许可、完成 Deployment 和居民能用，是不同事实

有权者决定时，要知道准备向谁提供什么版本与实际服务、何时生效、所依前置确定没有、出现何种证据有权暂缓并恢复。已有一次独立 Verify 成功，要先逐项对照拟正式提供的组合：实际入口、身份、配置、外部运营方的真实契约和可取得的状态。即使制品和配置文本没变，正式依赖若只收件、不能依法供本人查回同笔结果，隔离结论仍不覆盖这项承诺。保持条件的部分可以在规则允许时沿用；受影响的部分要补同一目的的证据。须事前成立的条件在放行之前核；只能在部署后观察的，用获准的受控真实入口确认，未核不扩大到实际开放结论。对未获许可而允许无害的有限验证，只能做验证用途，不拿它代真实开放。有效决定也可能要求先核某条件：尚未满足不表示决策人没作选择，不得先开放；“齐了再议”则是还没有作决定。

**只改实际入口这一项。** 假设 B 的确切制品、配置、获准人群与支持安排都一样，实际 Deployment 有证；两案都用有代表性的获准身份对同一入口作行前约定的现场核验。

- 甲的目标居民入口已经按决定指向 B，路由及身份条件的实际覆盖也已查清；从代表性受检身份真能查到同笔的权威结果，还能走约定的拒绝或需要帮助的路径。在实际证据共同覆盖的范围内，可以说 B 已向对应人群提供。只有一次单一账号观察却未查清人群路由时，只报那一入口和身份的观察。这不表示其他人群已经开放、不表示这群人都使用过，也还不说明减少了追问。
- 乙的目标居民入口仍指向 A；B 只有控制方直连可以通过。Deployment 不变，但不可交“已向该人群提供 B”。如果 A 仍能按旧承诺服务，要继续保留这项实际服务，不因改了 Dashboard 就宣布人群已切换。仅没有现场记录时先说未知，不由此断言仍是 A。

这两个结论需要实际流量或有代表性的现场身份、正确的路由与组合证据，不以登录测试、成功公告或写回状态推断。另一方面，不能要求所有目标居民**先使用**才准作首次开放决定；当时有权决定用的是能在开放前得到的预备 Evidence，以及可承受的观察和恢复安排。开放后的实际结果不倒填事前依据。参照 [AWS AI-PDLC 固定版：Go/No-go Decision](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/outcomes/go-no-go-decision.md#L8-L36)、[Production Validation](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/7-launch/artifacts/production-validation.md#L13-L43) 与 [Microsoft Azure Well-Architected Framework：Progressive Exposure](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments#adopt-a-progressive-exposure-model)。前两份是阶段样例；后者说明可以按实有人群逐批提供、用所见健康状况再决定扩大，不给本 Product 规定平台、分批方式、强制关次或放行者。

## Operate：把受影响的人重新带回真实服务

服务按约实际提供，就须按已经有效的支持承诺值守，即使第一位居民还没有用。此前已有效的准备工作、A 的仍有效旧承诺、B 的使用事实，各有自己的时间和范围。当前负责处理的 Member 要能依法读取相关证据、判断影响并完成其权限内的处置；收到告警或排了一个人不等于能办，更不等于已经办。

**只改处置的实物证据。** 两案有同一告警、同一人已确认收到消息，发现页面把“待核实”误报成“已完成”。在第一案，现时还只有确认消息，未知是后续未开始或记录暂不可得；不能报恢复。在第二案，合格的处置方已经在实际入口纠正错报，独立同件核验重演“权威终态没有成立时不可报已完成”，也按适用约定查出受影响申请并向相应居民提供正确恢复路径。此时可以就已复验入口报行为恢复，就有个别实际依据的请求报补救；未见其他受影响者的证据不推所有人都恢复，也不因后来修对否认先前真错。

操作安排、责任、实际 Effect 还需要把时间分清。例如采集者 10:05 读到权威系统中同一笔首次有效更正 10:04 成立，不能用 10:05 当作业务生效时刻，也不能用一个相同 `TraceId` 猜 10:03 页面当时所见。只有原来的实际页面观察、同一业务对象，以及证实此前没有有效终态的权威依据对齐，才可把 10:03 的“已完成”判为早报。OpenTelemetry 对 [Timestamp、ObservedTimestamp 及 TraceId](https://opentelemetry.io/docs/specs/otel/logs/data-model/#field-observedtimestamp) 的字段定义支持这层区分；它不把日志相关性变成业务事实。

**Handoff 还要单独证明。** 接任责任已有效，有人却打不开旧请求的权威原件，是责任已归而履职受阻，不得报交接完成，也不把任务推回已经失去权限的原承担者。接任方能以自己的身份在真实入口处理同一类正常请求和异常，并确能接到告警及需接续处置的个案，才能在对应范围报告实际接手。没有转移的旧义务按有效安排继续；不能留一份支持手册后，就宣称有人正在承担。若原团队继续履职且无责任转移，仍须能证真正运行，无须虚构新的 Handoff。[AWS AI-PDLC 固定版：Steady-state Operating Handoff](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/8-operate/outcomes/steady-state-operating-handoff.md#L9-L35) 分别查具名负责和实际运行；[Google SRE Workbook：Incident Response](https://sre.google/workbook/incident-response/) 区分沟通、影响缓解、调查和跟进，这里不照搬其角色命令体系。

Chief 对团队提交的专业结论及其衔接负责；真实运行与修复由相应具权者负责。Delegate 可以追谁实际接过以及当前偏差是否动摇了 Owner 的承诺，不能把已读通知转述成恢复，也不能代现场有权者操作或改范围。有权处置的安排已经明确而且需要即时纠正时，不等待下一轮评议。确需改变既定承诺的，再以实际影响与可比选择退回由有权者决定。

## Iterate：用已经取得的实际结果改变判断，而不是改写事实

承接 Operate 的不仅是一张状态图，还包括谁确实使用过、谁可能被排在入口之外、表现在哪一段可确认，以及目前错误如何影响人。要检验最初的 Outcome Hypothesis，就先对齐原 Product Goal 的观察单位、适用人群、时段、可见结果和基线。再问变化是否来自 Feature 本身、对象组成变化、线下支持重排或别的原因。有些问题只靠现有数据不足以回答，可以取得许可后作比较或研究，不得用计划中的数字当成已测结果。

**一组数字回答两道题。** 假设约定观察 20 笔同类申请，16 笔实际进入网上查询，其中 15 笔被证实由本人在约定期内取得正确结果，另 4 笔直接求助人工。若已证第 16 笔到期没有取得结果，另 4 笔确知只经人工、未独立取得，就能对这个固定 `20 笔` 的观察期结算：已进入网上的笔数中独立取得结果为 **15/16**，约定的全部申请中为 **15/20**。若同样确定分母，但第 16 笔未获证据，则 **15/16** 与 **15/20** 只是已证明获得结果的比例，不能报最终比率；未知单列。若目标按人而非按笔统计，按原约定识别并去重人员，不能直接沿用两个比率。另四笔人工服务实际办到什么仍需另查。不能因为比率好看就撤掉有效的人工支持或洗掉一个已证的错报。[AWS AI-PDLC 固定版：KPI Performance Report](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/phases/9-iterate/artifacts/kpi-performance-report.md#L13-L52) 要分人群并对照原目标和干扰因素；[GOV.UK Service Manual：Measuring Completion Rate](https://www.gov.uk/service-manual/measuring-success/measuring-completion-rate) 的口径是已开始的数字交易，明确这不等于申请获准，也可另计需要协助的场景。本例的 **15/20** 是另一项合成结果指标，不冒充该指南定义。

由此产生三种不同的继续工作：

1. **原承诺的偏差**：曾把未完成误报为完成，即使正向平均值提高，也须按实际责任纠错、核补救并复验确切受影响组合。是否尝试新方向是另一项选择。
2. **尚未采用的新选择**：如果真正痛点是外方处理慢，与某个查询页面长相无关，就带证据回 Discover；如果要扩大到别人代查、改变权威来源或放宽时限，涉及权源或承诺，回 Define 取舍。先改正实现、不改有效要求的工作，不必伪装成新 Product Goal。
3. **可能可复用的能力**：比如把“独立验证是否同一业务对象和正确时点”的 Practice 纳入 Generic Product Engineering System，保输入、可得权威来源、失败条件和效果边界。对另一 Product，仍须由其有权方 Adoption、由适任 Member 重新按本地范围取证。一个 Product 的历史通过不随 Practice 转移；即使换人继续同一 Product，实际 Handoff 也得另证。

```mermaid
flowchart TD
  accTitle: Launch、Operate、Iterate 的证据链
  accDescr: Verify 的同一候选证据支持 Launch 的范围判断；实际入口证据不自动证明用户已使用。Operate 查实际接手与恢复，Iterate 对照原对象和目标，可将偏差回到原义务、将新选择回到 Discover 或 Define、将条件明确的做法留作 Practice。
  V["Verify · Candidate + Evidence"] -->|"正式 Release 条件须匹配；隔离 Evidence 只按适用范围沿用"| L["Launch · Effective Approval / Deployment / Actual Access"]
  L -->|"真实入口与支持责任"| O["Operate · Actual Use / Handoff / Recovery"]
  O -->|"观察对象、时段、事实和未证"| I["Iterate · Product Goal / Outcome Hypothesis"]
  I -->|"已有承诺偏差"| F["Correction · 核实纠偏结果"]
  I -->|"新目标、范围或制度条件"| N["Discover / Define · 新的有权判断"]
  I -->|"仍须另核采用条件"| P["Practice · Generic Product Engineering System"]
```

*图　从候选 Evidence 到真实使用判断，结论每次只扩到所覆盖的条件。回访已作的判断不是排定审批，保留一种 Practice 也不等于下一 Product 已采用。本册到 Iterate 的新证据与下一项决定为止。*

需要深入核哪一方真实接手，可查 [Artifact、Outcome、Dependency 与 Acceptance](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Artifacts-Dependencies-and-Acceptance)；要判断何种做法能带到下一 Product，见 [Generic Product Engineering System](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Generic-Product-Engineering-System)。

[返回前置 Glossary](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Glossary) · [回到第一册读路](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team)
