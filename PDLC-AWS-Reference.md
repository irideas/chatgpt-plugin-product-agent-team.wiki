# AWS AI-PDLC · 从专业问题读到原始成果

[第一册](PDLC-Book) · [55797ac5 固定原版](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/tree/55797ac5ec31797af12d50e199377c4d7e00d060) · [MIT-0](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/LICENSE) · [原始活动总表](https://github.com/aws-samples/sample-claude-code-agents-for-product-teams/blob/55797ac5ec31797af12d50e199377c4d7e00d060/AI-PDLC-linear-flow.md)

这里解读 aws-samples 的 sample-claude-code-agents-for-product-teams。它提供一套可以检验的专业分工样例。一个活动能产生可查看的 Artifact，也可以要求 Outcome 已经成立。例如获准的要求要查有效决定，签署过的章程虽归 Artifact 也可能承载决定。分类回答去哪里查，事实效力取决于具体内容和权源。

### 从一个问题进入

**哪项产出还不够？** 每阶段先看专业判断和反证，再看原项卡。L 数字指固定总表行号。每卡保留原活动、对象、专业主责、原文判据与精简适用条件。英文内容来自固定原件，按段节选并合并排版，中文解释和实践对应由本书提出。DoD 是该源对单件的完成条件，Exit signal 用于辨认结果，二者都不能给本地组织授予权限。

**为什么会有不同答案？** [L491 UAT coordination &amp; results](PDLC-AWS-Verify#aws-l491) 给出 UAT 材料，[L484 UAT/beta sign-off](PDLC-AWS-Verify#aws-l484) 关乎适格使用者的评议，[L481 PRR sign-off](PDLC-AWS-Verify#aws-l481) 回答运行准备，[L547 go/no-go decision](PDLC-AWS-Launch#aws-l547) 才触及放行取舍。若只有运行准备被推翻，不能借用户认可继续原放行，也不能把原来的用户意见改写为拒绝。对照 [阶段与真实转段](PDLC-03-Phases#pdlc-s043)。

**如何读边？** 输入和下游保留对象卡原文的方向。“同阶段支持”是源所列候选材料，可能接近该阶段整张清单。单件是否不可缺，要用完成条件、具体依赖和实际采用来证明。“被引”只说明谁指向这件。源卡只写文字时保留文字，不凭同名补边。对照 [引用与组合](PDLC-03-Phases#pdlc-s049)。

## 从阶段读

- [Discover](PDLC-AWS-Discover)　是否值得把机会界定成一次投入？ 18 Artifact · 3 Outcome。

- [Define](PDLC-AWS-Define)　谁应取得哪种可以复核的结果？ 28 Artifact · 6 Outcome。

- [Design](PDLC-AWS-Design)　哪一种组合能承担约定结果？ 24 Artifact · 11 Outcome。

- [Plan](PDLC-AWS-Plan)　哪些依赖已可兑现，哪些条件仍约束开工？ 28 Artifact · 6 Outcome。

- [Build](PDLC-AWS-Build)　改变已经形成什么可用增量？ 31 Artifact · 6 Outcome。

- [Verify](PDLC-AWS-Verify)　谁能依据什么对这一组对象给出结论？ 22 Artifact · 7 Outcome。

- [Launch](PDLC-AWS-Launch)　许可实际影响了哪些人和入口？ 22 Artifact · 9 Outcome。

- [Operate](PDLC-AWS-Operate)　哪些责任真的有人承担，证据从哪里来？ 34 Artifact · 3 Outcome。

- [Iterate](PDLC-AWS-Iterate)　现有证据要求改变哪一层决定？ 26 Artifact · 2 Outcome。

## 从同一成果查不同责任

- [Role × Phase](PDLC-AWS-Responsibilities) 按谁形成、共同承担和接手，回看 14 个角色和 126 个阶段位置。

- [Practice](PDLC-AWS-Practices) 按哪类专业判断会改变此结果，反查本书的 30 项候选实践。

- [Adoption](PDLC-AWS-Adoption) 比较自主、覆盖、准备和监督，保留失误与反对意见。

- [Formats 与宿主](PDLC-AWS-Distribution) 对照输入形式、输出组合、根手册和实际可取得的内容。

## 从第一册反查原项

以下只表示本书用哪项专业判断重组这些来源。它不能证明本书已讲遍每张卡的特定细节，也不表示所有项目都应照收。

- [§098](PDLC-03-Discovery-and-Definition#pdlc-s098)　发现交给定义的是能被推翻的问题判断。把反对的群体和不做的条件一起交出，不能凭愿景承诺范围。 [L119](PDLC-AWS-Discover#aws-l119)、[L120](PDLC-AWS-Discover#aws-l120)、[L121](PDLC-AWS-Discover#aws-l121)、[L123](PDLC-AWS-Discover#aws-l123)、[L125](PDLC-AWS-Discover#aws-l125)、[L126](PDLC-AWS-Discover#aws-l126)、[L129](PDLC-AWS-Discover#aws-l129)、[L130](PDLC-AWS-Discover#aws-l130)

- [§012](PDLC-01-Product#pdlc-s012)　比较投入时沿同一人群、时段与假设追到实际值。预算获准、收益预测和事后归因分别举证。 [L122](PDLC-AWS-Discover#aws-l122)、[L124](PDLC-AWS-Discover#aws-l124)、[L127](PDLC-AWS-Discover#aws-l127)、[L128](PDLC-AWS-Discover#aws-l128)、[L131](PDLC-AWS-Discover#aws-l131)、[L132](PDLC-AWS-Discover#aws-l132)、[L167](PDLC-AWS-Define#aws-l167)、[L169](PDLC-AWS-Define#aws-l169)、[L243](PDLC-AWS-Design#aws-l243)、[L271](PDLC-AWS-Design#aws-l271)、[L395](PDLC-AWS-Build#aws-l395)、[L426](PDLC-AWS-Build#aws-l426)、[L606](PDLC-AWS-Operate#aws-l606)、[L607](PDLC-AWS-Operate#aws-l607)、[L625](PDLC-AWS-Operate#aws-l625)、[L685](PDLC-AWS-Iterate#aws-l685)、[L710](PDLC-AWS-Iterate#aws-l710)、[L711](PDLC-AWS-Iterate#aws-l711)

- [§185](PDLC-06-Protection#pdlc-s185)　**资料使用。** 从资料流向确定义务、例外决定者及有效期。审查结论只随受审用途走，数据变更要查新增暴露。 **控制核验。** 将保护条件映射到实际覆盖的对象与配置。发现问题、处置、复验和剩余风险的接受分别有据。 [L133](PDLC-AWS-Discover#aws-l133)、[L134](PDLC-AWS-Discover#aws-l134)、[L176](PDLC-AWS-Define#aws-l176)、[L186](PDLC-AWS-Define#aws-l186)、[L187](PDLC-AWS-Define#aws-l187)、[L188](PDLC-AWS-Define#aws-l188)、[L189](PDLC-AWS-Define#aws-l189)、[L190](PDLC-AWS-Define#aws-l190)、[L255](PDLC-AWS-Design#aws-l255)、[L256](PDLC-AWS-Design#aws-l256)、[L257](PDLC-AWS-Design#aws-l257)、[L340](PDLC-AWS-Plan#aws-l340)、[L341](PDLC-AWS-Plan#aws-l341)、[L342](PDLC-AWS-Plan#aws-l342)、[L400](PDLC-AWS-Build#aws-l400)、[L401](PDLC-AWS-Build#aws-l401)、[L478](PDLC-AWS-Verify#aws-l478)、[L483](PDLC-AWS-Verify#aws-l483)、[L548](PDLC-AWS-Launch#aws-l548)、[L615](PDLC-AWS-Operate#aws-l615)、[L616](PDLC-AWS-Operate#aws-l616)、[L617](PDLC-AWS-Operate#aws-l617)、[L618](PDLC-AWS-Operate#aws-l618)、[L619](PDLC-AWS-Operate#aws-l619)、[L620](PDLC-AWS-Operate#aws-l620)、[L690](PDLC-AWS-Iterate#aws-l690)、[L691](PDLC-AWS-Iterate#aws-l691)

- [§053](PDLC-03-Phases#pdlc-s053)　资源承诺、环境可达、人员能独立承担和首次联合工作分别成立。查特定候选的开工条件。 [L135](PDLC-AWS-Discover#aws-l135)、[L137](PDLC-AWS-Discover#aws-l137)、[L168](PDLC-AWS-Define#aws-l168)、[L195](PDLC-AWS-Define#aws-l195)、[L196](PDLC-AWS-Define#aws-l196)、[L197](PDLC-AWS-Define#aws-l197)、[L248](PDLC-AWS-Design#aws-l248)、[L274](PDLC-AWS-Design#aws-l274)、[L318](PDLC-AWS-Plan#aws-l318)、[L319](PDLC-AWS-Plan#aws-l319)、[L321](PDLC-AWS-Plan#aws-l321)、[L324](PDLC-AWS-Plan#aws-l324)、[L330](PDLC-AWS-Plan#aws-l330)、[L331](PDLC-AWS-Plan#aws-l331)、[L333](PDLC-AWS-Plan#aws-l333)、[L337](PDLC-AWS-Plan#aws-l337)

- [§139](PDLC-05-Decisions#pdlc-s139)　追到决定人、对象、所附条件与生效范围。共同参与和报告主责不能自动授予每位参加者批准权。 [L136](PDLC-AWS-Discover#aws-l136)、[L138](PDLC-AWS-Discover#aws-l138)、[L139](PDLC-AWS-Discover#aws-l139)、[L174](PDLC-AWS-Define#aws-l174)、[L199](PDLC-AWS-Define#aws-l199)、[L200](PDLC-AWS-Define#aws-l200)、[L244](PDLC-AWS-Design#aws-l244)、[L245](PDLC-AWS-Design#aws-l245)、[L246](PDLC-AWS-Design#aws-l246)、[L265](PDLC-AWS-Design#aws-l265)、[L394](PDLC-AWS-Build#aws-l394)、[L473](PDLC-AWS-Verify#aws-l473)、[L474](PDLC-AWS-Verify#aws-l474)、[L475](PDLC-AWS-Verify#aws-l475)、[L484](PDLC-AWS-Verify#aws-l484)、[L547](PDLC-AWS-Launch#aws-l547)

- [§051](PDLC-03-Phases#pdlc-s051)　排序要能说明哪个改变受保护、哪个推迟。进入待办或路线图不改变当前用户的有效义务。 [L170](PDLC-AWS-Define#aws-l170)、[L172](PDLC-AWS-Define#aws-l172)、[L320](PDLC-AWS-Plan#aws-l320)、[L325](PDLC-AWS-Plan#aws-l325)、[L326](PDLC-AWS-Plan#aws-l326)、[L327](PDLC-AWS-Plan#aws-l327)、[L334](PDLC-AWS-Plan#aws-l334)、[L687](PDLC-AWS-Iterate#aws-l687)、[L688](PDLC-AWS-Iterate#aws-l688)、[L689](PDLC-AWS-Iterate#aws-l689)、[L701](PDLC-AWS-Iterate#aws-l701)、[L702](PDLC-AWS-Iterate#aws-l702)

- [§238](PDLC-07-Operations#pdlc-s238)　先认清观察单位、分母、缺失与反事实。采集通路可用不说明用户受益，结果变化也可能来自覆盖改变。 [L171](PDLC-AWS-Define#aws-l171)、[L328](PDLC-AWS-Plan#aws-l328)、[L345](PDLC-AWS-Plan#aws-l345)、[L346](PDLC-AWS-Plan#aws-l346)、[L408](PDLC-AWS-Build#aws-l408)、[L494](PDLC-AWS-Verify#aws-l494)、[L495](PDLC-AWS-Verify#aws-l495)、[L549](PDLC-AWS-Launch#aws-l549)、[L562](PDLC-AWS-Launch#aws-l562)、[L563](PDLC-AWS-Launch#aws-l563)、[L631](PDLC-AWS-Operate#aws-l631)、[L633](PDLC-AWS-Operate#aws-l633)、[L686](PDLC-AWS-Iterate#aws-l686)、[L694](PDLC-AWS-Iterate#aws-l694)、[L695](PDLC-AWS-Iterate#aws-l695)、[L696](PDLC-AWS-Iterate#aws-l696)、[L709](PDLC-AWS-Iterate#aws-l709)

- [§149](PDLC-06-Requirements#pdlc-s149)　核要求如何分配给业务方、系统与软件。可追到条文仍须查其有效版本、外部保证与相容性。 [L173](PDLC-AWS-Define#aws-l173)、[L175](PDLC-AWS-Define#aws-l175)、[L177](PDLC-AWS-Define#aws-l177)、[L179](PDLC-AWS-Define#aws-l179)、[L180](PDLC-AWS-Define#aws-l180)、[L181](PDLC-AWS-Define#aws-l181)、[L182](PDLC-AWS-Define#aws-l182)、[L184](PDLC-AWS-Define#aws-l184)、[L192](PDLC-AWS-Define#aws-l192)、[L193](PDLC-AWS-Define#aws-l193)、[L267](PDLC-AWS-Design#aws-l267)、[L268](PDLC-AWS-Design#aws-l268)、[L270](PDLC-AWS-Design#aws-l270)、[L412](PDLC-AWS-Build#aws-l412)、[L413](PDLC-AWS-Build#aws-l413)、[L414](PDLC-AWS-Build#aws-l414)、[L415](PDLC-AWS-Build#aws-l415)

- [§158](PDLC-06-Architecture-and-Data#pdlc-s158)　设计假设要回到运行组合。接口相同仍可能语义变更，局部可行性不能推出受支持路径成立。 [L178](PDLC-AWS-Define#aws-l178)、[L183](PDLC-AWS-Define#aws-l183)、[L185](PDLC-AWS-Define#aws-l185)、[L249](PDLC-AWS-Design#aws-l249)、[L250](PDLC-AWS-Design#aws-l250)、[L252](PDLC-AWS-Design#aws-l252)、[L253](PDLC-AWS-Design#aws-l253)、[L254](PDLC-AWS-Design#aws-l254)、[L416](PDLC-AWS-Build#aws-l416)、[L418](PDLC-AWS-Build#aws-l418)、[L419](PDLC-AWS-Build#aws-l419)、[L420](PDLC-AWS-Build#aws-l420)、[L496](PDLC-AWS-Verify#aws-l496)、[L497](PDLC-AWS-Verify#aws-l497)、[L543](PDLC-AWS-Launch#aws-l543)、[L636](PDLC-AWS-Operate#aws-l636)、[L637](PDLC-AWS-Operate#aws-l637)、[L638](PDLC-AWS-Operate#aws-l638)

- [§055](PDLC-03-Phases#pdlc-s055)　核对基线、变化、剩余补救时间和实际承接。通报送达不表示阻碍已经解除。 [L191](PDLC-AWS-Define#aws-l191)、[L322](PDLC-AWS-Plan#aws-l322)、[L323](PDLC-AWS-Plan#aws-l323)、[L335](PDLC-AWS-Plan#aws-l335)、[L336](PDLC-AWS-Plan#aws-l336)、[L338](PDLC-AWS-Plan#aws-l338)、[L347](PDLC-AWS-Plan#aws-l347)、[L348](PDLC-AWS-Plan#aws-l348)、[L349](PDLC-AWS-Plan#aws-l349)、[L350](PDLC-AWS-Plan#aws-l350)、[L392](PDLC-AWS-Build#aws-l392)、[L397](PDLC-AWS-Build#aws-l397)、[L422](PDLC-AWS-Build#aws-l422)、[L424](PDLC-AWS-Build#aws-l424)、[L425](PDLC-AWS-Build#aws-l425)、[L498](PDLC-AWS-Verify#aws-l498)、[L499](PDLC-AWS-Verify#aws-l499)、[L500](PDLC-AWS-Verify#aws-l500)、[L538](PDLC-AWS-Launch#aws-l538)、[L544](PDLC-AWS-Launch#aws-l544)、[L545](PDLC-AWS-Launch#aws-l545)、[L640](PDLC-AWS-Operate#aws-l640)

- [§088](PDLC-03-Discovery-and-Definition#pdlc-s088)　接触、可达、采用和续用分开观察。对外承诺还要核具体合同权和交付责任。 [L194](PDLC-AWS-Define#aws-l194)、[L198](PDLC-AWS-Define#aws-l198)、[L396](PDLC-AWS-Build#aws-l396)、[L476](PDLC-AWS-Verify#aws-l476)、[L536](PDLC-AWS-Launch#aws-l536)、[L537](PDLC-AWS-Launch#aws-l537)、[L540](PDLC-AWS-Launch#aws-l540)、[L541](PDLC-AWS-Launch#aws-l541)、[L556](PDLC-AWS-Launch#aws-l556)、[L557](PDLC-AWS-Launch#aws-l557)、[L558](PDLC-AWS-Launch#aws-l558)、[L559](PDLC-AWS-Launch#aws-l559)、[L560](PDLC-AWS-Launch#aws-l560)、[L561](PDLC-AWS-Launch#aws-l561)、[L564](PDLC-AWS-Launch#aws-l564)、[L566](PDLC-AWS-Launch#aws-l566)、[L621](PDLC-AWS-Operate#aws-l621)、[L622](PDLC-AWS-Operate#aws-l622)、[L623](PDLC-AWS-Operate#aws-l623)、[L624](PDLC-AWS-Operate#aws-l624)、[L707](PDLC-AWS-Iterate#aws-l707)

- [§230](PDLC-07-Operations#pdlc-s230)　比较自建与依赖供方时核对保证、替换成本和未尽义务。选中供方不等于供方已履行。 [L242](PDLC-AWS-Design#aws-l242)、[L247](PDLC-AWS-Design#aws-l247)、[L269](PDLC-AWS-Design#aws-l269)、[L273](PDLC-AWS-Design#aws-l273)、[L275](PDLC-AWS-Design#aws-l275)、[L427](PDLC-AWS-Build#aws-l427)

- [§135](PDLC-05-Decisions#pdlc-s135)　把决定理由、适用条款与实际落实分开。局部替代不抹除其余依据，也不重写历史。 [L251](PDLC-AWS-Design#aws-l251)、[L276](PDLC-AWS-Design#aws-l276)、[L351](PDLC-AWS-Plan#aws-l351)、[L421](PDLC-AWS-Build#aws-l421)、[L423](PDLC-AWS-Build#aws-l423)、[L428](PDLC-AWS-Build#aws-l428)

- [§198](PDLC-06-Web#pdlc-s198)　从真实任务看路径能否走完。原型或外观评议只支持所观察的状况，须再核受支持入口的实际反馈。 [L258](PDLC-AWS-Design#aws-l258)、[L259](PDLC-AWS-Design#aws-l259)、[L260](PDLC-AWS-Design#aws-l260)、[L261](PDLC-AWS-Design#aws-l261)、[L262](PDLC-AWS-Design#aws-l262)、[L263](PDLC-AWS-Design#aws-l263)、[L477](PDLC-AWS-Verify#aws-l477)

- [§195](PDLC-06-Protection#pdlc-s195)　按承诺人群与完整任务查可访问性。早期设计意见、自动检查和真实辅助技术下的可用性不互代。 [L264](PDLC-AWS-Design#aws-l264)、[L486](PDLC-AWS-Verify#aws-l486)

- [§160](PDLC-06-Architecture-and-Data#pdlc-s160)　追到具体组合、用户可取得的增量及旧能力。合并代码或解除单项障碍不能代替组合核验。 [L266](PDLC-AWS-Design#aws-l266)、[L393](PDLC-AWS-Build#aws-l393)、[L398](PDLC-AWS-Build#aws-l398)、[L402](PDLC-AWS-Build#aws-l402)、[L403](PDLC-AWS-Build#aws-l403)、[L404](PDLC-AWS-Build#aws-l404)、[L405](PDLC-AWS-Build#aws-l405)、[L406](PDLC-AWS-Build#aws-l406)、[L407](PDLC-AWS-Build#aws-l407)、[L417](PDLC-AWS-Build#aws-l417)

- [§172](PDLC-06-Quality-and-Reliability#pdlc-s172)　按适用判据核对候选、条件和反例。招募完成、脚本具备或测试报告获接收都不能单独证明产品通过。 [L272](PDLC-AWS-Design#aws-l272)、[L339](PDLC-AWS-Plan#aws-l339)、[L410](PDLC-AWS-Build#aws-l410)、[L411](PDLC-AWS-Build#aws-l411)、[L485](PDLC-AWS-Verify#aws-l485)、[L487](PDLC-AWS-Verify#aws-l487)、[L491](PDLC-AWS-Verify#aws-l491)、[L492](PDLC-AWS-Verify#aws-l492)、[L493](PDLC-AWS-Verify#aws-l493)、[L705](PDLC-AWS-Iterate#aws-l705)

- [§142](PDLC-05-Decisions#pdlc-s142)　确认准备、许可、实际部署与运行接手分别由谁证明。即使同一批放行，也要分入口核对真实生效。 [L329](PDLC-AWS-Plan#aws-l329)、[L344](PDLC-AWS-Plan#aws-l344)、[L472](PDLC-AWS-Verify#aws-l472)、[L481](PDLC-AWS-Verify#aws-l481)、[L482](PDLC-AWS-Verify#aws-l482)、[L488](PDLC-AWS-Verify#aws-l488)、[L489](PDLC-AWS-Verify#aws-l489)、[L546](PDLC-AWS-Launch#aws-l546)、[L551](PDLC-AWS-Launch#aws-l551)、[L552](PDLC-AWS-Launch#aws-l552)、[L553](PDLC-AWS-Launch#aws-l553)

- [§182](PDLC-06-Quality-and-Reliability#pdlc-s182)　从最迟可恢复点倒查能否及时接管。计划、演练与现场恢复针对不同证据，撤回实现不消除既有影响。 [L332](PDLC-AWS-Plan#aws-l332)、[L343](PDLC-AWS-Plan#aws-l343)、[L479](PDLC-AWS-Verify#aws-l479)、[L539](PDLC-AWS-Launch#aws-l539)、[L542](PDLC-AWS-Launch#aws-l542)、[L604](PDLC-AWS-Operate#aws-l604)、[L608](PDLC-AWS-Operate#aws-l608)、[L609](PDLC-AWS-Operate#aws-l609)、[L610](PDLC-AWS-Operate#aws-l610)、[L611](PDLC-AWS-Operate#aws-l611)、[L612](PDLC-AWS-Operate#aws-l612)、[L613](PDLC-AWS-Operate#aws-l613)、[L614](PDLC-AWS-Operate#aws-l614)

- [§125](PDLC-04-Practices#pdlc-s125)　区分问题纠正、经验归档、另一采用者实际取用和复验。归档不解除遗留责任。 [L399](PDLC-AWS-Build#aws-l399)、[L692](PDLC-AWS-Iterate#aws-l692)、[L693](PDLC-AWS-Iterate#aws-l693)、[L708](PDLC-AWS-Iterate#aws-l708)

- [§068](PDLC-03-Roles#pdlc-s068)　指明适用版本与真正受影响者。说明可读、获得答复、拿到结果及本人反馈须分别举证。 [L409](PDLC-AWS-Build#aws-l409)、[L490](PDLC-AWS-Verify#aws-l490)、[L550](PDLC-AWS-Launch#aws-l550)、[L554](PDLC-AWS-Launch#aws-l554)、[L555](PDLC-AWS-Launch#aws-l555)、[L565](PDLC-AWS-Launch#aws-l565)、[L626](PDLC-AWS-Operate#aws-l626)、[L627](PDLC-AWS-Operate#aws-l627)、[L628](PDLC-AWS-Operate#aws-l628)、[L629](PDLC-AWS-Operate#aws-l629)、[L630](PDLC-AWS-Operate#aws-l630)、[L634](PDLC-AWS-Operate#aws-l634)、[L635](PDLC-AWS-Operate#aws-l635)、[L698](PDLC-AWS-Iterate#aws-l698)、[L699](PDLC-AWS-Iterate#aws-l699)、[L706](PDLC-AWS-Iterate#aws-l706)

- [§165](PDLC-06-Architecture-and-Data#pdlc-s165)　追查存量权利与过渡期。局部切换成功并不终止旧路径支持。 [L480](PDLC-AWS-Verify#aws-l480)、[L703](PDLC-AWS-Iterate#aws-l703)、[L704](PDLC-AWS-Iterate#aws-l704)

- [§229a](PDLC-07-Operations#pdlc-s229a)　接收者须拿到对象、权限和工作条件。由接手后的正确行动核接续，不能只数回执。 [L605](PDLC-AWS-Operate#aws-l605)、[L639](PDLC-AWS-Operate#aws-l639)

- [§235](PDLC-07-Operations#pdlc-s235)　反馈可能改变方案、原假设或继续投入的决定。哪一层要重开，取决于反证针对哪一项。 [L632](PDLC-AWS-Operate#aws-l632)、[L684](PDLC-AWS-Iterate#aws-l684)、[L697](PDLC-AWS-Iterate#aws-l697)、[L700](PDLC-AWS-Iterate#aws-l700)
