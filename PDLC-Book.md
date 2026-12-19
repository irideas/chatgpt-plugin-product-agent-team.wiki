<a name="pdlc-s001"></a>

# PDLC（产品开发生命周期）的领域模型与体系规范｜Product Agent Team 第一册

[术语索引](PDLC-Glossary#pdlc-s249)　·　[十四个角色](PDLC-03-Roles#pdlc-s057)　·　[阶段与转段](PDLC-03-Phases#pdlc-s042)　·　[References · 出处与适用范围](PDLC-References#pdlc-s256)

文中的组织分工是本书提出的模型。书中的业务情境用于解释判断，均为假设。可从[各编之间的联系](PDLC-01-Product#pdlc-s017)查读专题，或查阅[术语索引](PDLC-Glossary#pdlc-s249)与[出处及适用范围](PDLC-References#pdlc-s256)。

人常在还说不清产品应该是什么的时候，就已经知道有件事值得改变。等到产品真的有人使用，局面恰好倒过来。提出想法的人也许已经转去做别的事，最初的开发者也离开了，但曾经答应用户的事仍然有效。<strong>一端是尚未形成的意图，另一端是已经有人依赖的承诺。产品研发使前者有机会成为后者，也不断用事实纠正两者之间的距离。</strong>

Product Development Life Cycle（PDLC，产品开发生命周期）研究一项改变如何从机会变成可依赖的产品，又如何在真实使用中受到检验、得到维护和修正。这里的“产品”包括软件所提供的服务。使用者依靠它办理事务，业务方决定哪些结果成立，出资者选择哪些改变值得投入，专业人员负责使承诺在现实条件下成立。几方可能同属一家公司，承担的责任却有不同来源。

<strong>贯穿生命周期的是同一个产品在变化中的责任。</strong> 一件已经部署的制品可以尚未向人提供服务。一个只论证了不可行性的研究可以圆满结束。一个暂时没有新项目的产品仍有用户、缺陷和必须维持的能力。要解释这三种情况，既要研究每个时期发生了什么，也要研究业务、技术、组织和制度如何共同决定用户实际能依靠什么。

本书从 Discover（发现）讲到 Iterate（迭代）。[阶段](PDLC-03-Discovery-and-Definition#pdlc-s084)解释从提出问题到改变服务，哪些认识和条件发生了变化。[专业领域](PDLC-06-Requirements#pdlc-s145)解释同一项责任为什么要跨过多个阶段。运行中的反证既可能要求修复实现，也可能迫使团队重新定义问题。在这一往复中，产品继续服务，原有责任仍要有人承担。

Agent（智能体）能够围绕目标选择行动、根据反馈调整工作。Personal Agent（个人助手）接受一项代表委托，便在授权范围内成为[Delegate（受托代表）](PDLC-02-Organization#pdlc-s025)。几名智能体分担研究、设计与验证，仍然要有人独立判断整组工作能否兑现承诺。这里的[独立](PDLC-02-Organization#pdlc-s019)指可以依据事实质疑原设想、提出相反意见。团队可在授权内选择专业做法。若要改变委托目的、缩小用户已有权益或免除服务责任，还须确认规则允许这种改变，以及谁对该事项有[相应的决定权](PDLC-05-Decisions#pdlc-s139)。<strong>Product Agent Team（产品智能体团队）</strong>是围绕同一产品持续承担这种专业责任的独立团队。团队中，[Chief 与 Worker](PDLC-02-Organization#pdlc-s024)分别承担整体与专项责任。引入智能体后，谁能改变承诺、谁能提出异议、谁能在成员更替后接住旧责任，这些原本就存在的组织问题变得更加突出。

---

## 第一册目录

- [第一编 产品世界与研发组织的来历](PDLC-01-Product#pdlc-s002)
- [第二编 委托与组织](PDLC-02-Organization#pdlc-s018)
- [第三编 产品演进与专业分工](PDLC-03-Phases#pdlc-s039)
  - [阶段、成果与研发策划](PDLC-03-Phases#pdlc-s041)
  - [专业角色在生命周期中的分布](PDLC-03-Roles#pdlc-s057)
  - [全生命周期中的价值、发现与定义](PDLC-03-Discovery-and-Definition#pdlc-s084)
- [第四编 规范与专业知识](PDLC-04-Practices#pdlc-s104)
- [第五编 证据与决定](PDLC-05-Decisions#pdlc-s131)
- [第六编 专业领域的纵深](PDLC-06-Requirements#pdlc-s145)
  - [需求工程与有效基线](PDLC-06-Requirements#pdlc-s146)
  - [架构、配置与数据演进](PDLC-06-Architecture-and-Data#pdlc-s156)
  - [验证、度量与服务连续性](PDLC-06-Quality-and-Reliability#pdlc-s170)
  - [跨阶段的保护与可用性](PDLC-06-Protection#pdlc-s185)
  - [Web 产品中的人、界面、数据与服务](PDLC-06-Web#pdlc-s198)
  - [人机协作、能力评价与监督](PDLC-06-Competence#pdlc-s216)
    - [AI 参与的六种分工](PDLC-06-Competence#pdlc-s216a) · [逐件审核与代执行](PDLC-06-Competence#pdlc-s216c) · [分段预授权与界内端到端](PDLC-06-Competence#pdlc-s216d)
- [第七编 运行、演进与连续责任](PDLC-07-Operations#pdlc-s222)
- [分类术语与定义索引](PDLC-Glossary#pdlc-s249)
- [References · 出处与适用范围](PDLC-References#pdlc-s256)
- [AWS AI-PDLC 参照附录](PDLC-AWS-Reference) · [九阶段、十四角色与成果](PDLC-AWS-Responsibilities) · [专业实践反查](PDLC-AWS-Practices)

- [逐页宣讲附录 · 从愿望到 Web 产品与会议室预约案例](PDLC-Talks)

## 从问题进入

- [独立团队能决定什么？](PDLC-02-Organization#pdlc-s019) → [岗位要求、任职、履职证据与决定权](PDLC-02-Organization#pdlc-s023) → [谁的同意可以改变哪件事](PDLC-05-Decisions#pdlc-s139)
- [谁在何处承担专业责任？](PDLC-03-Roles#pdlc-s057) → [从角色名查成果与下游](PDLC-03-Roles#pdlc-s058) → [哪些本地原件能支持判断](PDLC-04-Practices#pdlc-s110)
- [规则改变会推翻什么？](PDLC-04-Practices#pdlc-s128) → [基线改变后，哪些承诺和证据仍然有效](PDLC-06-Requirements#pdlc-s151) → [改变一批服务时谁继续对旧件负责](PDLC-07-Operations#pdlc-s242)

## 读图

- [阶段判断图](PDLC-03-Phases#pdlc-s044)
- [组织与跨阶段责任图](PDLC-03-Roles#pdlc-s081)
- [三项研究关系图](PDLC-04-Practices#pdlc-s126)

---

[回到页首](#pdlc-s001)　·　[下一页 · 产品世界与研发组织的来历](PDLC-01-Product#pdlc-s002)
