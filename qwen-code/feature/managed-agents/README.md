# Qwen Code Managed Agents 双链路方案

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

自启Turn沿原input绑定模型；Store明确输入不可读时不进入模型，终态落盘失败仍重试。导入编排启用前须Store/resources/对象存储且默认关闭，private callback认证与公开actor准入分开。共享Worker候选只扩Worker与fixture，非Java自动池化上线。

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

原Server委派与V22均已合入。create_sub_session现已接Harness生产者，后续可跟进另一个Workspace已有Session并约束精确Turn，不关闭目标Session；各主体权限与结果回传读权仍重验。默认开关/能力门禁及未知结果保守处理不变。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#22970](https://github.com/QwenLM/qwen-code/pull/22970)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22970|PR #22970]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23224](https://github.com/QwenLM/qwen-code/pull/23224)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23224|PR #23224]]。
- [#23228](https://github.com/QwenLM/qwen-code/pull/23228)（closed）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23228|PR #23228]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。
- [#23360](https://github.com/QwenLM/qwen-code/pull/23360)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23360|PR #23360]]。
- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23385](https://github.com/QwenLM/qwen-code/pull/23385)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23385|PR #23385]]。
- [#23401](https://github.com/QwenLM/qwen-code/pull/23401)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23401|PR #23401]]。
- [#23420](https://github.com/QwenLM/qwen-code/pull/23420)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23420|PR #23420]]。
- [#23423](https://github.com/QwenLM/qwen-code/pull/23423)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23423|PR #23423]]。
- [#23424](https://github.com/QwenLM/qwen-code/pull/23424)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23424|PR #23424]]。
- [#23433](https://github.com/QwenLM/qwen-code/pull/23433)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23433|PR #23433]]。
- [#23435](https://github.com/QwenLM/qwen-code/pull/23435)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23435|PR #23435]]。
- [#23436](https://github.com/QwenLM/qwen-code/pull/23436)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23436|PR #23436]]。
- [#23474](https://github.com/QwenLM/qwen-code/pull/23474)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23474|PR #23474]]。
- [#23476](https://github.com/QwenLM/qwen-code/pull/23476)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23476|PR #23476]]。
- [#23477](https://github.com/QwenLM/qwen-code/pull/23477)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23477|PR #23477]]。
- [#23479](https://github.com/QwenLM/qwen-code/pull/23479)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23479|PR #23479]]。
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

跨Workspace首片设计已合入，运行期只到session_delegation闭合记录/投影；派发、精确目标Turn relay/stop仍是open Server候选，Harness生产者未交付。host instructions默认关闭，按原Session/Turn冻结值恢复，不改变权限身份。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。
- [#23130](https://github.com/QwenLM/qwen-code/pull/23130)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23130|PR #23130]]。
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
- [#23228](https://github.com/QwenLM/qwen-code/pull/23228)（closed）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23228|PR #23228]]。
- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。
- [#23287](https://github.com/QwenLM/qwen-code/pull/23287)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23287|PR #23287]]。
- [#23311](https://github.com/QwenLM/qwen-code/pull/23311)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23311|PR #23311]]。
- [#23326](https://github.com/QwenLM/qwen-code/pull/23326)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23326|PR #23326]]。
- [#23343](https://github.com/QwenLM/qwen-code/pull/23343)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23343|PR #23343]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

原容器永久终止的正证明才允许新prompt入口恢复固定包到后继Runtime；既有未知工具/运行中接管仍不迁移。发布Agent可显式覆盖定义模型，但指令、工具profile和revision仍固定。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22864](https://github.com/QwenLM/qwen-code/pull/22864)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22864|PR #22864]]。
- [#22950](https://github.com/QwenLM/qwen-code/pull/22950)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22950|PR #22950]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#22959](https://github.com/QwenLM/qwen-code/pull/22959)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22959|PR #22959]]。
- [#22970](https://github.com/QwenLM/qwen-code/pull/22970)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22970|PR #22970]]。
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23118|PR #23118]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

部署平台包强制进入新Session并固定包/设置revision，普通用户不需扩展管理权限；自己的pin仍受原授权。动态目录按租户CAS且每Turn冻结；外部存活Shell接续与永久容器终止是不同证明路径。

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

idle SEALED压缩、Hook/MCP公共Plan、后续未claim Turn继续和私网HTTP Hook开关均已合入；各自原准入/原生结果/owner证据门禁继续，不能把功能合入当作生产启用或故障验收。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22497](https://github.com/QwenLM/qwen-code/pull/22497)（open）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22497|PR #22497]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

重命名已SQL持久化后只observe现holder，不起新claim；无head/active Turn且完整reservation已过的普通demand可锁内撤销。首次未提交FAILED须worktree ready及pristine初态；更晚Turn的lastHarnessInput方案仍open，不把所有失败当已原生结算。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：原questionsAdmitted一律排除Hook/MCP，使这些Session不能走持久question Action向用户确认。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22495](https://github.com/QwenLM/qwen-code/pull/22495)（merged）：被拒绝batch后内存committedSequence可能超过Store确认尾部，旧writer无法再提交取消/结算，重复recheck又可能重发模型。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22495|PR #22495]]。
- [#22542](https://github.com/QwenLM/qwen-code/pull/22542)（closed）：此前候选希望独立递增API契约版本号；当前关闭快照的head/base比较已为空，仅保留历史单行变化。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22542|PR #22542]]。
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

[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)、[#22479](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22479.md)、[#22482](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22482.md)、[#22485](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22485.md)、[#22488](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22488.md)、[#22492](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22492.md)、[#22493](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22493.md)、[#22494](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22494.md)、[#22495](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22495.md)、[#22497](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22497.md)、[#22515](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22515.md)、[#22519](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22519.md)、[#22520](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22520.md)、[#22542](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22542.md)、[#22546](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22546.md)。

savedReplySequence经Harness恢复元数据、Java SDK/adapter至Coordinator，只撤回最后已保存assistant之后的旧epoch尾部，旧端缺字段保旧行为。重叠recheck在await后重验inFlight，避免重复cold rebuild；writesStopped单次替换writer与Hook/MCP模型再请求仍候选。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)、[#22342](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22342.md)、[#22345](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22345.md)、[#22346](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22346.md)、[#22347](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22347.md)、[#22348](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22348.md)、[#22354](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22354.md)、[#22360](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22360.md)、[#22361](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22361.md)、[#22362](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22362.md)、[#22366](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22366.md)、[#22367](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22367.md)、[#22375](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22375.md)、[#22384](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22384.md)、[#22388](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22388.md)、[#22391](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22391.md)、[#22404](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22404.md)、[#22406](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22406.md)、[#22409](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22409.md)、[#22414](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22414.md)、[#22426](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22426.md)、[#22428](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22428.md)、[#22436](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22436.md)、[#22440](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22440.md)、[#22445](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22445.md)、[#22450](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22450.md)、[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)。

恢复重试区分转发前明确拒绝、未答复与真实执行证明；blocked recheck丢弃缓存并takeover原Turn，不能仅观察陈旧attachment。运行中Turn仅在原工具全settled且saved results_ready的根步骤边界handed_over，保原prompt/lease/tail，不迁移正在执行的模型或工具。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## External恢复、Drain交接与历史读优化，2026-12-25

北京时间12-24新增16个本人PR；W52累计72个，69 merged / 2 open / 1 closed，对照main `dbc335a20804`。69个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)、[#21991](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#21999](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21999.md)、[#22001](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22010](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22011](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22017](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22018](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22027](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22063](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22069](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22072](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22091](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22091.md)、[#22095](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22096](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22104](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22106](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)、[#22165](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22165.md)、[#22185](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22185.md)、[#22194](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22194.md)、[#22202](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22202.md)、[#22210](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22210.md)、[#22213](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22213.md)、[#22249](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22249.md)、[#22252](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22252.md)、[#22257](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22257.md)、[#22258](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22258.md)、[#22260](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22260.md)、[#22264](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22264.md)、[#22266](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22266.md)、[#22268](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22268.md)、[#22273](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22273.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)。

External worker同binding重启沿原context/config_install/MCP catalog恢复，审批前后按特定拒绝重装；只有未连接或未知context证明的调用可作not_started，其余未知结果不重放。冷claim锁内重验demand；100项poll上限仍受16MiB及Turn槽位约束。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 数据库时钟、流式降载与常驻事件，2026-12-24

北京时间12-23新增27个本人PR；W52累计56个，53 merged / 2 open / 1 closed，对照main `b9013c266de4`。53个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)、[#21991](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#21999](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21999.md)、[#22001](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22010](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22011](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22017](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22018](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22027](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22063](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22069](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22072](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22091](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22091.md)、[#22095](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22096](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22104](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22106](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)。

冷claim SQL按tenant内轮次，poll成功claim后才轮转；user-message发现混合tenant轮次和最久未尝试，不是全局配额。续租暂时异常只在本地安全窗口内继续尝试，SQL owner/generation仍权威。两个relay按树/父Session并行，30秒claim每10秒续；capacity等待不计失败。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)。

batch只暂存可合批operation，续租与发送串行；纯held前驱落库不替后续append结算。初始input仅无Hook/workflow才hold。公开message parts的常见OSS路径先事务外准备、锁内复验，仍有locked fallback。Session策略扩展以原身份、能力、revision和Turn快照为界。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Journal合批、writer再准入与可选诊断候选，2026-12-22

北京时间12-21新增12个本人PR，归W52；9 merged / 3 open / 0 closed，对照main `932f68e11bf2`。9个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变各PR原始范围和创建周。

[#21693](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21696](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)。

journal只对协商且限定operation的相邻提交合批，保逐笔revision/digest、整批原子性和外部Broker前flush。普通准入省读仍保claim/recovery复查；writer快路仅既有MANAGED_SESSION head且非external/ephemeral、无lifecycle authority。三个开放PR不承诺main能力。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 压缩历史投影、诊断写入与大消息候选，2026-12-21

北京时间12-20新增10个本人PR，8 merged / 2 open；W51累计77 merged / 2 open / 0 closed，对照main `9d26a8cc75d1`。77个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20554](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21335](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21335.md)、[#21475](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)、[#21504](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21504.md)、[#21505](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21505.md)、[#21507](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21507.md)、[#21508](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21508.md)、[#21516](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21516.md)、[#21530](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21530.md)、[#21544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21544.md)、[#21545](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21545.md)、[#21562](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21562.md)、[#21563](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21563.md)。

21505只把明确膨胀状态结算noop，Core增长保护保留。21516跳过guidance重复claim，memory仍受服务端head锁writer/lease准入。21545在安全summary后不再读取旧模型正文，仍扫描事件并对恢复/未知prompt等回退；不删public transcript。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20554](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)、[#21312](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21312.md)、[#21313](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21313.md)、[#21317](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21317.md)、[#21335](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21335.md)、[#21342](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21342.md)、[#21475](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)。

Hosted auth刷新复用相同本地窗口探针答案，精确协议/URL/model/key身份区分，60秒/64项，不缓存瞬态失败。claim只在原同prompt未消费语义下重试；本地registry跳过不绕过Workspace工具守卫。缺失CHECK校验已按21306落地，存在且禁用/不可读仍拒绝；Hook exit2补齐仍open。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## guard锁序、分组Hooks与JDBC最终范围，2026-12-19

北京时间12-18新增7个本人PR，6 merged / 1 open；W51累计61 merged / 1 open / 0 closed，对照main `a13497a89386`。61个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20554](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20874](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#21030](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21030.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21160](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21160.md)、[#21182](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21182.md)、[#21245](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21245.md)、[#21259](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21259.md)、[#21270](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21270.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)。

tenant guard/Session root先锁已存在记录，缺失才创建；池和preflight确保RC，journal分页显式RR。id主键不替代tenant业务唯一性。Hook同组串行、跨组并发且结果按声明序聚合，旧持久化plan保旧语义。main已有10ms异实例tick和JDBC spans，pending交付失败保250ms退避；缺失CHECK启动放行仅候选。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 元数据快读、事件锁域与分支迁移，2026-12-18

北京时间12-17新增8个本人PR，7 merged / 1 open；W51累计52 merged / 3 open / 0 closed，对照main `a644f4695a81`。merged中50个在main，2个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#20953](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)、[#20960](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20960.md)、[#20967](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20967.md)、[#21030](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21030.md)、[#21064](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21064.md)、[#21069](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21069.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21081](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21081.md)。

元数据读取保tenant/actor授权而不探测实时恢复；不能把缺少recovery当作ready。普通ingest改Turn/stream锁，终态保Session→Turn→stream及原lease/cursor校验。工具发布receipt外层RC、相同候选VERIFIED重放已合。V4只在dev分支；main没有此迁移链。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## seal预算、游标推送与锁优化候选，2026-12-17

北京时间12-16新增10个本人PR，7 merged / 3 open；W51累计44 merged / 3 open / 0 closed，对照main `609b4b916fda`。merged中43个在main，1个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20554](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20703](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20842](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20842.md)、[#20844](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20844.md)、[#20854](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20854.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20863](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20863.md)、[#20874](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20889](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20889.md)、[#20927](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20927.md)、[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#20953](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)。

恢复镜像发布现有独立短预算但仍best-effort，不改变原writer/head权威。cursor-only少于64且未到心跳才延后，公开更新、flush/park不延后。dispatch复用已授权Session，policy锁快照与SHARE守卫已合。async扩展命令提前回答仅dev/managed-agent合入，main当前无该回调；三个候选未合。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 恢复镜像、流式收尾与Boot验收边界，2026-12-16

北京时间12-15新增14个本人PR均merged，W51累计37 merged / 0 open / 0 closed；对照main `cab776b00ca8`。本节替代旧日期重叠现状，保留原PR范围；四个原候选已合，历史候选措辞只记录旧快照。

[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20554](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20567](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20567.md)、[#20569](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20569.md)、[#20578](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20578.md)、[#20582](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20582.md)、[#20647](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20647.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20681](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20681.md)、[#20688](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20688.md)、[#20690](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20690.md)、[#20703](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20724](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20724.md)。

fresh poll才预留claim，旧等待者交回空答复让活Harness重新poll。恢复镜像绑定原writer/head，临时Thought不改durable事件schema，普通最终assistant可与output marker同事务。boot故障用例已接门禁，设计另记第一阶段结果，本轮不重跑。Trace、phase、摘要和自动任务精确重试映射四个候选均已合。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20386](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20386.md)、[#20387](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20387.md)、[#20388](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20388.md)、[#20392](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20393](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20393.md)、[#20423](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20423.md)、[#20467](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20467.md)、[#20471](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20471.md)、[#20479](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20479.md)、[#20485](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20485.md)、[#20486](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20486.md)、[#20490](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20490.md)、[#20491](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20491.md)、[#20514](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20514.md)、[#20535](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20535.md)、[#20536](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20536.md)、[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20554](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20567](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20567.md)、[#20569](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20569.md)。

当前V1为60表，新增ma_harness_boot/head.writer_boot_epoch。20392先统一判定，20471接DB时钟60秒boot续租，20479才让pull Harness广告并采用boot-bounded长writer/activation；20514本地清掉被继任placement取代的resident而不释放继任者。epoch/token/placement仍决定写权限。原W50设计段落保留，但其“未实现”现状由本节替代。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## W50独立周更复核，2026-12-14

北京时间12-14周一上午独立复核12-07至12-13完整创建周：99个 @doudouOUC PR，98 merged / 0 open / 1 closed；main `87934284a4e4`。本节替代较早日期的重叠现状，保留原始PR范围和历史正文。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#20231](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)。

最新main仍59表，无ma_harness_boot或boot-lease/1。审批模式现在由WorkspaceToolProfiles的creation/selectable/session三种能力表统一：固定AgentDefinition创建时只公开编译模式，external foreground Shell保持default/auto-edit。WebShell轨迹面板复用共享TrajectoryPanel，但数据走选中Managed provider/Session，不回退Daemon；不代表所有历史计量已记录。干净空闲挂起的SEALED/READY、released会话可在原审批入口变更策略，但须journal/activation及wake或seal证明匹配，且无活动Turn、待决Action、后台/parked持有、未结operation、保留Runtime、排队消息或清理债务；不唤醒Harness，不把head改成ACTIVE，原授权、revision CAS及通知保留。

本次只复核完整PR inventories/diff、固定heads及最新main并执行文档/源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、浏览器、provider或性能验收。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#20202](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20202.md)、[#20206](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20206.md)、[#20208](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20208.md)、[#20223](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)、[#20231](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20268](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20268.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20276](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20276.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20285](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20285.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)、[#20306](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20306.md)。

main为59表，新增ACP ticket；未出现boot表或boot-lease/1广告。ACP扩展复用原服务授权及SQL流围栏；attachment scheduled heartbeat默认0不关闭writer/activation续租或work-poll。所有测试/设计中的测量与本次静态核对分开。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19798](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19933](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#20039](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20039.md)、[#20042](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20042.md)、[#20047](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20047.md)、[#20048](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20048.md)、[#20052](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20052.md)、[#20053](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20053.md)、[#20067](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20067.md)、[#20069](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20069.md)、[#20072](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20072.md)、[#20097](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20097.md)、[#20126](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20126.md)。

当前Action parking仍默认false、依赖wake；独立idle-delay默认60s且只在比普通idle短并符合资格时生效。无监听Harness经work-poll/健康文件报统计；MQ不可达启动降级不改变SQL权威。ManagedMetrics及OTLP export现已接线，Trace/metrics两个默认关闭的开关独立。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 指令固定、热路径降载与临时文本对账，2026-12-12

北京时间12-11新增13个本人PR，均merged；W50累计71个，70 merged / 0 open / 1 closed；main `d55e7fb88be6`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19790](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19888](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)、[#19894](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19894.md)、[#19896](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19896.md)、[#19901](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19901.md)、[#19902](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19902.md)、[#19917](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19917.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19929](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19929.md)、[#19933](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#19953](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19953.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#19963](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19963.md)、[#19975](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19975.md)。

指令在create前由Managed Store解析并发布Session资源；子Session继承父文本，双层都空仍会再解析。临时delta仅在Store能力与ingest路径匹配时开启，最终持久消息补尾/分歧对账；后台物化延后不等于SSE延后。当前V1为58表。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 后台Trace、存储热锁与单次解码边界，2026-12-11

北京时间12-10新增18个本人PR：17 merged / 1 open / 0 closed；W50累计58个，56 merged / 1 open / 1 closed；main `7529f257a007`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19563](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19563.md)、[#19574](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19574.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19678](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19685](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19709](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19729](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)、[#19731](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19731.md)、[#19735](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19735.md)、[#19736](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19736.md)、[#19737](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19737.md)、[#19772](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19772.md)、[#19776](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19776.md)、[#19783](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19783.md)、[#19790](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19791](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19791.md)、[#19792](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19792.md)、[#19795](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19795.md)、[#19798](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19807](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19807.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19821](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19821.md)、[#19835](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19841](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19841.md)、[#19888](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)。

tracing默认关闭，持久trace只供因果关联，不能代替原actor/lease/generation/幂等判定。普通授权复用根行、资源提交事务内复用；空queue与空ingest减少无效工作。公开HTTP未新增caller Session ID字段，single-decode仍open。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## Tracing、冷开恢复与P2-a最终范围，2026-12-10

北京时间12-09新增14个本人PR：13 merged / 0 open / 1 closed；W50累计40个，39 merged / 0 open / 1 closed；main `02e2dd895050`。本节覆盖下方旧日期中重叠的现状；关闭方案不算main能力，创建周和历史正文不移动。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19563](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19563.md)、[#19574](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19574.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19678](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19685](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19709](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19729](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)。

内置Java tracing默认关闭且Phase 1仅traces，SQL保存admission trace，恢复新root加link；不影响鉴权/幂等摘要。fresh Turn复用准入快照，冷开减少分页并保完整验证；未提交结束才撤demand。P2-a最终支持有界vendor子集，不等于Daemon全量。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## ingest降载、ACP互通与Shell捕获，2026-12-09

北京时间12-08新增11个本人PR：10 merged / 1 open；W50累计26个，25 merged / 1 open / 0 closed；main `ad796ee67cdf`。本节明确覆盖下方旧日期中重叠的现状，保留原PR创建周及独立设计。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

ingest的push整批写、同次Turn lease判断及合并writer鉴权快照保留原提交CAS和所有权；外部Shell从未启动通道有独立回收，已启动仍需原证明。ACP P1与retention已落main，P2-a仍open。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## W50首日：请求围栏、ACP与Hook输入，2026-12-08

北京时间12-07新建15个本人PR：13 merged / 2 open / 0 closed；主干对照 `5afe3392f9e7`。两个未合入PR仅登记当前open diff，本节覆盖下方旧日期中重叠的现状，不移动原创建周。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)。

主干仍56表：19313补交付索引与恢复Turn计忙；19314用200ms/3KiB规则合并后续文本而保首段立即提交；19316/19320/19324/19328/19405各自减少引用读取、临时读租约、重复解析/查询或批请求往返，不改变原身份/完整性围栏。ACP和Hook输入扩展的原增量详见实现页。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 验证命令见实现页；历史正文及独立设计保留。


## W49 周更复核，2026-12-07

独立核验北京时间11-30至12-06完整创建周，87个本人PR：86 merged / 0 open / 1 closed；86个merged均在main `085539c608d7`。本节覆盖下方日更中重叠的现状，旧日期快照及原PR范围保留。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md)、[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md)、[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md)、[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md)、[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md)、[#19302](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md)、[#19305](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md)、[#19287](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md)、[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md)、[#18934](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18934.md)。

W49覆盖Pull-only/无监听Harness、跨副本SQL ACP、扩展权限和请求/容量预算。19302与19305均已合入；这不新增权限开关、执行身份或跨副本硬配额。

最新main仍56表；请求交付使用两列delivery及三列turn_delivery索引，恢复中的Turn占并发槽。引用元数据缓存32项，inline读取保持原scope/digest与retirement边界；具体后续差异已补回原实现页。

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

19270把Session回复期限放到delivery后并允许leased fresh ingest续排队；19289先保非prompt请求，再按空Turn槽交付。原tenant/boot/epoch、CAS和unknown outcome边界保留；19302的死holder续期修正仍open，不是主干已有保证。

main仍56表；V1请求表已增加timeout_millis、is_turn_start并扩展delivery索引，无升级链。19274只复用staged声明引用，19287再保留单个released ref/nested而不保bytes，服务端完整性/闭包仍原路径。19305仅为本地提交描述副本减重复校验的open方案。

19233/19250现已合入：遗失202接纳和原Harness终态标记退休分别解决admission及SDK后续探测。19280用原prompt轮次stamp延续child预算；不代表迟到202、取消/接管或负载路径已实测通过。

三个上限独立：maxSessions是驻留/冷开claim门；QWEN_HOSTED_HARNESS_MAX_TURNS是单Harness并发Turn槽；扩展agent maxTurns是模型逻辑轮次预算。并发满槽250ms poll、parent等child让槽与drain缺字段均不扩大审批权限。

并发Turn槽按原Session去重，active parent在前台child等待期暂不占槽；SQL先交付cancel/decision等非prompt，满槽不靠prompt持续唤醒。不是全局硬配额或模型轮次上限；19302仍需候选验证原死holder等待能回到后继选择。

扩展agent maxTurns进入编译contributions与原child descriptor；普通恢复和接管重建模型轮次，旧记录无stamp时保计数回退。不新增plan/auto/bubble执行模式，不修改父审批或默认授权。

19250最终SDK observeTerminal/activePromptId已合入，UUID规范化后按原prompt退休标记；Managed调用仍要求原Harness terminal/source_key证明。没有SDK发行或最低运行版本变化；请求预算改动另归19270。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## Pull轮询、权限合入与ingest后续，2026-12-06

main `df5fbc2cd0a0`；12-05新建本人PR新增8个，W49累计80个：77 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19191](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19191.md) 已合入：ACCEPTING健康读不扫描计数，drain和metrics仍按原证明。

[#19194](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19194.md) 已合入：startedClaims只抑制原claim的立即答复，不撤销或重建placement。

[#19196](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19196.md) 已合入：chart可选maxSessions传入原CLI claim容量门。

[#19202](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19202.md) 已合入：副本内新claim串行，tenant guard超时后跳候选，保原身份锁序。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 当前open diff：普通push可在严格CAS前提下接纳遗失202；main仍原not_ready拒绝。

[#19242](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19242.md) 已合入：Skill grants仅修事务可写性，原writer/policy授权不变。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 当前open diff：原Harness终态证明退休SDK prompt标记，下一prompt有界等清理。

[#19251](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19251.md) 已合入：到期Session请求不再启动，ingest重试退避但不改原围栏。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 已合入：默认关闭的策略门与Skill持久激活授权；19242修可写事务。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 已合入：声明/pin/发布者策略交集的MCP trust，显式规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 已合入：子代理模式受声明/父/策略上限，includeSubagents显式查询。

19191跳过ACCEPTING健康计数；19194以可选startedClaims保住长轮询；19202在单Java的WorkPoll对象内串行新claim，并给两条lifecycle tenant guard各自5秒statement bound。它们不改变原boot/epoch/Session围栏，不是跨副本全局公平性证明。

main仍56表。19169最终增加的包权限元数据已经落地，无V2升级链；19242只修skill-grants鉴权upsert的可写事务。19233的admission CAS及19250的source_key终态证明均仍open，不当作当前main持久路径。

三项权限PR已合入，不等于默认开启或真实路径验收。19242保原writer代际拒绝；19233候选在原writer/Session/Turn CAS下接纳遗失202，不处理CANCELLING/end marker或预算耗尽失败；19250候选仍以Harness原终态为证明。

19196新增可选harness.maxSessions，空值不注入，合法数值整数1–999999999传入原CLI驻留claim门，不做驱逐。19169/19173/19176最终已合入但相关开关默认关闭，发布者/白名单/显式审批优先及child最低权限边界保留。

startedClaims只抑制同epoch原load的立即答复，不是load成功证明；claim串行只在本副本，竞争者仍处理requests/re-offers。19251已合入，跳过已到期有Session请求，不处理Session-free或中断已执行工作；ingest退避保原60秒not_ready终止边界。

19169/19173/19176已合入，旧日期中的open仅是历史。授权响应以includeMcpTrust/includeSubagents显式选择可选字段，Skill先持久激活；客户端有诊断/类型并不代表策略默认授权或发行验收。

19250当前open diff增加observeTerminal/activePromptId并按原prompt退休标记。Managed端只认可带source_key的原Harness terminal，SDK公开入口仍要求调用方给出正确证明；无SDK发行或最低版本变化。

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

19103/19104现已合入；19140/19147明确后续取舍：admission预读共用连接，resource冲突共享读，puller零更新回读最终移除。main仍56表，候选权限方案只在既有包表加元数据列，不新增表；无V2升级链，也无性能/并发验收结论。

19139 work-poll stall同时停止writer和activation续租，并处理晚完成load/unary；19144仅全部重叠阻断均为已请求drain时才重试，保原claim/preparation预算。停续租/可重试不代表旧worker已经释放或新副本已经接管。

19178 MCP description及可选100–300000ms discovery总预算已进入main，描述不改变审批；19169 allowedTools、19173 trust、19176子代理approvalMode仍open。后两项基于issue19157_support，分别记录，不把三个head拼成已合入方案。

19115关闭未合入，413上传分类不记main修复。19168新增caller deadline API，但公共HTTP入口仍调用旧重载、阻塞I/O不保证即时中断；包对象/SQL请求清理和原完整性围栏继续有效。

诊断与OpenAPI已支持19178的MCP描述；三项权限候选的公开诊断/类型仅作候选观察。Skill先持久激活，trust须原pin和发布者策略，child mode受父/声明/策略最低权限；不能视为当前main客户端已支持。

work-poll stall与warm重试分别受原watchdog和claim/preparation预算约束，不启动替代执行身份。子代理approvalMode候选只收窄原launch快照，plan/auto/bubble不新增child执行语义。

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

当前Chart由19031拆分Java/Harness Deployment，后续19054默认内部HTTPS、缺失保留材料升级拒绝、CA checksum rollout；LOCAL Runtime仍只允单server副本。19063 Pull Harness无TCP，健康文件替代4170探针；独立Deployment/证书配置不是实际部署、HPA或mTLS身份验收。

19060依据SQL claim/hash向原holder尽力取消side-query；19062共享cleanup retry节奏与wake前缀继续点，accepted不等于confirmed；19076仅既有holder的unattached event push，并按SQL epoch精确退役缓存/heartbeat，SQL失败不清未知项。19074保原围栏，只在事务外有限重试真正deadlock。

main V1现56表：共享契约、三ACP表、cleanup retry/wake proof均已纳入，无V2升级链。19102已合入重复锁/Java pinning优化；19103/19104仍open，分别涉及OSS外移及publication/GC、FOR SHARE/延迟锁/CAS；候选仍56表，batch2另加三个索引。本次无MySQL/OSS并发或性能数值。

ACP最终head补ADMITTING取消标记、orphan Turn尽力取消、审批ID回读与有界清理。公共Session/Turn/Action、签名/tenant/actor及原事件游标仍复用；不是完整ACP协议或本次浏览器/多副本验收。side-query取消和unattached push不创造新执行身份。

19076 SDK新增原holder无attachment push和本地retire；无TCP仅替换Harness入站形态，原HTTP body/headers/解析仍在。19085仅CI验证收敛JDK21，SDK compiler.release仍11，不据此宣布最低运行版本或发行变更。

19053把MySQL验证分unit/integration、Hosted分三组并精确查报告，旧ref回退完整集合；19085删该workflow重复daemon E2E腿及旧JDK腿。19055只跳过unbound文本Turn准备，绑定Workspace的认领/恢复不变。CI定义合入不等于本次已运行/通过。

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

18924只对unbound创建的真正deadlock victim重试最多3次；18926删除时共用10秒异步Hook排空窗口；18972按原请求/绑定退役清进程缓存，SQL失败保留未知槽；18994只放行零活动dedicated binding。原身份、原执行与终止证明均未放宽。

18934批读最多32项、每项64KiB内联message，保grant/retention/哈希与顺序；body cache默认256MiB。18979候选才添加authority历史淘汰：32MiB估算近期delta、64普通receipt及Store完整性回读，不是进程RSS硬上限。ACP候选18955新增3表到53，当前main没有这些表；V1重建无升级链。

18886仅参考Chart打开pool/work-pull/first-placement/ingest并把db/harnessContract纳入readiness，两个Harness仍同Pod共享信任域。18942已移除sessionCreateWarm，首Turn准备仍在。18878已合入配置解析/元数据扫描修复，但未独立重验CI。P6新claim-deadline路径只是open候选。

main ACP仍进程内文本/permission pilot。18955候选已实现SQL原prompt/Action关联、SSE代际与Last-Event-ID恢复、签名代理和有限重连，不重提prompt；尚无本次跨副本/browser验收。18981候选扩外部Workspace/独立scratch冷接管；main仍external-files限定。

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

18839只在quiescing拒绝时归还未消费claim，旧boot/epoch围栏与已交付未知结果保留；不降低45秒停滞窗口/原writer lease。P5.0/P3.0是opt-in诊断/测量定义，本次无耗时或成功率结果；durable local夹具不替代业务provider。

当前V1仍50表，没有新升级链。消息队列内外事务READ COMMITTED并保原Session锁。通道入库前剥writer/side-query claim/Store/client-files token，交付时按原身份与nonce派生恢复；持久请求仍保存正文和元数据，但不保存上述明文token，原凭据hash校验保持。不能把已交付未知写入当作安全重试。

空池pool需work-pull、ingest、first-placement及原Store/binding-key前置，默认开关仍关闭；120秒claim期限与harnessContract health不自动完成部署readiness配置。需求gauge为数据库全局值，各Java重复报告，跨副本应去重而非相加；5秒缓存、失败NaN，无autoscaler政策。

ACP公共认证POST/GET/DELETE /acp复用MA Session/Turn/Action；WebShell仅显式acpConversationCwd+baseUrl启用文本/permission试点。原REST保留；断流重连load但不自动重提，结构化question/完整ACP方法/stdio直连与多副本无缝接管未交付。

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

[#18725](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18725.md) 仅测试合入：开启pool使surface门真正挂载work routes，不改生产准入。

[#18728](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18728.md) 已合入：持久drain fence下重放原seed取得停机证明，不重新准入为READY。

[#18736](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18736.md) 已合入：可选常驻claim上限，去重resident/opening；不限制push create或驱逐。

[#18737](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18737.md) 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。

[#18751](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18751.md) 已合入：external-files冷副本attest/adopt原Session，无新acquire或常规请求重派发。

P1.2现在有SDK注入→SQL请求→私有poll→原loopback→reply链路；pull-held的原stream入口改为先交Turn lease再events/push，取消保holder并跨Java节流。池外poller须ingest/能力门，poll文档缓存60秒，45秒停滞停止writer续租；共享Bearer仍属同信任域。client-files注册不能恢复token而拒走通道，side query/包准备和无live holder的lifecycle仍有push依赖。不是全局无Java执行、逐实例认证或已完成部署验收。

P3.1可选QWEN_HOSTED_HARNESS_MAX_SESSIONS只限制claim，resident/opening去重，不限制push create。P3.2首次放置开关默认false，须work-pull/ingest及近60秒报告空slot的first-placement/1 poller；无head用load:null，原create经通道，保30秒reservation/fallback与虚拟线程最多2秒SQL短等。P3.0/P3.3的测量/信号优化不据设计或合入声称完成。

V1当前50表，ma_harness_request及ma_session pull-held标记已在main；release和takeover分别在原事务过期当前/旧epoch未完成请求，保交付证据。60秒有界sweep清deadline后10分钟数据；原地基线需重建开发目录，没有升级链。外部文件冷副本只attest/adopt原持久Session，drain首provision也只重放原seed并存DRAINING，不新建身份或宣称新READY。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## W48停靠、恢复与调度周更，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

W48共68个本人PR，64 merged / 2 open / 2 closed；63个merge在main，[#18638](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18638.md)仅dev/managed-agent合入；[#18247](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md)与[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)仍open。周一新建PR不纳入本周统计。

原Action停靠/多实例恢复、默认关闭fresh ingest、[#18626](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md)的opt-in P1.1 CLI poll与公开Skills已按代码核对；测试合入不等于本次独立通过或部署已开启。P1.1仍允许Java直连静态成员，完整holder通道不在本周已交付能力内。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

main和候选V1均为50表，但main没有is_harness_pull_held标记且请求契约/实现不同；同名表和相同数量不是目录兼容证明。main的enqueue锁Session核placement，交付/回复用DB deadline与boot CAS，close保留交付证据，takeover过期旧epoch、retirement/sweep有界清理；没有候选凭据恢复或自动sweep接线。V1仍按重建开发目录处理，无原地升级链。

本次只做完整周分页、PR文件/patch与源码、格式/引用/命令静态复核；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。后续main事实不倒算为本周PR原始diff，也不新增窗口外/其他作者PR条目。

## P1.1 CLI、公开 Skills 与 P1.2 候选，2026-11-30

main `e890893740a8`；本节整理11-29日更，重叠状态和能力取代旧日期口径。 W48累计68个本人PR：64 merged / 2 open / 2 closed；63个merged在main，18638仅dev。18247/18682仍open，不改变createdAt归属。

[#18624](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18624.md) 已合入：4线程offer、独立超时、同boot串行与100候选窗口；原容量/claim门不变。

[#18626](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md) 已合入：opt-in CLI广告/轮询、容量门、reservation去重与self-load，补齐P1.1；非P1.2去直连。

[#18638](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18638.md) 仅dev/managed-agent已合入、未进入main：独立park观察lane，按boot/event/placement锁内fence。

[#18650](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18650.md) 仅测试合入：双Java/健康双Harness、lost claim回复及旧writer fence的P1.1定义；本次未执行。

[#18671](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18671.md) 仅测试合入：双Java故障、批次重放/乱序、取消及stream/ingest事件等价定义；无本次测量结果。

[#18674](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18674.md) 已合入：公开GET skills复用WebShell目录和读授权/no-store，仅metadata，不启动Harness。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md) 当前open：request持久化/凭据恢复、full poll与CLI executor已有代码，但feature广告/Java transport/reply面未齐。

18626已补work-pull/1广告与实际CLI loop：显式work URL/instance、cold-open余量、Bearer/契约、self-load、原reservation去重；Java harness-pull仍默认关闭，配置匹配后P1.1成立。18624隔离慢attempt并保同boot串行；18650仅给出跨Java/健康双Harness测试定义，P1.1仍可直连静态成员。此处取代旧日期“CLI poller尚缺”，不等价P1.2。

18682当前open diff不是空schema：有placement-fenced JDBC request、凭据redact/restore、full poll/显式pullHeld及CLI unary executor/events-push/watchdog；但未广告holder-channel/1，Java/SDK transport、reply HTTP和完整holder路由仍未接齐，不能承诺非成员/全量stream-free P1.2。

公开GET Session skills与旧WebShell POST共用READER_ACTOR/当前读授权和no-store目录，仅names/descriptions；初始/active配置来源沿用既有服务，不触发安装、Runtime/Harness或SDK发行。

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。 W48累计61个本人PR：58 merged / 1 open / 2 closed，58个merge均在main；公开强类型SDK18247仍open。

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

main `95502a5c27b9`；本节更新11-27日更，重叠状态、配置和路径取代下方旧日期口径。 W48累计54个本人PR：51 merged / 1 open / 2 closed；51个merge均在main，仅18247仍open。

[#18463](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18463.md) 已合入：execution poll的类型化网络/超时错误进入原Turn恢复，CANCEL_REQUESTED补重观察；非任意异常放行。

[#18497](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18497.md) 已合入：Broker迁入Spring私有listener，保token/容量门，移除专用socket配置并更新本地两端口和chart origin。

[#18506](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18506.md) 已合入：生成列待办索引与500键OR等值查询；保原结果语义，未独立验证执行计划或性能收益。

[#18509](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18509.md) 已合入：Store接收端与共用recorder，保writer/Turn owner和cursor；Java fresh提交选择/lease handoff仍未接线。

[#18519](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18519.md) 已合入：显式eventDelivery的Harness条件推送/heartbeat与封存marker；Java正常调度选择和owner转交尚缺。

ingest接收端要求原writer/placement和harness:boot Turn owner，条件推送器只在显式eventDelivery请求启动。Java/SDK正常提交选择与owner handoff尚缺，设计的开关也未接线；正常Turn仍用consumeStream，不是已启用的pull scheduling或无驻留Java执行。sealed park marker是一次尝试，失败仍依赖原lease恢复。

Broker已复用Spring私有HTTP面，保Bearer与32线程/64排队、8MiB门；非loopback公共绑定要求隔离internal listener。专用host/port配置不再使用，chart Broker与Store同loopback8081，managed-local读取兼容旧brokerPort但只分配两端口。代理可达性与目标部署未实测。

本次仅文档/源码静态核验，未运行产品测试、构建、typecheck、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及已有调度设计，不改createdAt周归属。

## 多实例恢复与停靠释放，2026-11-27

main `afcc98595ac6`；本节更新11-26日更，重叠状态/实现取代下方旧日期观察。 W48累计49个本人PR：46 merged / 1 open / 2 closed；46个merge均在main，仅18247仍open。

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

main `be11490df47e`；本节更新11-25日更。 W48累计37个：33 merged / 2 open / 2 closed；33个merge均在main，开放者18247/18353。

[#18247](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md) 当前open：命名请求/DTO、分页和SSE payload已扩展，保签名、未知写不重试及调用方resync回补。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 已合入：Runtime状态/Boot/模型配置和固定定义用命名值，保历史wire/digest与动态扩展。

[#18276](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18276.md) 仅测试/fixture合入：原证书、SQL与真实Harness换代矩阵；当前登记修复18353仍open，未独立验收。

[#18278](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18278.md) 已合入：四字段Object命名值替代Map索引，保历史数值/null、wire与摘要，不增值验证。

[#18279](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18279.md) 仅设计/前置测试合入：固定definition识别Shell两lane与原reservation，生产放行另由18303实现。

[#18290](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18290.md) 已合入：16职责模块、原注册顺序/状态作用域与re-export保留；非新协议或pull调度实现。

[#18303](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18303.md) 已合入：固定definition与lane识别version0公共Shell原计划，保team-lead/派发后/公共Shell+MCP等边界。

[#18325](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18325.md) 已合入：197生产Java类型引用整理及指定行数pin，保歧义限定/字面量；未独立验证字节码等价。

[#18353](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 当前open：ResultSet共用UTF8身份读取消除String/byte[]假定，并增加version0两lane验收定义。

当前public Shell version0按原definition/profile/captureBytes识别两lane，仅派发前等待；background只有publication lane。公共Shell+MCP仍被idle谓词阻止，MCP profile原等待与之不同。action-parking仍默认关闭且依赖wake dispatch，不能由测试合入推断启用或验收。18353仅当前open登记前置修复。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。 本周30个PR：26 merged / 2 open / 2 closed，26个merge均在main；仅18247/18267仍open。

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

[#18195](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18195.md) 已合入：名称/测试对齐既有36 UTF16单元门，不改变生产长度算法。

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

[#18247](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md) 当前open：公开Java客户端与签名transport/SSE候选，写入不自动重试，分页/重连由调用者负责。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 当前open：状态/boot/model/定义投影改命名值，保wire/digest与动态扩展，不是schema迁移。

当前资格不再沿用旧日期段的图片/lineage/wake/Hooks/MCP一概拒绝：原输入、保存计划、owner、Hook结果和MCP原目录仍逐项校验。wake owner无SQL Turn，background staged wake保原证书并使其到期；command-step wake、activation Hook owner等仍拒绝。action-parking默认关闭且要求wake-dispatch，MCP还需可保留连接；不等于部署已开启。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## W48 恢复与停靠覆盖增量，2026-11-24

main `2fef40262f36`；本节更新北京时间11-23创建的个人PR，保留旧日期史料，重叠状态与实现边界以本快照为准。 W48累计14个：9 merged / 4 open / 1 closed，9个merge均在main；closed不是已落地方案。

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

北京时间11-16至11-22创建的个人 PR 共51个，49 merged / 2 open；48个在 main，[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md)仍仅功能分支，[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md)仍open。统计按 createdAt，不按后续合入时间移动归属。

[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 已合入最终版（+2627/-129，48文件）：持久可恢复审批/提问等待在原 prompt 文本、唯一根输入、无 Hooks/MCP/command-step 等资格下冻结，resolution 计数和 polling 竞争拒绝走可逆回滚。seal 固定 prompt/较早到期与可选 approval revision；staged wake 事务会清停靠字段，普通 park CAS 释放派发租约而保 RUNNING Turn及Runtime成员资格。审批/规则变更仅凭完整证书且唯一活工作豁免对应 busy gate；Public/WebShell 隐藏内部停靠 errorCode，恢复视图仍为 turn_active，不因证书已清而报 ready。默认 action-parking.enabled=false，开启仍要求 wake-dispatch。

[#18058](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md) 仍是当前 open diff（+8104/-6140，399文件），不能作为 main 能力承诺。最新候选已重基到 Phase4 main，actorScopeRef 与侧查询 actor_scope_ref/active_slot 为550字节；Runtime scope/request 在构造准入计算具名预算，Hook闭合记录与抽取后的child正文完整性校验保留。canonical refs 仍二进制存储，child-run256与operation镜像128双门禁、stage hash仍在；不是全库身份契约已兼容或收敛。

main V1仍48业务表、无数字storage reader协商，已包含3个Action停靠列；同表数不证明候选列/索引/编码兼容，开发catalog重建而无升级链。本次仅文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## Phase 3b 已合入、Action parking 与身份迁移候选，2026-11-23

main `ad61a4f41030`：W47日更至11-22：本日新增7个，累计51个，48 merged / 3 open；47个在main，[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md)仍仅功能分支。[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md)、[#18058](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md)、[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md)仍open。本次覆盖完整创建周，周一上午独立周更另行复核，不提前标为已完成周更。

[#17953](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 已合入最终版（+10394/-180，75文件）：worker后台捕获、单拉取者staging和先attach后drain已在 main，runtime-observation默认关闭且后台挂起还要求wakeDispatch等原能力。段128KiB、每页最多256描述、逐段revision，512KiB请求/8MiB outbox；有界stage、资源原子持久及提交后ack仍需真实故障/容量验收，不保留早期候选一段一页或独立协议标签口径。

[#18041](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18041.md) 已合入：删死列/重复索引，Action 决策按原 scope_key 查询，保已有 receipt 唯一约束及 Harness placement 歧义拒绝。

[#18047](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18047.md) 仅设计合入：冻结可恢复 waiter、seal 证书、Turn CAS/解除停靠与原 G3 恢复；运行时代码另见 open #18115。

[#18048](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18048.md) 已合入：新资源/pack/output key 改可读身份与 slot，已有对象继续按 SQL 保存的 object_key 读取，不迁移旧对象。

[#18058](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md) 当前 open：按类别收紧身份准入并改部分 VARCHAR，跨表协调键用有界可逆 ASCII refs；仍有二进制列及 stage hash，不是全库完成。

[#18110](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18110.md) 已合入：资源 publish 先核单路径段，stop 先做 tenant 持久预检再 adopt，测试用 close 后惰性等待最终写链。

[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 当前 open：WeakMap 注册/冻结 waiter、带 prompt/expiry/revision 的 seal、Turn CAS 和事务解除停靠；默认关闭且要求 wake dispatch。

[#18118](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18118.md) 已合入：K8s 分发/脚本及旧验收资源冷归档，删除 hosted-csi Session 链；保活跃 managed-csi worker 协议，旧 prepare 字段显式拒绝。

当前 main V1 为48业务表、无数字reader协商；Action parking及完整身份迁移候选不是 main 承诺。旧日期段保留，重叠状态、列/索引、路径及阶段边界以本节为准，PR 按 createdAt 固定归属周。本次仅静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## 同行键清理、被动唤醒与后台观测候选，2026-11-22

main `14b52c7e1606`：W47日更至11-21，新增8个，累计44个，42 merged / 2 open；41个在main，[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md)仍仅功能分支，[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md)仍open。

[#17927](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17927.md) 已合入最终版（+839/-99，27文件）：guard 为 VARCHAR96/0900_bin，保参数化 SQL 与原锁域；最终另删 memory_store/package/settings 重复键，后续同行 scope 迁移由18019完成，不是全库 VARCHAR 转换。

[#17944](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 已合入最终版（+1468/-20，14文件）：无stage内容准入保完整贡献/摘要，逐包 degradedComponents 从active bundle公开；staged失败不降级、64KiB仍fail-closed。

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

main `0ca8266fff86`：W47日更至11-20，新增12个，累计36个，33 merged / 3 open；32个在main，[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md)仍仅`stack/17247-external-content-base`；[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md)仍open。

[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md)已合入最终+5800/-724、73文件：保SQL/GC/未知PUT债务边界，最终撤回PUBLIC Session的channel scope-key join，发现SQL移ChildResultRelayQueries；后续正文回收见17907。原规模不计后续PR。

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

[#17944](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 当前open无stage时只用内容视图过profile门，保完整贡献/摘要；逐包degradedComponents持久进bundle并从active快照公开。staged失败不降级，64KiB仍fail-closed，不能作为main能力承诺。

[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md)、[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md)、[#17805](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17805.md) 的原设计/Phase1边界保留；当前状态由后续seal戳与native-terminal代码扩展，不再一律要求所有pending notBefore常驻，也不把所有ready概括为SEALED。

本次仅核完整diff/文件、源码与测试定义并做静态审计；未运行产品、构建、CI、MySQL、Hosted、OSS、性能、provider或浏览器验收。保留旧日期段，重叠状态/路径/reader与方案以本节为准，不移动createdAt周归属。

## MCP挂起保活与SQL候选，2026-11-20

main `41f98a638dc4`：W47 日更至11-19，新增4个，累计24个本人 PR，22 merged / 2 open；21个 merge 在 main，另1个仅功能分支。[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) 仍 open；[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仍仅合入 `stack/17247-external-content-base`，未在 main。

[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) Phase 1 已合入 main：idle10分钟、最多10% jitter、8冷开、30秒工作等待与5次teardown；首次teardown后不可回滚，停续租/activation release/seal后stopLocal。自动清gate的租约+请求超时+margin推导仍需真实迟到请求证据；SEALED或缓存缺失单项不证明ready。[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 原设计范围不变，后续实现不回填成本设计已验收。

[#17749](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17749.md) 已合入可选 MCP parking：`HostedMcpSession:suspend/park` 仅保settled/active原owner，重开 acquire→status→revalidate，HTTP5秒ping（-32601可接受），替代落定后退役旧配置。`RuntimeBrokerService:mcpParkable/reclaimParkedMcp` 只在回收job装配时广告，排除external；mount claim防后继被释放。默认mcp-parking.enabled=false、idle30分钟、scan1分钟、batch100（1至1000）；维护busy只加速下一趟，仍核SEALED。worker原16连接quota仅选其他owner闲300秒且无pending的最旧连接。pending配置/操作仍阻挂起，client-files按active判断；park保留存储成员资格，不是跨主机连接恢复。

[#17753](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17753.md) 已把`creationToolProfile`移至`AgentSessionAdmissions`，facade委派与decomposition清单同步，不改profile/权限或门禁阈值；[#17703](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17703.md) 默认Skills发现/receipt pin语义不变。

[#17805](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17805.md) 仅双语Phase 3设计合入：3a提议head到期提示、四态proof、完整仅未来证明不占缓存、已知且到期扫描和一律被动recoverForWake；ready/seal要冷态可重导的逐输入未尝试证明。3b独立后续要求原始字节staging、已接收/已持久位置、幂等重传、稳定身份/代际授权及只探测后台hold。两能力门/常量均非当前配置；pending notBefore与活后台仍阻挂起，无第二journal writer，性能比例尚未实测。

[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md) 当前 open diff，不能作为 main 能力承诺：canonical键/窄投影/EXISTS、UNION两臂先有序LIMIT、请求内授权去重与32事务聚合，保原鉴权/预算；automation的is_run_terminal由projection与root锁下结算维护，active计数单SQL、blocking候选keyset。退役直接enqueue/撤queued，补偿按32源id固定轮次且活行也推进。pack新增PUT闭合/active range键，十分钟过期只退役，未知PUT保删除债务；对象IO在短事务外，同长摘要见证闭合后才收对象与精确SQL身份，Session GC等pack债务。不是纯索引改动，也不是实测容量承诺。

当前main V1重数47业务表/reader5（后续含ma_pr_watch_binding）；SQL候选也47表/reader5但列、索引与pack唯一键不同。既有46表日期段是历史；按baseline策略重建开发catalog，不新增升级链，也不据相同reader认定兼容。

本次只核diff、完整文件、源码与测试定义，未运行产品、CI、MySQL、Hosted、OSS、provider、浏览器或性能验收。下方日期段保留历史；重叠状态、表数与路径以本节为准，不移动createdAt归属周。

## 恢复前置与默认 Skills，2026-11-19

main `164bb1eb58bb`：W47 日更至11-18，新增4个，本周累计20个，18 merged / 2 open；17个 merge 在 main，#17450 仍仅功能分支，#17527 仍仅设计。

[#17680](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17680.md) 已合入：epoch-less 恢复的 ready park 明确 continue，守 lease/水位并阻塞 workflow 重跑。 `HarnessCoordinator:runClaimed` 只对 continuation-ready 调原 checkpoint/activation 的 continue，再记新水位；Action park 不自动 continue，workflow 未知执行仍阻塞。

[#17681](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17681.md) 已合入：SDK 退役精确引用通知与两缓存清理，暂态分类和等待老化保错误码。 `HostedHarnessClient:onAttachmentRetirement` 仅通知精确引用，connector 按对象身份清两类缓存/marker；generation/pool 等待以当前阶段 max(1,budget)×4 的无进展计数老化，不是墙钟 deadline。closing/open_busy 与 teardown_blocked 分开，SDK 合入不等于已发行。

[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) 当前 open diff：idle gate/非终态 teardown/冷开、候选租约界自动清理与 durable recovery view；未在 main。 不能作为 main 能力承诺。候选 `hosted-session-suspension.ts` 有独立 gate、10分钟/10% jitter/8冷开/30秒等待/5次 teardown 参数；首次 teardown 后不回滚，按步骤非终态释放、停续租、seal 后才 stopLocal。cap 后清 gate 依赖 Session 租约+默认30秒请求超时+10秒 margin 的假设，真实迟到请求/旧资源义务尚未验证。候选 recovery view 要求 SEALED、released、activation/wake revision 同 journal 且无 durable work，不能只看缓存或 sealed。

[#17703](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17703.md) 已合入：授权发现默认 Skill→原不可变发布→创建 receipt pin；隐藏默认 revision，按已安装配置读目录。 `ManagedSkillCatalogSource` 只在权限/profile/导入 gate 允许时做事务外发现；显式 extensions:[] 跳默认，最多32默认 pin/256目录，编译后512KiB body与联合 UTF-8 预算由同源 entry 校验。`ManagedSkillCatalogService:get` 优先已安装配置、无 revision 才初始 pin；非 invocable/command 不显示，覆盖不全拒绝。V1 ma_extension_package 增 standalone_skill_json/is_catalog_listed，表数46/reader5不变不代表旧 catalog 兼容；自动默认 revision 不进显式 Workspace list。

[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) Public API/Web Shell 迁移仍 open；[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仍只合入 `stack/17247-external-content-base`，未在 main。[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 的设计文档合入不证明自动暂停接线已落地。

本次只核 diff、完整文件、源码和测试定义，未运行产品、CI、数据库、Hosted、业务 provider 或浏览器验收。保留后续旧日期段；重叠状态/路径以上述新快照为准，不改变创建周。

## 最终恢复、模型接入与设计边界，2026-11-18

main `b3291cb932b9`：[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 已入 main；Kubernetes/CSI Java 冷归档不接活动 reactor/CI，唯一 V1 仍 46 表/reader 5，不证明旧 catalog 兼容。

[#17439](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17439.md) 已入 main；Hook 字符串 metadata/HTTP if 保闭集校验和私有 control 投影。

[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) 当前 open diff 的 Public API/Web Shell 迁移仍不能作为 main 能力承诺，兼容入口保留。

[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅 `stack/17247-external-content-base` 功能分支 merged，未在 main，不能作为 main 能力承诺；默认关闭 content-only 受原 actor/writer/config/lineage 约束。

[#17457](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17457.md) 已入 main；warm 等待后再 load/submit，取消/失租不取消共享 warm，续租接线由本次 helper 统一。

[#17459](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) 已入 main；精确 append records 按 landed/absent/unknown 结算，250ms 重读、30秒预算后额外读，absent 只原字节复投；最终增加 activation 分配 epoch 前先 settle。

[#17466](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17466.md) 已入 main；VolumeUUID 稳定身份与离线 plan/begin/retire/complete；混合 legacy plan/稳定 completion 核同卷锚点并保原稳定字节，拒错卷/替换/活跃 writer。

[#17480](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 已入 main；共享 Workspace 按完整 request slot 找原 READY owner，保 scope/generation/drain，不 provision 替代者。

[#17507](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17507.md) 已合入：共享 Failsafe execution，保 profile 选择器，补专用 Bean 与发布 gate 断言。

[#17508](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17508.md) 已合入：实例内 dispatchOnce 与可关闭续租句柄，SQL fencing 仍由调用方负责。 `LeaseRenewalRunner:dispatchOnce/startFixedDelay/startFixedRate` 保提交失败清 key、sticky 失租与原节奏，不构成分布式 exactly-once。

[#17509](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17509.md) 已合入：结构化 tokenizer 共用 splitter，保 catalog 严格拒绝；非 schema 升级。 `ManagedSchemaDdlParser:splitStatements/parse` 感知引号/注释/括号；不支持语法拒绝，无新迁移。

[#17510](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17510.md) 已合入：两端与 launcher 限 canonical origin，保 HTTP loopback；不是通用 SSRF 方案。 `managed-runtime-broker-url.ts:resolveManagedRuntimeBrokerBaseUrl` 与 `HarnessBrokerUrl:read`、pool launcher 同步拒非标准 IPv4/端口/path；HTTPS 不替代出站授权。

[#17521](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17521.md) 已合入：coded404 按引用清缓存，准入单次恢复/pool 重选，Turn 重入绑定与快照。 只重试 404 hosted_session_not_found；不重放 stop/cancel 等操作，不省略 lease/snapshot/watermark。

[#17527](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 仅设计文档合入：提出 idle suspension/失败 gate 与四阶段边界，未启运行时能力。 十分钟/八个冷开与后续 Runtime owner、wake、parked approvals 均非已接受默认或能力；首次 teardown 后未知结果保 gate/原证据，不能复活半关闭对象。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、Hosted、浏览器、真实 provider 或平台验收。下方日期段保留历史；重叠状态、路径与边界以本节为准，不移动 PR 创建周。

## 归档、外部内容与恢复候选，2026-11-17

main `1e455fd68a26`：W47 首日 8 个本人 PR，4 merged / 4 open。[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 已将 Kubernetes Runtime、resident CSI 与 Kubernetes Harness discovery 的 Java 源码/测试移入不接 Maven/CI 的冷归档，活动四类 backend 与 static discovery 保留。唯一 V1 仍 46 表、reader 5，但专属列/索引/枚举已移除，不能据表数相同认定旧 catalog 兼容。

[#17439](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17439.md) 的 hook 字符串 metadata/HTTP if parser 修复与 [#17457](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17457.md) 的准入前等待 Workspace 准备已入 main；[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 默认关闭的外部 content-only 子 Agent 仅功能分支 merged。[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) Public API/Web Shell 迁移、[#17459](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) 精确字节 journal 结算、[#17466](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17466.md) macOS 身份重认定及 [#17480](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 共享扩展 owner 解析仍是当前 open diff，不能作为 main 能力承诺。

本次只核源码、diff、完整文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方日期段保留历史；重叠的状态、路径与配置边界以本节为准，旧周 PR 不按后续合入时间移动。

#17450 的 merge 目标为 `stack/17247-external-content-base`，不是 main；本节有关 content child 的说明仅为功能分支观察，不能作为 main 能力承诺。

## W46 完整周复核，2026-11-16

main `516e963f7a40`：按北京时间 11-09 至 11-15 的 author/createdAt 完整窗口复核 37 个本人 PR，36 merged / 1 open / 0 closed，周末无新增。唯一 V1 仍为 46 张业务表、reader 5；[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用冷归档仍为旧基底 42 表/reader 6 的当前 open diff，不能作为 main 能力承诺，表数/reader 不证明兼容。

[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 的非空独立浏览器 token 与签名密钥下限仍保留；该 HTTP 结论不覆盖当前 terminal upgrade 的一次性 ticket 链。[#16788](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16788.md) 的 mode/route-plan 同源结构仍在，但当前路由集合已扩展，不能以合入时的 v1 枚举代替当前 plan。后续主干上下文不另列他人 PR，也不改变本人 PR 的归属或规模。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、OSS、浏览器或平台验收；下方带日期内容保留历史，重叠口径以本节为准。

## 锁与收敛边界，2026-11-14

main `7fab512f79d9`：[#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md)/[#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md)/[#17064](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17064.md) 已合入 pack-aware CSI/lease 读取、OSS bean 解耦/池默认值/嵌入调度器修正与单 exec 分发；代码接线不等于真实 OSS/回收验收。主干仍 V1/reader 5，当前基线 46 表。[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用 SPI/冷补热仍当前 open diff，不能作为 main 能力承诺。

[#17069](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17069.md) 区分普通一致读与 collector 当前锁读；[#17072](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17072.md) 一次 root 读取保 pin/marker 拒绝，[#17074](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17074.md) 去同步 rename 的 tenant guard。[#17073](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17073.md) 盘点仍保 claim 镜像/guard；[#17075](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17075.md) 直接保 ManagedSchema 唯一入口。[#17139](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17139.md) 的嵌入回归和死 tag repair 删除已落地，API/模块/preflight/schema 收敛仍为后续提案，HTTP/协议删减按原设想撤回。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/仓外宿主或平台验收。下方日期段保留历史，重叠状态、表数、锁/读取和分发边界以本节为准。

## CSI、pack 与同步标题边界，2026-11-13

main `19c6af15b730`：[#16953](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) 已合入 InMemory repository 退役，测试改用 JDBC/H2，并非新增生产持久能力。[#16956](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16956.md)/[#16981](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16981.md) 合入 CSI 四层大小预算和补漏检查；[#16957](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16957.md) 清掉无调用 snapshot/log reader，[#16984](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16984.md) 强调其余 direct readers 的 pack-only 前置条件。[#16983](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16983.md) 已加十分钟 builder 租约/发布行数围栏，不代表正文删除资格完成。

[#17006](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17006.md)/[#17043](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17043.md) 已以 SQL 标题为显示权威，提交后 best-effort Harness 通知；纯成功重放 revision=0 不再通知，WebShell capability 仍有 Harness 门禁。[#17044](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17044.md) 移除元清单 ratchet，保架构/体量及实际测试。

[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用冷归档与 [#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md)/[#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md)/[#17064](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17064.md) 的 pack-aware 读取、OSS/数据源配置和单 JAR 分发都仍为当前 open diff，不能作为 main 能力承诺；main 为 V1 44 表/reader 5。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方旧日期内容保留历史；重叠的状态、预算、路径与实现边界以本节为准。

## 主干存储与生命周期边界，2026-11-12

main `3c0140f98c26`：[#16840](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16840.md) 已合入 publication 单一异步受理，原 claim/回执仍在；[#16868](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16868.md) 已合入默认关闭的 OSS 资源/pack，[#16882](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16882.md) 增加外部扩展来源授权与可替换归档。细节见存储、存储事件架构、配置扩展及恢复运维专题。

[#16910](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16910.md) 将 CSI 证据收敛到原 Session，[#16923](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16923.md)/[#16934](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16934.md) 分开正文和短文本限额，[#16928](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16928.md) 删无调用 catalog/READY helper；[#16922](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16922.md) 保 facade 拆续租/release/drain。[#16826](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16826.md) 最终 409 词汇归一与 cause/stdout 修复已合入。

[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用 SPI/冷归档仍当前 open diff，不能作为 main 能力承诺；[#16936](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16936.md) fence 提取已合入；[#16953](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) JDBC/H2 测试迁移仍当前 open diff，不能作为 main 能力承诺；主干 reader 5/V1 44 表，OSS pack 不等于候选冷归档。

本次只核代码、diff、文件和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台故障验收。下方旧日期内容保留历史；与本节重叠的状态、schema、已删除路径和实现边界以本节为准。

## 私有旁路查询与存储候选，2026-11-11

main `74b8cde46612`：[#16758](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16758.md) 已合入私有 BTW/Recap，tenant/Session/actor 账本、冻结前缀、原 claim 和无工具模型不污染主任务；服务与自动 Recap 默认关闭，见[客户端](managed-agent-client-surfaces.md)。[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 的短 token 仍拒空白/共用签名密钥，不代表部署安全。

[#16759](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16759.md) 统一 Jdbc 实现名称、[#16822](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16822.md) 删除闲置构造器，未改 wire/事务，见[存储](managed-agent-session-storage.md)；[#16763](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16763.md) 统一 capability token/依赖，见[配置](managed-agent-config-extensions.md)；[#16788](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16788.md) 同源 worker route/publisher 与 [#16828](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16828.md) proof/lookup/退避优化已合入，见[存储事件架构](managed-agent-storage-event-architecture.md)。[#16827](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16827.md) 已合入请求内查询复用，见[自动任务](managed-agent-automation.md)。

[#16826](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16826.md) 错误码/异常原因修正与 [#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 对象存储/冷归档仍为当前 open diff，不能作为 main 能力承诺；前者已撤取消键回收，后者保持 SQL locator/manifest 权威、UNKNOWN 不盲写及恢复围栏。主干唯一 V1/42 表、reader 5，候选冷归档 reader 6，见[恢复运维](managed-agent-recovery-operations.md)。

仅静态证据，未运行产品/CI/数据库/平台测试；下方旧日期内容保留历史，与本节重叠的状态、表数和 reader 以本节为准。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 模型/context 与 [#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) activity 已合入，main reader floor 4/CSI /3；[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 已改目标最新 main，但 Tool v4/floor 5 仍 open。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭，[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍只合入旧功能分支。

[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) archive/MCP 纯 prepare/preview、幂等发布和显式 apply 已合入；[#16638](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 原 Runtime Skill 扫描/快照/导入也已独立合入 main，source_changed 拒绝，不自动 apply。[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 个人 OAuth 已改目标 main、head 未变，仍 open；其旧基底重叠 diff 不能当净新增，候选 OAuth schema 尚未整合主干 Mem0 表。

[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 最终已合入 Mem0，合入提交标题虽保留 Holo，实际适配器为 Mem0；显式 memory_store_id、owner_only、原 receipt/unknown 与默认关闭保持，不隐式给 child/automation 继承。主干唯一 V1 当前为 40 表。

[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 已合入：独立 Managed Web 浏览器 token 取消 32 字节下限，仍先选参数/环境后 trim 并拒绝空白，签名密钥至少 32 个 UTF-8 字节，且不能与浏览器 token 共用。bearerAuth、原 Host/Origin 和签名代理不变，短 token 不代表安全部署。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 诊断与安装拆分的当前边界，2026-11-09

main `9da77be628da`：[#16640](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 已合入仅 resources/直接 agent-trace；[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) broad 方案关闭未合入，[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 模型统计/context 与依赖它的 [#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) activity 均为当前 open diff。[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍仅功能分支 merged；[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) Tool v4 测量仍 open，原 base 未改新切片。[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 open diff 是 Mem0 个人记忆，非 Holo。[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 收窄 archive/MCP 自助准备，原 Runtime Skill [#16638](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md)、个人 HTTP OAuth [#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 均为依赖本分支的当前 open diff。

周更补充：[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 head 补 MCP 地址/settings 及编辑 timeout、canApply 元数据和能力回退；[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 当前 head 对齐正数/null contextWindowSize 与共享契约 fixture。两项仍 open，无新主干能力承诺。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## 当前锁边界、子问题与候选能力，2026-11-08

main `a32684604a12`：[#16478](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16478.md) 只对已有公共 root、普通 session isolation 且无 CSI/Resident/shared/lifecycle、absent/LOCAL storage 的 admit 首锁 root，drain 在 placement 后同 root 排序；[#16480](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16480.md) 仅 operation claim/renew/release 复用无 guard 检查，CAS 保原路径。[#16484](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16484.md) 以 immutable definition/lineage/provider 证实 depth 1 LOCAL shell child，问题等待时尝试交还原 mount、回答重获原身份，held 不等于已清理。[#16485](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16485.md)/[#16486](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16486.md)/[#16503](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16503.md) 是 key/摘要/helper/mapper 等价复用；[#16501](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16501.md) 保 Broker facade/claim，把绑定 provision/recovery 搬同包；[#16504](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16504.md)/[#16533](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16533.md)/[#16534](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16534.md)/[#16535](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16535.md) 不改执行协议。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md)/[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md)/[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md)/[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 为当前 open diff，[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) merged 只在诊断功能分支；技术细节分别见持久诊断、自动记忆与配置扩展专题，不能视作 main。 [持久诊断](managed-agent-diagnostics.md)区分主干和功能分支，不把合并状态当成部署证明。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## 快照、执行控制、问答与默认值，2026-11-07

main `45cde869985a`：[#16410](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16410.md) 的 JournalWriterLifecycle:lockSnapshotWriter 在普通路径复用无 placement/publication guard writer，原 root/head/lease/head 比对保留，CSI pin 不推广。[#16415](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16415.md) 的 JdbcCsiFilesRetirementGuard:lockExecutionControl 仅对已有公共 Session root 的非 CSI 执行核验去 guard；缺 root 保 guarded，admission 的 Harness drain placement 未删。[#16433](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16433.md) 支持普通根 files/1–3、shell/1（含 public Plan）的独占 ask_user_question batch，options v4/decision v2 与原资源/continuation 闭合，UI 失败保当前草稿、冷重连查原 Action，不自动答题。[#16448](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16448.md) 默认开启宿主 automation 扫描，但不启用原 disabled 定义、不绕过 Session/gate/claim。[#16445](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16445.md) 已合入：普通 glob/Shell Todo/PDF pages 与 Todo 链恢复已在 main，真实运行仍另验。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实模型或平台测试；下方带日期内容保留历史口径。

## 普通发布、rewind 与容量当前口径，2026-11-06

main `11f6163f0fd7`：[#16318](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16318.md) 已合入，原 binding/seed 容量重试须启动阶段精确拒绝、synthetic placeholder CAS；[#16330](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16330.md) 已独立限定 operation 16/reader 64/stop 4、HTTP 32+64 队列，均为 platform 池，过量断连不是 JSON 503 保证。[#16327](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16327.md) 按 Session/Workspace 首锁，Resident 可能命中仍先 guard，默认创建保租户前缀扫描；[#16329](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16329.md) 指定命令 FOR SHARE。[#16335](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16335.md) 普通 publication/lease 去 CAS、[#16354](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16354.md) 合格原生 binding 去 placement、[#16370](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16370.md) 普通 journal/publication 不锁物理 storage；root/head/receipt/CSI/authority/cleanup 原边界不取消，跨 Session tenant quota 允许短暂超量。[#16369](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16369.md) 已删除 exclusive_member_key，is_rewind_pending 只阻原 Runtime Session，原位 V1 需重建旧 catalog。[#16386](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16386.md) 已合入：仅精确 LOCAL 主 worktree preparation 允许成员共存，SSH 结算点锁；不推广到其他 maintenance。

本次仅核文档与源码证据，未运行 Java、MySQL、Hosted、SSH/CSI、浏览器、压力或 CI 测试；下方带日期内容为历史快照。

## W45 当前增量，2026-11-05

对照 main `624d10532ab8`，本周截至 11-04 创建的 28 个本人 PR 为 27 merged/1 open/0 closed。[#16217](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16217.md)/[#16221](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16221.md) 只移除独立 resident/Harness 检查的 tenant guard；[#16223](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16223.md)/[#16225](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16225.md) 将指定 Turn/Session 命令按 Session 排序，迁移锁源 alias 后另读 committed idle，rename 初次准入仍保租户锁。[#16256](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16256.md)/[#16268](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16268.md) 把普通 journal/inline publication 改为 Session root、资源 probe/唯一键与共享 storage current read；authority mirror 保共享锁到事务结束。[#16275](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16275.md) 的 cleanup commit 仍先有界 placement，再 Session/原 binding，拒绝悬空或跨身份引用。

[#16229](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16229.md) 缓存成功本地 help，不缓存内容或授权；[#16240](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16240.md) 只修 Hosted 测试的新成员快照。[#16283](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16283.md)/[#16312](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16312.md) 为文件/目录/worktree source 显式只读预检与新快照重验，创建/上传/worktree 最终受理仍锁定。[#16288](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16288.md) 已把早前 GLOBAL+SESSION 严格模式要求改为内嵌逐物理连接初始化、catalog 仅核 SESSION；不升级旧库。[#16296](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16296.md) 修审批 current read/receipt 仲裁与 revision CAS；[#16298](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16298.md) 单次 2 秒预算先杀叶子、保原 handle 与中断，STOP_UNVERIFIED 仍保维护占用。

此段 #16318 的旧 open 候选已由上方 2026-11-06 最终实现取代；线程池归 #16330，旧数值不再作为当前能力。

> **W45 日更，2026-11-04 main `da42e5714ad0`：** 截至 11-03 创建的 12 个本人 PR 为 12 merged/0 open/0 closed。[#16090](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16090.md)/[#16142](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16142.md) 保事务 facade、原 journal/afterCommit、owner/native 重验及同源 JDBC 围栏；[#16139](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16139.md) 已改真实事务锁复用和执行 SQL 轨迹/精确清单。[#16141](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16141.md) 已为十三生产模块、五种可选 provider JAR，ServiceLoader 缺选中后端拒绝；[#16143](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16143.md) 已改 V1/38 表的 id/is_ 列、业务 UNIQUE/无 FK，DDL 前要求全局及当前严格 SQL 模式，不升级旧 catalog。

> [#16101](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16101.md) 只重接探针到 dispatcher/cancellation；[#16099](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16099.md)/[#16114](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16114.md)/[#16134](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16134.md) 的 Javadoc、原 0.26.5 固定双补丁和 specialist profile 归属保留，不以定义代替运行或发布。

> **新增边界：** [#16153](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16153.md) 已加密冻结 Session 完整模型连接，以摘要恢复、原 writer/lifecycle 私有读取并隔离宿主配置；[#16205](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16205.md) 已落地物理成员计数/rewind CAS，未去除所有 Broker placement 锁。已合入 [#16212](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16212.md) 以原目标恢复/receipt 一次结算共享上传成员，未知结果保占用，不再使用原独占上传 holder。秘密管理、混 writer、真实数据库/宿主/平台资格均需独立验证；本次未执行产品测试，下方为历史快照。

> **W44 周更，2026-11-02 上午 main `dd020ddfcc25`：** 北京时间 10-26 至 11-01 创建集合为 29 PR（27 merged/1 open/1 closed）。[#15745](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15745.md) 的原身份主 Session worktree、[#15813](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15813.md) 的有界 activation 续租和 [#15839](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15839.md) 的原事务 recent/lookup 已合入。[#15870](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15870.md) 现已删除公共 ma_snapshot/SNAPSHOT owner，main 回到唯一 V1/38 业务表，默认消息页统一 live keyset；保留 NATIVE_SNAPSHOT/journal、读 lease/资源引用及活跃 Turn 证据，不物理删原事件。旧 transcript 十进制 cursor 必须丢弃，limit 为 1–100，live 成员范围不是冻结正文。

> [#15871](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15871.md) 已以 merge `f3af3dd8570e` 合入六生产 Maven 模块和 verification：SQL 在 persistence、OpenAPI/声明在 contracts、SDK/OSS/MQ 在 adapters，server/target 放 exec/维护产物，verification 不发布。最终 profile/测试资源传原 module/CLI 路径，不改变 38 表基线。[#15865](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15865.md) 的 Item/coveredSequence/SSE 去重仍在，旧显式 messages view/签名公共快照分支已被后续替代；[#15827](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15827.md) 只收窄持续数据库 CI 到 MySQL 8.4，不删除原 MariaDB 方言。

> **事件流与拆分补口已合入：** [#15952](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15952.md) 共享 Public/WebShell 私有投递循环，保秒/毫秒双投影、原 SSE ID/type、无 ID resync、权限复查及 overflow 补读，不包含已由上游提供的创建入口改造。[#15927](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15927.md) 最终除取消探针/独立普通与启用宿主 CI，还修复 SDK 空闲流异常映射，保留 typed reason/idleTimeout/原异常链，Broker 未知失败只增内部日志；不是纯测试变更，也不改生产取消算法。

> **Broker 工作流、dispatcher 与 Store 装配已合入：** [#16029](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-16029.md) 将本地绑定登记、执行 CAS、证据对账、恢复/后台 hold 和取消拆为同模块协作者，SQL 仍权威，原 generation/lease/UNKNOWN 边界与 facade 资源生命周期保留。[#16061](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-16061.md) 以 merge `1bdad7d4b794` 合入 Store 八个 final/构造注入引用，保必需/可选、lazy 事务代理与 standalone 区别，旧 setter 消费者须迁移。后续 [#16084](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-16084.md) 已以 merge `87c1918a6a26` 合入：reservation/真实 invocation、续租、v3 poll/SSH ACK 与取消接线共用独立 dispatcher，facade 保外部入口、装配及共享资源生命周期；取消 reservation 不等于停止物理执行，合入不等于平台验收。

> **一项 open、一项关闭未合入：** [#15879](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15879.md) head `2382bcce7d6b` 拟在独立 E2B adapter/唯一 Volume 上执行 files/前台 Shell，未知不另建，需原 worker proof 和原 sandbox 停止，见 [E2B 专题](managed-agent-external-runtime-e2b.md)；[#15696](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15696.md) 已关闭未合入，关闭前 head `194469a54723` 的旧目录/41 表完整历史、冻结 branch point 与异步消费者仅保留为历史方案。二者不作为已集成 main 或真实 Cloud/发行资格，关闭不等于完整历史目标已完成。本次只核源码/文档，未运行源码、MySQL、Hosted、模型或平台验收；下方带日期数字为历史快照。

> 此前 [#15729](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15729.md) 正常平台回收和 [#15782](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15782.md) runtime 分发解耦保持；原终止/卸载/detach receipt、完整 verify 和 OSS/GitHub 同 bytes 仍必需，不等于真实回收、发行或模型首装资格完成。

> 此前四项 merged 保持：[#15670](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15670.md) 隔离 Hosted 本地 ID/分支恢复/PR timer 并按后台能力接受前台 false；[#15676](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15676.md) 隔离 release 测试类 JVM、不跳完整 verify；[#15713](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15713.md) 跨 job 重试传 canonical artifact ID；[#15715](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15715.md) 只修测试首连接，不改生产池。

> **W44 日更，2026-10-27 main `ca9d5f7ffab9`：** 10-26 创建集合为 9 PR，全部 merged。[#15566](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15566.md) 原终态派生索引不代替 journal；[#15569](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15569.md)/[#15599](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15599.md) 同一 native prefix/HTTP 消费链校验原 writer/head、页及资源依赖，非公共消息 snapshot。[#15626](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15626.md) 本地 sealed resume 的一次转换另用 format2/reader2，保留物理 cursor 和未知 rename fence，不授权删资源或重放未知执行。

[#15586](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15586.md) 合入原 scope/actor/physical holder 的 8 MiB LOCAL/SSH_LOCAL 上传，失答只原 ID 查询、确认后引用；[#15588](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15588.md) 修准入请求 fixture。[#15608](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15608.md) 仅只读 attestation 同原身份重试一次 EOF，预算不重置。[#15616](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15616.md) 收敛 Session 菜单与 plugin manager，删除 cwd 新提交 API/client/control，保留旧 operation query/settle。唯一 V1 仍 38 表；[#15585](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15585.md) 只是 fixture 对齐。下方旧 cwd 提交设计不代表当前 route；本次未执行源码、浏览器或真实平台验收。

> **W43 周更，2026-10-26 上午 main `49569f16a5a3`：** 完整创建集合为 55 PR（51 merged/2 open/2 closed）。[#15449](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 队列已合入；消费必须原已提交 user record，blocked 显式丢弃保留原 claim 接受迟到回执，不自动重发。[#15457](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15457.md) 已合入精确 resident 的 cwd 豁免、只读 capability scope、三文件工具 catalog 和原 PREPARED 派发前结算，原 UNKNOWN 不改写，物理 owner 不释放。

[#15496](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15496.md) 已分离权限 dialog/composer key；[#15497](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15497.md) 已以 publication/领域 owner/开关统一后台声明与执行。[#15519](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15519.md) 已加入不可变镜像计划、两现有节点渲染、只读预检与公共效果 runner，真实放置/故障/容量仍需另验。

[#15490](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15490.md) 扩展包管理已合入但发布/执行默认关闭：精确 pin、原 config_install/Runtime 和显式补偿，Linux cgroup 与 macOS developer group 分型；包/settings/operation 三表使唯一 V1 当前共 38 表。仍 open 的是 [#15492](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15492.md) 单副本实验部署/认证网关与 [#15072](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15072.md) MCP 验收补测，不是生产 HA。下面旧日期的 open/32 表均为历史快照，当前状态以上文为准。本次未运行源码或真实环境验收。

> **10-24 增量，2026-10-25 main `395c7a820a47`：** W43 50 PR（45 merged/3 open/2 closed）。[#15448](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15448.md) 已合入 permission-rules/1 与 auto-approval/1，规则空闲 CAS、原 Turn 快照、能力撤回拒绝；deny/ask 优先，Hook ask/Plan 退出保存 requiresHumanDecision，不随 yolo/live 模式自动通过。分类只用原真实用户文本和模型工具调用，unavailable 转人工，MCP 不交分类器，父 Auto 的公开子 launch 收窄为 default。V1 新增规则列，仍 32 表。[#15255](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15255.md) 已合入池的原 owner/epoch/release 事务，仍需独立 Kubernetes shutdown/多进程验收。

[#15449](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 在此历史快照为 open，现已 merged：35 表、queued/claimed/blocked 与已提交消费分开，模型轮次边界加入文本/文本文件而非中断工具，失败/取消/context 漂移暂停。[#15457](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15457.md) 当时仅文档候选，现已连同上文准入修复 merged；保留原 Pod/PVC/owner 与有界 DELETE，不新增物理回收。[#15459](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15459.md) zombie absence 优先、[#15460](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15460.md) 原本地 activation 拒绝回归均已合入，不代表本次运行通过。以下旧日期快照不覆盖当前状态；本次没有源码或真实环境运行验收。

> **10-23 增量，2026-10-24 main `eeb853048aa3`：** W43 创建集合现为 45 PR（41 merged/2 open/2 closed）。[#15263](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15263.md) 把旧 V2–V17 折叠到唯一 V1、保留 32 表，并移除 admission profile/旧 cursor/缺字段 checkpoint 与发布回填路径；首个正式版本前重建开发 catalog，不提供旧目录升级链。下面旧日期/V17 段落是演进证据，不可据此部署或混跑旧 writer。

[#15330](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15330.md) 已统一公开 Shell/1、glob 和默认 lifecycle v2；旧 Shell/2 create/load/definition 明确拒绝，归档仍依原 close proof，活 Turn/approval 阻止关闭。[#15313](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15313.md) 的 web_fetch 经原 Runtime/审批与回执，只取无凭据 HTTPS 公网内容，固定 DNS/逐跳校验，不调辅助模型、不写文件，各输出限 16 KiB。[#15331](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15331.md) 统一导航行/tooltip 和 Archived 折叠区，计数仅已加载行，权限与后端仍分离。

[#15255](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15255.md) 现已 merged：固定 Service/Pod UID 发现与原 owner/epoch 路由、SQL 租约/activation 或 durable release 接管，未知资源阻止 drain，合入不能当作 Kubernetes 池已上线或 CSI 卷迁移能力。本次未运行源码、浏览器、MySQL/Kubernetes/网络或部署门禁。

## 10-23 及更早快照（历史对照）

**10-22 能力闭环：** [#15094](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15094.md) 的 1 MiB checkpoint 与原 attachment 恢复阻塞观察、[#15170](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15170.md) 的 32 项/48 KiB 页及 4096 页/64 MiB 链已合入，不是无限历史/常数内存。[#15100](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15100.md) 生命周期原键与阅读导出不提供恢复备份；[#15104](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15104.md) V16 压缩保留原 journal/candidate/Hook，[#15119](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15119.md) 空闲授权 MCP 管理只选管理员 pin，[#15131](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15131.md) 以同快照原 prompt 证据判断继续/cleanup，UNKNOWN 不重跑。[#15171](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15171.md) V17 新 root 一层委派要求 session isolation、无 MCP/Hooks/SSH/CSI，原实际模型/审批/Skills 固定且取消先存 fence。[#15200](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15200.md) 双数据库 fork 与本地验证预算只改测试/CI。

> **W43 先前快照（2026-10-23，main `c61044fae46c`）：** 10-19 至 10-22 累积 40 个个人 PR，37 merged/1 open/2 closed。[#14602](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14602.md) 固定 Skills、[#14604](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14604.md) 展开详情、[#14628](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14628.md)/[#14704](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14704.md) 8 MiB 编码附件/GIF/JPG alias、[#14639](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14639.md) 本地/SSH 文本快照引用已合入。[#14603](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14603.md) 的独立 SQL wake 扫描与 [#14679](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14679.md) 的 monitor/child 后继通知不扩大未知执行重放；[#14695](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14695.md) 只恢复原 SETTLED 批次及严格闭合的最终输出。[#14710](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14710.md) 保持单 Maven/部署并重排 Java 职责包。

main 当前 canonical V1–V17、32 业务表；[#14698](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14698.md) 的 V12 与 boot6 应用 SETTLING/FROZEN/CUT/DRAINED 已合入，不证明 Pod/PVC 删除或完整 K2。此前 #14487/#14523/#14599 已合入，W42 表格与下方标注旧 head 的 open 讨论保留历史快照；#14290 仍 open，#13526 仅确认元数据 head `5af71a247a19`，不审计其累计 proposal。本次仅独立核对 diff、changed files、关键调用与主干，未运行源码、浏览器、真实 MySQL/OSS/CSI/SSH/模型或部署验收。

[#14758](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14758.md) 最终只补已有常驻路径的可信平台/验收说明，[#14761](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14761.md) 节点离线安装/冷启动关闭未合入；[#14765](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14765.md) 最终独立增加 OWNER 显式空闲退役，原 Workspace/binding 保持 DRAINING，Pod 删除请求仍不释放 reservation/PVC/PV。[#14760](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14760.md)/[#14767](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14767.md) 是转换日志压缩和历史查询索引，不是完整长期存储上限；[#14762](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14762.md)/[#14766](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14766.md) 只增 MCP/媒体保留验证。[#14763](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14763.md) 原 prompt 终态取消对账、[#14764](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14764.md) V13 cleanup 债务引用、[#14816](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14816.md) 传输内部去重与 [#14875](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14875.md) disposable MySQL 逐类隔离均已合入。[#14916](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14916.md) 是持久 MCP 菜单、非连接/调用 API；[#14920](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14920.md) live approval 仅在双能力与原授权下影响后续检查，Plan/模型仍需空闲，原 Hook/Turn 快照不改。

> **10-21 新建增量：** [#14930](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14930.md) 创建时冻结所选 daemon Workspace 启用的 Skills 正文，原 receipt/ref/digest 与幂等键贯穿恢复，不复制宿主 assets；[#14970](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14970.md) 默认关闭、原 OPEN/loopback 单用户切片导入已有项目（当前 signed 扩展见 #14928），登记仓库外根并验证原物理身份。[#14987](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14987.md) 将原 fenced 改名命令接 WebShell；[#15061](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15061.md) 只合入双链路统一导航，显式 Workspace/权限/pending 不回退另一后端。[#15026](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15026.md) V15 将普通 LOCAL/SSH_LOCAL 执行权改为每 Runtime Session 并发成员，undo 独占和维护 drain 保留；这是共享可变文件系统，不是隔离事务，旧 canonical 部署需停写排空切换。[#14928](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14928.md) 已合入精确版本下载、普通 daemon 前门/boot/延迟 ACP、安全模型目录和 signed loopback 项目导入；[#15040](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15040.md) 本身仍 closed 未合入，不用后续实现改写历史状态。[#15066](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15066.md) 故障门禁适配已合入；[#15072](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15072.md) 本地 MCP 两 Turn/close 验收仍 open。代码合入不表示本次运行源码/下载/发行或数据库/进程/部署验收。

> **v1.13 Runtime 身份核验：** [中文设计](managed-runtime-attestation.zh-CN.md) / [English](managed-runtime-attestation.md)定义持久 `READY` 恢复后的 scheduler reconcile、私有 `attest`、数据库 CAS 与本 JVM ready gate。`feature/managed-agents-p0-p8@e666150153` 已修复预览分支真实 outer gate 的 404 和 E2E 密钥注入；upstream #12447/#12506/#12522/#12552/#12627 已合入 route/worker/Java client、本地进程采用和持久恢复基础。后续 #12691/#12692/#12865 已补 Hosted 接线、Spring 控制面和显式 durable provisioner；真实部署保证仍按各切片验收。该私有协议不新增公共 OpenAPI 路由。

> **v1.12 创建时选择 Workspace：** [中文设计](managed-agent-workspace-context.md) / [English](managed-agent-workspace-context.en.md)细化工作区选择器、可选子目录、创建前能力/默认查询、原键重试、持久绑定及 Broker/Worker 接线。OpenAPI v1.12 同步 planned 契约；W0 准入、选择器、私有执行和恢复 fence 已由 #12709/#12730/#12754/#12797/#12839/#12869 合入；Session 目录切换仍属独立 W2。

> **v1.10 审查修订（2026-09-21）：** [中文](managed-agent-contract-closure.md) / [English](managed-agent-contract-closure.en.md) 明确两种受理 Profile、逐批 delivery 认领、Action API、ContextBinding、真实 V1/V2 升级、actor ACL、close/archive/delete 与容量门槛。同步 HTML/OpenAPI/[storage delta](managed-agent-storage-schema.mysql.sql)/[command delta](managed-agent-command-schema.mysql.sql)；目标契约不表示已全部实现，后续切片状态见下文。

> **当前基准：[HTML v1.13](managed-agent-dual-path-architecture.html)。** 同步日期：2026-09-22；在用户提供的 v1.2 上补充首版运行条件、普通工具接线、统一 Session 身份、事件与恢复契约、扩展运行模型、SQL 物化、Workspace/cwd、v1.10 契约收敛、完整工具结果、创建时工作区选择及 Runtime 身份核验。现行架构保留 `qwen serve` 统一会话协议与同 daemon 的 Legacy/Managed 双引擎；Java 是产品控制面并内嵌 Runtime Broker，托管部署使用 Java Pod + qwen serve Sidecar，工具环境按需启动。实施顺序为 HTML 的 A～H。
>
> **存储与事件实现补充（更新于 2026-09-21）：** [Java 存储、事件与会话恢复设计](managed-agent-storage-event-architecture.md)已经收敛数据库/MQ 边界，并冻结 [OpenAPI](managed-agent-public-api.openapi.yaml)、[MySQL 目标 DDL](managed-agent-storage-schema.mysql.sql)、多实例 owner/通知及 Harness 恢复协议。源码分支已完成 `AgentStateStore`、有界 Harness 事件批处理、游标/序号/终态单事务提交、提交后本机 SSE 直推、V2 Item/Snapshot 物化及 WebShell Snapshot 加尾部恢复；独立 `feature/managed-agent-p2-delivery` 分支的 `72e215c1e5` 又实现 V4 SQL Batch/Delivery，尚待与 P3 的 V3 集成。Outbox Relay、RocketMQ/Redis Transport、PostgreSQL 适配器及完整 Harness/资源恢复仍待实现。这一补充细化 D/F/G，不改变既有组件职责与 A～H 顺序。
>
> **Workspace/cwd 设计补充（2026-09-21）：** [中文方案](managed-agent-workspace-context.md) / [English](managed-agent-workspace-context.en.md) 区分稳定 Workspace、Session 相对 cwd 与 Runtime 挂载路径，补齐创建绑定、冷恢复、受控目录切换、后台任务归属及旧数据迁移。[OpenAPI](managed-agent-public-api.openapi.yaml) 与 [增量目标 DDL](managed-agent-workspace-schema.mysql.sql) 同步；该段保留 2026-09-21 设计基线；当前 W0 与 W1a/W1b/W1c 已有实现，Java 已持久绑定 Workspace，状态见下方补录快照。
>
> **Runtime Broker JDBC 补充（更新于 2026-09-25）：** [中文方案](managed-runtime-broker-jdbc.zh-CN.md) / [English](managed-runtime-broker-jdbc.md) 记录 Binding、Runtime Session 和 Tool Execution 三类 Repository 的四表切片。#12390/#12391/#12438/#12445 已依次合入 JDBC binding/session、内存 execution、Broker core 和第四表 JDBC；#12458 是关闭的平行实现。#12477/#12478 已合入 owner fence 与数据库时钟修复；#12522/#12552 已合入 attestation client 与本地进程采用。#12627 已合入加密 seed/handle 持久化与恢复 CAS 基础；Spring/Flyway 与 durable provisioner 已分别由 #12692/#12865 合入；多进程与部署故障保证仍须对应验收。

> **Hosted Harness 私有协议基础（2026-09-22）：** #12409 已合入 `HostedHarnessContract` 与 Express middleware：protocol v1、进程级 boot UUID、canonical capability digest，以及稳定 426/400/409 generation fence。该 PR 没有创建 Hosted profile、挂载 route、广告 capability 或接入 Java client；bearer authentication 与部署 capability canonicalization 仍由后续集成完成。
>
> **阶段 H 设计补充（2026-09-20）：** [扩展运行时设计](managed-agent-extension-runtime.md)统一 MCP、Hooks、Channels、自动化、子 Agent、后台 Shell 与 Monitor 的执行 owner、持久资源、任务投影、Runtime hold 和恢复语义。该文档补齐设计，不表示 Hosted Managed 已启用这些能力。
>
> 本次是文档对齐，不表示新阶段已实现或通过验收。此前 `JavaAgentProvider / M0～M8 / 首阶段 Java 统一 Session authority` 路线已[归档](managed-agent-java-hosted-runtime-history.md)，不再覆盖 HTML。源码中的接口差异、已有验证记录和未完成项见[实现对照](managed-agent-java-hosted-runtime.md#17-实现快照与待对齐项)。

> **W38 upstream PR 快照（更新于 2026-09-22）：** #12301 与 #12302 已合入上游，分别提供 Java Runtime 状态基础和 Managed Session v1 Transcript 基础。#12358 仍是 open draft architecture preview，当前 head `e666150153` 已修复私有 `v2/attest` 的 outer-route 404、增加穿过真实 gate 的回归测试，并为 E2E 注入临时 Broker 凭据加密密钥。该分支已有 reconcile/attest gate、同宿主进程接管与 Kubernetes adapter，但 route 仍是双清单，且跨 TS/Java conformance、真实集群、生产 MQ/Redis 和跨平台验收尚未完成；不能用预览实现覆盖本文 A～H 目标契约或宣布完整 Managed Agents 已交付。

> **W39 upstream PR 快照（更新于 2026-09-27）：** #12390/#12391/#12438/#12445 已合入 Broker/JDBC 基础，#12409/#12447/#12506/#12522 已合入私有协议与 attestation 基础，#12477/#12478 已合入正确性修复；#12458 为 closed 平行实现。#12552/#12627/#12630/#12637/#12654 已合入本地进程采用、持久 binding 恢复基础、v2 工具 wire contract、Java HTTP 方法和 Hosted Harness Java client；后续主干已挂载 worker 工具路由并扩展本地 provisioner，但跨 Broker 接管与生产 Hosted Managed 链路仍未验收。

> **W39–W41 实施快照（2026-10-09，主干 `55ee50d34e55`）：** #12671 挂载 worker 工具路由；#12691/#12692/#12693 合入 Hosted 基础、Spring/双链路 WebShell 与持久 journal；#12709/#12730/#12754/#12797 合入 Workspace 准入、context、私有执行与选择器，#12713/#12831/#12848 合入私有文本/文件/前台 Shell。#12865/#12869/#12977 合入持久本地 worker、可信 reboot 和人工审计恢复；#12920 是已合入的 docs-only 后置排期决定，M2/M4–M6 不由此实现。#12894/#13037 合入远程结果与公共投影；#13084/#13225/#13090/#13296 合入退休保护、默认关闭 collector、部署门禁与保护候选退避，#13087 closed 未合入。#13088/#13138/#13260 合入 W1a/W1b/W1c；#13135/#13194/#13354 合入 Session close、closed retention 和 ACTIVE 删除。#13289 仅为已合入的实验 CSI worker/ACK 基础。

> **W41/W42 归档快照（2026-10-19，主干 `79362c2ecc21`）：** W41 #13642 retention 已合入但仍须独立开启/cleanup release-proof 资格，#13526 累计 CSI proposal 仍 open。W42 完整创建集合 43 PR（37 merged/4 open/2 closed），既有能力保持；#14484 定义改策已 merged，10 月 18 日新增 #14526 单 run 取消与 #14531 Plan/附件 merged。#14290 搜索、#14487 私有 CSI 文件、#14523 回执完整恢复和 #14599 创建预热 open；#14141/#14174 closed 未合入，不据主干重叠代码改 merged。各 PR 保留创建周，见 [W39](../../weekly-report/2026-09-21_2026-09-27/README.md)、[W40](../../weekly-report/2026-09-28_2026-10-04/README.md)、[W41](../../weekly-report/2026-10-05_2026-10-11/README.md)、[W42](../../weekly-report/2026-10-12_2026-10-18/README.md)。

> **读取失败边界：** #12742 已合入准入后瞬时读取失败的结算保护，以原 sink 重试终态写入；只有再次结算失败才阻塞，不能把失败写入当成功。#12950 已合入托管文件路径拒绝的结果保全，保留拒绝原因和原调用结算，不把路径拒绝变成挂起执行。

> **W41 的 2026-10-13 历史 open diff：** #13526 `4088e2455c2c` 校验原批次/资源再消费结果，boot6 CUT/finalization、五分钟 retirement 屏障不证明 Pod/卷已释放；当前元数据 head 为 `1a6529b73c00`，本次未复核累计 diff，只核对已拆出切片，不承诺累计方案全部增量。#13642 旧 `5832d8824a31`/V69 观察保留在 W41，其当前已合入 head `75f118ac7504` 不因后续合入移到 W42。#13654 的 async 行为已在 canonical catalog 继承，FAILED collector 对象仍须 VERIFIED；旧 V68/V69 不是当前部署编号。

> **公开前台 Shell 最终实现：** #13674 区分默认关闭的 Shell opt-in 和 Workspace files 总准入，fresh sending 需 `foregroundShell=true`；最初仅 default/auto-edit，后续 #14323 已允许内置 bound Session 显式 yolo 及空闲切换，部署默认不变。Java create/load 抑制 child agents，Hosted 未附着 child orchestrator 时不接 message funnel，Connector 重验原有效策略/能力。其最初合入时公共 Shell 生命周期关闭；当前 #13931 已合入 L4 v2，但仍须全部 consumer 升级并显式开启精确 profile，不能以文件准入或 archive 操作推断物理关闭。不表示公开后台 Shell/Monitor 或 CSI 全能力已开放。

> **Parts 与验证基础（已合入）：** #13750 的 `hosted-harness-model.ts:runHostedHarnessTextTurn` 校验并复制完整模型 Parts，无工具分支不再只返回 text，thought-only 不算已回答；suppressOutput 仍抑制返回 Parts。#13763 的 `.github/workflows/qwen-triage.yml` 在不可信 PR checkout 前安装固定校验的 Java/Maven，PR 只恢复可信 Maven cache，随后无 token 准备 siblings；准备失败明确 Not covered。它们分别修复历史保全和 CI 覆盖基础，不证明完整冷恢复、Java 测试或 MySQL/OSS 门禁已通过。

> **W2/G3/CSI 当前实现：** merged #13760 在 [Workspace/cwd 双语方案](managed-agent-workspace-context.md)接通 OPERATOR capability、原 revision/幂等键持久意图与完成后摘要确认；#13761 仅保留关闭前观察。merged #13777 在[恢复与运维](managed-agent-recovery-operations.md)保存原模型请求、限定原生审批批次与 cleanup debt，精确追踪 prompt 与实际 Runtime Session owner，不泛化 Hooks/MCP/Shell 重放。merged #13772 固定 root descriptor，前后验证 mount/disk/dev/inode 并逐级 O_NOFOLLOW 解析 cwd，close join 借用/观察并聚合错误；挂载身份不保证内容不可变或公共 CSI 已开放。

> **私有 worker 与锁顺序（已合入）：** [#13899](../../weekly-report/2026-10-05_2026-10-11/implementations/pr-13899.md) v5 绑定原 input/grant/prepared history，排斥 prepare/execution 重叠，保留 backup；drain 仍 DRAINING/BLOCKED。closed [#13893](../../weekly-report/2026-10-05_2026-10-11/implementations/pr-13893.md) 的重叠 profile 仅作历史观察，主干来源为 #13899。[#13894](../../weekly-report/2026-10-05_2026-10-11/implementations/pr-13894.md) 核验持久 original Runtime 后 placement-first；普通/K1 锁序不替代私有 CSI 全链路接线。

> **周更 head 增量：** #13642 补 binding/generation execution lease 引用索引；#13654 将 Session recovery block 与原 writer/identity 冲突永久 fenced，但不因此证明对象损坏，未知读异常才保全 PENDING/bytes/charge 供重试。#13777 为长 wake ID 的 prepare/cleanup 保持原身份，封闭 resident recovery 与 close 竞态，图片引用快照不冷重发。#13899 增加 history 容量预拒绝、准备失败后原观察对账、部分写入/取消的文件回滚及 seal executor 准入；#13894 新增五种入口的真实 MySQL 锁竞争 IT。本次只核验代码/用例，没有执行源码、MySQL/OSS/CSI 或产品 E2E。

## 当前方案入口

cwd 准入/广告与原 initiator 的已合入行为见 [Workspace/cwd 最终实现](managed-agent-workspace-context.md#41-webshell-最终实现2026-10-12)；旧 V56/V63–V69 与 CSI branch V69–V72 仅为 legacy/历史迁移观察。W42 归档时 main canonical V1–V10（当前版本见上方 W43），V3 为 immutable Session-list keyset，V4/V5/V6 分别覆盖 Workspace 创建、模型和审批快照，V7 SSH、V8 Turn command operation、V9 原 Harness 索引、V10 Plan；#14185 改 V1/V3 为 epoch-ms/gmt 列。先验证 catalog，不沿旧清单升级 legacy 库；没有现存 DATETIME catalog 的版本化升级，不可 repair 历史后宣称兼容。

> **W42 增量：** [客户端](managed-agent-client-surfaces.md)记录已合入定义审批、Plan/附件和单 run 取消，搜索/私有 CSI 文件仍 open。[恢复](managed-agent-recovery-operations.md)与 [JDBC 双语](managed-runtime-broker-jdbc.zh-CN.md)区分已合入原资源行为、open 回执完整恢复与创建预热，不宣称完整 K2、idle/硬预算/keep-warm。[存储](managed-agent-storage-event-architecture.md)/[SDK](../sdk.md)同步 V1–V10、独立 Plan/原输入与双能力兼容边界；[完整结果](managed-agent-tool-result-artifacts.zh-CN.md)保留原停止/receipt 及展示边界。本次仅文档审计，前次 parser 保留原 revision；未运行源码、浏览器、MySQL/OSS/CSI/SSH/macOS 原生或部署门禁。

新增实现入口：[常驻设计 #14214](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14214.md)、[身份策略 #14254](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14254.md)、[actor roles 冲突标记清理 #14270](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14270.md)、[目录整合 #14277](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14277.md)、[Commons #14280](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14280.md)、[搜索 #14290](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14290.md)、[prompt #14306](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14306.md)、[文本/Range #14307](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14307.md)、[首页与模型 #14316](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14316.md)、[SSH #14318](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14318.md)。文档标记清理不增加 ACL 能力，open 条目不能扩写成已上线。

10 月 16 日新增：[静态扩展 #14319](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14319.md)、[审批切换 #14323](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14323.md)、[共享 owner #14339](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14339.md)、[常驻文件 #14340](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14340.md)、[扩展验收 #14357](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14357.md)、[发布与后台关闭 #14364](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14364.md)、[存储接口 #14370](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14370.md)、[取消恢复 #14377](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14377.md)。取消恢复已合入，但不把 HTTP 接受、租约过期或普通 history 当成物理停止/原生 receipt。

10 月 17 日新增：[目录与进度 #14405](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14405.md)、[公开常驻 #14435](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14435.md)、[输出提示 #14436](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14436.md)、[macOS 身份 #14442](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14442.md) 与后续 [保存定义审批 #14484](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14484.md) 均 merged。

10 月 18 日新增：[私有 CSI 文件 #14487](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14487.md)、[回执完整恢复 #14523](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14523.md)、[创建预热 #14599](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14599.md) open；[单 run 取消 #14526](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14526.md) 与 [Plan/内联附件 #14531](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14531.md) merged。stacked diff 的规模不代表独立 main 增量。

v1.11 增加[完整工具结果与持久产物](managed-agent-tool-result-artifacts.zh-CN.md)及 [HTML 图解](managed-agent-dual-path-architecture.html#tool-results)，明确现有本地保存与待实现的 Hosted 交付、读取、展示边界。v1.12 细化[创建时选择 Workspace](managed-agent-workspace-context.md#3-创建与请求路由w0)，OpenAPI 升至 v1.12。v1.13 细化[Runtime 身份核验与就绪门禁](managed-runtime-attestation.zh-CN.md)，不改变公共 OpenAPI；既有目标 DDL 不变，完整工具结果新增接口仍需在 O1～O4 实现前纳入类型和契约测试。

先读 [HTML 双链路技术方案](managed-agent-dual-path-architecture.html)，再读对应的 [Markdown 技术方案](managed-agent-java-hosted-runtime.md)。[首版运行契约](managed-agent-first-runtime.md)固定最小范围，v1.4 新增[普通工具接线设计](managed-agent-ordinary-tools-integration.md)，补齐 Bundle/Session、调用阶段、资源交付及回收续轮；v1.5 固定公共 API、qwen Session Authority、JSONL 和 Runtime Broker 共用同一个 RFC UUID `sessionId`；v1.6 冻结事件接受、SSE、存储、API Schema、多实例通知与恢复边界；v1.7 统一阶段 H 的扩展运行模型；v1.8 同步 SQL 物化实现快照与 Runtime Broker JDBC Repository 边界；v1.9 补齐 Workspace 与 Session cwd 的 W0/W1/W2 设计；v1.10 收敛七项审查接缝。原 v1.2 可从 Git 提交 `479432d`、v1.3 可从 `7e96cb2` 追溯。

| 文档层级 | 用途 | 冲突处理 |
| --- | --- | --- |
| HTML v1.13 | 决定组件职责、部署、目标协议、状态、公共 API、Workspace 选择、Runtime 身份核验、完整工具结果、扩展运行时、持久化实现边界和 A～H 阶段 | 作为当前架构基准 |
| Markdown 双链路方案 | 将 HTML 转为可检索的契约、时序、实施门槛及实现差异 | 与 HTML 同步，不用源码现状反向改写目标 |
| Session/Harness/Runtime 专项 | 细化 owner、存储、权限、工具、checkpoint、取消、恢复及兼容 | 按 A～H 映射；不能提前宣布 G 的完整外置/接管已完成 |
| P/D/R/F 历史阶段与验收记录 | 追溯实验、局部能力、失败和测试环境 | 保留原日期与范围，不作为另一套当前实施顺序 |

## 首版运行范围

首版验证采用单 Java + qwen Sidecar、预发布静态 Bundle、Session 独占 Runtime，复用现有产品 SSE/历史。Hosted 请求必须由可信入口从已认证身份注入 `X-Qwen-Tenant-Id`，所有资源按 `(tenantId, resourceId)` 校验；终端用户身份系统、配额与跨租户故障验收在生产开放前完成，不阻塞单实例运行烟测。

首版只支持普通工具，以 Read、Write、Edit 和前台 Shell 为最小验收集；自动记忆、子 Agent、后台 Shell 暂不涉及。复用现有配置与 Bundle 工具目录表达范围，普通工具所需的审批、结果/文件历史保存和取消清理仍是必需项。

- 五项必需：qwen 持久受理后 ACK 与原请求幂等、Broker 完整调用/查询、固定 Bundle、Session 归属与持久存储、Runtime 有界创建/取消/释放。
- 条件必需：已开放工具需要的审批必须可用；跨 Session 共享 Runtime 开启前完成独立配置/权限/gate/释放验收。
- 多 Java 副本启用前完成原 owner 路由与跨副本 provision 去重；单实例验证不证明分布式能力。
- D 的独立公共 Item/eventSequence 投影、G 的共享 Authority/自动接管和 H 的完整扩展可后置；首版按[运行验收 M01～M10](managed-agent-first-runtime.md#8-首版验收与阶段关系)交付。

多 Workspace 接入与 H 阶段扩展前先交付 [W0 持久 Workspace 绑定](managed-agent-workspace-context.md#8-实施顺序与验收)；W1 随恢复阶段验收，W2 目录切换不阻塞固定 cwd 的最小闭环。它们细化 A/B/C/D/G/H 的依赖，不替代原阶段编号。

普通工具还须完成[补充验收 S01～S08](managed-agent-ordinary-tools-integration.md#9-补充验收与实施顺序)：真实 Edit 审批、Shell 大输出持久交付、文件历史提交、Runtime 干净回收后同 Session 继续下一轮，并覆盖 ACK 丢失、取消及存储故障。

## 1. 架构与职责

```text
托管：前端 -> Java Product API -> qwen serve Session/Prompt/SSE
                                  ├── Legacy -> qwen --acp -> 原 Workspace
                                  └── Managed -> 进程内 TS Harness -> Model
                                                    └── Java 内嵌 Broker -> Tool Runtime

本地：qwen serve -> Legacy / Local Managed -> 本地或 Auto Local Runtime
```

- Java 负责产品鉴权、租户、配额、Session 后端路由、公共资源/事件投影、RuntimeBinding 和 Execution Ledger。
- qwen serve 负责统一 Session/Prompt/Load/Resume/SSE、执行引擎选择、固定 owner 和客户端兼容。
- Managed Harness 负责唯一完整模型循环、Context、压缩、工具编排与 Approval；不以 Java 重写 Agent。
- Tool Runtime 负责 Workspace、文件、Shell、Git、搜索、MCP、Artifact 和物理取消，不接收用户 Prompt 或模型凭据。
- 执行 Transcript/checkpoint 的权威与 Java 公共投影分开；阶段 G 才外置权威事件与 checkpoint、完成可替换 Harness 和取消实例粘性。

首次 Prompt 由 Java 并行转发 Harness 与启动/复用 Runtime。无 Tool 直接完成；有 Tool 才在同一 Turn 内等待 Runtime ready，随后继续原模型上下文。不是先临时回答再迁移到 Pod。

## 2. 双链路与部署

四种 Profile 为 Local Legacy、Local Managed、Hosted Managed、Hosted Legacy。本地 Managed 使用 Auto Local Runtime；Hosted Managed 第一阶段采用 Java Pod + qwen serve Sidecar，Broker 与 Java 同进程，Tool Runtime 为按需 Pod/Process。第一阶段不建设独立 Harness Worker Pool。

新 Session 仅在用途、可信 cwd、扩展依赖和协议版本均兼容时选择 Managed。已有 Legacy、兼容性未知、依赖未迁移 MCP/Hooks/Channels，以及 Channel/Scheduled Task/Standalone/Worktree/Branch 首阶段保留 Legacy。创建时持久化 executionEngine，运行中不切换；Managed 失败不调用 Legacy 重跑。

Legacy 续接须创建新 Managed Session ID 并记录 migratedFrom。完整历史转换后续再核验 writer 封存、压缩/Tool Result 和能力兼容，不能原地热切换。

## 3. 协议与恢复

| 边界 | HTML 目标契约 |
| --- | --- |
| 浏览器 → Java | 产品 `/sessions`、Prompt、Cancel、Events；不直连 Harness/Runtime |
| Java → qwen serve | 复用 `/session`、Prompt、Cancel、Resume、`/events` 等 daemon 契约 |
| Harness → Java Broker | `JavaBrokerManagedRuntimeProvider` 调用 prepare/manifest/execute/cancel/release，并使用原 execution 查询、control 与持久结果 ack；见[目标方法表](managed-agent-first-runtime.md#3-broker-到-runtime-的最小协议) |
| Java → Runtime | `/healthz`、`/v1/prepare`、manifest、executions/query/events/cancel、release；HTTP 与 SSE 均由 Java 发起 |
| 公共 Agent API | 阶段 D 在 Java 提供 Agent/Session/Event/Turn/Item；Session UUID 直接贯穿 qwen/Harness/JSONL/Broker，其余公共 ID 与内部 attachment、进程和 Runtime ID 解耦 |

上表是目标接口。现有代码使用 `/internal/runtime-broker/v1/*` 等路径，必须按[接口差异表](managed-agent-java-hosted-runtime.md#17-实现快照与待对齐项)适配和验收后才称为对齐。

稳定 executionCallId 用于查询原调用与幂等；started 后失联且无法证明终态时进入 recovery_blocked，禁止换 Runtime 重放。取消 ACK 不证明工具或进程树已停止；有未决副作用或未转存 Artifact 唯一副本时不能释放资源。

首版复用现有 SSE 与正式历史查询；D 开放的公共事件使用 eventSequence / Last-Event-ID，Items/Turns 从权威记录投影，届时补齐原子提交/重建契约。旧实验 `/managed/sessions*` 不升级为公共 API，待 Java 覆盖 admission、事件、查询和幂等后退役；普通 `/session + executionEngines` 保留。

## 4. A～H 实施顺序

A～H 表示能力阶段，完整 D 不阻塞 E 的现有产品 API 首版闭环；A/B/C/E 联合 F 的必要验收先交付，D/G/H 按各自门槛扩展。

| 阶段 | 做什么 | 怎么做 |
| --- | --- | --- |
| A | 冻结协议和基线 | 资源/状态/trace identity，TTFT、Pod 启动和前三轮 Tool 分布 |
| B | 双引擎正式接线 | 同 Bridge 的 Legacy/Managed、持久 owner、兼容 selector、指定流量 |
| C | Java 内嵌 Runtime Broker | Binding、Execution Ledger、租约和 Java→Runtime HTTP/SSE，不单独部署 |
| D | Public Agent API MVP | Agent/Session/Event/Turn/Item、AgentBundle revision、公共投影、实验 API 退役 |
| E | Hosted Harness | Java Pod + qwen serve Sidecar；推理/provisioning 并行；禁止本地 Tool fallback |
| F | 可靠性与故障注入 | ACK/SSE/started 断线、三端崩溃、Cancel 竞争、Artifact 失败 |
| G | Session Authority 外置 | 共享事件/checkpoint、可替换 Harness、activation epoch/fencing、取消粘性 |
| H | 扩大 Managed 范围 | 先建立共用领域账本/任务投影，再迁移 MCP、Hooks、后台 Shell/Monitor、child/workflow/team、Channels、Automation；Media、Worktree 和历史操作沿专项验收 |

完整完成门槛见[实施与验收](managed-agent-java-hosted-runtime.md#15-ah-实施顺序)。P0～P9a、D1～D5、R1～R5/F1～F8 只作历史切片索引；C01～C18 继续覆盖完整能力面，并映射至 A～H。

## 5. 专项技术文档

| 专项 | 如何使用 |
| --- | --- |
| [普通工具首版接线](managed-agent-ordinary-tools-integration.md) | 源码调研依据、Bundle/Session 字段、完整 Broker 操作、bytes 交付、持久挂载/回收续轮与 S01～S08 |
| [全量能力覆盖 C01～C18](managed-agent-full-design.md) | A～H 对应、能力范围和专项验收索引 |
| [Session / Harness / Runtime](managed-agent-session-harness-runtime.md) | 三层职责、单一执行权威、checkpoint 与阶段 G 接管 |
| [执行引擎选择与持久化](managed-session-execution-engine.md) | 阶段 B 的 selector、同 Bridge 双引擎、sticky owner |
| [Session 存储](managed-agent-session-storage.md) | 本地权威日志、writer、公共投影与共享存储的边界 |
| [Java 存储、事件与恢复](managed-agent-storage-event-architecture.md) | `AgentStateStore`、事件批次、提交后 SSE、SQL/MQ/物化边界、MySQL/PostgreSQL 与恢复阶段 |
| [Runtime Broker JDBC 持久化](managed-runtime-broker-jdbc.zh-CN.md) / [English](managed-runtime-broker-jdbc.md) | Binding/Session/Execution Repository、四表 schema、CAS/租约 fencing、H2/真实 MySQL 验证与 Spring 接线边界 |
| [Runtime 身份核验与就绪门禁](managed-runtime-attestation.zh-CN.md) / [English](managed-runtime-attestation.md) | reconcile + attest + CAS + 本地 gate、route 单源、失败分类、跨 TS/Java 契约门禁与部署身份 |
| [Harness 拉模型调度](managed-agent-harness-pull-scheduling.zh-CN.md) / [English](managed-agent-harness-pull-scheduling.md) | 无状态、可弹性扩缩的 Harness 调度：现状（Java 按 placement 路由、释放与回收已合入、分配不看容量）、运行中 Turn 的两个 owner、Claude Managed Agents 参考、Java 路由推模型（中间形态）与拉模型（终态）对比、拉模型为终态的理由、B 不需要注册表、用 MQ 做传输的取舍、事件上报（P4）与迁移计划；提案，未提交上游 |
| [Java 控制面多实例部署](managed-agent-java-multi-instance.zh-CN.md) / [English](managed-agent-java-multi-instance.md) | 多个 Java 实例挂在轮询负载均衡后、external runner：现状阻碍、进程内状态只做缓存、终端 ticket 入 SQL、跨实例 SSE 水位通知、数据库时钟租约、Broker 缺失即接管与 M1～M5；提案，未提交上游 |
| [组件依赖与升级兼容](managed-agent-upgrade-compatibility.md) / [English](managed-agent-upgrade-compatibility.en.md) | MySQL、Java、Harness、External worker、provider、WebShell 的依赖关系，升级影响、兼容规则、发版与回滚顺序、共享 worker 替换条件和已知缺口；分析文档，含本地 worker 与表结构验证 |
| [Public API 与 WebShell 契约](managed-agent-api-contract.md) / [OpenAPI](managed-agent-public-api.openapi.yaml) | 统一公共/WebShell 路由、DTO、错误、幂等、分页、SSE 与租户范围 |
| [MySQL v1.10 目标增量结构](managed-agent-storage-schema.mysql.sql) | 真实 V1/V2 后新增 Batch/Delivery/Receipt/immutable Snapshot/Owner，保留已有 Item/Part 与每 Session 进度 |
| [Session 兼容](managed-agent-session-compatibility.md) / [方法映射](managed-agent-session-method-map.md) | 复用 daemon 契约及原调用者审计 |
| [完整 Harness](managed-agent-harness.md) | TS Agent 装配、逻辑 handle、安全点与恢复范围 |
| [私有协议](managed-agent-control-protocol.md) | Java/daemon/Broker/Runtime 边界、fencing、原调用恢复 |
| [coordinator](managed-agent-coordinator.md) | daemon 执行协调与 Java Broker 资源协调的职责 |
| [客户端与事件](managed-agent-client-surfaces.md) | 产品 REST/SSE、公共投影与内部游标映射 |
| [恢复与运行](managed-agent-recovery-operations.md) | F/G 故障、物理回执、平台和容量验收 |
| [Runtime invocation v2](managed-agent-runtime-invocations.md) | 复用工具身份、权限、执行回执和取消语义 |
| [配置与扩展](managed-agent-config-extensions.md) | AgentBundle、MCP/Skills/Hooks 版本和执行归属 |
| [扩展运行时](managed-agent-extension-runtime.md) | MCP、Hooks、Channels、自动化、子 Agent、后台 Shell 与 Monitor 的共同状态机、任务投影、恢复和 H0～H6 顺序 |
| [全部工具与文件历史](managed-agent-tools-history.md) | 工具族、Artifact、备份、撤销、迁移 |
| [完整工具结果与持久产物](managed-agent-tool-result-artifacts.zh-CN.md) / [English](managed-agent-tool-result-artifacts.md) | v1.11 调研与拟议契约：裁剪前捕获、不可变分段、receipt ACK、三种结果表示、range/下载、WebShell 与引用保留；Shell O1/O2、O3 投影及 O4 保护/collector/门禁已合入；其它工具与部署验收仍按目标契约推进 |
| [子作用域](managed-agent-child-scopes.md) / [自动任务](managed-agent-automation.md) | 扩展范围的持久准入、调度、交付与父子关系 |
| [搜索](managed-agent-search-tools.md) / [Grep](managed-agent-grep-tools.md) / [Notebook](managed-agent-notebook-tools.md) / [媒体](managed-agent-media.md) | 局部工具能力与有限验收，不能外推全部阶段完成 |

## 6. 历史设计与证据

历史生产源码锚点为 [a836081466](https://github.com/doudouOUC/qwen-code/commit/a8360814668b3dfdff72ad3d99cbcaf26dd009a9)，历史文档提交为 [32543e5273](https://github.com/doudouOUC/qwen-code/commit/32543e527348bc5400641267933d3da9d5f0313b)。它们不代表 QwenLM/qwen-code main 已具备相同能力，也不作为本次 HTML 对齐的完整实现证明。

| 阶段 / 记录 | 内容 |
| --- | --- |
| [P0](managed-agent-runtime-p0.md) / [P1](managed-agent-activation-p1.md) / [P2](managed-agent-prompt-admission-p2.md) | Runtime、activation/lease、Prompt admission |
| [P3](managed-agent-live-prompt-p3.md) / [P4](managed-agent-gateway-bootstrap-p4.md) / [P5](managed-agent-multi-turn-p5.md) | live Prompt、已淘汰的非权威 bootstrap、多轮绑定 |
| [P6](managed-agent-tool-runtime-p6.md) / [P7](managed-agent-eager-authoritative-p7.md) / [P8](managed-agent-remote-runtime-p8.md) | Tool-only、权威模型立即开始、远程协议 |
| [P8 会话展示](managed-agent-session-surfaces.md) / [P9a](managed-agent-local-runtime-activation-p9a.md) | 实验 Managed UI、Local Managed 的激活与生命周期证据 |
| [daemon 总方案](managed-agent-daemon-default.md) / [R1～R5 计划](managed-agent-daemon-default-plan.md) | B/G/H 可复用的能力与接缝；阶段顺序以 A～H 为准 |
| [daemon 历史调查](managed-agent-daemon-default-history.md) | 原有调查、失败和验收全文 |
| [原 README](managed-agent-readme-history.md) | P0～P9a 摘要、实验命令、数据与测试限制 |
| [原 Java 产品方案](managed-agent-java-hosted-runtime-history.md) | 已替换的 M0～M8/Provider 路线及当时的实现记录 |

HTML 当前修订作为方案基准；已有代码、定向测试、本地进程 E2E、真实产品 E2E 和生产灰度分别记录。本次未重跑历史测试，后续按目标契约逐项补齐证据。
