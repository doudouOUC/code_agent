# Managed 自动任务、Channels 与子任务交付

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

wake、Monitor、loop的模型设置与原input绑定，永久输入丢失不无限续生continuation；临时故障仍等待。已合childWaitStarted只提前回答恢复load。共享External槽位的并发、drain与进程替换门禁未执行，不能将fixture定义当作调度容量或验收结果。 最新main还为委派增加原sourcePrompt/冻结审批revision的SQL重验，以及独立能力和显式isolation的LOCAL worktree新建分支；后者仅sent，不归到原跨WorkspacePR交付。

对照main `7efe2f06b0be`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23436](https://github.com/QwenLM/qwen-code/pull/23436)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23436|PR #23436]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23526](https://github.com/QwenLM/qwen-code/pull/23526)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23526|PR #23526]]。
- [#23577](https://github.com/QwenLM/qwen-code/pull/23577)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23577|PR #23577]]。
- [#23731](https://github.com/QwenLM/qwen-code/pull/23731)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23731|PR #23731]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

新建与既有Session委派保独立B上下文，busy B最多等待10分钟且不注入它当前Turn；不同effective approval不能临时收紧目标时拒绝。External持mount不能foreground等委派结果。running/unstarted及close debt各自有界扫描，仍保租约围栏。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#22970](https://github.com/QwenLM/qwen-code/pull/22970)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22970|PR #22970]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23224](https://github.com/QwenLM/qwen-code/pull/23224)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23224|PR #23224]]。
- [#23228](https://github.com/QwenLM/qwen-code/pull/23228)（closed）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23228|PR #23228]]。
- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23373](https://github.com/QwenLM/qwen-code/pull/23373)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23373|PR #23373]]。
- [#23385](https://github.com/QwenLM/qwen-code/pull/23385)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23385|PR #23385]]。
- [#23401](https://github.com/QwenLM/qwen-code/pull/23401)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23401|PR #23401]]。
- [#23420](https://github.com/QwenLM/qwen-code/pull/23420)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23420|PR #23420]]。
- [#23423](https://github.com/QwenLM/qwen-code/pull/23423)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23423|PR #23423]]。
- [#23433](https://github.com/QwenLM/qwen-code/pull/23433)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23433|PR #23433]]。
- [#23436](https://github.com/QwenLM/qwen-code/pull/23436)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23436|PR #23436]]。
- [#23474](https://github.com/QwenLM/qwen-code/pull/23474)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23474|PR #23474]]。
- [#23476](https://github.com/QwenLM/qwen-code/pull/23476)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23476|PR #23476]]。
- [#23482](https://github.com/QwenLM/qwen-code/pull/23482)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23482|PR #23482]]。
- [#23493](https://github.com/QwenLM/qwen-code/pull/23493)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23493|PR #23493]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23526](https://github.com/QwenLM/qwen-code/pull/23526)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23526|PR #23526]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

同Workspace子Agent取父Turn effort，不是当前Session默认；目标模型不同则最近tier且保严格pin。跨Workspace新独立Session的契约不等于可调用工具：Server dispatch/relay仍open，无Harness生产者。sent结果wakes、精确停止义务与flag关闭后的存量收尾只是候选范围。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。
- [#23130](https://github.com/QwenLM/qwen-code/pull/23130)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23130|PR #23130]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23158](https://github.com/QwenLM/qwen-code/pull/23158)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23158|PR #23158]]。
- [#23161](https://github.com/QwenLM/qwen-code/pull/23161)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23161|PR #23161]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23185](https://github.com/QwenLM/qwen-code/pull/23185)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23185|PR #23185]]。
- [#23193](https://github.com/QwenLM/qwen-code/pull/23193)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23193|PR #23193]]。
- [#23224](https://github.com/QwenLM/qwen-code/pull/23224)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23224|PR #23224]]。
- [#23228](https://github.com/QwenLM/qwen-code/pull/23228)（closed）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23228|PR #23228]]。
- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

后继Worker迁移仅新prompt入口启用；跨Workspace新Session、精确Turn取消和sent结果通知仍是设计计划，首片不排目标FIFO，按Session ID跟进及是否需要队列留Slice 2。不能用原同Workspace子Agent能力代替；带平台pin的公共子Agent限制仍保留。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22864](https://github.com/QwenLM/qwen-code/pull/22864)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22864|PR #22864]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#22959](https://github.com/QwenLM/qwen-code/pull/22959)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22959|PR #22959]]。
- [#22970](https://github.com/QwenLM/qwen-code/pull/22970)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22970|PR #22970]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

平台pin不能被空列表或后续完整选择删除；导入或初始配置失败则拒绝该创建请求。带平台pin的新Session关闭公共子Agent以避免漏平台Hook，不是全局关闭子Agent。未知原工具仍不重执行；容器替换需正证明，不是任意探测失败。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22773](https://github.com/QwenLM/qwen-code/pull/22773)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22773|PR #22773]]。
- [#22781](https://github.com/QwenLM/qwen-code/pull/22781)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22781|PR #22781]]。
- [#22786](https://github.com/QwenLM/qwen-code/pull/22786)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22786|PR #22786]]。
- [#22806](https://github.com/QwenLM/qwen-code/pull/22806)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22806|PR #22806]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22847](https://github.com/QwenLM/qwen-code/pull/22847)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22847|PR #22847]]。
- [#22864](https://github.com/QwenLM/qwen-code/pull/22864)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22864|PR #22864]]。
- [#22943](https://github.com/QwenLM/qwen-code/pull/22943)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22943|PR #22943]]。


## W52独立周更复核，2026-12-28

claim不足从未提交的首次/后续Turn继续路径已合入，但分别校验pristine初态或原native input证据。空闲压缩也沿原operation/demand截止计算，已经可能执行的工作不会因重试重新起预算或再提交。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22497](https://github.com/QwenLM/qwen-code/pull/22497)（open）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22497|PR #22497]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

无人等的空Session reservation过完整窗口后撤demand，活跃/有journal/lifecycle不走该例外。初始capacity失败可在严格初态继续；后续Turn失败恢复仍open。状态观察/重试预算不等于工具可重执行或退出完成保证。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22495](https://github.com/QwenLM/qwen-code/pull/22495)（merged）：被拒绝batch后内存committedSequence可能超过Store确认尾部，旧writer无法再提交取消/结算，重复recheck又可能重发模型。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22495|PR #22495]]。
- [#22546](https://github.com/QwenLM/qwen-code/pull/22546)（merged）：原prepareModel及模型恢复排除Hook Session，已保存模型请求不能在这些Session上恢复。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22546|PR #22546]]。
- [#22644](https://github.com/QwenLM/qwen-code/pull/22644)（merged）：原命令已退出，但同进程组后台子进程还占stdout/stderr，raw capture不能形成完整结束证明。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22644|PR #22644]]。
- [#22648](https://github.com/QwenLM/qwen-code/pull/22648)（merged）：短暂Broker失联导致正在运行的原工具被过早报告未知，prepare/ack的重复预算也需要合并而非重新起算。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22648|PR #22648]]。
- [#22651](https://github.com/QwenLM/qwen-code/pull/22651)（merged）：SQL标题已经持久化，通知一个没有Turn的Session却产生新claim demand，没人消费reservation。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22651|PR #22651]]。
- [#22654](https://github.com/QwenLM/qwen-code/pull/22654)（merged）：首Turn容量不足而从未提交，却被计作已有原生执行，阻止后续Turn或初始安装完成。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22654|PR #22654]]。
- [#22655](https://github.com/QwenLM/qwen-code/pull/22655)（merged）：无journal且无active Turn的初始调用离开后，poller仍给其反复保留placement，挤占容量。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22655|PR #22655]]。
- [#22659](https://github.com/QwenLM/qwen-code/pull/22659)（merged）：无未结input但旧writer已停止的resident拒绝新prompt，控制面仍以为attachment存在而不能冷开新writer。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22659|PR #22659]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（open）：手动压缩只接受resident ACTIVE head，正常空闲SEALED/released Session被拒绝，重建attachment又可能误重提已执行压缩。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（open）：已有历史的Session末次Turn容量不足未提交时，恢复只看最后SQL终态，找不到Harness可能仍持有的前一input。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22713](https://github.com/QwenLM/qwen-code/pull/22713)（merged）：Shell会停止原group内输出holder，旧故障fixture不再产生预期未知结果。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22713|PR #22713]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)、[#22479](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22479.md)、[#22482](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22482.md)、[#22485](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22485.md)、[#22493](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22493.md)、[#22495](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22495.md)、[#22497](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22497.md)、[#22515](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22515.md)、[#22546](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22546.md)。

Action/MCP parking Chart开关现已合入，默认false；原freeze/seal/owner证明不删。新的审批等待/Turn总deadline分别对Session创建与新Turn生效，等待用户也消耗总时间。私有导入worker在main，SQL导入队列/claim仍open。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)、[#22342](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22342.md)、[#22345](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22345.md)、[#22346](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22346.md)、[#22361](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22361.md)、[#22362](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22362.md)、[#22375](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22375.md)、[#22404](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22404.md)、[#22414](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22414.md)、[#22428](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22428.md)、[#22436](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22436.md)、[#22445](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22445.md)、[#22450](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22450.md)、[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)。

work poll上限从100回退32，仍保16MiB和Turn槽位。drain步骤handover已合，只限根Turn已保存工具结果；等待Action立即停靠仍open且Chart默认false。私有导入worker独立slots默认2，不等于Java已开始分派导入工作。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## External恢复、Drain交接与历史读优化，2026-12-25

北京时间12-24新增16个本人PR；W52累计72个，69 merged / 2 open / 1 closed，对照main `dbc335a20804`。69个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21991](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#22001](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22010](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22011](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22017](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22027](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22063](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22072](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22091](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22091.md)、[#22095](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22106](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22165](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22165.md)、[#22194](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22194.md)、[#22213](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22213.md)、[#22249](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22249.md)、[#22258](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22258.md)、[#22260](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22260.md)、[#22266](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22266.md)、[#22268](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22268.md)、[#22273](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22273.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)。

Java claim锁内重新看原demand，结束Turn不会仅因候选页陈旧再留新reservation。Harness drain保留在途请求并等待2.5秒claim窗口，load:null新claim交回；Chart可设drain秒数且grace再加15秒。数量上限、退出预算不是全局吞吐或完成保证，测试fixture变化不当作实测。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 数据库时钟、流式降载与常驻事件，2026-12-24

北京时间12-23新增27个本人PR；W52累计56个，53 merged / 2 open / 1 closed，对照main `b9013c266de4`。53个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21991](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#22001](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22010](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22011](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22017](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22027](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22063](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22072](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22091](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22091.md)、[#22095](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22106](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)。

后台claim due/lease/retry使用DB NOW与相对duration，业务日程now和gmt_modified不因此全迁移。消息按tenant+root树、child按tenant+parent各用4平台线程，组内保序、queue非空不重复加页；running step续租不等于能自动取消外部未知I/O。Action claim等待仅虚拟线程且live/未过期条件内不消耗失败attempt。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)。

已有claim/read优化保租约与tenant边界；等待holder/request改tenant分组IN不扩大集合。Turn input合批只限无Hook/workflow，运行副作用前仍flush；后续tool result hold只在紧邻model attempt且无checkpoint/Hook时。history热路取末条且两类写后不用正文不再缓存，durable恢复仍按需读取。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Journal合批、writer再准入与可选诊断候选，2026-12-22

北京时间12-21新增12个本人PR，归W52；9 merged / 3 open / 0 closed，对照main `932f68e11bf2`。9个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变各PR原始范围和创建周。

[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)。

21702非replayed admission复用刚完成worktree检查，21731首次run复用claim检查、recovery重入再查；Session锁序与取消例外保留。21748仅指定message/model/batch-plan可合批，cleanup、activation与lifecycle authority不混入，不把执行副作用改成可盲重试。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 压缩历史投影、诊断写入与大消息候选，2026-12-21

北京时间12-20新增10个本人PR，8 merged / 2 open；W51累计77 merged / 2 open / 0 closed，对照main `9d26a8cc75d1`。77个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21335](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21335.md)、[#21475](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)、[#21505](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21505.md)、[#21516](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21516.md)、[#21530](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21530.md)、[#21545](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21545.md)。

21516保同prompt、assistant先提交再guidance接续，轮首不重复claim；21505膨胀摘要不安装，只把该手动结果settled/noop。21545保parentUuid事件回退和模型轮次/恢复身份。优化只核实现与测试定义，无实际吞吐/端到端延迟结果。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21312](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21312.md)、[#21317](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21317.md)、[#21335](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21335.md)、[#21342](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21342.md)、[#21475](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)。

claim重试保同prompt/body与未消费语义，非所有POST重放。Hosted不再构造最终不用的本地工具，仍由Turn供应Workspace工具并保invocation guard。UserPromptSubmit exit2空stderr的输出归一只是候选，不把所有Hook失败或async都改成拒绝。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## guard锁序、分组Hooks与JDBC最终范围，2026-12-19

北京时间12-18新增7个本人PR，6 merged / 1 open；W51累计61 merged / 1 open / 0 closed，对照main `a13497a89386`。61个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20874](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#21245](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21245.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)。

sequential:true只串行声明组，不同组/parallel/async可同时执行；输入只组内链，结果仍声明序聚合。Hosted取消阻止组内后续派发，恢复只读取已结算child，原once和owner协议不变。21245省去已被后台联合检查覆盖的安全重复读，不能以此跳过过期/死亡holder围栏。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 元数据快读、事件锁域与分支迁移，2026-12-18

北京时间12-17新增8个本人PR，7 merged / 1 open；W51累计52 merged / 3 open / 0 closed，对照main `a644f4695a81`。merged中50个在main，2个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20967](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20967.md)、[#21081](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21081.md)。

普通事件批次锁Turn及必要的stream，终态仍锁Session根；原source/delta去重、lease条件推进和afterCommit发布保留。Session updatedAt不再随普通delta更新，消费者不应以它代替公开event sequence或Turn终态。wrapper事务删减不保证外层调用无事务，所有权守卫仍在。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## seal预算、游标推送与锁优化候选，2026-12-17

北京时间12-16新增10个本人PR，7 merged / 3 open；W51累计44 merged / 3 open / 0 closed，对照main `609b4b916fda`。merged中43个在main，1个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20842](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20842.md)、[#20844](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20844.md)、[#20854](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20854.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20863](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20863.md)、[#20874](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20889](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20889.md)。

cursor-only延后不拖公开事件、结算或park/flush，满批成功且cursor有进展才0延时续批。dev分支async命令running不等于结果成功；owner失败和sync路径仍原处理，不能作为main交付。模型fixture只测chat endpoint、忽略context GET，不是生产模型变更或负载验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 恢复镜像、流式收尾与Boot验收边界，2026-12-16

北京时间12-15新增14个本人PR均merged，W51累计37 merged / 0 open / 0 closed；对照main `cab776b00ca8`。本节替代旧日期重叠现状，保留原PR范围；四个原候选已合，历史候选措辞只记录旧快照。

[#20569](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20569.md)、[#20578](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20578.md)、[#20582](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20582.md)、[#20647](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20647.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20681](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20681.md)、[#20724](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20724.md)。

fresh poll防旧等待者占claim，boot门禁覆盖故障恢复，设计只记录第一阶段且第二阶段未开始。恢复镜像不保存全部进程状态；final output同事务快路排除Hooks和待处理tool results，保留guidance顺序。自动任务只对两种未交付placement错误返回可同key重试503，不证明mutation已成功。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20471](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20471.md)、[#20479](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20479.md)、[#20514](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20514.md)、[#20569](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20569.md)。

pull boot的存活期限为60秒，单Java按15秒节拍续写，减少逐Session短租的一部分成本，但仍保原调度/租约围栏；最长writer只在广告和配置允许时采用。丢placement驱逐不发远端monitor stop。20569仍open，仅提议把两个未交付placement拒绝转503并同key重试，不扩大所有409的重试面。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#20206](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20206.md)、[#20223](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20276](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20276.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)、[#20306](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20306.md)。

UserMessageDispatcher关闭补偿每10tick、ready/startNext每tick照旧；生命周期/side-query到期SQL直接用DB时钟。物化本地触发保1s fallback与原delta节拍。boot lease文档不作为已交付运行时优化或测得资源收益。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#20039](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20039.md)、[#20048](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20048.md)、[#20052](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20052.md)、[#20126](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20126.md)。

Action registration出现/消失会重臂独立idle计时，但仍需原certificate/teardown/CAS。停靠/唤醒在事务提交后计量，恢复延迟分dispatch sweep、cold store/total、driver start；并不自动解除放量门槛或承诺端到端时延。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 指令固定、热路径降载与临时文本对账，2026-12-12

北京时间12-11新增13个本人PR，均merged；W50累计71个，70 merged / 0 open / 1 closed；main `d55e7fb88be6`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19902](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19902.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#19963](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19963.md)、[#19975](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19975.md)。

首文本与结算wake保持single-flight和失败退避；连续同part delta后台物化默认固定延后2s、终态立即候选。Hosted批准span区分user/auto/system，后台子span仅覆盖实际dispatch；临时delta的park/flush仍是原lease和endproof约束。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 后台Trace、存储热锁与单次解码边界，2026-12-11

北京时间12-10新增18个本人PR：17 merged / 1 open / 0 closed；W50累计58个，56 merged / 1 open / 1 closed；main `7529f257a007`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19574](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19574.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19731](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19731.md)、[#19735](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19735.md)、[#19736](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19736.md)、[#19776](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19776.md)、[#19791](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19791.md)、[#19795](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19795.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)。

自动fire首次记录trace，重驱root+link；side-query与Channel保原持久身份。空heartbeat等原续租间隔但真实事件/结束标记即时。设计P95改为匹配吞吐门槛，无本次压测结果。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## Tracing、冷开恢复与P2-a最终范围，2026-12-10

北京时间12-09新增14个本人PR：13 merged / 0 open / 1 closed；W50累计40个，39 merged / 0 open / 1 closed；main `02e2dd895050`。本节覆盖下方旧日期中重叠的现状；关闭方案不算main能力，创建周和历史正文不移动。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19574](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19574.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)。

Turn/operation admission持久trace为后续派发关联，恢复不延长旧span生命；原SQL fencing不变。cold-open load占满槽或Turn槽零时短poll，取消/失败只在未提交时撤demand。P2-a bulk逐项touch CONTROL请求，不把admission当物理归档删除完成。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## ingest降载、ACP互通与Shell捕获，2026-12-09

北京时间12-08新增11个本人PR：10 merged / 1 open；W50累计26个，25 merged / 1 open / 0 closed；main `ad796ee67cdf`。本节明确覆盖下方旧日期中重叠的现状，保留原PR创建周及独立设计。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

整批push不再额外renew，但空/重复批仍续租；lease_live和writer快照不取代提交围栏。Shell已启动仍按原drain，not_started才可无EOF回收；快速verification等待保PENDING回退。ACP P2-a的批量archive/delete为逐项持久admission，不保证同步完成。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## W50首日：请求围栏、ACP与Hook输入，2026-12-08

北京时间12-07新建15个本人PR：13 merged / 2 open / 0 closed；主干对照 `5afe3392f9e7`。两个未合入PR仅登记当前open diff，本节覆盖下方旧日期中重叠的现状，不移动原创建周。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)。

缺turnSlots时维持原id顺序，恢复中的Turn占忙槽；新load:null claim后立即再poll，但仍保offered/loading去重和槽门。文本合并、ingest水位复用及批交付不创造跨副本硬配额。清理重放/rollback仅有新测试定义，本次没有运行或测量吞吐。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 验证命令见实现页；历史正文及独立设计保留。


## W49 周更复核，2026-12-07

独立核验北京时间11-30至12-06完整创建周，87个本人PR：86 merged / 0 open / 1 closed；86个merged均在main `085539c608d7`。本节覆盖下方日更中重叠的现状，旧日期快照及原PR范围保留。

[#19302](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md)、[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md)。

已合入的19302使死holder上的leased排队等待经原close收口，未交付、原lease与原Session围栏不变。请求交付先非prompt，再受turnSlots及原数量/字节预算约束。

当前main的忙槽集合还包括recoveredTurn；缺turnSlots保持兼容路径，child等待让槽，不是全局硬预留，也不是子代理模型轮次上限。

本次核对完整PR diff/changed files、固定head和最新main，仅执行文档与源码静态检查；未运行产品测试、构建、CI、MySQL、Hosted或部署/性能验收。验证入口见实现页。


## 请求预算、Turn槽位与模型轮次，2026-12-07

main `03ee6bfaef7f`；12-06新建本人PR新增7个，W49累计87个：84 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19270](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19270.md) 已合入：Session交付重启回复期限，leased fresh ingest可续排队；死holder修正仍open。

[#19280](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19280.md) 已合入：扩展maxTurns约束模型轮次，原prompt stamp延续恢复预算。

[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md) 已合入：可选并发Turn槽位门先保cancel/decision，parent等待child暂让槽。

[#19302](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md) 当前open diff：leased排队续期前查holder存活，死亡走原close而非无限续期。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 已合入：普通push在原writer/Session/Turn CAS条件下接纳遗失202。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 已合入：原Harness终态退休SDK prompt标记，下一prompt有界等待清理。

并发Turn槽按原Session去重，active parent在前台child等待期暂不占槽；SQL先交付cancel/decision等非prompt，满槽不靠prompt持续唤醒。不是全局硬配额或模型轮次上限；19302仍需候选验证原死holder等待能回到后继选择。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## Pull轮询、权限合入与ingest后续，2026-12-06

main `df5fbc2cd0a0`；12-05新建本人PR新增8个，W49累计80个：77 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19191](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19191.md) 已合入：ACCEPTING健康读不扫描计数，drain和metrics仍按原证明。

[#19194](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19194.md) 已合入：startedClaims只抑制原claim的立即答复，不撤销或重建placement。

[#19196](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19196.md) 已合入：chart可选maxSessions传入原CLI claim容量门。

[#19202](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19202.md) 已合入：副本内新claim串行，tenant guard超时后跳候选，保原身份锁序。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 当前open diff：普通push可在严格CAS前提下接纳遗失202；main仍原not_ready拒绝。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 当前open diff：原Harness终态证明退休SDK prompt标记，下一prompt有界等清理。

[#19251](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19251.md) 已合入：到期Session请求不再启动，ingest重试退避但不改原围栏。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 已合入：子代理模式受声明/父/策略上限，includeSubagents显式查询。

startedClaims只抑制同epoch原load的立即答复，不是load成功证明；claim串行只在本副本，竞争者仍处理requests/re-offers。19251已合入，跳过已到期有Session请求，不处理Session-free或中断已执行工作；ingest退避保原60秒not_ready终止边界。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## 锁优化后续与扩展权限边界，2026-12-05

main `e474234acb96`；12-04新建本人PR日更，新增10个，W49累计72个：68 merged / 3 open / 1 closed。本节取代旧日期重叠现状，保留原PR和创建周。

[#19139](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19139.md) 已合入：stall同时停止writer/activation续租，覆盖晚完成请求。

[#19144](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19144.md) 已合入：仅已请求drain且无其他阻断才重试，warm共享原预算。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 当前open diff：子代理模式取声明/父/策略最低权限，SQL重验原launch。

work-poll stall与warm重试分别受原watchdog和claim/preparation预算约束，不启动替代执行身份。子代理approvalMode候选只收窄原launch快照，plan/auto/bubble不新增child执行语义。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、MCP实进程、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期历史及独立调度设计保留。

## Pull无TCP与多副本部署/恢复，2026-12-04

main `5376e2a4b495`；12-03新建本人PR日更，新增19个，W49累计62个：60 merged / 2 open / 0 closed。本节取代旧日期重叠现状，保留原PR范围和创建周。

[#19001](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19001.md) 已合入：认领前核验原Session能力，channel锁按holder隔离。

[#19055](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19055.md) 已合入：unbound文本Turn不再启动Runtime准备future。

[#19060](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19060.md) 已合入：持久claim/hash恢复后向原holder尽力取消，无新认领。

[#19062](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19062.md) 已合入：cleanup共享节奏、wake前缀继续点，main V1累计56表。

[#19063](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19063.md) 已合入：Pull模式无TCP，原Express handler经内存HTTP分发，健康/排空转文件。

[#19076](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19076.md) 已合入：仅原holder的无attachment push，精确epoch缓存/heartbeat退役。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 已合入：P6统一Hosted Pull，后续main已共享契约/无TCP；非部署验收。

[#18979](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 已合入：有持久回读前提的authority历史淘汰，未报告堆实测。

19053把MySQL验证分unit/integration、Hosted分三组并精确查报告，旧ref回退完整集合；19085删该workflow重复daemon E2E腿及旧JDK腿。19055只跳过unbound文本Turn准备，绑定Workspace的认领/恢复不变。CI定义合入不等于本次已运行/通过。

本次核对完整changed files/patch、固定PR head和最新main，并执行文档引用/统计/源码静态审计。未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。 验证入口见实现页，旧日期历史及独立调度设计保留。

## P5交付与P6/ACP/内存候选边界，2026-12-03

main `d6a7128438d7`；本节为12-02新建PR日更，取代下方旧日期重叠现状，不改原PR范围或创建周。新增15个本人PR，W49累计43个：39 merged / 4 open / 0 closed。

[#18902](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18902.md) 仅设计/测试合入：零成员组合发布门禁定义，不登记未执行的验收结果。

[#18915](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18915.md) 已合入：Runtime 准备/重试也消耗同一 claim 预算，补发布边界测试。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 当前 open diff：已有 Pull-only 重构代码和配置清理，main 尚未删除 Push。

[#18953](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18953.md) 已合入：Turn lease/重试/ingest 同 DB时间域，非所有业务时钟迁移。

[#18979](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 当前 open diff：有持久回读前提的历史淘汰，未报告堆内存实测收益。

main仍50表且保混合/Push路径；18948候选才删除静态发现/配置并统一holder调度。18930已让具备对象存储/feature的pull-only包准备走签名链接，不能再用旧“包准备仍依赖Push”描述当前main。18953仅派发lease/retry/ingest统一DBclock，claim/preparation与业务时间不可混同。

18886仅参考Chart打开pool/work-pull/first-placement/ingest并把db/harnessContract纳入readiness，两个Harness仍同Pod共享信任域。18942已移除sessionCreateWarm，首Turn准备仍在。18878已合入配置解析/元数据扫描修复，但未独立重验CI。P6新claim-deadline路径只是open候选。

18924只对unbound创建的真正deadlock victim重试最多3次；18926删除时共用10秒异步Hook排空窗口；18972按原请求/绑定退役清进程缓存，SQL失败保留未知槽；18994只放行零活动dedicated binding。原身份、原执行与终止证明均未放宽。

本次核对完整 changed files/patch、固定 PR head 与最新 main，并执行文档引用、统计及源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、OSS、Kubernetes、provider、性能或浏览器验收。各验证入口见对应实现文档，保留下方旧日期历史及独立调度设计。

## P3/P5后续实现、ACP与CI边界，2026-12-02

main `0155cf6e140f`；本节为12-01新建PR日更，取代下方旧日期重叠现状，不改原PR范围/创建周。新增16个本人PR；W49累计28个，27 merged / 1 open / 0 closed。

[#18797](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18797.md) 仅测试/设计合入：四模式同负载测量定义，不登记未执行的性能结果。

[#18803](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18803.md) 已合入：消息队列内外事务使用 READ COMMITTED，保留 Session 锁与原幂等。

[#18808](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18808.md) 已合入：共享50ms批量唤醒，保SQL权威、5秒安全重查和协商100ms检查。

[#18819](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18819.md) 仅设计合入：P5首发计划；后续实现与发布验收分开记录。

[#18822](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18822.md) 仅测试合入：记录停滞/drain后恢复位置，原用例只验证安全对照。

[#18825](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18825.md) 已合入：空池pull-only、首poller契约、可选readiness贡献及默认120秒claim期限。

[#18837](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18837.md) 已合入：数据库级需求数/最老年龄gauge，5秒缓存、失败NaN；非autoscaler。

[#18839](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18839.md) 已合入：load先于请求、quiescing claim归还、虚拟线程同drive等待；不改停滞/lease窗口。

[#18845](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18845.md) 已合入：原operation围栏下生命周期placement-only claim，close无holder不伪造回答。

[#18870](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18870.md) 已合入：holder上的side-query/client-files，路径限定剥凭据、原身份与nonce派生恢复。

P3.3已用50ms共享SQL tick唤醒请求、claim与长轮询，普通等待保5秒安全重查，协商仍100ms；SQL状态/围栏仍是权威，不是50ms端到端保证。P5已交付空池契约、原操作/lifecycle认领、side-query/client-files路由与凭据恢复；package preparation仍依赖push成员。Java dispatcher、共享Bearer、进程内contract与混合模式代码仍在，不是P6删除Push或独立poller身份。

空池pool需work-pull、ingest、first-placement及原Store/binding-key前置，默认开关仍关闭；120秒claim期限与harnessContract health不自动完成部署readiness配置。需求gauge为数据库全局值，各Java重复报告，跨副本应去重而非相加；5秒缓存、失败NaN，无autoscaler政策。

本次完整核对 changed files/patch、固定 PR head 与 main，执行文档引用/统计/源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、provider、性能或浏览器验收。 保留下方旧日期历史与独立调度设计。

## P1.2接线、P3前两步与外部Runtime恢复，2026-12-01

main `347961396523`；本节按11-30创建窗口整理，重叠现状取代下方旧日期“holder尚未接线”等口径，保留各PR原范围与历史。W49新增12个本人PR，均merged main；不移动旧周PR。

[#18690](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18690.md) 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。

[#18705](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18705.md) 已合入：pull-held原Turn lease先交接再events/push，取消经通道并保单终态。

[#18708](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18708.md) 已合入：ingest/能力门下允许池外poller，既有holder在关claim后仍可收请求。

[#18722](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18722.md) 仅设计合入：P3.0–3.3分片；后续容量/首次认领实现另案，不等于测量验收。

[#18736](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18736.md) 已合入：可选常驻claim上限，去重resident/opening；不限制push create或驱逐。

[#18737](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18737.md) 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。

P1.2现在有SDK注入→SQL请求→私有poll→原loopback→reply链路；pull-held的原stream入口改为先交Turn lease再events/push，取消保holder并跨Java节流。池外poller须ingest/能力门，poll文档缓存60秒，45秒停滞停止writer续租；共享Bearer仍属同信任域。client-files注册不能恢复token而拒走通道，side query/包准备和无live holder的lifecycle仍有push依赖。不是全局无Java执行、逐实例认证或已完成部署验收。

P3.1可选QWEN_HOSTED_HARNESS_MAX_SESSIONS只限制claim，resident/opening去重，不限制push create。P3.2首次放置开关默认false，须work-pull/ingest及近60秒报告空slot的first-placement/1 poller；无head用load:null，原create经通道，保30秒reservation/fallback与虚拟线程最多2秒SQL短等。P3.0/P3.3的测量/信号优化不据设计或合入声称完成。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## P1.1调度与P1.2后续边界，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

本次只做完整周分页、PR文件/patch与源码、格式/引用/命令静态复核；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。后续main事实不倒算为本周PR原始diff，也不新增窗口外/其他作者PR条目。

## P1.1 CLI、公开 Skills 与 P1.2 候选，2026-11-30

main `e890893740a8`；本节整理11-29日更，重叠状态和能力取代旧日期口径。

[#18624](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18624.md) 已合入：4线程offer、独立超时、同boot串行与100候选窗口；原容量/claim门不变。

[#18626](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md) 已合入：opt-in CLI广告/轮询、容量门、reservation去重与self-load，补齐P1.1；非P1.2去直连。

[#18650](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18650.md) 仅测试合入：双Java/健康双Harness、lost claim回复及旧writer fence的P1.1定义；本次未执行。

[#18671](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18671.md) 仅测试合入：双Java故障、批次重放/乱序、取消及stream/ingest事件等价定义；无本次测量结果。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md) 当前open：request持久化/凭据恢复、full poll与CLI executor已有代码，但feature广告/Java transport/reply面未齐。

18626已补work-pull/1广告与实际CLI loop：显式work URL/instance、cold-open余量、Bearer/契约、self-load、原reservation去重；Java harness-pull仍默认关闭，配置匹配后P1.1成立。18624隔离慢attempt并保同boot串行；18650仅给出跨Java/健康双Harness测试定义，P1.1仍可直连静态成员。此处取代旧日期“CLI poller尚缺”，不等价P1.2。

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。

[#18557](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18557.md) 已合入：默认关闭的fresh ingest选择、原子RUNNING owner转交、取消优先认领和重放202推送；非全量无stream。

[#18559](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18559.md) 已合入：默认关闭MySQL-only GC wake，SQL任务权威和1秒polling兜底；不含全量清理/receipt裁剪。

[#18561](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18561.md) 仅设计合入：P1.1 claim与P1.2 holder通道分开；后续服务端已部分实现，CLI poller仍缺。

[#18592](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18592.md) 已合入：默认关闭P1.1私有poll/claim与30秒push fallback；当前CLI poller和P1.2 holder通道仍未实现。

[#18594](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18594.md) CI定义已合入：MQ case强制参数、精确method选择与报告fail-closed；非本次实测CI通过。

event-ingest.enabled现在已由18557接到fresh submit与原子RUNNING owner转交，默认false；成功后Java不再为该Turn开stream，取消仍可立即认领，重放202重启推送。关闭/能力不足及已有恢复保stream；这取代旧日期“尚未接线”，不代表部署已开启或Java死亡连续执行已验。

P1.1的30秒DB reservation、私有poll、静态成员容量门与30秒push fallback已合；harness-pull.enabled默认false。当前CLI/Core没有work-pull/1广告或poll loop，P1.2 holder-channel/请求回复表和未配置成员仍仅设计，不能把服务端片段说成已运行的完整pull或取消Java直连。

GC MQ为默认关闭的MySQL-only wake：SQL operation/claim/generation/cursor仍权威，DELETE完成后尽力发独立DELAY topic/普通group，1秒polling保漏消息/后续页/lease恢复。worker可分离，三配置全空polling-only、部分配置拒启动；不实现外部对象清理或30-kind receipt裁剪。18594让CI强制精确case与报告，18608固定source索引；本次均未执行。

本次仅完整diff/文件、源码、引用、格式和命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及现有调度设计，createdAt归属周不变。

## 共享 Broker 入口与事件 ingest 前两片，2026-11-28

main `95502a5c27b9`；本节更新11-27日更，重叠状态、配置和路径取代下方旧日期口径。

[#18463](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18463.md) 已合入：execution poll的类型化网络/超时错误进入原Turn恢复，CANCEL_REQUESTED补重观察；非任意异常放行。

[#18509](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18509.md) 已合入：Store接收端与共用recorder，保writer/Turn owner和cursor；Java fresh提交选择/lease handoff仍未接线。

[#18519](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18519.md) 已合入：显式eventDelivery的Harness条件推送/heartbeat与封存marker；Java正常调度选择和owner转交尚缺。

ingest接收端要求原writer/placement和harness:boot Turn owner，条件推送器只在显式eventDelivery请求启动。Java/SDK正常提交选择与owner handoff尚缺，设计的开关也未接线；正常Turn仍用consumeStream，不是已启用的pull scheduling或无驻留Java执行。sealed park marker是一次尝试，失败仍依赖原lease恢复。

本次仅文档/源码静态核验，未运行产品测试、构建、typecheck、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及已有调度设计，不改createdAt周归属。

## 多实例恢复与停靠释放，2026-11-27

main `afcc98595ac6`；本节更新11-26日更，重叠状态/实现取代下方旧日期观察。

[#18353](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 已合入：最终为Shell/Hook/MCP闭合记录校验和publisher generation fencing；早期身份读取补丁不在最终diff。

[#18404](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18404.md) 已合入：协商后quiesce→seal→可重试ownership release；离任回收仍需精确SQL租约/seal证明。

[#18410](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18410.md) 仅测试合入：健康双成员、旧lease未到期的Allow/Deny交接矩阵；不是本次实测通过。

[#18414](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18414.md) 仅双语设计更新：Stages0–5交付状态与剩余CI/发布测量分开，不新增运行时支持。

[#18419](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18419.md) 已合入：原wake prompt上限统一128并扩展验收定义/CI预算；不改原身份或提供升级链。

[#18453](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18453.md) 已合入：审批恢复也重接后台publisher，settled Monitor精确释放旧hold并规范cleanup commandId。

[#18455](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18455.md) 已合入：原prompt限定的Broker恢复标记与精确解block，外部EXECUTING有界重观察；未独立failover验收。

18353最终已撤出早期身份读取补丁，交付恢复记录闭合校验与publisher fencing。placement释放不是抢占活writer；池回收仍需SQL seal/lease证明，单Pod双Harness不是跨机HA。action-parking仍默认关闭，chart只显式开wake dispatch。18455已合入原Turn限定的Broker恢复链；测试定义仍不代替真实failover验收。

本次仅文档/源码静态核验，未执行产品测试、构建、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留完整旧日期史料和createdAt周归属，不采用旧段状态作为当前承诺。

## S8a、职责拆分与验收边界，2026-11-26

main `be11490df47e`；本节更新11-25日更。

[#18276](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18276.md) 仅测试/fixture合入：原证书、SQL与真实Harness换代矩阵；当前登记修复18353仍open，未独立验收。

[#18279](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18279.md) 仅设计/前置测试合入：固定definition识别Shell两lane与原reservation，生产放行另由18303实现。

[#18290](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18290.md) 已合入：16职责模块、原注册顺序/状态作用域与re-export保留；非新协议或pull调度实现。

[#18303](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18303.md) 已合入：固定definition与lane识别version0公共Shell原计划，保team-lead/派发后/公共Shell+MCP等边界。

当前public Shell version0按原definition/profile/captureBytes识别两lane，仅派发前等待；background只有publication lane。公共Shell+MCP仍被idle谓词阻止，MCP profile原等待与之不同。action-parking仍默认关闭且依赖wake dispatch，不能由测试合入推断启用或验收。18353仅当前open登记前置修复。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。

[#18151](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18151.md) 仅设计与实施前测试合入：按冷恢复前提分切片扩大停靠，未一次实现图片/wake/Hooks/MCP 等能力。

[#18157](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18157.md) 已合入：共享冷恢复形状门、持久等待携 typed refusal 注册，按每个等待首个原因计数，不放开既有禁区。

[#18164](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18164.md) 已合入：原附件存在可恢复为空文本，按undefined区分缺失，保原形状/证书门。

[#18166](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18166.md) 已合入：command-step真实freeze与共享恢复shape，最终补bare-load保护；后续Hooks/MCP另案。

[#18170](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18170.md) 已合入：原wake审批优先恢复；传输暂态重试，持久拒绝走aftermath，不误确认child消费。

[#18186](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18186.md) 仅设计修正合入：原回收保护要求后续由18234实现，受限MCP审批由18236接线。

[#18187](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18187.md) 已合入：后台能力随 grant 协商，staged wake 使证书立即到期而保留原身份，事务解除 SQL 停靠。

[#18194](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18194.md) 已合入：wake owner 证书和 grant，不新建 ma_turn；按原输入/审批修订唤醒并保 cleanup 边界。

[#18203](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18203.md) 已合入：共享 wake 来源集增加channel/pr_event，复用原审批恢复，不重跑新输入。

[#18218](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18218.md) 仅设计/测试合入：核配置owner与启动Hook/原prompt历史；不等于新增原生Hooks停靠代码。

[#18224](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18224.md) 已合入：去lineage专属拒绝，relay对closing/open_busy保lease无损重试；父等子仍非本范围。

[#18231](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18231.md) 仅设计/测试合入：核public-children既有Shell原reservation恢复，不新增普通Shell停靠。

[#18234](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18234.md) 已合入：sealedFor仅给无Action证书的owner回收证明，idle/expedite共用。

[#18236](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18236.md) 已合入：owner限定、Hook结果digest只读恢复、MCP原目录/输入核对及bare-load保护；非任意Hooks/MCP放行。

当前资格不再沿用旧日期段的图片/lineage/wake/Hooks/MCP一概拒绝：原输入、保存计划、owner、Hook结果和MCP原目录仍逐项校验。wake owner无SQL Turn，background staged wake保原证书并使其到期；command-step wake、activation Hook owner等仍拒绝。action-parking默认关闭且要求wake-dispatch，MCP还需可保留连接；不等于部署已开启。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## W48 恢复与停靠覆盖增量，2026-11-24

main `2fef40262f36`；本节更新北京时间11-23创建的个人PR，保留旧日期史料，重叠状态与实现边界以本快照为准。

[#18151](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18151.md) 仅设计与实施前测试合入：按冷恢复前提分切片扩大停靠，未一次实现图片/wake/Hooks/MCP 等能力。

[#18157](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18157.md) 已合入：共享冷恢复形状门、持久等待携 typed refusal 注册，按每个等待首个原因计数，不放开既有禁区。

[#18164](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18164.md) 当前 open：原附件输入可恢复为空文本，统一缺失判定；main 尚不承诺纯图片等待停靠。

[#18166](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18166.md) 当前 open：真实冻结 command-step waiter，共享扩展恢复形状门；普通 Hooks/MCP 批次不因此开放。

[#18170](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18170.md) 当前 open：部分 wake 来源优先恢复原 await_action；与main已合的取消/推进 fallback 是不同路径。

[#18172](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18172.md) 已合入：await_action 原 Action 取消并推进等待，未读到持久 verdict 不消费输入；不是恢复原审批。

[#18173](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18173.md) 已合入：内部受契约中间件保护的 metrics 接真实 suspensionStats，保可选回调兼容，不改变停靠门。

[#18186](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18186.md) 仅文档修正合入：MCP Action park回收豁免是S6待实施项，不是现有Broker能力。

原Phase4仍默认关闭，当前main保留文本、command-step、wake-owned、Hooks/MCP等相应门；图片/command-step/恢复wake等待的候选不等于已扩大停靠覆盖。设计的MCP owner回收保护也尚未接线。

本次仅完整diff、源码/测试定义与文档静态核验，未运行产品测试、构建、CI、MySQL、Hosted、provider、OSS、性能或浏览器验收。

## W47 周更：Action parking 最终实现，2026-11-23

main `d4b28087f457`，本节为周一上午独立周更快照，取代此前日更中的重叠状态与代码边界；旧日期记录保留。

[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 已合入最终版（+2627/-129，48文件）：持久可恢复审批/提问等待在原 prompt 文本、唯一根输入、无 Hooks/MCP/command-step 等资格下冻结，resolution 计数和 polling 竞争拒绝走可逆回滚。seal 固定 prompt/较早到期与可选 approval revision；staged wake 事务会清停靠字段，普通 park CAS 释放派发租约而保 RUNNING Turn及Runtime成员资格。审批/规则变更仅凭完整证书且唯一活工作豁免对应 busy gate；Public/WebShell 隐藏内部停靠 errorCode，恢复视图仍为 turn_active，不因证书已清而报 ready。默认 action-parking.enabled=false，开启仍要求 wake-dispatch。

main V1仍48业务表、无数字storage reader协商，已包含3个Action停靠列；同表数不证明候选列/索引/编码兼容，开发catalog重建而无升级链。本次仅文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## Phase 3b 已合入、Action parking 与身份迁移候选，2026-11-23

main `ad61a4f41030`：[#17953](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 已合入最终版（+10394/-180，75文件）：worker后台捕获、单拉取者staging和先attach后drain已在 main，runtime-observation默认关闭且后台挂起还要求wakeDispatch等原能力。段128KiB、每页最多256描述、逐段revision，512KiB请求/8MiB outbox；有界stage、资源原子持久及提交后ack仍需真实故障/容量验收，不保留早期候选一段一页或独立协议标签口径。

[#18047](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18047.md) 仅设计合入：冻结可恢复 waiter、seal 证书、Turn CAS/解除停靠与原 G3 恢复；运行时代码另见 open #18115。

[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 当前 open：WeakMap 注册/冻结 waiter、带 prompt/expiry/revision 的 seal、Turn CAS 和事务解除停靠；默认关闭且要求 wake dispatch。

当前 main V1 为48业务表、无数字reader协商；Action parking及完整身份迁移候选不是 main 承诺。旧日期段保留，重叠状态、列/索引、路径及阶段边界以本节为准，PR 按 createdAt 固定归属周。本次仅静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## 同行键清理、被动唤醒与后台观测候选，2026-11-22

main `14b52c7e1606`：[#17953](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 当前 open：worker 捕获/outbox、Broker 单拉取者 staging、先 attach 后 drain 和后台 seal 候选；main 无第48表及3b接线。

[#17954](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17954.md) 已合入：共享 wake eligibility 谓词逐条件回归，原 stamp/recovery 断言复用到两个 MySqlIT；非本次执行证明。

[#17955](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17955.md) 已合入：transport 改 recoverForWake，去 ALREADY_ATTACHED；NOT_DUE 和失败后 live-writer 复核保留。

当前 main 仍47业务表、无数字reader协商；原3a到期仍active的描述已由 transport passive 修正取代。3b仅 open 候选，不把设计或测试定义当已部署能力。

本次仅核完整 diff/文件、源码与测试定义并静态审计，未运行产品、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期段，重叠状态、键路径与方案以本节为准，createdAt 周归属不变。

## 版本事实、wake戳与恢复收敛，2026-11-21

main `0ca8266fff86`：[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md)已合入最终+5800/-724、73文件：保SQL/GC/未知PUT债务边界，最终撤回PUBLIC Session的channel scope-key join，发现SQL移ChildResultRelayQueries；后续正文回收见17907。原规模不计后续PR。

[#17869](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17869.md) 原3a的独立dispatcher/四态proof/不入缓存路线由seal-time wake stamp替代，后续17908有代码；本 PR 仅为设计交付，不把历史H2复现当MySQL验收。

[#17908](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17908.md) 默认wake-dispatch.enabled=false，acquire/renew grant广告后才放行未来未尝试wake。正常seal认证精确revision，acquire清戳；现有兜底到期跳proof后被动load，无戳保旧证明。transport未来/空pending给NOT_DUE，到期仍原activateForWake；不新增dispatcher。

[#17912](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17912.md) 独立3b仍仅提案：worker捕获/Monitor策略/有序outbox，Broker现有租约下拉取stage，先attach后drain、稳定record水位幂等及仅排空终态wake。取代父设计持久worker授权/三方交接；stage原始字节不先于journal提交删，无3b运行时接线。

本次仅核完整diff/文件、源码与测试定义并做静态审计；未运行产品、构建、CI、MySQL、Hosted、OSS、性能、provider或浏览器验收。保留旧日期段，重叠状态/路径/reader与方案以本节为准，不移动createdAt周归属。

## MCP挂起保活与SQL候选，2026-11-20

main `41f98a638dc4`：[#17805](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17805.md) 仅双语Phase 3设计合入：3a提议head到期提示、四态proof、完整仅未来证明不占缓存、已知且到期扫描和一律被动recoverForWake；ready/seal要冷态可重导的逐输入未尝试证明。3b独立后续要求原始字节staging、已接收/已持久位置、幂等重传、稳定身份/代际授权及只探测后台hold。两能力门/常量均非当前配置；pending notBefore与活后台仍阻挂起，无第二journal writer，性能比例尚未实测。

[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md) 当前 open diff，不能作为 main 能力承诺：canonical键/窄投影/EXISTS、UNION两臂先有序LIMIT、请求内授权去重与32事务聚合，保原鉴权/预算；automation的is_run_terminal由projection与root锁下结算维护，active计数单SQL、blocking候选keyset。退役直接enqueue/撤queued，补偿按32源id固定轮次且活行也推进。pack新增PUT闭合/active range键，十分钟过期只退役，未知PUT保删除债务；对象IO在短事务外，同长摘要见证闭合后才收对象与精确SQL身份，Session GC等pack债务。不是纯索引改动，也不是实测容量承诺。

本次只核diff、完整文件、源码与测试定义，未运行产品、CI、MySQL、Hosted、OSS、provider、浏览器或性能验收。下方日期段保留历史；重叠状态、表数与路径以本节为准，不移动createdAt归属周。

## 主干存储与生命周期边界，2026-11-12

main `3c0140f98c26`：[#16826](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16826.md) 已合入共享 bodyCode、结构化 getErrorCode 优先、cause 保留和 stdout 虚拟线程；存储 Skills reader 将非 session_skills_conflict 异常规范到该 409 code，caller admission 仍保原词汇。最终 diff 没有取消键回收，不能将本 PR 描述为取消泄漏已修复。[#16827](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16827.md) 的请求内 occurrence 复用仍保持，不新增跨请求缓存。

本次只核代码、diff、文件和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台故障验收。下方旧日期内容保留历史；与本节重叠的状态、schema、已删除路径和实现边界以本节为准。

## 原 occurrence 复用与错误分类候选，2026-11-11

main `74b8cde46612` 的 [#16827](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16827.md) 已合入 `ManagedAutomationService.run` 一次读取 settled occurrence 并同时用于 skipped/reason，配合 `ChildWorktreeGit.apply` 和 `RuntimeBrokerService.releasedSession` 的本次事实复用，不增加跨请求缓存/快照保证，不改原代际或终态判定，收益尚未测量。

[#16826](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16826.md) 当前 open diff，不能作为 main 能力承诺：AutomationScanner 与 Channel 优先 `HarnessHttpFailure.getErrorCode()`，无值才由共享 `HarnessConflictCodes.bodyCode` 提取；ManagedAutomationService 对 lastError 使用同一提取器。正则容忍空白和完整 code 后截断，未取到仍用原 unknown/failed 分类，不重派发未知操作，也不是通用 JSON 解析器。最新 head 已撤取消键回收，不登记取消泄漏修复。

本次只核源码/diff/测试定义，未运行自动任务、Channel、产品/CI 或性能测试。下方带日期内容保留历史，本节仅覆盖上述本周 PR。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 最终已合入 Mem0，合入提交标题虽保留 Holo，实际适配器为 Mem0；显式 memory_store_id、owner_only、原 receipt/unknown 与默认关闭保持，不隐式给 child/automation 继承。[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 自助安装已合入；[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 仍为目标 main 的 open OAuth 候选，默认关闭且不支持 unattended/child 隐式委托。召回凭据模式过滤不是任意秘密检测，外部 Mem0 与定时任务均未由本次验收。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 个人记忆改用 Mem0，OAuth 独立切片，2026-11-09

main `9da77be628da`：[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 open diff 已替换为 Mem0MemoryProvider：tenant+actor Store、不可变 memory_store_id/owner_only、SQL 归属/墓碑/receipt 与短事务 fencing 保留。Token 鉴权、v2 search user_id filter、v1 infer=false add，get/delete 核原 scope/完整内容，写后回读，不完整/异步 ADD 或结果丢失保 unknown 不盲重试；5 秒/64 KiB HTTP 有界。最新 head 召回 query 去 Shell 续行并拒绝 MYSQL_PWD、curl user、redis-cli -a/--pass 等凭据形式，命中不发召回，但不是任意秘密检测。默认关闭、真实用户输入有界召回不可信参考，不是自动抽取/team memory。[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 已不含 OAuth；个人 HTTP 授权在依赖它的 [#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 当前 open diff，禁 unattended 隐式委托，不改变既有 automation 默认值。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## 个人 Holo 记忆候选，2026-11-08

main `a32684604a12`：[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 open diff：认证 tenant+actor 一个个人 Store，显式 Session memory_store_id、不可变 owner_only 绑定，省略关闭，部署 memory.enabled 默认 false。SQL 管归属/墓碑/receipt，Holo 保存正文；writer/generation 在短事务核验，外部 I/O 在事务外，unknown 写不自动重试。真实用户输入召回有界不可信上下文，四个 context_* 工具只按显式要求保存/删除，infer=false，子上下文可私有但不自动继承 Store，Workspace 文件仍共享。不是全量自动抽取/Dream/team memory；需要真实 Holo/隐私/恢复验收。[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 open diff 的个人 MCP OAuth 是另一种 grant，不隐式委托给 child/channel/automation，不能用此候选改变 [#16448](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16448.md) 已合入的宿主 automation 默认值。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## 宿主开关默认启用，2026-11-07

main `45cde869985a`：[#16448](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16448.md) 已将 ManagedAgentProperties.Automation.enabled 和 shipped application.yml 的 QWEN_MANAGED_AGENT_AUTOMATION_ENABLED fallback 改为 true；显式该环境变量或 qwen.managed-agent.automation.enabled=false 仍关闭，scan 10s/lease 60s/late tolerance 5m/lookback 24h/slots 1000/concurrency 与 scanner threads 各 4 保原值。只改宿主扫描总开关，原 disabled schedule、Session mode、gate、claim/revision/幂等与 Runtime 能力不被绕过；也不表示下方完整 Channels/Goal/Live/交付目标已完成。升级前检查已 armed 任务，需静默时显式 false。AutomationScannerTest 显式禁真实自动 scanner 以隔离手动 fake，不代表线上默认仍关闭。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实模型或平台测试；下方带日期内容保留历史口径。

> **阶段 H 统一设计（2026-09-20，HTML v1.7）：** 本文保留 Channels、Schedule、child/team/memory 的字段级契约；它们与 MCP、Hooks、后台 Shell、Monitor 的共同 owner、任务投影、Runtime hold 和 H0～H6 顺序见[扩展运行时设计](managed-agent-extension-runtime.md)。

> **HTML 对齐（2026-09-18）：** 领域准入、幂等、父接受、取消和交付语义继续复用。HTML 第一阶段将 Channel、Scheduled Task 等用途留在 Legacy，完整扩展按阶段 H 逐项迁移；执行记录与 Java 公共投影分开，不能提前把全部领域状态搬成 Java 首阶段 Session authority。以[HTML 双链路基准](managed-agent-dual-path-architecture.html)与[Markdown 方案](managed-agent-java-hosted-runtime.md)为准。

更新日期：2026-09-11；生产源码基线 `a836081466`，前版设计 `4cacfbd0ed`。本文定义[全量设计](managed-agent-full-design.md)的 C10/C11/C12：Channels 入站和交付，定时与内部继续，child/background/memory。以下新增协议、持久记录和恢复流程均待实现，已有实验或限定场景验证不证明本稿完成。首阶段仍延期这些能力的完整迁移；全量设计在本文给出，不延期决定其职责和失败语义。

记录采用[Session 存储](managed-agent-session-storage.md)，执行与关闭采用[coordinator](managed-agent-coordinator.md)和[私有控制协议](managed-agent-control-protocol.md)。worker/daemon 重启与平台保证采用[恢复规范](managed-agent-recovery-operations.md)，不由领域账本推断物理成功。

## 1. 当前实现与迁移接缝

源码位置均相对仓库根；本表描述当前事实，后续各节定义目标契约。

| 链路                   | 当前事实及源码位置                                                                                                                                                                                                                                                                                                                                                   | 迁移必须覆盖的差异                                                                                     |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Channel 路由           | `packages/channels/base/src/SessionRouter.ts:116` 支持 user、thread、chat_thread、single；`:156` 同路由共享创建 Promise。`ChannelBase.ts:5958` 使用实例名、sender/chat/thread/cwd，命名任务另有选中绑定。                                                                                                                                                            | 保留原 scope 和过期 route token 隔离；建立可恢复路由，展示身份不替代认证实例身份。                     |
| Channel 附件和回答     | `ChannelBase.ts:6088` 图片传 bridge，其他落盘附件把路径写入 prompt。`DaemonChannelBridge.ts:527,627,651` 上传后准入，仅确定未准入回滚；`:668` 发 stopReason 事件，prompt 返回聚合 string。                                                                                                                                                                           | 远端使用资源引用；完整正式内容不能再压成字符串；未知准入保留附件并查询。                               |
| Channel 取消和发送     | `ChannelBase.ts:6404,6453` 记录 sender owner，pending cancel 暂存 chunks；`:6519,6544` 正常发送后不把已发结果改为 cancelled；`:6612` 等 block sends drain 后清本 turn 状态。                                                                                                                                                                                         | 分开计算终态、外部交付及清理；迟到旧 turn 不影响新路由和发送。                                         |
| 主动交付               | `packages/cli/src/runtime/channel-delivery-ipc.ts:44` 为 deliveryId/channelName/user或chat/text；`commands/channel/daemon-worker.ts:760,1067` 使用 IPC id 和内存 Map；`serve/channel-delivery-authorization.ts:56,112` 一次 consume 授权，scheduled 身份为 taskId:firedAt。                                                                                          | 当前没有重启后强 receipt/dedupe；改成持久授权消费、outbox 和逐段发送结果。                             |
| 手动定时               | `serve/routes/scheduled-tasks.ts:1667` persistent `/run` 只登记，per_run 由 daemon 创建并等准入。`packages/web-shell/client/components/dialogs/ScheduledTasksDialog.tsx:1148,1164` recurring 先 enqueue 后记 run，one-shot 先 consume 后 enqueue。                                                                                                                   | 新 server-owned 执行必须提前协商，旧客户端不能在服务端派发后再发一次 prompt。                          |
| 自动定时               | ACP `packages/cli/src/acp-integration/session/Session.ts:8336–8383` 按 missed、per_run、wakeup、delivery、自主续轮分支；`:8407–8476` fresh child 失败当前回父队列。                                                                                                                                                                                                  | 保留分支；目标只有原派发确定封闭且未准入才允许回父，不能把超时当失败重发。                             |
| 锁与生命周期           | Core `services/cronScheduler.ts:1419` bound task 仅自身 Session fire，unbound 才依项目 lock；`cronTasksLock.ts:69,168` 按 pid/sessionId/lockId 认 owner。CLI `scheduled-task-keepalive.ts:298` 超时后仍等真实 settlement 才清 revive/spawn guard；`scheduled-task-session-lifecycle.ts:40,74,127` archive/unarchive/delete 保留人工 disabled 区别和时间锚点。        | 迁移锁、执行授权和容量分别处理；未知状态不能清账后重复唤醒。                                           |
| Channel loop/webhook   | `ChannelLoopScheduler.ts:102` 启动清 stale runningSince；`:183–220` fire 前重查 enabled，再标记 running 并执行；`ChannelBase.ts:1650,1992` 使用现 Session 队列。                                                                                                                                                                                                     | 这两类触发也进入持久 run；不能清 running 后假定上次没有执行。                                          |
| Goal/Live/队列         | Core `goals/goal-runtime.ts:120,184,1359` 区分 enqueue、模型已见和恢复激活。ACP `Session.ts:2210,8550` 的 goal/cron/notification 队列按用户和 Todo guard 串行。CLI `live-session-coordinator.ts:1289` mid-turn 未消费时转下一 turn，`:1668,1720` 使用 promptId/deadline/call 和 socket generation。                                                                  | 保存原优先级、permit、预算和因果身份；mid-turn 与下一 turn 只能消费一次；音频连接不可假称可恢复。      |
| daemon 子 Session      | `serve/create-sub-session.ts:797,820` 认证 caller、持久父链、深度 1 和并发上限；`:944,994` sent 后内存 drain，超时可释放逻辑 slot 但 child 可能还跑；`:375,428,492` 重试父持久接受并可恢复父。                                                                                                                                                                       | daemon 重启丢 drain；目标持久 relay 和实际占用，父接受与父处理独立。                                   |
| Agent/background/shell | Core `agents/background-tasks.ts:280,974,1710,1736` 前台结果/后台通知、取消竞态、shutdown sidecar running、先置 notified 再 callback；`background-agent-resume.ts:437–610,915` 恢复 running 为 paused、completed 默认 notified，校验 transcript/cwd/isolation/fork，再建新 child scope；`backgroundShellRegistry.ts:406,551` sidecar best-effort、取消等待实际退出。 | 当前 Map/notified/sidecar 不是父接受或原调用结算证明；沿用独立 scope，增强强状态和接收。               |
| memory                 | Core `memory/manager.ts:430,608` project 内存队列合并 trailing extract；`:971,1174` Dream 锁和仅 Dream 取消。`memory/extract.ts:145,162,197,225,249` 本地 scaffold/cursor，fork 工具写入，project index 必需、user index best-effort，再推进 cursor。                                                                                                                | 全量迁移包含模型之外的 scaffold/index/cursor/Dream metadata I/O，不能以类名 managed 声称已归 Runtime。 |

## 2. 领域记录、授权与共用限制

所有 Session 业务事实只通过所属 authority 的单 writer 条件事务提交，领域事件固定为 `domain.committed {domain,version:1,operationId,recordRef}`。recordRef 的内容按下表封闭 schema 验证，不提供任意 append 或任意方法调用。

本表以及 §5 的 Goal/Todo/plan、§6.1 的 team/session_message 共 16 个 domain，均按[存储 §3.1](managed-agent-session-storage.md#31-domain-注册索引)注册，正文使用 `kind=managed-<domain>, schemaVersion=1`。不把 goal_state/child_run/monitor_run/memory_job 改写为未定义的同义名；各阶段只启用已验收的用途和 schema。

| domain           | authority 内的权威内容                                | 生产者与消费者                                 |
| ---------------- | ----------------------------------------------------- | ---------------------------------------------- |
| channel_route    | 已绑定 route key/revision、实例、目标和后继绑定引用   | 可信路由适配；入站与交付读取固定绑定           |
| channel_delivery | 授权消费、正式内容、outbox、每段发送 phase 和 receipt | 可信 Channel 接入/发送 owner；状态查询和恢复   |
| schedule         | 定义修订、enabled/归档状态、时间锚点、one-shot 消费   | 定时 CRUD/扫描适配；workspace 查询索引         |
| automation_run   | trigger、occurrence、冻结目标、派发和 fallback 状态   | 扫描者、手动入口、Goal/Live 等受控内部来源     |
| child_run        | launch/父链/scope/运行/终态、结果 outbox              | 原子任务编排 owner；父工具结果与背景任务投影   |
| child_acceptance | 父接受 receipt、对应工具结果或输入、消费位置          | 父 authority；relay、父 Harness 与资源回收     |
| monitor_run      | 定义、Runtime binding、观测水位、通知策略、终态       | Runtime 观察进程；Session authority 接受观测并投影任务 |
| memory_job       | 源事件区间、目标 store、维护阶段、cursor 和结果       | MemoryManager 适配；Runtime 回执、记忆状态投影 |

命令沿用 `CommandMeta`、`SessionKey`、`DurableRef`、`CommitReceipt`、错误和限额。响应在 CommitReceipt 外返回 `{operationId,state,throughSequence,receiptRef?}`；查询返回已提交事实，不能把 Map 空、404 或超时映射成未执行。幂等范围为 SessionKey+operation+commandId，同 ID 不同业务摘要冲突；expectedSequence 是可重读后更新的前置条件。旧 epoch 的重复成功请求只返回原 receipt，不恢复新派发权。

输入、资源接纳、领域意图与 wake 在同一 Session 内可以同事务提交。跨 Session 必须先发方 outbox，再接收方按原逻辑 ID 提交 input+wake 或结果接受，最后发方保存 ACK；不能宣称跨文件原子。引用在必要接收方持久接受、资源闭包迁移和关联 checkpoint 提交前保留。已接受输入不会因投影队列满消失，容量不足在 ACK 前拒绝；沿原 Bridge、子任务、model、workspace 的有效限额，不给每个新执行器重复一份预算。

Harness 创建新的领域意图仍需有效 activation fence。计算结束后的 Channel 发送及已受理维护计划使用控制协议的 `OperationGrant`：authority 按 operation 状态和 revision、lifecycle、workspace generation、资源及目标授权条件签发，只允许该 outbox/计划指定的 phase，不授予模型推进权。进入 Runtime 同样安装、核验 operation gate；撤权、乱序 ACK 和旧 generation 不能重开。status/cancel/原回执接收保留原 owner，不要求重新取得新派发权。

workspace route/task catalog 只负责身份定位、创建 reservation 和可重建索引，不保存第二份 Session 执行事实或执行 epoch。首次创建 reservation 记录稳定目标 SessionKey；目标 authority 提交 header 和领域绑定后才发布 catalog。中断按原 key 对账，不能换 ID 再创建。清理失败保留原 reservation、binding 和记录；实际已退出进程不永久计入活进程数，但未决副作用风险和资源 pin 继续单独统计。

## 3. C10：Channel 入站与交付

### 3.1 路由、附件与准入

| 命令                   | 必需业务字段；标 `?` 的字段可缺省                                                                                                        | 返回和状态契约                                                                                                                                                               |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| resolveChannelRoute    | channelInstanceId、accountBindingRevision、scope、senderId/chatId、threadId?、selectedTaskId?、routeRevision                             | 可信连接补 tenant/workspace；结构化 route key 保留旧 scope 语义。catalog reserved→目标 Session 提交 route→bound；返回 SessionKey/routeRevision。创建不明保留原 reservation。 |
| stageChannelAttachment | uploadId、inputId、ordinal、mediaKind、mimeType、byteLength、digest、受控 sourceHandle                                                   | bytes 完整发布后返回 DurableRef；uploadId 重传不变。ready→owned 与 input 接纳同事务；只在确定未受理后回收。                                                                  |
| submitChannelInput     | inputId、platformEventId、eventRevision、routeBindingRef、actorRef、contentRef、displayRef、attachmentRefs、dispatchMode、replyTargetRef | policy/pairing/group/mention、trust、scope、附件验证后，input+资源 ownership+reply intent+wake 同事务。返回原 inputId/turnId/sequence；不等待模型。                          |

route 身份来自认证 channel instance/account，`identity.id`、senderName、模型文本均不授予权限。inputId 绑定实例+平台消息+语义版本，不能使用文本 hash 把用户重复发的相同内容吞掉。平台没有稳定事件 ID 时，adapter 必须在确认接收前持久生成并维护可关联的 ingress ID；不能关联平台重投的 adapter 明确不支持端到端入站去重，不能启用声称该保证的 profile。

附件通过 DurableRef 和受控资源传输进入所属 Runtime，不把 channel worker 的绝对路径当 Harness/远端路径。图片、音频、视频、PDF、文件和 resource 保留类型、顺序、完整内容与 display/model 差异；实际支持范围仍受媒体和 adapter 能力控制。未知 admission 查询原 inputId 并保留上传，不删除或重新分配 ownership；确定 rejected 才清自身 staged 上传。

queue/steer/collect 保持原产品语义。collect 提交有序 inputIds、内容清单和消费位置；steer 先持久取消原 turn，再等待可安全交接，未获原取消权限的共享 Session sender 仍降级 queue。`/clear` 原 Session 记录后继 route intent，再提交新 Session 绑定；catalog 发布新 revision 后新输入使用新 Session。旧回调只能引用原 immutable reply target，不能从当前选中任务重算目标。

### 3.2 计算终态与网络交付

| 命令                                        | 核心字段                                                                                                                                           | 状态和失败语义                                                                                                                                   |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| planChannelDelivery                         | deliveryId、source:reply/prompt/schedule/background、sourceReceiptRef、replyTargetRef、routeRevision、authorizationRef、contentRef、segmentPlanRef | 来源为已提交正式消息或终态；同源结果+目标+ordinal 唯一。提交授权消费和 planned outbox，再允许发送；不从 preview delta 制造正式结果。             |
| dispatchChannelDelivery                     | deliveryId、attemptId、payloadDigest、targetBindingRef、adapterVersion、providerIdempotencyKey?、OperationGrant                                    | 每个 part/segment 先提交发送 intent 和 dispatch_started，再调用平台；未知重复请求只查询同 operation。                                            |
| queryChannelDelivery / acceptChannelReceipt | deliveryId；receipt 含 status、providerMessageIds、ackAt、deliveredPartOrdinals、proofRef                                                          | planned→sending→delivered/definitively_rejected/delivery_unknown；分段已部分发送另记 delivery_partial 和每段事实。ACK 丢失不改变消息是否已外发。 |
| cancelChannelDelivery                       | deliveryId、expectedRevision、reason                                                                                                               | 未派发 outbox 可取消；sending 只记录 cancel requested，核对原发送；delivered 不改成取消成功。真正撤回必须独立 capability、operation 和 receipt。 |

普通 reply 只能使用原已验证 envelope 的 chat/thread/replyTo；proactive 需要明确授权目标。scheduled delivery 授权绑定 scheduleRevision+runId，不能用一个新 timestamp 伪造新的授权。重复同 delivery 返回原 receipt，不再次 consume。计算终态和 delivery 终态各自唯一；计算完成后发送失败不能重跑模型。

adapter 必须声明 `{contentKinds,reply,thread,providerIdempotency,queryReceipt,revoke}`，由实现和故障验收决定支持值。拆分段、编辑卡片和流式外发保存稳定 segmentId、ordinal、外部 ID 和内容摘要；只能补确定未发送的段或使用平台原幂等 key 重试。无图片/文件能力返回明确 unsupported，不能悄悄删除正式 blocks；部分已发送则返回 delivery_partial。所有已经实际外发的流式片段也纳入发送账本，不能因后续模型流取消而假称未交付。

网络超时、连接断开或发送后 worker 崩溃均可能为 delivery_unknown。没有 provider query/幂等证明时不自动重试；用户显式重发创建新 deliveryId，保留原未知操作及可能重复提示。Channel instance/account generation 更换时先对原 outbox 对账；旧 generation 只保留原 query/cancel/drain，不把旧授权迁到新账号。

## 4. C11：定时、Goal/Live 与内部队列

### 4.1 Schedule 与 run

| 命令                                                                    | 核心字段                                                                                                                                                      | 提交和状态契约                                                                                                                                                                                                              |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| registerSchedule / updateSchedule / setScheduleEnabled / removeSchedule | scheduleId、ownerSessionKey、revision、cron、scheduleContextRef、recurring、enabled、sessionMode、promptRef、deliveryRef?、source、missedPolicy、legacyGuard? | owner Session 内保存定义；context 固定解析时区/时钟策略。revision 条件更新，不回写历史 run；已有 legacy guarded 任务拒绝执行。                                                                                              |
| claimScheduledRun                                                       | scheduleId、revision、trigger、occurrenceKey、scheduledAt、triggeredAt、runId                                                                                 | trigger 为 scheduled/manual/catchup/wakeup/channel_loop/webhook。authority 复查当前定义、owner、enabled、时隙和额度，原子提交 run intent+one-shot 消费+dispatch outbox。                                                    |
| dispatchAutomationRun / queryAutomationRun                              | runId、targetMode:existing/fresh_child/confirmation、parentSessionKey、promptRef、deadline、sourceMetadata、goalPermitRef?、todoWorkChainId?                  | 目标在 intent 中冻结；created→dispatch_pending→admitted→running/waiting→settled；另有 awaiting_confirmation、dispatch_unknown、recovery_blocked 和 cancelled_before_admission。返回实际 SessionKey/inputId 或准确未决状态。 |
| resolveAutomationFallback                                               | runId、originalDispatchId、definiteNonAdmissionProofRef、fallback:parent、expectedRevision                                                                    | 原派发已封闭且能证明永不迟到受理，才 CAS 创建父 outbox。一次 not_found/超时/不完整成功响应不是此证明。                                                                                                                      |
| cancelAutomationRun                                                     | runId、reason、scope:pending_input/active_turn/descendants                                                                                                    | 未执行输入撤销；已准入用 Session cancel 和原 Runtime drain。schedule disable 停未来 fire，不隐式取消已运行一轮。                                                                                                            |

scheduled 唯一键为 scheduleId+revision+slot；manual 使用客户端 commandId；wakeup 使用原 wakeId；webhook 使用已验证 eventId。不同 trigger key 不能绕过 one-shot 的同一消费状态。claim 还要检查已提交 lastFiredAt/covered occurrence，定义更新继承覆盖水位；显式重设 anchor 才改变后续时隙。manual 保留实际毫秒时间，不按分钟取整。

新 Managed schedule 固定绑定 task Session，扫描者只负责发现候选，由该 Session authority 受理 run 和 wake；无活 Harness 也可受理。不能同时启用旧 ACP Session CronScheduler 对同一 Managed task fire。Channel loop/webhook 使用相同 run 账本和自己的 trigger/source，不把 startup 清 runningSince 当未执行证明。

### 4.2 精确派发分支与客户端兼容

| 入口/条件                                                          | 目标                                                                                                                                                                      |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 手动 per_run                                                       | fresh child；登记 run 与子输入准入可查询                                                                                                                                  |
| 手动 persistent                                                    | 既有绑定 task Session；未迁移 unbound 任务沿 legacy 选择行为                                                                                                              |
| 自动 token 限制停用；missed autonomous                             | 保留现停用/跳过策略，不形成执行原 prompt 的新输入                                                                                                                         |
| 自动非 missed + per_run + 非 @wakeup + 无 delivery + 非 autonomous | fresh child                                                                                                                                                               |
| 其他已接纳自动任务，包括 @wakeup、delivery、autonomous             | 现 task Session 队列                                                                                                                                                      |
| missed one-shot                                                    | 调度适配器对原 run/occurrence 经 requestAction 在实际控制 Session 提交 automation_run 确认；无活 Harness 也可等待并重连。合法最终决定提交后才产生有因果引用的新执行 input |
| 自动 fresh child 确定无法受理                                      | 原子封闭派发后允许既有父队列 fallback；unknown 保留原 run 查询                                                                                                            |

公开能力固定为 `scheduled_task_server_run_v1`，它只表示服务器理解新调用；每个目标 task/workspace 仍校验实际支持。新 Web/SDK **在呈现或调用 Run 之前**完成协商，并在该次请求带 `runProtocol:'server_owned_v1'` 与稳定 commandId。返回 `{dispatchOwner:'server',runId,state,sessionId?,inputId?}`，客户端不再调用 onRunPrompt。轮询和网络重试继续使用同 commandId，不生成新 fire。

缺省协议保持 legacy persistent 的“仅登记”契约及 per_run 的既有服务端行为，只用于原 legacy task。Managed task 不接受旧仅登记请求，也不转 legacy 执行。真正旧 Web 会先 generic prompt 再 `/run`，因此不能等 `/run` 返回才拦截：未经协商的客户端不能取得新 Managed task 的旧可执行列表视图；包含这种新任务且无法表达只读的旧列表请求明确 unsupported，不能静默隐藏任务或伪造 enabled=false。按已解析目标访问 legacy task 的旧行为保留；普通历史和可表达的只读查询仍可用。用户独立手动发送文本不等于成功登记 scheduled run。

one-shot consume 后保留 run tombstone/outbox，schedule 从列表移除不删除原 run 的查询与恢复依据。确定未派发可按记录的 retry policy 重新 arm；dispatch_unknown 不恢复为可再次触发的任务。归档只停未来 fire，保存 disabledByArchive；unarchive 不恢复原人工 disabled，按新 anchor 跳过 archived 区间；delete 先 tombstone/revoke 再清索引，保留未决 child/delivery/invocation 的结算。

### 4.3 内部继续与队列

`submitInternalContinuation` 的字段为 inputId、source:goal/todo/background/live/loop、causalEventId、ownerScopeRef、contentRef、deadline、deliveryPolicy，另按来源包含 permitRef。它是 `submitInput` 的可信来源适配，同事务提交 input+wake；不直接调用新模型循环。

队列投影保存原 user/Goal/cron/notification 优先级和 Todo stop guard，持久字段为 input position、priority、blockedReason、consumption state。合并 wake 不合并掉业务输入；对允许替换的 trailing/collect 项，显式提交 supersededBy、被替代输入及消费范围。已 ACK 项不因 MAX_QUEUE 或投影丢失静默 evict。后续自动工作不越过未决原调用的安全屏障。

原 get_goal/update_goal、todo_write、enter_plan_mode/exit_plan_mode 也有明确领域载体：注册 `goal_state`、`todo_state`、`plan_mode`（version=1，资源 kind=managed-<domain>）。Goal正文包含原完整Goal状态、revision、permit与预算/证据cursor；Todo正文包含原完整条目、稳定itemId/状态和revision；plan_mode正文包含原模式、申请actionId、决定及policyRevision。它们复用原工具参数validator和完整输出，不引入宽泛setState。只读get不追加事件；更新以executionCallId/operationId、expectedRevision和当前activation资格条件提交；UI模式切换通过已认证命令，不能模型自批退出计划模式。Todo validation Hook在状态提交前，postWrite在提交后；Hook失败不重写已提交Todo。状态更新、对应领域ToolOutcomeRef与必要继续意图经同一authority关联，恢复不重置预算或重复触发完成Hook；schema与权限策略版本绑定原Config视图。

Goal 身份为 goalId/revision/permit.turnId；startGoalTurn 接受、markTurnDelivered、finishTurn、预算/wind-down 和证据 cursor 各自保留。激活换代不分配新 Goal permit；旧 epoch 的迟到 finish 不消耗新 permit。prepareRestore 与 activateRestoredWork 分开，恢复依赖未核对前不自动续轮。

Live 输入身份为 callId/delegateId/inputRevision，绑定 callEpoch/socketGeneration、coordinator SessionKey 和原 deadline。mid-turn accepted 与下一 turn fallback 使用同 inputId，authority CAS `queued_mid_turn→drained` 或 `queued_mid_turn→promoted`，只能一支成功。通话断开不删除已确认文字输入/child 结果；已记录的 deliveryPolicy 决定是否继续后台，不能靠旧 socket 回调重建新工作。音频连接不可恢复为旧实例，继续通话须新绑定；旧 generation 不再播报。

## 5. C12：child、后台执行与父接收

| 命令                             | 核心字段                                                                                                                                                                                                                                                                | 契约                                                                                                                                                                                                                                          |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| startChildRun                    | launchId、childRunId、kind:session/agent/shell/memory、parentSessionKey、parentScopeId、parentExecutionCallId?、parentAgentId?、depth、completion:tool/sent、definitionRef、configSnapshotRef、inputRef、workingDirectoryRef、isolationRef?、historyOwnerRef、budgetRef | 父先提交 launch+reservation+outbox；独立 Session 子类才有新的 authority，其他为父 Session 下独立 scope。创建和首次输入使用原 launchId，不明不另建。                                                                                           |
| queryChildRun / continueChildRun | childRunId、expectedRevision、inputId、contentRef、configSnapshotRef                                                                                                                                                                                                    | reserved→starting→running/awaiting_action/awaiting_runtime→completed/failed/cancelled；paused/recovery_blocked 保留原状态和原因。completed agent 再继续产生新 childRunId 和 predecessor，不复用终态身份。                                     |
| commitChildResult                | childRunId、resultVersion、terminalReceiptRef、contentRef、usageRef、historyRevision、resourceRefs、outputCursor、pendingOwnersRef                                                                                                                                      | 提交唯一逻辑终态及正式结果；晚物理回执单独补原 operation，不改该终态。原 Runtime/domain outcomes 或明确 physical holds 必须可核验。                                                                                                           |
| acceptChildResult                | childRunId、resultVersion、parentScopeId、parentExecutionCallId?、contentDigest、terminalReceiptRef、contentRef                                                                                                                                                         | 父以 parentSessionKey+parentScopeId+childRunId+resultVersion 去重，同键不同内容冲突；open 父同事务提交 acceptance 和工具结果或 notification input+wake，返回 acceptanceRef/sequence。已关闭父只走原回执收件/孤儿结果路径，不创建输入或 wake。 |
| markChildResultConsumed          | acceptanceRef、parentTurnId、consumedThroughSequence，另按来源带 parentExecutionCallId 或 notification inputId                                                                                                                                                          | 只在父的相应工具结果/模型输入处理进度已提交后推进消费；父处理失败可续同输入，不能再次接受为另一通知。                                                                                                                                         |
| cancelChildRun / closeChildScope | childRunId、expectedRevision、reason、descendants                                                                                                                                                                                                                       | 封新派发、处理 pending actions，原 invocation cancel/status/receipt 和 history drain 后释放；超时不证明物理结束。                                                                                                                             |

严格区分三个状态：**子任务 terminal**表示子逻辑结果已持久；**父 accepted**表示父已保存结果及后续工作；**父 consumed**表示父已提交对应消费进度。跨 Session relay 只以 accepted ACK 停止重投，同 Session 的子 scope 也使用同一去重身份。foreground 通过父原工具结果返回，不额外发背景通知；sent/background 通过持久通知输入返回。前台转后台必须先提交 delivery mode 与父工具关联的变更，不能两条结果路径都生效。

resultVersion 在 v1 每个 childRunId 固定为 1；终态不能通过提高版本重新通知父。晚物理结果属于原 operation 的结算更新，另一次业务继续必须有新的 childRunId。关闭父的收件 ACK 仅表示原结果已保存，不表示父已受理新的自动继续；relay 保存此分型，不能把 orphaned 当 consumed。

parentAgentId/显示 agentId 可以跨继续保留，childRunId 不能把两次完成混成同一通知。approval、send_message、monitor 和进度都带 ownerScopeId；原父已关闭/删除时，结果保留在原收件/子 outbox 并标 pending/orphaned，不自动恢复父模型。父只是 Harness 不驻留而 Session 仍 open 时，accepted+wake 可正常激活并处理。

AgentTool、cold resume、fork、SubagentManager、MemoryManager 复用已有 scope-before-registry 顺序与权限/工具配置。hot continue 沿原活 scope；cold 先确认原 scope 已结算或移交，才创建新绑定并安装 gate。daemon create_sub_session 的 depth=1 与 AgentTool 的 nested depth 是不同限制，分别保留；per caller/workspace/model 并发、父链和 cwd/worktree 也分别校验。缺 bootstrap、cwd/isolation 不符或无法序列化的等待进入 blocked/保持驻留，不能从头执行冒充恢复。

root history owner 由 coordinator 保留，长于 parent turn/Harness；child 只有受限引用，不抢普通 transcript writer。物理备份和 history revision 由原 Runtime owner 产生，父 authority 持久接受后才推进镜像。child 从 P1 延续到 P2 的修改按真实 history turn 边界归属，保留最初备份；root close 先 child drain，再 history 持久接受，最后 root release。逻辑 deadline/cancel 终态可以仍有 physical holds，不能提前删除唯一结果或备份。

后台 shell 由 Runtime invocation/process owner 执行；启动前持久 childRunId→原调用 intent，后台 handle 返回后仍保留绑定、输出 cursor、receipt 和资源。原 worker 活着走认证 query；worker 退出后走 RuntimeReceiptStore 的 settled/not_started_proven/running_attached/unknown/corrupt 分类。PID、空输出、best-effort status 文件均不证明可重跑。detach 不杀已移交进程；close 走真实 cancel/drain，失败保留原清理 owner。

### 5.1 团队、任务板与信箱

当前 `packages/core/src/tools/team-create.ts:85` 用 team name、leadSessionId/leadPid 持久归属；`task-update.ts:470–567` 先写任务再派发分配，可能出现“更新成功、派发失败”，未变 owner/status 不重复派发；`team-plan-approval.ts` 和 `request-shutdown.ts` 校验 leader；`task-list.ts` 还会消费 leader 未读信箱。全量迁移复用 `agents/team/TeamManager.ts`、tasks、mailbox 与 identity 的规则，不把这七项工具仅映射成内存服务。

新增四种注册 domain（version=1，recordRef.kind=managed-<domain>）：`team_state` 保存 leader、成员/childRunId、membershipRevision 和生命周期；`team_task` 保存任务字段、依赖图 revision 和 assignment outbox；`team_message` 保存原 sender/recipient 绑定、每个收件/消费位置；`team_plan` 保存 plan 请求、目标 child/plan revision 与决定。团队 domain 的权威在 leadSessionKey 的单一 Session 事务中，其他子 Session 通过身份受控命令和跨 Session outbox 串联。send_message 的无团队路由另按下面的 recipient 分型选择发送方 authority，不借用或创建 team。成员不能因共享 team name、workspace 或模型自报 leader 获得管理权限。

team_plan 确认由可信团队计划适配器依据原已提交计划经 requestAction 创建，仍校验 child/planRevision 和真实 leader 路由；跨 Session 使用原接收去重。它不能伪造模型计划或自动批准。最终决定走 resolveAction 的原仲裁，resolveTeamPlan 只在有效决定持久后交付原 child；不为恢复确认界面启动新 Harness。

| 受控命令                                                    | 固定输入与返回                                                                                                                                                                                                               | 提交、消费与恢复                                                                                                                                                                                                                              |
| ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| createTeam / deleteTeam                                     | teamId/name、leadSessionKey、operationId、expectedMembershipRevision；返回原 teamRef/revision                                                                                                                                | 名称 reservation 后提交 team_state；active→closing→deleted。旧 active/无法核验 owner 不回收；delete 只限 leader，先封成员/消息准入并 drain 原子执行，之后释放自有工作区投影，不能删仍被用户修改的 worktree                                    |
| createTeamTask / updateTeamTask / listTeamTasks             | 原 subject/description/activeForm/metadata、taskId、status=pending/in_progress/completed/deleted、owner、addBlocks/addBlockedBy，另带 teamRef/expectedTaskRevision/expectedGraphRevision                                     | 复用 sanitizeName、caller ownership、plan guard、循环依赖和 reciprocal edges 规则；在 authority 同事务更新任务及两向依赖，避免只更新一边。任务新分配或转 in_progress 时原子保存 assignment outbox，自认领/leader自己/未变 owner+status 不派发 |
| submitTeamMessage / receiveTeamMessage / consumeTeamMessage | messageId、真实 sender、recipient union（team:teamRef/membershipRevision/member或broadcastRecipients；background:parentSessionKey/ownerScopeId/childRunId；peer:targetSessionKey/routeProofRef）、完整 contentRef/summaryRef | `to` 的团队/leader/命名Session、task_id 路径仍按原解析；歧义准确拒绝。每个目标有独立 delivery/accepted/consumed，广播部分失败不重发已收成员；显式消息记录 input，不让 task_list 轮询多次消费或重新启动已关闭成员                              |
| resolveTeamPlan                                             | requestId、planRevision、childRunId、action=approve/reject、messageRef?                                                                                                                                                      | leader 且自身已退出 plan mode，原 pending 请求与完整plan/input版本匹配才提交最终决定；修改计划旧票失效，恢复不再次批准。决定送原 child，不能转授后续任意工具权限                                                                              |
| requestMemberShutdown                                       | requestId、teamRef、membershipRevision、targetChildRunId、reason                                                                                                                                                             | 保持 leader-only；发送原请求与成员实际 stopped 分开。成员确认、拒绝、失联/unknown分别记录，不能以消息已发释放进程或删成员原回执                                                                                                               |

send_message 在无 team 时仍支持两类原合法路径：task_id 由发送方/原父 scope 核验 BackgroundRegistry 对应 childRunId，paused/completed 继续沿 continueChildRun 的新运行身份；命名 peer Session 由发送 Session 持久 outbox、目标 Session input+wake 接受，不能要求 leadSessionKey。team 收件进入 team_message；background 消息固定使用 child_run/child_acceptance，peer 消息固定使用新增注册 `session_message`（version=1、kind=managed-session_message，正文为 sender/target/inputId/contentRef、outbox/accepted/consumed 与 receipt），真实 target 在受理时固定且分开 accepted/consumed。源码 `send-message.ts:222–225,439–445` 在要求 TeamManager 前就支持这两支，不能迁移后强制用户先建团队。

任务分配 outbox 的 dedupe key 为 teamId/taskId/assignmentRevision/recipientChildRunId；任务字段提交成功后发送失败，只续原分配收件，不重新执行 task_update 或重复改依赖图。任务完成影响依赖解锁，同事务记录下一候选，不直接在 TeamManager 回调里启动新模型。task_list 的返回形状和 leader 未读消息行为保留，消费游标经幂等领域命令提交；只读REST任务视图不触发消费。

旧 team 文件、tasks 和 mailbox 在各自原锁/owner保护下取一致快照，再导入lead Session。只迁移可验证的已完成事实；active成员需先结算或认证接管，旧 notified/read标记不是新accepted凭证。旧格式文件若仍给兼容reader使用只能是带revision的只读投影，旧写入口必须关闭；leader Session销毁后仍可从authority读团队/任务历史，不以PID失效自动重开同名团队。客户端文件/脚本必须物理读取投影时，由所属 Runtime 在 WorkspaceOperationGrant/OperationGrant下生成，不能另造可写团队事实日志。

## 6. Memory 的物理归属与维护阶段

`scheduleMemoryJob` 固定字段为 jobId、kind:extract/dream/skill_review、sourceSessionKey、sourceRange:{from,to,digest}、memoryStoreRef、baseStoreRevision、configSnapshotRef、policyRef。幂等身份包括源已提交区间、工作种类和目标 store；捕获不可变内容，不把活 Config/Promise 当 checkpoint。extract trailing 替换提交 supersededBy 和合并范围，Dream/skill review 的节流、权限和锁决策记录在 job intent。

`commitMemoryJob/reconcileMemoryJob` 使用 jobId、phase、invocationRefs、changedResourceRefs、indexReceiptRef、cursorRef、metadataReceiptRef、expectedStoreRevision。阶段固定为 `planned→running→writes_settled→index_settled→cursor_committed→completed`；必需索引失败为 needs_index。恢复先查询原调用，只补确定未完成的阶段，不重新运行已经写完的模型。Optional 维护失败另记 degraded，不覆盖已完成物理事实。

保留现有 skippedReason 和节流返回语义，无需模型或物理工作的 job 可提交 skipped 与 policyDecisionRef；若只需推进 cursor，仍完成该维护调用后才提交结果。failed/cancelled 与真实已完成阶段分别记录，不因跳过模型省略已经发生的维护效果。

| 工作                                   | 逻辑 owner                 | 物理执行与完成证据                                                                  |
| -------------------------------------- | -------------------------- | ----------------------------------------------------------------------------------- |
| 提取/合并/skill-review 模型判断        | 完整 Harness 的子 scope    | 源内容/config/definition 与模型 attempt；本身不能声称文件已写                       |
| memory 文件写入、scaffold、目录与索引  | 所属 job + MemoryStoreRef  | Runtime 原生工具或受 OperationGrant 的维护调用；原调用 phase、文件版本与 receipt    |
| extraction cursor、Dream 调度 metadata | job authority 决定何时推进 | Runtime 写对应控制文件并返回 receipt；authority 保存引用，不自行 fs 写 Runtime 文件 |
| pending skill accept/reject            | action 仲裁及所属 job      | 决定提交后由 Runtime 执行被批准的文件变更；内存 pendingSkills 不是重启凭据          |
| UI task status/父通知                  | Session authority 投影     | 使用已提交 job/acceptance，不能把 Promise resolve 当物理持久完成                    |

project store 排他以真实存储身份+tenant/workspace 为键，user store 以认证 principal+namespace 跨 workspace 共享；MemoryStoreRef 同时约束允许根、读写范围和版本。每次写校验 contentVersion/jobId，防两 Session extract、Dream 与手动 memory_edit 覆盖。冲突先读新版本重算计划，已发生写入不重复派发。用户/team/Dream 的根权限由对应配置/Runtime profile 证明，不能从项目权限推导。

保留 project index 必需、user index best-effort 的行为：必需 index 成功前不推进 cursor；可选失败可继续 project 部分，记录 degraded 及独立修复 operation。新 cursor 引用已提交事件区间和 digest，不能依赖压缩后变化的 history 下标。Dream 写完但 gating metadata/release 失败分别报告，不重跑已完成写入。cancel 先封后续维护 phase并请求原调用取消，仍收已准入工作的真实回执；取消 ACK 不承诺尚未退出的 native 进程无效果。

## 7. 迁移、关闭与实现顺序

新能力使用 `automation-domains/1` 协商上述 domain/schema，数值限制复用存储规范；schedule server-owned 和 Channel adapter 能力分别协商。未通过对应配置/用途/platform 验收的新建仍选 legacy；既有 Managed 不在恢复失败时切 legacy。Windows owned-v2 当前 unsupported；全量目标采用恢复规范的 Job/native storage profile，未安装或未验收时仍不启用。

legacy schedule/route 迁移先在原 writer/catalog/cron 互斥下冻结旧新建与 fire，记录 sourceDigest、稳定目标 SessionKey 和迁移 intent。legacy Session 不原地改 engine，需迁移则创建独立 Managed task Session并保留原来源/父链。marker 为 staged→authority_registered→index_switched；目标 authority ACK 后才切 catalog/调度。中断查询原 marker，不重复创建，不同时启动旧 ACP scheduler 和新扫描者；未决旧 fire 必须先结算或有隔离证明。保留 taskId、历史 runs、人工 disabled、disabledByArchive、锚点和旧 guarded 拒绝语义。

旧 AgentMeta/JSONL、shell status、notified 作为导入证据，不能升级成强 receipt。仅在身份、完整 transcript、cwd/isolation/config 和终态可验证时导入结果；completed+notified 缺父接受证明时为 legacy_acceptance_unknown，不盲重通知或重跑。用户明确继续生成新 childRunId。旧 memory offset 只在封存前缀 proof 可映射时转换为事件区间，不能映射则保留 legacy checkpoint，不推进未证明覆盖的位置。

Session close 先封输入和领域新派发，保留原 status/cancel/receipt 接收、父结果、history 和资源直至收敛；关闭后的新结果不产生 wake。Harness detach 保留 schedule/outbox/原 invocation，workspace generation drain 保留原精确 cleanup，daemon 最后关闭共享 registry。观察超时与占用释放分开，未知 owner不由同 cwd 的新 runtime或primary替换。

首个恢复交付只保证 coordinator/原 worker 活着时替换 Harness；全量 worker/daemon 重启按 RuntimeReceiptStore 恢复已知结果和有证明的阶段，started 无终态仍 blocked。领域恢复先于 cron/Goal/通知新激活。R5 实现按全量设计拆片，F3 完成调度和子/记忆领域，F6 完成 Channels；本稿的设计完成不扩大当前默认允许范围。

## 8. 验收 A01–A07

下表是待执行的产品/故障计划，未在本轮运行。每组保留独立断点和观测，不以一个顺序成功样例覆盖所有分支。

| 编号                              | 必须实施的场景                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | 通过条件                                                                                                                                                                                            |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A01 Channels 入站/路由/附件       | 同平台事件并发重投、不同用户同文本；clear 后迟到 create/回复、账号重绑；上传前后和 input commit 前后断连/kill；混合 image/audio/video/PDF/resource；route 迁移阶段中断及未知 schema。                                                                                                                                                                                                                                                                                                   | 同原事件一个 input，真实重复内容独立；原目标不被新路由替换；只在确定未接纳回滚，unknown 保留；类型/顺序/内容完整，unsupported 可见；路由 reservation 不重复创建。                                   |
| A02 Channels 发送/取消            | 第 N 段发送后丢 ACK/worker 重启；provider 有/无幂等和 query；cancel 在 held chunks、首 send、provider ACK 三个时刻；clear/stop 与旧 drain并发；daemon重启、旧generation、能力缺失。                                                                                                                                                                                                                                                                                                     | 已知段不双发，未知不盲发；原 key 可证明时补齐，模型不重跑；发送事实不伪改 cancelled，旧 cleanup 不清新 turn；部分/unknown交付可查且不提前GC。                                                       |
| A03 手动 schedule 协议            | persistent/per_run × recurring/one-shot × 新旧 Web/SDK；协商前入口、list/run和实际generic prompt顺序；登记/child create/input ACK处kill；manual/scheduled同分钟；迁移各marker中断。                                                                                                                                                                                                                                                                                                     | server-owned 单派发，旧调用不触发新第二次发送；无未协商可执行Managed视图；one-shot消费唯一、原run可查，unknown不重新arm或child+父双发；legacy任务契约保持。                                         |
| A04 自动 schedule 与生命周期      | 精确自动分支表、missed确认、autonomous/@wakeup/delivery；两扫描者、bound/unbound owner切换；fresh child ACK丢失/父fallback/迟到创建；archive/unarchive/人工disable/delete；loop/webhook stale running和旧guarded输入。                                                                                                                                                                                                                                                                  | 每occurrence一个run，missed确认不直接执行、autonomous不补；原dispatch未封闭不得fallback；归档锚点和人工disabled保持；坏配置不新派发，无双scheduler，无未知清账。                                    |
| A05 Goal/Live/内部队列            | cron/Goal/Live/background与用户prompt、Todo guard竞争；容量满/合并/替换；受理与消费间H替换；Goal permit/预算/wind-down和验证恢复；Live mid-turn/drain/promote、旧socket/stop竞争。                                                                                                                                                                                                                                                                                                      | 已ACK输入可重建，无静默evict；同因果输入只消费一次；Goal资格/费用/证据不重复；Live不双轮、不复活旧音频连接，自动工作不越过原未决调用。                                                              |
| A06 child/background/shell/父接受 | foreground/background/转后台、hot/cold/nested Agent、不同cwd/worktree；无team的background task_id及peer Session消息/重连去重/paused和completed继续；团队leader权限/plan改版/双向依赖与循环拒绝/任务写成后分配ACK丢失/broadcast部分成功/task_list消费/关停未知/旧team迁移；父P1→P2时child写；子terminal、outbox、父accept、父consume各断点kill；同agent连续两次完成；parent close/delete；cancel超时/迟到exit/PID复用、旧generation清理失败；旧sidecar/notified迁移、worker/daemon丢失。 | 原工具结果/通知不双交付，两个childRunId各接收一次；冷恢复scope独立，非法状态blocked；P2归属和原backup正确；关闭父不自动复活；真实未决保留，查询凭原receipt，未知不重执行、资源不提前release。       |
| A07 memory/维护/恢复profile       | 两Session同store extract、trailing替换、Dream/手工写竞争；写成功index失败、cursor ACK丢失、Dream cancel/metadata/release失败；旧offset迁移、坏/未知记录；关闭/撤信任/daemon重启；USER/team权限、Windows未支持/已实现profile。                                                                                                                                                                                                                                                           | 已写只查询，确定未完阶段才续；版本冲突可见，project必需/user可选准确；cursor不越未完成索引；物理I/O属于Runtime并有原phase receipt，旧OperationGrant不能开新phase；未知blocked，无错误平台默认启用。 |

每组记录冻结源码、协议请求/receipt、Session commit sequence 和真实文件/进程/平台消息证据。实现复用第 1 节的实际消费者并逐项接线；不以文档表、内存状态或实验页面通过代替普通入口验收。
