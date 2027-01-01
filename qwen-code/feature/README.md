# qwen-code feature 技术方案

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

导入Java编排/private回调、External Rules固定、wake模型receipt与child等待时load先应答现已合入；公开导入API也已合入，UI仍open。新wake修复区分永久输入丢失与临时读取故障。共享External进程及本地/SSH Rules导入仅候选，不能重复算作已交付。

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

12月31日新增27个本人PR（21 merged/6 open），W53累计67个（60 merged/6 open/1 closed）。委派工具与后续Session跟进、目录reasoning、Java宿主直选、Skill禁用、External后台与UI控件已合；三个导入切片、Rules、wake模型和load/child-wait仍open，堆叠diff不作重复上线声明。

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

12月30日新增19个本人PR：16 merged、2 open、1 closed；W53累计40个，37 merged、2 open、1 closed。主干新增委派记录契约、父Turn模型继承修复、host instructions和V18至V21；开放候选分别是委派派发/relay与V22，关闭的宿主选模型设计不作为能力。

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

12月29日新建5个本人PR，4 merged/1 open；W53累计21个，20 merged/1 open。Shell环境已由候选转为最终实现；恢复阻塞事件、发布Agent初始目录模型和有证明的Worker迁移已合；跨Workspace委派仍只有open设计。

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

