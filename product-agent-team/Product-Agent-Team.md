# Product Agent Team：从构想到可依赖的 Product

[Glossary：先区分对象、权力、工作与结果](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Glossary)

一个新想法不必先变成一份完整的任务。值得接住的是尚待确定的问题：谁想取得什么结果，现有办法为何不够，哪一部分值得由 Product 承担。原型可以帮助回答其中的问题，却不能代替对这些问题的回答。

本册研究 Product Agent Team 怎样承担 PDLC 的专业工作，以及 Owner 怎样通过担任 Delegate 的 Personal Agent 把工作委托出去，而不失去对价值、范围和关键承诺的控制。Personal Agent 可以受托与不同领域的 Agent Team 协作；本册只深入 PDLC，不把 Product 的专业规范推广到其他领域。一个真实 Product 的结果、一次可靠的委托、下次也能采用的知识和能力，都是值得追求的，分别用不同证据判断。读这册书不需要任何 Plugin。

## 主线：带着前一段成立的判断往下读

1. **[Discover → Define → Design：从想法到可以依赖的约定](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Opportunity-Commitment-and-Design)。** “这里收到一条请求”与“那边已作决定，而且本人可查”之间少的是什么？从所观察的问题得到一项有范围的机会，到区分 Product 准备对谁承担何种结果，再到怎样取得权威依据。所交给下一段的是确定或拟议的 Scope、Acceptance Criteria 和需要审查的外部依赖。若用户真正卡在另一处，回 Discover；若保不住承诺，回 Define，由有权者选择，而不是悄悄改页面提示。
2. **[Plan → Build → Verify：从可说明的 Design 到同一候选可核](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Verifiable-Increment)。** 就像上一段的 Research Mandate 不许真实实施，不同工作需要自己的有效条件。只有实际可取得的输入、权限和环境才能支持开工；下一段接的是确切可复取的候选、同一组合的 Observation、有效要求，以及哪些结论经过独立核对。某一配置变化足以使旧 Evidence 不再支持本次范围，不因分支名相同而照搬旧“通过”。
3. **[Launch → Operate → Iterate：让证据走到真实使用和下一次研发](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-From-Launch-to-Iteration)。** Verify 给出的是哪一版本、哪一条件下的知识；正式组合与开给哪一群人须另外核。服务供给后要查真实值守、处置和用户能否取得结果。最后根据原 Product Goal 与实际人群、时间及证据，分别决定欠的结果怎么补、新方向值不值得研究、哪种 Practice 可以带给下一件工作。

这些是不同的专业问题，不是九道审批。现有可用结论可以经核继续使用，新证据可以重开相应判断，也不必从 Discover 重做任何不受影响的工作。阶段的组织参照固定版 [AWS AI-PDLC](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/README.md)；哪些约束对具体 Product 有效，仍看本册明确说明的适用条件和实际 Adoption。

## 何时去查专业依据

每个接缝都能同时问三件事：Generic Product Engineering System 提供了怎样可维护的规则和环境；谁真的有合适的 Competence、Post 和 Authority；专业实践与持续研发管理怎样把判断变成有效工作，再用真实效果修正判断。三件事可以相互推动，不能拆成三步，也不是三个已经立项的工程。

卡在权源、对象或要求时，先回这次待判的原条件，再查 [Professional Reference](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Reference)。这层另给专业模型、证据、角色和维护取舍的深度，不要求读者先读完所有条目。例如：要改变承诺，查 [Specification 与 Requirements Baseline](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Requirements-Specification-and-Effective-Baselines)；只知道谁签了名还不知道能否独立判断，查 [Role 与 Team Competence](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Roles-and-Team-Competence)；想分清换人继续同一 Product 和另一 Product 采用共同做法，查 [Generic Product Engineering System](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Generic-Product-Engineering-System)。读完带着可改变本件事的判断回主线，不用把参考层当操作清单。

## 独立 Case

[会议室预约：场地方裁定时，一条旧取消能否改变当前安排？](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-cases--meeting-room-reservation--External-Allocation-and-Late-Cancellation) 是可以单独读完的合成说明。读者可从 User 要取得的结果读到外方 Authority、原生效安排、正反与未知路径、核验和支持接手。合成业务时刻、规则和过渡扩展都不是实际 Product、试验或部署。
