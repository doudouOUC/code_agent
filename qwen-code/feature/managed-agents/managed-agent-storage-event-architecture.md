# Managed Agent 存储、事件与会话恢复设计

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

main已有V29 Rules列，当前完整schema为30个迁移、74表（无V24）；V30/V31是当前main后续基线，不归到本日新增PR。输入永久丢失只在原Store错误证据上结束Turn，不补造正文；导入private callback用原claim generation/live范围，bound policy只认import Bearer。

对照main `7efe2f06b0be`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23436](https://github.com/QwenLM/qwen-code/pull/23436)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23436|PR #23436]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。
- [#23526](https://github.com/QwenLM/qwen-code/pull/23526)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23526|PR #23526]]。
- [#23577](https://github.com/QwenLM/qwen-code/pull/23577)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23577|PR #23577]]。
- [#23731](https://github.com/QwenLM/qwen-code/pull/23731)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23731|PR #23731]]。
- [#23733](https://github.com/QwenLM/qwen-code/pull/23733)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23733|PR #23733]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

主干active schema现有27个迁移文件：V1至V23、V25至V28（无V24），72表。V22收窄已合，V25禁用Skills及V26模型声明/grant只增列；导入SQL原语不等于开放候选编排/HTTP/UI已交付。Rules候选V28与主干automation V28不同，不能混用。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。
- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23385](https://github.com/QwenLM/qwen-code/pull/23385)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23385|PR #23385]]。
- [#23401](https://github.com/QwenLM/qwen-code/pull/23401)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23401|PR #23401]]。
- [#23420](https://github.com/QwenLM/qwen-code/pull/23420)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23420|PR #23420]]。
- [#23433](https://github.com/QwenLM/qwen-code/pull/23433)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23433|PR #23433]]。
- [#23436](https://github.com/QwenLM/qwen-code/pull/23436)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23436|PR #23436]]。
- [#23474](https://github.com/QwenLM/qwen-code/pull/23474)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23474|PR #23474]]。
- [#23476](https://github.com/QwenLM/qwen-code/pull/23476)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23476|PR #23476]]。
- [#23481](https://github.com/QwenLM/qwen-code/pull/23481)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23481|PR #23481]]。
- [#23482](https://github.com/QwenLM/qwen-code/pull/23482)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23482|PR #23482]]。
- [#23493](https://github.com/QwenLM/qwen-code/pull/23493)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23493|PR #23493]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。
- [#23526](https://github.com/QwenLM/qwen-code/pull/23526)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23526|PR #23526]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

main为V1至V21、70表。V18四列、V19十八列改TEXT，V20十列改MEDIUMTEXT；升级前聚合检查历史最大UTF8字节和超限数，拒绝而非截断。V21仅host instructions三列。writer加固已合，剩余15列V22仍open，当前仍LONGTEXT。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23161](https://github.com/QwenLM/qwen-code/pull/23161)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23161|PR #23161]]。
- [#23162](https://github.com/QwenLM/qwen-code/pull/23162)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23162|PR #23162]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23194](https://github.com/QwenLM/qwen-code/pull/23194)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23194|PR #23194]]。
- [#23213](https://github.com/QwenLM/qwen-code/pull/23213)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23213|PR #23213]]。
- [#23215](https://github.com/QwenLM/qwen-code/pull/23215)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23215|PR #23215]]。
- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。
- [#23287](https://github.com/QwenLM/qwen-code/pull/23287)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23287|PR #23287]]。
- [#23311](https://github.com/QwenLM/qwen-code/pull/23311)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23311|PR #23311]]。
- [#23326](https://github.com/QwenLM/qwen-code/pull/23326)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23326|PR #23326]]。
- [#23343](https://github.com/QwenLM/qwen-code/pull/23343)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23343|PR #23343]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

main现为V1至V17、70表，V17是Shell环境增列，不是跨Workspace委派。turn.recovery_blocked在原租约CAS成功后提交非终态事件；config move只换root，其他内容固定，Core/Java对齐。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22864](https://github.com/QwenLM/qwen-code/pull/22864)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22864|PR #22864]]。
- [#22950](https://github.com/QwenLM/qwen-code/pull/22950)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22950|PR #22950]]。
- [#22959](https://github.com/QwenLM/qwen-code/pull/22959)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22959|PR #22959]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

当前main为V1至V16、70表；新增模型目录及Session/Turn模型快照。工具详情批量查询仍共用有界journal回扫，不是O(1)。环境候选V17只增列，尚未进入main。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22773](https://github.com/QwenLM/qwen-code/pull/22773)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22773|PR #22773]]。
- [#22786](https://github.com/QwenLM/qwen-code/pull/22786)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22786|PR #22786]]。
- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22791](https://github.com/QwenLM/qwen-code/pull/22791)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22791|PR #22791]]。
- [#22794](https://github.com/QwenLM/qwen-code/pull/22794)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22794|PR #22794]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22848](https://github.com/QwenLM/qwen-code/pull/22848)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22848|PR #22848]]。
- [#22864](https://github.com/QwenLM/qwen-code/pull/22864)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22864|PR #22864]]。


## W52独立周更复核，2026-12-28

当前main迁移V1至V14、共68表；V14新增Session结构化问题开关，缺省1。open导入方案仍提出自己的V14并复用operation/receipt，不能把main同编号迁移当作导入落地或已完成兼容。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22497](https://github.com/QwenLM/qwen-code/pull/22497)（open）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22497|PR #22497]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

固定main迁移为V1至V13、共68表；既有Session导入V14仍open，不因文档复核变成已交付。新恢复候选联合submission mark/event epoch和journal admission；当前SQL终态不是原生terminal证明，保tenant/Session/head及worktree边界。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22495](https://github.com/QwenLM/qwen-code/pull/22495)（merged）：被拒绝batch后内存committedSequence可能超过Store确认尾部，旧writer无法再提交取消/结算，重复recheck又可能重发模型。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22495|PR #22495]]。
- [#22546](https://github.com/QwenLM/qwen-code/pull/22546)（merged）：原prepareModel及模型恢复排除Hook Session，已保存模型请求不能在这些Session上恢复。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22546|PR #22546]]。
- [#22644](https://github.com/QwenLM/qwen-code/pull/22644)（merged）：原命令已退出，但同进程组后台子进程还占stdout/stderr，raw capture不能形成完整结束证明。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22644|PR #22644]]。
- [#22654](https://github.com/QwenLM/qwen-code/pull/22654)（merged）：首Turn容量不足而从未提交，却被计作已有原生执行，阻止后续Turn或初始安装完成。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22654|PR #22654]]。
- [#22655](https://github.com/QwenLM/qwen-code/pull/22655)（merged）：无journal且无active Turn的初始调用离开后，poller仍给其反复保留placement，挤占容量。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22655|PR #22655]]。
- [#22659](https://github.com/QwenLM/qwen-code/pull/22659)（merged）：无未结input但旧writer已停止的resident拒绝新prompt，控制面仍以为attachment存在而不能冷开新writer。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22659|PR #22659]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（open）：手动压缩只接受resident ACTIVE head，正常空闲SEALED/released Session被拒绝，重建attachment又可能误重提已执行压缩。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（open）：已有历史的Session末次Turn容量不足未提交时，恢复只看最后SQL终态，找不到Harness可能仍持有的前一input。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22730](https://github.com/QwenLM/qwen-code/pull/22730)（merged）：Hosted截断工具响应提示本地输出文件不可靠，模型需从当前Session已提交结果中按页重读完整文本。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22730|PR #22730]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)、[#22488](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22488.md)、[#22494](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22494.md)、[#22495](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22495.md)、[#22497](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22497.md)、[#22546](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22546.md)。

main仍V1至V13、折叠68表。候选V14不新增表，只为ma_operation/receipt补SESSION_IMPORT与索引：claim/generation、IMPORTING隐藏、batch checkpoint与终态/GC属于持久化原语，尚无上传/调度/回调服务接线。不能把候选和已有Harness worker当端到端完成。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)、[#22345](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22345.md)、[#22346](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22346.md)、[#22348](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22348.md)、[#22360](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22360.md)、[#22361](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22361.md)、[#22367](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22367.md)、[#22375](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22375.md)、[#22388](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22388.md)、[#22391](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22391.md)、[#22404](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22404.md)、[#22414](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22414.md)、[#22426](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22426.md)、[#22428](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22428.md)、[#22445](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22445.md)、[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)。

本批个人PR不新增SQL迁移；当前main目录已至V13，折叠68表，不再沿用较早V1至V12的63表现状。本节只校准main基线，不把额外迁移归入这些PR。明确HTTP拒绝event push可CAS交回dispatch lease再用原有界预算，其它未知传输等待过期。handover保原cursor/tail/source-key；shared External UNKNOWN仅凭完整loss evidence与fence后CAS ABANDONED，不代表成功或重跑。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## External恢复、Drain交接与历史读优化，2026-12-25

北京时间12-24新增16个本人PR；W52累计72个，69 merged / 2 open / 1 closed，对照main `dbc335a20804`。69个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)、[#21991](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#22001](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22010](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22011](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22017](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22018](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22027](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22069](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22072](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22096](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22104](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22106](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)、[#22185](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22185.md)、[#22194](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22194.md)、[#22202](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22202.md)、[#22210](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22210.md)、[#22213](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22213.md)、[#22252](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22252.md)、[#22257](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22257.md)、[#22258](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22258.md)、[#22260](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22260.md)、[#22264](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22264.md)、[#22266](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22266.md)、[#22273](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22273.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)。

分层指令以兼容V11新增nullable instructions_files；最新main还包含未标记compat的V12 Runtime mount_claim_hash/mount_operation_id/mount_operation_until，故不能把V11兼容推成整个当前catalog可降级。V1未改、折叠表数仍63。root-only旧物化receipt可按旧digest重放，不接受任意子目录catalog冒充旧请求。saved模型history引用已提交message UUID，先验证保存digest再投影展开；缺引用拒绝。候选UNKNOWN fence没有SQL迁移，也不是已部署能力。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 数据库时钟、流式降载与常驻事件，2026-12-24

北京时间12-23新增27个本人PR；W52累计56个，53 merged / 2 open / 1 closed，对照main `b9013c266de4`。53个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)、[#21991](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#22001](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22010](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22011](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22017](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22018](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22027](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22069](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22072](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22096](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22104](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22106](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)。

main仍V1–V10折叠63表，V1 hash未变；V11仅分层指令候选。load小资源批读至多32项/64KiB，逐ref验scope/kind/digest，资源级失败单读隔离、transport/授权错误不隐藏。旧事件在内存压缩而非改durable log；模型恢复资源用history索引去重，保旧内嵌读回。JSONL候选尚无SQL job/HTTP导入交付。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)。

当前V1–V10折叠63表，V1仍61表且hash不变；V8重排idx_ma_ref_resource为tenant/Session/resource，V9删除23个二级索引，V10加推理强度列/CHECK。三者均无compat标记，旧build不能自动服务最新库。兼容新目录仍严检已知shape；计时false仅停写不许缺列。OSS准备常见路径脱离写事务，最多3次漂移后仍可locked fallback，GC用intent和原owner/generation分两阶段。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Journal合批、writer再准入与可选诊断候选，2026-12-22

北京时间12-21新增12个本人PR，归W52；9 merged / 3 open / 0 closed，对照main `932f68e11bf2`。9个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变各PR原始范围和创建周。

[#21693](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)。

21693批锁已存在resource，单event缓存诊断record，保identity冲突校验。21696省tenant guards不省Session/storage/head围栏；21737事务前验凭证，锁内仍重验。21748合批不合并原始commit身份，未知结果按整批逐笔核对。当前main保V1–V7，V1本身61表、折叠目标63表；现行政策是已提交迁移不可原位修改、追加下一版本。21738未来compat启动、21800公开投影OSS/GC均open。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 压缩历史投影、诊断写入与大消息候选，2026-12-21

北京时间12-20新增10个本人PR，8 merged / 2 open；W51累计77 merged / 2 open / 0 closed，对照main `9d26a8cc75d1`。77个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21504](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21504.md)、[#21507](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21507.md)、[#21508](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21508.md)、[#21516](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21516.md)、[#21530](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21530.md)、[#21544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21544.md)、[#21545](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21545.md)、[#21562](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21562.md)、[#21563](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21563.md)。

21562是独立history-to-stream候选，RR固定cut、tail门禁和有界rewind不改变旧export。21563是私有消息对象路径候选，能力协商、事务外预读与锁内digest/状态复核分开，非公开投影全面外置。21530的导入coordinator/新路由/GC和1GiB门禁只是设计，当前主干并未因这些PR获得完整导入能力。21504只校验入口不复制，parse仍完整校验后返回隔离副本；21507复用已解析记录摘要，保原通用外部校验及hash格式。21544非池化Buffer完整覆盖后缓存，原身份/容量/淘汰不变。21508首写一条条件UPDATE，冲突才读并最多3轮CAS。当前main仍V1–V7、V1本身61表/折叠目标63表，本日无DDL；设计V8非已实施迁移。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)、[#21313](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21313.md)、[#21317](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21317.md)。

21306已合：TABLE_CONSTRAINTS LEFT JOIN保留不可读/disabled的存在性，只跳过完全缺失的期望CHECK；表达式仍按原引擎规则校验，H2保原CASE比较边界。不是补建CHECK或放松PK/unique/列/strict/RC。当前main保留V1–V7、63表，V7只增诊断列；本日7项无DDL。claim丢回复重试同body/prompt，不改变commit自动重试范围。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## guard锁序、分组Hooks与JDBC最终范围，2026-12-19

北京时间12-18新增7个本人PR，6 merged / 1 open；W51累计61 merged / 1 open / 0 closed，对照main `a13497a89386`。61个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#21030](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21030.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21160](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21160.md)、[#21182](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21182.md)、[#21245](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21245.md)、[#21259](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21259.md)、[#21270](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21270.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)。

ma_session/ma_tenant_guard改id主键，保tenant业务唯一键；guard_domain最终为placement/publication自然升序，DESC中间方案已撤回。RC连接准入读真实SESSION变量，writer RC而分页RR。V1本身61表，保留V2–V6折叠63表；发布前改V1须同次重pin并重建旧开发库。21306仅候选：缺失CHECK放行，但同名错误/disabled/unreadable仍拒绝；当前main仍严格要求期望CHECK。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 元数据快读、事件锁域与分支迁移，2026-12-18

北京时间12-17新增8个本人PR，7 merged / 1 open；W51累计52 merged / 3 open / 0 closed，对照main `a644f4695a81`。merged中50个在main，2个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#20953](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)、[#20960](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20960.md)、[#20967](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20967.md)、[#21030](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21030.md)、[#21064](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21064.md)、[#21069](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21069.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21081](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21081.md)。

单次poll/read和条件更新减少独立事务，慢reconcile和command保原事务。writer存在性探测只避免重复INSERT，真正获取仍锁head及验证原身份。普通事件不写Session根，终态才推进Session updatedAt/version。receipt外层RC与admission专用RC保绑定/digest/length证明；相同VERIFIED候选可重放。main仍冻结V1、61表；dev的V4修改output_capture时间戳和baseline校验，不能作为main升级步骤。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## seal预算、游标推送与锁优化候选，2026-12-17

北京时间12-16新增10个本人PR，7 merged / 3 open；W51累计44 merged / 3 open / 0 closed，对照main `609b4b916fda`。merged中43个在main，1个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20703](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20842](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20842.md)、[#20854](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20854.md)、[#20863](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20863.md)、[#20889](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20889.md)、[#20927](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20927.md)、[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#20953](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)。

20889仅延后无公开更新信封，缓存按序号保留、ack prune，buffer/abandon/能力变更及cursor_mismatch失效，满64不等心跳。20927复用LockedSessionPolicy、只读SHARE和唯一键后的冲突核对，真正写入仍锁/CAS。20953候选才引入context投影快路与逐项过期事务，20934候选才加JDBC spans；main未交付。当前仍冻结V1的61表，无本日新迁移。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 恢复镜像、流式收尾与Boot验收边界，2026-12-16

北京时间12-15新增14个本人PR均merged，W51累计37 merged / 0 open / 0 closed；对照main `cab776b00ca8`。本节替代旧日期重叠现状，保留原PR范围；四个原候选已合，历史候选措辞只记录旧快照。

[#20567](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20567.md)、[#20578](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20578.md)、[#20582](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20582.md)、[#20647](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20647.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20681](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20681.md)、[#20690](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20690.md)、[#20703](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20724](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20724.md)。

原恢复镜像增量新增ma_recovery_image使当前V1为61表，保存逐出后的scan和tail anchors而不删除journal。镜像校验失败/缺失可同head完整回放；认证或传输失败不可静默回退。当前ManagedSchema已按FROZEN_V1_SHA256冻结V1，未来需有序V2+脚本；目录尚仅V1。此现行规则覆盖旧日期“V1可原位更新/无升级链”的现状描述，不把冻结引擎误归于文档PR。final output快路将assistant与marker同事务，旧Hook/tool路径保留。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20387](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20387.md)、[#20388](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20388.md)、[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20423](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20423.md)、[#20471](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20471.md)、[#20479](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20479.md)、[#20485](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20485.md)、[#20490](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20490.md)、[#20491](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20491.md)、[#20514](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20514.md)、[#20567](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20567.md)。

head有效期是原writer/activation期限与已记录boot epoch存活的交集；旧未绑定writer保旧期限。V1原位增加一表，没有升级迁移链。恢复JSON、ASCII ID快路保原拒绝集合；commit摘要优化仍open。MQ有界队列仅通知加速，SQL仍权威，重启/溢出丢弃不变成持久投递。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## W50独立周更复核，2026-12-14

北京时间12-14周一上午独立复核12-07至12-13完整创建周：99个 @doudouOUC PR，98 merged / 0 open / 1 closed；main `87934284a4e4`。本节替代较早日期的重叠现状，保留原始PR范围和历史正文。

[#20206](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20206.md)、[#20230](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20230.md)、[#20306](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20306.md)、[#20315](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20315.md)。

最新主干把中立事件/轨迹类型与normalizer移至私有@qwen-code/sdk-protocol，原TypeScript SDK路径保留re-export，WebShell不需要借Daemon transport读取Managed数据。该主干演进不改本周各PR原始diff归属，也不是SDK发行或公共API兼容验收。

本次只复核完整PR inventories/diff、固定heads及最新main并执行文档/源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、浏览器、provider或性能验收。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#20202](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20202.md)、[#20206](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20206.md)、[#20208](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20208.md)、[#20223](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)、[#20230](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20230.md)、[#20231](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20268](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20268.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20276](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20276.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20285](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20285.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)、[#20306](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20306.md)、[#20315](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20315.md)。

定向唤醒只影响本副本原holder boot的waiter，SQL tick保跨副本兜底。物化由本地commit/delta due触发且最短spacing不变，空闲1s fallback；少往返不等于删所有轮询或放松归属/租约围栏。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19798](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19933](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#20042](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20042.md)、[#20047](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20047.md)、[#20048](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20048.md)、[#20052](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20052.md)、[#20053](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20053.md)、[#20067](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20067.md)、[#20072](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20072.md)、[#20097](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20097.md)、[#20126](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20126.md)。

SQL继续是event/lease权威，MQ启动不可达降级时可drop提示并依赖轮询；恢复连接重建原consumer再reconcile。计量SPI与Trace分离，SQL relay duration优先、观测fallback近似；指标和Trace不充当权限或送达证明。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 指令固定、热路径降载与临时文本对账，2026-12-12

北京时间12-11新增13个本人PR，均merged；W50累计71个，70 merged / 0 open / 1 closed；main `d55e7fb88be6`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19790](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19888](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)、[#19894](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19894.md)、[#19896](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19896.md)、[#19901](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19901.md)、[#19917](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19917.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19929](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19929.md)、[#19933](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#19953](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19953.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#19963](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19963.md)、[#19975](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19975.md)。

依次区分：可信authority parsed append复用、Store专用undici请求、Java同事务parts合写、连续delta后台物化节拍、临时文本ingest与最终持久对账。它们不是同一缓存或统一无锁架构；public事件仍持久，临时私有增量不再逐条journal。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 后台Trace、存储热锁与单次解码边界，2026-12-11

北京时间12-10新增18个本人PR：17 merged / 1 open / 0 closed；W50累计58个，56 merged / 1 open / 1 closed；main `7529f257a007`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19678](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19685](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19709](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19729](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)、[#19731](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19731.md)、[#19735](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19735.md)、[#19737](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19737.md)、[#19772](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19772.md)、[#19776](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19776.md)、[#19783](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19783.md)、[#19790](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19791](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19791.md)、[#19792](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19792.md)、[#19795](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19795.md)、[#19798](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19807](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19807.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19821](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19821.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19841](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19841.md)、[#19888](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)。

可选SPI延伸到automation/channel/side-query、Broker/Worker、publication及MQ。SQL保存首次admission context，异步重驱root+link，MQ user properties带W3C而不改业务envelope。trace不驱动业务恢复或授权。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## Tracing、冷开恢复与P2-a最终范围，2026-12-10

北京时间12-09新增14个本人PR：13 merged / 0 open / 1 closed；W50累计40个，39 merged / 0 open / 1 closed；main `02e2dd895050`。本节覆盖下方旧日期中重叠的现状；关闭方案不算main能力，创建周和历史正文不移动。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19678](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19685](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19709](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19729](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)。

Java ManagedTracer无OTel依赖，server按开关可选装配；SQL队列与Broker/Worker、Harness interaction串联W3C上下文，异步scope恢复MDC。首次dispatch继承，重试/恢复新root加link。冷开与fresh admission优化不取消原writer/lease/cursor/digest围栏。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## ingest降载、ACP互通与Shell捕获，2026-12-09

北京时间12-08新增11个本人PR：10 merged / 1 open；W50累计26个，25 merged / 1 open / 0 closed；main `ad796ee67cdf`。本节明确覆盖下方旧日期中重叠的现状，保留原PR创建周及独立设计。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

控制面将完整push与流式首字策略分开，Turn租约和writer鉴权各复用单语句DB快照，写入仍按原事务CAS。外部Shell按256KiB块、并发首块/串行发布/末序号单ack推进；不把热路径省attest等同免身份校验。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## W50首日：请求围栏、ACP与Hook输入，2026-12-08

北京时间12-07新建15个本人PR：13 merged / 2 open / 0 closed；主干对照 `5afe3392f9e7`。两个未合入PR仅登记当前open diff，本节覆盖下方旧日期中重叠的现状，不移动原创建周。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)。

19355的SQL remainingMillis只防观察交付时多给预算；19385通过批量存活唤醒及精确原placement复核更早close，不产生新holder。journal与body批处理保原Session/head锁序、租约、CAS和unknown-delivered语义；ACP P1 WebSocket与retention开关移除都不能当main现状。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 验证命令见实现页；历史正文及独立设计保留。


## W49 周更复核，2026-12-07

独立核验北京时间11-30至12-06完整创建周，87个本人PR：86 merged / 0 open / 1 closed；86个merged均在main `085539c608d7`。本节覆盖下方日更中重叠的现状，旧日期快照及原PR范围保留。

[#19302](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md)、[#19305](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md)、[#19287](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md)、[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md)、[#18934](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18934.md)。

19302在leased、未交付且临近续期时检查原holder.live；死亡回原close/超时，不建立新holder，不改变DELIVERED unknown outcome。19305保本地副本字节与深度边界，外部记录验证仍原路径。

最新main的引用元数据缓存最多32项，恢复中的Turn计忙，inline已物化读在原授权/完整性检查后requireLive；这些是对旧日期重叠现状的更新，不改PR按createdAt归属。

本次核对完整PR diff/changed files、固定head和最新main，仅执行文档与源码静态检查；未运行产品测试、构建、CI、MySQL、Hosted或部署/性能验收。验证入口见实现页。


## 请求预算、Turn槽位与模型轮次，2026-12-07

main `03ee6bfaef7f`；12-06新建本人PR新增7个，W49累计87个：84 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19270](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19270.md) 已合入：Session交付重启回复期限，leased fresh ingest可续排队；死holder修正仍open。

[#19274](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19274.md) 已合入：模型发布声明nested refs，stage闭包免重复解析；后续释放缓存另归19287。

[#19287](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md) 已合入：仅缓存最后一个释放声明的引用列表，重复提交仍验完整ref。

[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md) 已合入：可选并发Turn槽位门先保cancel/decision，parent等待child暂让槽。

[#19302](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md) 当前open diff：leased排队续期前查holder存活，死亡走原close而非无限续期。

[#19305](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md) 当前open diff：本地JSON副本保字节/深度门，外部记录parser不变。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 已合入：普通push在原writer/Session/Turn CAS条件下接纳遗失202。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 已合入：原Harness终态退休SDK prompt标记，下一prompt有界等待清理。

19270把Session回复期限放到delivery后并允许leased fresh ingest续排队；19289先保非prompt请求，再按空Turn槽交付。原tenant/boot/epoch、CAS和unknown outcome边界保留；19302的死holder续期修正仍open，不是主干已有保证。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## Pull轮询、权限合入与ingest后续，2026-12-06

main `df5fbc2cd0a0`；12-05新建本人PR新增8个，W49累计80个：77 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19191](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19191.md) 已合入：ACCEPTING健康读不扫描计数，drain和metrics仍按原证明。

[#19194](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19194.md) 已合入：startedClaims只抑制原claim的立即答复，不撤销或重建placement。

[#19202](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19202.md) 已合入：副本内新claim串行，tenant guard超时后跳候选，保原身份锁序。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 当前open diff：普通push可在严格CAS前提下接纳遗失202；main仍原not_ready拒绝。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 当前open diff：原Harness终态证明退休SDK prompt标记，下一prompt有界等清理。

[#19251](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19251.md) 已合入：到期Session请求不再启动，ingest重试退避但不改原围栏。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 已合入：默认关闭的策略门与Skill持久激活授权；19242修可写事务。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 已合入：声明/pin/发布者策略交集的MCP trust，显式规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 已合入：子代理模式受声明/父/策略上限，includeSubagents显式查询。

19191跳过ACCEPTING健康计数；19194以可选startedClaims保住长轮询；19202在单Java的WorkPoll对象内串行新claim，并给两条lifecycle tenant guard各自5秒statement bound。它们不改变原boot/epoch/Session围栏，不是跨副本全局公平性证明。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## 锁优化后续与扩展权限边界，2026-12-05

main `e474234acb96`；12-04新建本人PR日更，新增10个，W49累计72个：68 merged / 3 open / 1 closed。本节取代旧日期重叠现状，保留原PR和创建周。

[#19139](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19139.md) 已合入：stall同时停止writer/activation续租，覆盖晚完成请求。

[#19140](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19140.md) 已合入：锁级别/预读连接整理和回归定义；puller兜底后被19147撤回。

[#19144](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19144.md) 已合入：仅已请求drain且无其他阻断才重试，warm共享原预算。

[#19147](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19147.md) 已合入：IT真实注册、移除puller回读、资源冲突读用SHARE。

[#19168](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19168.md) 已合入：显式caller deadline API贯穿source/poll准备；公共入口尚未传入。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 当前open diff：策略约束的allowedTools与先持久激活；main尚无该能力。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 当前open diff：trust须发布者/pin/策略授权，显式审批规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 当前open diff：子代理模式取声明/父/策略最低权限，SQL重验原launch。

[#19178](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19178.md) 已合入：MCP描述与可选发现总预算；不含trust权限候选。

[#19103](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19103.md) 已合入：OSS外移、operation粒度claim和三个索引；未执行并发/性能验收。

[#19104](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19104.md) 已合入：共享读锁、延迟stream与version CAS；后续修正另见实现页。

19103/19104现已合入；19140/19147明确后续取舍：admission预读共用连接，resource冲突共享读，puller零更新回读最终移除。main仍56表，候选权限方案只在既有包表加元数据列，不新增表；无V2升级链，也无性能/并发验收结论。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、MCP实进程、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期历史及独立调度设计保留。

## Pull无TCP与多副本部署/恢复，2026-12-04

main `5376e2a4b495`；12-03新建本人PR日更，新增19个，W49累计62个：60 merged / 2 open / 0 closed。本节取代旧日期重叠现状，保留原PR范围和创建周。

[#19001](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19001.md) 已合入：认领前核验原Session能力，channel锁按holder隔离。

[#19002](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19002.md) 已合入：HTTP须显式opt-in，Store只能复用同一已验证origin。

[#19009](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19009.md) 已合入：内部connector独立TLS及bundle重载，默认不继承公共TLS。

[#19022](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19022.md) 已合入：SQL契约、lease/generation与跨副本readiness同步。

[#19031](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19031.md) 已合入：分离Java/Harness Deployment，内部HTTPS与CA最小挂载。

[#19053](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19053.md) 已合入：unit/MySQL阶段和三类Hosted分片，保精确报告及旧ref回退。

[#19054](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19054.md) 已合入：证书缺失升级拒绝、CA rollout、严格HTTP/Runtime组合。

[#19055](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19055.md) 已合入：unbound文本Turn不再启动Runtime准备future。

[#19059](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19059.md) 已合入：channel契约重验、writer重叠lease及可诊断重试。

[#19060](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19060.md) 已合入：持久claim/hash恢复后向原holder尽力取消，无新认领。

[#19062](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19062.md) 已合入：cleanup共享节奏、wake前缀继续点，main V1累计56表。

[#19063](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19063.md) 已合入：Pull模式无TCP，原Express handler经内存HTTP分发，健康/排空转文件。

[#19064](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19064.md) 已合入：首poll等待有效capabilities，当前main已用无TCP本地分发。

[#19074](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19074.md) 已合入：相关Session写用RC，真实deadlock在事务外有限重试。

[#19076](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19076.md) 已合入：仅原holder的无attachment push，精确epoch缓存/heartbeat退役。

[#19085](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19085.md) 已合入：CI JDK21矩阵与gate选择，未宣称SDK最低运行版本提高。

[#19102](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19102.md) 已合入：减少重复读和monitor持有，未执行性能/并发验收。

[#19103](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19103.md) 当前open diff：OSS外移、operation粒度claim和三个索引，main未采用。

[#19104](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19104.md) 当前open diff：只读降共享锁与version CAS，main仍原写锁路径。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 已合入：P6统一Hosted Pull，后续main已共享契约/无TCP；非部署验收。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 已合入：SQL ACP多副本关联/代际SSE及最终取消竞态处理；未独立验收。

[#18979](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 已合入：有持久回读前提的authority历史淘汰，未报告堆实测。

[#18981](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 已合入：external Workspace/独立scratch按原身份冷接管。

18948/18955/18979/18981已由候选转merged：Hosted统一Pull、ACP SQL多副本关联、authority历史淘汰与外部原身份接管已进入main。19001先核原Session再claim，19022/19059共享契约代际和writer重叠；19063以同一Express内存HTTP分发代替self TCP，不代表另建一套业务协议。

本次核对完整changed files/patch、固定PR head和最新main，并执行文档引用/统计/源码静态审计。未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。 验证入口见实现页，旧日期历史及独立调度设计保留。

## P5交付与P6/ACP/内存候选边界，2026-12-03

main `d6a7128438d7`；本节为12-02新建PR日更，取代下方旧日期重叠现状，不改原PR范围或创建周。新增15个本人PR，W49累计43个：39 merged / 4 open / 0 closed。

[#18886](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18886.md) 已合入：参考 Chart 配空池与三项 pull/ingest 开关，readiness 纳入数据库和契约。

[#18902](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18902.md) 仅设计/测试合入：零成员组合发布门禁定义，不登记未执行的验收结果。

[#18915](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18915.md) 已合入：Runtime 准备/重试也消耗同一 claim 预算，补发布边界测试。

[#18924](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18924.md) 已合入：unbound 创建仅重试真正 deadlock victim，保原 receipt/actor/digest。

[#18926](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18926.md) 已合入：删除排空复用10秒窗口，等待原 Hook 的可验证结束。

[#18930](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18930.md) 已合入：pull-only 大包走交付时签名对象链接，原准备链与容量/期限保留。

[#18934](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18934.md) 已合入：32项内联消息批读与256MiB可配 body cache，保逐项完整性。

[#18942](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18942.md) 已合入：删除空 Session 预热，首 Turn 与 worktree 准备仍在。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 当前 open diff：已有 Pull-only 重构代码和配置清理，main 尚未删除 Push。

[#18953](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18953.md) 已合入：Turn lease/重试/ingest 同 DB时间域，非所有业务时钟迁移。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 当前 open diff：SQL连接/原请求关联、代际SSE与客户端重连；main仍进程内ACP试点。

[#18972](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18972.md) 已合入：退役后按原请求清缓存，满容量时保守批量回收失效槽。

[#18979](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 当前 open diff：有持久回读前提的历史淘汰，未报告堆内存实测收益。

[#18981](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 当前 open diff：扩展外部请求的原Session冷接管，main仍仅external-files。

[#18994](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18994.md) 已合入：专属binding行不等于实际Runtime活动，保其余零活动证明。

[#18878](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18878.md) 已合入：CI单测配置解析/元数据扫描修复，未独立复验CI。

main仍50表且保混合/Push路径；18948候选才删除静态发现/配置并统一holder调度。18930已让具备对象存储/feature的pull-only包准备走签名链接，不能再用旧“包准备仍依赖Push”描述当前main。18953仅派发lease/retry/ingest统一DBclock，claim/preparation与业务时间不可混同。

本次核对完整 changed files/patch、固定 PR head 与最新 main，并执行文档引用、统计及源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、OSS、Kubernetes、provider、性能或浏览器验收。各验证入口见对应实现文档，保留下方旧日期历史及独立调度设计。

## P3/P5后续实现、ACP与CI边界，2026-12-02

main `0155cf6e140f`；本节为12-01新建PR日更，取代下方旧日期重叠现状，不改原PR范围/创建周。新增16个本人PR；W49累计28个，27 merged / 1 open / 0 closed。

[#18783](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18783.md) 已合入：create 绑定原 Session，poll 文档可结束正在等待的协商。

[#18797](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18797.md) 仅测试/设计合入：四模式同负载测量定义，不登记未执行的性能结果。

[#18803](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18803.md) 已合入：消息队列内外事务使用 READ COMMITTED，保留 Session 锁与原幂等。

[#18808](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18808.md) 已合入：共享50ms批量唤醒，保SQL权威、5秒安全重查和协商100ms检查。

[#18816](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18816.md) 已合入：attached 无 prompt 状态读最多等2秒 cleanup，不改变 busy/cleanup 准入。

[#18819](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18819.md) 仅设计合入：P5首发计划；后续实现与发布验收分开记录。

[#18822](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18822.md) 仅测试合入：记录停滞/drain后恢复位置，原用例只验证安全对照。

[#18825](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18825.md) 已合入：空池pull-only、首poller契约、可选readiness贡献及默认120秒claim期限。

[#18828](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18828.md) 仅测试合入：P5.0使用可跨Broker准备的durable local夹具，不改生产。

[#18837](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18837.md) 已合入：数据库级需求数/最老年龄gauge，5秒缓存、失败NaN；非autoscaler。

[#18839](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18839.md) 已合入：load先于请求、quiescing claim归还、虚拟线程同drive等待；不改停滞/lease窗口。

[#18845](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18845.md) 已合入：原operation围栏下生命周期placement-only claim，close无holder不伪造回答。

[#18849](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18849.md) 已合入：认证HTTP/SSE ACP文本/permission试点，显式WebShell开关；多副本/完整协议待验。

[#18861](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18861.md) 已合入：仅MySQL job去重Broker单测，保两类Node producer和完整Failsafe。

[#18878](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18878.md) 当前open diff：Duration配置解析/可选依赖元数据扫描修复，未宣称main或CI已恢复。

[#18870](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18870.md) 已合入：holder上的side-query/client-files，路径限定剥凭据、原身份与nonce派生恢复。

P3.3已用50ms共享SQL tick唤醒请求、claim与长轮询，普通等待保5秒安全重查，协商仍100ms；SQL状态/围栏仍是权威，不是50ms端到端保证。P5已交付空池契约、原操作/lifecycle认领、side-query/client-files路由与凭据恢复；package preparation仍依赖push成员。Java dispatcher、共享Bearer、进程内contract与混合模式代码仍在，不是P6删除Push或独立poller身份。

本次完整核对 changed files/patch、固定 PR head 与 main，执行文档引用/统计/源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、provider、性能或浏览器验收。 保留下方旧日期历史与独立调度设计。

## P1.2接线、P3前两步与外部Runtime恢复，2026-12-01

main `347961396523`；本节按11-30创建窗口整理，重叠现状取代下方旧日期“holder尚未接线”等口径，保留各PR原范围与历史。W49新增12个本人PR，均merged main；不移动旧周PR。

[#18684](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18684.md) 已合入：请求表、DB deadline、boot/epoch围栏和交付证据；原PR不含通道接线。

[#18688](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18688.md) 已合入：调用方HttpClient承载原SDK协商与调用，生命周期仍归调用方。

[#18690](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18690.md) 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。

[#18705](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18705.md) 已合入：pull-held原Turn lease先交接再events/push，取消经通道并保单终态。

[#18708](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18708.md) 已合入：ingest/能力门下允许池外poller，既有holder在关claim后仍可收请求。

[#18720](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18720.md) 已合入：release原事务过期当前epoch请求，takeover继续撤销更旧epoch。

[#18722](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18722.md) 仅设计合入：P3.0–3.3分片；后续容量/首次认领实现另案，不等于测量验收。

[#18728](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18728.md) 已合入：持久drain fence下重放原seed取得停机证明，不重新准入为READY。

[#18736](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18736.md) 已合入：可选常驻claim上限，去重resident/opening；不限制push create或驱逐。

[#18737](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18737.md) 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。

[#18751](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18751.md) 已合入：external-files冷副本attest/adopt原Session，无新acquire或常规请求重派发。

P1.2现在有SDK注入→SQL请求→私有poll→原loopback→reply链路；pull-held的原stream入口改为先交Turn lease再events/push，取消保holder并跨Java节流。池外poller须ingest/能力门，poll文档缓存60秒，45秒停滞停止writer续租；共享Bearer仍属同信任域。client-files注册不能恢复token而拒走通道，side query/包准备和无live holder的lifecycle仍有push依赖。不是全局无Java执行、逐实例认证或已完成部署验收。

P3.1可选QWEN_HOSTED_HARNESS_MAX_SESSIONS只限制claim，resident/opening去重，不限制push create。P3.2首次放置开关默认false，须work-pull/ingest及近60秒报告空slot的first-placement/1 poller；无head用load:null，原create经通道，保30秒reservation/fallback与虚拟线程最多2秒SQL短等。P3.0/P3.3的测量/信号优化不据设计或合入声称完成。

V1当前50表，ma_harness_request及ma_session pull-held标记已在main；release和takeover分别在原事务过期当前/旧epoch未完成请求，保交付证据。60秒有界sweep清deadline后10分钟数据；原地基线需重建开发目录，没有升级链。外部文件冷副本只attest/adopt原持久Session，drain首provision也只重放原seed并存DRAINING，不新建身份或宣称新READY。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## 持久请求与完整通道的交付边界，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

main和候选V1均为50表，但main没有is_harness_pull_held标记且请求契约/实现不同；同名表和相同数量不是目录兼容证明。main的enqueue锁Session核placement，交付/回复用DB deadline与boot CAS，close保留交付证据，takeover过期旧epoch、retirement/sweep有界清理；没有候选凭据恢复或自动sweep接线。V1仍按重建开发目录处理，无原地升级链。

本次只做完整周分页、PR文件/patch与源码、格式/引用/命令静态复核；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。后续main事实不倒算为本周PR原始diff，也不新增窗口外/其他作者PR条目。

## P1.1 CLI、公开 Skills 与 P1.2 候选，2026-11-30

main `e890893740a8`；本节整理11-29日更，重叠状态和能力取代旧日期口径。

[#18624](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18624.md) 已合入：4线程offer、独立超时、同boot串行与100候选窗口；原容量/claim门不变。

[#18626](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md) 已合入：opt-in CLI广告/轮询、容量门、reservation去重与self-load，补齐P1.1；非P1.2去直连。

[#18638](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18638.md) 仅dev/managed-agent已合入、未进入main：独立park观察lane，按boot/event/placement锁内fence。

[#18650](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18650.md) 仅测试合入：双Java/健康双Harness、lost claim回复及旧writer fence的P1.1定义；本次未执行。

[#18671](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18671.md) 仅测试合入：双Java故障、批次重放/乱序、取消及stream/ingest事件等价定义；无本次测量结果。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md) 当前open：request持久化/凭据恢复、full poll与CLI executor已有代码，但feature广告/Java transport/reply面未齐。

18626已补work-pull/1广告与实际CLI loop：显式work URL/instance、cold-open余量、Bearer/契约、self-load、原reservation去重；Java harness-pull仍默认关闭，配置匹配后P1.1成立。18624隔离慢attempt并保同boot串行；18650仅给出跨Java/健康双Harness测试定义，P1.1仍可直连静态成员。此处取代旧日期“CLI poller尚缺”，不等价P1.2。

18682当前open diff不是空schema：有placement-fenced JDBC request、凭据redact/restore、full poll/显式pullHeld及CLI unary executor/events-push/watchdog；但未广告holder-channel/1，Java/SDK transport、reply HTTP和完整holder路由仍未接齐，不能承诺非成员/全量stream-free P1.2。

main V1仍49表；18682候选50表，新增ma_harness_request和pull-held标记，不能与main目录混用或以表数推兼容。18638只在dev的原attachment观察fence不倒算为main修复；均无原地升级链。

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。

[#18557](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18557.md) 已合入：默认关闭的fresh ingest选择、原子RUNNING owner转交、取消优先认领和重放202推送；非全量无stream。

[#18559](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18559.md) 已合入：默认关闭MySQL-only GC wake，SQL任务权威和1秒polling兜底；不含全量清理/receipt裁剪。

[#18561](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18561.md) 仅设计合入：P1.1 claim与P1.2 holder通道分开；后续服务端已部分实现，CLI poller仍缺。

[#18589](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18589.md) 已合入：DB时钟30秒claim reservation，成功writer acquire消费；不绕过原takeover/lease证明。

[#18592](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18592.md) 已合入：默认关闭P1.1私有poll/claim与30秒push fallback；当前CLI poller和P1.2 holder通道仍未实现。

[#18608](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18608.md) 已合入：GC source扫描USE改FORCE unique-id索引，更新查询预算测试识别；未量化性能。

event-ingest.enabled现在已由18557接到fresh submit与原子RUNNING owner转交，默认false；成功后Java不再为该Turn开stream，取消仍可立即认领，重放202重启推送。关闭/能力不足及已有恢复保stream；这取代旧日期“尚未接线”，不代表部署已开启或Java死亡连续执行已验。

P1.1的30秒DB reservation、私有poll、静态成员容量门与30秒push fallback已合；harness-pull.enabled默认false。当前CLI/Core没有work-pull/1广告或poll loop，P1.2 holder-channel/请求回复表和未配置成员仍仅设计，不能把服务端片段说成已运行的完整pull或取消Java直连。

GC MQ为默认关闭的MySQL-only wake：SQL operation/claim/generation/cursor仍权威，DELETE完成后尽力发独立DELAY topic/普通group，1秒polling保漏消息/后续页/lease恢复。worker可分离，三配置全空polling-only、部分配置拒启动；不实现外部对象清理或30-kind receipt裁剪。18594让CI强制精确case与报告，18608固定source索引；本次均未执行。

V1仍49表，18589在ma_session加demand/reservation两列与索引；按当前baseline重建开发目录，无升级链。P1.2设计的ma_harness_request和pull-held标记不在当前schema；并不以表数相同推断旧目录兼容。

本次仅完整diff/文件、源码、引用、格式和命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及现有调度设计，createdAt归属周不变。

## 共享 Broker 入口与事件 ingest 前两片，2026-11-28

main `95502a5c27b9`；本节更新11-27日更，重叠状态、配置和路径取代下方旧日期口径。

[#18463](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18463.md) 已合入：execution poll的类型化网络/超时错误进入原Turn恢复，CANCEL_REQUESTED补重观察；非任意异常放行。

[#18497](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18497.md) 已合入：Broker迁入Spring私有listener，保token/容量门，移除专用socket配置并更新本地两端口和chart origin。

[#18506](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18506.md) 已合入：生成列待办索引与500键OR等值查询；保原结果语义，未独立验证执行计划或性能收益。

[#18509](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18509.md) 已合入：Store接收端与共用recorder，保writer/Turn owner和cursor；Java fresh提交选择/lease handoff仍未接线。

[#18519](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18519.md) 已合入：显式eventDelivery的Harness条件推送/heartbeat与封存marker；Java正常调度选择和owner转交尚缺。

ingest接收端要求原writer/placement和harness:boot Turn owner，条件推送器只在显式eventDelivery请求启动。Java/SDK正常提交选择与owner handoff尚缺，设计的开关也未接线；正常Turn仍用consumeStream，不是已启用的pull scheduling或无驻留Java执行。sealed park marker是一次尝试，失败仍依赖原lease恢复。

Broker已复用Spring私有HTTP面，保Bearer与32线程/64排队、8MiB门；非loopback公共绑定要求隔离internal listener。专用host/port配置不再使用，chart Broker与Store同loopback8081，managed-local读取兼容旧brokerPort但只分配两端口。代理可达性与目标部署未实测。

V1仍49表，新增replay floor generated flag/复合索引；旧开发目录重建，无升级链。水位查询仍500组精确tenant/session键，SQL改OR等值；未独立核执行计划或量化性能。

本次仅文档/源码静态核验，未运行产品测试、构建、typecheck、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及已有调度设计，不改createdAt周归属。

## 多实例恢复与停靠释放，2026-11-27

main `afcc98595ac6`；本节更新11-26日更，重叠状态/实现取代下方旧日期观察。

[#18353](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 已合入：最终为Shell/Hook/MCP闭合记录校验和publisher generation fencing；早期身份读取补丁不在最终diff。

[#18404](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18404.md) 已合入：协商后quiesce→seal→可重试ownership release；离任回收仍需精确SQL租约/seal证明。

[#18426](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18426.md) 已合入：SQL哈希ticket、DB时钟30秒和条件DELETE单次消费；upgrade重读binding，配额是软预算。

[#18431](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18431.md) 已合入：200ms固定延迟批读订阅Session水位，通知后按原cursor回SQL；非消息总线或延迟SLA。

[#18433](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18433.md) 已合入：精确already_attached冲突可被动重附着；保代际/身份门，双控制面测试不等于任意拓扑验收。

[#18440](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18440.md) 已合入：私有认证下无client只读status，2秒有界和精确placement/prompt核对；不加载或接管Session。

[#18443](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18443.md) 已合入：原锁/证明下RELEASED takeover将旧lease截至DB now，不抢占普通活写者。

[#18444](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18444.md) 已合入：单Pod两个loopback Harness成员及wake dispatch配置；不是多Pod/跨主机HA或部署通过。

[#18453](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18453.md) 已合入：审批恢复也重接后台publisher，settled Monitor精确释放旧hold并规范cleanup commandId。

[#18455](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18455.md) 已合入：原prompt限定的Broker恢复标记与精确解block，外部EXECUTING有界重观察；未独立failover验收。

18353最终已撤出早期身份读取补丁，交付恢复记录闭合校验与publisher fencing。placement释放不是抢占活writer；池回收仍需SQL seal/lease证明，单Pod双Harness不是跨机HA。action-parking仍默认关闭，chart只显式开wake dispatch。18455已合入原Turn限定的Broker恢复链；测试定义仍不代替真实failover验收。

V1因SQL终端票据增为49表，parked/action prompt上限128；开发旧目录重建，无升级链。ticket预算为并发可超出的软上限，票据只存hash；SSE通知仅促使按原cursor回读。

本次仅文档/源码静态核验，未执行产品测试、构建、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留完整旧日期史料和createdAt周归属，不采用旧段状态作为当前承诺。

## S8a、职责拆分与验收边界，2026-11-26

main `be11490df47e`；本节更新11-25日更。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 已合入：Runtime状态/Boot/模型配置和固定定义用命名值，保历史wire/digest与动态扩展。

[#18278](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18278.md) 已合入：四字段Object命名值替代Map索引，保历史数值/null、wire与摘要，不增值验证。

[#18290](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18290.md) 已合入：16职责模块、原注册顺序/状态作用域与re-export保留；非新协议或pull调度实现。

[#18325](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18325.md) 已合入：197生产Java类型引用整理及指定行数pin，保歧义限定/字面量；未独立验证字节码等价。

[#18353](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 当前open：ResultSet共用UTF8身份读取消除String/byte[]假定，并增加version0两lane验收定义。

当前public Shell version0按原definition/profile/captureBytes识别两lane，仅派发前等待；background只有publication lane。公共Shell+MCP仍被idle谓词阻止，MCP profile原等待与之不同。action-parking仍默认关闭且依赖wake dispatch，不能由测试合入推断启用或验收。18353仅当前open登记前置修复。

V1仍48业务表，未新增升级链或数字storage reader。闭合JSON与measurements命名投影保原wire/digest；18353只改身份读取，不放松同host目录重叠拒绝。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。

[#18187](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18187.md) 已合入：后台能力随 grant 协商，staged wake 使证书立即到期而保留原身份，事务解除 SQL 停靠。

[#18190](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18190.md) 已合入：资源/artifact 类型对齐，转换放在 probe 侧并保精确残余条件；MySQL 计划断言未独立执行。

[#18194](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18194.md) 已合入：wake owner 证书和 grant，不新建 ma_turn；按原输入/审批修订唤醒并保 cleanup 边界。

[#18211](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18211.md) 仅测试合入：从索引名提升到实际复合键使用列，增加取消证据规模场景。

[#18236](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18236.md) 已合入：owner限定、Hook结果digest只读恢复、MCP原目录/输入核对及bare-load保护；非任意Hooks/MCP放行。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 当前open：状态/boot/model/定义投影改命名值，保wire/digest与动态扩展，不是schema迁移。

当前资格不再沿用旧日期段的图片/lineage/wake/Hooks/MCP一概拒绝：原输入、保存计划、owner、Hook结果和MCP原目录仍逐项校验。wake owner无SQL Turn，background staged wake保原证书并使其到期；command-step wake、activation Hook owner等仍拒绝。action-parking默认关闭且要求wake-dispatch，MCP还需可保留连接；不等于部署已开启。

main V1仍48业务表，新增wake_seal_parked_owner并对齐resource/artifact文本连接；无数字storage reader协商，开发catalog重建而非升级。闭合JSON候选未改DDL或持久wire。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## W47 周更：Action parking 最终实现，2026-11-23

main `d4b28087f457`，本节为周一上午独立周更快照，取代此前日更中的重叠状态与代码边界；旧日期记录保留。

[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 已合入最终版（+2627/-129，48文件）：持久可恢复审批/提问等待在原 prompt 文本、唯一根输入、无 Hooks/MCP/command-step 等资格下冻结，resolution 计数和 polling 竞争拒绝走可逆回滚。seal 固定 prompt/较早到期与可选 approval revision；staged wake 事务会清停靠字段，普通 park CAS 释放派发租约而保 RUNNING Turn及Runtime成员资格。审批/规则变更仅凭完整证书且唯一活工作豁免对应 busy gate；Public/WebShell 隐藏内部停靠 errorCode，恢复视图仍为 turn_active，不因证书已清而报 ready。默认 action-parking.enabled=false，开启仍要求 wake-dispatch。

[#18058](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md) 仍是当前 open diff（+8104/-6140，399文件），不能作为 main 能力承诺。最新候选已重基到 Phase4 main，actorScopeRef 与侧查询 actor_scope_ref/active_slot 为550字节；Runtime scope/request 在构造准入计算具名预算，Hook闭合记录与抽取后的child正文完整性校验保留。canonical refs 仍二进制存储，child-run256与operation镜像128双门禁、stage hash仍在；不是全库身份契约已兼容或收敛。

main V1仍48业务表、无数字storage reader协商，已包含3个Action停靠列；同表数不证明候选列/索引/编码兼容，开发catalog重建而无升级链。本次仅文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## Phase 3b 已合入、Action parking 与身份迁移候选，2026-11-23

main `ad61a4f41030`：[#17953](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 已合入最终版（+10394/-180，75文件）：worker后台捕获、单拉取者staging和先attach后drain已在 main，runtime-observation默认关闭且后台挂起还要求wakeDispatch等原能力。段128KiB、每页最多256描述、逐段revision，512KiB请求/8MiB outbox；有界stage、资源原子持久及提交后ack仍需真实故障/容量验收，不保留早期候选一段一页或独立协议标签口径。

[#18041](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18041.md) 已合入：删死列/重复索引，Action 决策按原 scope_key 查询，保已有 receipt 唯一约束及 Harness placement 歧义拒绝。

[#18047](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18047.md) 仅设计合入：冻结可恢复 waiter、seal 证书、Turn CAS/解除停靠与原 G3 恢复；运行时代码另见 open #18115。

[#18048](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18048.md) 已合入：新资源/pack/output key 改可读身份与 slot，已有对象继续按 SQL 保存的 object_key 读取，不迁移旧对象。

[#18058](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md) 当前 open：按类别收紧身份准入并改部分 VARCHAR，跨表协调键用有界可逆 ASCII refs；仍有二进制列及 stage hash，不是全库完成。

[#18110](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18110.md) 已合入：资源 publish 先核单路径段，stop 先做 tenant 持久预检再 adopt，测试用 close 后惰性等待最终写链。

[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 当前 open：WeakMap 注册/冻结 waiter、带 prompt/expiry/revision 的 seal、Turn CAS 和事务解除停靠；默认关闭且要求 wake dispatch。

[#18118](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18118.md) 已合入：K8s 分发/脚本及旧验收资源冷归档，删除 hosted-csi Session 链；保活跃 managed-csi worker 协议，旧 prepare 字段显式拒绝。

当前 main V1 为48业务表、无数字reader协商；Action parking及完整身份迁移候选不是 main 承诺。旧日期段保留，重叠状态、列/索引、路径及阶段边界以本节为准，PR 按 createdAt 固定归属周。本次仅静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## 同行键清理、被动唤醒与后台观测候选，2026-11-22

main `14b52c7e1606`：[#17927](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17927.md) 已合入最终版（+839/-99，27文件）：guard 为 VARCHAR96/0900_bin，保参数化 SQL 与原锁域；最终另删 memory_store/package/settings 重复键，后续同行 scope 迁移由18019完成，不是全库 VARCHAR 转换。

[#17953](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 当前 open：worker 捕获/outbox、Broker 单拉取者 staging、先 attach 后 drain 和后台 seal 候选；main 无第48表及3b接线。

[#17954](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17954.md) 已合入：共享 wake eligibility 谓词逐条件回归，原 stamp/recovery 断言复用到两个 MySqlIT；非本次执行证明。

[#17955](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17955.md) 已合入：transport 改 recoverForWake，去 ALREADY_ATTACHED；NOT_DUE 和失败后 live-writer 复核保留。

[#17958](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17958.md) 已合入：逻辑 alias 保 alias_key，物理 owner 保 storage_key；删重复列/唯一键并同步注册、迁移和 admission。

[#17959](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17959.md) 已合入：getter 去重入锁、callback setter 保锁，placements 用单 monitor；空 legacy guard 改调原 SQL 锁。

[#17960](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17960.md) 仅设计合入：修正74/128与73/256身份预算，保 receipt 生成身份，区分同行冗余键和跨表原子簇。

[#17961](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17961.md) 已合入：adopt/client/close 统一 clientLock，map 清理与旧 client close 留锁外；非 SDK wire/发行变更。

[#18019](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18019.md) 已合入：同行 hash 改原业务键、保 VARBINARY/登记标记/跨表与生成身份，前缀仅非唯一索引；不是全库去哈希。

当前 main 仍47业务表、无数字reader协商；原3a到期仍active的描述已由 transport passive 修正取代。3b仅 open 候选，不把设计或测试定义当已部署能力。

本次仅核完整 diff/文件、源码与测试定义并静态审计，未运行产品、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期段，重叠状态、键路径与方案以本节为准，createdAt 周归属不变。

## 版本事实、wake戳与恢复收敛，2026-11-21

main `0ca8266fff86`：[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md)已合入最终+5800/-724、73文件：保SQL/GC/未知PUT债务边界，最终撤回PUBLIC Session的channel scope-key join，发现SQL移ChildResultRelayQueries；后续正文回收见17907。原规模不计后续PR。

[#17864](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17864.md) 数字storage-reader头/字段/bean已删除；has_activity_diagnostics单调事实保restore重建。新header省minimumReader、显式旧字段仍验证；Action普通v3/批量question v4。V1仍47表、重建开发catalog，不是reader5继续协商或旧状态兼容。

[#17869](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17869.md) 原3a的独立dispatcher/四态proof/不入缓存路线由seal-time wake stamp替代，后续17908有代码；本 PR 仅为设计交付，不把历史H2复现当MySQL验收。

[#17871](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17871.md) ordinary files用lifecycle2，external-files保1；SSH/pool按feature/profile/isolation与配置准入child，root才launch。已受理SSH attach/background面依持久publicChildAgentsVersion，新建开关关闭不剥离既有面。

[#17907](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17907.md) 正文回收撤ACTIVE-only，以coverage/PUT闭合及原锁证明推进SEALED包退出32项窗口；pristine/header/original receipt读SQL空正文时从pack按原revision/digest/length回读。

[#17908](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17908.md) 默认wake-dispatch.enabled=false，acquire/renew grant广告后才放行未来未尝试wake。正常seal认证精确revision，acquire清戳；现有兜底到期跳proof后被动load，无戳保旧证明。transport未来/空pending给NOT_DUE，到期仍原activateForWake；不新增dispatcher。

[#17912](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17912.md) 独立3b仍仅提案：worker捕获/Monitor策略/有序outbox，Broker现有租约下拉取stage，先attach后drain、稳定record水位幂等及仅排空终态wake。取代父设计持久worker授权/三方交接；stage原始字节不先于journal提交删，无3b运行时接线。

[#17927](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17927.md) 当前open只把ma_tenant_guard两domain改VARCHAR96/0900_bin可读scope，仍参数化插入/锁与timeout；全库去哈希只是计划，不能作为main能力承诺。

[#17932](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17932.md) passive遇精确runtime_broker_runtime_lost后只读原账本；全部pending abandoned才结算，混合/未知/无pending仍原拒绝，不acquire替代owner或execute。

[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md)、[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md)、[#17805](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17805.md) 的原设计/Phase1边界保留；当前状态由后续seal戳与native-terminal代码扩展，不再一律要求所有pending notBefore常驻，也不把所有ready概括为SEALED。

本次仅核完整diff/文件、源码与测试定义并做静态审计；未运行产品、构建、CI、MySQL、Hosted、OSS、性能、provider或浏览器验收。保留旧日期段，重叠状态/路径/reader与方案以本节为准，不移动createdAt周归属。

## MCP挂起保活与SQL候选，2026-11-20

main `41f98a638dc4`：[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) Phase 1 已合入 main：idle10分钟、最多10% jitter、8冷开、30秒工作等待与5次teardown；首次teardown后不可回滚，停续租/activation release/seal后stopLocal。自动清gate的租约+请求超时+margin推导仍需真实迟到请求证据；SEALED或缓存缺失单项不证明ready。[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 原设计范围不变，后续实现不回填成本设计已验收。

[#17749](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17749.md) 已合入可选 MCP parking：`HostedMcpSession:suspend/park` 仅保settled/active原owner，重开 acquire→status→revalidate，HTTP5秒ping（-32601可接受），替代落定后退役旧配置。`RuntimeBrokerService:mcpParkable/reclaimParkedMcp` 只在回收job装配时广告，排除external；mount claim防后继被释放。默认mcp-parking.enabled=false、idle30分钟、scan1分钟、batch100（1至1000）；维护busy只加速下一趟，仍核SEALED。worker原16连接quota仅选其他owner闲300秒且无pending的最旧连接。pending配置/操作仍阻挂起，client-files按active判断；park保留存储成员资格，不是跨主机连接恢复。

[#17805](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17805.md) 仅双语Phase 3设计合入：3a提议head到期提示、四态proof、完整仅未来证明不占缓存、已知且到期扫描和一律被动recoverForWake；ready/seal要冷态可重导的逐输入未尝试证明。3b独立后续要求原始字节staging、已接收/已持久位置、幂等重传、稳定身份/代际授权及只探测后台hold。两能力门/常量均非当前配置；pending notBefore与活后台仍阻挂起，无第二journal writer，性能比例尚未实测。

[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md) 当前 open diff，不能作为 main 能力承诺：canonical键/窄投影/EXISTS、UNION两臂先有序LIMIT、请求内授权去重与32事务聚合，保原鉴权/预算；automation的is_run_terminal由projection与root锁下结算维护，active计数单SQL、blocking候选keyset。退役直接enqueue/撤queued，补偿按32源id固定轮次且活行也推进。pack新增PUT闭合/active range键，十分钟过期只退役，未知PUT保删除债务；对象IO在短事务外，同长摘要见证闭合后才收对象与精确SQL身份，Session GC等pack债务。不是纯索引改动，也不是实测容量承诺。

当前main V1重数47业务表/reader5（后续含ma_pr_watch_binding）；SQL候选也47表/reader5但列、索引与pack唯一键不同。既有46表日期段是历史；按baseline策略重建开发catalog，不新增升级链，也不据相同reader认定兼容。

本次只核diff、完整文件、源码与测试定义，未运行产品、CI、MySQL、Hosted、OSS、provider、浏览器或性能验收。下方日期段保留历史；重叠状态、表数与路径以本节为准，不移动createdAt归属周。

## 恢复前置与默认 Skills，2026-11-19

main `164bb1eb58bb`：[#17680](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17680.md) 已合入：epoch-less 恢复的 ready park 明确 continue，守 lease/水位并阻塞 workflow 重跑。 `HarnessCoordinator:runClaimed` 只对 continuation-ready 调原 checkpoint/activation 的 continue，再记新水位；Action park 不自动 continue，workflow 未知执行仍阻塞。

[#17681](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17681.md) 已合入：SDK 退役精确引用通知与两缓存清理，暂态分类和等待老化保错误码。 `HostedHarnessClient:onAttachmentRetirement` 仅通知精确引用，connector 按对象身份清两类缓存/marker；generation/pool 等待以当前阶段 max(1,budget)×4 的无进展计数老化，不是墙钟 deadline。closing/open_busy 与 teardown_blocked 分开，SDK 合入不等于已发行。

[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) 当前 open diff：idle gate/非终态 teardown/冷开、候选租约界自动清理与 durable recovery view；未在 main。 不能作为 main 能力承诺。候选 `hosted-session-suspension.ts` 有独立 gate、10分钟/10% jitter/8冷开/30秒等待/5次 teardown 参数；首次 teardown 后不回滚，按步骤非终态释放、停续租、seal 后才 stopLocal。cap 后清 gate 依赖 Session 租约+默认30秒请求超时+10秒 margin 的假设，真实迟到请求/旧资源义务尚未验证。候选 recovery view 要求 SEALED、released、activation/wake revision 同 journal 且无 durable work，不能只看缓存或 sealed。

本次只核 diff、完整文件、源码和测试定义，未运行产品、CI、数据库、Hosted、业务 provider 或浏览器验收。保留后续旧日期段；重叠状态/路径以上述新快照为准，不改变创建周。

## 最终恢复、模型接入与设计边界，2026-11-18

main `b3291cb932b9`：[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 已入 main；Kubernetes/CSI Java 冷归档不接活动 reactor/CI，唯一 V1 仍 46 表/reader 5，不证明旧 catalog 兼容。

[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅 `stack/17247-external-content-base` 功能分支 merged，未在 main，不能作为 main 能力承诺；默认关闭 content-only 受原 actor/writer/config/lineage 约束。

[#17457](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17457.md) 已入 main；warm 等待后再 load/submit，取消/失租不取消共享 warm，续租接线由本次 helper 统一。

[#17459](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) 已入 main；精确 append records 按 landed/absent/unknown 结算，250ms 重读、30秒预算后额外读，absent 只原字节复投；最终增加 activation 分配 epoch 前先 settle。

[#17480](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 已入 main；共享 Workspace 按完整 request slot 找原 READY owner，保 scope/generation/drain，不 provision 替代者。

[#17508](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17508.md) 已合入：实例内 dispatchOnce 与可关闭续租句柄，SQL fencing 仍由调用方负责。 `LeaseRenewalRunner:dispatchOnce/startFixedDelay/startFixedRate` 保提交失败清 key、sticky 失租与原节奏，不构成分布式 exactly-once。

[#17509](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17509.md) 已合入：结构化 tokenizer 共用 splitter，保 catalog 严格拒绝；非 schema 升级。 `ManagedSchemaDdlParser:splitStatements/parse` 感知引号/注释/括号；不支持语法拒绝，无新迁移。

[#17521](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17521.md) 已合入：coded404 按引用清缓存，准入单次恢复/pool 重选，Turn 重入绑定与快照。 只重试 404 hosted_session_not_found；不重放 stop/cancel 等操作，不省略 lease/snapshot/watermark。

[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 仅设计文档合入：提出 idle suspension/失败 gate 与四阶段边界，未启运行时能力。 十分钟/八个冷开与后续 Runtime owner、wake、parked approvals 均非已接受默认或能力；首次 teardown 后未知结果保 gate/原证据，不能复活半关闭对象。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、Hosted、浏览器、真实 provider 或平台验收。下方日期段保留历史；重叠状态、路径与边界以本节为准，不移动 PR 创建周。

## 归档、外部内容与恢复候选，2026-11-17

main `1e455fd68a26`：[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 把专属 Kubernetes/CSI 实现移冷归档，通用 canonical/JSON/引用校验改由 ManagedCheckpointHistory/RuntimeToolMeasurements 承担；归档类不再参加活动 reactor。[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅功能分支的 content-only root/bundle 与持久父子 lineage 保留 SQL/actor/config authority，不引入任意扩展执行。[#17457](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17457.md) 在原 Turn dispatch lease 下等待 warm，再 load/submit，取消/失租不取消共享 warm。

[#17459](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) journal 原字节复投结算和 [#17480](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 共享 scope 原 slot 查询仍仅当前 open diff，不能作为 main 能力承诺；前者依赖原幂等字节身份，后者不 acquire/provision 新 owner。

本次只核源码、diff、完整文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方日期段保留历史；重叠的状态、路径与配置边界以本节为准，旧周 PR 不按后续合入时间移动。

#17450 的 merge 目标为 `stack/17247-external-content-base`，不是 main；本节有关 content child 的说明仅为功能分支观察，不能作为 main 能力承诺。

## W46 完整周复核，2026-11-16

main `516e963f7a40`：[#16788](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16788.md) 的共享 publisher mode/worker route plan 仍是路由组合依据。合入时 v1 仅 owned/provider 的枚举不再完整：当前 terminal capability 会增加 terminal control route，v2 以 isMeasuredWorkspaceCapability 判断测量工具，并把已挂载的共享 publication 通道同步列入 allowlist。仍需区分路由可达性、token/attestation 与操作授权；这些后续主干扩展不计入该 PR 的七文件规模，也未在本次执行真实 worker 验收。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、OSS、浏览器或平台验收；下方带日期内容保留历史，重叠口径以本节为准。

## 锁与收敛边界，2026-11-14

main `7fab512f79d9`：[#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md) pack-aware 读取与维护接线已合入；[#17072](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17072.md) binding control 依赖启动 catalog 校验，一次锁读决定 pin/完整证据，root 消失或残留 marker 仍拒绝。[#17074](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17074.md) 仅同步 rename 去不再需要的 tenant guard，其他 lifecycle/placement 顺序不自动放宽。

[#17073](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17073.md) 明确 operation 是 claim authority、head 是 protocol 1/2 镜像，Broker 现仍共享锁 head；去镜像须 operation-before-head、全部 writer/drain CASE 配套及 MySQL races，不是文档已实现。[#17075](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17075.md) 唯一 ManagedSchema 初始化入口保 catalog 拒绝。[#17139](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17139.md) 设计的 Public API 吸收交互能力、模块/Settings 等收敛仍待实施，双 HTTP server 与多代协议仍在，不能从设计 merged 推导它们已合并。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/仓外宿主或平台验收。下方日期段保留历史，重叠状态、表数、锁/读取和分发边界以本节为准。

## CSI、pack 与同步标题边界，2026-11-13

main `19c6af15b730`：[#16983](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16983.md) 把 pack 的副本 builder 身份和十分钟 BUILDING 租约纳入持久发布协议：活跃异主不抢删，BUILDING→VERIFIED、水位 CAS、VERIFIED→PUBLISHED 各恰一行。它只解决发布并发，不能推导所有 CSI 消费者可读已清空正文。

[#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md) 当前 open diff 把 pack resolver 沿 CSI admission/retirement、activation lease 与 repository 构造链共享，inline 同样核长度/sha；缺失或损坏 fail closed，尚不能作为 main 能力承诺。[#16953](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) InMemory 三 repository 退役已合入，fixture 复用真实 JDBC/schema，不再是未合入候选；H2 仍不是线上持久恢复资格。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方旧日期内容保留历史；重叠的状态、预算、路径与实现边界以本节为准。

## 主干存储与生命周期边界，2026-11-12

main `3c0140f98c26`：[#16840](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16840.md) 已将 Tool Publication 收敛为持久异步受理，不再有模式 header/config/SQL execution_mode；PENDING 202 不代表 receipt 已成功。[#16868](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16868.md) 已有原对象适配器上的资源外置/pack 及集中正文解析；pack 发布事务负责 catalog、manifest 和 head watermark，资源上传仍不能概括成全程事务外 IO。

[#16922](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16922.md) 公共 RuntimeBrokerService 委托 BindingRenewal、RuntimeSessionRelease、RuntimeDrainCoordinator；RuntimeObservation.matchesRuntime 只比身份，READY attestation 仍独立。[#16936](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16936.md) 已合入 RuntimeAdmissionFences，保调用者 Connection/事务和锁；[#16953](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) 当前 open diff 才删除 InMemory 三实现并迁 JDBC/H2 fixture，后者不能作为 main 能力承诺。[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用 SPI/冷归档同样仍 open，不等于主干 pack。

本次只核代码、diff、文件和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台故障验收。下方旧日期内容保留历史；与本节重叠的状态、schema、已删除路径和实现边界以本节为准。

## 实现名称、路由同源与冷归档候选，2026-11-11

main `74b8cde46612` 的 [#16759](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16759.md) 将 23 个 JDBC 实现与同名 repository 接口分离，现行 `JdbcManagedSessionStore`、`JdbcWorkspaceExecutionStore` 保原 SQL/锁/事务；`ToolPublicationArtifactReader` 为非 JDBC 适配器，verification 锁签名与 SQL owner 路径同步，不是取消约束。

[#16788](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16788.md) 已合入 `resolveManagedShellPublisherMode` 与 `resolveManagedRuntimeWorkerRoutePlan`：context mount 和外层 route gate 消费同源模式/plan，publication 计入 capture publisher；resident 不隐式造 remote publisher/install。boot v1 保 owned/provider，v2 按真实配置组合测量/扩展/CSI/SSH/result，路由可达仍不替代 attestation/owner/generation。[#16828](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16828.md) 已合入 Activation 字段复制（installRef 仍 deepCopy）、预编译单 matcher lookup、三 provisioner 200–2000 ms 退避，保原身份/deadline/中断，未测吞吐或 Ready 延迟。

[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 当前 open diff，不能作为 main 能力承诺：不可变对象 SPI 的 identity/guard、有界读取与精确删除由 provider 兑现；SQL resource/operation/manifest 持权威，外部 IO 不持长事务，UNKNOWN 不盲 PUT。冷归档只选满足关闭、PUBLIC、SEALED/READY、activation released、至少 7 天/32 MiB 及无活读执行恢复的 Session，排除 CSI guard/recovery-protected；归档和驱逐分开，补热核 digest/链/revision/generation/epoch 后才恢复 HOT。主干 reader 5，候选 reader 6，均唯一 V1/42 表；冷存储不是备份或在线 migration。

本次仅静态验证引用和代码事实，未运行产品、数据库、插件、CI 或平台故障测试；下方旧日期的表数/reader/实现路径保留历史，与本节重叠者以本节为准。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 模型/context 与 [#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) activity 已合入，main reader floor 4/CSI /3；[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 已改目标最新 main，但 Tool v4/floor 5 仍 open。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭，[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍只合入旧功能分支。原资源、DOMAIN 投影和 fenced writer 有界恢复保持，query 不重放。main floor 4 不等于候选 Tool v4/floor 5，也不把分支合入或静态断言当作平台兼容验收。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 模型与活动投影仍待独立切片，2026-11-09

main `9da77be628da`：[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭未合入；[#16640](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 主干只被动查既有资源/task 投影，不新增诊断 event/floor。[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 当前 open diff 以原 usage/maintenance carrier 和 snapshotRevision 持久模型/context，[#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) 当前 open diff 依赖它并以 assistant UUID+ordinal 的原 invocation、typed evidence 与贡献替换持久 activity。[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍旧功能分支 merged；[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 当前 open diff 对超大外部 outcome 在 fence 内不取远端正文，记录 receipt_outcome_not_inline 并绑定原 receipt，测量匹配原引用而非重派发。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## 源码复用与未合主干诊断投影，2026-11-08

main `a32684604a12`：[#16485](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16485.md) 共享 key/摘要但保原 canonical bytes，[#16486](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16486.md) 共用 statement/专用 mapper，不改资源/journal/head 原子性。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 当前 open diff 沿 main/hook/maintenance carrier 提交有界统计/上下文，以 snapshotRevision 防回退；[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) activity evidence 与 SQL 投影只在该功能分支合并，原 assistant 出现身份/intent/receipt 关联和贡献替换不成为第二执行 authority。[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 当前 open diff 在同投影接 tool.measured，先持久冻结测量再交付/ACK，不授权重派发。不把三个候选 reader floor 3/4/5 写成 main 存储事实。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## native 快照 writer 去 guard，2026-11-07

main `45cde869985a`：[#16410](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16410.md) 只调整 JournalWriterLifecycle:lockSnapshotWriter 的普通 writer 检查：不先持 placement/publication guard，原 root/head、expected head 与资源读 lease 仍在。snapshot build 到 root 前只持本次新行，不能改为 root-first 长事务而堵住嵌套 read lease；CSI continuation 保原围栏。此前普通 publication/物理检查去锁不因此扩成回收或所有 profile 无锁。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实模型或平台测试；下方带日期内容保留历史口径。

## 发布、回收与读 lease，2026-11-06

main `11f6163f0fd7`：[#16335](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16335.md) 把普通 reserve/producer/admission、结果投影、read lease 建立和 quarantine 从 publication tenant guard 下分离，仍 root→head→publication/operation；lease 续租只锁原 Session root、核 retirement generation/expiry，不锁 head；private Session 拒绝、原租约/回收互斥保留，tenant bytes/active-captures 可短暂超量。[#16354](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16354.md) 仅同源原生、非 CSI/Resident 的匹配 session/workspace binding 以 root-first 代 placement：workspace binding 共享行锁，session binding 独立当前读且所有 READY 退出写者保 root；receipt 不携 hosted.cleanup。[#16370](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16370.md) 普通 journal/inline/placement-free writer 不锁物理 alias/owner，receipt 仍走共同 commit，不新增请求 bypass。普通 snapshot 不替代离线维护停 writer，也不扩大 cleanup/CSI/authority；资源/journal/head 保原子写，afterCommit 通知保原顺序。

本次仅核文档与源码证据，未运行 Java、MySQL、Hosted、SSH/CSI、浏览器、压力或 CI 测试；下方带日期内容为历史快照。

## 普通输出与 cleanup 分流，2026-11-05

main `624d10532ab8` 已由 [#16256](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16256.md)/[#16268](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16268.md) 将普通 journal/inline 工具结果发布按原 Session root 排队，保持资源、引用、journal/head 原事务和 afterCommit。缺失资源先普通 probe、唯一键插入仲裁，已有资源锁定重验；同 ID 异内容或已回收资源不复活。普通 storage 准入共享当前读让不相干 Session 共存，维护写入仍等待读者；lifecycle/CSI 保原额外围栏。

[#16275](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16275.md) 的 hosted.cleanup lane 特殊保有界 placement→Session 的 retention 顺序，未确认引用锁定核原 binding 全身份，缺失/错 generation/跨 scope 返回冲突并回滚，confirmed 不要求已经清掉的 binding 仍存在。输出 collector tick 移除冗余 monitor，不等于跨实例取消原 SQL claim。源码证据不证明 MySQL gap-lock、清理进程或真实 Hosted 资格；本次未执行测试，下方日期段为历史。

## Store 分片保持原权威，2026-11-04

main `da42e5714ad0` 已合入 [#16090](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16090.md) 十个 Agent/八个 Journal 分片，普通 final 无环对象不持 facade、不另开 Spring 事务。公开入口/事务属性仍在两个 Store facade；资源、派生记录、原 journal/head 写入及 afterCommit 通知顺序不变，native owner 读取的准入/lease/重验不省略。[#16142](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16142.md) 只归一公开默认值、移除内部重复重载和 ItemRow，消息页仍选成员后读正文、结果不可变。

已合入 [#16143](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16143.md) 将唯一 V1/38 表改为自增 id/业务 UNIQUE、is_ 标志、idx_/uk_ 和无 FK，SQL/Projection/CSI inventory 同步；catalog 校验自增、signedness、索引前缀、禁止 FK，DDL 前核 global/session 严格 SQL 模式。物理 id 不替代 journal/恢复身份；去 FK 后不能再依赖数据库外键保证资源引用完整性，无旧 catalog 迁移。已合入 [#16139](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16139.md) 仅在同源真实事务复用原锁，用执行 SQL/事务轨迹和入口/SQL 所有者清单替代静态控制流推断；未执行分支不能据此证明。本次未跑源码、数据库、Hosted 或平台门禁；下方为历史口径。

## 已合入公共快照删除与关闭查询方案，2026-11-02

main `dd020ddfcc25` 唯一 V1 为 38 业务表：[#15870](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15870.md) 已删公共 ma_snapshot/SNAPSHOT owner/page metadata，保 NATIVE_SNAPSHOT/JOURNAL/工具捕获/制品和 message-parts 读 lease/原引用回收；projection coverage 支撑 replay floor，受活跃 Turn 限制、自动推进仍 opt-in，不物理删事件。[#15871](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15871.md) 已将 DDL/CSI inventory 移 persistence/contracts 分工，不新增表或 migration。下方带日期公共快照布局为历史，native 恢复边界仍保留。

[#15696](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15696.md) 已关闭未合入，关闭前 head `194469a54723` 基于旧目录/含公共 snapshot 的 41 表方案，不是最新 38 表直接加两表。历史设计以 generation-qualified history state/fact 与 canonical commit 同事务写，旧数据每批至多 100 事务连续 backfill，256 hash bucket 计数及原 locator/ordinal/digest 证实答案；repair CAS 换派生代、旧行分批清理，不修写 canonical 损坏。文件侧 64 KiB trie/目录摘要和共享 2,048 项/4 MiB cache、逐事务流式恢复仍未成为 main 完整历史能力，关闭不证明目标完成。

[#15745](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15745.md) 的 ma_session_worktree 仍在；原 Session/create receipt/冻结 commit/target 原子准入，completion identity/whole-storage hold 保身份，共享导入 marker 在服务 stateDirectory，不授权独占 fence/migration/rewind。[#15729](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15729.md) 正常平台回收保原 plan/baseline/receipt/claim，resident 奇偶 revision 仅同租户保数据复用，Pod 消失不授权释放。

[#15813](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15813.md) 原 activation lease 两列与 head expiry 单调更新，journal bytes/revision/sequence/digest 不变、未知先同序号结算；[#15839](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15839.md) 的固定前缀原事务 recent/lookup 不新增派生表，其公共签名快照读取已被 #15870 替代。本次未运行源码、MySQL、规模或真实 CSI，相同 V1 不证明旧 writer/catalog 兼容。

## 原 journal、快照与上传占用，2026-10-27

main `ca9d5f7ffab9` 的 [#15566](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15566.md) 是 journal 校验的派生 terminal index：lazy fsync/hard-link 发布、同原 bytes 读取，缺失重建而冲突拒绝；终态 mutation 不依赖索引，不做 eviction。[#15569](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15569.md) 的 native snapshot 则保存原 committed prefix 页/manifest/census，用 NATIVE_SNAPSHOT pins 固定原资源；普通资源路径拒保留 snapshot kinds，退休后才有界收集 pins。[#15599](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15599.md) 将该存储接到 HTTP prefix+tail reader，重验原 writer/head/页链/依赖，不把公共消息 snapshot 当执行权威。两份最终 diff 有重叠，不能累计为两套实现。

[#15626](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15626.md) 本地格式独立：认证 sealed resume 才一次发布原 bytes 的 ≤16 MiB 事务边界页和资源 manifest，随后替换为原 owner 前缀/reader2 header/base/tail。format2 lock、物理 offset、原 UUID/sequence/digest 均保留；未知替换不释放，schema 声明外的 opaque JSON 不猜依赖。仍读取完整逻辑 prefix，不是常量状态或 GC。

[#15586](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15586.md) 上传复用 ma_operation 的 WORKSPACE_UPLOAD 与原 physical holder，冻结原 scope/actor/目标/sha256；新请求一次传 bytes，未知只 status-only，终态原子清自己的 holder。NATIVE_SNAPSHOT owner 与 WORKSPACE_UPLOAD 仅扩唯一 V1 CHECK，当前仍 38 业务表；新开发 catalog 重建，旧 writer 不能凭相同版本混跑。本次未执行源码、MySQL、跨进程或文件系统故障门禁，以上能力不授权删除原 journal/资源或重放未知执行。

## 当前 38 表与固定扩展包，2026-10-26 周更

main `49569f16a5a3` 包含 [#15449](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md)：在唯一 V1 增 ma_user_message_queue、ma_user_message、ma_user_message_command，使队列切片合计 35 表，不是 V2 迁移。原 actor/key/摘要 receipt、context/sequence/revision、原 Turn/prompt 和暂停状态均耐久；先锁 Session 回读已提交命令，close 后原键可重放但拒新修改。blocked 丢弃保留已认领 revision/Turn，原已验证 journal user message.committed 的迟到消费回执仍可结算 withdrawn，不把未知输入再开新 Turn。

[#15490](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15490.md) 已以 head `099f5f46621d`、merge `41ce46af24c0` 合入，再增 package/settings/operation 三表，当前 main 共 38 表，发布/执行默认关闭。原 archive bytes 在耐久存储验摘要/fsync后才能提交 PUBLISHED；settings 原 scope/revision 加密，公开只回键名，发布/settings 的原 operation 固定摘要。Session pin 和 effective bundle 沿唯一 config_install domain 保存两端 ACK/原 Runtime/代数，committed 后未知保持屏障，补偿用新 revision。不能把 Runtime cache、同表数或 schemaVersion=1 当混版本兼容；新基线仍重建开发目录，本次未运行 MySQL/跨进程门禁。

## 规则与队列历史快照，2026-10-25

main `395c7a820a47` 保持唯一 V1/32 表。[#15448](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15448.md) 在 ma_session/ma_turn 加 permission_rules_json、8192 bytes/正 revision CHECK 与 auto 模式，原 receipt/CAS/Turn 准入同事务，原快照不被规则编辑改写；Action options 的 requiresHumanDecision 只允许 true，恢复保留人工下限。当前开发 catalog 重建、整套 writer 匹配升级，不新增 V2 migration。

[#15255](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15255.md) placement/release 现已合入；ma_session 原 instance/boot/epoch 与 writer/head/activation 同源，seal/release record/resource 原子保存后才允许脱离，仍非物理 Runtime/卷释放。

[#15449](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 在该快照时为 open，现已 merged，三队列表已进入 main；35 表是扩展包合入前的队列基线。保存 actor+key 摘要、sequence/revision/context、原 Turn/prompt 和 paused；原 writer claim 与已提交 message.committed 消费分开，失响应沿同原身份读回。context 漂移/未消费原 claimed 进入 blocked，失败/取消暂停，普通新 submit 不可越过队列。最终迟到回执处理以上文为准，新表保留/GC 与跨进程组合仍待验收，本次没有运行源码/MySQL。

## 唯一 V1 基线与强协议，2026-10-24

main `eeb853048aa3` 已合入 [#15263](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15263.md)：ManagedSchema.ddl 只读 V1__managed_schema.sql，schemaVersion=1，V2–V17 有效列/索引/CHECK 折叠进 V1，仍 32 业务表。已填充 catalog 必须精确校验，history-only 拒绝；首个正式版本前只维护新基线，开发库重建，不再保留版本化升级链或 backfill witness。下方 V11–V17、逐版本 cutover/witness 均是原 PR 历史，不是当前 migration 命令；不能 repair history 让旧目录看似兼容。

统一持久 submit/cancel 的原 operationId/admissionStage/deliveryState，移除 admission profile/旧字段别名。checkpoint 必须显式含 agentWait/commandWait/commandLock（null 也写），authority 必须持 journal handle；旧 writer 不能混跑。工具发布必须原 journal head revision/activation/租约授权，不再 legacy walk/backfill；O3 backfill 列移除不等于删除原 GC/read lease/retention 证据。

[#15255](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15255.md) 现已 merged，在 V1 的 ma_session 增 instance/boot/placementEpoch/state 与 owner 索引，仍 32 表，已进入 main 当前 catalog。分配/接管/释放事务绑定原 head/activation/epoch，原 release record/resource 与 seal 同事务才允许脱离，发现结果不能代替持久 owner。本次未运行源码、MySQL 或 Kubernetes 门禁。

## W43 先前快照存储基线，2026-10-23 (历史对照)

[#15094](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15094.md) 将 managed-checkpoint 根/ref/native readback 对齐 1 MiB；普通资源 64 KiB、input 8 MiB、Skills 2 MiB、model-request 32 MiB 独立。[#15170](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15170.md) managed-checkpoint-paged/1 保持逻辑 v1，已 settled+consumed 连续前缀按 32 项归档，页≤48 KiB、链≤4096 页/64 MiB，根≤1 MiB；未结算不归档。页先发布、journal 确认后才推进 cache，旧页必须有同 scope/digest 且 revision≤ceiling 的已提交 JOURNAL 引用。全链 hydrate 不是常数内存，无新 GC 或 DDL。

[#15104](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15104.md) V16 只扩 CONTEXT_COMPRESSION operation kind；history_maintenance 保存 frozen input/pin、candidate、Hook 与最终 context.compacted/summary ref，公开 transcript/原 journal 不删。[#15171](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15171.md) V17 仅增 ma_session.public_child_agents_version 默认 0/约束 0..1，旧会话不 retro-enable，仍 32 业务表；原 childRun input 引用保存 publicLaunch/Skills，取消 fence 先于 abort。

[#15119](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15119.md) 无新表：config_install 的 hosted-mcp-settings 保存 revision+1/previousRecordRef/完整原命令，32 个选择/16 enabled，先持久选择再物理连接变化。原 catalog/operation/结果引用保留。[#15131](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15131.md) recovery readiness 以连续原 journal/稳定 head/同一 committedSequence 证明，不能因无 SQL Turn 或已终态删 cleanup 债务。[#15100](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15100.md) 阅读导出复用不可变 snapshot/lease，固定 watermark 并拒绝分页漂移，非数据库备份。

[#15200](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15200.md) 仅测试/CI：mysql-integration 默认 1 fork，CI 两 fork 各用独立 server，而不是同 server 分 schema；packet≥128 MiB，URL 在 launcher 早期路由，始终清两个 owned 容器。

main `c61044fae46c` 为 canonical V1–V17、32 业务表。[#14603](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14603.md) 的 V11 只扩 ma_session_head：wake_pending/wake_head_revision/wake_retry_at、生成 wake_scan_pending 及索引；提交 wake 与提示同事务，完整同 revision 证明才能清提示。扫描按 Session→head 锁序，公共失租/未压缩资格和持久退避不替代工具终态证明；V10/witness 10 的下方段落是 W42 基线。

[#14628](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14628.md) 按资源 kind 保留 managed-input 8 MiB、hosted-model-request 32 MiB、checkpoint 1 MiB、其它普通 inline 64 KiB；Java inline transaction 40 MiB、恢复快照总计 128 MiB，仅内部 commit DTO 放宽对应 JSON 字符串。完整附件输入仍含文本/base64 开销，恢复读取原 accepted 字节。[#14710](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14710.md) 将 SQL 聚合移到 managedagent.persistence，保留包内锁/事务与同一 Maven/部署，不改 DDL/OpenAPI 资源。

[#14698](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14698.md) 的 V12 已合入，在原 ma_operation 加阶段/版本/frozen/cut/receipt 及唯一目标约束；当前升级仍须先验证 canonical catalog。库存 4096 行/32 MiB、schema drift/引用闭包均为拒绝边界。旧 DATETIME catalog 仍需新库或独立迁移，不能 repair 绕过验证。本次仅独立核对 diff、changed files、关键调用与主干，未运行源码、浏览器、真实 MySQL/OSS/CSI/SSH/模型或部署验收。

[#14764](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14764.md) 的 V13 为 head 增 nullable cleanup_head_revision、resource ref 增 runtime_binding_key/HOSTED_CLEANUP/原代数索引；同 journal 提交维护债务引用，confirmed 且原 descriptor 一致才移除。缺历史覆盖不按无债务处理，Runtime/GC 保留原资源。[#14765](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14765.md) 的 V14 只扩原 operation/work CHECK，复用现有表保存独占目标、原计划和最多 8 个 Pod 删除尝试；DRAINING 不清 slot/CSI owner。V12/V13/V14 均不新增业务表，不能把私有应用 DRAINED 转为常驻物理释放证据。

[#14760](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14760.md) 将 activation/inbox 的增量达到 max(64 KiB, snapshot 大小) 时压为 v2 摘要状态首记录，保全序号/epoch/lease/原消息/fence/终态；文件 sync→rename→非 Windows 目录 sync，错误令 writer 停止。它不删除幂等身份；[#14767](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14767.md) 为已提交权威历史维护 latestByKind 和连续序号 slice/page 索引，仍保留全部事件，不承诺总状态/内存有界。

[#14762](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14762.md)/[#14766](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14766.md) 通过真实提交路径验证 MCP 和合成原生媒体的连接释放、seal/retire、reader/recovery/foreign pin、同字节跨 Session 隔离及账本幂等；没有生产 GC 改动、默认开关仍关闭。[#14816](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14816.md) 统一有界 executor/关闭及 canonical JSON/字段校验，wire 与 SQL 权威不变。[#14875](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14875.md) 只在显式测试 profile 对 disposable MySQL 逐类清 ma_* 数据，非应用清理。[#14920](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14920.md) 复用原 V6 revision/receipt 和 writer 查询支持 live 模式，不改原 Turn 快照；Plan 退出清当前状态仍验证原活 Turn/Action，不能沿 W42 “revision 必须相等”描述推断最新行为。本次未执行源码或环境门禁。

[#14930](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14930.md) 无新 DDL：SESSION_CREATE_ACTOR receipt result_json 同事务保存 version1 Skills 快照/语义摘要，原 sessionSkillsRef 资源与 recovery skillsDigest 固定创建字节；additions 非空才合并定义，重复名称/损坏摘要拒绝。Session 目录最多 256 项、body 512 KiB/合计 2 MiB；旧发布定义限制不变，Hosted 仍在保存模型响应前执行原结果预算。

[#15026](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15026.md) 的 V15__workspace_execution_members.sql 只扩 ma_runtime_session.execution_storage_key/execution_exclusive 和索引，仍 32 业务表。普通 LOCAL/SSH_LOCAL 以原 binding/generation/Runtime Session 保存多个共享执行成员，release 只清自身；无 legacy holder/maintenance 才准入。undo 要求其它当前成员先释放，置自身 exclusive 后排斥新 acquire；失败/未知保留独占并拒绝 execute/release，不靠租约到期抹去。注册/fence/迁移/maintenance/child 准入仍需成员排空；CSI 原 RESERVED/single unfinished Session 不变且库存要求新字段 null/false。

canonical V1–V14 升 V15 必须 drained cutover，不能混版本滚动：旧 build 停新 Turn、恢复/释放普通 holder，再停 Server/Broker/Harness/worker/外部 writer，验证非维护 LOCAL/SSH holder_key 全空后迁移并启匹配版本。未知 writer 保留旧环境，不手清 ownership；无 singleton 转换/回退 authority。[#15066](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15066.md) 测试已合入，故障账本按原成员断言而非 singleton holder；未在本次运行，不能把测试存在算作门禁已通过。

> **2026-10-19 W42 新库基线归档（主干 `79362c2ecc21`）：** [#14069](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14069.md) 的 32 表与 [#13996](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-13996.md) canonical V2 私有 authority 保持；当前目录 V1–V10，V10 增加独立 Plan/Turn 快照，不新增业务表。以下 2026-09-20/21 分支演进保留为历史；fresh database 基线不证明 legacy 迁移、恢复全链路或生产切换完成。

## 新库 32 表的最终实现

`managedschema/ManagedSchemaContract.java` 固定 32 张 ma_* 业务表及封闭 operation/receipt/work/owner/delivery/head/guard 类型，Broker 与 Spring 共用 `db/managed-schema/V1__managed_schema.sql`。`ManagedSchemaCatalog.validate` 拒绝缺表/额外表/view，核验 InnoDB、列/生成列、键/索引/check/FK；空 catalog 初始化，已有 canonical catalog 先验证再 baseline/migrate，history-only catalog 拒绝。旧 Flyway SQL 移至非 classpath archive，没有原地转换 legacy 数据。

周更 main `79362c2ecc21` 的后续 catalog 校验先将 CHECK 表达式的裸 TRUE/FALSE 规范为 1/0，再比较布尔结构，以兼容 MariaDB 与 MySQL 的等价表示；不是忽略 CHECK enforcement 或新增 migration。ManagedSchemaCatalogTest 的对应断言已核对，本次未执行真实数据库门禁。

最终 catalog 在 DDL 前拒绝 MySQL/MariaDB system/缺失 application 库，并要求 MariaDB global/session CHECK enforcement；不只信任 driver product name。当前 `V2__private_csi_authority.sql` 仅扩展原 request/generated guard、first activation 和 native authorization，resource read 使用 typed receipt/read lease，仍为 32 张业务表。已验证 V1 无 history 的 Broker 初始化与有 history 的 application Flyway V2 分开；closed [#14174](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14174.md) 只观察 baseline witness 1→2，main 同类断言不算它合入。

表族收敛不合并权威：Session head/journal revision、公开 event stream 水位、Runtime generation、operation claim、storage owner/read lease 仍独立。`ManagedReceipts` 用 namespace/tenant/scope/key digest 定位，再比较原 byte identity，actor replay scope 与 Session command 分开；`ManagedSchemaJdbcTemplate` 适配 map/binary 身份，不重写 SQL。journal、资源引用、投影及 head 保留原事务边界。

`ManagedSnapshotStore` 以冻结 descriptor 和 body refs 建 versioned page/manifest，目标每页 100 items/128 KiB，cursor 固定 tenant/Session/snapshot 并签名、到期失效；SnapshotReadLease 保护构建和读取。该实现仍读取 item 集合，page 目标不等于总内存硬上限。`ManagedProjectionResourceCollector` 每批 32，复核 active refs/recovery/read lease 后只清 orphan MYSQL_INLINE 投影正文并留 tombstone；不做外部 I/O，也不允许任意 Session 资源收集。

最终 snapshot 返回/publish 前再验 lease；read-only view 的 checkReadView 只检查已提交 lease，不在只读事务伪续租，必须在原期限内完成。

V3__session_list_created_at.sql 为 immutable 创建时间/session_id 建索引，最初列名为 created_at，当前 main 随 #14185 改为 gmt_create；列表不随事件追加的修改时间移动。业务表仍 32；closed #14174 的 V2 witness 仅是当时历史，不能作为当前 V1–V10 目录版本断言。

切换策略是保留旧数据库/历史 endpoint，新 Session 进入新环境，回滚也保全新库已接受数据。DataAgent 的 da_qwen_session_* 不在此范围。真实 MySQL 的 journal 原子性、旧 writer、receipt、snapshot/GC/read lease 竞争及 load/query budget、OSS/CSI 与生产流量门禁本次均未执行；命令与测试入口见单 PR 观察。

### 已合入的资源闭包与 SQL 时间增量

已合入 [#14180](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14180.md)，最终 head `0b92ddcd49e3` 仅遍历 schema2/csi-files-retirement/1 的 preparation。prepared 的 intentRef 与 predecessor 为同一资源，按 SQL activation proof 在本事务重新纳入；不直接遍历顶层 previousRecordRef，不能写成“一律排除 predecessor”。commit/read/snapshot 共用闭包，畸形记录拒绝。MySQL/Node fixture 用真实 SQL/native/worker/history，但所有平台 placement/mount/proc-fd 明确映射，不是原生 CSI 部署，本次未执行。

已合入 [#14185](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14185.md)，最终 head `010664ddba0e`：V1 时间列为 epoch-ms BIGINT UNSIGNED/gmt_create/gmt_modified，Time/Rows/Projection 与 JdbcTemplate/Broker 同步，公开 DTO 时间形状不变。保留 typed receipt actor_id 和 immutable 列表 keyset，同步改 V3 索引；终态 collector 用安全整数 NEVER_DUE_MILLIS=9007199254740991，不能以零或负值误让任务重新到期/越界。这些已进入 main，但直接改 V1/V3 而无现存 DATETIME catalog 的版本化升级；部署须新库或独立迁移/回滚，不能 repair 历史绕过拒绝。数据库时区、signedness、lease、分页/GC/query budget 本次未执行验收。

### 已合入的应用布局、首页存储与审批快照

已合入 [#14277](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14277.md)，server/Broker 统一至 packages/managed-agent-server，保留 Java package、classpath schema 和全部测试；pom/CI/Docker/contract rename guard 一起迁移。当前从统一目录先安装 ../sdk-java/qwencode，再跑 server 门禁；旧分支/历史路径按各自 revision 解释。rename 本身不证明业务或数据库运行等价。

已合入 [#14316](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14316.md)，actor WORKSPACE_CREATE 回执持久化 pending 身份，事务外建受控目录/注册，最后事务原子写 Workspace/OWNER/completed；执行映射只信 completed，重试不恢复撤权。主模型成功 usage 投影复用 ma_session_record/ref，scope/digest/大小核验后有界读取；模型变更清 latest projection，Turn 固定原选择。V4 扩 receipt namespace，V5 扩 Session/Turn 模型快照，最终对齐 typed receipt/gmt 毫秒列。

已合入 [#14323](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14323.md) 的 V6：原 approval_mode 不改，Session nullable selected_approval_mode/approval_revision 与 Turn 原快照分开。锁内 expected revision、actor+session 回执及事件同事务，只有原 owner+OPERATOR 且空闲可改；恢复不得读取 mutable Session 策略。#14318 的 V7 已合入接 V6，旧 V4 冲突不再成立。真实 MySQL 逐版本升级/checksum、恢复与浏览器本次未运行；直接改过的旧 V1/V3 仍需新库或独立迁移，不授权 repair 绕过。

### 目录 receipt、共享索引与定义改策，2026-10-18

已合入 [#14405](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14405.md) 复用 WORKSPACE_CREATE actor receipt，固定原 sourceWorkspaceId/generation/storage/cwd 与名称，pending/最终事务复核原授权和 storage；只建逻辑 Workspace/OWNER，不复制或注册另一物理目录。completed receipt 还提供 defaultCwdRelative，重放不恢复撤权。该增量无新迁移，授权目录浏览与空目录创建分别广告。

已合入 [#14435](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14435.md) 的 V9 单列 harness_session_id 索引支持按 tenant+原 Harness、有序 keyset 分批释放共享 Runtime Session；不使用超过 InnoDB 键长的双 VARBINARY(2048) 索引。当前 V8__turn_command_operations.sql 扩现有 operation kind 的 SUBMIT_INPUT/CANCEL 检查，V9 不新增业务表。

已合入 [#14484](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14484.md) `078e540799b2` 复用 V6 为合资格保存定义的用户 Turn 冻结策略，本切片无新 migration；原定义/初始策略/旧零 revision wire 不改，正 revision 缺快照拒绝。全部旧 Java/Broker writer 必须隔离升级，schema 不变不能检测其忽略自定义快照的风险。本次未执行源码、数据库或部署验收。

### Plan 与原输入的持久快照，2026-10-19

已合入 [#14531](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14531.md)，V10__session_plan_mode.sql 给 ma_session 加非空默认 false、ma_turn 加 nullable plan_enabled；CHECK 要求开启时有原审批模式和正 revision。用户 Turn 准入同事务冻结审批与 Plan；旧 null/零快照保持兼容。批准原 exit_plan_mode 的 v3 Action 时，先核原 input/continuation/call，再只对匹配 Turn revision 的 Session 清 Plan 并递增 revision，不改既有 Turn。当前 baseline witness 为 10，32 业务表加 Flyway history 仍为 33；closed #14174 不因此变 merged。

附件直接进入原有 managed-input resource、Turn input_json/请求摘要和公开 Item 的 inputAttachments metadata，含附件的全部规范化输入限 48 KiB。恢复读原 accepted input 而非当前文件/草稿；不增加上传表、宿主文件引用或对象存储权限。真实 MySQL 的 V10/锁序/审批竞争及字节恢复本次未运行，V1/V3 历史 DATETIME 库仍须新库或独立迁移。

## 历史存储与事件设计

> **v1.11 工具结果专项：** [完整工具结果与持久产物](managed-agent-tool-result-artifacts.zh-CN.md)细化 bytes 捕获、receipt ACK、公开预览、有界读取和资源保留，尚待实现。当前 SQL Batch 只保存公开投影，不等于原生完整工具输出。

> **v1.10 修订（2026-09-21）：** [v1.10 契约收敛](managed-agent-contract-closure.md)替换全局 offset 扫描，区分入口受理边界，补齐真实 V1/V2 的增量迁移及容量/清理门槛。后续源码提交 `72e215c1e5`（`feature/managed-agent-p2-delivery`）已实现 V4 SQL Batch/Delivery、generation fencing 和连续物化；MQ、保留清理和完整命令交付仍为目标设计，V4 与原 V3 需按顺序集成。

> **P3 恢复合并记录（2026-09-21）：** 另一源码分支 `feature/managed-agents-p0-p8` 的 [`34ea187c628c`](https://github.com/doudouOUC/qwen-code/blob/34ea187c628ce869cc2a2f6e7f3b967af12e276c/docs/design/2026-09-21-managed-runtime-endpoint-recovery.zh-CN.md) 已接 Spring JDBC/Flyway V3、加密 seed、reconcile/attest gate、同宿主接管和 Kubernetes 参考 adapter；记录包含真实 MySQL 双 JVM及 fake Kubernetes 验证，本次未复跑。该更新替代下文历史快照中的“Spring 接线与 Runtime reconcile 尚未实现”，不代表真实集群、Harness authority/资源恢复或 P2/P3 联合验收已完成。

> **源码实现（2026-09-20）：** `qwen-code` 分支 [`feature/managed-agents-p0-p8`](https://github.com/doudouOUC/qwen-code/tree/feature/managed-agents-p0-p8) 的提交 [`2695220a3a`](https://github.com/doudouOUC/qwen-code/commit/2695220a3ad1ca2654633aed4a7cef46c7469d74) 已实现本文所列 P0 和基于 SQL 的 P1 物化切片。源码仓库同时保留[中文设计](https://github.com/doudouOUC/qwen-code/blob/feature/managed-agents-p0-p8/docs/design/2026-09-20-managed-agent-storage-event-architecture.zh-CN.md)和[英文设计](https://github.com/doudouOUC/qwen-code/blob/feature/managed-agents-p0-p8/docs/design/2026-09-20-managed-agent-storage-event-architecture.md)。

状态：总体架构仍为提议；P0/P1 之后，独立分支 `feature/managed-agent-p2-delivery` 已实现首个 P2 SQL 投递切片。更新日期：2026-09-21。下文保留 2026-09-20 的集成快照，P2 新状态以上述提交及源码双语文档为准，不表示完整架构已经通过生产验收。

v1.10 的机器可读接口契约见 [`managed-agent-public-api.openapi.yaml`](managed-agent-public-api.openapi.yaml)，接口语义见[Public API 与 WebShell 契约](managed-agent-api-contract.md)，MySQL 8.0 的目标增量结构见 [`managed-agent-storage-schema.mysql.sql`](managed-agent-storage-schema.mysql.sql)。这三项定义目标结构；当前 Java 已执行实际 V2 Item/Part/latest Snapshot/per-Session progress，但尚未从 OpenAPI 生成 DTO、通过完整契约测试或迁移目标 DDL 的其余部分。

## 1. 决策

保留 WebShell → Java 控制面 → Hosted Harness → Runtime Broker → Tool-only Runtime 的分工。Harness 运行 Qwen Agent 循环，Java 负责准入、状态、事件投影和客户端接口，Runtime 负责工具与工作区。模型推理与 Runtime 预热仍并行，实际调用工具时才等待 Runtime。

按职责抽接口，首个实现沿用 MySQL；PostgreSQL 是同一业务契约的另一个实现。有现成 RocketMQ 平台时优先接入它做可靠异步分发；没有时先用 SQL 批次扫描驱动物化，不为 SSE 额外部署 MQ。Redis Streams 保留为可选适配器，不和 RocketMQ 同时成为默认依赖。

第一阶段采用**短期 SQL 批次日志兼 Outbox → 提交后立即 SSE 推送 → 异步分发与消息物化**。这是对前面“直接写 MQ，再异步入库”的收敛：现有代码把 Session 序号、Turn 状态和 Harness 游标放在一个数据库事务里，直接拆开会引入双写缺口。保留一个有限的事务边界，先消除永久逐片段存储和每连接轮询。

代价也明确：SQL 仍处于事件接受路径；MQ 故障可以缓冲，SQL 故障仍会阻塞新事件接受。这不是“数据库故障时继续无限接收输出”的方案。若这项能力是硬要求，应优先完成第 12 节的持久化源日志方案，再评估 MQ 优先链路。

本文随首批表结构和 SDK 集成一同更新，但不承诺任意模型 token 位置恢复、工具恰好执行一次、数据库在线热切换或所有 MQ 功能完全等价。

当前实现切片已经加入 `AgentStateStore`、有界 Harness 事件批处理、稳定 Item/Part 身份、游标/序号/终态单事务更新，以及提交后的本机 SSE 直推与持久化补发。Flyway V2 新增 Item、Item Part、Snapshot 和消费进度表；SQL 扫描器按连续事件前缀在同一事务中更新物化内容、Snapshot 与进度，WebShell 读取一致 Snapshot、控制事件和未物化尾部。为保持兼容，目前每个公开事件仍保留一条 SQL 记录。批次日志/Outbox、保留清理、外部 EventTransport、PostgreSQL 适配器、多实例唤醒和 Harness/Runtime 持久恢复仍是后续工作。

## 2. 核实的代码基线

源码集成基线为 `qwen-code` 分支 `feature/managed-agents-p0-p8`、提交 `fc32ab0c9502a0b44020ef1a66c88e9b3a2a1484`；本节核实的 P0/P1 实现头为 `2695220a3ad1ca2654633aed4a7cef46c7469d74`。下列源码路径均指这一分支快照。Runtime Broker 持久化是后续独立切片，对应头为 `c9c68760a2fe7d016bcabca0723e80bcbae38953`。

Java 服务源码根目录为 `packages/sdk-java/managed-agent-server/src/main/java/com/alibaba/qwen/code/managedagent/`。

| 位置                                                                       | 当前行为及设计影响                                                                                                              |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `store/ManagedAgentStore.java`                                             | 具体的 JDBC 类；事务同时维护命令幂等、Turn、源游标和公开事件，不能拆成互不相关的 CRUD 接口。                                    |
| `service/HarnessCoordinator.java`                                          | 消费 Harness SSE；按 `bootId:eventEpoch:eventId` 去重并提交有界源事件批次；还有 Java 产生的 Runtime 状态事件。                 |
| `service/HarnessEventProjector.java`                                       | 文本与工具投影已有确定性的 Item/Part 身份，并继续使用明确的公开字段白名单。                                                     |
| `service/ManagedEventStreamService.java`                                   | 实时路径使用提交后本机通知，缺口与重连通过周期 SQL 核对；浏览器不直接访问数据库。                                                |
| `service/ManagedAgentService.java`                                         | Transcript 读取最新物化 Snapshot、保留的控制事件和 `coveredSequence` 后的尾部；Snapshot 尚未产生时兼容旧事件分页。            |
| `harness/HarnessConnector.java`                                            | 已有连接器接口，可复用；当前包含提交、SSE、取消和启动代际信息。                                                                 |
| `src/main/resources/db/migration/V1__managed_agent_core.sql` 与 `V2__managed_agent_projection.sql` | V1 包含 Session、Turn、Command、Event；V2 增加 Item、Item Part、Snapshot 和投影进度，批次日志/Outbox 尚未实现。    |
| `packages/sdk-java/runtime-broker/`                                        | 三个 Repository 已有内存与 JDBC 实现，但 Embedded Broker / Spring 默认构造仍使用内存接线。                                         |
| `packages/core/src/managed-runtime/managed-session-assembly.ts`            | 直接组装本地 Session authority、资源存储和写者租约，尚非可替换的远端持久化实现。                                                |

最新代码已统一公开 Java Session、Harness、JSONL 与 Broker 使用的 Session UUID。`harnessSessionId` 仅为协议别名，不再设计第二套身份映射。租户隔离仍使用 `(tenantId, sessionId)`；`turnId` 与稳定的 `promptId` 各有用途。

普通投影事件会产生多次 UPDATE 和一次 INSERT；被过滤的源事件也要更新恢复游标。一个 chunk 不等于一个 token。当前基线未包含本文的合并、过期清理和聚合存储机制。

## 3. 数据分别由谁负责

| 数据                                              | 权威与存储                            | 保留方式                                         |
| ------------------------------------------------- | ------------------------------------- | ------------------------------------------------ |
| Session、Turn、Command、租约、幂等与权限范围      | Java 关系数据库                       | 业务保留期；幂等记录不能早于承诺的重试窗口删除。 |
| 已接受的公开事件                                  | 短期 SQL 批次日志；MQ 为分发副本      | 续传窗口及必要消费者进度共同决定清理。           |
| 展示用 Message/Item、工具卡片、Snapshot           | 从公开事件与已接受输入构建的 SQL 投影 | 长期保存完整内容；大对象引用对象存储。           |
| 模型上下文、私有 Session 记录、检查点及其资源引用 | Harness Session authority             | 独立持久化；不是公开 Message 表的反向重建结果。  |
| Runtime binding、工具执行账本                     | Broker 的持久化 Repository            | 至少覆盖执行核对及恢复期限。                     |
| Workspace、工具大结果、文件历史与恢复资源         | 持久卷或对象存储及引用清单            | 仍被 Session/执行引用的资源不得随 Runtime 回收。 |

SSE 是传输协议；MQ 是事件分发组件；关系数据库是业务状态及查询存储。三者都不自动替代 Harness Session 的恢复协议。

## 4. 第一阶段端到端链路

```mermaid
flowchart TD
  UI[WebShell] -->|Prompt / cancel| API[Java API]
  API -->|command transaction| DB[(Agent SQL Store)]
  API --> HC[HarnessCoordinator]
  HC --> H[Hosted Harness]
  H -->|source SSE| ING[Projector + bounded batcher]
  ING -->|acceptBatch transaction| DB
  DB -->|committed events| HUB[SessionEventHub]
  HUB -->|SSE| UI
  DB --> RELAY[Outbox relay]
  RELAY --> MQ[EventTransport: RocketMQ or Redis Streams]
  MQ --> MAT[Message materializer]
  DB -. SQL-only deployment .-> MAT
  MAT -->|items + snapshot + checkpoint transaction| DB
  UI -->|reconnect / history| REPLAY[SessionReplayService]
  REPLAY --> DB
  H --> BROKER[Runtime Broker]
  BROKER --> RT[Tool-only Runtime]
  H --> ART[Session journal + durable resources]
  RT --> WS[Durable workspace / result artifacts]
```

1. 阶段 D 的 `java_durable` Profile 在一个事务里保存 Prompt 幂等、Turn、不可变输入、控制事件及 command delivery，返回 Turn/operation 身份和 `admission_stage=java_durable`。这表示平台承担投递责任，不表示 qwen 已受理；现有产品 `/sessions` 的 `qwen_confirmed` Profile 仍等 qwen CommitReceipt 才 ACK。两种入口不动态互换，详见 [v1.10 契约收敛](managed-agent-contract-closure.md)。
2. Coordinator 取得带代际的租约，按稳定 `promptId` 提交 Harness，同时预热 Runtime。提交响应丢失时核对原提交，不创建新 Prompt 重跑。
3. Java 解析 Harness SSE，投影、去重并组成有大小上限的批次。`acceptBatch` 提交成功后，本节点直接把返回的事件发给 SSE Hub，无须再次读取数据库或等待 MQ。
4. Relay 读取同一批次日志并发往配置的 EventTransport；消费者聚合 Message/Item。无 MQ 部署由数据库批次扫描器执行相同的物化事务。
5. 浏览器重连由 Java 按 Session 序号补齐；历史查询读取完整 Item 与 Snapshot。

用户输入不是模型 delta。物化器从同事务保存的不可变 Turn 输入构建用户 Item；`turn.accepted` 需补稳定的输入 Item 引用及修订信息。当前事件只有 `turnId`，不能假设现有公开事件自身已经包含完整对话。输入与投影的身份、摘要及所属序号必须固定，Snapshot 只包含其覆盖序号内的版本。

“同时推送与入库”是**先确认可靠接受，再并行进行展示和后续处理**。不能只开两个异步任务分别发送 SSE、写 MQ，然后把它们视作一个可靠操作。Outbox 将本地状态提交和待发送内容置于同一事务，但 Relay 重试仍可能重复发布，消费者必须幂等。[Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)

## 5. 接口边界

下面是职责草图，不是已实现 API，也不要求每张表都建立接口。

```java
interface AgentStateStore {
    CommandResult acceptCommand(Command command);
    Lease claimTurn(TurnKey turn, Duration duration);
    AcceptedBatch acceptBatch(Lease lease, IngressBatch batch);
    void applyProjection(ProjectionMutation mutation);
    ReplayPage readReplay(SessionKey session, long after, int limit);
    TranscriptSnapshot readSnapshot(SessionKey session);
}

interface EventTransport {
    CompletionStage<PublishReceipt> publish(CommittedBatchDescriptor batch);
    Subscription consume(ConsumerSpec consumer, BatchHandler handler);
    TransportHealth health();
}

interface SessionArtifactStore {
    ArtifactRef putImmutable(ArtifactScope scope, InputStream content);
    InputStream readVerified(ArtifactScope scope, ArtifactRef ref);
}
```

| 边界                      | 契约                                                                                                                                     |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `AgentStateStore`         | 业务事务、范围隔离、租约代际、游标及序号分配、幂等投影。命令及其事件、批次及其源游标必须由一个后端的同一事务提交。                       |
| `EventTransport`          | 已提交批次的至少一次分发、显式处理成功/失败、发布确认和健康状态。业务 `eventId` 不依赖 Broker message ID；客户端从不使用 Broker offset。 |
| `SessionReplayService`    | 应用服务，组合 Snapshot、短期范围读取和订阅；不是“所有 MQ 都支持按 Session seek”的适配器。                                               |
| `SessionArtifactStore`    | 不可变字节、大小/摘要校验、租户及 Session 范围。对象存储不负责租约、日志提交或工具去重。                                                 |
| Harness Session authority | 在现有 authority 边界上扩展可恢复的日志提交与 fencing；继续只有 Harness 写私有 Session，Java 不成为第二写者。                            |

`MySqlAgentStateStore`、`PostgresAgentStateStore` 可以共享行映射与业务类型，使用各自 SQL 和 Flyway 迁移。数据库异常在事务退出后转换成统一的冲突结果；不能在 PostgreSQL 已失败的事务里捕获唯一键异常后继续查询。统一锁顺序、事务隔离约定、数据库时间租约、字符串大小写语义、JSON 编码、分页和重试范围，不能只换 JDBC URL。[PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

Broker 复用 `RuntimeBindingRepository`、`RuntimeSessionRepository`、`ToolExecutionRepository`，不另造一套 Broker 存储 API。[Runtime Broker JDBC 方案](managed-runtime-broker-jdbc.zh-CN.md)已在 `c9c68760a2` 实现 DataSource-only MySQL/JDBC 边界、四表 schema 和共同契约测试；PostgreSQL 适配、Spring 接线及多 Repository 业务事务仍是后续工作。涉及多个仓库的不变量仍需由其业务操作明确事务或 CAS 边界。

EventTransport 的通用保证保持较小：允许重复和跨重连乱序，应用按已提交序号检查、去重及补洞。适配器可以增强顺序和吞吐，不能静默降低确认或恢复语义。第一批只实现确实要部署的后端与共同契约测试，不预先实现全部 MQ。

`CommittedBatchDescriptor` 只包含 `schemaVersion`、租户范围、`sessionId`、`batchId`、序号区间、`eventCount`、`payloadSha256` 和 SQL `batchOffset`，正文由消费者按范围从 `AgentStateStore` 读取。`publish` 只有收到 Broker 的持久确认才成功；超时返回 unknown 并由 Relay 使用同一 `batchId` 重试。`BatchHandler` 只有在副作用与 `managed_agent_consumer_progress` 同事务提交后才 ACK，异常或超时必须重投。

| 适配器 | 必须实现 | 不得假设 |
| --- | --- | --- |
| `RocketMqEventTransport` | 以 `(tenantId, sessionId)` 为 message group；同步或异步等待持久发送确认；共享物化消费组与每节点 SSE 广播组分开配置 | FIFO 不提供 writer fencing；Broker offset 不是浏览器游标 |
| `RedisStreamsEventTransport` | 明确 consumer group、pending reclaim、持久化/副本配置和最大长度；裁剪前检查 SQL 修复窗口 | 写入内存即等于跨故障持久；`XTRIM` 后仍可回放 |
| `SqlEventTransport` | 扫描全部 pending/过期 leased 的 `managed_agent_batch_delivery`，短事务认领；按原 claim generation 确认，物化与 V2 每 Session 连续进度同事务提交 | 自增 ID 不是提交顺序，禁止用全局最大 offset 作为扫描下界；任务只存元数据，不复制 batch 正文 |

部署一次只选择一个物化 Transport。数据库、Transport 和 ArtifactStore 都通过接口注入，但“可替换”只表示实现同一契约并通过共同测试，不表示运行中热切换或所有后端能力完全相同。

## 6. 事件协议与接受事务

事件至少携带 `schemaVersion`、`projectionVersion`、`tenantId`（内部）、`sessionId`、`turnId`、`sequence`、`eventId`、`type`、`data`、`createdAt`。文本还需要稳定的 `itemId` 和 `contentPartId`。身份来自 Harness 协议扩展，不能依赖 Java 内存里的临时计数器。

稳定 Item/Part 身份与 Snapshot 重置分别进行能力协商。Harness 未提供前者时保留旧投影路径；客户端未支持后者时保留旧续传路径。不把缺少身份的片段猜测合并，也不提前对不兼容的会话启用清理。

内部批次记录 `batchId`、`firstSequence`、`lastSequence`、`producerGeneration`、源 `bootId/eventEpoch` 与已接受的源游标。公开序号是本 Session 的提交顺序，源游标用于 Harness 恢复，二者不可混用。重放保留最初提交的投影版本、序号和内容，不重新运行最新版投影器。

`acceptBatch` 必须在一个事务内完成：

1. 按统一顺序锁 Session 与 Turn，验证租户、活动 Turn、数据库时间租约、单调递增的 owner generation 及源 epoch。过期写者不能提交，即使它还活着。
2. 丢弃当前 epoch 下已提交源游标以前的输入，再进行合并。IngressBatch 在提交前保留源事件边界，以便处理重试批次与已接受前缀重叠；不同 epoch 不能用数字大小比较。
3. 为新公开事件分配连续 `sequence`，保存不可变批次和当前 consumer set 的必要 delivery 任务，推进源游标和 Session 水位；终态与其终态事件同事务更新。全部被过滤时只提交游标检查点，不产生空公开事件或分发任务。
4. 事务提交后才向 Hub 发布；命令产生的控制事件使用同一序号分配机制。Runtime 异步回调还需验证对应操作的 generation/状态，拒绝失效操作的晚到结果。

SQL 提交响应丢失时，先按稳定提交身份核对结果；已提交的批次复用原 `batchId`、序号和内容，不重新分配序号。相同身份携带不同摘要属于协议冲突，应停止该流并报警。接受凭据和源游标去重元数据至少保留到承诺的重试窗口结束，不能随短期正文一起提前删除。

第一段可见文本立即提交；后续同一 `turnId/itemId/contentPartId/type` 的文本允许合并。候选参数为 `50–100ms` 或 `64KiB` 达任一上限即提交，需压测确定。终态、工具边界、审批、错误和取消先刷新前序文本，再及时提交；不能把它们按文本拼接。

内存缓冲有单 Session 与全局上限。接受前崩溃的尾部只在 Harness 源流确实还能回放时可重取；当前源流跨 boot 恢复未经证明，不能把短期内存窗口说成绝对不丢。数据库确认的可靠性同样取决于刷盘、副本及故障切换配置。

## 7. 推送、续传与 MQ 消费

### 7.1 SSE 与多实例

同节点由提交回调推送完整批次。每个节点的 Hub 为同一 Session 共享有界缓冲，再分发给多个浏览器连接；慢连接超限就断开并要求续传，不阻塞 Harness，也不取消 Turn。

第一版生产多实例拓扑固定如下，不再在广播、共享消费组和任意节点执行之间运行时切换：

1. `managed_agent_session_owner` 保存 Harness owner 节点、单调 `ownerGeneration` 和数据库时间租约。Prompt、Cancel、Approval 与恢复命令到达任意入口节点后，入口查询 owner 并通过认证的内部 RPC 转发；owner 变化必须先 CAS 提升 generation，旧 owner 的接受事务被数据库拒绝。
2. SSE 连接可以停留在任意入口节点。提交节点在 `afterCommit` 先推本地 Hub；Outbox Relay 再向 `managed-agent-public-event-v1` 发布仅含 batch 身份、水位和摘要的通知。每个 Java 节点使用独立广播订阅身份，只对本机有订阅的 Session 读取 SQL 批次并唤醒 Hub。
3. RocketMQ 通知不是可靠历史。每个节点周期核对本机活跃订阅的 SQL 水位；启动、重连、消息重复、乱序和漏通知都由公开 sequence 修复。消息体不得携带私有 Harness 数据或完整大对象。
4. Item/Snapshot 物化使用共享消费组，每个 batch 只需一个消费者处理；SSE 广播订阅与物化消费组分开。达到广播规模阈值后，下一阶段将 SSE 订阅也按 Session hash 路由到固定节点，不能直接把所有节点放进同一个共享组而丢掉通知。

节点离开先停止接收新 Session、把 owner 状态改为 `draining`、停止续租并等待在途接受事务结束；新节点取得更高 generation 后才能恢复。旧节点即使延迟恢复也不能以旧 generation 提交事件或工具回执。

### 7.2 无缝衔接历史与实时

先注册本地订阅并缓冲通知，再读取一致的 Snapshot 和日志高水位 `H`，发送 `(afterSequence, H]` 内的数据，然后排空缓冲中 `sequence > H` 的部分。客户端和服务端均按序号去重；遇到缺口先补齐，不能直接跳过。范围分页需短期读取租约或等效保护，避免清理任务在分页中间删掉数据；保护到期时显式重试或重置。

保留现有 SSE 的数字 `id` / `Last-Event-ID`，由服务端固定到已鉴权的 Session；前端使用十进制字符串或安全整数策略，避免大序号精度丢失。新增能力协商后公共 Session 返回 `replay_floor_sequence`、`last_event_id`、`snapshot_through_sequence`；BFF 对应 `replayFloorSequence/lastSequence/snapshotThroughSequence`，Transcript 的内容覆盖水位仍为 `coveredSequence`。超出保留窗口时，流建立前返回明确的游标过期错误；流建立后发送不推进业务序号的 `agent.session.resync_required` 控制帧并关闭。

前端拿到物化 Snapshot，整体替换其覆盖的状态，再从 `coveredSequence` 之后读取尾部，不能把同一段文本追加两次。Snapshot 必须绑定一致版本的 Item 内容及水位；若历史分页，所有页面固定在同一 Snapshot 版本。清理仅能推进到已物化的连续前缀，保证该 Snapshot 之后仍有连续日志。旧客户端未具备重置能力前，不能对它依赖的数据启用过期删除。

### 7.3 消费和重试

以 `(tenantId, sessionId)` 作为消息分组键，Relay 按 Session 串行发布；超时不确定时重发同一 `batchId`。发布确认与本地标记之间崩溃会重复发送，这是正常恢复路径。

RocketMQ 的组内顺序需要单生产者串行发送；跨生产者接管仍需应用检查序号，MessageGroup 不代替 fencing。[RocketMQ ordered messages](https://rocketmq.apache.org/docs/featureBehavior/03fifomessage/)

消费者在一个数据库事务里更新 Item/Snapshot 和自己的连续进度，然后 ACK；重投不重复追加文本。缺口从短期日志补齐；日志也缺失时暂停该 Session 的物化并报警，不把后续内容当作连续状态。消费者不能仅因超过重试次数进入死信就推进业务水位。

浏览器续传使用 Session 的公开序号，不重置物化消费者组。RocketMQ 的消息位置由 topic/queue/offset 描述，消费者进度属于消费组，不是用户会话游标。[RocketMQ consumer progress](https://rocketmq.apache.org/docs/featureBehavior/09consumerprogress/)

## 8. 表结构、聚合与保留

| 提议结构                          | 作用                                                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `managed_agent_event_batch`       | 单行保存一个有界批次、序号区间和编码后的公开事件；兼作 Outbox 与续传日志，不再额外复制一张相同的 SQL Outbox。 |
| `managed_agent_item`              | 按稳定 Item/Part 保存展示内容、类型、状态、修订号及大对象引用。                                               |
| `managed_agent_snapshot_version`  | 新增不可变 Transcript 版本、`coveredSequence`、活动 Item 状态及终态；不能只有水位而没有可恢复的对应内容。         |
| `managed_agent_consumer_progress` | 每个必要投影的连续消费进度；发布进度独立记录，不能用 Broker ACK 代替物化进度。                                |
| Session/Turn 增量列               | 租约 generation、日志最低/最高水位、存储版本、恢复状态和持久化资源引用。                                      |

MySQL 8.0 的目标增量 DDL 见 [`managed-agent-storage-schema.mysql.sql`](managed-agent-storage-schema.mysql.sql)，适用于真实 V1/V2 之后，保留已有 Item/Part/latest Snapshot/per-Session progress，新增 `snapshot_version` 供不可变分页。`batch_offset` 只作内部定位与排序，不是提交水位，公共 API 不返回它。Relay/SQL 物化均认领持久 delivery 任务，算法、锁序、迟到 ACK 与 GC receipt 见 [v1.10 契约收敛](managed-agent-contract-closure.md)；旧 v1.6 “另建同名表的 additive V2” 已废止。`eventCount=0` 表示只推进 Harness 源游标的检查点，不发布 MQ，也不占用公开 sequence。`managed_agent_session_owner.ownerGeneration` 是 Java/Harness 接管 fence，和 Runtime `activationEpoch` 分开。

所有写事务采用 `READ COMMITTED`，按 Session → Turn → SessionOwner 的顺序取得行锁；v1.9 Workspace 准入/变更如需锁 Registry，则统一在 Session 前取得，Registry 失效流程也不得逆序；Snapshot/Item 物化按 batch 连续进度执行 CAS。MySQL 使用二进制/大小写敏感语义保存稳定 ID 与摘要；PostgreSQL 适配器使用等价约束、自增 sequence 和事务外重试，不能在已经失败的事务中继续查询冲突结果。两种实现必须通过相同的事务、幂等、分页和故障注入测试。

批次按 `(tenantId, sessionId, firstSequence)` 定位，并支持查找覆盖请求起点的批次；分页在应用层展开事件。长期 Item 可以在内容块结束、终态或有上限的周期检查点更新；不要每个 delta 都重写累计增长的整段正文。长输出使用不可变分段及清单，避免累计写放大。

周期物化可以延后写入，但不能先推进消费进度或 ACK，再把尚未保存的正文留在内存里。处理成功必须对应同事务持久化的内容（或已验证的不可变分段引用）与连续进度；Snapshot 的覆盖水位还必须对应可读取的一致内容版本。

清理条件必须全部成立：

- 批次超过公开续传窗口 `W`，且没有有效范围读取保护。
- 完整内容、控制状态及所需 Snapshot 已覆盖到该批次末尾。
- 所有必要消费者都已完成；启用 MQ 时也已完成分发及必要下游处理。新增消费者先从 Snapshot 初始化，不能假设旧批次仍在。
- 不存在调查、恢复或资源引用 pin；按有界分页删除，避免长期持锁。

生产 `W` 必须显式配置，不预设永久保存。[v1.10 契约收敛](managed-agent-contract-closure.md)给出开发/预发起点 W=1h、重试 R=24h、reader/claim lease、lag/bytes 准入阈值及恢复迟滞；生产值需压测并批准容量预算。下面 `24h` 仅是容量测算，不是默认续传承诺。超过窗口并不等于无条件删除；若消费者长时间落后，限流、暂停新 Turn 并告警，不能无限积压或静默丢弃。

RocketMQ 自身会按保留和空间策略清理，包括尚未消费的数据，应用不能假设“未 ACK 就永远保留”。必要进度落后时由 SQL 日志承担修复来源，并在容量边界前停止接受新工作。[RocketMQ storage policy](https://rocketmq.apache.org/docs/featureBehavior/11messagestorepolicy/)

合并主要减少行数、索引和重复封装；内容字节不会凭空消失。原始速率约为 `C × r × s` 字节/秒，未压缩的窗口容量约为 `C × r × s × W`，还要计入 SQL/MQ 副本和索引。例如 `C=100`、`r=20` 次/秒、`s=200` 字节时，仅原始内容就是 `34.56GB/天`；`100ms` 合并平均约合入两个事件，并不能保证数量级下降。若测得 SQL 批次日志仍超出预算，就不能以“已经加 MQ”为由直接上线，应缩短经确认的窗口、限制并发或推进第 12 节的源日志方案。

## 9. Harness 与 Runtime 恢复

Workspace 与 Session cwd 的 v1.9 目标契约见[专项设计](managed-agent-workspace-context.md)。当前 Java Session 尚未持久保存该绑定，Broker 使用启动时的单一静态 Workspace。新增 Registry、Session context 与 cwd operation ledger 的[增量 DDL](managed-agent-workspace-schema.mysql.sql)以实际 Flyway V1/V2 为基线；尚未作为生产 migration 执行，与本文批次日志/Outbox 目标 DDL 分开。恢复必须保留稳定 workspaceStorageId 与 cwdRelative，挂载后的绝对路径只是内部安装快照。目录变更的持久 operation、两端安装回执与 Java 提交屏障见专项 W2，不能以一条 Session UPDATE 代替。

当前本地聊天文件由 Storage 与 ChatRecordingService 放在运行目录下的 `projects/<sanitized-cwd>/chats/<sessionId>.jsonl`；根目录受 `QWEN_RUNTIME_DIR`、运行配置和用户目录影响。JSONL 在磁盘上并不自动意味着无法解耦，关键是进程替换后能否寻址、恢复字节并阻止旧写者继续提交。

完整恢复单元包含私有日志、检查点、被引用资源的闭包、Workspace 身份/快照、文件历史，以及 Broker 中的 binding/执行账本。当前 `LocalProcessRuntimeProvisioner.stopNow` 会删除 generation 目录，不能把其 `outputRoot` 当成长期资源位置；也不能只把 JSONL 上传而遗漏其引用的大结果或检查点资源。

提议的恢复顺序：

1. 按租户与 Session 找到已提交的 manifest 和日志修订，确认旧 writer 已被 fencing；旧 generation 的运行结果需要核对。
2. 验证资源摘要、长度和引用闭包，挂载原 Workspace 或恢复已确认的快照。缺少资源时进入 `recovery_blocked`，不假装是一个空 Session。
3. 在同一 Session UUID 下取得新的写者 generation，恢复 Harness authority，再创建可替换的 Runtime 执行句柄。
4. 对不确定工具调用按原 `executionCallId` 查询或核对。停止响应、超时或进程死亡不证明工具未产生副作用；无法确定时阻止自动重放。
5. 只从协议明确允许的恢复边界继续。私有日志恢复、公开 SSE 补发、运行中模型请求续算是三件不同的事。

生产存储位置固定为：私有 journal segment、checkpoint 和资源闭包写入 `SessionArtifactStore` 的不可变对象；SQL 保存 Session owner、最新已提交 `journalRevision`、manifest 引用与摘要。Harness 或 Java Pod 的临时磁盘只允许作为写入缓存，不能成为恢复所需唯一副本。Workspace 使用独立持久卷或已验证快照引用，Runtime generation 目录不承担长期保存。

每个 Harness manifest 至少包含：

```json
{
  "schemaVersion": 1,
  "tenantId": "internal-scope",
  "sessionId": "uuid",
  "ownerGeneration": 7,
  "journalRevision": 42,
  "journalSegments": [{"ref": "...", "sha256": "...", "size": 123}],
  "checkpointRef": {"ref": "...", "sha256": "...", "size": 456},
  "resourceClosureRef": {"ref": "...", "sha256": "...", "size": 789},
  "workspaceStorageId": "...",
  "workspaceGeneration": 4,
  "lastSettledTurnId": "...",
  "inFlightExecutionIds": ["..."],
  "createdAt": 0
}
```

manifest 提交使用 `(sessionId, expectedJournalRevision, ownerGeneration)` CAS。不可变对象全部上传并核验摘要后才能提交新 revision；CAS 失败的对象成为可延迟回收的 orphan。SQL 中的 `journalRevision` 只指向已验证的完整闭包，不能先推进 revision 再异步补资源。

```mermaid
sequenceDiagram
    participant N1 as old Java owner
    participant DB as Agent SQL
    participant AS as SessionArtifactStore
    participant N2 as new Java owner
    participant H as replacement Harness
    participant B as Runtime Broker

    N1-xDB: lease stops renewing
    N2->>DB: CAS claim ownerGeneration + 1
    DB-->>N2: new owner and journalRevision
    N2->>AS: read and verify manifest closure
    N2->>B: reconcile every in-flight executionCallId
    alt receipt proves terminal or never dispatched
        B-->>N2: verified state
        N2->>H: boot with generation, manifest, checkpoint
        H->>DB: CAS acquire writer at journalRevision
        H-->>N2: recovery ready
    else side effect remains unknown or resource missing
        B-->>N2: unknown
        N2->>DB: mark recovery_blocked
    end
    N1-xDB: stale generation commit rejected
```

节点接管的成功条件是新 writer fence、资源闭包校验与未决执行核对同时成立。只有公开事件可补发而 Harness 私有状态不可恢复时，Session 保持可读并进入 `recovery_blocked`，不能从 Item/Snapshot 反向拼出模型上下文继续运行。

资源先不可变发布并校验，再通过带 expected revision 与 writer generation 的条件提交发布 manifest/日志提交点。上传成功但提交失败产生可回收孤儿；提交点不能引用尚未持久化的对象。对象存储插件之外，必须有实际拒绝旧 generation 的权威提交机制，不能仅依赖本地锁或“租约已经过期”的客户端判断。

生产恢复能力需扩展 Harness 协议，明确 `journalRevision`、资源 manifest 与可恢复边界的确认。恢复状态与 Turn 完成状态分别记录；成功生成回复不自动证明可迁移恢复。持久化确认和执行核对完成前禁止回收仍被引用的资源。现有 boot mismatch 拒绝路径在这些验收完成前继续保留，不改成无条件重新 attach。

## 10. 后端选择与部署配置

| 组件                  | 首选及替换边界                                                                                                                                             |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 关系数据库            | 先沿用 MySQL，减少迁移变量；已有 PostgreSQL 平台的部署可以选其适配器。当前问题不能通过换数据库类型直接解决。                                               |
| 消息分发              | 已有平台时优先 RocketMQ，承担多消费者和积压恢复；无平台时先启用 SQL 扫描器。Redis Streams 是短窗口场景的候选实现，仍需验证持久化、pending 消息恢复和容量。 |
| 浏览器续传            | 首版统一 SQL 批次日志；选择 Redis 适配器不意味着续传存储也必须再复制一份。                                                                                 |
| 大对象与 Session 资源 | 使用现有对象存储或符合写者约束的持久存储。开发环境可以用本地实现，不能据此宣称跨节点恢复。                                                                 |

后端选择发生在部署启动时，使用依赖注入和厂商迁移目录；这是本文提议的配置形状，不是当前已有配置：

```yaml
qwen:
  managed-agent:
    storage:
      backend: mysql # mysql | postgresql
    event-transport:
      backend: rocketmq # rocketmq | redis-streams | sql
    artifacts:
      backend: local # development only; production uses a durable provider
```

`sql` 表示不启用外部 EventTransport，由批次扫描器驱动物化。内存实现仅用于测试/开发。启动时校验所选适配器支持部署要求的确认、消费恢复和资源校验；缺能力就拒绝启用相应模式。凭证由部署配置注入，不进入公共事件或日志。

运行时不能按一次请求任意切换 MySQL/PG 或 MQ。切换需暂停写入、排空或保存检查点、迁移数据、核对序号与摘要，再切换并恢复；不能通过双跑工具或双写两个数据库模拟无损切换。

## 11. 故障语义

| 故障点                         | 处理与可承诺的边界                                                        |
| ------------------------------ | ------------------------------------------------------------------------- |
| Java 在批次提交前崩溃          | 从最后持久化源游标重取；源不可回放则报告缺口/恢复阻塞，未提交尾部无保证。 |
| 提交成功但尚未推 SSE           | 日志补发，浏览器按原序号去重。                                            |
| MQ 发送成功但 Relay 未标记     | 同 batch 重发，物化事务去重；不重复追加文本。                             |
| SSE 通知丢失或节点崩溃         | 节点水位核对或重连续传修复，浏览器不控制 Turn 生存期。                    |
| SQL 暂时不可写                 | 有界缓冲和背压；源无法可靠暂停/回放时显式失败，不继续承诺已接受。         |
| MQ 不可用                      | 已接受输出仍可由 SQL 支持展示；Outbox 有界积压，达到阈值停止新准入。      |
| 消费者乱序、死信或漏段         | 检查连续进度并补洞，无法补齐则暂停该 Session 投影；不推进 Snapshot 水位。 |
| 租约切换后旧 Java/Harness 回来 | 数据库接受事务和私有日志提交均校验 generation；MQ 顺序能力不承担此防护。  |
| 工具结果未知或 Workspace 缺失  | `recovery_blocked`，不自动执行第二次，也不创建空工作区冒充恢复。          |

所有查询、重放、资源下载与内部通知都保留租户鉴权。`X-Qwen-Tenant-Id` 是可信入口传递的范围，不是身份凭证。MQ 内部元数据和私有 Harness 记录不得直接透传前端；保留当前显式公开投影及敏感字段过滤。

## 12. 落地顺序与代码改造

| 阶段                           | 工作与退出条件                                                                                                                                                                                                                             |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| P0：契约与基线                 | **基础已实现。** 已有 `AgentStateStore`、有界入口批处理、幂等准入和提交后 Hub 直推；H2 与真实 MySQL 集成测试覆盖当前契约。性能基线和 PostgreSQL 对等能力仍待完成。                                                                             |
| P1：批次与直推                 | **基于 SQL 的切片已实现。** 已有稳定 Item/Part 身份、V2 投影表、连续进度/Snapshot 同事务物化、带 Snapshot 水位的公共 Item 列表，以及 WebShell 的 Snapshot 加尾部恢复。长输出写放大、Snapshot 分页保护和生产故障/性能证据仍待完成。                         |
| P2：传输与保留                 | 增加实际选中的 MQ 适配器、Outbox Relay、多实例通知及续传重置；物化核对通过后，才启用窗口清理。已有 RocketMQ 平台时在此接入。                                                                                                               |
| P3：恢复持久化                 | **参考分支 `34ea187c628c` 已接 Spring JDBC/Flyway 与 Runtime reconcile/attest。** 真实 MySQL 双 JVM及 fake Kubernetes 已有验证记录；继续集成 P2、补真实集群验收、Harness authority/资源 manifest、Workspace 恢复与回收屏障，不能据此开放完整 Harness 自动接管。 |
| P4：按测量决定是否改变接受路径 | 若 SQL 接受吞吐或 SQL 故障隔离不达标，先让 Harness/入口具备独立持久化源日志、单写者 fencing、稳定事件身份与重放确认，再设计 MQ 接受后直推、SQL 异步物化。此时必须重定控制事件与文本的统一顺序及公开游标，不能只替换 `acceptBatch` 的实现。 |

P4 是明确的后续设计门槛，不是当前接口已经实现的能力。当前不引入多套运行模式、通用查询 DSL、自动 MQ 热切换或新的 Java Agent 循环。

迁移采用增量表与逐 Session 的 `storageVersion`，老 Session 暂时保留旧事件路径，新 Session 灰度使用新路径。历史回填缺少稳定 Item 身份时只保留为旧 Transcript，不能猜测后删除原记录。旧客户端继续使用保留路径，具备新能力的客户端才能进入窗口清理模式。

灰度先做只读投影对比，绝不双发 Prompt/工具。回滚优先停止新模式准入并保留兼容读取；已有新模式 Session 继续由兼容服务处理或明确暂停。启用清理后，旧版本无法仅凭已经删掉的 delta 恢复历史，因此不能只回滚二进制。

## 13. 验收与待确认参数

验收应针对实际部署的 MySQL、PostgreSQL 和 MQ 版本，不以 H2 或内存适配器通过代替：

- 两个 JVM 同时提交相同幂等键、竞争 Turn 和租约，只有一次准入；失效 generation 不能推进源游标、事件或状态。
- 注入提交前后、发布确认前后、投影事务前后崩溃，核对事件、完整文本、终态和消费进度，既无静默缺口也无重复文本。
- 切换 Java 节点、丢通知、慢消费者、重连与 Snapshot 分页同时发生，验证缓冲到补发的衔接、游标过期与清理互斥。
- 多 Part 文本、工具/审批交错、取消和错误终态均保持边界；确认公开投影不包含私有内容。
- 清理时模拟必要消费者落后、Broker 提前清理和资源 pin；达到容量阈值前正确限流，仍可由保留日志补洞。
- 删除 Runtime 进程及临时 generation 目录后恢复同一 Workspace 和 Session；缺少资源或工具结果未知时明确阻塞，不重复执行。
- 各数据库适配器执行同一事务/幂等/CAS 测试；MQ 适配器执行同一确认丢失、重复、乱序和恢复测试；源码集成时再执行对应构建、类型检查和 E2E。

性能对比记录：首字延迟及段间延迟 p50/p95/p99、每 Session 事务/秒、SQL 实际字节与索引占用、重放吞吐、物化延迟、MQ 积压、每节点/SSE 连接缓冲和资源恢复耗时。本文没有跑性能实验，不声称固定倍数提升。

上线前需明确：现有 RocketMQ 平台及版本、活跃 Session 数与事件速率、续传窗口 `W`、最大可容忍积压、数据库/MQ 确认的故障保证、历史与资源保留期、允许的恢复点和恢复时间。接口和分阶段设计不依赖立刻确定这些数值；容量、清理和跨节点恢复的生产配置依赖它们。

参考现有方案：[双链路总方案](managed-agent-java-hosted-runtime.md)、[Session 存储](managed-agent-session-storage.md)、[Session/Harness/Runtime](managed-agent-session-harness-runtime.md)与[客户端和事件](managed-agent-client-surfaces.md)。本文补充其 Java 存储与公开事件边界，不把已有设计文档视作功能验证结果。