W53按12月28日创建窗口新增16个本人PR，15 merged / 1 open。平台包、动态模型目录、批量工具详情与结构化问题开关已合；Shell环境变量仍仅候选。设计、测试夹具和运行时实现分开，不把合入当实测。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22771](https://github.com/QwenLM/qwen-code/pull/22771)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22771|PR #22771]]。
- [#22773](https://github.com/QwenLM/qwen-code/pull/22773)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22773|PR #22773]]。
- [#22780](https://github.com/QwenLM/qwen-code/pull/22780)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22780|PR #22780]]。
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

独立按北京时间12月21日至27日创建周重新分页1000候选并过滤，集合仍127个本人PR：124 merged / 1 open / 2 closed，124个merge commit均可证明在当前main。四个原候选已合，只有Session导入持久化仍open；关闭方案仅留历史，不计为实现。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22497](https://github.com/QwenLM/qwen-code/pull/22497)（open）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22497|PR #22497]]。
- [#22656](https://github.com/QwenLM/qwen-code/pull/22656)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22656|PR #22656]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。
- [#22748](https://github.com/QwenLM/qwen-code/pull/22748)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22748|PR #22748]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

新增14个，10 merged/4 open。Hook/MCP问答、stopped writer与截断回复恢复由候选转为已合；工具结果引用在实时复核时也已合入。版本PR关闭且最终diff为空。主干补Shell group残留清理、工具未答复观察、初始未claim恢复及claim撤销；Plan、手动压缩、后续未claim和私网Hooks仍各自候选。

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
- [#22656](https://github.com/QwenLM/qwen-code/pull/22656)（merged）：main的导出JS变化让固定byte baseline落后，预算门禁需要和当前构建输入对齐。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22656|PR #22656]]。
- [#22659](https://github.com/QwenLM/qwen-code/pull/22659)（merged）：无未结input但旧writer已停止的resident拒绝新prompt，控制面仍以为attachment存在而不能冷开新writer。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22659|PR #22659]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（open）：手动压缩只接受resident ACTIVE head，正常空闲SEALED/released Session被拒绝，重建attachment又可能误重提已执行压缩。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（open）：Plan准入按是否有Hook/MCP整体排除，配置owner空闲仍阻止政策修改；Hook allow不能替代用户批准退出Plan。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（open）：已有历史的Session末次Turn容量不足未提交时，恢复只看最后SQL终态，找不到Harness可能仍持有的前一input。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22713](https://github.com/QwenLM/qwen-code/pull/22713)（merged）：Shell会停止原group内输出holder，旧故障fixture不再产生预期未知结果。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22713|PR #22713]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（open）：Hosted Worker未把已有HTTP Hook私网策略传给HookRunner，部署方无法显式允许内网回调。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。
- [#22730](https://github.com/QwenLM/qwen-code/pull/22730)（merged）：Hosted截断工具响应提示本地输出文件不可靠，模型需从当前Session已提交结果中按页重读完整文本。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22730|PR #22730]]。
- [#22748](https://github.com/QwenLM/qwen-code/pull/22748)（merged）：Usage & Time不可用提示沿tokenUsage键被transcript-stubbed，导出/消息bundle得不到正确文案。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22748|PR #22748]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22478](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)、[#22479](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22479.md)、[#22482](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22482.md)、[#22485](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22485.md)、[#22488](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22488.md)、[#22492](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22492.md)、[#22493](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22493.md)、[#22494](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22494.md)、[#22495](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22495.md)、[#22497](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22497.md)、[#22515](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22515.md)、[#22519](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22519.md)、[#22520](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22520.md)、[#22542](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22542.md)、[#22546](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22546.md)。

新增14个个人PR，9 merged/5 open；原等待Action drain已合入且默认关闭。main保留durable保存回复、工具claim等待与恢复630秒剩余预算，Chart暴露两类时限；workflows可随包导入但从不执行。导入SQL基础、问答/截断恢复等仍各自open，不作组合交付。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22303](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)、[#22342](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22342.md)、[#22345](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22345.md)、[#22346](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22346.md)、[#22347](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22347.md)、[#22348](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22348.md)、[#22354](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22354.md)、[#22360](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22360.md)、[#22361](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22361.md)、[#22362](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22362.md)、[#22366](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22366.md)、[#22367](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22367.md)、[#22375](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22375.md)、[#22384](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22384.md)、[#22388](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22388.md)、[#22391](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22391.md)、[#22404](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22404.md)、[#22406](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22406.md)、[#22409](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22409.md)、[#22414](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22414.md)、[#22426](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22426.md)、[#22428](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22428.md)、[#22436](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22436.md)、[#22440](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22440.md)、[#22445](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22445.md)、[#22450](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22450.md)、[#22454](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22454.md)、[#22478](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)。

新增27个，26 merged/1 open；Core JSONL引擎与shared External未知调用fence由候选转为已合。主干补Hook取消/原工具续跑、步骤边界handover、实际usage与私有Harness JSONL worker；单批poll回退32。等待Action drain仍open，导入缺Java服务编排，不作组合端到端承诺。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## External恢复、Drain交接与历史读优化，2026-12-25

北京时间12-24新增16个本人PR；W52累计72个，69 merged / 2 open / 1 closed，对照main `dbc335a20804`。69个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21694](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21696](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)、[#21991](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#21999](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21999.md)、[#22001](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22003](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22010](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22011](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22017](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22018](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22027](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22063](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22069](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22072](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22091](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22091.md)、[#22095](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22096](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22103](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22104](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22106](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22140](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)、[#22165](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22165.md)、[#22185](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22185.md)、[#22194](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22194.md)、[#22202](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22202.md)、[#22210](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22210.md)、[#22213](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22213.md)、[#22249](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22249.md)、[#22252](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22252.md)、[#22257](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22257.md)、[#22258](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22258.md)、[#22260](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22260.md)、[#22264](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22264.md)、[#22266](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22266.md)、[#22268](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22268.md)、[#22273](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22273.md)、[#22303](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)。

新增16个本人PR，15 merged/1 open。主干补External原绑定重装、审批中未启动证明、空闲Hook/MCP交接和退出claim窗口；历史读取改outline/缓存防抖，saved模型历史可引用原message ID。分层指令V11已合；JSONL Core引擎和shared External未知调用fence仍各自open，不是组合交付。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 数据库时钟、流式降载与常驻事件，2026-12-24

北京时间12-23新增27个本人PR；W52累计56个，53 merged / 2 open / 1 closed，对照main `b9013c266de4`。53个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21694](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21696](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)、[#21991](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21991.md)、[#21999](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21999.md)、[#22001](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22001.md)、[#22003](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22010](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22010.md)、[#22011](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22017](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22017.md)、[#22018](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22027](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22027.md)、[#22044](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22044.md)、[#22047](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22047.md)、[#22053](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22053.md)、[#22063](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22069](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22072](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22072.md)、[#22074](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22074.md)、[#22089](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22089.md)、[#22091](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22091.md)、[#22095](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22096](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22103](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22104](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22106](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22106.md)、[#22124](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22140](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)。

新增27个本人PR，25 merged/2 open；主干包含tenant轮次、续租/后台DB clock、并行relay及续租、流式读取/解码合并、首次模型启动恢复、resident事件压缩和旧Java→Harness SSE删除。JSONL只有Core引擎候选，分层Workspace指令及V11也仍open，各自head独立，不视为组合发布。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21693](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21694](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21696](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21806](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21806.md)、[#21841](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21858](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21872](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21888](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21888.md)、[#21891](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21897](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21897.md)、[#21899](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21899.md)、[#21904](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21912](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#21913](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21913.md)、[#21935](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21935.md)、[#21937](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)、[#21971](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21971.md)。

新增17个本人PR，16 merged/1 closed；三个先前候选均已合入。当前重点是合批未知结果/续租边界、OSS投影准备与GC、只读消费回执、外部发布Agent审批、Session推理强度、权限预算及V8–V10。关闭的队列回执方案单列历史，不把同路由视为该PR已合入。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Journal合批、writer再准入与可选诊断候选，2026-12-22

北京时间12-21新增12个本人PR，归W52；9 merged / 3 open / 0 closed，对照main `932f68e11bf2`。9个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变各PR原始范围和创建周。

[#21693](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21693.md)、[#21694](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21696](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21696.md)、[#21702](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21724](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21731](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21731.md)、[#21737](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21737.md)、[#21738](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21764](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21764.md)、[#21800](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)。

12个本人PR，9 merged/3 open；合批提交、writer再准入省tenant guard、公开Turn/dispatch省读和async Hook答复门禁已合。schema未来兼容、诊断持久化开关、公开投影OSS/GC仍候选，各自固定head，不视为组合发布。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 压缩历史投影、诊断写入与大消息候选，2026-12-21

北京时间12-20新增10个本人PR，8 merged / 2 open；W51累计77 merged / 2 open / 0 closed，对照main `9d26a8cc75d1`。77个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20554](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20668](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#21287](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21335](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21335.md)、[#21475](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)、[#21492](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21492.md)、[#21504](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21504.md)、[#21505](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21505.md)、[#21507](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21507.md)、[#21508](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21508.md)、[#21516](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21516.md)、[#21530](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21530.md)、[#21544](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21544.md)、[#21545](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21545.md)、[#21562](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21562.md)、[#21563](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21563.md)。

当天10个本人PR，8 merged/2 open；W51累计77 merged/2 open。模型历史跳过、手动压缩noop、统计校验/Buffer缓存和阶段计时写入已合；历史接流与OSS消息外置仍候选。JSONL项只有设计，未交付导入路由或1GiB验收。此前Hook exit2及日期优化以原head合入。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20554](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20668](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#21079](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21287](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)、[#21312](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21312.md)、[#21313](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21313.md)、[#21317](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21317.md)、[#21335](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21335.md)、[#21342](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21342.md)、[#21475](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)、[#21492](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21492.md)。

本日7个本人PR，5 merged/2 open；W51累计67 merged/2 open，所有67个merge均在main。CHECK缺失放行已合，窗口探针缓存、同prompt claim重试和Hosted本地工具跳过已合；空stderr exit2阻断及日期格式化仍候选。guidance只新增debug观测，不冒充性能验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## guard锁序、分组Hooks与JDBC最终范围，2026-12-19

北京时间12-18新增7个本人PR，6 merged / 1 open；W51累计61 merged / 1 open / 0 closed，对照main `a13497a89386`。61个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20392](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20544](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20554](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20668](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20856](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20874](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20934](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#21030](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21030.md)、[#21079](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21148](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21148.md)、[#21160](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21160.md)、[#21182](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21182.md)、[#21245](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21245.md)、[#21259](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21259.md)、[#21270](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21270.md)、[#21287](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)。

本日7个本人PR，6 merged/1 open；W51累计61 merged/1 open。原Hook计时、JDBC tracing和OAuth测试候选均已合。main已具guard/root先锁后建、id主键及自然升序domain，分组sequential Hooks已落地；缺失CHECK放行仍open。当前V1–V6共63表，发布前后续改V1并重pin、重建旧开发库。无产品/性能验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 元数据快读、事件锁域与分支迁移，2026-12-18

北京时间12-17新增8个本人PR，7 merged / 1 open；W51累计52 merged / 3 open / 0 closed，对照main `a644f4695a81`。merged中50个在main，2个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20934](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#20953](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)、[#20960](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20960.md)、[#20967](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20967.md)、[#21030](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21030.md)、[#21064](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21064.md)、[#21069](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21069.md)、[#21079](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21081](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21081.md)、[#21148](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21148.md)。

本日8个本人PR，7 merged/1 open；W51累计52 merged/3 open。52个merged中50个merge commit在main，20856及21079仅dev/managed-agent。main交付ACP元数据快读、事务缩减、writer避免重复插入、工具发布RC/并发重放和普通ingest锁域缩减。20953侧查询/client-files也已合；20934 tick/JDBC追踪扩展仍open，21148仅OAuth测试候选。无产品或性能验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## seal预算、游标推送与锁优化候选，2026-12-17

北京时间12-16新增10个本人PR，7 merged / 3 open；W51累计44 merged / 3 open / 0 closed，对照main `609b4b916fda`。merged中43个在main，1个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20544](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20554](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20668](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20703](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20842](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20842.md)、[#20844](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20844.md)、[#20854](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20854.md)、[#20856](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20863](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20863.md)、[#20874](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20889](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20889.md)、[#20927](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20927.md)、[#20934](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#20953](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)。

本日10个本人PR为7 merged/3 open，W51累计44 merged/3 open。main已合seal镜像预算、cursor-only延后、dispatch与只读锁精简；async Hook提前应答只合dev/managed-agent，44个merged中43个在main。cgroup阶段计时、10ms tick/JDBC tracing、side-query/client-files候选分别按各自head观察。设计、fixture和实现分开，无本轮产品验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 恢复镜像、流式收尾与Boot验收边界，2026-12-16

北京时间12-15新增14个本人PR均merged，W51累计37 merged / 0 open / 0 closed；对照main `cab776b00ca8`。本节替代旧日期重叠现状，保留原PR范围；四个原候选已合，历史候选措辞只记录旧快照。

[#20544](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20554](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20567](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20567.md)、[#20569](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20569.md)、[#20578](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20578.md)、[#20580](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20580.md)、[#20582](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20582.md)、[#20632](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20632.md)、[#20643](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20643.md)、[#20647](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20647.md)、[#20649](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20649.md)、[#20668](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20681](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20681.md)、[#20688](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20688.md)、[#20690](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20690.md)、[#20703](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20724](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20724.md)。

W51当前37个本人PR均merged；四个原候选均已合，Trace最终diff扩至83文件。本日14项分别包括生产改动、测试/CI和设计记录，不能用统一“验收完成”概括。恢复镜像默认关闭，Stop草稿可撤回，Thought只走临时通道，final output快路有Hook/tool门槛；schema现行V1冻结规则单独校准。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20386](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20386.md)、[#20387](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20387.md)、[#20388](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20388.md)、[#20390](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20390.md)、[#20392](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20392.md)、[#20393](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20393.md)、[#20423](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20423.md)、[#20467](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20467.md)、[#20471](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20471.md)、[#20477](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20477.md)、[#20479](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20479.md)、[#20485](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20485.md)、[#20486](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20486.md)、[#20490](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20490.md)、[#20491](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20491.md)、[#20492](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20492.md)、[#20514](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20514.md)、[#20535](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20535.md)、[#20536](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20536.md)、[#20544](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20554](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20554.md)、[#20567](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20567.md)、[#20569](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20569.md)。

W51首日范围按createdAt为23个：19 merged、4 open。boot存活已由设计推进为三个分层实现和驻留清理，不能再沿用旧日期“仅设计”的现状。MQ分片/内存重试、ACP前端与工具详情已合；追踪加固、phase计时、commit摘要和自动任务重试仍候选。通用Core快路及CI不冒充Managed运行时能力。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## W50独立周更复核，2026-12-14

北京时间12-14周一上午独立复核12-07至12-13完整创建周：99个 @doudouOUC PR，98 merged / 0 open / 1 closed；main `87934284a4e4`。本节替代较早日期的重叠现状，保留原始PR范围和历史正文。

[#19391](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19647](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#20231](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20274](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20283](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20303](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)。

完整创建周复核仍为99个本人PR，状态和规模与凌晨日更一致；97个merge commit为main祖先，20233先合P2-b分支，其ticket/桥接/认证处理实现已随20208进入main并逐文件核对。19647关闭未合入；boot lease三项仅设计，不因merged措辞变为运行时实现。仅补最新main演进，不增列周外PR。

本次只复核完整PR inventories/diff、固定heads及最新main并执行文档/源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、浏览器、provider或性能验收。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19391](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19959](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#20202](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20202.md)、[#20206](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20206.md)、[#20208](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20208.md)、[#20223](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)、[#20230](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20230.md)、[#20231](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20268](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20268.md)、[#20274](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20276](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20276.md)、[#20283](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20285](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20285.md)、[#20303](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)、[#20306](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20306.md)、[#20315](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20315.md)。

12-13新增15个本人PR均merged，覆盖ACP P2-b/P2-c、通用工具saved details、holder定向唤醒、空闲扫描/物化与Core模型流优化。boot lease的三项是同一中英提案及修订，虽merged但没有生产实现；统计按各PR最终diff累加，不扣叠加重合。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19559](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19798](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19835](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19926](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19933](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#20039](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20039.md)、[#20042](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20042.md)、[#20047](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20047.md)、[#20048](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20048.md)、[#20050](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20050.md)、[#20052](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20052.md)、[#20053](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20053.md)、[#20067](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20067.md)、[#20069](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20069.md)、[#20072](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20072.md)、[#20097](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20097.md)、[#20126](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20126.md)、[#20180](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20180.md)。

新增13个本人PR均merged，覆盖停靠启用门槛记录、独立idle delay/观测、MQ启动降级和配置、独立metrics导出、工具/模型失败Trace元数据及Python SDK生命周期。文档中的既有CI/压测记录与本次静态核对分开；本轮没有产品执行或部署。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 指令固定、热路径降载与临时文本对账，2026-12-12

北京时间12-11新增13个本人PR，均merged；W50累计71个，70 merged / 0 open / 1 closed；main `d55e7fb88be6`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19314](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19559](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19790](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19817](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19835](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19888](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)、[#19894](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19894.md)、[#19896](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19896.md)、[#19901](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19901.md)、[#19902](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19902.md)、[#19917](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19917.md)、[#19926](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19929](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19929.md)、[#19933](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#19953](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19953.md)、[#19959](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#19963](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19963.md)、[#19975](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19975.md)。

本轮13个新增均merged；重点为Managed指令两层pin、只读授权快照、事务内消息合写、后台物化节拍及协商临时文本。单次解码已合入，复测记录属于设计证据而非本轮实测；closed publication协议仍未合入。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 后台Trace、存储热锁与单次解码边界，2026-12-11

北京时间12-10新增18个本人PR：17 merged / 1 open / 0 closed；W50累计58个，56 merged / 1 open / 1 closed；main `7529f257a007`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19313](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19563](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19563.md)、[#19574](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19574.md)、[#19581](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19677](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19677.md)、[#19678](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19685](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19709](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19729](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)、[#19731](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19731.md)、[#19735](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19735.md)、[#19736](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19736.md)、[#19737](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19737.md)、[#19772](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19772.md)、[#19776](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19776.md)、[#19783](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19783.md)、[#19790](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19791](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19791.md)、[#19792](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19792.md)、[#19795](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19795.md)、[#19798](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19807](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19807.md)、[#19817](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19821](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19821.md)、[#19835](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19835.md)、[#19841](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19841.md)、[#19888](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)。

本日扩展后台任务、Broker生命周期/观察、对象与MQ的可选trace；修正route基数、上下文及敏感错误。caller Session ID只接Java入口。主干读取/锁优化与单次解码open候选分开，设计压测声明不算本次测量。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## Tracing、冷开恢复与P2-a最终范围，2026-12-10

北京时间12-09新增14个本人PR：13 merged / 0 open / 1 closed；W50累计40个，39 merged / 0 open / 1 closed；main `02e2dd895050`。本节覆盖下方旧日期中重叠的现状；关闭方案不算main能力，创建周和历史正文不移动。

[#19313](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19563](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19563.md)、[#19574](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19574.md)、[#19581](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19677](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19677.md)、[#19678](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19685](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19709](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19729](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)。

本日落地可选Managed OTel及Hosted上下文传播、冷开分页/预读/scan复用与发行版元数据；CI仅扩宿主更新矩阵。P2-a已合入，关闭的publication v3方案未进main；record验证CPU优化已合入。测试定义、collector/部署与本次静态审计分开。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## ingest降载、ACP互通与Shell捕获，2026-12-09

北京时间12-08新增11个本人PR：10 merged / 1 open；W50累计26个，25 merged / 1 open / 0 closed；main `ad796ee67cdf`。本节明确覆盖下方旧日期中重叠的现状，保留原PR创建周及独立设计。

[#19313](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19480](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19497](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19527](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19538](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

已合入的ACP P1补齐传输/权限/usage与WS，随后互通修正把权限请求和普通RPC回复分开；Runtime retention不再有独立enabled开关。当天其余增量针对ingest SQL、Shell捕获与extension准备，均不附带本轮性能或真实进程验收结论。唯一open的ACP P2-a只登记方法子集。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## W50首日：请求围栏、ACP与Hook输入，2026-12-08

北京时间12-07新建15个本人PR：13 merged / 2 open / 0 closed；主干对照 `5afe3392f9e7`。两个未合入PR仅登记当前open diff，本节覆盖下方旧日期中重叠的现状，不移动原创建周。

[#19313](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19355](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19355.md)、[#19367](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19367.md)、[#19385](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19385.md)、[#19391](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)。

W50首日日更将请求期限/所有权关闭、journal降载和ACP协议面分开。19355只纠正存储剩余期限，19385再按原instance/boot/epoch关闭失主请求；不把close解释为工具执行已取消。ACP P0已合入，P1的10MiB/WebSocket/permission/usage仍open；移除独立retention开关亦仍open。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 验证命令见实现页；历史正文及独立设计保留。


## W49 周更复核，2026-12-07

独立核验北京时间11-30至12-06完整创建周，87个本人PR：86 merged / 0 open / 1 closed；86个merged均在main `085539c608d7`。本节覆盖下方日更中重叠的现状，旧日期快照及原PR范围保留。

[#18948](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md)、[#18955](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md)、[#19169](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md)、[#19173](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md)、[#19176](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md)、[#19302](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md)、[#19305](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md)、[#19287](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md)、[#19289](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md)、[#18934](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18934.md)。

本周已交付Pull-only与无TCP监听Harness、SQL ACP和默认关闭的扩展权限链；不把测试定义当真实进程或部署验收。19302的原holder死亡续排队修正与19305的本地提交描述优化现已合入，不再是候选。

当前main将引用缓存扩为32项ref/nested而非bytes；并发忙槽计入recoveredTurn，inline已物化读取免临时readlease但返回前仍requireLive。原PR增量与后续main演进分别见实现页。

本次核对完整PR diff/changed files、固定head和最新main，仅执行文档与源码静态检查；未运行产品测试、构建、CI、MySQL、Hosted或部署/性能验收。验证入口见实现页。


## 请求预算、Turn槽位与模型轮次，2026-12-07

main `03ee6bfaef7f`；12-06新建本人PR新增7个，W49累计87个：84 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19270](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19270.md) 已合入：Session交付重启回复期限，leased fresh ingest可续排队；死holder修正仍open。

[#19274](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19274.md) 已合入：模型发布声明nested refs，stage闭包免重复解析；后续释放缓存另归19287。

[#19280](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19280.md) 已合入：扩展maxTurns约束模型轮次，原prompt stamp延续恢复预算。

[#19287](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md) 已合入：仅缓存最后一个释放声明的引用列表，重复提交仍验完整ref。

[#19289](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md) 已合入：可选并发Turn槽位门先保cancel/decision，parent等待child暂让槽。

[#19302](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19302.md) 当前open diff：leased排队续期前查holder存活，死亡走原close而非无限续期。

[#19305](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md) 当前open diff：本地JSON副本保字节/深度门，外部记录parser不变。

[#19233](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 已合入：普通push在原writer/Session/Turn CAS条件下接纳遗失202。

[#19250](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 已合入：原Harness终态退休SDK prompt标记，下一prompt有界等待清理。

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

[#19191](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19191.md) 已合入：ACCEPTING健康读不扫描计数，drain和metrics仍按原证明。

[#19194](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19194.md) 已合入：startedClaims只抑制原claim的立即答复，不撤销或重建placement。

[#19196](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19196.md) 已合入：chart可选maxSessions传入原CLI claim容量门。

[#19202](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19202.md) 已合入：副本内新claim串行，tenant guard超时后跳候选，保原身份锁序。

[#19233](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 当前open diff：普通push可在严格CAS前提下接纳遗失202；main仍原not_ready拒绝。

[#19242](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19242.md) 已合入：Skill grants仅修事务可写性，原writer/policy授权不变。

[#19250](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 当前open diff：原Harness终态证明退休SDK prompt标记，下一prompt有界等清理。

[#19251](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19251.md) 已合入：到期Session请求不再启动，ingest重试退避但不改原围栏。

[#19169](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 已合入：默认关闭的策略门与Skill持久激活授权；19242修可写事务。

[#19173](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 已合入：声明/pin/发布者策略交集的MCP trust，显式规则优先。

[#19176](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 已合入：子代理模式受声明/父/策略上限，includeSubagents显式查询。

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

[#19115](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19115.md) 关闭未合入：413分类与异常保真仅作历史方案观察。

[#19139](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19139.md) 已合入：stall同时停止writer/activation续租，覆盖晚完成请求。

[#19140](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19140.md) 已合入：锁级别/预读连接整理和回归定义；puller兜底后被19147撤回。

[#19144](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19144.md) 已合入：仅已请求drain且无其他阻断才重试，warm共享原预算。

[#19147](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19147.md) 已合入：IT真实注册、移除puller回读、资源冲突读用SHARE。

[#19168](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19168.md) 已合入：显式caller deadline API贯穿source/poll准备；公共入口尚未传入。

[#19169](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 当前open diff：策略约束的allowedTools与先持久激活；main尚无该能力。

[#19173](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 当前open diff：trust须发布者/pin/策略授权，显式审批规则优先。

[#19176](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 当前open diff：子代理模式取声明/父/策略最低权限，SQL重验原launch。

[#19178](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19178.md) 已合入：MCP描述与可选发现总预算；不含trust权限候选。

[#19103](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19103.md) 已合入：OSS外移、operation粒度claim和三个索引；未执行并发/性能验收。

[#19104](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19104.md) 已合入：共享读锁、延迟stream与version CAS；后续修正另见实现页。

19103/19104现已合入；19140/19147明确后续取舍：admission预读共用连接，resource冲突共享读，puller零更新回读最终移除。main仍56表，候选权限方案只在既有包表加元数据列，不新增表；无V2升级链，也无性能/并发验收结论。

19139 work-poll stall同时停止writer和activation续租，并处理晚完成load/unary；19144仅全部重叠阻断均为已请求drain时才重试，保原claim/preparation预算。停续租/可重试不代表旧worker已经释放或新副本已经接管。

19178 MCP description及可选100–300000ms discovery总预算已进入main，描述不改变审批；19169 allowedTools、19173 trust、19176子代理approvalMode仍open。后两项基于issue19157_support，分别记录，不把三个head拼成已合入方案。

19115关闭未合入，413上传分类不记main修复。19168新增caller deadline API，但公共HTTP入口仍调用旧重载、阻塞I/O不保证即时中断；包对象/SQL请求清理和原完整性围栏继续有效。

诊断与OpenAPI已支持19178的MCP描述；三项权限候选的公开诊断/类型仅作候选观察。Skill先持久激活，trust须原pin和发布者策略，child mode受父/声明/策略最低权限；不能视为当前main客户端已支持。

work-poll stall与warm重试分别受原watchdog和claim/preparation预算约束，不启动替代执行身份。子代理approvalMode候选只收窄原launch快照，plan/auto/bubble不新增child执行语义。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、MCP实进程、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期历史及独立调度设计保留。

## Pull无TCP与多副本部署/恢复，2026-12-04

main `5376e2a4b495`；12-03新建本人PR日更，新增19个，W49累计62个：60 merged / 2 open / 0 closed。本节取代旧日期重叠现状，保留原PR范围和创建周。

[#19001](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19001.md) 已合入：认领前核验原Session能力，channel锁按holder隔离。

[#19002](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19002.md) 已合入：HTTP须显式opt-in，Store只能复用同一已验证origin。

[#19009](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19009.md) 已合入：内部connector独立TLS及bundle重载，默认不继承公共TLS。

[#19022](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19022.md) 已合入：SQL契约、lease/generation与跨副本readiness同步。

[#19031](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19031.md) 已合入：分离Java/Harness Deployment，内部HTTPS与CA最小挂载。

[#19053](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19053.md) 已合入：unit/MySQL阶段和三类Hosted分片，保精确报告及旧ref回退。

[#19054](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19054.md) 已合入：证书缺失升级拒绝、CA rollout、严格HTTP/Runtime组合。

[#19055](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19055.md) 已合入：unbound文本Turn不再启动Runtime准备future。

[#19059](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19059.md) 已合入：channel契约重验、writer重叠lease及可诊断重试。

[#19060](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19060.md) 已合入：持久claim/hash恢复后向原holder尽力取消，无新认领。

[#19062](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19062.md) 已合入：cleanup共享节奏、wake前缀继续点，main V1累计56表。

[#19063](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19063.md) 已合入：Pull模式无TCP，原Express handler经内存HTTP分发，健康/排空转文件。

[#19064](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19064.md) 已合入：首poll等待有效capabilities，当前main已用无TCP本地分发。

[#19074](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19074.md) 已合入：相关Session写用RC，真实deadlock在事务外有限重试。

[#19076](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19076.md) 已合入：仅原holder的无attachment push，精确epoch缓存/heartbeat退役。

[#19085](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19085.md) 已合入：CI JDK21矩阵与gate选择，未宣称SDK最低运行版本提高。

[#19102](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19102.md) 已合入：减少重复读和monitor持有，未执行性能/并发验收。

[#19103](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19103.md) 当前open diff：OSS外移、operation粒度claim和三个索引，main未采用。

[#19104](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19104.md) 当前open diff：只读降共享锁与version CAS，main仍原写锁路径。

[#18948](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 已合入：P6统一Hosted Pull，后续main已共享契约/无TCP；非部署验收。

[#18955](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 已合入：SQL ACP多副本关联/代际SSE及最终取消竞态处理；未独立验收。

[#18979](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 已合入：有持久回读前提的authority历史淘汰，未报告堆实测。

[#18981](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 已合入：external Workspace/独立scratch按原身份冷接管。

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

[#18886](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18886.md) 已合入：参考 Chart 配空池与三项 pull/ingest 开关，readiness 纳入数据库和契约。

[#18902](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18902.md) 仅设计/测试合入：零成员组合发布门禁定义，不登记未执行的验收结果。

[#18915](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18915.md) 已合入：Runtime 准备/重试也消耗同一 claim 预算，补发布边界测试。

[#18924](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18924.md) 已合入：unbound 创建仅重试真正 deadlock victim，保原 receipt/actor/digest。

[#18926](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18926.md) 已合入：删除排空复用10秒窗口，等待原 Hook 的可验证结束。

[#18930](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18930.md) 已合入：pull-only 大包走交付时签名对象链接，原准备链与容量/期限保留。

[#18934](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18934.md) 已合入：32项内联消息批读与256MiB可配 body cache，保逐项完整性。

[#18942](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18942.md) 已合入：删除空 Session 预热，首 Turn 与 worktree 准备仍在。

[#18948](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 当前 open diff：已有 Pull-only 重构代码和配置清理，main 尚未删除 Push。

[#18953](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18953.md) 已合入：Turn lease/重试/ingest 同 DB时间域，非所有业务时钟迁移。

[#18955](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 当前 open diff：SQL连接/原请求关联、代际SSE与客户端重连；main仍进程内ACP试点。

[#18972](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18972.md) 已合入：退役后按原请求清缓存，满容量时保守批量回收失效槽。

[#18979](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 当前 open diff：有持久回读前提的历史淘汰，未报告堆内存实测收益。

[#18981](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 当前 open diff：扩展外部请求的原Session冷接管，main仍仅external-files。

[#18994](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18994.md) 已合入：专属binding行不等于实际Runtime活动，保其余零活动证明。

[#18878](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18878.md) 已合入：CI单测配置解析/元数据扫描修复，未独立复验CI。

main仍50表且保混合/Push路径；18948候选才删除静态发现/配置并统一holder调度。18930已让具备对象存储/feature的pull-only包准备走签名链接，不能再用旧“包准备仍依赖Push”描述当前main。18953仅派发lease/retry/ingest统一DBclock，claim/preparation与业务时间不可混同。

18924只对unbound创建的真正deadlock victim重试最多3次；18926删除时共用10秒异步Hook排空窗口；18972按原请求/绑定退役清进程缓存，SQL失败保留未知槽；18994只放行零活动dedicated binding。原身份、原执行与终止证明均未放宽。

18934批读最多32项、每项64KiB内联message，保grant/retention/哈希与顺序；body cache默认256MiB。18979候选才添加authority历史淘汰：32MiB估算近期delta、64普通receipt及Store完整性回读，不是进程RSS硬上限。ACP候选18955新增3表到53，当前main没有这些表；V1重建无升级链。

18886仅参考Chart打开pool/work-pull/first-placement/ingest并把db/harnessContract纳入readiness，两个Harness仍同Pod共享信任域。18942已移除sessionCreateWarm，首Turn准备仍在。18878已合入配置解析/元数据扫描修复，但未独立重验CI。P6新claim-deadline路径只是open候选。

main ACP仍进程内文本/permission pilot。18955候选已实现SQL原prompt/Action关联、SSE代际与Last-Event-ID恢复、签名代理和有限重连，不重提prompt；尚无本次跨副本/browser验收。18981候选扩外部Workspace/独立scratch冷接管；main仍external-files限定。

本次核对完整 changed files/patch、固定 PR head 与最新 main，并执行文档引用、统计及源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、OSS、Kubernetes、provider、性能或浏览器验收。各验证入口见对应实现文档，保留下方旧日期历史及独立调度设计。

## P3/P5后续实现、ACP与CI边界，2026-12-02

main `0155cf6e140f`；本节为12-01新建PR日更，取代下方旧日期重叠现状，不改原PR范围/创建周。新增16个本人PR；W49累计28个，27 merged / 1 open / 0 closed。

[#18783](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18783.md) 已合入：create 绑定原 Session，poll 文档可结束正在等待的协商。

[#18797](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18797.md) 仅测试/设计合入：四模式同负载测量定义，不登记未执行的性能结果。

[#18803](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18803.md) 已合入：消息队列内外事务使用 READ COMMITTED，保留 Session 锁与原幂等。

[#18808](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18808.md) 已合入：共享50ms批量唤醒，保SQL权威、5秒安全重查和协商100ms检查。

[#18816](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18816.md) 已合入：attached 无 prompt 状态读最多等2秒 cleanup，不改变 busy/cleanup 准入。

[#18819](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18819.md) 仅设计合入：P5首发计划；后续实现与发布验收分开记录。

[#18822](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18822.md) 仅测试合入：记录停滞/drain后恢复位置，原用例只验证安全对照。

[#18825](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18825.md) 已合入：空池pull-only、首poller契约、可选readiness贡献及默认120秒claim期限。

[#18828](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18828.md) 仅测试合入：P5.0使用可跨Broker准备的durable local夹具，不改生产。

[#18837](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18837.md) 已合入：数据库级需求数/最老年龄gauge，5秒缓存、失败NaN；非autoscaler。

[#18839](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18839.md) 已合入：load先于请求、quiescing claim归还、虚拟线程同drive等待；不改停滞/lease窗口。

[#18845](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18845.md) 已合入：原operation围栏下生命周期placement-only claim，close无holder不伪造回答。

[#18849](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18849.md) 已合入：认证HTTP/SSE ACP文本/permission试点，显式WebShell开关；多副本/完整协议待验。

[#18861](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18861.md) 已合入：仅MySQL job去重Broker单测，保两类Node producer和完整Failsafe。

[#18878](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18878.md) 当前open diff：Duration配置解析/可选依赖元数据扫描修复，未宣称main或CI已恢复。

[#18870](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18870.md) 已合入：holder上的side-query/client-files，路径限定剥凭据、原身份与nonce派生恢复。

P3.3已用50ms共享SQL tick唤醒请求、claim与长轮询，普通等待保5秒安全重查，协商仍100ms；SQL状态/围栏仍是权威，不是50ms端到端保证。P5已交付空池契约、原操作/lifecycle认领、side-query/client-files路由与凭据恢复；package preparation仍依赖push成员。Java dispatcher、共享Bearer、进程内contract与混合模式代码仍在，不是P6删除Push或独立poller身份。

18839只在quiescing拒绝时归还未消费claim，旧boot/epoch围栏与已交付未知结果保留；不降低45秒停滞窗口/原writer lease。P5.0/P3.0是opt-in诊断/测量定义，本次无耗时或成功率结果；durable local夹具不替代业务provider。

当前V1仍50表，没有新升级链。消息队列内外事务READ COMMITTED并保原Session锁。通道入库前剥writer/side-query claim/Store/client-files token，交付时按原身份与nonce派生恢复；持久请求仍保存正文和元数据，但不保存上述明文token，原凭据hash校验保持。不能把已交付未知写入当作安全重试。

空池pool需work-pull、ingest、first-placement及原Store/binding-key前置，默认开关仍关闭；120秒claim期限与harnessContract health不自动完成部署readiness配置。需求gauge为数据库全局值，各Java重复报告，跨副本应去重而非相加；5秒缓存、失败NaN，无autoscaler政策。

ACP公共认证POST/GET/DELETE /acp复用MA Session/Turn/Action；WebShell仅显式acpConversationCwd+baseUrl启用文本/permission试点。原REST保留；断流重连load但不自动重提，结构化question/完整ACP方法/stdio直连与多副本无缝接管未交付。

本次完整核对 changed files/patch、固定 PR head 与 main，执行文档引用/统计/源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、provider、性能或浏览器验收。 保留下方旧日期历史与独立调度设计。

## P1.2接线、P3前两步与外部Runtime恢复，2026-12-01

main `347961396523`；本节按11-30创建窗口整理，重叠现状取代下方旧日期“holder尚未接线”等口径，保留各PR原范围与历史。W49新增12个本人PR，均merged main；不移动旧周PR。

[#18684](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18684.md) 已合入：请求表、DB deadline、boot/epoch围栏和交付证据；原PR不含通道接线。

[#18688](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18688.md) 已合入：调用方HttpClient承载原SDK协商与调用，生命周期仍归调用方。

[#18690](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18690.md) 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。

[#18705](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18705.md) 已合入：pull-held原Turn lease先交接再events/push，取消经通道并保单终态。

[#18708](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18708.md) 已合入：ingest/能力门下允许池外poller，既有holder在关claim后仍可收请求。

[#18720](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18720.md) 已合入：release原事务过期当前epoch请求，takeover继续撤销更旧epoch。

[#18722](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18722.md) 仅设计合入：P3.0–3.3分片；后续容量/首次认领实现另案，不等于测量验收。

[#18725](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18725.md) 仅测试合入：开启pool使surface门真正挂载work routes，不改生产准入。

[#18728](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18728.md) 已合入：持久drain fence下重放原seed取得停机证明，不重新准入为READY。

[#18736](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18736.md) 已合入：可选常驻claim上限，去重resident/opening；不限制push create或驱逐。

[#18737](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18737.md) 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。

[#18751](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18751.md) 已合入：external-files冷副本attest/adopt原Session，无新acquire或常规请求重派发。

P1.2现在有SDK注入→SQL请求→私有poll→原loopback→reply链路；pull-held的原stream入口改为先交Turn lease再events/push，取消保holder并跨Java节流。池外poller须ingest/能力门，poll文档缓存60秒，45秒停滞停止writer续租；共享Bearer仍属同信任域。client-files注册不能恢复token而拒走通道，side query/包准备和无live holder的lifecycle仍有push依赖。不是全局无Java执行、逐实例认证或已完成部署验收。

P3.1可选QWEN_HOSTED_HARNESS_MAX_SESSIONS只限制claim，resident/opening去重，不限制push create。P3.2首次放置开关默认false，须work-pull/ingest及近60秒报告空slot的first-placement/1 poller；无head用load:null，原create经通道，保30秒reservation/fallback与虚拟线程最多2秒SQL短等。P3.0/P3.3的测量/信号优化不据设计或合入声称完成。

V1当前50表，ma_harness_request及ma_session pull-held标记已在main；release和takeover分别在原事务过期当前/旧epoch未完成请求，保交付证据。60秒有界sweep清deadline后10分钟数据；原地基线需重建开发目录，没有升级链。外部文件冷副本只attest/adopt原持久Session，drain首provision也只重放原seed并存DRAINING，不新建身份或宣称新READY。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## W48完整周复核，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

W48共68个本人PR，64 merged / 2 open / 2 closed；63个merge在main，[#18638](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18638.md)仅dev/managed-agent合入；[#18247](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md)与[#18682](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)仍open。周一新建PR不纳入本周统计。

原Action停靠/多实例恢复、默认关闭fresh ingest、[#18626](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md)的opt-in P1.1 CLI poll与公开Skills已按代码核对；测试合入不等于本次独立通过或部署已开启。P1.1仍允许Java直连静态成员，完整holder通道不在本周已交付能力内。

[#18682](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

main和候选V1均为50表，但main没有is_harness_pull_held标记且请求契约/实现不同；同名表和相同数量不是目录兼容证明。main的enqueue锁Session核placement，交付/回复用DB deadline与boot CAS，close保留交付证据，takeover过期旧epoch、retirement/sweep有界清理；没有候选凭据恢复或自动sweep接线。V1仍按重建开发目录处理，无原地升级链。

本次只做完整周分页、PR文件/patch与源码、格式/引用/命令静态复核；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。后续main事实不倒算为本周PR原始diff，也不新增窗口外/其他作者PR条目。

## P1.1 CLI、公开 Skills 与 P1.2 候选，2026-11-30

main `e890893740a8`；本节整理11-29日更，重叠状态和能力取代旧日期口径。 W48累计68个本人PR：64 merged / 2 open / 2 closed；63个merged在main，18638仅dev。18247/18682仍open，不改变createdAt归属。

[#18624](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18624.md) 已合入：4线程offer、独立超时、同boot串行与100候选窗口；原容量/claim门不变。

[#18626](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md) 已合入：opt-in CLI广告/轮询、容量门、reservation去重与self-load，补齐P1.1；非P1.2去直连。

[#18638](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18638.md) 仅dev/managed-agent已合入、未进入main：独立park观察lane，按boot/event/placement锁内fence。

[#18650](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18650.md) 仅测试合入：双Java/健康双Harness、lost claim回复及旧writer fence的P1.1定义；本次未执行。

[#18671](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18671.md) 仅测试合入：双Java故障、批次重放/乱序、取消及stream/ingest事件等价定义；无本次测量结果。

[#18674](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18674.md) 已合入：公开GET skills复用WebShell目录和读授权/no-store，仅metadata，不启动Harness。

[#18682](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md) 当前open：request持久化/凭据恢复、full poll与CLI executor已有代码，但feature广告/Java transport/reply面未齐。

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。 W48累计61个本人PR：58 merged / 1 open / 2 closed，58个merge均在main；公开强类型SDK18247仍open。

[#18557](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18557.md) 已合入：默认关闭的fresh ingest选择、原子RUNNING owner转交、取消优先认领和重放202推送；非全量无stream。

[#18559](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18559.md) 已合入：默认关闭MySQL-only GC wake，SQL任务权威和1秒polling兜底；不含全量清理/receipt裁剪。

[#18561](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18561.md) 仅设计合入：P1.1 claim与P1.2 holder通道分开；后续服务端已部分实现，CLI poller仍缺。

[#18589](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18589.md) 已合入：DB时钟30秒claim reservation，成功writer acquire消费；不绕过原takeover/lease证明。

[#18592](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18592.md) 已合入：默认关闭P1.1私有poll/claim与30秒push fallback；当前CLI poller和P1.2 holder通道仍未实现。

[#18594](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18594.md) CI定义已合入：MQ case强制参数、精确method选择与报告fail-closed；非本次实测CI通过。

[#18608](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18608.md) 已合入：GC source扫描USE改FORCE unique-id索引，更新查询预算测试识别；未量化性能。

本次仅完整diff/文件、源码、引用、格式和命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及现有调度设计，createdAt归属周不变。

## 共享 Broker 入口与事件 ingest 前两片，2026-11-28

main `95502a5c27b9`；本节更新11-27日更，重叠状态、配置和路径取代下方旧日期口径。 W48累计54个本人PR：51 merged / 1 open / 2 closed；51个merge均在main，仅18247仍open。

[#18463](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18463.md) 已合入：execution poll的类型化网络/超时错误进入原Turn恢复，CANCEL_REQUESTED补重观察；非任意异常放行。

[#18497](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18497.md) 已合入：Broker迁入Spring私有listener，保token/容量门，移除专用socket配置并更新本地两端口和chart origin。

[#18506](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18506.md) 已合入：生成列待办索引与500键OR等值查询；保原结果语义，未独立验证执行计划或性能收益。

[#18509](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18509.md) 已合入：Store接收端与共用recorder，保writer/Turn owner和cursor；Java fresh提交选择/lease handoff仍未接线。

[#18519](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18519.md) 已合入：显式eventDelivery的Harness条件推送/heartbeat与封存marker；Java正常调度选择和owner转交尚缺。

本次仅文档/源码静态核验，未运行产品测试、构建、typecheck、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及已有调度设计，不改createdAt周归属。

## 多实例恢复与停靠释放，2026-11-27

main `afcc98595ac6`；本节更新11-26日更，重叠状态/实现取代下方旧日期观察。 W48累计49个本人PR：46 merged / 1 open / 2 closed；46个merge均在main，仅18247仍open。

[#18353](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 已合入：最终为Shell/Hook/MCP闭合记录校验和publisher generation fencing；早期身份读取补丁不在最终diff。

[#18404](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18404.md) 已合入：协商后quiesce→seal→可重试ownership release；离任回收仍需精确SQL租约/seal证明。

[#18410](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18410.md) 仅测试合入：健康双成员、旧lease未到期的Allow/Deny交接矩阵；不是本次实测通过。

[#18414](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18414.md) 仅双语设计更新：Stages0–5交付状态与剩余CI/发布测量分开，不新增运行时支持。

[#18419](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18419.md) 已合入：原wake prompt上限统一128并扩展验收定义/CI预算；不改原身份或提供升级链。

[#18426](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18426.md) 已合入：SQL哈希ticket、DB时钟30秒和条件DELETE单次消费；upgrade重读binding，配额是软预算。

[#18431](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18431.md) 已合入：200ms固定延迟批读订阅Session水位，通知后按原cursor回SQL；非消息总线或延迟SLA。

[#18433](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18433.md) 已合入：精确already_attached冲突可被动重附着；保代际/身份门，双控制面测试不等于任意拓扑验收。

[#18440](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18440.md) 已合入：私有认证下无client只读status，2秒有界和精确placement/prompt核对；不加载或接管Session。

[#18443](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18443.md) 已合入：原锁/证明下RELEASED takeover将旧lease截至DB now，不抢占普通活写者。

[#18444](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18444.md) 已合入：单Pod两个loopback Harness成员及wake dispatch配置；不是多Pod/跨主机HA或部署通过。

[#18453](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18453.md) 已合入：审批恢复也重接后台publisher，settled Monitor精确释放旧hold并规范cleanup commandId。

[#18455](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18455.md) 已合入：原prompt限定的Broker恢复标记与精确解block，外部EXECUTING有界重观察；未独立failover验收。

本次仅文档/源码静态核验，未执行产品测试、构建、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留完整旧日期史料和createdAt周归属，不采用旧段状态作为当前承诺。

## S8a、职责拆分与验收边界，2026-11-26

main `be11490df47e`；本节更新11-25日更。 W48累计37个：33 merged / 2 open / 2 closed；33个merge均在main，开放者18247/18353。

[#18247](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md) 当前open：命名请求/DTO、分页和SSE payload已扩展，保签名、未知写不重试及调用方resync回补。

[#18267](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 已合入：Runtime状态/Boot/模型配置和固定定义用命名值，保历史wire/digest与动态扩展。

[#18276](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18276.md) 仅测试/fixture合入：原证书、SQL与真实Harness换代矩阵；当前登记修复18353仍open，未独立验收。

[#18278](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18278.md) 已合入：四字段Object命名值替代Map索引，保历史数值/null、wire与摘要，不增值验证。

[#18279](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18279.md) 仅设计/前置测试合入：固定definition识别Shell两lane与原reservation，生产放行另由18303实现。

[#18290](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18290.md) 已合入：16职责模块、原注册顺序/状态作用域与re-export保留；非新协议或pull调度实现。

[#18303](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18303.md) 已合入：固定definition与lane识别version0公共Shell原计划，保team-lead/派发后/公共Shell+MCP等边界。

[#18325](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18325.md) 已合入：197生产Java类型引用整理及指定行数pin，保歧义限定/字面量；未独立验证字节码等价。

[#18353](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 当前open：ResultSet共用UTF8身份读取消除String/byte[]假定，并增加version0两lane验收定义。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。 本周30个PR：26 merged / 2 open / 2 closed，26个merge均在main；仅18247/18267仍open。

[#18132](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18132.md) 已合入：本地未准入取消查询 Session 最后 accepted input，只按完整 cleanup 证据定向 recheck，缺证据保持保守。

[#18151](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18151.md) 仅设计与实施前测试合入：按冷恢复前提分切片扩大停靠，未一次实现图片/wake/Hooks/MCP 等能力。

[#18157](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18157.md) 已合入：共享冷恢复形状门、持久等待携 typed refusal 注册，按每个等待首个原因计数，不放开既有禁区。

[#18164](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18164.md) 已合入：原附件存在可恢复为空文本，按undefined区分缺失，保原形状/证书门。

[#18166](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18166.md) 已合入：command-step真实freeze与共享恢复shape，最终补bare-load保护；后续Hooks/MCP另案。

[#18170](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18170.md) 已合入：原wake审批优先恢复；传输暂态重试，持久拒绝走aftermath，不误确认child消费。

[#18184](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18184.md) 关闭未合入：步骤级Node代理仅历史观察，不作为main或真实下载通过证据。

[#18186](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18186.md) 仅设计修正合入：原回收保护要求后续由18234实现，受限MCP审批由18236接线。

[#18187](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18187.md) 已合入：后台能力随 grant 协商，staged wake 使证书立即到期而保留原身份，事务解除 SQL 停靠。

[#18190](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18190.md) 已合入：资源/artifact 类型对齐，转换放在 probe 侧并保精确残余条件；MySQL 计划断言未独立执行。

[#18194](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18194.md) 已合入：wake owner 证书和 grant，不新建 ma_turn；按原输入/审批修订唤醒并保 cleanup 边界。

[#18195](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18195.md) 已合入：名称/测试对齐既有36 UTF16单元门，不改变生产长度算法。

[#18203](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18203.md) 已合入：共享 wake 来源集增加channel/pr_event，复用原审批恢复，不重跑新输入。

[#18211](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18211.md) 仅测试合入：从索引名提升到实际复合键使用列，增加取消证据规模场景。

[#18212](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18212.md) 已合入：仅本地未准入取消允许旧cleanup欠账，保锁/准入识别和后续清理证明。

[#18216](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18216.md) 仅测试/文档合入：按主题与fixture拆分原巨型文件；固定Git diff核实API逐文件统计差异。

[#18218](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18218.md) 仅设计/测试合入：核配置owner与启动Hook/原prompt历史；不等于新增原生Hooks停靠代码。

[#18224](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18224.md) 已合入：去lineage专属拒绝，relay对closing/open_busy保lease无损重试；父等子仍非本范围。

[#18231](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18231.md) 仅设计/测试合入：核public-children既有Shell原reservation恢复，不新增普通Shell停靠。

[#18233](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18233.md) 仅测试合入：关闭前等待hasActivePrompt=false，消除与Runtime释放的测试竞争。

[#18234](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18234.md) 已合入：sealedFor仅给无Action证书的owner回收证明，idle/expedite共用。

[#18236](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18236.md) 已合入：owner限定、Hook结果digest只读恢复、MCP原目录/输入核对及bare-load保护；非任意Hooks/MCP放行。

[#18247](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md) 当前open：公开Java客户端与签名transport/SSE候选，写入不自动重试，分页/重连由调用者负责。

[#18267](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 当前open：状态/boot/model/定义投影改命名值，保wire/digest与动态扩展，不是schema迁移。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## W48 恢复与停靠覆盖增量，2026-11-24

main `2fef40262f36`；本节更新北京时间11-23创建的个人PR，保留旧日期史料，重叠状态与实现边界以本快照为准。 W48累计14个：9 merged / 4 open / 1 closed，9个merge均在main；closed不是已落地方案。

[#18125](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18125.md) 已合入：application/context 双加载器发现、按 factory Class 去重，保真正重复 kind 拒绝和原后端校验。

[#18132](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18132.md) 已合入：本地未准入取消查询 Session 最后 accepted input，只按完整 cleanup 证据定向 recheck，缺证据保持保守。

[#18151](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18151.md) 仅设计与实施前测试合入：按冷恢复前提分切片扩大停靠，未一次实现图片/wake/Hooks/MCP 等能力。

[#18157](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18157.md) 已合入：共享冷恢复形状门、持久等待携 typed refusal 注册，按每个等待首个原因计数，不放开既有禁区。

[#18164](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18164.md) 当前 open：原附件输入可恢复为空文本，统一缺失判定；main 尚不承诺纯图片等待停靠。

[#18166](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18166.md) 当前 open：真实冻结 command-step waiter，共享扩展恢复形状门；普通 Hooks/MCP 批次不因此开放。

[#18168](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18168.md) 仅规则文档合入：一次性服务限制输出并配对清理，后续 MySQL 专项细节由18183收敛。

[#18170](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18170.md) 当前 open：部分 wake 来源优先恢复原 await_action；与main已合的取消/推进 fallback 是不同路径。

[#18172](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18172.md) 已合入：await_action 原 Action 取消并推进等待，未读到持久 verdict 不消费输入；不是恢复原审批。

[#18173](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18173.md) 已合入：内部受契约中间件保护的 metrics 接真实 suspensionStats，保可选回调兼容，不改变停靠门。

[#18174](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18174.md) 关闭未合入：linter provisioning 步骤级杭州主机代理及结构测试，仅历史方案。

[#18183](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18183.md) 仅文档合入：MySQL操作归模块README，明确输出上限、真实PID存在性与确认停止后删除。

[#18184](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18184.md) 当前 open：仅transcript步骤启用Node环境代理，保loopback no_proxy；不等于实际浏览器/下载验收。

[#18186](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18186.md) 仅文档修正合入：MCP Action park回收豁免是S6待实施项，不是现有Broker能力。

本次仅完整diff、源码/测试定义与文档静态核验，未运行产品测试、构建、CI、MySQL、Hosted、provider、OSS、性能或浏览器验收。

## W47 周更：Action parking 最终实现，2026-11-23

main `d4b28087f457`，本节为周一上午独立周更快照，取代此前日更中的重叠状态与代码边界；旧日期记录保留。

北京时间11-16至11-22创建的个人 PR 共51个，49 merged / 2 open；48个在 main，[#17450](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md)仍仅功能分支，[#17449](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md)仍open。统计按 createdAt，不按后续合入时间移动归属。

[#18115](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 已合入最终版（+2627/-129，48文件）：持久可恢复审批/提问等待在原 prompt 文本、唯一根输入、无 Hooks/MCP/command-step 等资格下冻结，resolution 计数和 polling 竞争拒绝走可逆回滚。seal 固定 prompt/较早到期与可选 approval revision；staged wake 事务会清停靠字段，普通 park CAS 释放派发租约而保 RUNNING Turn及Runtime成员资格。审批/规则变更仅凭完整证书且唯一活工作豁免对应 busy gate；Public/WebShell 隐藏内部停靠 errorCode，恢复视图仍为 turn_active，不因证书已清而报 ready。默认 action-parking.enabled=false，开启仍要求 wake-dispatch。

[#18058](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md) 仍是当前 open diff（+8104/-6140，399文件），不能作为 main 能力承诺。最新候选已重基到 Phase4 main，actorScopeRef 与侧查询 actor_scope_ref/active_slot 为550字节；Runtime scope/request 在构造准入计算具名预算，Hook闭合记录与抽取后的child正文完整性校验保留。canonical refs 仍二进制存储，child-run256与operation镜像128双门禁、stage hash仍在；不是全库身份契约已兼容或收敛。

main V1仍48业务表、无数字storage reader协商，已包含3个Action停靠列；同表数不证明候选列/索引/编码兼容，开发catalog重建而无升级链。本次仅文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## Phase 3b 已合入、Action parking 与身份迁移候选，2026-11-23

main `ad61a4f41030`：W47日更至11-22：本日新增7个，累计51个，48 merged / 3 open；47个在main，[#17450](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md)仍仅功能分支。[#17449](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md)、[#18058](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md)、[#18115](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md)仍open。本次覆盖完整创建周，周一上午独立周更另行复核，不提前标为已完成周更。

[#17953](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 已合入最终版（+10394/-180，75文件）：worker后台捕获、单拉取者staging和先attach后drain已在 main，runtime-observation默认关闭且后台挂起还要求wakeDispatch等原能力。段128KiB、每页最多256描述、逐段revision，512KiB请求/8MiB outbox；有界stage、资源原子持久及提交后ack仍需真实故障/容量验收，不保留早期候选一段一页或独立协议标签口径。

[#18041](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18041.md) 已合入：删死列/重复索引，Action 决策按原 scope_key 查询，保已有 receipt 唯一约束及 Harness placement 歧义拒绝。

[#18047](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18047.md) 仅设计合入：冻结可恢复 waiter、seal 证书、Turn CAS/解除停靠与原 G3 恢复；运行时代码另见 open #18115。

[#18048](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18048.md) 已合入：新资源/pack/output key 改可读身份与 slot，已有对象继续按 SQL 保存的 object_key 读取，不迁移旧对象。

[#18058](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md) 当前 open：按类别收紧身份准入并改部分 VARCHAR，跨表协调键用有界可逆 ASCII refs；仍有二进制列及 stage hash，不是全库完成。

[#18110](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18110.md) 已合入：资源 publish 先核单路径段，stop 先做 tenant 持久预检再 adopt，测试用 close 后惰性等待最终写链。

[#18115](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 当前 open：WeakMap 注册/冻结 waiter、带 prompt/expiry/revision 的 seal、Turn CAS 和事务解除停靠；默认关闭且要求 wake dispatch。

[#18118](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18118.md) 已合入：K8s 分发/脚本及旧验收资源冷归档，删除 hosted-csi Session 链；保活跃 managed-csi worker 协议，旧 prepare 字段显式拒绝。

当前 main V1 为48业务表、无数字reader协商；Action parking及完整身份迁移候选不是 main 承诺。旧日期段保留，重叠状态、列/索引、路径及阶段边界以本节为准，PR 按 createdAt 固定归属周。本次仅静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## 同行键清理、被动唤醒与后台观测候选，2026-11-22

main `14b52c7e1606`：W47日更至11-21，新增8个，累计44个，42 merged / 2 open；41个在main，[#17450](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md)仍仅功能分支，[#17449](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md)仍open。

[#17927](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17927.md) 已合入最终版（+839/-99，27文件）：guard 为 VARCHAR96/0900_bin，保参数化 SQL 与原锁域；最终另删 memory_store/package/settings 重复键，后续同行 scope 迁移由18019完成，不是全库 VARCHAR 转换。

[#17944](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 已合入最终版（+1468/-20，14文件）：无stage内容准入保完整贡献/摘要，逐包 degradedComponents 从active bundle公开；staged失败不降级、64KiB仍fail-closed。

[#17953](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 当前 open：worker 捕获/outbox、Broker 单拉取者 staging、先 attach 后 drain 和后台 seal 候选；main 无第48表及3b接线。

[#17954](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17954.md) 已合入：共享 wake eligibility 谓词逐条件回归，原 stamp/recovery 断言复用到两个 MySqlIT；非本次执行证明。

[#17955](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17955.md) 已合入：transport 改 recoverForWake，去 ALREADY_ATTACHED；NOT_DUE 和失败后 live-writer 复核保留。

[#17958](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17958.md) 已合入：逻辑 alias 保 alias_key，物理 owner 保 storage_key；删重复列/唯一键并同步注册、迁移和 admission。

[#17959](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17959.md) 已合入：getter 去重入锁、callback setter 保锁，placements 用单 monitor；空 legacy guard 改调原 SQL 锁。

[#17960](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17960.md) 仅设计合入：修正74/128与73/256身份预算，保 receipt 生成身份，区分同行冗余键和跨表原子簇。

[#17961](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17961.md) 已合入：adopt/client/close 统一 clientLock，map 清理与旧 client close 留锁外；非 SDK wire/发行变更。

[#18019](../weekly-report/2026-11-16_2026-11-22/implementations/pr-18019.md) 已合入：同行 hash 改原业务键、保 VARBINARY/登记标记/跨表与生成身份，前缀仅非唯一索引；不是全库去哈希。

当前 main 仍47业务表、无数字reader协商；原3a到期仍active的描述已由 transport passive 修正取代。3b仅 open 候选，不把设计或测试定义当已部署能力。

本次仅核完整 diff/文件、源码与测试定义并静态审计，未运行产品、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期段，重叠状态、键路径与方案以本节为准，createdAt 周归属不变。

## 版本事实、wake戳与恢复收敛，2026-11-21

main `0ca8266fff86`：W47日更至11-20，新增12个，累计36个，33 merged / 3 open；32个在main，[#17450](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md)仍仅`stack/17247-external-content-base`；[#17449](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md)仍open。

[#17856](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md)已合入最终+5800/-724、73文件：保SQL/GC/未知PUT债务边界，最终撤回PUBLIC Session的channel scope-key join，发现SQL移ChildResultRelayQueries；后续正文回收见17907。原规模不计后续PR。

[#17864](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17864.md) 数字storage-reader头/字段/bean已删除；has_activity_diagnostics单调事实保restore重建。新header省minimumReader、显式旧字段仍验证；Action普通v3/批量question v4。V1仍47表、重建开发catalog，不是reader5继续协商或旧状态兼容。

[#17866](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17866.md) MarkdownImage只把本地路径/实时加载失败降为可选择文本，保共享isSafeImageSrc、同源asset与document不回显URL/data。selectionClipboard保alt及原Markdown引用；不是浏览器本地文件读取能力。

[#17869](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17869.md) 原3a的独立dispatcher/四态proof/不入缓存路线由seal-time wake stamp替代，后续17908有代码；本 PR 仅为设计交付，不把历史H2复现当MySQL验收。

[#17871](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17871.md) ordinary files用lifecycle2，external-files保1；SSH/pool按feature/profile/isolation与配置准入child，root才launch。已受理SSH attach/background面依持久publicChildAgentsVersion，新建开关关闭不剥离既有面。

[#17886](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17886.md) ACTIVE head可凭同turn的native来源terminal、无cached attachment/active Turn/其他durable义务返回ready；SQL终态/缓存空单项不足。recheck typed decline409，其他不可达503并保cause。

[#17907](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17907.md) 正文回收撤ACTIVE-only，以coverage/PUT闭合及原锁证明推进SEALED包退出32项窗口；pristine/header/original receipt读SQL空正文时从pack按原revision/digest/length回读。

[#17908](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17908.md) 默认wake-dispatch.enabled=false，acquire/renew grant广告后才放行未来未尝试wake。正常seal认证精确revision，acquire清戳；现有兜底到期跳proof后被动load，无戳保旧证明。transport未来/空pending给NOT_DUE，到期仍原activateForWake；不新增dispatcher。

[#17909](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17909.md) 仅把publication lifecycle IT的v1见证移external-files/协议1；不改变ordinary files2生产行为，也未由本次运行MySQL。

[#17912](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17912.md) 独立3b仍仅提案：worker捕获/Monitor策略/有序outbox，Broker现有租约下拉取stage，先attach后drain、稳定record水位幂等及仅排空终态wake。取代父设计持久worker授权/三方交接；stage原始字节不先于journal提交删，无3b运行时接线。

[#17927](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17927.md) 当前open只把ma_tenant_guard两domain改VARCHAR96/0900_bin可读scope，仍参数化插入/锁与timeout；全库去哈希只是计划，不能作为main能力承诺。

[#17932](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17932.md) passive遇精确runtime_broker_runtime_lost后只读原账本；全部pending abandoned才结算，混合/未知/无pending仍原拒绝，不acquire替代owner或execute。

[#17944](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 当前open无stage时只用内容视图过profile门，保完整贡献/摘要；逐包degradedComponents持久进bundle并从active快照公开。staged失败不降级，64KiB仍fail-closed，不能作为main能力承诺。

[#17527](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md)、[#17690](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md)、[#17805](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17805.md) 的原设计/Phase1边界保留；当前状态由后续seal戳与native-terminal代码扩展，不再一律要求所有pending notBefore常驻，也不把所有ready概括为SEALED。

本次仅核完整diff/文件、源码与测试定义并做静态审计；未运行产品、构建、CI、MySQL、Hosted、OSS、性能、provider或浏览器验收。保留旧日期段，重叠状态/路径/reader与方案以本节为准，不移动createdAt周归属。

## MCP挂起保活与SQL候选，2026-11-20

main `41f98a638dc4`：W47 日更至11-19，新增4个，累计24个本人 PR，22 merged / 2 open；21个 merge 在 main，另1个仅功能分支。[#17449](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) 仍 open；[#17450](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仍仅合入 `stack/17247-external-content-base`，未在 main。

[#17690](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) Phase 1 已合入 main：idle10分钟、最多10% jitter、8冷开、30秒工作等待与5次teardown；首次teardown后不可回滚，停续租/activation release/seal后stopLocal。自动清gate的租约+请求超时+margin推导仍需真实迟到请求证据；SEALED或缓存缺失单项不证明ready。[#17527](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 原设计范围不变，后续实现不回填成本设计已验收。

[#17749](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17749.md) 已合入可选 MCP parking：`HostedMcpSession:suspend/park` 仅保settled/active原owner，重开 acquire→status→revalidate，HTTP5秒ping（-32601可接受），替代落定后退役旧配置。`RuntimeBrokerService:mcpParkable/reclaimParkedMcp` 只在回收job装配时广告，排除external；mount claim防后继被释放。默认mcp-parking.enabled=false、idle30分钟、scan1分钟、batch100（1至1000）；维护busy只加速下一趟，仍核SEALED。worker原16连接quota仅选其他owner闲300秒且无pending的最旧连接。pending配置/操作仍阻挂起，client-files按active判断；park保留存储成员资格，不是跨主机连接恢复。

[#17753](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17753.md) 已把`creationToolProfile`移至`AgentSessionAdmissions`，facade委派与decomposition清单同步，不改profile/权限或门禁阈值；[#17703](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17703.md) 默认Skills发现/receipt pin语义不变。

[#17805](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17805.md) 仅双语Phase 3设计合入：3a提议head到期提示、四态proof、完整仅未来证明不占缓存、已知且到期扫描和一律被动recoverForWake；ready/seal要冷态可重导的逐输入未尝试证明。3b独立后续要求原始字节staging、已接收/已持久位置、幂等重传、稳定身份/代际授权及只探测后台hold。两能力门/常量均非当前配置；pending notBefore与活后台仍阻挂起，无第二journal writer，性能比例尚未实测。

[#17856](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md) 当前 open diff，不能作为 main 能力承诺：canonical键/窄投影/EXISTS、UNION两臂先有序LIMIT、请求内授权去重与32事务聚合，保原鉴权/预算；automation的is_run_terminal由projection与root锁下结算维护，active计数单SQL、blocking候选keyset。退役直接enqueue/撤queued，补偿按32源id固定轮次且活行也推进。pack新增PUT闭合/active range键，十分钟过期只退役，未知PUT保删除债务；对象IO在短事务外，同长摘要见证闭合后才收对象与精确SQL身份，Session GC等pack债务。不是纯索引改动，也不是实测容量承诺。

当前main V1重数47业务表/reader5（后续含ma_pr_watch_binding）；SQL候选也47表/reader5但列、索引与pack唯一键不同。既有46表日期段是历史；按baseline策略重建开发catalog，不新增升级链，也不据相同reader认定兼容。

本次只核diff、完整文件、源码与测试定义，未运行产品、CI、MySQL、Hosted、OSS、provider、浏览器或性能验收。下方日期段保留历史；重叠状态、表数与路径以本节为准，不移动createdAt归属周。

## 恢复前置与默认 Skills，2026-11-19

main `164bb1eb58bb`：W47 日更至11-18，新增4个，本周累计20个，18 merged / 2 open；17个 merge 在 main，#17450 仍仅功能分支，#17527 仍仅设计。

[#17654](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17654.md) 已合入最终版：strict sidecar 锁下判定、可信 ACP hold 和成功 cwd 后释放保留；hold 不再隐式 suppress 非 Channel 的 child worktree restore，因此缺 ownership marker 的修复与 resumed notice 仍执行，deferred AUQ 独立传递。scheduled restore 仍经 owning runtime/generation 的统一流程。

[#17680](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17680.md) 已合入：epoch-less 恢复的 ready park 明确 continue，守 lease/水位并阻塞 workflow 重跑。 `HarnessCoordinator:runClaimed` 只对 continuation-ready 调原 checkpoint/activation 的 continue，再记新水位；Action park 不自动 continue，workflow 未知执行仍阻塞。

[#17681](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17681.md) 已合入：SDK 退役精确引用通知与两缓存清理，暂态分类和等待老化保错误码。 `HostedHarnessClient:onAttachmentRetirement` 仅通知精确引用，connector 按对象身份清两类缓存/marker；generation/pool 等待以当前阶段 max(1,budget)×4 的无进展计数老化，不是墙钟 deadline。closing/open_busy 与 teardown_blocked 分开，SDK 合入不等于已发行。

[#17690](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) 当前 open diff：idle gate/非终态 teardown/冷开、候选租约界自动清理与 durable recovery view；未在 main。 不能作为 main 能力承诺。候选 `hosted-session-suspension.ts` 有独立 gate、10分钟/10% jitter/8冷开/30秒等待/5次 teardown 参数；首次 teardown 后不回滚，按步骤非终态释放、停续租、seal 后才 stopLocal。cap 后清 gate 依赖 Session 租约+默认30秒请求超时+10秒 margin 的假设，真实迟到请求/旧资源义务尚未验证。候选 recovery view 要求 SEALED、released、activation/wake revision 同 journal 且无 durable work，不能只看缓存或 sealed。

[#17703](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17703.md) 已合入：授权发现默认 Skill→原不可变发布→创建 receipt pin；隐藏默认 revision，按已安装配置读目录。 `ManagedSkillCatalogSource` 只在权限/profile/导入 gate 允许时做事务外发现；显式 extensions:[] 跳默认，最多32默认 pin/256目录，编译后512KiB body与联合 UTF-8 预算由同源 entry 校验。`ManagedSkillCatalogService:get` 优先已安装配置、无 revision 才初始 pin；非 invocable/command 不显示，覆盖不全拒绝。V1 ma_extension_package 增 standalone_skill_json/is_catalog_listed，表数46/reader5不变不代表旧 catalog 兼容；自动默认 revision 不进显式 Workspace list。

本次只核 diff、完整文件、源码和测试定义，未运行产品、CI、数据库、Hosted、业务 provider 或浏览器验收。保留后续旧日期段；重叠状态/路径以上述新快照为准，不改变创建周。

## 最终恢复、模型接入与设计边界，2026-11-18

main `b3291cb932b9`：W47 日更至 11-17，本日新增 8 个，本周累计 16 个本人 PR，14 merged / 2 open；13 个 merge 在 main，另 1 个仅功能分支。

[#17415](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 已入 main；Kubernetes/CSI Java 冷归档不接活动 reactor/CI，唯一 V1 仍 46 表/reader 5，不证明旧 catalog 兼容。

[#17439](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17439.md) 已入 main；Hook 字符串 metadata/HTTP if 保闭集校验和私有 control 投影。

[#17449](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) 当前 open diff 的 Public API/Web Shell 迁移仍不能作为 main 能力承诺，兼容入口保留。

[#17450](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅 `stack/17247-external-content-base` 功能分支 merged，未在 main，不能作为 main 能力承诺；默认关闭 content-only 受原 actor/writer/config/lineage 约束。

[#17457](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17457.md) 已入 main；warm 等待后再 load/submit，取消/失租不取消共享 warm，续租接线由本次 helper 统一。

[#17459](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) 已入 main；精确 append records 按 landed/absent/unknown 结算，250ms 重读、30秒预算后额外读，absent 只原字节复投；最终增加 activation 分配 epoch 前先 settle。

[#17466](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17466.md) 已入 main；VolumeUUID 稳定身份与离线 plan/begin/retire/complete；混合 legacy plan/稳定 completion 核同卷锚点并保原稳定字节，拒错卷/替换/活跃 writer。

[#17480](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 已入 main；共享 Workspace 按完整 request slot 找原 READY owner，保 scope/generation/drain，不 provision 替代者。

[#17507](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17507.md) 已合入：共享 Failsafe execution，保 profile 选择器，补专用 Bean 与发布 gate 断言。

[#17508](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17508.md) 已合入：实例内 dispatchOnce 与可关闭续租句柄，SQL fencing 仍由调用方负责。 `LeaseRenewalRunner:dispatchOnce/startFixedDelay/startFixedRate` 保提交失败清 key、sticky 失租与原节奏，不构成分布式 exactly-once。

[#17509](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17509.md) 已合入：结构化 tokenizer 共用 splitter，保 catalog 严格拒绝；非 schema 升级。 `ManagedSchemaDdlParser:splitStatements/parse` 感知引号/注释/括号；不支持语法拒绝，无新迁移。

[#17510](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17510.md) 已合入：两端与 launcher 限 canonical origin，保 HTTP loopback；不是通用 SSRF 方案。 `managed-runtime-broker-url.ts:resolveManagedRuntimeBrokerBaseUrl` 与 `HarnessBrokerUrl:read`、pool launcher 同步拒非标准 IPv4/端口/path；HTTPS 不替代出站授权。

[#17513](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17513.md) 已合入：原生 effort 与预算、qwen4 DashScope TTL、image detail；真实 provider 未验收。 `packages/core/src/core/openaiContentGenerator/pipeline.ts` 将 qwen4-max 档位映射 low/high/xhigh（默认 high），thinking 预算 4096/131072/262144；最终禁用形状 cap 131072。`packages/core/src/core/openaiContentGenerator/provider/dashscope.ts` 仅 qwen4 + cacheRetention=1h 发 ttl，`packages/core/src/core/openaiContentGenerator/converter.ts` 仅设置时发 image_url.detail。其他 qwen4 不套新 ladder/预算，未测真实配额、命中或成本。

[#17521](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17521.md) 已合入：coded404 按引用清缓存，准入单次恢复/pool 重选，Turn 重入绑定与快照。 只重试 404 hosted_session_not_found；不重放 stop/cancel 等操作，不省略 lease/snapshot/watermark。

[#17527](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17527.md) 仅设计文档合入：提出 idle suspension/失败 gate 与四阶段边界，未启运行时能力。 十分钟/八个冷开与后续 Runtime owner、wake、parked approvals 均非已接受默认或能力；首次 teardown 后未知结果保 gate/原证据，不能复活半关闭对象。

[#17654](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17654.md) 当前 open diff：strict sidecar 锁下判定，可信 ACP hold，成功 cwd 后释放与统一 scheduled restore。 `session-restore.ts:restoreSessionCore` 锁下 strict 读为准；`acpAgent.ts` 仅可信私有父进程设置 hold，成功 set-cwd 才释放。scheduled keepalive/rehydrate 跟 owning runtime generation，AUQ call 保最后以邻接回答；sidecar 降级则 cleanup。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、Hosted、浏览器、真实 provider 或平台验收。下方日期段保留历史；重叠状态、路径与边界以本节为准，不移动 PR 创建周。

## 归档、外部内容与恢复候选，2026-11-17

main `1e455fd68a26`：W47 首日 8 个本人 PR，4 merged / 4 open。[#17415](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 已将 Kubernetes Runtime、resident CSI 与 Kubernetes Harness discovery 的 Java 源码/测试移入不接 Maven/CI 的冷归档，活动四类 backend 与 static discovery 保留。唯一 V1 仍 46 表、reader 5，但专属列/索引/枚举已移除，不能据表数相同认定旧 catalog 兼容。

[#17439](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17439.md) 的 hook 字符串 metadata/HTTP if parser 修复与 [#17457](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17457.md) 的准入前等待 Workspace 准备已入 main；[#17450](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 默认关闭的外部 content-only 子 Agent 仅功能分支 merged。[#17449](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) Public API/Web Shell 迁移、[#17459](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) 精确字节 journal 结算、[#17466](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17466.md) macOS 身份重认定及 [#17480](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 共享扩展 owner 解析仍是当前 open diff，不能作为 main 能力承诺。

本次只核源码、diff、完整文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方日期段保留历史；重叠的状态、路径与配置边界以本节为准，旧周 PR 不按后续合入时间移动。

#17450 的 merge 目标为 `stack/17247-external-content-base`，不是 main；本节有关 content child 的说明仅为功能分支观察，不能作为 main 能力承诺。

## W46 完整周复核，2026-11-16

main `516e963f7a40`：按北京时间 11-09 至 11-15 的 author/createdAt 完整窗口复核 37 个本人 PR，36 merged / 1 open / 0 closed，周末无新增。唯一 V1 仍为 46 张业务表、reader 5；[#16837](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用冷归档仍为旧基底 42 表/reader 6 的当前 open diff，不能作为 main 能力承诺，表数/reader 不证明兼容。

[#16723](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 的非空独立浏览器 token 与签名密钥下限仍保留；该 HTTP 结论不覆盖当前 terminal upgrade 的一次性 ticket 链。[#16788](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16788.md) 的 mode/route-plan 同源结构仍在，但当前路由集合已扩展，不能以合入时的 v1 枚举代替当前 plan。后续主干上下文不另列他人 PR，也不改变本人 PR 的归属或规模。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、OSS、浏览器或平台验收；下方带日期内容保留历史，重叠口径以本节为准。

## 锁与收敛边界，2026-11-14

main `7fab512f79d9`：本周累计 37 个本人 PR，36 merged / 1 open。[#17047](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md)/[#17058](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md)/[#17064](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17064.md) 的 pack-aware readers、OSS 读热路径/独立开关与单 exec 分发均已合入，不再是候选；[#16837](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用冷归档仍当前 open diff，不能作为 main 能力承诺。主干唯一 V1 46 表/reader 5，候选旧基底 42 表/reader 6 不是兼容证明。

[#17069](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17069.md) 为普通可见 Session 避开 pin 二级索引锁，collector 用 current read 保 lease 可见性，absent root 的主键 gap 仍在。[#17072](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17072.md) 去 binding 热路径 catalog probe/重复 root 锁；[#17074](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17074.md) 同步 rename 去 tenant guard。[#17075](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17075.md) 删 schema 纯转发 alias；[#17073](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17073.md) 仅盘点 claim mirror/guard，镜像仍保留。[#17139](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17139.md) 补嵌入 scheduler 回归、删旧 tag repair；API/模块等收敛仍属设计，不是已落地能力。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/仓外宿主或平台验收。下方日期段保留历史，重叠状态、表数、锁/读取和分发边界以本节为准。

## CSI、pack 与同步标题边界，2026-11-13

main `19c6af15b730`：本周累计 31 个本人 PR，27 merged / 4 open。[#16953](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) InMemory 三 repository 退役及 JDBC/H2 fixture 已合入；H2 不代表 MySQL/Hosted 验收。[#16956](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16956.md)/[#16981](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16981.md) 统一 CSI record/candidate/body/command 为 128/16/256/384 KiB 并补 terminalHistory 上限，保 canonical/digest。[#16957](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16957.md) 删除无调用 snapshot/log reader，[#16984](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16984.md) 同步正文删除前置清单。

[#16983](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16983.md) 已加 pack builder_id/十分钟租约和事务行数围栏；CSI direct readers 尚未全部 pack-aware，不能开启正文删除。[#17006](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17006.md)/[#17043](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17043.md) 已改 SQL 同步标题权威，Harness 提交后尽力同步，新 revision 才通知。[#17044](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17044.md) 清理元清单测试并隔离九个专属 profile 的 unit 执行。

[#16837](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用冷归档、[#17047](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md) pack-aware CSI 读取、[#17058](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md) OSS 热路径/独立开关和池默认值、[#17064](../weekly-report/2026-11-09_2026-11-15/implementations/pr-17064.md) 单 exec 分发仍为当前 open diff，不能作为 main 能力承诺。主干唯一 V1/44 表、reader 5，候选旧基底和 reader 不能充当兼容证明。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方旧日期内容保留历史；重叠的状态、预算、路径与实现边界以本节为准。

## 主干存储与生命周期边界，2026-11-12

main `3c0140f98c26`：本周累计 20 个本人 PR，18 merged / 2 open。[#16840](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16840.md) publication 统一异步受理；[#16868](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16868.md) 已落地超限资源 OSS 外置和 journal pack，复用原 ToolPublicationObjectStore，默认关闭。[#16882](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16882.md) 已落地业务扩展来源与不可变归档 SPI。

[#16910](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16910.md) 退役证据改原 Session 范围并删除全库 inventory；[#16923](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16923.md)/[#16934](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16934.md) 修证据正文/公共 proof 的真实 base64 上限；[#16928](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16928.md) 删除无调用 catalog/READY helper。[#16922](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16922.md) 已拆 Broker 续租、release 与 drain；[#16826](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16826.md) 错误解析、存储 Skill 冲突词汇与 cause/stdout 修正已合入，不含取消键回收。

[#16837](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 通用对象 SPI/冷归档仍旧基底 open，不等于主干 OSS pack；[#16936](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16936.md) fence 引擎提取已合入；[#16953](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) InMemory repository 退役也仅当前 open diff，不能作为 main 能力承诺。主干唯一 V1/44 表、reader 5；候选表数/reader 不能证明兼容。

本次只核代码、diff、文件和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台故障验收。下方旧日期内容保留历史；与本节重叠的状态、schema、已删除路径和实现边界以本节为准。

## 私有旁路查询与存储候选，2026-11-11

main `74b8cde46612`：W46 累计 10 个本人 PR，8 merged / 2 open。[#16758](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16758.md) 私有 BTW/Recap 已合入，账本按 actor 隔离、冻结主历史后无工具执行，不恢复主 Runtime；服务端与自动 Recap 默认关闭，见[客户端](managed-agents/managed-agent-client-surfaces.md)、[存储](managed-agents/managed-agent-session-storage.md)与 [SDK](sdk.md)。[#16723](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 非空短浏览器 token 保原签名/凭据隔离。

[#16759](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16759.md) 将 23 个 JDBC 实现改 Jdbc 前缀，接口不改；[#16763](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16763.md) 统一 Harness token/依赖，见[配置与扩展](managed-agents/managed-agent-config-extensions.md)；[#16788](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16788.md) publisher mode 与 worker route plan 同源；[#16822](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16822.md) 仅清闲置构造器/helper；[#16827](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16827.md) 已合入请求内读取复用；[#16828](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16828.md) 已合入 proof/lookup/启动退避优化，均不扩大原事务或授权。细节见[存储事件架构](managed-agents/managed-agent-storage-event-architecture.md)、[自动任务](managed-agents/managed-agent-automation.md)与[恢复运维](managed-agents/managed-agent-recovery-operations.md)。

[#16826](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16826.md) 当前 open diff 只登记错误码/异常原因和 stdout 线程修正，最新 head 已撤取消键回收；[#16837](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 当前 open diff 才有不可变对象 SPI、资源外置、冷归档与受保护补热，默认关闭，不能作为 main 能力承诺。主干唯一 V1 为 42 张业务表、reader 5；冷归档候选也是 42 表但 reader 6，不是升级链或兼容证明。

本次只核静态代码、diff、文件与测试定义，未运行产品、CI、数据库、浏览器或平台验收。下方带日期内容保留历史；旧表数/reader 以及与本节重叠的状态以上述新快照为准，其他历史 PR 不因本次跨周纳入统计。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16641](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 模型/context 与 [#16642](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) activity 已合入，main reader floor 4/CSI /3；[#16498](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 已改目标最新 main，但 Tool v4/floor 5 仍 open。[#16475](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭，[#16499](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍只合入旧功能分支。

[#16500](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) archive/MCP 纯 prepare/preview、幂等发布和显式 apply 已合入；[#16638](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 原 Runtime Skill 扫描/快照/导入也已独立合入 main，source_changed 拒绝，不自动 apply。[#16647](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 个人 OAuth 已改目标 main、head 未变，仍 open；其旧基底重叠 diff 不能当净新增，候选 OAuth schema 尚未整合主干 Mem0 表。

[#16488](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 最终已合入 Mem0，合入提交标题虽保留 Holo，实际适配器为 Mem0；显式 memory_store_id、owner_only、原 receipt/unknown 与默认关闭保持，不隐式给 child/automation 继承。主干唯一 V1 当前为 40 张业务表，不含 OAuth 两表。

[#16723](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 已合入：独立 Managed Web 浏览器 token 取消 32 字节下限，仍先选参数/环境后 trim 并拒绝空白，签名密钥至少 32 个 UTF-8 字节，且不能与浏览器 token 共用。bearerAuth、原 Host/Origin 和签名代理不变，短 token 不代表安全部署。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 资源诊断已落主干，其余切片保分支状态，2026-11-09 周更

main `9da77be628da`：[#16640](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 已合入资源清单与直接 agent-trace，被动授权读取不 warm。[#16475](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭未合入，模型/活动拆为 [#16641](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md)/[#16642](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) 当前 open diff；[#16499](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍仅功能分支 merged，[#16498](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 当前测量 diff 仍基于旧诊断分支。[#16488](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 open diff 已由 Holo 改为 Mem0，默认关闭；[#16500](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 open diff 仅 archive/MCP 准备安装，Runtime Skill 和个人 OAuth 分别拆为 [#16638](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md)/[#16647](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md)，均依赖该分支。

周更补充：[#16500](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 的 MCP 地址/settings、编辑 timeout、canApply profile 与能力回退校验已更新；[#16641](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 对 contextWindowSize 明确正数或 null，并补共享拒绝 fixture。仍是当前 open diff，不改变上述 main/分支边界。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## W45 日更至 11-07，2026-11-08

main `a32684604a12`：本周 58 PR：54 merged / 4 open / 0 closed；其中 53 个已在 main，[#16499](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仅合入诊断功能分支。新增 [#16478](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16478.md)/[#16480](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16480.md) 收窄普通准入/operation 租约 guard，[#16484](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16484.md) 支持合格一层 LOCAL 子问题、原 mount handback/reacquire 与逐 Action 草稿。[#16485](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16485.md)/[#16486](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16486.md)/[#16503](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16503.md) 统一 key/摘要/JDBC/mapper，[#16501](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16501.md) 抽出 binding provision/recovery，[#16504](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16504.md)/[#16533](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16533.md)/[#16534](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16534.md)/[#16535](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16535.md) 仅整理类型引用。[#16475](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md)/[#16488](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md)/[#16498](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md)/[#16500](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 均为当前 open diff：诊断、个人 Holo 记忆、v4 执行方测量、自助扩展/OAuth 尚非 main；[#16498](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) base 也为诊断功能分支。 [持久诊断](managed-agents/managed-agent-diagnostics.md)区分主干和功能分支，不把合并状态当成部署证明。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## W45 日更至 11-06，2026-11-07

main `45cde869985a`：本周截至 11-06 创建的本人集合为 **42 PR：42 merged / 0 open / 0 closed**。[#16410](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16410.md) 普通 native snapshot writer 去两类 guard，CSI pin 例外保留；[#16415](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16415.md) 非 CSI execution control 仅在已有原 Session root 时省 guard，缺 root 回原路径，admission drain placement 仍在。[#16413](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16413.md) 命令快照成功摘要去重、轻回放加最新完整 slot 和默认 8 MiB 字节预算，单超大帧仍是例外。[#16433](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16433.md) 已接持久 question options v4/decision v2、原 continuation 与 WebShell 表单，限定普通根 Session、独占 batch，原题答 ID/revision 不放宽。[#16448](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16448.md) 宿主 automation 默认 true，显式 false/原 armed/gate/Session 权限不变。[#16445](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16445.md) 已合入：files/1 glob、shell/1 Todo 与普通 read_file.pages/冷恢复对齐，原 profile/权限边界保留。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实模型或平台测试；下方带日期内容保留历史口径。

## W45 日更至 11-05，2026-11-06

main `11f6163f0fd7`：截至 11-05 创建的本人集合为 **36 PR：36 merged / 0 open / 0 closed**。[#16318](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16318.md) 已合入阶段化容量恢复/Java 约定；最终线程池归 [#16330](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16330.md)：本地 operation 16、reader 64、stop 4，HTTP 32 worker+64 队列，不是旧候选 startup 32/dispatch 64。[#16327](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16327.md) 队列/创建按 Session/Workspace 首锁且保 Resident/默认扫描例外，[#16329](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16329.md) Session 命令共享存储准入。[#16335](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16335.md)/[#16354](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16354.md)/[#16370](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16370.md) 分别收窄普通 publication CAS、placement 与物理 storage 检查行锁；Session quota 精确，tenant bytes/active-captures 允许并发短暂超量。[#16369](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16369.md) 用原 Runtime Session pending 取代目录 exclusive rewind，未知不阻邻居但不重放原操作。[#16386](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16386.md) 已合入，SSH 点结算和精确 LOCAL 主 worktree preparation 成员共存已在 main，其他 maintenance 仍排他。

本次仅核文档与源码证据，未运行 Java、MySQL、Hosted、SSH/CSI、浏览器、压力或 CI 测试；下方带日期内容为历史快照。

## W45 日更至 11-04，2026-11-05

截至北京时间 11-04 创建的本人集合为 **28 PR：27 merged / 1 open / 0 closed**，对照 main `624d10532ab8`。[#16217](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16217.md)/[#16221](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16221.md) 把独立 resident/Harness 检查移出租户锁；[#16223](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16223.md)/[#16225](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16225.md)/[#16256](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16256.md)/[#16268](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16268.md) 以 Session-first、共享 storage admission 和 authority mirror 当前读缩小指定写路径的锁范围。rename 初次准入、CSI/lifecycle 和 [#16275](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16275.md) cleanup 仍有各自围栏，不是全面去锁。

[#16229](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16229.md) 只缓存本地成功文件能力探针；[#16240](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16240.md) 只刷新测试成员快照。[#16283](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16283.md)/[#16312](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16312.md) 将 Workspace 读取/内层 storage root 与持久 admission 分离、以新快照复核，不取消最终锁定受理。[#16288](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16288.md) 在内嵌 Druid 的每个新物理连接启用严格模式，catalog 只核 SESSION，不再要求或修改 GLOBAL。[#16296](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16296.md) 以当前审批行与 receipt 唯一键保 revision/事件原子性；[#16298](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16298.md) 在单次预算内先回收 Git 后代，未证停止仍阻止释放；[#16270](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16270.md) 保留 Gemini opaque 工具签名供流式、记录与重放。

此段 #16318 的旧 open 候选已由上方 2026-11-06 最终实现取代；线程池归 #16330，旧数值不再作为当前能力。

> **W45 日更，2026-11-04 main `da42e5714ad0`：** 截至北京时间 11-03 创建的本人集合为 12 PR（12 merged/0 open/0 closed）。[#16090](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16090.md)/[#16142](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16142.md) 保事务 facade 并拆/精简十 Agent、八 Journal 普通协作者，原资源/journal/head 原子性、afterCommit 和 owner/native 读取围栏保留。[#16139](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16139.md) 已合入同源真实事务 root/head 复用及执行轨迹/精确清单；[#16141](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16141.md) 已落地十三生产模块和五种可选 provider JAR，选中缺包拒绝。V1 仍 38 表，但 [#16143](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16143.md) 已改自增 id/业务 UNIQUE、is_ 列与无 FK，并要求全局和当前严格 SQL 模式，无旧 catalog 升级。

> [#16101](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16101.md) 只重接 Hosted 探针拥有者，不改生产取消；[#16099](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16099.md)/[#16114](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16114.md)/[#16134](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16134.md) 保 Javadoc、固定原 0.26.5 双补丁和 profile 归属。未由本次重新构建、验收或发布。

> **新增已合入：** [#16153](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16153.md) 将完整模型配置同事务加密，定义/恢复只持摘要、原 writer/lifecycle 私有读取，隔离宿主同名连接，不代表 UI 已有编辑器。[#16205](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16205.md) 以物理存储成员 CAS/排他 rewind 缩短执行准入；后续 [#16212](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16212.md) 已以 merge `da42e5714ad0` 落地共享上传成员/原 receipt 一次结算，未知结果保成员并只查原目标，不给维护或 rewind 旁路。相同 V1/表数不是混 writer/旧库兼容保证；本次未运行源码、CI、MySQL、Hosted 或平台门禁，下方带日期内容为历史快照。

> **W44 周更，2026-11-02 上午 main `dd020ddfcc25`：** 北京时间 10-26 至 11-01 创建集合为 29 PR（27 merged/1 open/1 closed）。[#15745](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15745.md) 的原身份主 Session worktree、[#15813](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15813.md) 的有界 activation 续租和 [#15839](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15839.md) 的原事务 recent/lookup 已合入。[#15870](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15870.md) 现已删除公共 ma_snapshot/SNAPSHOT owner，main 回到唯一 V1/38 业务表，默认消息页统一 live keyset；保留 NATIVE_SNAPSHOT/journal、读 lease/资源引用及活跃 Turn 证据，不物理删原事件。旧 transcript 十进制 cursor 必须丢弃，limit 为 1–100，live 成员范围不是冻结正文。

> [#15871](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15871.md) 已以 merge `f3af3dd8570e` 合入六生产 Maven 模块和 verification：SQL 在 persistence、OpenAPI/声明在 contracts、SDK/OSS/MQ 在 adapters，server/target 放 exec/维护产物，verification 不发布。最终 profile/测试资源传原 module/CLI 路径，不改变 38 表基线。[#15865](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15865.md) 的 Item/coveredSequence/SSE 去重仍在，旧显式 messages view/签名公共快照分支已被后续替代；[#15827](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15827.md) 只收窄持续数据库 CI 到 MySQL 8.4，不删除原 MariaDB 方言。

> **事件流与拆分补口已合入：** [#15952](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15952.md) 共享 Public/WebShell 私有投递循环，保秒/毫秒双投影、原 SSE ID/type、无 ID resync、权限复查及 overflow 补读，不包含已由上游提供的创建入口改造。[#15927](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15927.md) 最终除取消探针/独立普通与启用宿主 CI，还修复 SDK 空闲流异常映射，保留 typed reason/idleTimeout/原异常链，Broker 未知失败只增内部日志；不是纯测试变更，也不改生产取消算法。

> **Broker 工作流、dispatcher 与 Store 装配已合入：** [#16029](../weekly-report/2026-10-26_2026-11-01/implementations/pr-16029.md) 将本地绑定登记、执行 CAS、证据对账、恢复/后台 hold 和取消拆为同模块协作者，SQL 仍权威，原 generation/lease/UNKNOWN 边界与 facade 资源生命周期保留。[#16061](../weekly-report/2026-10-26_2026-11-01/implementations/pr-16061.md) 以 merge `1bdad7d4b794` 合入 Store 八个 final/构造注入引用，保必需/可选、lazy 事务代理与 standalone 区别，旧 setter 消费者须迁移。后续 [#16084](../weekly-report/2026-10-26_2026-11-01/implementations/pr-16084.md) 已以 merge `87c1918a6a26` 合入：reservation/真实 invocation、续租、v3 poll/SSH ACK 与取消接线共用独立 dispatcher，facade 保外部入口、装配及共享资源生命周期；取消 reservation 不等于停止物理执行，合入不等于平台验收。

> **一项 open、一项关闭未合入：** [#15879](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15879.md) head `2382bcce7d6b` 拟在独立 E2B adapter/唯一 Volume 上执行 files/前台 Shell，未知不另建，需原 worker proof 和原 sandbox 停止，见 [E2B 专题](managed-agents/managed-agent-external-runtime-e2b.md)；[#15696](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15696.md) 已关闭未合入，关闭前 head `194469a54723` 的旧目录/41 表完整历史、冻结 branch point 与异步消费者仅保留为历史方案。二者不作为已集成 main 或真实 Cloud/发行资格，关闭不等于完整历史目标已完成。本次只核源码/文档，未运行源码、MySQL、Hosted、模型或平台验收；下方带日期数字为历史快照。

> 此前 [#15729](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15729.md) 的正常平台回收/同租户数据保留和 [#15782](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15782.md) 的 Central 分发解耦保持：Pod 404/DELETE 不授权释放，OSS/GitHub 原 bytes/完整验证仍需独立确认，不证明生产发行或首装成功。

> 此前四项 merged 保持：[#15670](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15670.md) 隔离 Hosted store ID 与本地 transcript/恢复/PR timer、对齐前台 Shell 校验；[#15676](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15676.md) 完整发布 verify 不复用测试类 fork；[#15713](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15713.md) 下游按上游 canonical artifact ID 下载；[#15715](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15715.md) 仅同步初始化单连接 fixture，不改生产池。

> **W44 日更，2026-10-27 main `ca9d5f7ffab9`：** 10-26 创建的个人 PR 共 9 个、全部 merged，仍按创建周归属。[#15566](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15566.md) 增 journal 校验的派生终态索引；[#15569](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15569.md)/[#15599](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15599.md) 合入 native committed prefix 存储与 HTTP 消费，最终 diff 有重叠，不是两套恢复。[#15626](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15626.md) 则仅认证 sealed resume 一次转换本地 snapshot base+tail，format2/reader2 和未知替换 fence 保留；这些均不授权 journal/资源 GC 或未知执行重放。

> [#15586](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15586.md) 合入 LOCAL/SSH_LOCAL 8 MiB 上传，原 ID/目标/holder 对账、不覆盖文件；[#15588](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15588.md) 仅修上传准入 fixture。[#15608](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15608.md) 仅只读 attestation 在原 deadline 内重试一次 EOF，不重发 mutation。[#15616](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15616.md) 合并 UI 管理入口、退役 cwd 新提交路由，保留旧 operation 查询/结算。唯一 V1 仍 38 表；[#15585](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15585.md) 仅对齐 fixture，不能据此宣布 S1 通过。本次未执行源码、浏览器、MySQL/SSH/CSI 或部署验收；下方日期快照不覆盖这些新边界。

> **W43 周更，2026-10-26 上午 main `49569f16a5a3`：** 完整复核 10-19 至 10-25 创建集合，共 55 PR（51 merged/2 open/2 closed），仍按创建周归属。[#15449](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 已合入轮内消息队列；原 claim/提交消费与 blocked 丢弃后的迟到回执分开。[#15457](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15457.md) 已由文档候选演进为 resident 放置和工具准入修复，保留相同存储/Workspace 围栏与原 UNKNOWN，不授予 S2/S3 回收许可。[#15496](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15496.md) 修复 dialog/composer key 冲突；[#15497](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15497.md) 收窄后台声明到真实准入。[#15519](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15519.md) 已合入池资格工具，预检和公共 runner 不证明 placement/fault/capacity 通过。

> **扩展包已合入、默认关闭：** [#15490](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15490.md) 固定原始包/加密 settings/Session 精确 pin，通过唯一 config_install、双端 ACK 与原 Runtime 补偿；在队列 35 表上增三表，唯一 V1 当前 38 表，开发库重建，不承诺混版本兼容。仍 open 的是 [#15492](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15492.md) 实验单副本 Pod/可选网关与 [#15072](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15072.md) MCP 验收补测，不是共享池或生产 HA。下方旧日期中的 open/32 表按当时历史口径；本次只核对代码/文档，没有执行源码或真实环境门禁。

> **10-24 历史增量，2026-10-25 main `395c7a820a47`：** W43 当时 50 PR（45 merged/3 open/2 closed）。[#15448](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15448.md) 已合入 Session 便携规则与 Auto：规则 deny/ask/allow、空闲 CAS 和原 Turn 快照，显式人工下限不能由切模式绕过；该快照 V1 为 32 表。此前 [#15255](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15255.md) 共享 Harness 池已合入，Kubernetes/多进程 shutdown 资格不因合入自动通过。[#15449](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 轮内队列与 [#15457](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15457.md) 常驻范围在当时为 open，现已 merged，最终实现以上方最新日更为准。[#15459](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15459.md) zombie ready 前退休及 [#15460](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15460.md) activation 拒绝测试已合入。仅核对代码/文档，没有执行源码、浏览器、模型或真实环境门禁。

> **10-23 新建增量，2026-10-24 main `eeb853048aa3`：** [#15263](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15263.md) 已移除预发布兼容分支，将 V2–V17 折叠为唯一 V1/32 表；开发库重建，不维护旧迁移链或混版本 writer。下方旧编号段落按日期保留历史，不是当前部署指令。[#15330](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15330.md) 已统一公开 Shell/1（含 glob），默认 lifecycle v2，明确拒旧 Shell/2；[#15313](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15313.md) 已把受审批、HTTPS/公网限制的 web_fetch 接原 Runtime，结果各限 16 KiB 而非完整 Artifact。[#15331](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15331.md) 已统一 Managed 导航行和归档折叠区，不合并后端 authority。[#15255](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15255.md) 共享 Harness 池在该快照时 open，现已 merged，最终实现见最新日更；真实 shutdown/接管资格需另验。W43 累积 45 PR（41 merged/2 open/2 closed），本次仅文档/代码核验，未执行源码或真实环境门禁。

> **10-22 新建增量（已合入）：** [#15094](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15094.md) 统一 checkpoint 1 MiB 预算并显示恢复阻塞；[#15170](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15170.md) 将已结算工具历史按原引用闭包分页，仍保留原证据与总解码上限。[#15100](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15100.md) 接生命周期操作和固定水位阅读导出，非备份/完整工具结果；[#15104](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15104.md) V16 持久手动压缩，candidate 先提交再完成 Hook/应用，不重生成已保存摘要。[#15119](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15119.md) 允许空闲、授权 Session 管理已发布 MCP pin；[#15131](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15131.md) 原 prompt 恢复/cleanup 与确定证据续接，不重放未知工具。[#15171](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15171.md) V17 仅为合资格新 builtin root 默认公开一层子 Agent，固定实际模型/审批/Skills，旧 Session 不追溯开启；[#15200](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15200.md) 数据库 CI 使用独立双 server/fork，本地验证遵守聚焦预算。本次文档核验未执行这些源码或真实环境门禁。

> **W43 先前日更（2026-10-23，main `c61044fae46c`）：** 北京时间 10-19 至 10-22 累积 40 个个人 PR，37 merged/1 open/2 closed，见 [W43](../weekly-report/2026-10-19_2026-10-25/README.md)。[#14602](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14602.md) Skills、[#14603](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14603.md)/[#14679](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14679.md) wake、[#14604](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14604.md) 工具详情、[#14628](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14628.md)/[#14704](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14704.md) 8 MiB/图片、[#14639](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14639.md) LOCAL/SSH 文件引用、[#14695](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14695.md) CSI 冷恢复及 [#14710](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14710.md) Java 包边界均已合入；[#14698](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14698.md) 应用退役现已合入，main 为 32 表/V1–V17。本次仅独立核对 diff、changed files、关键调用与主干，未运行源码、浏览器、真实 MySQL/OSS/CSI/SSH/模型或部署验收。

> **10-20 新建增量：** [#14758](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14758.md) 撤出节点证据候选、只补常驻可信平台/验收文档；[#14761](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14761.md) 离线安装/冷启动 closed 未合入。[#14765](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14765.md) 最终独立实现 OWNER 显式空闲 Workspace 的 DRAINING 与原 UID/resourceVersion Pod 删除尝试，不清卷占用或宣称物理释放。[#14760](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14760.md)/[#14767](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14767.md) 分别压缩 activation/inbox 转换日志和索引权威历史，均不删除幂等/恢复事实；[#14762](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14762.md)/[#14766](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14766.md) 增加 MCP/媒体保留验证，[#14763](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14763.md) 从原 prompt 终态对账取消，[#14764](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14764.md) 保留欠账 cleanup 的原 Runtime/描述符。[#14816](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14816.md) 去重事件传输内部实现、[#14875](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14875.md) 隔离 Hosted MySQL 测试类；[#14916](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14916.md) 展示持久 MCP 目录，[#14920](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14920.md) 在精确 capability 下支持运行中改审批。代码/用例存在不等于本次运行或部署验收通过。

> **10-21 新建增量：** [#14930](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14930.md) 创建时冻结所选 daemon Workspace 启用的 Skills 正文，原 receipt/ref/digest 与幂等键贯穿恢复，不复制宿主 assets；[#14970](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14970.md) 默认关闭、原 OPEN/loopback 单用户切片导入已有项目（当前 signed 扩展见 #14928），登记仓库外根并验证原物理身份。[#14987](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14987.md) 将原 fenced 改名命令接 WebShell；[#15061](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15061.md) 只合入双链路统一导航，显式 Workspace/权限/pending 不回退另一后端。[#15026](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15026.md) V15 将普通 LOCAL/SSH_LOCAL 执行权改为每 Runtime Session 并发成员，undo 独占和维护 drain 保留；这是共享可变文件系统，不是隔离事务，旧 canonical 部署需停写排空切换。[#14928](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14928.md) 已合入精确版本下载、普通 daemon 前门/boot/延迟 ACP、安全模型目录和 signed loopback 项目导入；[#15040](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15040.md) 本身仍 closed 未合入，不用后续实现改写历史状态。[#15066](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15066.md) 故障门禁适配已合入；[#15072](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15072.md) 本地 MCP 两 Turn/close 验收仍 open。代码合入不表示本次运行源码/下载/发行或数据库/进程/部署验收。

> **归档说明：** 下方 W42 的状态/规模是周更时的历史快照；#14487/#14523/#14599 现已 merged，仍归 W42，不重复计入 W43。其旧 open head/验证不能代替最终版本。

按 **@doudouOUC 个人 PR** 口径汇总 [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) 的重点实现（2026-04 ~ 10），并结合代码整理详细技术方案。每篇含：背景动机 / 整体架构 / 子系统详解（带 `file:symbol` 锚点）/ 关键流程（mermaid 时序图、调用链、状态机）/ 设计决策与权衡 / 涉及 PR / 已知限制。

> 配套：逐 PR 的描述↔实现一致性 + 正确性审查见 [`../weekly-report/`](../weekly-report/README.md)。
> 口径：这里只保留 @doudouOUC 自己创建的 PR；其他作者 PR 不再作为本目录统计或专题入口。open/closed 未合入 PR 只作为方案记录，不能视为当前 `main` 已落地能力。

## 独立研究 / 原型方案

| 主题 | 文档 | 状态 | 一句话 |
|---|---|---|---|
| Managed Agents | [managed-agents/](managed-agents/README.md) | #12301/#12302/#12390/#12391/#12409/#12438/#12445/#12447/#12477/#12478/#12506/#12522/#12552/#12627/#12630/#12637/#12654 merged；#12458 closed superseded；#12358 open preview | 这些 PR 已落地 Broker/JDBC、attestation、持久恢复基础、v2 工具协议/Java HTTP 方法及 Hosted Harness Java client；后续主干另有 worker 工具路由与本地 provisioner 扩展，完整跨 Broker/产品链路仍需验收。 |

> 本节不计入下方按 @doudouOUC 个人 PR 汇总的 26 篇方案，也不代表完整 Hosted Runtime 已落地。

## 26 篇技术方案

> **daemon/serve** 与 **telemetry** 两块内容最多，已各自拆成文件夹（README 总览 + 多篇函数级深入子文档）；其余为单篇。

| 主题 | 文档 | 关键 PR | 一句话 |
|---|---|---|---|
| daemon/serve 模式 | [daemon-serve-mode/](daemon-serve-mode/README.md) | epic #4175 / #5977 / #5989 / #5995 / #6013 / #6031 / #6058 / #6098 / #6146 / #6253(closed) / #6263 / #6270 / #6292 / #6296 / #6297 / #6305 / #6309 / #6310 / #6314 / #6325 / #6335 / #6370 / #6394 / #6407 / #6410 / #6416 / #6482 / #6511 / #6525 / #6540 / #6558 / #6567 / #6598 / #6621 / #6625 / #6631 / #6635 / #6716 / #6717 / #6724 / #6740 / #6741 / #6743 / #6745 / #6769 / #6798 / #6825 / #6826 / #6833 / #6839 / #6844 / #6907 / #6910 / #6911 / #6912 / #6945 / #6950 / #6961 / #6969 / #7003 / #7005 / #7019 / #7145 / #7166(closed) / #7200 / #7237 / #7268 / #7386 / #7400 / #7453 / #7458 / #7463 / #7603 / #7619 / #7622 / #7754 / #7761 / #7767 / #7812 / #7821 / #7886 / #7894 / #7947 / #7967 / #7975 / #7976 / #7994 / #8002 / #8080 / #8093(closed draft) / #8245 / #8383 / #8387 / #8414 / #8415 / #8423 / #8450 / #8462 / #8469 / #8508 / #8572 / #8588 / #8620 / #8691 / #8743(design→#9055) / #8824(closed draft) / #8833 / #8852 / #8882 / #8890 / #8891 / #8892 / #8893 / #8911 / #8931 / #8932 / #8933 / #8939 / #8947 / #8954 / #8955 / #8990 / #9007 / #9042 / #9048(closed) / #9055 / #9134 / #9180 / #9181 / #9261 / #9341 / #9362 / #9366 / #9380 / #9396 / #9476 / #9512 / #9513 / #9563 / #9626 / #9665 / #9687 / #9738 / #9763 / #9819 / #9820 / #9838 / #9933 / #9976 / #9978 / #10142 / #10144 / #10179 / #10268 / #10269 / #10286(closed) / #10294 / #10300 / #10403 / #10418 / #10514 / #10554 / #10569 / #10576 / #10643 / #10706 / #10719 / #10751 / #10824 / #10828 / #10924 / #11015(open) / #11020 / #11053(closed) / #11054 / #11120 / #11143(closed) / #11207 / #11208 / #11285 / #11308 / #11309 / #11311 / #11322 / #11323 / #11339 / #11398 / #11428 / #11447 / #11455 / #11515 / #11653 / #11812 / #11911 / #11940 / #12008 / #12265 / #12353(open) | Mode B：agent core 常驻 HTTP daemon，多客户端经 REST+SSE 并发附着，ACP bridge 解耦；近期补 standalone serve fast path、daemon-managed channel worker、session archive、worker hardening、stderr credential redaction、NDJSON perf、status activity、ACP session settings isolation、preflight auth、session export/organization、batch load replay、settings cache、EventBus byte cap、prompt queue status、large pipe frame measurement、ACP `/tmp` local fallback、Phase 1/2a/2b/3/4 workspace runtime registry、settings reload signal、runtime env/total admission、bounded/paged/workspace transcript、multi-workspace live routing、secondary persisted/archived/organized/untrusted session catalog、workspace-qualified REST/ACP/Voice/session export/archive export、dynamic/persistent workspace registration、workspace-scoped organization mutation、channel worker reload/grouping/runtime control/startup diagnostics、recording failure visibility、legacy session owner-routing、runtime workspace removal、Todo stop guard、global deep health、stable daemon log rotation、extension management v2 事务方案、legacy session telemetry attribution、primary-only ownership guards、multi-workspace hardening closeout、ACP initialize profiling、single-writer session persistence、ACP preheat readiness、ACP/daemon P0a writer fence、workspace trust hot reload、detach attach-ref ledger、prompt terminal exactly-once 与 follow-up hardening、event epoch stale cursor detection、compaction attribution/degraded replay、Java daemon SDK reliability contract、#7603 Java follow-up hardening、#7619 epoch cursor review follow-up、#7622 EventBus/compaction resource hardening、Web Shell Voice composer workspace scoping、#7761 first-output benchmark、#7767 provider preload、#7812 managed writer shutdown、#7821 Todo Stop Guard continuation hardening、#7894 session writer lease opt-in、#7886 timestamp drift reconciliation、#7947 Serve large-text bounded read、#7967 已合入的 handle-bound range reader refactor、#7975 maintenance writer isolation、#7976 certified handoff、#7994 dispatch metrics、#8002 byte-cursor paging、#8080 workspace skill status read model、#8093 resource budget foundation、#8245 已合入的 daemon memory budget reporting、#8383 已合入的 workspace text lineEnding metadata consistency、#8387 MCP unsafe replay guard、#8414 已合入的 live journal truncation recovery、#8415 已合入的 caller-supplied session id admission、#8423 已合入的 memory pressure observe mode、#8450 已合入的 ACP transport textual projection、#8462 active ACP child RSS aggregate、#8469 已合入的 repeated tool execution failure guard、#8508 已合入的 child heap partition status model、#8572 已合入的 REST SSE stream/client observability、#8588 已合入的 activeWork deep-health/lifecycle gate、#8620 已合入的 same-host daemon text read delegation、#8691 已合入的 safe session restore timeout / cleanup quarantine、#8833 已合入的 WebUI same-id attachment stale-work fencing、#8852 已合入的 approved external built-in text write host route、#8890 已合入的 Conversations runtime foundation、#8891 已合入的 WebShell shared session catalog scheduling、#8892 已合入的 persisted session catalog cache、#8893 已合入的非交互 OpenAI log housekeeping、#8911 已合入的 daemon ACP NDJSON buffers、#8931 已合入的 prompt-safe navigation、#8932 已合入的 continuation admission logs，以及 #8882/#8933/#8939/#8947/#8954/#8955/#8990 已合入 transactional switching、restore shape、same-session refresh/resource guard/session-list cancellation/prompt ownership closeout；#9042 已合入 background shell activeWork retention，#9134 已合入 active-work close 授权非破坏性、close/probe in-flight 与 definitive refusal 保留；#9007 已合入 ACP HTTP pre-attach budget，#9048 closed 仅记录 transactional resync/repair 观察；#9055 已把 #8743 selective restore 从 draft design 推进为 merged runtime 实现；#9180 已合入 Web Shell text file attachments 到 daemon prompt resource 投影；#9181 已合入 Conversations hidden runtime ownership、lifecycle release proof 与普通 workspace selector 隔离；#9261 已合入 workspace session live-state route/capability/SDK；#9362/#9366/#9380/#9396/#9476 已合入 runtime retryability、WebShell live-state consumer、child heap measurement、activity watermark 与 consumer；#9341/#9512/#9513/#9665/#9763 已合入 standalone source/identity primitives、archive race recovery、AUQ restore 与后续合法性 hardening，#9563 已合入 title refresh guard；#9626 已合入 persisted maintenance/conflict repair，#9687 已合入 per-session model restore，#9738 已合入 `serve --open-with-auth`；#9838/#9978/#10144 已合入 current-session task、standalone internal core 与 empty-session persistence，#10142/#10179 已合入 process-tree/public API；#10268/#10269/#10294/#10300/#10403/#10418 已合入 initialization deadline、provider runtime sync、standalone SDK、writer cleanup、trusted-loopback authority 与显式 WebUI context，#10514/#10554/#10569/#10576/#10706/#10719/#10824 已合入，#10286 已关闭且由 #10300 取代；#10643/#10751/#10924/#11207 已分别合入 worktree isolation、turn-navigation Phase 1、mandatory writer fence与relaxed Conversations runtime cutover；#10828/#11020 为 merged docs-only design，#11015 为 open worktree reset，#11053/#11143 为 closed未合入方案，#11054/#11208 已合入 separate-store Phase 2A 与连续历史/compact rail，#11120 已合入 close-probe抑制，#11285 已合入housekeeping fail-fast；#11308/#11309/#11322/#11323/#11339已合入managed route恢复、worktree删除回收、导航timer/首帧请求修复与五秒live-state轮询，#11311已合入generic MCP审批预览，#11398已合入浏览器通知基础，#11428已解耦workspace注册/child建模/Channel事务预算常量，#11455已合入显式ACP submitted prompt producer，#11515已交付默认256注册、800 total session、扩展store与25 Channel owner准入，#11447已交付通知内容与点击导航，#11653已修复ACP child heap无限cgroup哨兵，#11812已补普通HTTP非回环standalone create的安全UUID v4 fallback；#11911已提供显式`admit`数量准入，#11940已在首次拒绝后回收一个零session warm child，#12008已合入用户确认停止loaded runtime的恢复链；#12265已合入fixed-heap校准证据，生产heap ceiling仍未启用；#12353是open opt-in enforcement draft。 |
| telemetry 可观测性 | [telemetry-observability/](telemetry-observability/README.md) | epic #3731 / #4384 / #5960 / #6263 / #6335 / #6907 / #6969 / #7003 / #7145 / #7276 / #7447(closed) / #7456 / #7536 / #7558 / #7635 / #7650 / #7667 / #7921 / #8150 / #8176 / #8180 / #8469 / #8572 / #8691 / #8743(design→#9055) / #9055 / #8862 / #8893 / #8932 / #9039 / #9077 / #9084 / #9107 / #9121 / #10016 | 层级 span 树、上下文传播、OTLP 路由、敏感属性门控、daemon 端到端追踪、event-loop lag / pipe metrics、大帧低敏归因、cold first-session trace 分解、bounded daemon/access log status、legacy session workspace route catalog/late-bound workspace hash、ACP initialize startup profile、telemetry 文档/schema 对齐、#7276 的 lazy SDK facade 与 OTLP protocol chain split（#7447 closed 早期方案由 #7276/#7456 承接）、#7456 的 daemon metrics init ordering 测试和 `metricReader` asymmetry 注释、#7536 GenAI/ARMS metadata 字段对齐、#7635 request 参数字段对齐、#7650 OpenAI empty stream usage preservation、#7667 GenAI content/tool sensitive span fields、#7921 ARMS `gen_ai.user.id` opt-in、#8150 standard first-chunk span latency、#8176 tool-call terminal status normalization、#8180 已合入的 tool execution outcome、#8469 已合入的 repeated tool execution failure guard telemetry、#8572 已合入的 REST SSE stream lifecycle/slow-client/resync/close telemetry、#8691 已合入的 restore timeout/late result/cleanup quarantine stage telemetry、#8862/#8893 已合入的 interactive + non-interactive OpenAI API log retention、#8932 已合入的 continuation admission 结构化日志、#9039 已合入的 privacy-safe tool-result boundary diagnostics、#9077 已合入的 request-scoped OTel session ownership、#9084 已合入的 daemon log trace/span correlation、#9107 已合入的 main agent invocation tracing，以及 #9121 已合入的 main-agent tracing edge-case follow-up；#9055 已把 #8743 selective restore telemetry 口径推进到 merged runtime；#10016 已合入 bounded `qwen-code.context.usage` private span attribute。 |
| Channel adapters | [channel-adapters.md](channel-adapters.md) | #5978 / #6031 / #6098 / #6165 / #6182 / #6309 / #6598 / #6635 / #6741 / #6950 / #7019 / #10145 / #10198 / #10420 / #10574 / #10643 / #11015(open) / #11308 / #11309 | `ChannelAgentBridge` adapter-facing 合约，把 channel adapter 从具体 `AcpBridge` 实现中解耦；daemon-managed channel worker 由 `qwen serve --channel` 托管，并补 prompt turn barrier、session listing、batch load replay、settings reload、multi-workspace worker grouping、runtime daemon channel control、startup failure diagnostics 和 ownership hardening，并用 async-local reply context 与 session-scoped typing修复same-chat并发投递；#10198/#10420/#10574已合入owner-scoped命名任务、delivery attribution与running-task并发控制，#10643已合入worktree isolation；#11015仍为open ownership-transfer reset；#11308/#11309已合入worktree route cold restore与ownership-verified delete cleanup。 |
| conversation rewind | [conversation-rewind.md](conversation-rewind.md) | #3441 #4064 #4216 #4122 #3622 #4580 #4820 #4897 #5057 #5141 #6826 #7185 | double-ESC/`/rewind` 回退历史、文件恢复、snapshot 持久化、supported `sed -i` tracking、HTTP rewind 端点、multi-workspace owner routing、persisted branch inspection 与 resume 边界。 |
| 原子文件写 | [atomic-file-write.md](atomic-file-write.md) | #4096 #4333 #4431 #8428 | temp+rename+fsync 原子写，铺开到 credentials、memory、config、JSONL，并补 uid 保留边界；#8428 补 `write_file` prior-read guidance，避免模型把未确认的新建请求当作可盲写目标。 |
| CLI 启动性能 | [cli-startup-performance.md](cli-startup-performance.md) | #3318 #3319 #3297 #3232 #6349 #7145 #7182 #7276 #7447(closed) #7455 #7512 #7558 #7594 #7686 #7747 #7761 #7767 #7820 #7825 #7994 | API 预连接、早期输入捕获、工具懒注册、启动 profiler；#6349 补 `GeminiClient.startChat()` session-start profiler；#7145/#7182 补 ACP initialize profile 与 ACP startup static closure 瘦身；#7276/#7455/#7512 继续把 telemetry、undici、Google GenAI SDK 移出默认 cold path（#7447 closed 早期 telemetry lazy-loading 方案由 #7276/#7456 承接）；#7558 把 ACP telemetry init 后移到 initialize response 之后，#7594 让 ACP children 复用父进程 compile cache；#7686 将 `iconv-lite`、`@xterm/headless`、`simple-git` 改为首次真实使用时动态加载；#7747 用轻量 `jsonc-parser` editor 替换 `comment-json`；#7761 新增 daemon/ACP first-output latency benchmark，#7825/#7820 修 artifact schema 与 benchmark validity，#7767 在 ACP session creation 后预加载 lazy Provider，#7994 补 immediate prompt acceptance/user echo/provider dispatch 分段指标。 |
| SDK (Python/TS/Java) | [sdk.md](sdk.md) | #3494 #3685 #3832-3835 #4226 #4360 #7269 #7400 #7458 #7463 #7603 #7619 #8002 #8415 #8572 #8691 #8939 #9007 #9055 #9180 #9261 #9380 #9396 #9626 #10179 #10294 #10554 #10571 #10643 #10719 #10751 #11015(open) #11812 #11911 #12008 #12301 #12390 #12391 #12438 #12445 #12458(closed) #12477 #12478 #12522 #12552 #12627 #12637 #12654 #12353(open) | Python SDK（子进程+控制协议）、TS daemon event surface、PyPI 发布工具链、daemon protocol completion、REST SSE cleanup、prompt terminal exactly-once、epoch-aware cursor/reconnect、Java daemon transport alpha、#7603 Java event epoch / SSE / JSON reliability hardening、#7619 对 `state_resync_required.detail` 的 SDK 注释修正、#8002 的 TS daemon file read cursor paging 字段、#8415 已合入的 caller-supplied session id override capability gate 与 response verification、#8572 已合入的 REST SSE stream id / connect reason / previous stream lineage、#8691 已合入的 restoreSession timeout derivation 与 server budget fallback、#8939 已合入的 TS restore epoch / partial replay diagnostics 与 same-session refresh recovery 口径、#9007 已合入的 ACP HTTP pre-attach counters、#9055 selective restore 对既有 load/resume API 的兼容口径、#9180 已合入的本地 UI transcript file metadata，以及 #9261/#9380/#9396 已合入的 workspace session live-state TS SDK surface、child heap status types 与 live-state `updatedAt` optional field；#10179/#10294 已合入 standalone REST/SDK lifecycle，#10571 已合入 generic daemon JSON-RPC 5xx detail 保留；#9626/#10554 已合入 maintenance/user-language SDK，#10643 已合入 worktree attestation SDK，#10719 已合入 standalone options validator，#10751 已合入 turn-navigation SDK Phase 1，#11015 为 open worktree reset SDK，#11812已合入standalone HTTP UUID v4 fallback，#11911已增加count-admission status类型，#12008的runtime stop management surface已合入；#12301/#12390/#12391/#12438/#12445已依次交付Java Runtime Broker state、三表JDBC、Tool Execution内存状态、service core与第四表JDBC，#12458是closed平行实现，#12477/#12478已合入 correctness fixes，#12522/#12552/#12627/#12637/#12654已合入Java attestation client、本地进程采用、持久恢复基础、工具HTTP方法与Hosted Harness client；#12353是open heap enforcement status扩展，调用方不能提前依赖。 |
| monitor 事件工具 | [monitor-tool.md](monitor-tool.md) | #3684 #3726 #3792 #3933 #5165 | 长任务节流流式监控、MonitorRegistry owner-scoped 通知、batch drain 降 token waste、前台 shell 临近超时提示。 |
| 后台 agent/会话恢复 | [background-agent-resume.md](background-agent-resume.md) | #3739 #4222 #5972 #6502 | 背景 agent paused/resume、daemon session load/resume、subagent output-token display；broken parentUuid chain 恢复时显式展示不可恢复的 history gap。 |
| 上下文压缩 | [context-compression.md](context-compression.md) | #3879 #3985 #3872 #5042 #5111 #7323 #8464 | 反应式溢出压缩、会话记录瘦身、大工具结果外置、active tool result history 预算，并补最终 tool response batch finalization 与历史预算的边界关系；#8464 已合入，将历史工具结果清理目标改为 threshold/2 low watermark，并修正 pending batch 的 keep-recent accounting。 |
| 最终工具响应预算 | [tool-response-budget.md](tool-response-budget.md) | #7323 #7470 #8450 #9012 #9039 #11727 | 统一 Shell/MCP/generic producer artifact metadata 与 shared finalizer，在 interactive/headless/ACP/Agent/speculation 聚合边界约束发给模型且录制的 tool response batch；#11727已让执行自身预算检查的Shell正文跳过更低generic gate，并补metadata/timeout上界。 |
| Enterprise Memory Gateway | [enterprise-memory-gateway.md](enterprise-memory-gateway.md) | #7502(closed) / #7509(open) / #7505(open) / #7507(open) / #7508(open) / #7506(open) | 可选企业长期记忆集成：外部 Gateway + canonical PostgreSQL/RLS + semantic index + management/runtime planes + signed extension/Hook/MCP，Qwen Core 不承载企业身份、凭据或管理权限。 |
| Direct External Context | [external-context-provider.md](external-context-provider.md) | #7586 / #7877 / #8206 / #8352 / #8507 / #9068 / #10113 / #10149 / #10634 / #10653 / #11246 / #11311 / #11337 / #11397 / #11455 | 私有仓库绑定的外部上下文extension：管理员固定provider/corpus/credential，默认只读MCP下模型可显式调用 `context_search({query})`；#7877与#11246分别为direct profile和configurable Mem0 package提供opt-in `UserPromptSubmit.submitted_prompt` Auto Recall，结果均以bounded untrusted context注入；#10634/#10653已合入administrator-owned dialect runtime与分发，#11246已合入独立v3 Hook，#11311已合入独立v4 daemon writer与generic MCP审批参数预览，#11337/#11397已合入v5显式删除及DELETE响应兼容；#11455已合入逐请求声明、public/private trust转发与fresh非channel ACP producer。 |
| Mobile MCP | [mobile-mcp.md](mobile-mcp.md) | #8311(closed) | 独立发布的 `@qwen-code/mobile-mcp` 关闭前 diff 曾将运行时基线提升到 Node.js 22，升级 MCP SDK 1.30.0，并用 `@hono/node-server` `^2.0.12` 移除 Hono 1.x advisory path；同时记录 split-Zod type bridge、release bump 与 CI follow-up。 |
| 工具调用 ID 完整性 | [tool-call-id-integrity.md](tool-call-id-integrity.md) | #5107 #5624 #9435 #9436 | OpenAI-compatible provider 的 `tool_call.id` 规范化、去重执行、dangling replay 终止化、duplicate provider id 可见 loop-detected stop 与参数敏感 replay 判定。 |
| Diff 渲染与变更统计 | [diff-rendering.md](diff-rendering.md) | #6141 | edit/write/shell 等工具的 whitespace-only diff 不再显示为 “No changes detected”，diff stat 也按 smart fallback 统计。 |
| 文件读取 / 大文本范围 / PDF 预算 | [file-reading.md](file-reading.md) | #6404 / #6409 / #6585 / #6846 / #7947 / #7967 / #8002 / #8383 / #13776 | 大文本范围读取与 PDF 读取预算：Core 超过旧 10MB 文本 guard 时返回有界行范围，大型 PDF 不带 `pages` 时返回 guidance/reference；文本提取失败或单页超预算时可用 bounded PDF vision bridge fallback；#7947 让 Serve workspace `/file` 返回 bounded 大文本窗口，#7967/#8002/#8383 已合入 handle reader、cursor 和 lineEnding 修复。#13776 已合入 Linux/macOS inline 非空普通文件的单 descriptor 与 PDF FD 继承，保留特殊/空文件与其它 path 兼容及同 inode 可变边界。 |
| Shell 工具执行语义 | [shell-tool.md](shell-tool.md) | #6864 / #6876 / #7053 / #7172 / #11727 | 前台shell timeout、静默心跳与安全三态保持一致；#11727已新增producer预算标记，避免默认配置下generic gate抢先丢掉Shell尾部终态。 |
| Linux 内核沙箱 | [linux-kernel-sandbox.md](linux-kernel-sandbox.md) | #11614/#12067/#12269(merged) / #11981(closed) / #12064/#12267/#12278(open) | #11614 已合入 whole-CLI bwrap，#12067/#12269已合入 execution foundation 与内部 runtime integration；#11981真实Linux CI已关闭未合入，#12064是总体参考，#12267是公开cutover，#12278是open-network-only的Landlock partial fallback，后三者未进入`main`。 |
| Scheduled Tasks | [scheduled-tasks.md](scheduled-tasks.md) | #9838 / #10144 / #10828 / #10924 / #11207 | 已合入current-session reuse、empty-session persistence与relaxed ownership task设计；#10924提供mandatory lease/controller-binding fence，#11207已完成新版daemon global-owner runtime cutover，不改变at-least-once dispatch窗口。 |
| Review 信任状态 | [review-trusted-state.md](review-trusted-state.md) | #12491(merged) | 将 review lease/base-tree 权威记录移到 `$QWEN_HOME`，旧工作区路径仅作兼容镜像。 |
| 系统提示词指引 | [system-prompt-guidance.md](system-prompt-guidance.md) | #12360/#12546/#12784(merged) | 三轮去重及结构断言已合入；结构测试不等于真实模型 A/B。 |
| 诊断 / creator skills | [diagnostic-skills.md](diagnostic-skills.md) | #3404 #4133 #3079 #6117 #6233(closed) | `/doctor` 代码命令、`/stuck` 诊断技能、`/batch` prompt 技能、ACP/non-interactive `/skills` 列表输出；disabled skill wire/filtering 仅为 #6233 closed 方案记录。 |
| Hooks / submitted prompt provenance | [hooks.md](hooks.md) | #7762 / #7877 / #10100 / #10288 / #10512(closed) / #11455 | `UserPromptSubmit.submitted_prompt` 保留扩展前 provenance；#10100 已合入 command hook process-group ownership、TERM→KILL 与 bounded stream drain；#10288 已合入 staged-input + detached supervisor 的 fire-and-forget 生命周期，#10512 closed hardening 未进入 `main`；#11455已合入WebShell/显式ACP逐请求声明与daemon trust边界，缺失时不从request text推断。 |
| auth/provider | [auth-providers.md](auth-providers.md) | #3212 #3495 #3623 #3624 #4255 #4291 #4305 #5179 #5638 #5769 #8862 #8893 #10269 | provider 配置、apiKey 保留、auth status 识别、device-flow、workspace provider defaults、重复 display name 消歧、OpenAI-compatible API log retention，以及已合入的 provider mutation runtime sync。 |
| 权限系统 | [permission-system.md](permission-system.md) | #3467 #3726 #4335 #5085 #5105 #5218 #5258 #5260 #5743 #6026 #6087 #6138 #6967 #7053 #7172 #7248 #7295 #7744 #8636 #9933 | 规则解析与畸形规则守卫、多客户端权限协调、ACP 取消停止语义、workspace permissions API、subagent approval-mode override、subagent plan lifecycle tool 阻断、plan-required teammate leader approval、main-session `exit_plan_mode` 显式用户批准、shell 三态事实层、Plan mode shell routing、`enter_plan_mode` 执行边界、权限等待期间 abort-aware stopReason 保留、手动退出 Plan 后的 per-conversation one-shot notice delivery、#8636 的 read-file 默认权限 symlink canonicalization，以及 #9933 将普通权限/AUQ 默认 timeout 改为 disabled、正数显式配置保持可用。 |

> W35 daemon follow-up：#9819/#9820/#9838/#9933/#9976/#9978/#10142/#10144/#10179/#10268/#10269/#10294/#10300/#10403/#10418 已合入 Live identity、close hold、current-session task、permission timeout、channel liveness、standalone internal/public lifecycle、ACP process-tree、empty-session persistence、初始化 deadline、provider runtime sync、writer cleanup、trusted-loopback authority、standalone SDK 与显式 WebUI context；#10514 已合入 WebShell runtime，#10554 已合入 user-language sync，#10286 closed 仅记录被替代方案。
>
> W35 telemetry/channel/external-context follow-up：#10016/#10100/#10113/#10142/#10145/#10149/#10179/#10198/#10269/#10288/#10294/#10300/#10403/#10418/#10420 已合入 context usage、hook/ACP process tree、Mem0 design/runtime、same-chat delivery、standalone public API/SDK/provider context、provider sync、writer cleanup、trusted-loopback authority 与 named-task attribution；#10514/#10554 已合入 runtime，#10512 closed 未合入，不能视为 `main` 能力。
>
> W36 最终 follow-up：#10643/#10751/#10924 已合入 worktree isolation、turn-navigation Phase 1 与 mandatory Conversations writer fence；#11020 已合入 Phase 2 docs-only设计，#11054 已合入 separate-store Phase 2A，#11120 已合入 failed close-probe抑制；#11015仍为 open worktree reset，#10786/#11053/#11143 closed未合入。
>
> W37 最终 follow-up：#11207已合入relaxed Conversations runtime cutover，#11208/#11322/#11323已交付连续历史/compact rail与交互收口，#11246/#11311/#11337/#11397已合入Mem0 Auto Recall/写入/删除与DELETE兼容，#11308/#11309已合入Channel worktree恢复/回收，#11339已合入五秒live-state轮询，#11398/#11447已交付浏览器通知基础、内容与点击导航，#11428/#11515已完成容量owner解耦与默认256注册，#11653已修复ACP child heap无限cgroup哨兵，#11727已交付Shell producer预算单一决策；#11614已合入whole-CLI Linux bwrap backend。
>
> W38 最终 follow-up：#11812已合入普通HTTP非回环standalone UUID fallback；#11911/#11940/#12008已完成ACP child数量准入、零session自动回收和loaded runtime用户确认stop，#12265已合入fixed-heap校准证据，#12353仍只是opt-in enforcement draft。#11960已合入MCP App资源失败可见fallback。Linux sandbox方面，#12067/#12269已合入foundation与内部runtime integration；#11981已关闭未合入，#12064是总体draft，#12267是已在`main`重基线的公开cutover，#12278仍叠加在其pre-review-fix commit。Managed Agents方面，#12301/#12302已合入独立state/record foundations，#12358加入durable Runtime recovery但仍是必须拆分的超大preview。#12360精简系统提示词并移除headless冲突示例，但真实模型A/B未验证。#11781/#11819/#11938只修构建或CI。
>
> W39 当前 follow-up：#12374已把session debug日志纳入interactive housekeeping，但不覆盖headless/ACP/serve主动清理。Managed Runtime方面，#12390/#12391/#12438/#12445已依次合入Binding/Session JDBC、Tool Execution状态、service core与第四表持久账本，#12458作为平行实现关闭并由#12445取代；#12477/#12478已合入dispatch owner最终fence及JDBC时区/存储精度修复。#12409/#12447/#12506/#12522/#12552/#12627/#12630/#12637/#12654已合入私有协议、attestation、持久恢复基础、工具契约/Java HTTP 方法及Hosted Harness Java client；后续主干已挂载worker工具路由并扩展本地provisioner，完整跨Broker/产品链路仍需验收。#12491已合入review权威状态迁移；#12546第二轮提示词去重已合入，真实模型A/B未验证。

> **W39–W42 历史补录（2026-10-13）：** Managed Agents 的 Hosted 控制面、Workspace/W1/生命周期、完整工具结果和实验 CSI 状态见 [当前总览](managed-agents/README.md)。当时 #13526/#13642 open；当前 #13642 已 merged，仍归 W41。#13654 异步 verifier 已合入但默认关闭，#13673 原 Hook 退休恢复和 #13674 强制审批的公开前台 Shell 已合入。#12783 中文设置文案、#12784 提示词去重及 #13119/#13140/#13293 settings staging/恢复身份/权限与 sandbox flush 为既有可靠性修复，逐条路径和验证见 [周报](../weekly-report/README.md)。

> **W42 周更归档（2026-10-19，主干 `79362c2ecc21`）：** 完整创建周共 43 PR（37 merged/4 open/2 closed）。既有实现保持，#14484 保存定义审批、#14526 单 run 取消、#14531 Plan/内联附件已 merged；#14290 搜索、#14487 私有 CSI 文件、#14523 回执完整恢复和 #14599 创建预热仍 open。#14141/#14174 closed 未合入。当前 V1–V10 不表示旧 DATETIME 库兼容升级；显式共享仍不等于 idle/硬预算/keep-warm 已交付，macOS 不支持可信整机 reboot。见 [Managed Agents](managed-agents/README.md)、[存储](managed-agents/managed-agent-storage-event-architecture.md)、[JDBC 中文](managed-agents/managed-runtime-broker-jdbc.zh-CN.md) / [English](managed-agents/managed-runtime-broker-jdbc.md)、[客户端](managed-agents/managed-agent-client-surfaces.md)、[恢复](managed-agents/managed-agent-recovery-operations.md)、[完整结果](managed-agents/managed-agent-tool-result-artifacts.zh-CN.md)和 [SDK](sdk.md)。本次仅文档审计，未运行源码、浏览器、MySQL/OSS/CSI/SSH/macOS 原生或部署门禁；前次 parser 结果保留原 revision，不挪用至新 main。

## 使用口径

- 查单个 PR 的最终实现，优先看对应周目录的 `implementations/pr-*.md`。
- 查跨 PR 能力演进，再看本目录的 feature 文档。
- 本目录只维护 @doudouOUC 个人 PR；其他作者 PR 即使属于同一 upstream feature，也不在这里继续追踪。

## 备注

- **跨主题 PR**：少量 PR 同时属于多个 feature（如 #3726 既是 monitor 工具也是权限命名空间；#4255/#4291/#4305 既属 daemon/serve 也属 auth；#4335 既属 daemon/serve 也属权限系统）——各文档从自身角度切入。
- **acp-bridge 抽包**（#4295/4298/4300/4304/4319/4334/4445）作为 daemon/serve 的内部分层，归入 [daemon-serve-mode/](daemon-serve-mode/README.md)（见其 07 子文档）。
- 每篇「已知限制」综合 weekly-report 的 review 发现（描述漂移、遗留缺口、待修项），便于直接对照跟进。

_生成于 2026-05-31；按个人 PR 口径更新于 2026-10-12_
