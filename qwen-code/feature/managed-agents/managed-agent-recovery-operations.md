# Managed Runtime：持久回执、平台与运行验收

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

输入资源not_found/missing/corrupt与网络/5xx临时故障分流：前者原Turn持久error/input_unreadable且不运行模型，后者pump继续重试。已合load ready解除child relay互等，但不是child终态。共享Worker候选持久drain证明、重启恢复槽位及未知槽拒绝仍只有代码/测试定义。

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
- [#23583](https://github.com/QwenLM/qwen-code/pull/23583)（closed）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23583|PR #23583]]。
- [#23731](https://github.com/QwenLM/qwen-code/pull/23731)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23731|PR #23731]]。
- [#23733](https://github.com/QwenLM/qwen-code/pull/23733)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23733|PR #23733]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

External后台由最后staged entry结束，Worker不识别原run须原start终态和fence证明才能give up；process group逃逸不受该监督保护。load等待child的互等修复仍open。relay按due轮转并从活动ledger起步，不把SQL形状视为性能实测。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22970](https://github.com/QwenLM/qwen-code/pull/22970)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22970|PR #22970]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23224](https://github.com/QwenLM/qwen-code/pull/23224)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23224|PR #23224]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。
- [#23360](https://github.com/QwenLM/qwen-code/pull/23360)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23360|PR #23360]]。
- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23373](https://github.com/QwenLM/qwen-code/pull/23373)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23373|PR #23373]]。
- [#23385](https://github.com/QwenLM/qwen-code/pull/23385)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23385|PR #23385]]。
- [#23401](https://github.com/QwenLM/qwen-code/pull/23401)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23401|PR #23401]]。
- [#23420](https://github.com/QwenLM/qwen-code/pull/23420)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23420|PR #23420]]。
- [#23423](https://github.com/QwenLM/qwen-code/pull/23423)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23423|PR #23423]]。
- [#23424](https://github.com/QwenLM/qwen-code/pull/23424)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23424|PR #23424]]。
- [#23433](https://github.com/QwenLM/qwen-code/pull/23433)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23433|PR #23433]]。
- [#23435](https://github.com/QwenLM/qwen-code/pull/23435)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23435|PR #23435]]。
- [#23436](https://github.com/QwenLM/qwen-code/pull/23436)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23436|PR #23436]]。
- [#23461](https://github.com/QwenLM/qwen-code/pull/23461)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23461|PR #23461]]。
- [#23474](https://github.com/QwenLM/qwen-code/pull/23474)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23474|PR #23474]]。
- [#23476](https://github.com/QwenLM/qwen-code/pull/23476)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23476|PR #23476]]。
- [#23477](https://github.com/QwenLM/qwen-code/pull/23477)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23477|PR #23477]]。
- [#23481](https://github.com/QwenLM/qwen-code/pull/23481)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23481|PR #23481]]。
- [#23482](https://github.com/QwenLM/qwen-code/pull/23482)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23482|PR #23482]]。
- [#23490](https://github.com/QwenLM/qwen-code/pull/23490)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23490|PR #23490]]。
- [#23493](https://github.com/QwenLM/qwen-code/pull/23493)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23493|PR #23493]]。
- [#23494](https://github.com/QwenLM/qwen-code/pull/23494)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23494|PR #23494]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。
- [#23526](https://github.com/QwenLM/qwen-code/pull/23526)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23526|PR #23526]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

关闭与退休仍依赖原owner/generation和停止证据：ABANDONED要原binding匹配的证明；detached success无manifest才期待blocked ack，且后台/Monitor注册表必须空。rewind精确hold拒绝发生在写入前，未知错误不清掉恢复状态。委派候选结果回传还须重验B读权，未知在途不能伪造终态。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23158](https://github.com/QwenLM/qwen-code/pull/23158)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23158|PR #23158]]。
- [#23161](https://github.com/QwenLM/qwen-code/pull/23161)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23161|PR #23161]]。
- [#23162](https://github.com/QwenLM/qwen-code/pull/23162)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23162|PR #23162]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23185](https://github.com/QwenLM/qwen-code/pull/23185)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23185|PR #23185]]。
- [#23193](https://github.com/QwenLM/qwen-code/pull/23193)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23193|PR #23193]]。
- [#23194](https://github.com/QwenLM/qwen-code/pull/23194)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23194|PR #23194]]。
- [#23213](https://github.com/QwenLM/qwen-code/pull/23213)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23213|PR #23213]]。
- [#23215](https://github.com/QwenLM/qwen-code/pull/23215)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23215|PR #23215]]。
- [#23224](https://github.com/QwenLM/qwen-code/pull/23224)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23224|PR #23224]]。
- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。
- [#23287](https://github.com/QwenLM/qwen-code/pull/23287)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23287|PR #23287]]。
- [#23311](https://github.com/QwenLM/qwen-code/pull/23311)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23311|PR #23311]]。
- [#23326](https://github.com/QwenLM/qwen-code/pull/23326)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23326|PR #23326]]。
- [#23343](https://github.com/QwenLM/qwen-code/pull/23343)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23343|PR #23343]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

恢复block事件只是可重放的状态通知，不是失败/完成或ready证明。只有lost带terminated=true才表示原代次永久终止；普通lost仍可能活着。新工作可移固定包，未知Hook/工具结果继续保守阻塞。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22864](https://github.com/QwenLM/qwen-code/pull/22864)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22864|PR #22864]]。
- [#22950](https://github.com/QwenLM/qwen-code/pull/22950)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22950|PR #22950]]。
- [#22959](https://github.com/QwenLM/qwen-code/pull/22959)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22959|PR #22959]]。
- [#22970](https://github.com/QwenLM/qwen-code/pull/22970)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22970|PR #22970]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

Broker重启但Worker仍存活时，客户端持原grant接续原external Shell并只观察/搬运结果；provider匹配原身份的永久终止证明才允许严格释放原代次和建立后继。Session GET只读观察2秒，recheck/cleanup等动作使用完整确认预算。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22773](https://github.com/QwenLM/qwen-code/pull/22773)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22773|PR #22773]]。
- [#22781](https://github.com/QwenLM/qwen-code/pull/22781)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22781|PR #22781]]。
- [#22786](https://github.com/QwenLM/qwen-code/pull/22786)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22786|PR #22786]]。
- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22791](https://github.com/QwenLM/qwen-code/pull/22791)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22791|PR #22791]]。
- [#22794](https://github.com/QwenLM/qwen-code/pull/22794)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22794|PR #22794]]。
- [#22806](https://github.com/QwenLM/qwen-code/pull/22806)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22806|PR #22806]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22843](https://github.com/QwenLM/qwen-code/pull/22843)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22843|PR #22843]]。
- [#22845](https://github.com/QwenLM/qwen-code/pull/22845)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22845|PR #22845]]。
- [#22847](https://github.com/QwenLM/qwen-code/pull/22847)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22847|PR #22847]]。
- [#22848](https://github.com/QwenLM/qwen-code/pull/22848)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22848|PR #22848]]。
- [#22864](https://github.com/QwenLM/qwen-code/pull/22864)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22864|PR #22864]]。
- [#22943](https://github.com/QwenLM/qwen-code/pull/22943)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22943|PR #22943]]。


## W52独立周更复核，2026-12-28

后续未提交Turn仍保公开Turn ID，按journal admission和live/lastHarnessInput选择原生cleanup目标。SQL FAILED不是native terminal证明；worktree不ready仍不准新Turn，已有原prompt清理证明时可只重试清理，不重发模型或工具。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22497](https://github.com/QwenLM/qwen-code/pull/22497)（open）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22497|PR #22497]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

工具status outage从最后答复计算有限窗口并预留30秒末次请求，cancel未答复仍due；prepare/ack只重试原幂等身份，总180秒不重置。空闲writesStopped且无input驱逐后返回404，由控制面重新load。Shell只清原group，setsid/Windows不是同一保证。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：原questionsAdmitted一律排除Hook/MCP，使这些Session不能走持久question Action向用户确认。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22495](https://github.com/QwenLM/qwen-code/pull/22495)（merged）：被拒绝batch后内存committedSequence可能超过Store确认尾部，旧writer无法再提交取消/结算，重复recheck又可能重发模型。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22495|PR #22495]]。
- [#22546](https://github.com/QwenLM/qwen-code/pull/22546)（merged）：原prepareModel及模型恢复排除Hook Session，已保存模型请求不能在这些Session上恢复。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22546|PR #22546]]。
- [#22644](https://github.com/QwenLM/qwen-code/pull/22644)（merged）：原命令已退出，但同进程组后台子进程还占stdout/stderr，raw capture不能形成完整结束证明。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22644|PR #22644]]。
- [#22648](https://github.com/QwenLM/qwen-code/pull/22648)（merged）：短暂Broker失联导致正在运行的原工具被过早报告未知，prepare/ack的重复预算也需要合并而非重新起算。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22648|PR #22648]]。
- [#22651](https://github.com/QwenLM/qwen-code/pull/22651)（merged）：SQL标题已经持久化，通知一个没有Turn的Session却产生新claim demand，没人消费reservation。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22651|PR #22651]]。
- [#22654](https://github.com/QwenLM/qwen-code/pull/22654)（merged）：首Turn容量不足而从未提交，却被计作已有原生执行，阻止后续Turn或初始安装完成。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22654|PR #22654]]。
- [#22655](https://github.com/QwenLM/qwen-code/pull/22655)（merged）：无journal且无active Turn的初始调用离开后，poller仍给其反复保留placement，挤占容量。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22655|PR #22655]]。
- [#22659](https://github.com/QwenLM/qwen-code/pull/22659)（merged）：无未结input但旧writer已停止的resident拒绝新prompt，控制面仍以为attachment存在而不能冷开新writer。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22659|PR #22659]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（open）：手动压缩只接受resident ACTIVE head，正常空闲SEALED/released Session被拒绝，重建attachment又可能误重提已执行压缩。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（open）：Plan准入按是否有Hook/MCP整体排除，配置owner空闲仍阻止政策修改；Hook allow不能替代用户批准退出Plan。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（open）：已有历史的Session末次Turn容量不足未提交时，恢复只看最后SQL终态，找不到Harness可能仍持有的前一input。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22713](https://github.com/QwenLM/qwen-code/pull/22713)（merged）：Shell会停止原group内输出holder，旧故障fixture不再产生预期未知结果。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22713|PR #22713]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（open）：Hosted Worker未把已有HTTP Hook私网策略传给HookRunner，部署方无法显式允许内网回调。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。
- [#22730](https://github.com/QwenLM/qwen-code/pull/22730)（merged）：Hosted截断工具响应提示本地输出文件不可靠，模型需从当前Session已提交结果中按页重读完整文本。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22730|PR #22730]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)、[#22479](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22479.md)、[#22482](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22482.md)、[#22485](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22485.md)、[#22488](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22488.md)、[#22492](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22492.md)、[#22493](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22493.md)、[#22494](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22494.md)、[#22495](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22495.md)、[#22497](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22497.md)、[#22515](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22515.md)、[#22519](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22519.md)、[#22520](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22520.md)、[#22546](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22546.md)。

工具claim竞争重试最长180秒，只重复转发前明确拒绝；Turn signal停止重试不强断在途请求。tool-recovery每次只拿原630秒剩余量。blocked capture已有resultRef=null可加载但不伪造输出；wake故障测试多等settled不代表本轮验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)、[#22342](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22342.md)、[#22346](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22346.md)、[#22347](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22347.md)、[#22354](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22354.md)、[#22360](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22360.md)、[#22361](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22361.md)、[#22362](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22362.md)、[#22366](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22366.md)、[#22367](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22367.md)、[#22375](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22375.md)、[#22384](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22384.md)、[#22388](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22388.md)、[#22391](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22391.md)、[#22404](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22404.md)、[#22406](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22406.md)、[#22409](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22409.md)、[#22414](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22414.md)、[#22426](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22426.md)、[#22428](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22428.md)、[#22436](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22436.md)、[#22440](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22440.md)、[#22445](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22445.md)、[#22450](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22450.md)、[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)。

Hook取消先停止明确拒绝重试、定位原execution owner；未答复继续有界问原执行，180秒未知窗口、660秒总窗口。恢复Hook Turn可等原工具630秒/工具但仍受原Turn deadline，证据全且保存结果一致才续模型。Shell结算与capture producer_lost分离，不虚构输出。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## External恢复、Drain交接与历史读优化，2026-12-25

北京时间12-24新增16个本人PR；W52累计72个，69 merged / 2 open / 1 closed，对照main `dbc335a20804`。69个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)、[#21991](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#22001](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22010](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22017](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22018](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22027](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22072](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22091](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22091.md)、[#22095](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22096](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22104](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22106](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)、[#22165](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22165.md)、[#22185](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22185.md)、[#22194](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22194.md)、[#22202](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22202.md)、[#22210](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22210.md)、[#22213](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22213.md)、[#22249](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22249.md)、[#22252](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22252.md)、[#22257](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22257.md)、[#22258](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22258.md)、[#22260](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22260.md)、[#22264](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22264.md)、[#22266](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22266.md)、[#22268](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22268.md)、[#22273](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22273.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)。

空闲Hook/MCP在writer仍续租时先关闭owner，再quiesce/交回ownership；pending/cleanup/public Shell非v2等限制仍保。退出等待可能到达的claim窗口和abandon完成，但受总drain预算。shared External未知调用仅候选：须旧进程/子进程证据和新call fence，再做UNKNOWN→ABANDONED CAS，不以重启或PID缺失单独证明安全。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 数据库时钟、流式降载与常驻事件，2026-12-24

北京时间12-23新增27个本人PR；W52累计56个，53 merged / 2 open / 1 closed，对照main `b9013c266de4`。53个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)、[#21991](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#22001](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22010](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22017](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22018](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22027](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22072](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22091](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22091.md)、[#22095](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22096](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22104](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22106](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)。

首次模型启动恢复只接journal证明无模型/工具作用的原Turn，沿input/admission和受理快照，最多3个替代worker，workflow拒绝。旧Java→Harness SSE fallback已删，提交/恢复都走ingest与holder handoff，无holder保等待。续租异常不是失租事实，也不表示已成功；owner/generation拒绝仍权威。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)。

activation renew不与batch并发，未知前驱先结算；仅当前append确在pending batch内才能以landed结束本次调用。Hook/checkpoint前禁hold，初始input本地标记不当durable。OSS回滚清理best-effort，保护read lease/recovery与引用；退役GC按原claim确认。没有真实故障或跨副本验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Journal合批、writer再准入与可选诊断候选，2026-12-22

北京时间12-21新增12个本人PR，归W52；9 merged / 3 open / 0 closed，对照main `932f68e11bf2`。9个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变各PR原始范围和创建周。

[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)。

合批held内容尚未持久化，外部可见副作用前必须flush；丢回复重发同body，持续未知保留整批并由head/逐笔digest定性，明确拒绝则停appends并从durable log恢复。writer快路仍拒绝退役/迁移/外部owner冲突；Hook running不再早于owner started。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 压缩历史投影、诊断写入与大消息候选，2026-12-21

北京时间12-20新增10个本人PR，8 merged / 2 open；W51累计77 merged / 2 open / 0 closed，对照main `9d26a8cc75d1`。77个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21475](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)、[#21505](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21505.md)、[#21507](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21507.md)、[#21516](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21516.md)、[#21530](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21530.md)、[#21544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21544.md)、[#21545](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21545.md)、[#21562](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21562.md)、[#21563](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21563.md)。

21545仅在原Turn已settled、prompt映射可验证等条件下启用summary截断读取，Tool结果恢复仍全读。21562候选RR handoff用固定cut与256条tail摘要，后页最多1024条逆推/重投影，不能安全还原则409重载；旧export不放宽。21563候选对象缺失/摘要不符仍拒绝。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)、[#21313](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21313.md)、[#21317](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21317.md)、[#21475](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)。

claim响应丢失后按同prompt重取已认领未消费消息，transport及指定5xx保原3次额度和总预算；业务writer_conflict拒绝不重试，tenant_guard_contended保独立shared budget。21313仅让read-view测试显式RR，不把生产RC回退。候选exit2规范旧blocking receipt，不改变分组Hook恢复或重派策略。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## guard锁序、分组Hooks与JDBC最终范围，2026-12-19

北京时间12-18新增7个本人PR，6 merged / 1 open；W51累计61 merged / 1 open / 0 closed，对照main `a13497a89386`。61个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20874](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#21030](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21030.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21160](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21160.md)、[#21182](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21182.md)、[#21245](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21245.md)、[#21259](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21259.md)、[#21270](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21270.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)。

持久化Hosted新HookPlan记sequentialScope=group，按原occurrence/index恢复结算child并隔离组内输入；无scope旧plan仍按旧事件级串行，不能恢复时重派副作用。HolderWaits成功联合确认item open/holder live才延后调用者safety重复读；失败仍原回读，所有权和reply期限未延长。schema重建策略不是旧开发catalog自动升级保证。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 元数据快读、事件锁域与分支迁移，2026-12-18

北京时间12-17新增8个本人PR，7 merged / 1 open；W51累计52 merged / 3 open / 0 closed，对照main `a644f4695a81`。merged中50个在main，2个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#20953](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)、[#20960](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20960.md)、[#20967](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20967.md)、[#21030](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21030.md)、[#21064](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21064.md)、[#21069](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21069.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21081](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21081.md)。

普通ingest依然在原Turn owner/epoch/lease条件更新后发布，终态最后一条才结算，不以缩锁代替恢复证明。20953已合：context投影快路不等于写授权，head缺失仍history_unavailable，落后投影才重授权并SHARE重建；过期逐项重查。开发分支V4的无历史目录baseline要求先满足时间戳默认值/列序，不意味着main已支持该链。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## seal预算、游标推送与锁优化候选，2026-12-17

北京时间12-16新增10个本人PR，7 merged / 3 open；W51累计44 merged / 3 open / 0 closed，对照main `609b4b916fda`。merged中43个在main，1个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20703](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20842](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20842.md)、[#20844](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20844.md)、[#20854](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20854.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20863](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20863.md)、[#20874](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20889](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20889.md)、[#20927](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20927.md)、[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#20953](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)。

镜像发布HTTP预算是min(requestTimeout,2秒+ceil(bytes/2048)毫秒)，不包含整个seal或服务端强制SQL取消。发布/关闭顺序由原writer锁判定。cursor-only延后仍依赖journal tail重放和lease恢复；heartbeat、recovery_blocked、flush/park及cursor对账保留。锁降级保原root顺序和mutation重查；候选快读不当写授权。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 恢复镜像、流式收尾与Boot验收边界，2026-12-16

北京时间12-15新增14个本人PR均merged，W51累计37 merged / 0 open / 0 closed；对照main `cab776b00ca8`。本节替代旧日期重叠现状，保留原PR范围；四个原候选已合，历史候选措辞只记录旧快照。

[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20567](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20567.md)、[#20569](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20569.md)、[#20578](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20578.md)、[#20582](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20582.md)、[#20647](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20647.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20681](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20681.md)、[#20690](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20690.md)、[#20703](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20724](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20724.md)。

恢复镜像publish走完整重放，shadow双路比较仍采用完整结果，read才读镜像加tail；未设QWEN_HOSTED_RECOVERY_IMAGE为关闭。seal至少64个tail事务best-effort发布，坏镜像不丢原journal，tracker不连续停止发布。boot故障定义的70秒/15秒界限、设计记录的一次三Session结果与本轮静态核对严格分开；删feature模拟不等于旧二进制验收。V1现冻结，未来V2+；schema引擎不是文档修改的产物。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20387](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20387.md)、[#20388](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20388.md)、[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20423](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20423.md)、[#20471](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20471.md)、[#20479](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20479.md)、[#20485](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20485.md)、[#20490](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20490.md)、[#20491](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20491.md)、[#20514](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20514.md)、[#20535](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20535.md)、[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20567](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20567.md)、[#20569](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20569.md)。

boot失联与writer身份冲突分码：同owner只因boot失效需等poll重获epoch后reacquire，未知append继续原settlement。恢复遇精确superseded拒绝才驱逐本地对象，先fence本地写再abort，不seal或stop继任者远端Runtime。相关MySQL/故障用例仅核对定义，未在本轮执行；自动任务两个未交付码映射503仍open。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## W50独立周更复核，2026-12-14

北京时间12-14周一上午独立复核12-07至12-13完整创建周：99个 @doudouOUC PR，98 merged / 0 open / 1 closed；main `87934284a4e4`。本节替代较早日期的重叠现状，保留原始PR范围和历史正文。

[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#20202](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20202.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)、[#20306](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20306.md)。

审批能力读回保留已有auto，只保证当前状态可表示，不承诺降级后还能切回auto。轨迹bootstrap固定事件水位后接续选中Session事件，断流/过期cursor保守重同步；不从缺失计量拼造执行证据。boot-bounded lease仍未实现，原stall/存储租约/代次围栏未被设计文档替换。干净空闲挂起的SEALED/READY、released会话可在原审批入口变更策略，但须journal/activation及wake或seal证明匹配，且无活动Turn、待决Action、后台/parked持有、未结operation、保留Runtime、排队消息或清理债务；不唤醒Harness，不把head改成ACTIVE，原授权、revision CAS及通知保留。

本次只复核完整PR inventories/diff、固定heads及最新main并执行文档/源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、浏览器、provider或性能验收。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#20202](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20202.md)、[#20206](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20206.md)、[#20208](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20208.md)、[#20223](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)、[#20230](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20230.md)、[#20231](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20268](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20268.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20276](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20276.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20285](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20285.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)、[#20306](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20306.md)。

ACP保存异步控制结果和发送序号以支持有限重连，不会自动重放执行中的shell；合成resync/错误通知非耐久。boot lease长存储租约加boot/epoch上界仅设计，拒绝码/grant过期/latch/timer计划均未落地，不承诺接管已改善。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19798](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19933](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#20039](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20039.md)、[#20042](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20042.md)、[#20047](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20047.md)、[#20048](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20048.md)、[#20052](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20052.md)、[#20053](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20053.md)、[#20067](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20067.md)、[#20072](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20072.md)、[#20097](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20097.md)、[#20126](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20126.md)。

区分三种证据：覆盖设计记载required-tier历史通过；新指标显示本副本停靠/恢复信号；实际Hosted启用仍需目标负载门槛。Harness统计丢回复可能重传重复、进程重启可能丢关联，不能当exactly-once历史账本。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 指令固定、热路径降载与临时文本对账，2026-12-12

北京时间12-11新增13个本人PR，均merged；W50累计71个，70 merged / 0 open / 1 closed；main `d55e7fb88be6`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19790](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19888](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)、[#19894](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19894.md)、[#19896](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19896.md)、[#19901](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19901.md)、[#19902](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19902.md)、[#19917](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19917.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19929](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19929.md)、[#19933](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#19953](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19953.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#19963](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19963.md)、[#19975](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19975.md)。

旧journal读取单次解码现已merged，原拒绝范围/品牌入口约束保留。parsed append的unknown-outcome重试保留同组events/marker/digest；临时delta可在pusher重启后继续ack，进程死亡前未确认文字不能承诺保留，靠原message/attempt撤回和最终持久文本对账。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 后台Trace、存储热锁与单次解码边界，2026-12-11

北京时间12-10新增18个本人PR：17 merged / 1 open / 0 closed；W50累计58个，56 merged / 1 open / 1 closed；main `7529f257a007`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19563](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19563.md)、[#19574](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19574.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19678](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19685](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19709](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19729](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)、[#19731](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19731.md)、[#19736](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19736.md)、[#19737](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19737.md)、[#19772](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19772.md)、[#19776](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19776.md)、[#19783](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19783.md)、[#19790](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19791](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19791.md)、[#19792](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19792.md)、[#19795](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19795.md)、[#19798](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19807](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19807.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19821](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19821.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19841](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19841.md)、[#19888](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)。

wake可选trace读失败只丢link；observation每poll关联原tool admission；adopt/drain/MCP reclaim仍守原身份/active execution/mount claim。ingest无事件起步不抢202，消息物化仍按stream序号和完整性。单次解码尚未合入。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## Tracing、冷开恢复与P2-a最终范围，2026-12-10

北京时间12-09新增14个本人PR：13 merged / 0 open / 1 closed；W50累计40个，39 merged / 0 open / 1 closed；main `02e2dd895050`。本节覆盖下方旧日期中重叠的现状；关闭方案不算main能力，创建周和历史正文不移动。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19563](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19563.md)、[#19574](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19574.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19678](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19685](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19709](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19729](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)。

trace只关联原身份，不驱动恢复；parked关闭span不表示已决定，background子任务span只证明dispatch。未提交终止撤demand、满load槽短poll；预读并发但按journal顺序应用/失败。publication v3关闭未合入，workerVersion仅告知provider期望发行版。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## ingest降载、ACP互通与Shell捕获，2026-12-09

北京时间12-08新增11个本人PR：10 merged / 1 open；W50累计26个，25 merged / 1 open / 0 closed；main `ad796ee67cdf`。本节明确覆盖下方旧日期中重叠的现状，保留原PR创建周及独立设计。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

请求唯一键更新、ingest的DB lease/快照和not_started回收解决不同边界；stop renewal、pending close、capture drain并不能互相替代。extension恢复仍重准备，编码fallback只保护结果结算；ACP重连接管以SQL generation fencing。候选P2-a的生命周期回复仅证明admission。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## W50首日：请求围栏、ACP与Hook输入，2026-12-08

北京时间12-07新建15个本人PR：13 merged / 2 open / 0 closed；主干对照 `5afe3392f9e7`。两个未合入PR仅登记当前open diff，本节覆盖下方旧日期中重叠的现状，不移动原创建周。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)。

已提交ANSWERED与失主close仍按SQL结果竞态收口；约500ms存活检查不是即时故障通知，也不等于执行已取消。Hook的plan/inputRef/parts闭包覆盖审批、取消及workspace/native恢复，保60KiB单资源和原总预算。19397新增真实MySQL+替换Harness测试定义，但本次未执行，不能当故障验收。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 验证命令见实现页；历史正文及独立设计保留。


## W49 周更复核，2026-12-07

独立核验北京时间11-30至12-06完整创建周，87个本人PR：86 merged / 0 open / 1 closed；86个merged均在main `085539c608d7`。本节覆盖下方日更中重叠的现状，旧日期快照及原PR范围保留。

[#19302](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md)、[#19305](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md)、[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md)、[#19287](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md)。

19302已合入，但存活检查只发生在排队续期窗口，不是即时死亡通知、writer停租或已交付执行取消；后继重选仍沿原dispatcher。19305已合入但不是关闭对外JSON/journal校验。

并发槽位当前也计入recoveredTurn，parent前台等child仍让槽；32项引用缓存未命中可回原读取解析，clear可清空。没有把源码/测试定义升级为故障恢复或性能验收。

本次核对完整PR diff/changed files、固定head和最新main，仅执行文档与源码静态检查；未运行产品测试、构建、CI、MySQL、Hosted或部署/性能验收。验证入口见实现页。


## 请求预算、Turn槽位与模型轮次，2026-12-07

main `03ee6bfaef7f`；12-06新建本人PR新增7个，W49累计87个：84 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19270](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19270.md) 已合入：Session交付重启回复期限，leased fresh ingest可续排队；死holder修正仍open。

[#19274](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19274.md) 已合入：模型发布声明nested refs，stage闭包免重复解析；后续释放缓存另归19287。

[#19280](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19280.md) 已合入：扩展maxTurns约束模型轮次，原prompt stamp延续恢复预算。

[#19287](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md) 已合入：仅缓存最后一个释放声明的引用列表，重复提交仍验完整ref。

[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md) 已合入：可选并发Turn槽位门先保cancel/decision，parent等待child暂让槽。

[#19302](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md) 当前open diff：leased排队续期前查holder存活，死亡走原close而非无限续期。

[#19305](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md) 当前open diff：本地JSON副本保字节/深度门，外部记录parser不变。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 已合入：普通push在原writer/Session/Turn CAS条件下接纳遗失202。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 已合入：原Harness终态退休SDK prompt标记，下一prompt有界等待清理。

19233/19250现已合入：遗失202接纳和原Harness终态标记退休分别解决admission及SDK后续探测。19280用原prompt轮次stamp延续child预算；不代表迟到202、取消/接管或负载路径已实测通过。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## Pull轮询、权限合入与ingest后续，2026-12-06

main `df5fbc2cd0a0`；12-05新建本人PR新增8个，W49累计80个：77 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19191](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19191.md) 已合入：ACCEPTING健康读不扫描计数，drain和metrics仍按原证明。

[#19194](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19194.md) 已合入：startedClaims只抑制原claim的立即答复，不撤销或重建placement。

[#19202](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19202.md) 已合入：副本内新claim串行，tenant guard超时后跳候选，保原身份锁序。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 当前open diff：普通push可在严格CAS前提下接纳遗失202；main仍原not_ready拒绝。

[#19242](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19242.md) 已合入：Skill grants仅修事务可写性，原writer/policy授权不变。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 当前open diff：原Harness终态证明退休SDK prompt标记，下一prompt有界等清理。

[#19251](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19251.md) 已合入：到期Session请求不再启动，ingest重试退避但不改原围栏。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 已合入：默认关闭的策略门与Skill持久激活授权；19242修可写事务。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 已合入：声明/pin/发布者策略交集的MCP trust，显式规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 已合入：子代理模式受声明/父/策略上限，includeSubagents显式查询。

三项权限PR已合入，不等于默认开启或真实路径验收。19242保原writer代际拒绝；19233候选在原writer/Session/Turn CAS下接纳遗失202，不处理CANCELLING/end marker或预算耗尽失败；19250候选仍以Harness原终态为证明。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## 锁优化后续与扩展权限边界，2026-12-05

main `e474234acb96`；12-04新建本人PR日更，新增10个，W49累计72个：68 merged / 3 open / 1 closed。本节取代旧日期重叠现状，保留原PR和创建周。

[#19115](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19115.md) 关闭未合入：413分类与异常保真仅作历史方案观察。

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

19139 work-poll stall同时停止writer和activation续租，并处理晚完成load/unary；19144仅全部重叠阻断均为已请求drain时才重试，保原claim/preparation预算。停续租/可重试不代表旧worker已经释放或新副本已经接管。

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

[#19102](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19102.md) 已合入：减少重复读和monitor持有，未执行性能/并发验收。

[#19103](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19103.md) 当前open diff：OSS外移、operation粒度claim和三个索引，main未采用。

[#19104](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19104.md) 当前open diff：只读降共享锁与version CAS，main仍原写锁路径。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 已合入：P6统一Hosted Pull，后续main已共享契约/无TCP；非部署验收。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 已合入：SQL ACP多副本关联/代际SSE及最终取消竞态处理；未独立验收。

[#18979](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 已合入：有持久回读前提的authority历史淘汰，未报告堆实测。

[#18981](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 已合入：external Workspace/独立scratch按原身份冷接管。

19060依据SQL claim/hash向原holder尽力取消side-query；19062共享cleanup retry节奏与wake前缀继续点，accepted不等于confirmed；19076仅既有holder的unattached event push，并按SQL epoch精确退役缓存/heartbeat，SQL失败不清未知项。19074保原围栏，只在事务外有限重试真正deadlock。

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

18924只对unbound创建的真正deadlock victim重试最多3次；18926删除时共用10秒异步Hook排空窗口；18972按原请求/绑定退役清进程缓存，SQL失败保留未知槽；18994只放行零活动dedicated binding。原身份、原执行与终止证明均未放宽。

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

[#18839](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18839.md) 已合入：load先于请求、quiescing claim归还、虚拟线程同drive等待；不改停滞/lease窗口。

[#18845](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18845.md) 已合入：原operation围栏下生命周期placement-only claim，close无holder不伪造回答。

[#18849](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18849.md) 已合入：认证HTTP/SSE ACP文本/permission试点，显式WebShell开关；多副本/完整协议待验。

[#18861](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18861.md) 已合入：仅MySQL job去重Broker单测，保两类Node producer和完整Failsafe。

[#18878](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18878.md) 当前open diff：Duration配置解析/可选依赖元数据扫描修复，未宣称main或CI已恢复。

[#18870](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18870.md) 已合入：holder上的side-query/client-files，路径限定剥凭据、原身份与nonce派生恢复。

18839只在quiescing拒绝时归还未消费claim，旧boot/epoch围栏与已交付未知结果保留；不降低45秒停滞窗口/原writer lease。P5.0/P3.0是opt-in诊断/测量定义，本次无耗时或成功率结果；durable local夹具不替代业务provider。

本次完整核对 changed files/patch、固定 PR head 与 main，执行文档引用/统计/源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、provider、性能或浏览器验收。 保留下方旧日期历史与独立调度设计。

## P1.2接线、P3前两步与外部Runtime恢复，2026-12-01

main `347961396523`；本节按11-30创建窗口整理，重叠现状取代下方旧日期“holder尚未接线”等口径，保留各PR原范围与历史。W49新增12个本人PR，均merged main；不移动旧周PR。

[#18684](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18684.md) 已合入：请求表、DB deadline、boot/epoch围栏和交付证据；原PR不含通道接线。

[#18690](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18690.md) 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。

[#18705](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18705.md) 已合入：pull-held原Turn lease先交接再events/push，取消经通道并保单终态。

[#18708](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18708.md) 已合入：ingest/能力门下允许池外poller，既有holder在关claim后仍可收请求。

[#18720](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18720.md) 已合入：release原事务过期当前epoch请求，takeover继续撤销更旧epoch。

[#18722](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18722.md) 仅设计合入：P3.0–3.3分片；后续容量/首次认领实现另案，不等于测量验收。

[#18725](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18725.md) 仅测试合入：开启pool使surface门真正挂载work routes，不改生产准入。

[#18728](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18728.md) 已合入：持久drain fence下重放原seed取得停机证明，不重新准入为READY。

[#18736](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18736.md) 已合入：可选常驻claim上限，去重resident/opening；不限制push create或驱逐。

[#18737](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18737.md) 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。

[#18751](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18751.md) 已合入：external-files冷副本attest/adopt原Session，无新acquire或常规请求重派发。

P1.2现在有SDK注入→SQL请求→私有poll→原loopback→reply链路；pull-held的原stream入口改为先交Turn lease再events/push，取消保holder并跨Java节流。池外poller须ingest/能力门，poll文档缓存60秒，45秒停滞停止writer续租；共享Bearer仍属同信任域。client-files注册不能恢复token而拒走通道，side query/包准备和无live holder的lifecycle仍有push依赖。不是全局无Java执行、逐实例认证或已完成部署验收。

P3.1可选QWEN_HOSTED_HARNESS_MAX_SESSIONS只限制claim，resident/opening去重，不限制push create。P3.2首次放置开关默认false，须work-pull/ingest及近60秒报告空slot的first-placement/1 poller；无head用load:null，原create经通道，保30秒reservation/fallback与虚拟线程最多2秒SQL短等。P3.0/P3.3的测量/信号优化不据设计或合入声称完成。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## W48恢复交付与未验收范围，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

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

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。

[#18557](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18557.md) 已合入：默认关闭的fresh ingest选择、原子RUNNING owner转交、取消优先认领和重放202推送；非全量无stream。

[#18559](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18559.md) 已合入：默认关闭MySQL-only GC wake，SQL任务权威和1秒polling兜底；不含全量清理/receipt裁剪。

[#18561](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18561.md) 仅设计合入：P1.1 claim与P1.2 holder通道分开；后续服务端已部分实现，CLI poller仍缺。

[#18589](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18589.md) 已合入：DB时钟30秒claim reservation，成功writer acquire消费；不绕过原takeover/lease证明。

[#18592](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18592.md) 已合入：默认关闭P1.1私有poll/claim与30秒push fallback；当前CLI poller和P1.2 holder通道仍未实现。

[#18594](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18594.md) CI定义已合入：MQ case强制参数、精确method选择与报告fail-closed；非本次实测CI通过。

[#18608](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18608.md) 已合入：GC source扫描USE改FORCE unique-id索引，更新查询预算测试识别；未量化性能。

event-ingest.enabled现在已由18557接到fresh submit与原子RUNNING owner转交，默认false；成功后Java不再为该Turn开stream，取消仍可立即认领，重放202重启推送。关闭/能力不足及已有恢复保stream；这取代旧日期“尚未接线”，不代表部署已开启或Java死亡连续执行已验。

P1.1的30秒DB reservation、私有poll、静态成员容量门与30秒push fallback已合；harness-pull.enabled默认false。当前CLI/Core没有work-pull/1广告或poll loop，P1.2 holder-channel/请求回复表和未配置成员仍仅设计，不能把服务端片段说成已运行的完整pull或取消Java直连。

GC MQ为默认关闭的MySQL-only wake：SQL operation/claim/generation/cursor仍权威，DELETE完成后尽力发独立DELAY topic/普通group，1秒polling保漏消息/后续页/lease恢复。worker可分离，三配置全空polling-only、部分配置拒启动；不实现外部对象清理或30-kind receipt裁剪。18594让CI强制精确case与报告，18608固定source索引；本次均未执行。

本次仅完整diff/文件、源码、引用、格式和命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及现有调度设计，createdAt归属周不变。

## 共享 Broker 入口与事件 ingest 前两片，2026-11-28

main `95502a5c27b9`；本节更新11-27日更，重叠状态、配置和路径取代下方旧日期口径。

[#18463](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18463.md) 已合入：execution poll的类型化网络/超时错误进入原Turn恢复，CANCEL_REQUESTED补重观察；非任意异常放行。

[#18497](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18497.md) 已合入：Broker迁入Spring私有listener，保token/容量门，移除专用socket配置并更新本地两端口和chart origin。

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

[#18426](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18426.md) 已合入：SQL哈希ticket、DB时钟30秒和条件DELETE单次消费；upgrade重读binding，配额是软预算。

[#18431](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18431.md) 已合入：200ms固定延迟批读订阅Session水位，通知后按原cursor回SQL；非消息总线或延迟SLA。

[#18433](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18433.md) 已合入：精确already_attached冲突可被动重附着；保代际/身份门，双控制面测试不等于任意拓扑验收。

[#18440](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18440.md) 已合入：私有认证下无client只读status，2秒有界和精确placement/prompt核对；不加载或接管Session。

[#18443](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18443.md) 已合入：原锁/证明下RELEASED takeover将旧lease截至DB now，不抢占普通活写者。

[#18444](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18444.md) 已合入：单Pod两个loopback Harness成员及wake dispatch配置；不是多Pod/跨主机HA或部署通过。

[#18453](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18453.md) 已合入：审批恢复也重接后台publisher，settled Monitor精确释放旧hold并规范cleanup commandId。

[#18455](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18455.md) 已合入：原prompt限定的Broker恢复标记与精确解block，外部EXECUTING有界重观察；未独立failover验收。

18353最终已撤出早期身份读取补丁，交付恢复记录闭合校验与publisher fencing。placement释放不是抢占活writer；池回收仍需SQL seal/lease证明，单Pod双Harness不是跨机HA。action-parking仍默认关闭，chart只显式开wake dispatch。18455已合入原Turn限定的Broker恢复链；测试定义仍不代替真实failover验收。

本次仅文档/源码静态核验，未执行产品测试、构建、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留完整旧日期史料和createdAt周归属，不采用旧段状态作为当前承诺。

## S8a、职责拆分与验收边界，2026-11-26

main `be11490df47e`；本节更新11-25日更。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 已合入：Runtime状态/Boot/模型配置和固定定义用命名值，保历史wire/digest与动态扩展。

[#18276](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18276.md) 仅测试/fixture合入：原证书、SQL与真实Harness换代矩阵；当前登记修复18353仍open，未独立验收。

[#18279](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18279.md) 仅设计/前置测试合入：固定definition识别Shell两lane与原reservation，生产放行另由18303实现。

[#18290](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18290.md) 已合入：16职责模块、原注册顺序/状态作用域与re-export保留；非新协议或pull调度实现。

[#18303](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18303.md) 已合入：固定definition与lane识别version0公共Shell原计划，保team-lead/派发后/公共Shell+MCP等边界。

[#18353](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 当前open：ResultSet共用UTF8身份读取消除String/byte[]假定，并增加version0两lane验收定义。

当前public Shell version0按原definition/profile/captureBytes识别两lane，仅派发前等待；background只有publication lane。公共Shell+MCP仍被idle谓词阻止，MCP profile原等待与之不同。action-parking仍默认关闭且依赖wake dispatch，不能由测试合入推断启用或验收。18353仅当前open登记前置修复。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。

[#18132](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18132.md) 已合入：本地未准入取消查询 Session 最后 accepted input，只按完整 cleanup 证据定向 recheck，缺证据保持保守。

[#18151](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18151.md) 仅设计与实施前测试合入：按冷恢复前提分切片扩大停靠，未一次实现图片/wake/Hooks/MCP 等能力。

[#18157](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18157.md) 已合入：共享冷恢复形状门、持久等待携 typed refusal 注册，按每个等待首个原因计数，不放开既有禁区。

[#18164](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18164.md) 已合入：原附件存在可恢复为空文本，按undefined区分缺失，保原形状/证书门。

[#18166](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18166.md) 已合入：command-step真实freeze与共享恢复shape，最终补bare-load保护；后续Hooks/MCP另案。

[#18170](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18170.md) 已合入：原wake审批优先恢复；传输暂态重试，持久拒绝走aftermath，不误确认child消费。

[#18186](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18186.md) 仅设计修正合入：原回收保护要求后续由18234实现，受限MCP审批由18236接线。

[#18187](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18187.md) 已合入：后台能力随 grant 协商，staged wake 使证书立即到期而保留原身份，事务解除 SQL 停靠。

[#18190](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18190.md) 已合入：资源/artifact 类型对齐，转换放在 probe 侧并保精确残余条件；MySQL 计划断言未独立执行。

[#18194](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18194.md) 已合入：wake owner 证书和 grant，不新建 ma_turn；按原输入/审批修订唤醒并保 cleanup 边界。

[#18203](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18203.md) 已合入：共享 wake 来源集增加channel/pr_event，复用原审批恢复，不重跑新输入。

[#18211](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18211.md) 仅测试合入：从索引名提升到实际复合键使用列，增加取消证据规模场景。

[#18212](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18212.md) 已合入：仅本地未准入取消允许旧cleanup欠账，保锁/准入识别和后续清理证明。

[#18216](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18216.md) 仅测试/文档合入：按主题与fixture拆分原巨型文件；固定Git diff核实API逐文件统计差异。

[#18218](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18218.md) 仅设计/测试合入：核配置owner与启动Hook/原prompt历史；不等于新增原生Hooks停靠代码。

[#18224](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18224.md) 已合入：去lineage专属拒绝，relay对closing/open_busy保lease无损重试；父等子仍非本范围。

[#18231](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18231.md) 仅设计/测试合入：核public-children既有Shell原reservation恢复，不新增普通Shell停靠。

[#18233](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18233.md) 仅测试合入：关闭前等待hasActivePrompt=false，消除与Runtime释放的测试竞争。

[#18234](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18234.md) 已合入：sealedFor仅给无Action证书的owner回收证明，idle/expedite共用。

[#18236](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18236.md) 已合入：owner限定、Hook结果digest只读恢复、MCP原目录/输入核对及bare-load保护；非任意Hooks/MCP放行。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 当前open：状态/boot/model/定义投影改命名值，保wire/digest与动态扩展，不是schema迁移。

当前资格不再沿用旧日期段的图片/lineage/wake/Hooks/MCP一概拒绝：原输入、保存计划、owner、Hook结果和MCP原目录仍逐项校验。wake owner无SQL Turn，background staged wake保原证书并使其到期；command-step wake、activation Hook owner等仍拒绝。action-parking默认关闭且要求wake-dispatch，MCP还需可保留连接；不等于部署已开启。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## W48 恢复与停靠覆盖增量，2026-11-24

main `2fef40262f36`；本节更新北京时间11-23创建的个人PR，保留旧日期史料，重叠状态与实现边界以本快照为准。

[#18125](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18125.md) 已合入：application/context 双加载器发现、按 factory Class 去重，保真正重复 kind 拒绝和原后端校验。

[#18132](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18132.md) 已合入：本地未准入取消查询 Session 最后 accepted input，只按完整 cleanup 证据定向 recheck，缺证据保持保守。

[#18151](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18151.md) 仅设计与实施前测试合入：按冷恢复前提分切片扩大停靠，未一次实现图片/wake/Hooks/MCP 等能力。

[#18157](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18157.md) 已合入：共享冷恢复形状门、持久等待携 typed refusal 注册，按每个等待首个原因计数，不放开既有禁区。

[#18164](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18164.md) 当前 open：原附件输入可恢复为空文本，统一缺失判定；main 尚不承诺纯图片等待停靠。

[#18166](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18166.md) 当前 open：真实冻结 command-step waiter，共享扩展恢复形状门；普通 Hooks/MCP 批次不因此开放。

[#18168](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18168.md) 仅规则文档合入：一次性服务限制输出并配对清理，后续 MySQL 专项细节由18183收敛。

[#18170](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18170.md) 当前 open：部分 wake 来源优先恢复原 await_action；与main已合的取消/推进 fallback 是不同路径。

[#18172](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18172.md) 已合入：await_action 原 Action 取消并推进等待，未读到持久 verdict 不消费输入；不是恢复原审批。

[#18173](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18173.md) 已合入：内部受契约中间件保护的 metrics 接真实 suspensionStats，保可选回调兼容，不改变停靠门。

[#18183](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18183.md) 仅文档合入：MySQL操作归模块README，明确输出上限、真实PID存在性与确认停止后删除。

[#18186](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18186.md) 仅文档修正合入：MCP Action park回收豁免是S6待实施项，不是现有Broker能力。

原Phase4仍默认关闭，当前main保留文本、command-step、wake-owned、Hooks/MCP等相应门；图片/command-step/恢复wake等待的候选不等于已扩大停靠覆盖。设计的MCP owner回收保护也尚未接线。

本次仅完整diff、源码/测试定义与文档静态核验，未运行产品测试、构建、CI、MySQL、Hosted、provider、OSS、性能或浏览器验收。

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

[#17961](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17961.md) 已合入：adopt/client/close 统一 clientLock，map 清理与旧 client close 留锁外；非 SDK wire/发行变更。

[#18019](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18019.md) 已合入：同行 hash 改原业务键、保 VARBINARY/登记标记/跨表与生成身份，前缀仅非唯一索引；不是全库去哈希。

当前 main 仍47业务表、无数字reader协商；原3a到期仍active的描述已由 transport passive 修正取代。3b仅 open 候选，不把设计或测试定义当已部署能力。

本次仅核完整 diff/文件、源码与测试定义并静态审计，未运行产品、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期段，重叠状态、键路径与方案以本节为准，createdAt 周归属不变。

## 版本事实、wake戳与恢复收敛，2026-11-21

main `0ca8266fff86`：[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md)已合入最终+5800/-724、73文件：保SQL/GC/未知PUT债务边界，最终撤回PUBLIC Session的channel scope-key join，发现SQL移ChildResultRelayQueries；后续正文回收见17907。原规模不计后续PR。

[#17864](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17864.md) 数字storage-reader头/字段/bean已删除；has_activity_diagnostics单调事实保restore重建。新header省minimumReader、显式旧字段仍验证；Action普通v3/批量question v4。V1仍47表、重建开发catalog，不是reader5继续协商或旧状态兼容。

[#17869](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17869.md) 原3a的独立dispatcher/四态proof/不入缓存路线由seal-time wake stamp替代，后续17908有代码；本 PR 仅为设计交付，不把历史H2复现当MySQL验收。

[#17871](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17871.md) ordinary files用lifecycle2，external-files保1；SSH/pool按feature/profile/isolation与配置准入child，root才launch。已受理SSH attach/background面依持久publicChildAgentsVersion，新建开关关闭不剥离既有面。

[#17886](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17886.md) ACTIVE head可凭同turn的native来源terminal、无cached attachment/active Turn/其他durable义务返回ready；SQL终态/缓存空单项不足。recheck typed decline409，其他不可达503并保cause。

[#17907](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17907.md) 正文回收撤ACTIVE-only，以coverage/PUT闭合及原锁证明推进SEALED包退出32项窗口；pristine/header/original receipt读SQL空正文时从pack按原revision/digest/length回读。

[#17908](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17908.md) 默认wake-dispatch.enabled=false，acquire/renew grant广告后才放行未来未尝试wake。正常seal认证精确revision，acquire清戳；现有兜底到期跳proof后被动load，无戳保旧证明。transport未来/空pending给NOT_DUE，到期仍原activateForWake；不新增dispatcher。

[#17909](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17909.md) 仅把publication lifecycle IT的v1见证移external-files/协议1；不改变ordinary files2生产行为，也未由本次运行MySQL。

[#17912](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17912.md) 独立3b仍仅提案：worker捕获/Monitor策略/有序outbox，Broker现有租约下拉取stage，先attach后drain、稳定record水位幂等及仅排空终态wake。取代父设计持久worker授权/三方交接；stage原始字节不先于journal提交删，无3b运行时接线。

[#17927](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17927.md) 当前open只把ma_tenant_guard两domain改VARCHAR96/0900_bin可读scope，仍参数化插入/锁与timeout；全库去哈希只是计划，不能作为main能力承诺。

[#17932](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17932.md) passive遇精确runtime_broker_runtime_lost后只读原账本；全部pending abandoned才结算，混合/未知/无pending仍原拒绝，不acquire替代owner或execute。

[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md)、[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md)、[#17805](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17805.md) 的原设计/Phase1边界保留；当前状态由后续seal戳与native-terminal代码扩展，不再一律要求所有pending notBefore常驻，也不把所有ready概括为SEALED。

本次仅核完整diff/文件、源码与测试定义并做静态审计；未运行产品、构建、CI、MySQL、Hosted、OSS、性能、provider或浏览器验收。保留旧日期段，重叠状态/路径/reader与方案以本节为准，不移动createdAt周归属。

## MCP挂起保活与SQL候选，2026-11-20

main `41f98a638dc4`：[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) Phase 1 已合入 main：idle10分钟、最多10% jitter、8冷开、30秒工作等待与5次teardown；首次teardown后不可回滚，停续租/activation release/seal后stopLocal。自动清gate的租约+请求超时+margin推导仍需真实迟到请求证据；SEALED或缓存缺失单项不证明ready。[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 原设计范围不变，后续实现不回填成本设计已验收。

[#17749](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17749.md) 已合入可选 MCP parking：`HostedMcpSession:suspend/park` 仅保settled/active原owner，重开 acquire→status→revalidate，HTTP5秒ping（-32601可接受），替代落定后退役旧配置。`RuntimeBrokerService:mcpParkable/reclaimParkedMcp` 只在回收job装配时广告，排除external；mount claim防后继被释放。默认mcp-parking.enabled=false、idle30分钟、scan1分钟、batch100（1至1000）；维护busy只加速下一趟，仍核SEALED。worker原16连接quota仅选其他owner闲300秒且无pending的最旧连接。pending配置/操作仍阻挂起，client-files按active判断；park保留存储成员资格，不是跨主机连接恢复。

[#17753](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17753.md) 已把`creationToolProfile`移至`AgentSessionAdmissions`，facade委派与decomposition清单同步，不改profile/权限或门禁阈值；默认Skills发现/receipt pin语义不变。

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

[#17466](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17466.md) 已入 main；VolumeUUID 稳定身份与离线 plan/begin/retire/complete；混合 legacy plan/稳定 completion 核同卷锚点并保原稳定字节，拒错卷/替换/活跃 writer。

[#17480](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 已入 main；共享 Workspace 按完整 request slot 找原 READY owner，保 scope/generation/drain，不 provision 替代者。

[#17507](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17507.md) 已合入：共享 Failsafe execution，保 profile 选择器，补专用 Bean 与发布 gate 断言。

[#17508](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17508.md) 已合入：实例内 dispatchOnce 与可关闭续租句柄，SQL fencing 仍由调用方负责。 `LeaseRenewalRunner:dispatchOnce/startFixedDelay/startFixedRate` 保提交失败清 key、sticky 失租与原节奏，不构成分布式 exactly-once。

[#17510](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17510.md) 已合入：两端与 launcher 限 canonical origin，保 HTTP loopback；不是通用 SSRF 方案。 `managed-runtime-broker-url.ts:resolveManagedRuntimeBrokerBaseUrl` 与 `HarnessBrokerUrl:read`、pool launcher 同步拒非标准 IPv4/端口/path；HTTPS 不替代出站授权。

[#17521](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17521.md) 已合入：coded404 按引用清缓存，准入单次恢复/pool 重选，Turn 重入绑定与快照。 只重试 404 hosted_session_not_found；不重放 stop/cancel 等操作，不省略 lease/snapshot/watermark。

[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 仅设计文档合入：提出 idle suspension/失败 gate 与四阶段边界，未启运行时能力。 十分钟/八个冷开与后续 Runtime owner、wake、parked approvals 均非已接受默认或能力；首次 teardown 后未知结果保 gate/原证据，不能复活半关闭对象。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、Hosted、浏览器、真实 provider 或平台验收。下方日期段保留历史；重叠状态、路径与边界以本节为准，不移动 PR 创建周。

## 归档、外部内容与恢复候选，2026-11-17

main `1e455fd68a26`：[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 后不能继续运行旧 CSI/resident admin 或配置 Kubernetes Runtime/discovery；冷归档不是可直接安装的 provider，部署在 Kubernetes 上与该 Runtime backend 是两回事。[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅功能分支的外部 content child 按原 lineage 回收，[#17457](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17457.md) 新 Workspace 在 harness.loadTimeout 预算内准备，持续查取消/dispatch lease，晚完成不再提交。

[#17459](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) 超时 append 结算、[#17466](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17466.md) macOS 同路径身份 plan/begin/retire/complete 和 [#17480](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 共享扩展原 owner 查找仍为当前 open diff，不能作为 main 能力承诺。重认定要求原停止证据、有效 fence、无活跃 writer、原 inventory digest；不能直接修改 marker/catalog 解除拒绝。

本次只核源码、diff、完整文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方日期段保留历史；重叠的状态、路径与配置边界以本节为准，旧周 PR 不按后续合入时间移动。

#17450 的 merge 目标为 `stack/17247-external-content-base`，不是 main；本节有关 content child 的说明仅为功能分支观察，不能作为 main 能力承诺。

## W46 完整周复核，2026-11-16

main `516e963f7a40`：[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 保留非空独立 HTTP 浏览器 token、签名密钥至少 32 UTF-8 字节；当前 terminal upgrade 另经路径白名单和一次性 ticket，不能用 bearer HTTP 测试替代 WebSocket 断连/关停验收。[#16788](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16788.md) 的同源路由计划已包含后续 terminal/shared-publication 分支，原 v1/v2 测试枚举不等于当前完整运行验收。完整周本人 PR 状态不变，不把后续主干扩展计入原 PR 规模。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、OSS、浏览器或平台验收；下方带日期内容保留历史，重叠口径以本节为准。

## 锁与收敛边界，2026-11-14

main `7fab512f79d9`：[#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md) 已合入 pack fallback 与可关闭的维护客户端；storeless 仍拒绝，settings 入口仍有 publication 门禁。[#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md) OSS/池/调度器修正及 [#17064](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17064.md) 单 exec 分发均已落地，library 与 loader.main 维护入口保留。真实 pack-only、故障回收和旧 classifier 外部调用迁移仍需证据。

[#17069](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17069.md) 保普通、pinned、absent 及 collector 的不同锁/快照语义；[#17072](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17072.md) 去热路径 probe/重复锁但不去准入，[#17074](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17074.md) 去同步 rename tenant guard。[#17073](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17073.md) 镜像/guard 盘点不是删锁授权；[#17075](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17075.md) 删 schema alias 不放宽 catalog 拒绝。[#17139](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17139.md) 去旧 tag repair/patch/backfill，保 Javadoc gate 断言并补实际调度器枚举回归；本次未运行任何产品或发布验收。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/仓外宿主或平台验收。下方日期段保留历史，重叠状态、表数、锁/读取和分发边界以本节为准。

## CSI、pack 与同步标题边界，2026-11-13

main `19c6af15b730`：[#16956](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16956.md)/[#16981](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16981.md) 已统一 CSI 预算并补 terminalHistory 限额；[#16957](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16957.md) 删除旧 snapshot/log reader，[#16984](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16984.md) 明确剩余 direct readers 未通过 pack-only 前不能启正文删除。[#16983](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16983.md) 十分钟 builder 租约和发布三步行数围栏已合入，不能代替回收/读并发验收。[#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md) pack-aware reader 迁移仍为当前 open diff，不能作为 main 能力承诺。

[#17006](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17006.md)/[#17043](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17043.md) 同步 rename 只保证 SQL 显示标题；通知 Harness 失败仍成功，纯 COMPLETED replay 不重发，旧失败键新 revision 要发。[#16953](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) 已合入 JDBC/H2 fixture 替代 InMemory，fixture CSI bypass 不是生产后门。[#17044](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17044.md) 已删除 SessionRowLockOrderTest/Javadoc/schema 元清单；ModuleArchitectureTest、ClassSizeRatchetTest 与实际行为/MySQL 验证保留，九个专属 profile 跳 unit 不等于 unit 通过。

[#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md) OSS 读免 probe/独立开关/数据源默认值与 [#17064](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17064.md) 单 exec 分发都仍为当前 open diff，不能作为 main 能力承诺；后者保 library JAR 与 loader.main 维护入口，不删除维护命令。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方旧日期内容保留历史；重叠的状态、预算、路径与实现边界以本节为准。

## 主干存储与生命周期边界，2026-11-12

main `3c0140f98c26`：[#16840](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16840.md) publication 只剩异步 operation，丢答查原键，不能重放未知副作用；[#16826](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16826.md) 已合入结构化 code 优先、存储 Skills 409 词汇归一/保 cause 和 stdout 虚拟线程，不登记取消键回收。[#16868](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16868.md) 资源/pack 默认关闭，已有外置数据需要原 store，SQL metadata/watermark 仍权威；72 小时删除宽限不代表真实 GC/恢复已验收。

[#16910](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16910.md) CSI live/saved/historical 只核原 Session/Binding、terminal/执行/资源及 Worker receipt，历史读取只读 REPEATABLE READ；[#16923](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16923.md)/[#16934](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16934.md) 正文限 128 KiB 并保 canonical/digest，[#16928](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16928.md) 删死 catalog/READY helper 不放宽实际准入。[#16922](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16922.md) 释放/drain/续租同包拆分仍保原 claim、generation 与 stopped receipt。

[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 冷归档仍当前 open diff，不能作为 main 能力承诺；[#16936](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16936.md) fence 引擎已合入；[#16953](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) JDBC/H2 测试迁移仍当前 open diff，不能作为 main 能力承诺；H2 fixture 和静态断言都不能替代 MySQL/真实进程/CSI 验收。

本次只核代码、diff、文件和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台故障验收。下方旧日期内容保留历史；与本节重叠的状态、schema、已删除路径和实现边界以本节为准。

## 旁路 claim、启动与冷归档边界，2026-11-11

main `74b8cde46612` 的 [#16758](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16758.md) 私有 BTW/Recap 冻结原历史/模型后绑定 instance/boot/generation/token claim；准备完整输入后 running CAS，无工具且不恢复主 Runtime。原键确认、单调结果与 read lease 支持刷新/丢答，超时、取消、权限丢失和 Session 关闭均需拒绝迟到结果，未知不重派发。服务与自动 Recap 默认关闭，不把 UI 返回触发当后台任务。[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 短浏览器 token 的独立签名密钥/授权规则保持，不是安全部署证明。

[#16788](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16788.md) 已合入实际 publisher 与 route gate 同源，不改变 attestation；[#16827](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16827.md) 已合入原 owner binding/occurrence/Git diff 的请求内复用，不建跨请求缓存；[#16828](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16828.md) 启动退避从 200 ms 到最多 2000 ms，保 deadline/资源身份/中断但可能延迟观察 Ready，proof 深复制边界不取消。

[#16826](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16826.md) 当前 open diff 共享错误体 code 提取、优先结构化 code、保 Skills/CSI 原 cause、缩窄 child relay 捕获并给 stdout 显式虚拟线程；最新 head 已撤终态取消键回收，不登记取消泄漏修复。[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 当前 open diff 才有对象资源/冷归档：原 locator 对账，不盲重 PUT，GC 核引用、read lease、retirement/recovery，默认删除宽限 24 小时；读/写/恢复先受保护补热、链验证后 HOT，不能把冷归档当数据库备份。provider 未配且新写/GC/归档/驱逐默认关闭，已有对象仍需原 provider。

两项 open 都不能作为 main 能力承诺。主干 reader 5/V1 42 表，冷归档候选 reader 6；下方带日期表数/reader 保留历史，与本节重叠的状态以本节为准。本次仅核代码与测试定义，未运行产品、MySQL、Hosted、CSI/SSH/Kubernetes、真实模型/插件或故障资格；部署和性能结论须另取证。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 模型/context 与 [#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) activity 已合入，main reader floor 4/CSI /3；[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 已改目标最新 main，但 Tool v4/floor 5 仍 open。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭，[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍只合入旧功能分支。

[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) archive/MCP 纯 prepare/preview、幂等发布和显式 apply 已合入；[#16638](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 原 Runtime Skill 扫描/快照/导入也已独立合入 main，source_changed 拒绝，不自动 apply。[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 个人 OAuth 已改目标 main、head 未变，仍 open；其旧基底重叠 diff 不能当净新增，候选 OAuth schema 尚未整合主干 Mem0 表。

[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 最终已合入 Mem0，合入提交标题虽保留 Holo，实际适配器为 Mem0；显式 memory_store_id、owner_only、原 receipt/unknown 与默认关闭保持，不隐式给 child/automation 继承。主干 V1 当前 40 表，不提供旧 catalog 升级链。

[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 已合入：独立 Managed Web 浏览器 token 取消 32 字节下限，仍先选参数/环境后 trim 并拒绝空白，签名密钥至少 32 个 UTF-8 字节，且不能与浏览器 token 共用。bearerAuth、原 Host/Origin 和签名代理不变，短 token 不代表安全部署。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 查询不恢复执行，分支恢复不混主干，2026-11-09

main `9da77be628da`：[#16640](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 主干 resources/直接 agent-trace 只读授权，不 attach/warm/恢复 Runtime。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 关闭后，[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md)/[#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) 的模型 gap/单调快照与 fenced-writer 活动重建仍为当前 open diff；[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仅旧功能分支 merged，[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) v4 结果/测量冻结不降级重跑，超大 outcome 只保原 receipt 与 coverage。[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 Mem0 方案仍对未知写保 unknown；[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 仅纯准备/发布，[#16638](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 原 Skill owner/摘要变动拒绝，[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) OAuth 不明交换 fail closed，两者皆依赖分支、非 main。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## 原身份问答与候选协议恢复，2026-11-08

main `a32684604a12`：[#16478](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16478.md) 的 root-first admit 与 drain 同序，[#16480](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16480.md) operation 租约缩 guard 不取消 owner/generation；[#16501](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16501.md) 搬绑定恢复但保原 seed/claim/renewal/deadline/停止证据。[#16484](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16484.md) 等待问题可交还原 mount，回答/冷恢复重新 acquire 精确 LOCAL 身份；held/pending debt 不伪造 released，terminal 与真实 drain 分开。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md)/[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md)/[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md)/[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 均为当前 open diff：诊断恢复不清零覆盖缺口，记忆未知写不重试，测量 v4 不降级重跑，OAuth 不明交换需重新授权；[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 的 merged 只指诊断功能分支。不能据分支测试定义宣称跨进程/MySQL/真实 provider 验收。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## 问答恢复与运行边界，2026-11-07

main `45cde869985a`：[#16410](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16410.md)/[#16415](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16415.md) 分别收窄普通 snapshot writer 与已有 root 的 execution control 锁，缺 root/CSI、原 drain/placement 与物理停止证据不取消。[#16433](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16433.md) 问题先存 input/definition/continuation 和 Action；同原 canonical answer 可重放，冲突拒绝，冷 Harness/Java context 通过原 attachment/Action 继续，决定已存但 result 未落时复用原答案，过期取消不造答案；问答不新建 Runtime tool execution。[#16448](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16448.md) 宿主总开关默认 true，升级需复核 armed schedule，必要时显式 false。[#16445](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16445.md) 已合入的最终 diff 校验 Todo 状态祖先链、拒旧 read schema，已在 main；真实进程/数据库/模型恢复仍待独立验收。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实模型或平台测试；下方带日期内容保留历史口径。

## 原身份恢复、容量与锁边界，2026-11-06

main `11f6163f0fd7`：[#16318](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16318.md) 已合入 RuntimeProvisionFailureHandler 的阶段化精确容量拒绝/原 seed 重试，attestation 同码和 replacement owner 不走捷径；[#16330](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16330.md) 最终为 operation 16/reader 64/stop 4、HTTP 32 worker+64 队列，不保留旧 32-startup 虚拟线程方案。[#16327](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16327.md)/[#16329](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16329.md) 收窄队列/创建/命令锁但保原准入；[#16335](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16335.md)/[#16354](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16354.md)/[#16370](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16370.md) 普通 publication 按 root/head 和原 binding 细分 CAS/placement/storage，CSI/authority/cleanup 不泛化去锁，tenant 聚合 quota 可短暂超量。[#16369](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16369.md) 原 Runtime Session pending rewind 和 mount handback 同事务仲裁，未知保原成员但不阻邻居，不以 drain/取消回执替代停止证明。[#16386](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16386.md) 已合入：SSH 点结算与主 worktree preparation 共存仍需原 operation/physical/generation 身份，未知 Git 不释放 holder。

本次仅核文档与源码证据，未运行 Java、MySQL、Hosted、SSH/CSI、浏览器、压力或 CI 测试；下方带日期内容为历史快照。

## 锁范围与恢复证据增量，2026-11-05

main `624d10532ab8`：[#16217](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16217.md)/[#16221](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16221.md) 的独立 resident/Harness 检查不拿租户锁；[#16223](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16223.md)/[#16225](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16225.md) 的指定受理/命令按 Session 排序，rename 初次准入仍持 tenant guard。[#16256](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16256.md)/[#16268](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16268.md) 的普通 journal/inline 发布与生命周期 claim/续租按原行序列化，普通 storage 共享当前读、authority mirror 持锁，不能用旧快照 claim 取得清理资格。[#16275](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16275.md) 仍在 cleanup commit 先有界 placement，再 Session 并核原 binding 全身份；confirmed 仅结算，不重造已收走 Runtime。

[#16240](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16240.md) 只刷新 Hosted 并发测试的 2→1→0 成员快照；[#16288](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16288.md) 改内嵌逐物理连接 strict SQL 初始化和 SESSION-only catalog 校验，不要求或修改 GLOBAL。[#16298](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16298.md) 用一次 2 秒清理预算先杀叶子、保全部曾观察 handle/恢复中断，任何未证停止仍 STOP_UNVERIFIED，不能释放维护占用；CSI generator 关闭顺序修复不等于 native CSI 验收。

此段 #16318 的旧 open 候选已由上方 2026-11-06 最终实现取代；线程池归 #16330，旧数值不再作为当前能力。

## Store 与验证门禁演进，2026-11-04

main `da42e5714ad0` 已合入 [#16090](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16090.md)/[#16142](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16142.md) 的 Store 分片/委托精简，原 facade 事务、journal/resource/head 原子写、afterCommit、owner/native 读 lease 和重验保留。[#16139](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16139.md) 已以 Session-before-Turn helper、同源实际事务 root/head 复用与执行轨迹/精确清单替代静态控制流审计；轨迹仍只证明已执行分支，不给 standalone/别库事务省锁权。

已合入 [#16101](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16101.md) 将 Hosted cancellation probe 同时接 dispatcher/cancellation 并恢复原 transport，status gate 拦原 execute 结果交付；取消请求计数不是完成/物理退出。[#16099](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16099.md) 只修 Javadoc import/转义；[#16114](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16114.md) 将固定补丁带到原 0.26.5 产品 SHA；[#16134](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16134.md) 再将共享 Failsafe 配置归 pluginManagement、保原 specialist profiles/选择器/打包，发行步骤校验两份补丁摘要、干净 tracked checkout、共同 check/apply 并记录 blob，原 tag 不改。默认 verify、专用 MySQL/Hosted/fault 和发行是不同证据，本次均未运行或发布。

已合入 [#16141](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16141.md) 的十三生产模块/可选 provider，仍要求选中缺包拒绝、原权限、离线维护不启动 worker，装包不是恢复资格。[#16143](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16143.md) 的自增 id/is_ 列/无 FK V1 已落地，global/session SQL 严格模式需同时开启；无旧 catalog 升级或混 writer 保证。

[#16153](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16153.md) 已冻结加密模型配置，冷恢复/Hook/压缩只按原摘要、当前 writer 或原 lifecycle 私有授权取连接，缺密钥/坏摘要/能力不符拒绝，不使用宿主同名路由；子身份重新加密。密钥和 allowlist 是运维前提，原 receipt 回读不是新执行资格。

[#16205](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16205.md) 已用物理 owner 成员计数与 mount revision CAS 准入共享执行，rewind 仅单成员排他；正常/已停止/LOST 清理按实际原成员行数扣减，retention 不删未释放成员，维护/挂载仍核占用。已合入 [#16212](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16212.md) 将上传计入共享成员、未知结果保留占用并只查询原目标，终态 receipt 一次释放；main 上传不再独占 holder。计数不是授权或同路径写隔离，本次未跑源码、MySQL、Hosted、挂载或平台门禁，下方为历史快照。

## Broker 工作流拆分与原证据恢复，2026-11-02

main `dd020ddfcc25` 已包含 [#16029](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-16029.md)。本地 registry 只路由原 generation/完整 lease，持久 READY 不能绕过 adoption；失效先撤本地路由，持久 claim/CAS 失败也不恢复，释放只用原 operation generation。State/Reconciler/Recovery/Cancellation 分工仍由原 Repository 决定身份与租约；UNKNOWN 不按不存在/异常变 not_started，后台 hold 只因原 owner exited 证据结算，普通 release 不发 stop，drain 才做 status→stop→status。保有界扫描、并发 lookup/cooldown 顺序和 facade 关闭资源所有权，同 JVM 拆分不是新恢复协议或 MySQL/物理释放资格。

后续 [#16084](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-16084.md) 已以 merge `87c1918a6a26` 合入独立 dispatcher，当前 main 的派发与取消共享该组件；facade 保外部入口、装配和共享资源关闭所有权，原 dispatch claim/authorization、续租、v3 原 publication/window 和 SSH ACK 不放宽。invocation membership 必须先移除再写终态或尝试 UNKNOWN；Repository 故障不能保证立即落库，仍保原 claim/fence 恢复边界。组件只取消本地 reservation，不关借用线程池/transport，也不提供物理 stop 证明。本次未运行 Java、CI、MySQL、Hosted、SSH/CSI 或真实平台门禁。

## 最新恢复与资格分层，2026-11-02

main `dd020ddfcc25` 已合入 [#15870](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15870.md) 公共快照删除：保留 [#15865](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15865.md) 的 Item/stream 覆盖去重，默认 live 页以真实投影 coveredSequence 接 SSE，成员范围不是冻结正文；旧 cursor 需丢弃，projection changed 重载、pending 等待、超大 Item 可无法分页。保 NATIVE_SNAPSHOT/journal/原资源引用、活跃 Turn 和读 lease；floor 自动推进仍 opt-in，不物理删原事件，不授权未知重放或物理释放。

[#15871](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15871.md) 已合入六生产 Maven 模块与 verification，server/target 放 exec/维护产物，测试报告在 verification/target；测试资源与原 module/CLI 路径显式传入，不代表普通依赖或真实环境验收。已合入 [#15927](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15927.md)（merge `4cd3372bb669`）补响应开始后取消、同仓库/版本普通与启用宿主 CI；最终还将 SDK 空闲流异常映射为 HarnessStreamIdleFailure，保 transport 继承、idleTimeout 和原异常链，延迟 stream/observe 的 next 同样映射。只精确允许消息页轮询的 503/message_projection_pending 等待；Broker 未知错误增内部日志但不改公开 500。原 caller-cancel 算法不变，本次未运行新检查。

已合入 [#15952](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15952.md) 共享 Public/WebShell 的 replay/live 循环，保原 ID/type、双端时间单位、无 ID resync、订阅先行、overflow 补读、心跳及权限复查；没有把 resync/keepalive 变成执行收据，也不改未知执行或 SQL 恢复。最终不含上游已完成的 Session 创建入口改造；本次不复用旧创建/MySQL 测试数字证明新事件流资格。

open [#15879](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15879.md) head `2382bcce7d6b` 的 E2B [执行候选](managed-agent-external-runtime-e2b.md) 持久保存原创建/启动意图，未知不再建或恢复暂停 VM；关闭需 worker 原 bytes/零未结算证明先落 adapter journal，再确认原 sandbox ID 停止，保留 Volume。仅 TTL/GONE 或丢回复不授权释放；Linux 模板/真实 Volume/HTTPS publication/MySQL/Hosted/Cloud 资格均未由本次证明。

[#15696](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15696.md) 已关闭未合入，关闭前 head `194469a54723` 的固定 canonical prefix、异步历史、可重建 view、原 read grant/未知 settleAppend、冻结 branch point/逐记录 ACP 和外部 parent 只保留历史观察。它是旧目录/公共 snapshot 的 41 表方案，未叠加当前 main 的模块和公共快照删除；1 MiB 临时 direct-buffer 缓存不是进程 RSS 上界，关闭也不证明完整历史/规模资格完成。

[#15745](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15745.md) 已合入的 worktree 仍需原 completion/identity 才 READY，root 仓库拒新建；原队列管理/取消可用，已提交 Turn 不因 checkout 受阻改失败，未知 Git 停止保留 hold。close/archive/delete 留目录、非 force cleanup/不删分支，无 macOS JVM 被杀的自动资格。[#15813](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15813.md) 协商 HTTP 原 lease/head expiry 单调更新、未知同序号结算；[#15839](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15839.md) 原事务读不获取 writer，均不代替执行收据。

[#15729](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15729.md) 正常平台回收仍需原 finalizer/baseline、同 boot 新鲜 NodeLease/terminated/卸载/detach receipt 后释放，同租户保留数据，提前 404/DELETE 不足。此前 [#15670](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15670.md) Hosted ID/扫描/前台参数隔离、[#15676](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15676.md) 单 fork 不复用、[#15713](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15713.md) canonical artifact ID 与 [#15715](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15715.md) 首连接 fixture 均保留，不是生产池/发行资格。

[#15782](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15782.md) 分发不要求 Central 发布/GPG，仍需完整 verify、原 tag/JAR/checksum、OSS/GitHub 同 bytes 和真实首装；[#15827](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15827.md) 只去 MariaDB full CI，MySQL 8.4 全量门禁仍保留。本次只核源码/文档，未运行源码、规模、CI、发布或 Kubernetes/CSI/MySQL/Cloud/模型验收；下方旧章节按日期阅读。

## 原生快照与原身份对账，2026-10-27

main `ca9d5f7ffab9` 的 [#15566](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15566.md) 仅从原 journal 已验证终态物化身份索引，缺失可重建、冲突拒绝，既不重新入队也不淘汰历史。[#15569](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15569.md)/[#15599](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15599.md) 发布/选择原 writer/head 范围内的 native committed prefix，HTTP 校验 scope、页链、资源闭包与 tail，最终重验原 head；已选损坏快照不静默回退。NATIVE_SNAPSHOT pins 仍参与保留/退休，不因 snapshot 存在允许删除 journal、换 owner 或重放未知工具。

[#15626](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15626.md) 的本地路径只在认证 sealed resume 后一次转换，先持久原 bytes/资源闭包再围栏替换。format2/reader2 和原 proof 不降级；物理冻结 offset 显式换算，未知 rename 保留 active/seal 屏障并拒后续写/释放。它不是 HTTP snapshot 格式、后台周期轮换或资源 GC，仍恢复完整逻辑前缀。

[#15586](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15586.md) 上传先保存原 actor/目标/摘要和 physical holder；新操作只派发一次 bytes，失答、重复和扫描对账仅查原 upload ID。未知进程/存储继续占用，原 receipt 或同原目标检查形成终态才释放自己，不能换 ID/目标重写。[#15608](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15608.md) 另仅只读 attestation 的 EOF 在原剩余 deadline 内重试一次，同原 bytes/lease/incarnation；install 等 mutation 不重试。

[#15585](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15585.md) 只是 lifecycle v2 工具声明/38 表 fixture 对齐，不清除过去的 S1 失败，也不证明 CSI/共享池真实资格。本次只核源码与文档，未运行源码、MySQL、浏览器、SSH/CSI、模型或部署门禁。

## 当前队列、resident 修复与资格分层，2026-10-26

main `49569f16a5a3` 已合入 [#15449](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 队列：claim 与已提交消费分开，失败/取消/context 漂移暂停；blocked 显式丢弃保留原 claim 身份、原 revision 和迟到回执入口，不自动重发。已提交原命令在 close 后可回读，新命令仍需 ACTIVE。唯一 V1 的队列切片为 35 表，后续扩展包合入使当前共 38 表，旧开发目录重建。

[#15457](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15457.md) 已由范围文档演进为两项源码修复：仅双方精确 resident 时豁免相同 cwd，仍拒相同 Workspace/存储或不完整 managed context；原 Harness scope 查询不创建物理资源，只在旧路由 404 等待原 warm，其他失败不降级。resident 声明/执行限三文件工具及本地 Plan 退出，原 PREPARED 的不支持调用派发前原子 not_started，已 dispatch/UNKNOWN 不覆盖。旧 S1 失败必须在修复源码重新验，S2/S3 平台回收、异常隔离和 owner 释放仍未交付，RETURNED/Pod 缺失不构成释放证明。

[#15519](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15519.md) 资格工具已合入：不可变源码镜像构建/显式发布、精确两现有业务节点的离线渲染、原 kube-system/控制器/Pod/EndpointSlice 身份只读预检，以及两 tenant/四 actor/八 Session 的公共效果 runner。预检 executionAcceptance=NOT_RUN；公共通过也不证明两真实 Pod/boot 的 placement、writer fence、idle release、故障或容量/HPA。失败保留原 key/ID/资源，成功只关闭 Session，不删除 Workspace/持久卷。

[#15490](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15490.md) 已合入、发布/执行默认关闭：38 表与 config_install/双端 ACK，unknown 保持准入屏障；继续原 Runtime/operation，补偿先要求原 stopped receipt 再用新 revision 恢复，不重放未知命令。Linux cgroup 与 macOS developer process-group、共享耐久 archive 和全套 writer 切换需分别验证。[#15492](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15492.md) 实验单 Pod/固定原 Node 部署与网关仍 open；最新 head `2936f4db0f3e` 仅显式禁用 broker Runtime 且两私有路径都为空时跳过路径检查，否则沿原严格目录校验。补数值 tenant/actor 与 Secret 配置断言、长历史 cursor 烟测和导航去重，但本次未执行。保留 PVC/原 Secret 不证明替换 host 可恢复，也不是共享池 HA。本次没有运行源码、Helm/Docker/kubectl、模型或真实平台门禁。

## 池与策略恢复历史快照，2026-10-25

历史 open head `d1b4639e4cb0` 的 #15457 记录 S1 pin 2c0c9fa8dc4a 的同 tenant 放置阻塞：原 binding DRAINING 后，不同注册盘的新 Workspace 因共同 /workspace canonical path 被旧 OR 围栏拒绝。该记录不因最新源码修复追溯变绿；已有独立 binding 可用或另一个 tenant 的通过不能冲销，修复版本需新一轮 S1 证据。本次未复跑原生现场。

main `395c7a820a47` 已合入 [#15255](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15255.md)，失租双证明或原 seal/release receipt 才接管，discovery/HTTP 错误不能释放；真实 Kubernetes/多进程 shutdown 尚需独立验收。[#15448](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15448.md) 原 Turn 固定规则、Action 保存人工下限，live mode 不绕过 ask；能力缺失/规则倒退拒绝，Auto unavailable 转人工，不重放未知工具。

[#15449](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 在该快照为 open，现已 merged：queued/claimed/原提交消费分开，恢复 prepared model request 时不改原请求，失败/取消/未知消费/context 改变暂停或 blocked；不靠重发/新 Turn 消除未知。35 表是扩展包合入前的队列基线，最终丢弃/迟到回执语义以上文为准。

[#15457](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15457.md) 此时仅为范围文档，现已连同上文修复 merged：完整 CSI 审计不再是首版前置，保留同原 Pod/PVC handoff 与有界 DELETE/DRAINING；RETURNED 包括非 2xx，只证明收到完整响应，不证明 stop/unmount/物理 owner 释放，资源保留仍计费。S2 平台完成/异常隔离/数据策略与 S3 原子回收尚未实现，旧 ACK pin 不转为新源码资格。

[#15459](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15459.md) 已 merged，把原 registration.processAbsent 放到 ProcessHandle 判定前，zombie 及时 RETIRED/不可重试且不替换；原 loss 不等于 escaped writer stop。真实 Linux zombie 测试与缺身份拒绝分开，macOS 或 skip 不证明生产成功。[#15460](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15460.md) 已 merged，仅增加本地 worker 错版本/伪 context/未安装 activation 的 409、无文件副作用与同源正向对照，不改生产代码。本次均未运行源码、浏览器、模型、Linux/ACK/MySQL 或部署门禁。

## 当前兼容收敛与池候选，2026-10-24

main `eeb853048aa3` 的 [#15263](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15263.md) 强制 journal authority handle、checkpoint nullable wait/lock 字段、原 operation 取消查询和原 head/activation 发布授权，不再用 legacy 扫描/回填或无 drain receipt 的 MCP release 降级。数据库为唯一 V1/32 表，旧开发 catalog 重建而非逐 V2–V17 升级；旧部署先停止 writer/保全原运行与 cleanup 证据，未知不手清 owner，所有 consumer 匹配切换。

[#15330](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15330.md) 默认公开 Shell/1 lifecycle v2；开始操作仅有限延长仍活的原 writer，绑定原 operation/head，过期 owner 不复活。归档不是物理停止，unarchive 不重新打开；旧 Shell/2 不自动转换。

[#15255](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15255.md) 现已 merged，原归属边界保持：发现固定 Service/Pod UID，RPC 粘原 instance/boot/epoch。接管必须 SQL 时间证明原 writer+activation 失效且 head 已知，或原 seal+release receipt；NotReady/HTTP 错误不够。QUIESCING 拒新工作但保留完成/cleanup，未知 opening、活 Hook/MCP/monitor/child、undo/cleanup 债务阻止 DRAINED。原 receipt/head/epoch 原子 seal 后才脱离 attachment，lost reply 只读原 receipt。preStop/Pod grace 不能代替 shutdown recovery、多进程 MySQL 和真实 Kubernetes 门禁；本次均未运行。下面各旧日期段落保留历史语境，不是升级承诺。

## W43 先前快照恢复边界，2026-10-23 (历史对照)

[#15094](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15094.md) 无新事件时按原 cached attachment/boot/eventEpoch 观察 recoveryBlocked，停放原 Turn、不耗重试预算、不再 submit；[#15131](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15131.md) 则独立证明原 journal/inputSettled/continuationReady，ready 必须无 pending 执行、Hook/MCP/file undo 或 cleanup 债务。终态失败先取消原 prompt，再结算/退休 driver；cleanup-only 不跑模型/工具，不支持的冷 Hook/MCP 拒绝。初始无 Turn 也验完整 genesis/head，不只看 SQL 空行。未知工具不重放，handoff 仅文字草稿。

[#15104](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15104.md) 手动压缩在外部 submit 前标 HARNESS_SUBMITTED，丢答只对账原维护记录；candidate 先耐久，恢复不重生成摘要，原 Hook 仍需确定终态。[#15119](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15119.md) MCP 选择先提交、物理连接 drain/configure 后进行；未知管理操作只原键 resume，原 owner/grant/binding/generation 与资源证据不能替换。连接释放不删恢复历史。

[#15170](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15170.md) 分页 checkpoint 读取须 hydrate 并验证完整原页链和 JOURNAL 引用，兼容旧 inline，但旧消费者须升级后才能读新分页写入。[#15171](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15171.md) 子委派取消先持久 source fence 再 abort，禁止新 launch/被取消源的后继通知，保留原 child cleanup，不将 stopRequested 当 terminal。实际模型/provider/审批/Skills 由原 launch snapshot 决定，不重扫配置。

[#15200](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15200.md) MySQL/MariaDB integration CI 显式 forks=2，对应两台独立 disposable server，避免全局 deadlock counter 互扰；默认本地仍 1。Hosted lane 保留自己的隔离，当前 AGENTS 要求匹配 sibling SDK、聚焦 changed behavior 和含 setup 的共享本地 10 分钟预算；CI 全套/真实进程证据不能由文档核验替代。

main `c61044fae46c` 已合入 [#14603](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14603.md)：V11 在原 head 保存 wake 提示/退避，独立 scheduler 默认 2 秒扫描最多 8 个公共 ACTIVE、失租且未压缩的 Session，按 Session→head 锁序领取，数据库时间退避 30 秒。完整 journal 前缀校验六类 wake 的未结算 Turn，部分证明不可清提示；私有 CSI/活 writer 不参与，子会话检查 parent run。被动 load 与 boot/ref fencing 不启动无关前台工作，MQ watermark 不是恢复证明。

[#14679](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14679.md) 只为 monitor/child_agent/workflow 崩溃后结算的通知，先以固定摘要键持久入队后继 continuation，再 settle 旧 Turn；恢复原通知/结果，成功后按原 notification ID 消费 child，不重放原副作用。不扩展 channel/automation/session_message 的后继政策。

[#14695](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14695.md) 在原已安装新 writer/activation 下回读 SETTLED 原批次，补缺失 receipt；严格证明最终 assistant/attempt/history 已闭合时直接消费并结算，不重复模型或工具。此前 #14487/#14523/#14599 已合入但仍归 W42；创建 warm 仍默认关闭、workspace/no SSH、placement-only，不保证返回 READY。下方其 open 描述保留 W42 观察，不代表当前状态。

[#14698](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14698.md) 应用退役已合入：V12/boot6、原库存/观察冻结、事务 CUT、原 worker 独立验 CUT 后关闭文件 fd 并返回 DRAINED。库存漂移、未知、超限或缺证明均阻塞；不是 Pod/PVC 已删除/可复用或完整 K2。本次仅独立核对 diff、changed files、关键调用与主干，未运行源码、浏览器、真实 MySQL/OSS/CSI/SSH/模型或部署验收。

[#14758](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14758.md) 固定常驻路径的可信平台、ACK Disk CSI/RWOP/ext4 及原运行身份，撤出节点证据候选；[#14761](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14761.md) 安装/冷启动仅保留 closed 未合入观察。[#14765](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14765.md) 最终维护入口只接受已授权 OWNER 的空闲 Workspace：原 READY 共享 binding/slot/registration/RESERVED owner、无活 Session/writer/Runtime Session/未结算执行；原子保存计划并 seal 为 DRAINING。删除前复核原 Pod/container/spec/Ready node/protection，先存 UNKNOWN 再按 UID/resourceVersion 发 DELETE；每 resourceVersion 至多一次、最多 8 次，丢答不重发。HTTP 成功/404/对象消失不产生 DRAINED/RELEASED，不清 reservation 或允许替换/复用；与 #14698 的私有应用退役分开。

[#14763](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14763.md) 对 cancel_unconfirmed 只查原 operation/Turn/prompt/完整 scope 的保留 settleTurn：cancelled 完成，completed/error 明确失败，只有停止请求、缺失/损坏/不可读仍不成功，不能重发取消。[#14764](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14764.md) 在原提交中持久 HOSTED_CLEANUP 引用，confirmed 仅移除相同 descriptor/binding/generation；旧 cleanup_head_revision 不覆盖当前 journal 时保守保留原 Runtime，不因 close/租约过期免债。

[#14760](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14760.md) v2 状态快照保留原 epoch/lease/消息/幂等身份和单调序号，替换或 sync 失败停止当前 writer；不是裁剪恢复证据。[#14920](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14920.md) 新检查读单调 live 模式、旧 Hook 按保存字段恢复，查询失败/倒退不执行；明确 Hook ask/Plan 退出不自动放行。[#14875](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14875.md) 的自动清 ma_* 只在 disposable MySQL Hosted IT profile 的类边界运行，不是生产维护命令；单 fork 禁并行，保留 Flyway/结构。主干 V1–V17，旧目录须按 canonical 校验迁移；本次未执行上述源码/数据库/原生/部署门禁。

[#14930](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14930.md) 将创建时 Skills 快照写入原 actor receipt 和资源，load/lifecycle/recovery 沿同一 sessionSkillsRef/digest，缺能力、来源变化或损坏拒绝，不重新发现宿主。[#14970](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14970.md) 的原本地导入切片要求 OPEN/loopback/trusted actor 及 durable/verified recovery（当前 signed 扩展见 #14928），固定原项目 native identity 和 actor key；两阶段重验/已授权根复用，不允许原键换路径或重放恢复撤权。

[#15026](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15026.md) 普通 LOCAL/SSH_LOCAL 的 UNKNOWN 保留原 Runtime Session membership、不重放，但 READY binding 不因此排斥其它普通 Session。undo 只在无其它成员时置 exclusive，错误/未知保留并阻断后续执行/释放；原 binding stopped/lost 清理需原 operation/lease/fence、无未结算工作，只清原成员。operator recovery 仍要求唯一精确原 LOCAL 成员，歧义拒绝；存储维护必须全部 drain，cleanup debt 不因并发免除。CSI/resident 仍沿原单 Session/reservation。V15 部署必须先用旧 build 停新准入、完成/恢复并释放普通 holder，再停所有 writer/worker、验空 holder 后升级匹配版本，不自动转换未知 owner 或滚动混用。

[#14928](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14928.md) 现已合入统一 daemon/Managed 启动、精确版本/摘要下载、worktree 外私有状态、signed loopback 与 H2 file 服务监督；退出关前门并逆序停服务，不把 Java 退出当作全部 worker 清理。signed loopback 导入已扩展 #14970 原 OPEN-only 条件，远端 listener 仍拒绝。[#15040](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15040.md) 本身 closed 未合入；[#15066](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15066.md) 原成员/进程树故障测试已合入，[#15072](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15072.md) 本地 MCP 两 Turn/close 原生验收仍 open。以上门禁本次均未运行，也未执行发行或真实下载。

> **2026-10-12 实施快照：** #12839/#12869 已合入原终态/holder fence 与可信同宿主 reboot 清理；#12977 的离线 inspect/prepare/complete 固定原 generation/holder，记录操作员 stop evidence 和 producer_lost，不恢复原回合。#13088 的 W1a 核验原 storage marker/身份与资源闭合；#13138 W1b 导出和验证离线 bundle；#13260 W1c 以 storage fence、原 request 和历史证据分阶段迁移，#13655 成功迁移清除旧诊断。#13135/#13194/#13354 以持久 lifecycle authority 排空、关闭、保留和删除 Session。#13673 已合入原 Hook 退休恢复：按保存的 drain receipt、stop evidence 和 exact holder 在同事务确认 stopped release，不替换 Hook 或重放未知效果。所有路径继续要求原资源证据，UNKNOWN 不换 Runtime 重放；本文未执行物理 reboot、迁移或部署故障门禁。

关键实现：`WorkspaceOperatorRecoveryStore.java:prepare`、`WorkspaceStorageGuard.java:inspect`、`workspace-recovery-bundle.ts`、`WorkspaceMigrationStore.java:retire`、`WorkspaceLifecycleStore.java:requireClaim`、`RuntimeBrokerService.java:drainHarnessSession`。逐 PR 与验证入口见 [W40 实现索引](../../weekly-report/2026-09-28_2026-10-04/implementations/README.md) 和 [W41 实现索引](../../weekly-report/2026-10-05_2026-10-11/implementations/README.md)。

#12693 已合入持久 journal 与 failover 基础，原操作按持久记录恢复或准确阻塞；它不授权新进程重放状态未知的副作用。该切片的控制流与回归入口见 [PR #12693](../../weekly-report/2026-09-21_2026-09-27/implementations/pr-12693.md)。

> **G3 停靠 Turn（2026-10-13，#13777 merged，head `4a92b1ef6116`）：** 已合入有界的原模型请求、原生审批 continuation 和 cleanup descriptor；这个合入范围不等于泛化接管。主模型快照固定原 Session/header/activation、请求/config/route/provider 摘要和已完成调用，不保存 secret/瞬态 transport 字段。完整证据且没有后继输出/intent 时沿用原 prompt/deadline 重发模型；已有最终 assistant 消息时只补终态，部分公开输出按原 journal 身份撤回。审批保存原 Action/批次/参数/定义/Runtime generation，只恢复 read_file/write_file/edit/glob 的限定无 Hooks/MCP 路径；扫描限定在原 assistant 消息之后并匹配 batch/requestedAction，旧 v2 不按 v3 恢复。原 execution/prepare 不换 ID 重放。

原 binding/generation 确定后、Runtime acquire 前即保存 owed debt，覆盖 acquire 响应丢失。`hosted-turn-cleanup.ts:reconcileHostedTurnCleanup` 在 durable terminal 和 file-history 闭合后释放原 binding/generation，再写 confirmed；释放失败保留 owed、输入屏障及可重试清理，不重复终态，返回各 debt 的 owed/confirmed 结果。load/resident attachment/lifecycle 对账原 debt；Java 递归检查新资源引用闭包，并以 reader floor 2/private ceiling 拒绝旧 reader。`hostedRuntimeSessionId(promptId)` 保留路径安全 ID，将带冒号等 wake ID 映射为稳定 `wake-sha256` Runtime ID；历史/prompt 身份不变，审批、输入与 cleanup 沿用该映射。无快照、未知副作用、Hooks/MCP、未完成 prefix continuation、Shell owner、两侧 owner 同时重启及跨宿主接管均不能从此推断支持。模型重发不保证 provider exactly-once。完整路径、回归和 PR 内 Linux fixture 证据的范围限制见 [#13777 最终实现](../../weekly-report/2026-10-05_2026-10-11/implementations/pr-13777.md)，本次未独立执行源码/故障门禁。

最终实现还将 wake Runtime ID 一致用于 prepare key/reference，并对超 maxIdBytes 的 cleanup command/event ID 使用稳定 SHA-256、兼容原 ID 查重，不换原 prompt/binding。resident redrive 持有 mcpRecovering 并反复核验 resident/mcpClosing，避免并发关闭后的旧 attachment；cancel 优先于 deadline 分类。含 image payload reference 的请求不捕获/冷重发，旧快照也拒绝重新推理；已提交最终输出仍可只补终态。保存的可选 allowPersistentRetry 只在 unattended 模式和原 deadline 内沿用。清理屏障只在 debt 对账后解除，legacy handback 仅容忍精确 404 runtime_session_not_found，不把 owed 清理伪装 confirmed；本次未执行新增故障用例。

最终 G3 使用 `{promptId, runtimeSessionId}` 保持原实际 lease，MCP configuration owner 不被普通 prompt handback 提前释放；原 debt 与 drain 一起对账，清理失败 kick 维护泵。此范围仍不扩展成 MCP/Hook/Shell 模型重放。

> **L4 最终实现（2026-10-14，#13931 merged，主干 `96cfa244917c`）：** 精确 Shell/1、MCP/1 用 lifecycle v2，files/1 保留 v1，`QWEN_HOSTED_LIFECYCLE_V2_PROFILES` 默认空，未知版本不走 legacy。close 的 SessionEnd、delete 的 SessionEnd→SessionDelete 先存原 effects 回执，再以原 operation/claim 在 DRAINING 做 prepare_resources/settle_resources；冷加载只建立清理 writer，不触发 SessionStart/模型/新 Monitor。Shell drain 保留最终输出但抑制通知，MCP 先释放各连接再共享 owner；死 worker 必须可信原 stopped proof。Java 核验原 binding/generation/owner、publication 内容与资源闭包，私有输出退役和 tombstone 在最终事务完成，共享 Workspace/其它 Session 不删除。不确定身份/效果仍 blocked；必须先升级全部 consumer 再开精确 profile。完整路径与未运行门禁见 [#13931 最终实现](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-13931.md)。

L4 的原 cleanup writer seal 仍核验 head 的原 token/generation 与有效 cleanup claim，但不只因 writer lease 到期拒绝清理。Broker 在原 lease/resource handle、无 active execution 和原 lifecycle authority 匹配后保存可信 stopped drain receipt，再允许 LOST→DRAINING；receipt CAS 继续复核 claim。MCP 的 workspace_close_identity_unverified 可尝试该原 stopped recovery，不能绕过其它身份/授权/closed-admission 拒绝或把断线当完成。

### 已合入的原清理与结果续接修复

- [#14039](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14039.md)：`QwenHostedHarnessConnector:settleLifecycle` 仅在 v2 非 effects 404 时条件删除仍匹配的 AttachmentRef，继续抛原异常；下一次从 SQL 原 effects/claim cleanup-only load，不删除并发替换附件，也不把 404 当释放证明。
- [#14045](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14045.md)：`WorkspaceProfileLifecycleVerifier` 读取原 scoped input 并核验 payload/hash，仅已结算的 deferred read_file/write_file/edit/glob 且无 protocol/publication/source 才免不适用的 Shell 输出检查；真实 Shell/MCP 输出和原 owner 关闭条件保留。
- [#14059](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14059.md)：`hosted-workspace-tool-turn:restoreRuntime` 只对 files 的 settled/results_ready、完整 outcome/history、无 Hooks/MCP/未决 history/undo 续接。`confirmReplacedHostedTurnOwner` 在同 Workspace generation 下复核 owed 原 binding/generation 与 prompt/runtimeSession，确认原 release 后只消费结果，不再 acquire/运行新工具；构造器仍可能预热，不承诺零 provision。Write/Edit 必须有原 history，下一工具用新 Turn。

上述修复不开放 UNKNOWN 重放、跨 owner 泛化接管或 CSI finalization，也不交付 JDBC retention 所需的独立 Hosted cleanup release-proof。合入与 default-off profile 开启、真实 MySQL/Runtime/Linux 故障验收是不同证据；本次仅审阅代码与回归入口，未运行这些门禁。

### 关闭的 Hosted 测试方案观察

[#14141](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14141.md) closed 未合入，head `63262ebaae03`：probe 沿 canonical alias→physical_key 查询原 ma_storage_owner，不回退 legacy hash/decoy，并在自有装置注册前固定 mtime 以区别真实 birth time。它不修改生产 identity reader 或 stop proof；main 同类测试修正不表示本 PR 合入，也不证明本次 Linux/MySQL 故障门禁通过。各原始回执、generation、holder、companion Session 与物理清理断言仍需实际验收。

### 常驻设计、搜索与 SSH 的增量边界

截至 2026-10-19 main `79362c2ecc21`，[#14214](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14214.md) 是常驻设计，[#14254](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14254.md) 最初保留 session-only；后续 #14435 才增加显式绑定 Session 共享。已合入 [#14339](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14339.md)：精确共享 binding 的 admission/recovery/release 按 Runtime Session/execution 真 Harness owner，而非 binding isolation key；缺原 Session 不能创清理 tombstone，storage/drain fence 仍保留。它不是打开任意 provider 共享的开关。

已合入 [#14340](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14340.md) 的独立 resident CSI/files profile：管理员精确映射一 Workspace/原 Pod/PVC，锁内只许一个未完成 public Session 和活动上下文，Read/Write/Edit 后逻辑 close 撤销上下文并保留原 binding/reservation。释放未知阻止下一 Session；丢 Pod/重启/身份不符不自动重建，物理 release 明确拒绝。无 Shell/MCP/Hook/子环境共享/会话内 cwd 变更；Pod 关闭后仍计费。旧 ACK 证据和 H2/boot-2 同 JVM fixture 不证明当前真实 CSI/进程崩溃资格。通用 idle retirement、硬预算调度、创建预热和 keep-warm 仍未交付，不能把窄常驻路径写成 #13526 累计方案全部完成。

open [#14290](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14290.md) 搜索沿原 execution 的 prepare/status/cancel/结果持久化恢复，取消/期限必须停止真实 rg/枚举 worker，不能只返回超时；未知或持久写入失败继续 blocked，不能重搜补回执。

已合入 [#14318](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14318.md)，最终 head `1a32fe4dbc47`，统一 server 目录和 V7；独立 register、claim 前事务外 cwd/marker probe，确定拒绝不占 holder，claim 后未知保留。bootstrap launch=false intent 在 SQL handle 前，launch=true 后模糊不再 spawn；原子 no-overwrite launch/never-start claim 和 worker 自报同 PID 区分确定 spawn 前 FAILED 与已启动未知。startup-close 未决只 pending，不抢写 stop fence。双向 SSH 重连只接原 generation/lease，严格 host key/OS 锁限定同控制面主机接管；死亡/reboot/身份冲突继续 blocked。

SSH close 必须结清原结果/ACK、Runtime Session 和原进程组，再以匹配 cleanProof+进程消失生成 drain receipt；not_started/capture:null 先 close_not_started 原 publication，再重试原 direct/deferred ACK。ledger 失败或进程组退出证据失败取消 clean proof 资格，空 holder/kill/超时不算停止证明；不保证 setsid 逃逸的任意 daemon。开关关闭只拒绝新 SSH 准入，原 operation/关闭仍需保留节点配置。仅 /1 文件和前台 Shell，无后台/MCP/Hook/child/池/idle/自动替换。

PR 设计记载 macOS 本地和 loopback SSH 的分层验证，其中 publication 对端/页面有 mock；Linux、跨物理主机和完整 WebShell→Java→MySQL→远端 publication 未资格化。本次未独立执行这些源码/故障/部署门禁；具体入口见单 PR 文档。

### 扩展、后台关闭与取消恢复增量

已合入 [#14357](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14357.md) 的 Linux/MySQL 真实 MCP/Hook 进程门禁：受控模型、原 worker、SIGKILL Harness、Hook 后代/cgroup 与产品 close 分开观测；MCP 一次 fsync 后失联仍 UNKNOWN，拒绝新输入/close，不强写 FAILED。测试强制收尾不替代产品停止证据；本次未运行。

已合入 [#14364](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14364.md)：publication 局部 READ_COMMITTED 修复 discovery 后 head 锁读取旧 journal；只对原 child_run shell/monitor_run 的精确调用免前台 receipt，后台原记录、物理停止及输出闭包仍要核验。

已合入 [#14377](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14377.md)，最终 head `9d29555ed5c9`：原有效 grant 内重排瞬态续租，activation 沿同事务重试，不复活过期 writer。未 admission 取消在 fenced head 锁下复用完整 idle journal 扫描返回的 accepted 集合，避免 RR 旧快照二次读；原 profile 的 monitor 规则保留。恢复失败先做原取消接管，不覆盖并发用户取消，工作区未结算保留重试。UNKNOWN Runtime 仅尝试原 cancel；仅 ECONNREFUSED 且原 aborted/PID/POSIX 组 gone 才保留 cancelled/blocked capture。只对原 cancelled/blocked 结算核验并持久唯一原生 receipt，再解除等待；精确 404、legacy 无 capture 不补造 receipt。物理停止或普通历史不替代回执，不放松 close。本次未跑 Linux/数据库/whole-JVM 验收。

### 2026-10-19 单 run 取消与受限恢复增量

已合入 [#14526](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14526.md)：稳定 cancel_run 写原 Turn cancel.requested，排队 wake 不执行模型就持久结算，正在运行仅 abort 相同 automationInputId。Java 经原 committed-stop attachment 授权，原 run 的 cancelled 终态才使取消 operation 完成；ACK、schedule retirement、其它 Turn 和资源物理停止不是同一事实。清理/UNKNOWN 仍按原 proof，本次未运行 Hosted/MySQL。

W42 历史 open 观察（当前已合入；最终边界见本文 W43 增量）：open [#14523](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14523.md) `5adfab798f62` 依赖 open [#14487](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14487.md) 的文件 Turn。只在原 writer/activation 双 lease 到期、单无 deadline 输入/单文件批次全 settled 且 receipt 完整时，按原事务锁序取得后继 writer 并安装下一 activation；先预检整个原批次再补消息/checkpoint，原 worker/history 不换，修复不派发工具。原 pending batch 已清除、最终模型输出已提交、缺 receipt/取消/UNKNOWN 均不在冷准入范围；stacked 代码量含前置实现，不代表 main 或完整 K2。源码/真实 CSI/OS 进程崩溃本次未执行。

W42 历史 open 观察（当前已合入；最终边界见本文 W43 增量）：open [#14599](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14599.md) `ad3d0f68d833` 是创建 warm 的独立方案：默认关闭，要求 workspace isolation/no SSH，仅无输入创建在原提交后投递既有 executor，复用授权 resolver 做 placement-only warm。不开 Runtime Session/context、不执行工具、不新增公开事件，不保证创建返回时 READY；首 Turn 保留原 warm。不是 Session 隔离预热、idle/硬预算/keep-warm 或已合入能力，真实进程复用门禁未由本次运行。

### 公开常驻与 macOS 的最终边界，2026-10-18

周更 main `79362c2ecc21` 的后续释放增量与原 PR 切片分开：worker releasePrepared 等待上限 20 秒，owner_hold_pending/release_timeout 是可重试拒绝，迟到 attempt 不可关闭后继身份。仅拥有原关闭 drain 权限且支持 stopDrained 的级联可停止原 worker、持久化匹配 drain receipt 后继续；普通 Session release 不升级成物理 stop。无活跃 Session/execution 后，在 binding RELEASED 前按原 generation 每批 100 个执行 releaseRetired，Workspace transport 必须看到 DRAINING/匹配 receipt 才清精确 holder；LOST 交独立恢复，网络丢响应不授权清占用。关键路径为 RuntimeBrokerService、WorkspaceRuntimeTransport、HttpRuntimeTransport 与 managed-runtime-provider-worker；对应 worker、WorkspaceRuntimeTransportTest、ProviderRuntimeTransportTest 已核对但本次未运行。

已合入 [#14435](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14435.md)：bound-session-isolation-class 默认 session，显式 workspace 需 durable local-process 且不可结合 child Workspaces。placement 用原 Session 授权，共享请求不存单一 owner；执行/Hook/cleanup 按原 Runtime Session owner/claim fence。两套 close 都每批最多 100 个只释放原 Harness 的 Runtime Session/holder，binding/worker 留 READY，v2 never-initialized 不漏共享 Session。丢 worker、未知或释放失败阻塞；物理 stop 只属于 storage-fenced retirement。V9 单列索引，原 storage 串行保留；不同于 #14340 CSI，且不交付创建 warm、idle/硬预算或 keep-warm。源报告仅单元/H2/变异，真实 Linux/MySQL 多 Session 进程链路未由本次验证。

已合入 [#14442](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14442.md)：macOS 用 ioreg hardware UUID、sysctl bootsessionuuid 与 stat dev/inode/纳秒 birth 核对原 mount/worker；同 host/boot 可接回原 durable worker。trusted-local-reboot-recovery 必须 false，macOS reboot/host 改变保持 UNKNOWN，不以 Linux trusted reboot 证明代替或碰原 worker；不增加 cgroup、CSI、跨机器替换资格。原生探测、进程和部署门禁本次均未运行。

> **普通工具接线（2026-09-20，HTML v1.7；工具契约源自 v1.4）：** 普通工具另须完成[补充验收 S01～S08](managed-agent-ordinary-tools-integration.md#9-补充验收与实施顺序)。干净 idle 回收后的新 binding 可挂回原持久存储；started/unknown 的故障恢复仍阻塞，不能混用两条路径。

> **HTML 对齐（2026-09-18）：** Java 恢复 SessionBackendBinding、RuntimeBinding、Execution Ledger；Harness 依据正式 Transcript/checkpoint 和原 Ledger 恢复；Runtime 提供物理回执。started 无终态保持 recovery_blocked，禁止换 Runtime 重放。F 验收现有部署故障，G 验收共享 Authority 与跨实例接管；内部 UNKNOWN 须显式映射，不直接替换目标状态。以[HTML 双链路基准](managed-agent-dual-path-architecture.html)与[Markdown 方案](managed-agent-java-hosted-runtime.md)为准。

> **首版运行范围（2026-09-19）：** 首版先通过[运行验收 M01～M10](managed-agent-first-runtime.md#8-首版验收与阶段关系)：原 ID 受理/执行查询、取消与真实释放、单实例重启恢复或准确阻塞。完整跨实例接管留 G，多副本路由/创建竞争只在该部署启用前强制；不将本文全量平台方案均列为首版条件。

历史设计日期：2026-09-10；源码基线 `a836081466`。本文补齐当时 daemon 路线中的 worker/daemon 重启、远端执行、平台和容量设计，配合[存储契约](managed-agent-session-storage.md)、[私有门禁](managed-agent-control-protocol.md)及[coordinator](managed-agent-coordinator.md)。先前产品文档记录过部分 durable Broker 与 UNKNOWN 能力进展，现保留为历史证据；本地文件账本、任意恢复和平台门槛仍须按具体条目核验，不能整体标记完成或未完成。

## 1. 当前事实与选定后端

当前 ManagedToolRuntime 的 invocation/started prompt 保存在内存，最多 1024 个 invocation、1 MiB 进度；worker 在父 IPC 断开后退出，activator 会清理 outputRoot。因而现有 status 或本地 Map 不能证明跨 worker 重启的执行结论。原工具参数、确认、Hook、history bind/checkpoint 都可能产生工作，恢复保护不能只记录 execute。

全量实现新增 `RuntimeReceiptStore`，由原执行环境持有，路径在可信 runtimeBaseDir 下 `managed-runtime/receipts/<bindingId>/`，不放临时 outputRoot；由绑定 owner 独占写入。它只记录物理调用事实，不成为 Session/turn 的第二权威。所有资源具有原 invocation、phase、digest 和 retention pin；所属 authority 的 acceptance ACK 作为物理账本收件证明保存：Session scope 使用 CommitReceipt，无 Session workspace scope 使用 workspace 控制 receipt。

Runtime 生命周期分为 worker（执行与服务）、持久 receipt store（历史）与 process owner（实际命令）三部分。默认本地 daemon 重启可停止旧 worker，结果仍从 receipt store 读取；不要求保活旧 worker 才能保存已完成结果。真正保活的执行环境可以按下面的认证 attach 协议接管；旧进程是否存活必须实际核验。

## 2. 操作账本与恢复分类

工具 phase 使用稳定 `phaseOperationId=(InvocationBinding, phase, effectRevision)`，内容摘要包含原 args/capability/policy/media/Hook revision。此处 effectRevision 是冻结的效果输入版本，不是重领 gate 的 operationRevision。工具顶层 phase 限于 begin_turn/history_bind/checkpoint/prepare/confirm/pre_hook/execute/post_hook/model_bridge/result_publish；模型 bridge 的模型事实由 Harness 提交，Runtime 只记录请求/接受答复。

| 持久记录             | 内容与写入时机                                                                                  | 崩溃后的解释                                                                                         |
| -------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| intent               | phaseOperationId、输入 ref、原 lease/generation、gate revision                                  | 在任何可能的该阶段效果前同步；只有 intent 无 dispatch 且完整账本/owner证明时，才可能证明该阶段未开始 |
| dispatch_started     | 原生开始标记、process owner ref 或本地执行序号                                                  | 在进入可能有副作用的原生函数前同步；记录完成后到实际开始之间崩溃也算 unknown，不猜测为未执行         |
| phase_settled        | native status、原错误/Hook结果、输出/备份refs、实际进程结算证明                                 | 先保全结果/资源再同步；允许幂等重交付，禁止再次运行原阶段                                            |
| accepted             | 按 scope 的 Session CommitReceipt 或 workspace 控制 receipt、已接收资源清单/父 history revision | 单独保存，ACK丢失查原Session；不能据接受一个结果就释放整个有子任务的binding                          |
| released / tombstone | 已结算phase集合、最终资源pin、关闭原因和owner证明                                               | 只有资源闭包安全才release；调用ID/输入摘要留在Session可恢复历史内，不因缓存TTL重用ID                 |

统一接口：`recordIntent`、`markDispatched`、`commitPhysicalResult`、`readOriginal`、`ackAccepted`、`releasePins`、`sealBinding`。ackAccepted 必须按原 scope 核验收件者及其 receipt 类型，不能跨用 Session/工作区回执。readOriginal 返回封闭 union：`not_started_proven`（附完整前缀及原owner已隔离证明）、`running_attached`、`settled`、`unknown`、`corrupt`。404/Map空/日志不存在绝不等于 not_started_proven。

模型外维护和领域发送使用[私有协议](managed-agent-control-protocol.md)的 OperationGrant；物理账本 key 对应 `(SessionKey,effectId,phase,effectRevision)`，不虚构 ManagedToolInvocationReference。grant 重领不换 phaseOperationId；已持久效果只重交付，未知不重跑。Runtime 账本和有外部 I/O 的领域发送器使用同一 intent/dispatch/settled 分类，各自保留真实执行 owner。

无 Session 的工作区维护采用 WorkspaceOperationGrant，物理 key 为 `(WorkspaceKey,generation,effectId,phase,effectRevision)`；所属 workspace 控制 owner 持久化操作元数据并持有恢复入口，不创建假的 Session 日志。与 Session operation 共用相同账本格式的 scope 分型、限额、资源 pin 和撤权规则；读者不能把两种 key 混用。

prepare/build、确认和 Hook 也使用同样 phase 规则。不同阶段不能共用一个“工具执行过”布尔值；改参后有新 revision，旧确认不能批准新参数。原结果仍保留原 toolUseId、缓存更新和 Hook 事实。重复 pre/post Hook 默认只查询；远端系统无幂等能力时 unknown 不自动补跑。

### 领域 phase 的注册与身份

上面的工具顶层枚举不限制无工具的领域调用。domain/version 选择固定 phase schema，Runtime/领域发送器只接受已注册阶段及该阶段的输入类型；不是把 phase 设为任意字符串。领域的 `effectId` 为实际单次效果的稳定 ID（hookExecutionId、delivery segmentId、MCP request operationId、维护计划的步骤 ID），始终能反查父 operationId。`effectRevision` 固定该阶段参数/目标/前置证明；`operationRevision` 是 authority 条件更新/领取 gate 的控制版本，重领不改变 effectId/effectRevision。改参数必须有明确的新效果意图，不能覆盖未知原效果。

| 注册域                                    | v1 实际 phase 与结果                                                                                                                                                                                            |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config_install / workspace_initialization | source_read（只读）、stage_view、install_view、enable_view、retire_view；初始化的 filesystem/registry/context/curator/watch 作为固定 component 分型；每项含原 config/root revision 与完整 receipt               |
| skill_activation                          | args_write、args_clear；正文/permission/Hook/model selector 的逻辑事实经 Session domain，不伪造 Runtime phase                                                                                                   |
| mcp_configuration / mcp_operation         | connect、discover_tools、discover_resources、discover_prompts、resource_read、prompt_get、subscribe、unsubscribe、disconnect；tool_call 仍是工具 invoke 的 execute，原请求 ID 不因 transport 重建变化           |
| hook_execution                            | command、http、prompt_bridge、registered_handler；具体 hookExecutionId/ordinal/inputRevision 固定，模型事实由有资格 Harness 提交                                                                                |
| channel_delivery                          | send_segment、edit_segment、query_receipt、revoke_message；adapter 未支持的 phase 拒绝，不能重发代替 query                                                                                                      |
| child_run / memory_job                    | launch、attach、cancel、drain；memory 的 scaffold、write、index、cursor、metadata 单独记结果，实际工具写入仍引用其原 invocation，不同时重复派发                                                                 |
| 历史/产物/工作区维护                      | prepare_backup、stage_file、apply_file、undo_file、copy_resource、publish_manifest、delete_owned、git_command、publish_artifact；路径/步骤由已提交计划的封闭 action union 决定，按每文件/分段稳定 effectId 记录 |

纯逻辑 schedule/Goal/parent acceptance 提交不创造物理 phase；一旦派发 child/工具/发送器，引用对应原效果 ID。工具定义中的混合阶段是 `execute` 下的已声明 segment（例如 fetch/model_bridge/file_publish），子 segment 使用独立 effectId 与输入摘要并汇总为一个原 tool receipt；新增工具版本必须同时注册其封闭 stage schema，不容许 Harness 自报阶段绕过实际 owner。

## 3. 重启和接管流程

1. daemon 启动先取得 authority writer，读取未结算binding/phase及原process refs，暂停相应 Session 的新 activation；不在扫描完成前启动 cron/Goal/通知。
2. 若原worker仍服务：通过认证的 runtime endpoint、binding incarnation、lease、cwd/root/config摘要和私有capability核对身份，安装门禁高水位，接管原status/cancel/结果。不能仅凭旧端口或PID attach。
3. 若worker已经退出：新reader仅打开原receipt store，核验独占/封存和资源完整性。settled 重交付Session；没有dispatch且有未开始证明的阶段才允许新受控派发；started无终态保持unknown。
4. 本地文件阶段可增加工具专用reconciler，例如核对已准备的原前像/后像、备份和持久事务阶段；只能输出有证据的已成功/未开始/可修复，不能对任意Shell命令用文件存在推定成功。
5. 外部API、MCP、Shell等非事务操作结果不明时提交 recovery_blocked。用户可继续查询、取消原工作、导出诊断、关闭待处理会话，或另开新任务；“重新执行”必须是显式新命令/新调用ID，并显示原未知操作仍可能生效。原成功/未知记录不能被人工确认覆盖为“未执行”。
6. 结算和资源恢复先于模型下一步。旧调用迟到结果始终经原binding校验接收；新worker绝不以同cwd替换原owner的结果归属。

新进程的启动不证明旧进程停止。未知物理工作保持持久风险状态，但已明确退出的worker不永久占用活进程槽；容量与未决事实分别计数。管理员移除workspace不删除原收件端和恢复记录。

## 4. 原进程所有权与平台

`ProcessOwnerRef` 包含 backend、hostId、boot/incarnation、ownerId、PID+startIdentity、作用域、执行phase及原生句柄/组身份摘要；不把PID单独作为可取消的目标。统一接口为 `spawnOwned`、`cancelOwned`、`inspectOwned`、`waitExited`，结果区分 exited/no_effect_proven/running/unknown/unsupported。

| 平台/profile   | 目标后端                                                                                                                       | 允许声明的保证                                                                                                                    |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| macOS 本地     | 保留现有 detached 进程组、PID开始身份和组观测；原生工具使用共同 owned-command                                                  | 证明已观测所属进程组退出；ps失败/PID复用/脱离组未知保持unknown；不是恶意进程安全沙箱                                              |
| Linux 普通本地 | 同一进程组后端；具备委派权限时选 cgroup v2 owner，所有派生进程启动即在该cgroup                                                 | cgroup.kill后核对cgroup.events populated=0及实际输出关闭；无权限保留明确的进程组profile，不声称具有cgroup隔离                     |
| Windows 本地   | 增加受控原生 launcher：CreateProcess挂起→加入禁止breakaway的Job Object→登记owner→恢复线程；取消使用Job，查询实际成员与管道结束 | 设置KILL_ON_JOB_CLOSE，不能只靠Node AbortError或根PID。Job分配/嵌套失败在恢复线程前拒绝；原生helper未安装/未验收时继续unsupported |
| 远端/容器      | 环境worker提供相同receipt/gate/process owner能力并声明backend                                                                  | 只承诺已证明的profile；容器运行不自动证明本地文件持久或外部请求撤销                                                               |

以上Windows方案基于Job的进程归属和关闭语义；通知可能丢失，因此以查询和管道关闭共同核对，不能仅等待一条通知。某些外部创建进程方式并不自动归Job，需专门适配或声明unsupported。[Microsoft Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects)、[AssignProcessToJobObject](https://learn.microsoft.com/en-us/windows/win32/api/jobapi2/nf-jobapi2-assignprocesstojobobject)

Linux cgroup设计采用内核定义的层级存活计数与终止入口；不要求普通用户为了首版Managed必须取得管理员权限。[Linux cgroup v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)

首版存储profile为具备可验证文件身份和文件/目录同步的本地文件系统。macOS/Linux按原writer加强事务验证；Windows选定原生适配 `openIdentity/flushFile/publishNoReplace/replaceOwned/verifySealed`：以卷与文件ID及独占句柄验证身份，staging 与目标必须同卷，写完整文件后 FlushFileBuffers；发布用带 WRITE_THROUGH 的 MoveFileExW（no-replace 不设 REPLACE_EXISTING），受控替换另核验目标旧身份并持有原锁。禁止跨卷 COPY_ALLOWED 模拟原子提交，目录项/重命名耐久性须以实际NTFS配置的故障证据认证，不能凭该flag宣称任意设备断电安全；未达到存储契约则整个强耐久profile返回unsupported，而非降低ACK语义。网络盘、FUSE或无法提供identity/sync的挂载准确拒绝该profile；不靠平台名称猜保证。

Windows 的文件 flush 和移动操作按原生 API 的能力使用，设计中的身份/发布适配仍需实现与故障验证。[FlushFileBuffers](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-flushfilebuffers)、[MoveFileExW](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-movefileexw)

## 5. 远端协议与凭据

**阶段归属：** 远端 Runtime 与跨主机挑战属于 R5/F8，不是默认切换的前置条件。R2～R4 只使用本地 profile；未启用 remote provider 时本节的握手能力不参与装配，缺少它也不影响本地 Managed 的准入与恢复。写在这里是为了让本地 gate 的时窗与身份规则从一开始就兼容跨主机场景，不是把跨主机作为交付范围。

复用现有RemoteManagedRuntimeProvider的可信endpoint和token入口，新增私有capability的协商，不新增面向模型的地址。endpoint由服务端配置绑定，禁用携带凭据的跨origin重定向；TLS验证默认必需，HTTP仅允许显式本机/受控开发配置。工具参数、Hook输出和网页内容不能更换endpoint、租户或凭据。

跨主机的gate不直接比较两边墙钟。Runtime生成一次性install/renew挑战并从挑战创建时启动本地单调倒计时；authority在该挑战上条件提交grant/renewal，经已认证私有连接返回 challengeId/runtimeIncarnation/SessionKey/grantRevision/commitDigest；Runtime核对响应身份及剩余时窗后开启或续期，迟到应答不能把期限重新从收到时间开始计算。下一epoch仍必须取得原Runtime revoke/stage屏障；联系不上则不发新工作，超期本身不证明旧副作用结束。相同挑战重复只返原ACK，binding重启后旧挑战失效。所有资格仍由authority和Runtime各自的单调版本共同约束。

本地profile保持既有60秒租期/20秒续租设计，远端使用同一上限但扣除挑战已经消耗的时间；挑战在10秒control deadline内未完成就失效并重新申请，不能续开被revoke的epoch。网络分区可以停止新派发并继续交付已开始结果，不从另一Runtime重跑。

当前同进程Session client与完整Harness继续适用；若未来Session authority独立部署，后端必须提供同等CAS、单writer、幂等和持久ACK，禁止两个authority分别使用本地文件授予同一Session。Kubernetes/VM的部署模板、调度产品和SaaS多租户平台不属于本次daemon替换交付；其适配需实现上述已定义的能力接口。

## 6. 容量、观测和性能门槛

容量沿现有daemon/Bridge配置，分开登记workspace、Session、activation、host、Runtime、未决phase和临时/持久资源。coordinator在全局共享预算上预留，不为legacy/Managed各开一套上限；provider lazy prepare并在真实退出后归还容量。新实现不自动把现有workspace上限扩大。

`ManagedExecutionMetrics` 采用固定低基数字段：engine、entry kind、phase、outcome、platform/profile；session/prompt/activation/invocation ID 只放结构化trace，避免指标高基数。记录admission/commit/queue/TTFT/model/tool/approval wait/recovery/drain耗时、活对象计数、保留资源bytes、失败原因、late/duplicate receipt和blocked状态。没有测量值输出unknown，不用0表示缺失；不记prompt正文、工具参数、密钥、完整路径或模型思考内容。

以下是待验收的默认切换门槛，不是已测得SLO：同机、同构建设置、同自有模型响应夹具，以legacy基线比较，预热20次，正式至少200轮并重复3组；排除供应商波动后，Managed入口/编排TTFT p95额外开销不超过max(100ms,legacy的20%)，无工具吞吐不低于legacy的90%，相同并发稳定RSS不高于legacy的125%。1/8/32会话分别测，若有效限额低于32按实际限额测并明确范围，不能为过测试升限额。

恢复读10,000事件（正文用refs）的p95目标≤2s；耐久提交小事务p95≤50ms，仅对符合该磁盘profile的测试机设门槛。30分钟稳定运行及100次create/close、reload和故障循环后，owner计数回基线、无自有子进程/端口残留，静默10分钟后RSS相对第一次稳定点增长≤10%；超出进入分析而非加timeout掩盖。实测硬件/OS/fs/Node版本、trace和误差随报告提交。未达门槛时保持默认关闭，按测量定位后修正实现或经明确方案修订改变门槛。

## 7. 运行验收矩阵

| 编号 | 必测动作与判断                                                                                                             |
| ---- | -------------------------------------------------------------------------------------------------------------------------- |
| O01  | 每个物理phase的intent/dispatch/settled/Session ACK窗口中断；已完成不重跑，未知准确blocked，未开始须附证明                  |
| O02  | 分别杀Harness、worker、daemon，保留/删除临时outputRoot；持久已提交资源可恢复，丢失唯一资源不能报成功                       |
| O03  | 新旧epoch并发、墙钟偏差、续租迟到、挑战重放、网络分区；无新越权派发，原回执仍可结算                                        |
| O04  | macOS/Linux进程组、Linux委派cgroup、Windows Job分别验证孙进程/根退出/ID复用/观测失败；不能互借平台通过结果                 |
| O05  | shared host与多个workspace代际混合关闭；只回收自有资源，old generation清理不触碰new generation                             |
| O06  | 1/8/32会话及性能/循环门槛，慢订阅/大媒体/磁盘压力；统计同时核对物理进程、authority及客户端，不用单个active Map证明全局空闲 |
| O07  | 不支持的profile、旧协议worker、错误信任/凭据、重定向、错tenant；在创建/派发前准确拒绝，不降级重跑                          |

## 8. 具体施工接缝

Core ManagedToolRuntime/owned-command/owned-process-group、managed-tool-file-history、Invocation reference与gate适配；CLI managed-tool-session、Runtime provider/worker routes、worker launcher/activator与registry drain；Session authority和coordinator的恢复/cleanup路径；平台原生helper与测试夹具；既有telemetry/tracing接入。先有持久phase与strict reader，再支持重启读取与工具专用reconciler，最后开放该恢复profile；不是仅把内存Map写到磁盘就宣称可恢复所有副作用。
