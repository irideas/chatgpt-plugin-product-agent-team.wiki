# Product Agent Team：产品研发的知识与规范

## 为什么研究产品智能体团队

设想一款产品已经提交了新版本。开发人员说候选能运行，核验人员说旧用户可以继续使用，负责运行的人却拿不到新配置，用户仍然从旧入口取得结果。同一句“已经完成”在这里可能说的是四件不同的事。关键不仅是把消息传给更多人，而是弄清每个人在判断什么，依据是否指向同一对象，他们又有权决定什么。只要这些关系仍然含混，团队越大，越容易让几个各自正确的结论拼成一个错误结论。

本册研究人类委托人（Owner）如何通过受托代理（Delegate），委托一个专业智能体团队开展真实产品研发。**Product Agent Team（产品智能体团队）**是其中承担产品专业工作的组织模型。队内由团队负责人（Chief）和专业工作岗位（Worker）承担职责；Owner 与 Delegate 不是队内岗位。产品面对真实使用者和已经有效的承诺，不能只以写出设计或完成活动为终点。围绕一次研发，有两种值得分别评价的成果：本次承诺是否兑现，以及从中形成的规则、方法和可用资产在别的产品、版本和条件下是否仍有用。本次成功不能替后来的采用者回答第二个问题。

![一项产品研发形成两类结果：本次交付是否按约可接收，以及产生的知识和资产能否被后续研发重新采用。](https://raw.githubusercontent.com/wiki/irideas/chatgpt-plugin-product-agent-team/product-agent-team/assets/two-kinds-of-results.png)

*图 1　两列分别回答这次兑现什么、之后能采用什么，不是固定工序。左边查约定范围内的适格接收和实际使用；右边由后续产品依自己的条件重新验证。仍有效的承诺继续适用，不从图中推出新的权限。*

## 本册解释的是什么

主线是 **Product Development Life Cycle（产品开发生命周期，PDLC）**。本册取 AWS AI-PDLC 的九个阶段观察真实研发的专业活动和成果，从 Discover（发现）到 Iterate（迭代）。每个阶段提出不同的专业问题；阶段不规定人员独立性、不授予权限，也不能用一个“评议通过”替代实际开始、对外开放或运行接手。项目、软件和运行各有其生命周期，本册在它们会改变产品研判时解释关系，不展开为一般的产品经营管理。

对同一项专业工作，可以同时问三个问题。它们不是前后相继的三项工程，也不预定要拆成几个项目。

- **工程条件。** 哪套通用规范、专业方法和受控资料可维护与复用，这款产品实际采用了哪一部分，现用的环境是否能支持结论？
- **组织与能力。** 专业角色定义了什么责任，具体团队设了什么岗位，实际担任者是否有相应胜任、独立性和权力？
- **专业工作与持续研发。** 这次活动形成了什么产物和真实结果，是否仍兑现有效承诺，出现反证后会改变哪些判断、义务和可复用知识？

三种解释能导向不同结论。权限正确但材料是旧版，先前真取得的结果并不因此覆盖新版；材料正确但无人能作所要求的独立判断，产品条件也不能替组织补证；若两项局部都正确却无法兑现同一承诺，则要重新审视组合和相依的产品决定。它们可以从任一阶段交叉辨认。

首个重点领域是 Web 产品研发。规范性陈述说明适用范围、约束和依据；来源样例说明一种实践怎样运作；书内的合成场景用于推翻错误解释。三者不得互相替代。ChatGPT 插件是另一册研究的产品形态，不是本册知识成立的前提或唯一用途。

## 怎样读这册书

**先认对象，再问产品到底承诺了什么。** [产品、团队、项目与委托](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Product-Team-Project-and-Mandate)区分长期承诺、组织和一次有界授权。[产品模型](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Product-Model-Scope-and-Increments)分开产品方向、可交付增量与使用效果；[研发轮次与连续责任](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Development-Cycles-and-Continuing-Responsibilities)解释为什么不同发布不一定是不同轮次。

**同一条业务事实，为什么到了不同模型里会有不同含义？** [概念模型与领域模型](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Concept-and-Domain-Models)从身份、权限和真实事件出发，[五种模型的边界与一致性](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Models-and-Consistency)解释怎样不把业务事实误当产品取舍。[需求表达与边界](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Requirements-Expressions-and-Boundaries)分辨故事、用例、场景、明确义务与验收准则；[需求规格与有效基线](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Requirements-Specification-and-Effective-Baselines)和[决策知识](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Product-Development-Decision-Knowledge)再回答规则何时生效、原判断还能用到哪里。

**交出一份产物，怎样知道它真的可以被依赖？** [九阶段的专业活动与成果](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-AI-PDLC-Phases-and-Professional-Outcomes)按各阶段要回答的问题组织知识。[贯穿 AI-PDLC 的代表性工作产物](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Working-Products-Across-AI-PDLC)则说明后续接手人能凭哪些具体材料作判断。[专业产物、依赖与接受](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Artifacts-Dependencies-and-Acceptance)解释完成、真实符合与有效接受为何分开。[AI-PDLC 与专业知识](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-AI-PDLC-and-Professional-Knowledge)及[专业实践的组织与完整方法](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Practices-and-Method-Composition)说明怎样选取互补做法，并确认整体足够，而不是逐条走流程。

**谁该做判断、谁可以作决定、谁须继续负责？** [专业职责与角色要求说明](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Responsibilities-and-Role-Profiles)解释怎样组织可跨产品复用的职责及本地岗位。[专业角色与团队胜任](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Professional-Roles-and-Team-Competence)分开任职、实际表现和独立性。[Delegate 岗位规范](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Delegate-Role-and-Responsibility)处理代表责任与授权；[AI 自主程度、人类监督与证据](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Autonomy-Human-Oversight-and-Evidence)回答人的监督何时真正能影响结果。

**怎样把这次有效的专业工作变成另一个产品能采用的知识？** [通用产品研发工程体系](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Generic-Product-Engineering-System)区分可共用的规则与资产、某产品的有效采用和实际履职，以及旧服务、交接和新结果怎样继续承担。[工作规范的效力与选择](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-Work-Norms-and-Applicability)再问一条规定何时约束本次工作、哪些办法允许等效替换。

这些是阅读入口，不是执行顺序。可以从一个一直困扰你的判断进入，循专业内容理解它与产品、团队和工程依据的关系。看同一条结论在相邻条件下为何会变，比记住阶段、岗位和文档的名称更重要。

## 独立案例

[改期后，一条旧取消请求还能改变哪项预约？](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Product-Agent-Team-cases--meeting-room-reservation--External-Allocation-and-Late-Cancellation)保留场地方决定权，用两条只改变是否已生效改期的历史，检验领域模型、产品承诺与交验依据能否得到同一判断。案例可独立读，是合成例，不是本册的执行主线。

## 容易混读的几组词

- **Product（产品）、Project（项目）、Mandate（委托）。** 产品在版本交替中继续承担对使用者的承诺；项目围绕临时目标和明确终点；委托表达本次受托的事项、权力和边界。它们可以重叠，不是同一个对象。
- **Activity（活动）、Artifact（工作产物）、Outcome（结果）、Acceptance（接受）。** 所做的工作、形成的可用成果载体、实际成立的事实或决定、接收方按权认可，是四个彼此不能替代的判断。
- **Role Family（角色族）、Role（角色）、Role Profile（角色要求说明）、Post（岗位）、Member（成员）。** 角色族组织专业知识，角色归纳稳定职责，说明限定适用条件，岗位在具体团队承接责任，成员实际任职。组织关系、能力和当期行权不能互推。
- **Requirement（需求）、Requirements Baseline（需求基线）、Adoption（采用）。** 需求表述行为或约束；基线保存对明确对象和用途已经确立的一组条件；采用说明谁让哪些条件在什么范围生效。文件发布、实际采用、真实履行和获得效果不能共用一个结论。

[返回两册入口](https://github.com/irideas/chatgpt-plugin-product-agent-team/wiki/Home)
