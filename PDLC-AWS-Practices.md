# Practice · 一项专业实践保护哪些成果

[附录入口](PDLC-AWS-Reference) · [九阶段与专业主责](PDLC-AWS-Responsibilities) · [采纳与监督](PDLC-AWS-Adoption) · [宿主与分发](PDLC-AWS-Distribution) · [第一册](PDLC-Book)

实践号来自本书的研究分类。原表按谁主责与活动形成什么来读，这里按“这项判断错了会损害什么结果”重新编组。同一件可以受多种实践保护。425 处关系由本书提出，不能当作来源方的采用决定，亦未证明每一对在任一产品上都成立。见[实践范围与结果](PDLC-04-Practices#pdlc-s106a)。

例如 [L411 integration test results](PDLC-AWS-Build#aws-l411) 既依赖版本身份，也依赖实际集成、可判定的联合行为和回归范围。仅报告两端通过，会让整组失效仍看似合格。反向查 [L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)，要同时问真实准备、谁可作决定及传给执行者的内容是否仍为同一项。

<a name="aws-p01"></a>

## P01 · 持续发现留下问题证据与相反解释

[L119 opportunity brief](PDLC-AWS-Discover#aws-l119)、[L123 stakeholder map](PDLC-AWS-Discover#aws-l123)、[L126 validated problem statement](PDLC-AWS-Discover#aws-l126)、[L129 user personas](PDLC-AWS-Discover#aws-l129)、[L396 committed design partners](PDLC-AWS-Build#aws-l396)、[L634 support/VoC trend analysis](PDLC-AWS-Operate#aws-l634)、[L635 tagged support-ticket dataset](PDLC-AWS-Operate#aws-l635)、[L697 experiment results](PDLC-AWS-Iterate#aws-l697)、[L698 feedback insights report](PDLC-AWS-Iterate#aws-l698)、[L699 ongoing insights feed](PDLC-AWS-Iterate#aws-l699)、[L700 next-cycle opportunity backlog](PDLC-AWS-Iterate#aws-l700)、[L706 user feedback log](PDLC-AWS-Iterate#aws-l706)、[L707 NPS &amp; health scores](PDLC-AWS-Iterate#aws-l707)

<a name="aws-p02"></a>

## P02 · 范围取舍明确保留与放弃的承诺

[L120 vision statement](PDLC-AWS-Discover#aws-l120)、[L137 strategic alignment statement](PDLC-AWS-Discover#aws-l137)、[L168 signed product charter](PDLC-AWS-Define#aws-l168)、[L170 product roadmap](PDLC-AWS-Define#aws-l170)、[L172 MVP scope statement](PDLC-AWS-Define#aws-l172)、[L195 charter draft](PDLC-AWS-Define#aws-l195)、[L243 validated business-value alignment](PDLC-AWS-Design#aws-l243)、[L245 confirmed scope/budget or change request](PDLC-AWS-Design#aws-l245)、[L320 portfolio priority decision](PDLC-AWS-Plan#aws-l320)、[L325 prioritized backlog](PDLC-AWS-Plan#aws-l325)、[L326 delivery-ready work items](PDLC-AWS-Plan#aws-l326)、[L394 scope-change decisions](PDLC-AWS-Build#aws-l394)、[L687 updated roadmap](PDLC-AWS-Iterate#aws-l687)、[L703 deprecation plan](PDLC-AWS-Iterate#aws-l703)

<a name="aws-p03"></a>

## P03 · 投入评估说明可行条件

[L122 business case](PDLC-AWS-Discover#aws-l122)、[L124 feasibility memo](PDLC-AWS-Discover#aws-l124)、[L125 market analysis report](PDLC-AWS-Discover#aws-l125)、[L127 opportunity sizing](PDLC-AWS-Discover#aws-l127)、[L128 ROI model](PDLC-AWS-Discover#aws-l128)、[L130 competitive landscape report](PDLC-AWS-Discover#aws-l130)、[L131 pricing benchmark report](PDLC-AWS-Discover#aws-l131)、[L132 ROI technical inputs](PDLC-AWS-Discover#aws-l132)、[L138 approved budget &amp; investment commitment](PDLC-AWS-Discover#aws-l138)、[L167 approved business case](PDLC-AWS-Define#aws-l167)、[L169 commercial model decision](PDLC-AWS-Define#aws-l169)、[L271 updated ROI model](PDLC-AWS-Design#aws-l271)、[L395 business-case reconfirmation or reset](PDLC-AWS-Build#aws-l395)、[L426 budget burn report](PDLC-AWS-Build#aws-l426)、[L606 revenue report](PDLC-AWS-Operate#aws-l606)、[L607 margin &amp; CAC/LTV report](PDLC-AWS-Operate#aws-l607)、[L625 win-loss insights](PDLC-AWS-Operate#aws-l625)、[L684 portfolio investment decision](PDLC-AWS-Iterate#aws-l684)、[L685 profitability assessment vs. business case](PDLC-AWS-Iterate#aws-l685)、[L710 updated business case](PDLC-AWS-Iterate#aws-l710)、[L711 reforecast decision](PDLC-AWS-Iterate#aws-l711)

<a name="aws-p04"></a>

## P04 · 效果度量给出能推翻预期的观察

[L121 outcome hypothesis](PDLC-AWS-Discover#aws-l121)、[L171 KPI definitions](PDLC-AWS-Define#aws-l171)、[L243 validated business-value alignment](PDLC-AWS-Design#aws-l243)、[L328 telemetry plan](PDLC-AWS-Plan#aws-l328)、[L345 benefits plan](PDLC-AWS-Plan#aws-l345)、[L346 approved benefits plan](PDLC-AWS-Plan#aws-l346)、[L408 instrumented code](PDLC-AWS-Build#aws-l408)、[L414 assumptions &amp; benefits-tracking log](PDLC-AWS-Build#aws-l414)、[L494 benefits-readiness report](PDLC-AWS-Verify#aws-l494)、[L495 verified KPI telemetry](PDLC-AWS-Verify#aws-l495)、[L549 pre-launch metrics baseline](PDLC-AWS-Launch#aws-l549)、[L562 live launch KPI dashboard](PDLC-AWS-Launch#aws-l562)、[L563 connected KPI data pipeline](PDLC-AWS-Launch#aws-l563)、[L631 business performance report](PDLC-AWS-Operate#aws-l631)、[L633 ongoing benefits tracking](PDLC-AWS-Operate#aws-l633)、[L686 benefits-realization report](PDLC-AWS-Iterate#aws-l686)、[L694 scheduled benefits reviews](PDLC-AWS-Iterate#aws-l694)、[L695 KPI performance report](PDLC-AWS-Iterate#aws-l695)、[L696 adoption metrics](PDLC-AWS-Iterate#aws-l696)、[L697 experiment results](PDLC-AWS-Iterate#aws-l697)、[L709 benefits-shortfall report](PDLC-AWS-Iterate#aws-l709)

<a name="aws-p05"></a>

## P05 · 领域建模区分业务事实

[L179 process models](PDLC-AWS-Define#aws-l179)、[L180 system-to-process map](PDLC-AWS-Define#aws-l180)、[L182 capability gap report](PDLC-AWS-Define#aws-l182)、[L193 support process model](PDLC-AWS-Define#aws-l193)、[L270 business-rules catalog](PDLC-AWS-Design#aws-l270)

<a name="aws-p06"></a>

## P06 · 需求维护确定适用条款

[L173 requirements document](PDLC-AWS-Define#aws-l173)、[L174 approved requirements](PDLC-AWS-Define#aws-l174)、[L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175)、[L177 traceability matrix](PDLC-AWS-Define#aws-l177)、[L181 change impact assessment](PDLC-AWS-Define#aws-l181)、[L184 NFR document](PDLC-AWS-Define#aws-l184)、[L192 test-to-requirement coverage map](PDLC-AWS-Define#aws-l192)、[L194 affected-audiences list](PDLC-AWS-Define#aws-l194)、[L196 stakeholder workshop outcomes](PDLC-AWS-Define#aws-l196)、[L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199)、[L267 design-requirements validation](PDLC-AWS-Design#aws-l267)、[L268 updated traceability matrix](PDLC-AWS-Design#aws-l268)、[L270 business-rules catalog](PDLC-AWS-Design#aws-l270)、[L326 delivery-ready work items](PDLC-AWS-Plan#aws-l326)、[L412 clarified requirements](PDLC-AWS-Build#aws-l412)、[L413 change impact report](PDLC-AWS-Build#aws-l413)、[L415 requirements questions log](PDLC-AWS-Build#aws-l415)、[L423 change control package](PDLC-AWS-Build#aws-l423)

<a name="aws-p07"></a>

## P07 · 交互研究解释用户行为与恢复路径

[L129 user personas](PDLC-AWS-Discover#aws-l129)、[L258 journey map / service blueprint](PDLC-AWS-Design#aws-l258)、[L259 IA spec](PDLC-AWS-Design#aws-l259)、[L260 design specification](PDLC-AWS-Design#aws-l260)、[L261 visual design mockups](PDLC-AWS-Design#aws-l261)、[L262 interactive prototype](PDLC-AWS-Design#aws-l262)、[L263 usability findings](PDLC-AWS-Design#aws-l263)、[L265 approved design package](PDLC-AWS-Design#aws-l265)、[L266 build-ready package](PDLC-AWS-Design#aws-l266)、[L477 visual QA report](PDLC-AWS-Verify#aws-l477)

<a name="aws-p08"></a>

## P08 · 可访问性评价指出哪些使用条件仍受阻

[L260 design specification](PDLC-AWS-Design#aws-l260)、[L264 accessibility design report](PDLC-AWS-Design#aws-l264)、[L272 design-aligned test designs](PDLC-AWS-Design#aws-l272)、[L486 accessibility audit report](PDLC-AWS-Verify#aws-l486)

<a name="aws-p09"></a>

## P09 · 架构取舍保留方案成立的前提

[L124 feasibility memo](PDLC-AWS-Discover#aws-l124)、[L178 solution recommendation](PDLC-AWS-Define#aws-l178)、[L183 technical feasibility findings](PDLC-AWS-Define#aws-l183)、[L184 NFR document](PDLC-AWS-Define#aws-l184)、[L185 dependency list](PDLC-AWS-Define#aws-l185)、[L242 build-vs-buy decision](PDLC-AWS-Design#aws-l242)、[L244 architecture executive approval](PDLC-AWS-Design#aws-l244)、[L249 technical options assessment](PDLC-AWS-Design#aws-l249)、[L250 architecture document](PDLC-AWS-Design#aws-l250)、[L251 decision log](PDLC-AWS-Design#aws-l251)、[L276 decision log from design reviews](PDLC-AWS-Design#aws-l276)、[L327 enabler backlog](PDLC-AWS-Plan#aws-l327)、[L416 architecture status report](PDLC-AWS-Build#aws-l416)、[L417 resolved technical blockers](PDLC-AWS-Build#aws-l417)、[L418 technical impact analysis](PDLC-AWS-Build#aws-l418)、[L419 design guidance sessions](PDLC-AWS-Build#aws-l419)、[L420 conformance findings](PDLC-AWS-Build#aws-l420)、[L421 updated ADRs](PDLC-AWS-Build#aws-l421)、[L496 architecture validation report](PDLC-AWS-Verify#aws-l496)、[L497 architectural risk report](PDLC-AWS-Verify#aws-l497)、[L636 architectural health report](PDLC-AWS-Operate#aws-l636)、[L637 scale-readiness report](PDLC-AWS-Operate#aws-l637)、[L638 architecture updates](PDLC-AWS-Operate#aws-l638)、[L688 updated architecture roadmap](PDLC-AWS-Iterate#aws-l688)、[L689 modernization plan](PDLC-AWS-Iterate#aws-l689)、[L702 prioritized tech-debt list](PDLC-AWS-Iterate#aws-l702)

<a name="aws-p10"></a>

## P10 · 兼容性核验界定组合

[L185 dependency list](PDLC-AWS-Define#aws-l185)、[L252 integration map](PDLC-AWS-Design#aws-l252)、[L253 data model](PDLC-AWS-Design#aws-l253)、[L254 API specification](PDLC-AWS-Design#aws-l254)、[L272 design-aligned test designs](PDLC-AWS-Design#aws-l272)、[L339 test plan](PDLC-AWS-Plan#aws-l339)、[L404 feature code](PDLC-AWS-Build#aws-l404)、[L411 integration test results](PDLC-AWS-Build#aws-l411)、[L480 migration runbook validation](PDLC-AWS-Verify#aws-l480)、[L487 regression test results](PDLC-AWS-Verify#aws-l487)、[L542 rollback safety sign-off](PDLC-AWS-Launch#aws-l542)

<a name="aws-p11"></a>

## P11 · 防护设计说明控制效果

[L187 security control requirements](PDLC-AWS-Define#aws-l187)、[L188 control-to-test coverage map](PDLC-AWS-Define#aws-l188)、[L255 threat model](PDLC-AWS-Design#aws-l255)、[L256 approved security patterns](PDLC-AWS-Design#aws-l256)、[L340 security test plan](PDLC-AWS-Plan#aws-l340)、[L341 pipeline security controls](PDLC-AWS-Plan#aws-l341)、[L400 vulnerability scan report](PDLC-AWS-Build#aws-l400)、[L401 triaged vulnerabilities](PDLC-AWS-Build#aws-l401)、[L478 security test report](PDLC-AWS-Verify#aws-l478)、[L616 patched dependencies](PDLC-AWS-Operate#aws-l616)、[L617 security monitoring alerts](PDLC-AWS-Operate#aws-l617)、[L618 security incident postmortems](PDLC-AWS-Operate#aws-l618)、[L620 access review results](PDLC-AWS-Operate#aws-l620)、[L690 security posture report](PDLC-AWS-Iterate#aws-l690)

<a name="aws-p12"></a>

## P12 · 隐私与合规评价界定用途与限制

[L133 regulatory risk flag](PDLC-AWS-Discover#aws-l133)、[L134 data-sensitivity flag](PDLC-AWS-Discover#aws-l134)、[L176 data inventory &amp; classification](PDLC-AWS-Define#aws-l176)、[L186 applicable-regulations list](PDLC-AWS-Define#aws-l186)、[L189 privacy impact assessment](PDLC-AWS-Define#aws-l189)、[L190 confirmed data classification](PDLC-AWS-Define#aws-l190)、[L257 security/compliance approval](PDLC-AWS-Design#aws-l257)、[L342 evidence collection plan](PDLC-AWS-Plan#aws-l342)、[L483 compliance go/no-go](PDLC-AWS-Verify#aws-l483)、[L548 legal approval](PDLC-AWS-Launch#aws-l548)、[L615 audit evidence](PDLC-AWS-Operate#aws-l615)、[L619 audit report / attestation](PDLC-AWS-Operate#aws-l619)、[L691 regulatory change impact](PDLC-AWS-Iterate#aws-l691)

<a name="aws-p13"></a>

## P13 · 供方评价辨认外部保证与缺口

[L185 dependency list](PDLC-AWS-Define#aws-l185)、[L242 build-vs-buy decision](PDLC-AWS-Design#aws-l242)、[L247 vendor partnership agreement](PDLC-AWS-Design#aws-l247)、[L269 vendor evaluation scorecard](PDLC-AWS-Design#aws-l269)、[L273 vendor risk assessment](PDLC-AWS-Design#aws-l273)、[L275 vendor selection process outputs](PDLC-AWS-Design#aws-l275)、[L427 managed vendor deliverables](PDLC-AWS-Build#aws-l427)

<a name="aws-p14"></a>

## P14 · 增量集成交出可运行组合

[L331 working CI/CD pipeline](PDLC-AWS-Plan#aws-l331)、[L402 MVP](PDLC-AWS-Build#aws-l402)、[L403 implemented workitems](PDLC-AWS-Build#aws-l403)、[L404 feature code](PDLC-AWS-Build#aws-l404)、[L406 merged code in main branch](PDLC-AWS-Build#aws-l406)、[L408 instrumented code](PDLC-AWS-Build#aws-l408)、[L411 integration test results](PDLC-AWS-Build#aws-l411)、[L417 resolved technical blockers](PDLC-AWS-Build#aws-l417)、[L704 patched application release](PDLC-AWS-Iterate#aws-l704)

<a name="aws-p15"></a>

## P15 · 同行评审保留异议及处置

[L351 changelog review process](PDLC-AWS-Plan#aws-l351)、[L405 reviewed code](PDLC-AWS-Build#aws-l405)、[L406 merged code in main branch](PDLC-AWS-Build#aws-l406)、[L407 lint/static-analysis report](PDLC-AWS-Build#aws-l407)、[L420 conformance findings](PDLC-AWS-Build#aws-l420)、[L428 reviewed change log](PDLC-AWS-Build#aws-l428)

<a name="aws-p16"></a>

## P16 · 配置控制说明实际受检对象、差异与去向

[L177 traceability matrix](PDLC-AWS-Define#aws-l177)、[L268 updated traceability matrix](PDLC-AWS-Design#aws-l268)、[L329 feature flag plan](PDLC-AWS-Plan#aws-l329)、[L330 provisioned environments](PDLC-AWS-Plan#aws-l330)、[L331 working CI/CD pipeline](PDLC-AWS-Plan#aws-l331)、[L351 changelog review process](PDLC-AWS-Plan#aws-l351)、[L394 scope-change decisions](PDLC-AWS-Build#aws-l394)、[L406 merged code in main branch](PDLC-AWS-Build#aws-l406)、[L411 integration test results](PDLC-AWS-Build#aws-l411)、[L413 change impact report](PDLC-AWS-Build#aws-l413)、[L423 change control package](PDLC-AWS-Build#aws-l423)、[L428 reviewed change log](PDLC-AWS-Build#aws-l428)、[L487 regression test results](PDLC-AWS-Verify#aws-l487)、[L488 validated staging environment](PDLC-AWS-Verify#aws-l488)、[L489 stable build/deploy pipeline](PDLC-AWS-Verify#aws-l489)、[L551 released product in production](PDLC-AWS-Launch#aws-l551)、[L616 patched dependencies](PDLC-AWS-Operate#aws-l616)、[L704 patched application release](PDLC-AWS-Iterate#aws-l704)

<a name="aws-p17"></a>

## P17 · 风险验证与回归说明覆盖、反例及遗留风险

[L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175)、[L184 NFR document](PDLC-AWS-Define#aws-l184)、[L188 control-to-test coverage map](PDLC-AWS-Define#aws-l188)、[L192 test-to-requirement coverage map](PDLC-AWS-Define#aws-l192)、[L272 design-aligned test designs](PDLC-AWS-Design#aws-l272)、[L339 test plan](PDLC-AWS-Plan#aws-l339)、[L340 security test plan](PDLC-AWS-Plan#aws-l340)、[L410 automated test suite](PDLC-AWS-Build#aws-l410)、[L411 integration test results](PDLC-AWS-Build#aws-l411)、[L477 visual QA report](PDLC-AWS-Verify#aws-l477)、[L479 resilience test results](PDLC-AWS-Verify#aws-l479)、[L485 performance test report](PDLC-AWS-Verify#aws-l485)、[L486 accessibility audit report](PDLC-AWS-Verify#aws-l486)、[L487 regression test results](PDLC-AWS-Verify#aws-l487)、[L493 triaged UAT defects](PDLC-AWS-Verify#aws-l493)、[L498 verify execution plan](PDLC-AWS-Verify#aws-l498)、[L500 defect status &amp; triage cadence](PDLC-AWS-Verify#aws-l500)、[L552 production validation](PDLC-AWS-Launch#aws-l552)、[L701 prioritized bug list](PDLC-AWS-Iterate#aws-l701)、[L705 bug reports](PDLC-AWS-Iterate#aws-l705)

<a name="aws-p18"></a>

## P18 · 用户评价与成果接收限定谁接受了什么

[L175 testable acceptance criteria](PDLC-AWS-Define#aws-l175)、[L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199)、[L265 approved design package](PDLC-AWS-Design#aws-l265)、[L398 accepted increments](PDLC-AWS-Build#aws-l398)、[L484 UAT/beta sign-off](PDLC-AWS-Verify#aws-l484)、[L491 UAT coordination &amp; results](PDLC-AWS-Verify#aws-l491)、[L492 recruited UAT cohort](PDLC-AWS-Verify#aws-l492)、[L493 triaged UAT defects](PDLC-AWS-Verify#aws-l493)

<a name="aws-p19"></a>

## P19 · 发布准备与受控开放区别允许范围、实况和恢复条件

[L329 feature flag plan](PDLC-AWS-Plan#aws-l329)、[L344 deployment runbook](PDLC-AWS-Plan#aws-l344)、[L472 launch-readiness assessment](PDLC-AWS-Verify#aws-l472)、[L473 approved launch cohort](PDLC-AWS-Verify#aws-l473)、[L474 committed launch date](PDLC-AWS-Verify#aws-l474)、[L475 approved known-issues &amp; risk acceptance](PDLC-AWS-Verify#aws-l475)、[L480 migration runbook validation](PDLC-AWS-Verify#aws-l480)、[L481 PRR sign-off](PDLC-AWS-Verify#aws-l481)、[L482 readiness assessment](PDLC-AWS-Verify#aws-l482)、[L488 validated staging environment](PDLC-AWS-Verify#aws-l488)、[L489 stable build/deploy pipeline](PDLC-AWS-Verify#aws-l489)、[L499 launch-readiness status pack](PDLC-AWS-Verify#aws-l499)、[L538 live launch-day status](PDLC-AWS-Launch#aws-l538)、[L539 continue/rollback decision](PDLC-AWS-Launch#aws-l539)、[L542 rollback safety sign-off](PDLC-AWS-Launch#aws-l542)、[L543 architectural launch signals](PDLC-AWS-Launch#aws-l543)、[L544 launch run-of-show](PDLC-AWS-Launch#aws-l544)、[L546 go/no-go decision package](PDLC-AWS-Launch#aws-l546)、[L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)、[L551 released product in production](PDLC-AWS-Launch#aws-l551)、[L552 production validation](PDLC-AWS-Launch#aws-l552)、[L553 stabilized launch window](PDLC-AWS-Launch#aws-l553)、[L639 steady-state operating handoff](PDLC-AWS-Operate#aws-l639)、[L703 deprecation plan](PDLC-AWS-Iterate#aws-l703)、[L704 patched application release](PDLC-AWS-Iterate#aws-l704)

<a name="aws-p20"></a>

## P20 · 运行观测辨认服务状态和测量盲区

[L184 NFR document](PDLC-AWS-Define#aws-l184)、[L328 telemetry plan](PDLC-AWS-Plan#aws-l328)、[L332 service-level objectives](PDLC-AWS-Plan#aws-l332)、[L408 instrumented code](PDLC-AWS-Build#aws-l408)、[L479 resilience test results](PDLC-AWS-Verify#aws-l479)、[L481 PRR sign-off](PDLC-AWS-Verify#aws-l481)、[L485 performance test report](PDLC-AWS-Verify#aws-l485)、[L495 verified KPI telemetry](PDLC-AWS-Verify#aws-l495)、[L543 architectural launch signals](PDLC-AWS-Launch#aws-l543)、[L549 pre-launch metrics baseline](PDLC-AWS-Launch#aws-l549)、[L552 production validation](PDLC-AWS-Launch#aws-l552)、[L553 stabilized launch window](PDLC-AWS-Launch#aws-l553)、[L562 live launch KPI dashboard](PDLC-AWS-Launch#aws-l562)、[L563 connected KPI data pipeline](PDLC-AWS-Launch#aws-l563)、[L604 operational performance review](PDLC-AWS-Operate#aws-l604)、[L608 monitoring dashboards &amp; alerts](PDLC-AWS-Operate#aws-l608)、[L612 DR test results](PDLC-AWS-Operate#aws-l612)、[L613 cost &amp; capacity report](PDLC-AWS-Operate#aws-l613)、[L637 scale-readiness report](PDLC-AWS-Operate#aws-l637)、[L639 steady-state operating handoff](PDLC-AWS-Operate#aws-l639)

<a name="aws-p21"></a>

## P21 · 异常处置核实影响及复发条件

[L343 IR plan &amp; runbook](PDLC-AWS-Plan#aws-l343)、[L539 continue/rollback decision](PDLC-AWS-Launch#aws-l539)、[L553 stabilized launch window](PDLC-AWS-Launch#aws-l553)、[L605 approved incident comms](PDLC-AWS-Operate#aws-l605)、[L609 incident investigation report](PDLC-AWS-Operate#aws-l609)、[L610 root cause analysis report](PDLC-AWS-Operate#aws-l610)、[L611 incident postmortem](PDLC-AWS-Operate#aws-l611)、[L612 DR test results](PDLC-AWS-Operate#aws-l612)、[L614 prioritized prod issue log](PDLC-AWS-Operate#aws-l614)、[L618 security incident postmortems](PDLC-AWS-Operate#aws-l618)、[L629 escalated issue ticket](PDLC-AWS-Operate#aws-l629)、[L701 prioritized bug list](PDLC-AWS-Iterate#aws-l701)、[L705 bug reports](PDLC-AWS-Iterate#aws-l705)

<a name="aws-p22"></a>

## P22 · 用户支持查明个案是否解决

[L193 support process model](PDLC-AWS-Define#aws-l193)、[L559 trained sales &amp; support teams](PDLC-AWS-Launch#aws-l559)、[L565 live support processes](PDLC-AWS-Launch#aws-l565)、[L626 triaged ticket queue](PDLC-AWS-Operate#aws-l626)、[L627 customer resolution](PDLC-AWS-Operate#aws-l627)、[L628 known-issues list](PDLC-AWS-Operate#aws-l628)、[L629 escalated issue ticket](PDLC-AWS-Operate#aws-l629)、[L630 customer-facing knowledge base](PDLC-AWS-Operate#aws-l630)、[L634 support/VoC trend analysis](PDLC-AWS-Operate#aws-l634)、[L635 tagged support-ticket dataset](PDLC-AWS-Operate#aws-l635)、[L706 user feedback log](PDLC-AWS-Iterate#aws-l706)

<a name="aws-p23"></a>

## P23 · 技术写作界定说明可依赖的版本

[L409 generated API docs](PDLC-AWS-Build#aws-l409)、[L490 verified docs](PDLC-AWS-Verify#aws-l490)、[L550 release notes](PDLC-AWS-Launch#aws-l550)、[L554 feature documentation](PDLC-AWS-Launch#aws-l554)、[L555 user guides](PDLC-AWS-Launch#aws-l555)、[L561 demo assets](PDLC-AWS-Launch#aws-l561)、[L630 customer-facing knowledge base](PDLC-AWS-Operate#aws-l630)

<a name="aws-p24"></a>

## P24 · 发布沟通与采用支持发现使用障碍

[L194 affected-audiences list](PDLC-AWS-Define#aws-l194)、[L198 draft GTM plan](PDLC-AWS-Define#aws-l198)、[L476 warmed market &amp; analyst briefings](PDLC-AWS-Verify#aws-l476)、[L536 board/investor launch narrative](PDLC-AWS-Launch#aws-l536)、[L537 internal launch announcement](PDLC-AWS-Launch#aws-l537)、[L540 analyst/press coverage](PDLC-AWS-Launch#aws-l540)、[L545 executed launch comms](PDLC-AWS-Launch#aws-l545)、[L556 marketing collateral](PDLC-AWS-Launch#aws-l556)、[L557 launch announcement](PDLC-AWS-Launch#aws-l557)、[L559 trained sales &amp; support teams](PDLC-AWS-Launch#aws-l559)、[L560 launch announcement emails/notices](PDLC-AWS-Launch#aws-l560)、[L561 demo assets](PDLC-AWS-Launch#aws-l561)、[L564 rolled-out process changes](PDLC-AWS-Launch#aws-l564)、[L565 live support processes](PDLC-AWS-Launch#aws-l565)、[L621 activated customers](PDLC-AWS-Operate#aws-l621)、[L622 health scores &amp; at-risk list](PDLC-AWS-Operate#aws-l622)、[L696 adoption metrics](PDLC-AWS-Iterate#aws-l696)、[L707 NPS &amp; health scores](PDLC-AWS-Iterate#aws-l707)

<a name="aws-p25"></a>

## P25 · 定价、销售与客户关系核对商业约定和持续履行条件

[L131 pricing benchmark report](PDLC-AWS-Discover#aws-l131)、[L169 commercial model decision](PDLC-AWS-Define#aws-l169)、[L558 pricing &amp; packaging plan](PDLC-AWS-Launch#aws-l558)、[L566 live sales processes](PDLC-AWS-Launch#aws-l566)、[L606 revenue report](PDLC-AWS-Operate#aws-l606)、[L623 renewal &amp; expansion pipeline](PDLC-AWS-Operate#aws-l623)、[L624 renewal &amp; expansion bookings](PDLC-AWS-Operate#aws-l624)、[L625 win-loss insights](PDLC-AWS-Operate#aws-l625)

<a name="aws-p26"></a>

## P26 · 决策治理确定保留权与有效范围

[L135 initial project brief](PDLC-AWS-Discover#aws-l135)、[L136 aligned leadership team](PDLC-AWS-Discover#aws-l136)、[L138 approved budget &amp; investment commitment](PDLC-AWS-Discover#aws-l138)、[L139 Discover exit decision](PDLC-AWS-Discover#aws-l139)、[L167 approved business case](PDLC-AWS-Define#aws-l167)、[L168 signed product charter](PDLC-AWS-Define#aws-l168)、[L174 approved requirements](PDLC-AWS-Define#aws-l174)、[L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199)、[L200 Define exit decision](PDLC-AWS-Define#aws-l200)、[L244 architecture executive approval](PDLC-AWS-Design#aws-l244)、[L245 confirmed scope/budget or change request](PDLC-AWS-Design#aws-l245)、[L246 ratified risk decisions](PDLC-AWS-Design#aws-l246)、[L248 steering checkpoint](PDLC-AWS-Design#aws-l248)、[L251 decision log](PDLC-AWS-Design#aws-l251)、[L276 decision log from design reviews](PDLC-AWS-Design#aws-l276)、[L318 approved resource commitment](PDLC-AWS-Plan#aws-l318)、[L320 portfolio priority decision](PDLC-AWS-Plan#aws-l320)、[L321 baselined schedule &amp; budget commitment](PDLC-AWS-Plan#aws-l321)、[L323 escalation policy](PDLC-AWS-Plan#aws-l323)、[L346 approved benefits plan](PDLC-AWS-Plan#aws-l346)、[L394 scope-change decisions](PDLC-AWS-Build#aws-l394)、[L395 business-case reconfirmation or reset](PDLC-AWS-Build#aws-l395)、[L398 accepted increments](PDLC-AWS-Build#aws-l398)、[L475 approved known-issues &amp; risk acceptance](PDLC-AWS-Verify#aws-l475)、[L483 compliance go/no-go](PDLC-AWS-Verify#aws-l483)、[L484 UAT/beta sign-off](PDLC-AWS-Verify#aws-l484)、[L539 continue/rollback decision](PDLC-AWS-Launch#aws-l539)、[L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)、[L548 legal approval](PDLC-AWS-Launch#aws-l548)、[L632 business review decisions](PDLC-AWS-Operate#aws-l632)、[L684 portfolio investment decision](PDLC-AWS-Iterate#aws-l684)、[L711 reforecast decision](PDLC-AWS-Iterate#aws-l711)

<a name="aws-p27"></a>

## P27 · 岗位接续辨认能力缺口

[L319 skills requirement input](PDLC-AWS-Plan#aws-l319)、[L333 onboarded team](PDLC-AWS-Plan#aws-l333)、[L639 steady-state operating handoff](PDLC-AWS-Operate#aws-l639)、[L693 closed project &amp; archive](PDLC-AWS-Iterate#aws-l693)

<a name="aws-p28"></a>

## P28 · 依赖管理判明何时仍能补救

[L135 initial project brief](PDLC-AWS-Discover#aws-l135)、[L191 effort estimates](PDLC-AWS-Define#aws-l191)、[L197 draft project schedule](PDLC-AWS-Define#aws-l197)、[L248 steering checkpoint](PDLC-AWS-Design#aws-l248)、[L274 design-phase plan](PDLC-AWS-Design#aws-l274)、[L318 approved resource commitment](PDLC-AWS-Plan#aws-l318)、[L321 baselined schedule &amp; budget commitment](PDLC-AWS-Plan#aws-l321)、[L322 technical milestone plan](PDLC-AWS-Plan#aws-l322)、[L323 escalation policy](PDLC-AWS-Plan#aws-l323)、[L334 iteration plan](PDLC-AWS-Plan#aws-l334)、[L335 assigned workitems &amp; daily status](PDLC-AWS-Plan#aws-l335)、[L336 feature/epic status report](PDLC-AWS-Plan#aws-l336)、[L337 resource schedule](PDLC-AWS-Plan#aws-l337)、[L338 risk register](PDLC-AWS-Plan#aws-l338)、[L349 RAID log](PDLC-AWS-Plan#aws-l349)、[L350 governance calendar](PDLC-AWS-Plan#aws-l350)、[L393 unblocked dependencies](PDLC-AWS-Build#aws-l393)、[L424 updated RAID log](PDLC-AWS-Build#aws-l424)、[L474 committed launch date](PDLC-AWS-Verify#aws-l474)、[L498 verify execution plan](PDLC-AWS-Verify#aws-l498)、[L499 launch-readiness status pack](PDLC-AWS-Verify#aws-l499)、[L538 live launch-day status](PDLC-AWS-Launch#aws-l538)、[L544 launch run-of-show](PDLC-AWS-Launch#aws-l544)、[L614 prioritized prod issue log](PDLC-AWS-Operate#aws-l614)、[L640 operating review meetings](PDLC-AWS-Operate#aws-l640)

<a name="aws-p29"></a>

## P29 · 转达与更正核实谁仍在使用失真结论

[L196 stakeholder workshop outcomes](PDLC-AWS-Define#aws-l196)、[L199 cross-role requirements sign-off](PDLC-AWS-Define#aws-l199)、[L324 internal kickoff announcement](PDLC-AWS-Plan#aws-l324)、[L347 stakeholder comms plan](PDLC-AWS-Plan#aws-l347)、[L348 executed comms per cadence](PDLC-AWS-Plan#aws-l348)、[L392 executive status update](PDLC-AWS-Build#aws-l392)、[L397 governance briefing](PDLC-AWS-Build#aws-l397)、[L422 weekly/biweekly status report](PDLC-AWS-Build#aws-l422)、[L425 cross-team sync notes](PDLC-AWS-Build#aws-l425)、[L472 launch-readiness assessment](PDLC-AWS-Verify#aws-l472)、[L499 launch-readiness status pack](PDLC-AWS-Verify#aws-l499)、[L536 board/investor launch narrative](PDLC-AWS-Launch#aws-l536)、[L537 internal launch announcement](PDLC-AWS-Launch#aws-l537)、[L545 executed launch comms](PDLC-AWS-Launch#aws-l545)、[L547 go/no-go decision](PDLC-AWS-Launch#aws-l547)、[L560 launch announcement emails/notices](PDLC-AWS-Launch#aws-l560)、[L605 approved incident comms](PDLC-AWS-Operate#aws-l605)

<a name="aws-p30"></a>

## P30 · 实践改进与收尾保留修订理由与未了责任

[L399 process improvement actions](PDLC-AWS-Build#aws-l399)、[L541 recognized team &amp; captured wins](PDLC-AWS-Launch#aws-l541)、[L611 incident postmortem](PDLC-AWS-Operate#aws-l611)、[L639 steady-state operating handoff](PDLC-AWS-Operate#aws-l639)、[L692 lessons-learned repository](PDLC-AWS-Iterate#aws-l692)、[L693 closed project &amp; archive](PDLC-AWS-Iterate#aws-l693)、[L708 retrospective report](PDLC-AWS-Iterate#aws-l708)
