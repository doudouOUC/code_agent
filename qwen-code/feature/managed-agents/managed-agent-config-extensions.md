# Managed Agent：有效配置、初始化、Skills、MCP 与 Hooks

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

session-import.enabled仍默认false，启动校验Session Store、resources与对象存储。External Rules实际迁移是V29而非早期候选V28，最终匹配尝试/累计预算与64KiB完整层界限已校准。LOCAL/SSH自动Rules读取及多Workspace external pool仍open。

对照main `7efe2f06b0be`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。
- [#23731](https://github.com/QwenLM/qwen-code/pull/23731)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23731|PR #23731]]。
- [#23733](https://github.com/QwenLM/qwen-code/pull/23733)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23733|PR #23733]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

Java DirectModelSelection是宿主担保actor的非HTTP入口，grant限制新工作；目录reasoning声明和V26已补齐none，不再停留Harness消费者。Skill禁用默认false、Session/Turn冻结；External后台未设置变量时默认，显式只有1开启，其他值关闭。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23224](https://github.com/QwenLM/qwen-code/pull/23224)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23224|PR #23224]]。
- [#23228](https://github.com/QwenLM/qwen-code/pull/23228)（closed）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23228|PR #23228]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。
- [#23385](https://github.com/QwenLM/qwen-code/pull/23385)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23385|PR #23385]]。
- [#23401](https://github.com/QwenLM/qwen-code/pull/23401)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23401|PR #23401]]。
- [#23420](https://github.com/QwenLM/qwen-code/pull/23420)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23420|PR #23420]]。
- [#23433](https://github.com/QwenLM/qwen-code/pull/23433)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23433|PR #23433]]。
- [#23435](https://github.com/QwenLM/qwen-code/pull/23435)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23435|PR #23435]]。
- [#23461](https://github.com/QwenLM/qwen-code/pull/23461)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23461|PR #23461]]。
- [#23474](https://github.com/QwenLM/qwen-code/pull/23474)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23474|PR #23474]]。
- [#23479](https://github.com/QwenLM/qwen-code/pull/23479)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23479|PR #23479]]。
- [#23481](https://github.com/QwenLM/qwen-code/pull/23481)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23481|PR #23481]]。
- [#23490](https://github.com/QwenLM/qwen-code/pull/23490)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23490|PR #23490]]。
- [#23494](https://github.com/QwenLM/qwen-code/pull/23494)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23494|PR #23494]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

父reasoning取原sourcePromptId快照，命名子模型移除父目录window污染并选择最近支持tier。Harness支持声明模型thinking off，但Java动态目录仍无reasoning声明、CHECK仍不接受none；不可把消费者交付写成公开API已支持。host-instructions-enabled默认false；宿主选模型Java overload仅关闭前设计。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23130](https://github.com/QwenLM/qwen-code/pull/23130)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23130|PR #23130]]。
- [#23158](https://github.com/QwenLM/qwen-code/pull/23158)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23158|PR #23158]]。
- [#23185](https://github.com/QwenLM/qwen-code/pull/23185)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23185|PR #23185]]。
- [#23193](https://github.com/QwenLM/qwen-code/pull/23193)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23193|PR #23193]]。
- [#23224](https://github.com/QwenLM/qwen-code/pull/23224)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23224|PR #23224]]。
- [#23228](https://github.com/QwenLM/qwen-code/pull/23228)（closed）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23228|PR #23228]]。
- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。
- [#23287](https://github.com/QwenLM/qwen-code/pull/23287)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23287|PR #23287]]。
- [#23311](https://github.com/QwenLM/qwen-code/pull/23311)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23311|PR #23311]]。
- [#23326](https://github.com/QwenLM/qwen-code/pull/23326)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23326|PR #23326]]。
- [#23343](https://github.com/QwenLM/qwen-code/pull/23343)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23343|PR #23343]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

发布Agent创建options与内建Agent共用可见模型目录；显式选择优先于定义默认，不绕actor权限、Workspace或Harness能力。环境allowlist缺省空，最终键规则还拒绝TLS信任、配置重定向、执行器和秘密类名称，不是凭据渠道。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

平台来源文件在启动读清单/设置/digest，嵌入可自供唯一SPI；非空平台包缺扩展enabled或配置归档存储拒绝启动。动态模型目录由operator内部接口维护，目录不携带provider凭据，也不任意启用不明确gateway。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22781](https://github.com/QwenLM/qwen-code/pull/22781)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22781|PR #22781]]。
- [#22786](https://github.com/QwenLM/qwen-code/pull/22786)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22786|PR #22786]]。
- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22794](https://github.com/QwenLM/qwen-code/pull/22794)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22794|PR #22794]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22843](https://github.com/QwenLM/qwen-code/pull/22843)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22843|PR #22843]]。
- [#22847](https://github.com/QwenLM/qwen-code/pull/22847)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22847|PR #22847]]。
- [#22848](https://github.com/QwenLM/qwen-code/pull/22848)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22848|PR #22848]]。


## W52独立周更复核，2026-12-28

Hosted私网Hook需环境值严格为'true'，未设置则不允许；通用HookRunner省略新增参数时才从Config取策略，精确URL allowlist不变。Plan与压缩虽已合入，仍受原profile、owner及idle debt门禁；后续main的askUserQuestionEnabled是额外Session开关，不与这些能力混为一项。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22497](https://github.com/QwenLM/qwen-code/pull/22497)（open）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22497|PR #22497]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

Hook/MCP question已合，只有用户可答，顺序Hook也不能用allow改写后续看到的问题。Plan模式和idle-suspended压缩分别仍候选；配置Runtime owner的READY例外不扩为任意active owner。私网HTTP Hook开关仍候选且仅字面true。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：原questionsAdmitted一律排除Hook/MCP，使这些Session不能走持久question Action向用户确认。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22542](https://github.com/QwenLM/qwen-code/pull/22542)（closed）：此前候选希望独立递增API契约版本号；当前关闭快照的head/base比较已为空，仅保留历史单行变化。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22542|PR #22542]]。
- [#22654](https://github.com/QwenLM/qwen-code/pull/22654)（merged）：首Turn容量不足而从未提交，却被计作已有原生执行，阻止后续Turn或初始安装完成。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22654|PR #22654]]。
- [#22662](https://github.com/QwenLM/qwen-code/pull/22662)（open）：手动压缩只接受resident ACTIVE head，正常空闲SEALED/released Session被拒绝，重建attachment又可能误重提已执行压缩。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22662|PR #22662]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（open）：Plan准入按是否有Hook/MCP整体排除，配置owner空闲仍阻止政策修改；Hook allow不能替代用户批准退出Plan。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（open）：Hosted Worker未把已有HTTP Hook私网策略传给HookRunner，部署方无法显式允许内网回调。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)、[#22492](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22492.md)、[#22493](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22493.md)、[#22497](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22497.md)、[#22519](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22519.md)、[#22520](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22520.md)、[#22542](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22542.md)。

含workflows的包不再整体拒绝：compiler只登记presence，Runtime永远degraded workflows并提示不执行，其他组件按原能力激活。package拒绝reasons最多32条/每条512 code points，非法JSON省略，截断不等于脱敏。Chart两时限留空保600秒/1800秒。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22361](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22361.md)、[#22406](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22406.md)、[#22428](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22428.md)、[#22436](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22436.md)、[#22440](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22440.md)、[#22478](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)。

初始固定扩展按创建receipt允许首Turn先admit，真正submission仍等安装settled；同operation配置后续阶段可继续，不放宽不同operation或执行中任意配置。删除无效harness.heartbeat-interval不影响实际SQL续租；候选Chart actionParking同时控制Action/MCP但未合。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## External恢复、Drain交接与历史读优化，2026-12-25

北京时间12-24新增16个本人PR；W52累计72个，69 merged / 2 open / 1 closed，对照main `dbc335a20804`。69个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21999](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21999.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22063](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22069](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)、[#22185](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22185.md)、[#22210](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22210.md)、[#22252](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22252.md)、[#22257](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22257.md)、[#22260](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22260.md)、[#22268](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22268.md)。

分层Workspace指令由原候选变为main：V11保存catalog，首次按cwd pin、child继承，既有pin不实时改变。最终软链接去重按祖先作用域，root-only旧receipt保持重放兼容。已stopped扩展owner跨host可读取；仍运行owner不放宽boot/uptime证明。Chart drainTimeoutSeconds为空保45秒，可配1至999999整数。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 数据库时钟、流式降载与常驻事件，2026-12-24

北京时间12-23新增27个本人PR；W52累计56个，53 merged / 2 open / 1 closed，对照main `b9013c266de4`。53个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21999](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21999.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22063](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22069](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)。

Hosted显式开trusted streamReadBatching和cacheSafeParamsCaptureDisabled，不加载成不受信任workspace配置。每Session资源cache默认256条，QWEN_HOSTED_HARNESS_RESOURCE_CACHE_ENTRIES可调，32MiB总/4MiB单项仍保。分层指令候选分开限制收集file数量/总量与最终64KiB注入，main仍根指令pin；不把候选V11当已部署。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21841](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21841.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)。

phase-timings-persistence-enabled默认true；false只阻止新计时merge，历史读回/列验证/OTel独立。reasoningEffort需catalog modelId且在声明列表内，或完整加密modelConfig.generation_config.reasoning_effort；两种入口互斥。缺reasoning-effort/1拒绝，不静默降级；provider档位支持还会再次验证。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Journal合批、writer再准入与可选诊断候选，2026-12-22

北京时间12-21新增12个本人PR，归W52；9 merged / 3 open / 0 closed，对照main `932f68e11bf2`。9个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变各PR原始范围和创建周。

[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21738](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21738.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)。

21738候选只对所有未来成功且标compat的迁移放行结构子集，保已知schema严检，主干尚不具备该能力。21739候选默认true的phase-timings-persistence-enabled只控制诊断计时SQL，非OTel总开关；外管库可选两列校验与自动迁移分开，开回前补列。21800候选复用session-resources配置，不是无条件所有消息OSS化。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 压缩历史投影、诊断写入与大消息候选，2026-12-21

北京时间12-20新增10个本人PR，8 merged / 2 open；W51累计77 merged / 2 open / 0 closed，对照main `9d26a8cc75d1`。77个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21475](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)、[#21530](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21530.md)、[#21563](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21563.md)。

21530只设计云端JSONL异步导入、OSS直传、Harness解析与hot/cold分离，1GiB及V8均未交付。21563候选WriterGrant仅在配置与对象store齐备时广告sessionResourceObjects，64KiB以上至32MiB直接外置，其它保旧分块；不是公开投影全部外置。21475已合，仍限同步command UserPromptSubmit的exit2/旧blocking结果，不泛化所有Hook错误。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)、[#21312](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21312.md)、[#21313](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21313.md)、[#21342](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21342.md)、[#21475](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)。

localToolsDisabled只由host policy设置，Hosted模型Turn显式启用，普通CLI默认false，不从workspace settings开放新授权。窗口缓存仍只对可探测local endpoint且没有显式contextWindowSize覆盖时应用，API key按指纹区分。CHECK缺失放行已合；测试显式RR与真实session RC准入分开。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## guard锁序、分组Hooks与JDBC最终范围，2026-12-19

北京时间12-18新增7个本人PR，6 merged / 1 open；W51累计61 merged / 1 open / 0 closed，对照main `a13497a89386`。61个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20874](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21148](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21148.md)、[#21160](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21160.md)、[#21182](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21182.md)、[#21259](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21259.md)、[#21270](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21270.md)、[#21287](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21306](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21306.md)。

Managed pool和直连preflight施加strict及RC，catalog以真实session变量拒绝非RC。schema首次正式发布前允许原位改V1/re-pin并要求重建旧开发库，既有V2–V6保留。sequentialGroup只在sequential=true且非空时有效；新plan字段区分旧语义。JDBC由qwen.managed-agent.telemetry.enabled和active span控制，HTTP自动插桩开关仍独立。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 元数据快读、事件锁域与分支迁移，2026-12-18

北京时间12-17新增8个本人PR，7 merged / 1 open；W51累计52 merged / 3 open / 0 closed，对照main `a644f4695a81`。merged中50个在main，2个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)、[#21079](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21079.md)、[#21148](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21148.md)。

V4是dev分支迁移，当前main只含冻结V1；不要依候选/分支文档修改主干库。OAuth当前open diff只用持锁后await保存peer token与显式旧credentials消除测试计时竞态，没有生产认证行为改变。20934仍open，新增attempt executor接线不改变其JDBC开关和active-context前提。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## seal预算、游标推送与锁优化候选，2026-12-17

北京时间12-16新增10个本人PR，7 merged / 3 open；W51累计44 merged / 3 open / 0 closed，对照main `609b4b916fda`。merged中43个在main，1个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20842](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20842.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20874](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20874.md)、[#20927](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20927.md)、[#20934](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20934.md)。

镜像模式仍默认关闭，新增的是内部发布预算而非全局requestTimeout变更。async Hook在dev分支提前应答保250ms兜底与sync行为，main没有该窗口；cgroup事件化和stage日志仍为同分支候选。只读锁调整保Plan/approval revision和config_install守卫，未扩大扩展权限。JDBC候选同步配置参考：qwen.managed-agent.telemetry.enabled控制Managed pool spans，management.tracing.enabled控制HTTP自动插桩，非同一个开关。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 恢复镜像、流式收尾与Boot验收边界，2026-12-16

北京时间12-15新增14个本人PR均merged，W51累计37 merged / 0 open / 0 closed；对照main `cab776b00ca8`。本节替代旧日期重叠现状，保留原PR范围；四个原候选已合，历史候选措辞只记录旧快照。

[#20578](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20578.md)、[#20668](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20668.md)、[#20669](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)。

QWEN_HOSTED_RECOVERY_IMAGE仅接受publish/shadow/read，默认未设置；read不覆盖native snapshot或显式maxBytes路径。模块AGENTS规定docs-only检查、本地Java10分钟预算、JDK21/Maven3.8.9及V1冻结/V2+迁移。四个候选已合但不等于collector、浏览器或生产部署已验收。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20387](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20387.md)、[#20388](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20388.md)、[#20393](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20393.md)、[#20467](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20467.md)、[#20471](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20471.md)、[#20479](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20479.md)、[#20490](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20490.md)、[#20536](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20536.md)。

wake-bootstrap-shards默认16（1至256，1兼容原base）；producer-retry-buffer-capacity默认1024（0关闭，上限65536），最长派生LiteTopic名64。扩展skillStates按标准Qwen清单boolean默认过滤贡献，未配置true，禁用项仍参与校验/组件计数；不是权限授权。ACP会话入口默认auto而非强制WS，显式HTTP保留。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## W50独立周更复核，2026-12-14

北京时间12-14周一上午独立复核12-07至12-13完整创建周：99个 @doudouOUC PR，98 merged / 0 open / 1 closed；main `87934284a4e4`。本节替代较早日期的重叠现状，保留原始PR范围和历史正文。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#20223](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)。

创建、变更与读回的审批模式不能混为一张列表：pinned AgentDefinition创建仅编译模式；public Shell的创建yolo依赖approval-selection；external Shell仅default/auto-edit。变更校验selectableApprovalModes；不支持变更时只读回当前模式，已有auto在支持降级后仍可展示，但不能因此重新切入auto。拒绝带unsupported_approval_mode及availableApprovalModes。原tenant/actor、revision CAS和Workspace门槛不变。干净空闲挂起的SEALED/READY、released会话可在原审批入口变更策略，但须journal/activation及wake或seal证明匹配，且无活动Turn、待决Action、后台/parked持有、未结operation、保留Runtime、排队消息或清理债务；不唤醒Harness，不把head改成ACTIVE，原授权、revision CAS及通知保留。

本次只复核完整PR inventories/diff、固定heads及最新main并执行文档/源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、浏览器、provider或性能验收。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#20208](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20208.md)、[#20223](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)。

Harness heartbeat-interval默认0s只停Java attachment scheduled heartbeat；writer/activation、ingest和work-poll仍在。ACP shell只在对应服务存在时广告，clientMcpOverWs受client-files启用条件；ticket入口仍须认证actor。没有boot lease开关可启用。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#20039](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20039.md)、[#20052](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20052.md)、[#20067](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20067.md)、[#20097](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20097.md)、[#20126](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20126.md)。

QWEN_MANAGED_AGENT_ACTION_PARKING_IDLE_DELAY默认60s、范围1s–10m，裸数按秒且启用须wake。MQ enabled默认false、TLS默认true、AK/SK成对；metrics-export-enabled默认false，OTLP metrics只走HTTP/protobuf，Trace grpc共用base时需独立HTTP指标endpoint。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 指令固定、热路径降载与临时文本对账，2026-12-12

北京时间12-11新增13个本人PR，均merged；W50累计71个，70 merged / 0 open / 1 closed；main `d55e7fb88be6`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19917](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19917.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)。

Workspace READER读、OPERATOR写；个人trusted actor、租户默认和外部sync独立operator凭据。个人空串覆盖默认，LOCAL/SSH_LOCAL一次导入，显式ref仅create接受。events.delta-materialize-delay默认2s，0关闭；不存在本轮性能参数已部署结论。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 后台Trace、存储热锁与单次解码边界，2026-12-11

北京时间12-10新增18个本人PR：17 merged / 1 open / 0 closed；W50累计58个，56 merged / 1 open / 1 closed；main `7529f257a007`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19563](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19563.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19678](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19709](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)、[#19807](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19807.md)、[#19841](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19841.md)。

无新增telemetry启用开关，默认off。OTLP path补在query/fragment前，tracestate限制成员/键/value。原权限、对象链接与provider配置未被trace代替。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## Tracing、冷开恢复与P2-a最终范围，2026-12-10

北京时间12-09新增14个本人PR：13 merged / 0 open / 1 closed；W50累计40个，39 merged / 0 open / 1 closed；main `02e2dd895050`。本节覆盖下方旧日期中重叠的现状；关闭方案不算main能力，创建周和历史正文不移动。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19563](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19563.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19647](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19647.md)、[#19669](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19669.md)、[#19678](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19678.md)、[#19709](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19709.md)。

QWEN_MANAGED_AGENT_TELEMETRY_ENABLED默认false，内置traces支持HTTP/protobuf或grpc与endpoint/headers/采样；远端force-sampled默认true需评估采样量。Hosted skipStartupContext不移除Workspace历史，debug cold-open新增阶段且loop报告5秒；external workerVersion不做实际版本验证。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## ingest降载、ACP互通与Shell捕获，2026-12-09

北京时间12-08新增11个本人PR：10 merged / 1 open；W50累计26个，25 merged / 1 open / 0 closed；main `ad796ee67cdf`。本节明确覆盖下方旧日期中重叠的现状，保留原PR创建周及独立设计。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19493](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19493.md)、[#19538](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19538.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

QWEN_SERVE_DEBUG才开启Turn时间线，首事件不等于首token；retention旧enabled设置已无效并告警。外部Runtime保容器HOME，其他上下文不改。ACP参数兼容与当前P2-a支持范围独立于完整Daemon配置能力。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## W50首日：请求围栏、ACP与Hook输入，2026-12-08

北京时间12-07新建15个本人PR：13 merged / 2 open / 0 closed；主干对照 `5afe3392f9e7`。两个未合入PR仅登记当前open diff，本节覆盖下方旧日期中重叠的现状，不移动原创建周。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)。

Hook plan可从inline input改用inputRef；原input+Function messages合计预算仍为8MiB减预留，默认权限不变。ACP P0模式/模型操作复用原revision CAS与actor/Workspace授权。19409候选会让retention仅随Broker启用，旧独立开关不再是停清理入口；main仍保留默认关闭的独立开关。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 验证命令见实现页；历史正文及独立设计保留。


## W49 周更复核，2026-12-07

独立核验北京时间11-30至12-06完整创建周，87个本人PR：86 merged / 0 open / 1 closed；86个merged均在main `085539c608d7`。本节覆盖下方日更中重叠的现状，旧日期快照及原PR范围保留。

[#19280](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19280.md)、[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md)。

三个上限仍分离：maxSessions约束驻留/冷开claim，QWEN_HOSTED_HARNESS_MAX_TURNS约束Harness并发Turn交付，扩展agent maxTurns约束一次子代理模型执行的逻辑轮次。当前main补计recoveredTurn，不新增授权或提升审批模式。

本次周更不改变现有扩展权限默认关闭及publisher/白名单交集边界；原createdAt归属、模型轮次恢复和配置验证入口保留。

本次核对完整PR diff/changed files、固定head和最新main，仅执行文档与源码静态检查；未运行产品测试、构建、CI、MySQL、Hosted或部署/性能验收。验证入口见实现页。


## 请求预算、Turn槽位与模型轮次，2026-12-07

main `03ee6bfaef7f`；12-06新建本人PR新增7个，W49累计87个：84 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19270](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19270.md) 已合入：Session交付重启回复期限，leased fresh ingest可续排队；死holder修正仍open。

[#19280](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19280.md) 已合入：扩展maxTurns约束模型轮次，原prompt stamp延续恢复预算。

[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md) 已合入：可选并发Turn槽位门先保cancel/decision，parent等待child暂让槽。

三个上限独立：maxSessions是驻留/冷开claim门；QWEN_HOSTED_HARNESS_MAX_TURNS是单Harness并发Turn槽；扩展agent maxTurns是模型逻辑轮次预算。并发满槽250ms poll、parent等child让槽与drain缺字段均不扩大审批权限。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## Pull轮询、权限合入与ingest后续，2026-12-06

main `df5fbc2cd0a0`；12-05新建本人PR新增8个，W49累计80个：77 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19196](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19196.md) 已合入：chart可选maxSessions传入原CLI claim容量门。

[#19242](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19242.md) 已合入：Skill grants仅修事务可写性，原writer/policy授权不变。

[#19251](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19251.md) 已合入：到期Session请求不再启动，ingest重试退避但不改原围栏。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 已合入：默认关闭的策略门与Skill持久激活授权；19242修可写事务。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 已合入：声明/pin/发布者策略交集的MCP trust，显式规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 已合入：子代理模式受声明/父/策略上限，includeSubagents显式查询。

19196新增可选harness.maxSessions，空值不注入，合法数值整数1–999999999传入原CLI驻留claim门，不做驱逐。19169/19173/19176最终已合入但相关开关默认关闭，发布者/白名单/显式审批优先及child最低权限边界保留。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## 锁优化后续与扩展权限边界，2026-12-05

main `e474234acb96`；12-04新建本人PR日更，新增10个，W49累计72个：68 merged / 3 open / 1 closed。本节取代旧日期重叠现状，保留原PR和创建周。

[#19115](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19115.md) 关闭未合入：413分类与异常保真仅作历史方案观察。

[#19168](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19168.md) 已合入：显式caller deadline API贯穿source/poll准备；公共入口尚未传入。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 当前open diff：策略约束的allowedTools与先持久激活；main尚无该能力。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 当前open diff：trust须发布者/pin/策略授权，显式审批规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 当前open diff：子代理模式取声明/父/策略最低权限，SQL重验原launch。

[#19178](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19178.md) 已合入：MCP描述与可选发现总预算；不含trust权限候选。

19178 MCP description及可选100–300000ms discovery总预算已进入main，描述不改变审批；19169 allowedTools、19173 trust、19176子代理approvalMode仍open。后两项基于issue19157_support，分别记录，不把三个head拼成已合入方案。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、MCP实进程、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期历史及独立调度设计保留。

## Pull无TCP与多副本部署/恢复，2026-12-04

main `5376e2a4b495`；12-03新建本人PR日更，新增19个，W49累计62个：60 merged / 2 open / 0 closed。本节取代旧日期重叠现状，保留原PR范围和创建周。

[#19001](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19001.md) 已合入：认领前核验原Session能力，channel锁按holder隔离。

[#19002](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19002.md) 已合入：HTTP须显式opt-in，Store只能复用同一已验证origin。

[#19009](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19009.md) 已合入：内部connector独立TLS及bundle重载，默认不继承公共TLS。

[#19022](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19022.md) 已合入：SQL契约、lease/generation与跨副本readiness同步。

[#19031](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19031.md) 已合入：分离Java/Harness Deployment，内部HTTPS与CA最小挂载。

[#19054](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19054.md) 已合入：证书缺失升级拒绝、CA rollout、严格HTTP/Runtime组合。

[#19059](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19059.md) 已合入：channel契约重验、writer重叠lease及可诊断重试。

[#19063](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19063.md) 已合入：Pull模式无TCP，原Express handler经内存HTTP分发，健康/排空转文件。

[#19064](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19064.md) 已合入：首poll等待有效capabilities，当前main已用无TCP本地分发。

[#19085](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19085.md) 已合入：CI JDK21矩阵与gate选择，未宣称SDK最低运行版本提高。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 已合入：P6统一Hosted Pull，后续main已共享契约/无TCP；非部署验收。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 已合入：SQL ACP多副本关联/代际SSE及最终取消竞态处理；未独立验收。

当前Chart由19031拆分Java/Harness Deployment，后续19054默认内部HTTPS、缺失保留材料升级拒绝、CA checksum rollout；LOCAL Runtime仍只允单server副本。19063 Pull Harness无TCP，健康文件替代4170探针；独立Deployment/证书配置不是实际部署、HPA或mTLS身份验收。

本次核对完整changed files/patch、固定PR head和最新main，并执行文档引用/统计/源码静态审计。未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。 验证入口见实现页，旧日期历史及独立调度设计保留。

## P5交付与P6/ACP/内存候选边界，2026-12-03

main `d6a7128438d7`；本节为12-02新建PR日更，取代下方旧日期重叠现状，不改原PR范围或创建周。新增15个本人PR，W49累计43个：39 merged / 4 open / 0 closed。

[#18886](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18886.md) 已合入：参考 Chart 配空池与三项 pull/ingest 开关，readiness 纳入数据库和契约。

[#18902](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18902.md) 仅设计/测试合入：零成员组合发布门禁定义，不登记未执行的验收结果。

[#18915](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18915.md) 已合入：Runtime 准备/重试也消耗同一 claim 预算，补发布边界测试。

[#18926](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18926.md) 已合入：删除排空复用10秒窗口，等待原 Hook 的可验证结束。

[#18930](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18930.md) 已合入：pull-only 大包走交付时签名对象链接，原准备链与容量/期限保留。

[#18934](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18934.md) 已合入：32项内联消息批读与256MiB可配 body cache，保逐项完整性。

[#18942](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18942.md) 已合入：删除空 Session 预热，首 Turn 与 worktree 准备仍在。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 当前 open diff：已有 Pull-only 重构代码和配置清理，main 尚未删除 Push。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 当前 open diff：SQL连接/原请求关联、代际SSE与客户端重连；main仍进程内ACP试点。

[#18878](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18878.md) 已合入：CI单测配置解析/元数据扫描修复，未独立复验CI。

18886仅参考Chart打开pool/work-pull/first-placement/ingest并把db/harnessContract纳入readiness，两个Harness仍同Pod共享信任域。18942已移除sessionCreateWarm，首Turn准备仍在。18878已合入配置解析/元数据扫描修复，但未独立重验CI。P6新claim-deadline路径只是open候选。

本次核对完整 changed files/patch、固定 PR head 与最新 main，并执行文档引用、统计及源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、OSS、Kubernetes、provider、性能或浏览器验收。各验证入口见对应实现文档，保留下方旧日期历史及独立调度设计。

## P3/P5后续实现、ACP与CI边界，2026-12-02

main `0155cf6e140f`；本节为12-01新建PR日更，取代下方旧日期重叠现状，不改原PR范围/创建周。新增16个本人PR；W49累计28个，27 merged / 1 open / 0 closed。

[#18819](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18819.md) 仅设计合入：P5首发计划；后续实现与发布验收分开记录。

[#18825](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18825.md) 已合入：空池pull-only、首poller契约、可选readiness贡献及默认120秒claim期限。

[#18837](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18837.md) 已合入：数据库级需求数/最老年龄gauge，5秒缓存、失败NaN；非autoscaler。

[#18849](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18849.md) 已合入：认证HTTP/SSE ACP文本/permission试点，显式WebShell开关；多副本/完整协议待验。

[#18861](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18861.md) 已合入：仅MySQL job去重Broker单测，保两类Node producer和完整Failsafe。

[#18878](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18878.md) 当前open diff：Duration配置解析/可选依赖元数据扫描修复，未宣称main或CI已恢复。

[#18870](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18870.md) 已合入：holder上的side-query/client-files，路径限定剥凭据、原身份与nonce派生恢复。

空池pool需work-pull、ingest、first-placement及原Store/binding-key前置，默认开关仍关闭；120秒claim期限与harnessContract health不自动完成部署readiness配置。需求gauge为数据库全局值，各Java重复报告，跨副本应去重而非相加；5秒缓存、失败NaN，无autoscaler政策。

本次完整核对 changed files/patch、固定 PR head 与 main，执行文档引用/统计/源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、provider、性能或浏览器验收。 保留下方旧日期历史与独立调度设计。

## P1.2接线、P3前两步与外部Runtime恢复，2026-12-01

main `347961396523`；本节按11-30创建窗口整理，重叠现状取代下方旧日期“holder尚未接线”等口径，保留各PR原范围与历史。W49新增12个本人PR，均merged main；不移动旧周PR。

[#18688](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18688.md) 已合入：调用方HttpClient承载原SDK协商与调用，生命周期仍归调用方。

[#18690](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18690.md) 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。

[#18708](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18708.md) 已合入：ingest/能力门下允许池外poller，既有holder在关claim后仍可收请求。

[#18722](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18722.md) 仅设计合入：P3.0–3.3分片；后续容量/首次认领实现另案，不等于测量验收。

[#18725](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18725.md) 仅测试合入：开启pool使surface门真正挂载work routes，不改生产准入。

[#18728](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18728.md) 已合入：持久drain fence下重放原seed取得停机证明，不重新准入为READY。

[#18736](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18736.md) 已合入：可选常驻claim上限，去重resident/opening；不限制push create或驱逐。

[#18737](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18737.md) 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。

P3.1可选QWEN_HOSTED_HARNESS_MAX_SESSIONS只限制claim，resident/opening去重，不限制push create。P3.2首次放置开关默认false，须work-pull/ingest及近60秒报告空slot的first-placement/1 poller；无head用load:null，原create经通道，保30秒reservation/fallback与虚拟线程最多2秒SQL短等。P3.0/P3.3的测量/信号优化不据设计或合入声称完成。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## 公开Skills与pull配置边界，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

公开GET Session skills沿用WebShell读授权/no-store与metadata-only目录；Java harness-pull/event-ingest仍默认关闭，CLI work URL与instance为显式opt-in。此处不修改安装、模型执行或权限规则。

本次只做完整周分页、PR文件/patch与源码、格式/引用/命令静态复核；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。后续main事实不倒算为本周PR原始diff，也不新增窗口外/其他作者PR条目。

## P1.1 CLI、公开 Skills 与 P1.2 候选，2026-11-30

main `e890893740a8`；本节整理11-29日更，重叠状态和能力取代旧日期口径。

[#18624](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18624.md) 已合入：4线程offer、独立超时、同boot串行与100候选窗口；原容量/claim门不变。

[#18626](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md) 已合入：opt-in CLI广告/轮询、容量门、reservation去重与self-load，补齐P1.1；非P1.2去直连。

[#18674](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18674.md) 已合入：公开GET skills复用WebShell目录和读授权/no-store，仅metadata，不启动Harness。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md) 当前open：request持久化/凭据恢复、full poll与CLI executor已有代码，但feature广告/Java transport/reply面未齐。

18626已补work-pull/1广告与实际CLI loop：显式work URL/instance、cold-open余量、Bearer/契约、self-load、原reservation去重；Java harness-pull仍默认关闭，配置匹配后P1.1成立。18624隔离慢attempt并保同boot串行；18650仅给出跨Java/健康双Harness测试定义，P1.1仍可直连静态成员。此处取代旧日期“CLI poller尚缺”，不等价P1.2。

18682当前open diff不是空schema：有placement-fenced JDBC request、凭据redact/restore、full poll/显式pullHeld及CLI unary executor/events-push/watchdog；但未广告holder-channel/1，Java/SDK transport、reply HTTP和完整holder路由仍未接齐，不能承诺非成员/全量stream-free P1.2。

公开GET Session skills与旧WebShell POST共用READER_ACTOR/当前读授权和no-store目录，仅names/descriptions；初始/active配置来源沿用既有服务，不触发安装、Runtime/Harness或SDK发行。

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。

[#18557](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18557.md) 已合入：默认关闭的fresh ingest选择、原子RUNNING owner转交、取消优先认领和重放202推送；非全量无stream。

[#18559](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18559.md) 已合入：默认关闭MySQL-only GC wake，SQL任务权威和1秒polling兜底；不含全量清理/receipt裁剪。

[#18561](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18561.md) 仅设计合入：P1.1 claim与P1.2 holder通道分开；后续服务端已部分实现，CLI poller仍缺。

[#18589](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18589.md) 已合入：DB时钟30秒claim reservation，成功writer acquire消费；不绕过原takeover/lease证明。

[#18592](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18592.md) 已合入：默认关闭P1.1私有poll/claim与30秒push fallback；当前CLI poller和P1.2 holder通道仍未实现。

[#18594](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18594.md) CI定义已合入：MQ case强制参数、精确method选择与报告fail-closed；非本次实测CI通过。

event-ingest.enabled现在已由18557接到fresh submit与原子RUNNING owner转交，默认false；成功后Java不再为该Turn开stream，取消仍可立即认领，重放202重启推送。关闭/能力不足及已有恢复保stream；这取代旧日期“尚未接线”，不代表部署已开启或Java死亡连续执行已验。

P1.1的30秒DB reservation、私有poll、静态成员容量门与30秒push fallback已合；harness-pull.enabled默认false。当前CLI/Core没有work-pull/1广告或poll loop，P1.2 holder-channel/请求回复表和未配置成员仍仅设计，不能把服务端片段说成已运行的完整pull或取消Java直连。

GC MQ为默认关闭的MySQL-only wake：SQL operation/claim/generation/cursor仍权威，DELETE完成后尽力发独立DELAY topic/普通group，1秒polling保漏消息/后续页/lease恢复。worker可分离，三配置全空polling-only、部分配置拒启动；不实现外部对象清理或30-kind receipt裁剪。18594让CI强制精确case与报告，18608固定source索引；本次均未执行。

本次仅完整diff/文件、源码、引用、格式和命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及现有调度设计，createdAt归属周不变。

## 共享 Broker 入口与事件 ingest 前两片，2026-11-28

main `95502a5c27b9`；本节更新11-27日更，重叠状态、配置和路径取代下方旧日期口径。

[#18497](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18497.md) 已合入：Broker迁入Spring私有listener，保token/容量门，移除专用socket配置并更新本地两端口和chart origin。

Broker已复用Spring私有HTTP面，保Bearer与32线程/64排队、8MiB门；非loopback公共绑定要求隔离internal listener。专用host/port配置不再使用，chart Broker与Store同loopback8081，managed-local读取兼容旧brokerPort但只分配两端口。代理可达性与目标部署未实测。

本次仅文档/源码静态核验，未运行产品测试、构建、typecheck、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及已有调度设计，不改createdAt周归属。

## 多实例恢复与停靠释放，2026-11-27

main `afcc98595ac6`；本节更新11-26日更，重叠状态/实现取代下方旧日期观察。

[#18353](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 已合入：最终为Shell/Hook/MCP闭合记录校验和publisher generation fencing；早期身份读取补丁不在最终diff。

[#18404](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18404.md) 已合入：协商后quiesce→seal→可重试ownership release；离任回收仍需精确SQL租约/seal证明。

[#18414](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18414.md) 仅双语设计更新：Stages0–5交付状态与剩余CI/发布测量分开，不新增运行时支持。

[#18433](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18433.md) 已合入：精确already_attached冲突可被动重附着；保代际/身份门，双控制面测试不等于任意拓扑验收。

[#18444](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18444.md) 已合入：单Pod两个loopback Harness成员及wake dispatch配置；不是多Pod/跨主机HA或部署通过。

18353最终已撤出早期身份读取补丁，交付恢复记录闭合校验与publisher fencing。placement释放不是抢占活writer；池回收仍需SQL seal/lease证明，单Pod双Harness不是跨机HA。action-parking仍默认关闭，chart只显式开wake dispatch。18455已合入原Turn限定的Broker恢复链；测试定义仍不代替真实failover验收。

本次仅文档/源码静态核验，未执行产品测试、构建、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留完整旧日期史料和createdAt周归属，不采用旧段状态作为当前承诺。

## S8a、职责拆分与验收边界，2026-11-26

main `be11490df47e`；本节更新11-25日更。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 已合入：Runtime状态/Boot/模型配置和固定定义用命名值，保历史wire/digest与动态扩展。

[#18276](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18276.md) 仅测试/fixture合入：原证书、SQL与真实Harness换代矩阵；当前登记修复18353仍open，未独立验收。

[#18278](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18278.md) 已合入：四字段Object命名值替代Map索引，保历史数值/null、wire与摘要，不增值验证。

[#18279](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18279.md) 仅设计/前置测试合入：固定definition识别Shell两lane与原reservation，生产放行另由18303实现。

[#18290](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18290.md) 已合入：16职责模块、原注册顺序/状态作用域与re-export保留；非新协议或pull调度实现。

[#18303](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18303.md) 已合入：固定definition与lane识别version0公共Shell原计划，保team-lead/派发后/公共Shell+MCP等边界。

[#18325](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18325.md) 已合入：197生产Java类型引用整理及指定行数pin，保歧义限定/字面量；未独立验证字节码等价。

当前public Shell version0按原definition/profile/captureBytes识别两lane，仅派发前等待；background只有publication lane。公共Shell+MCP仍被idle谓词阻止，MCP profile原等待与之不同。action-parking仍默认关闭且依赖wake dispatch，不能由测试合入推断启用或验收。18353仅当前open登记前置修复。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。

[#18157](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18157.md) 已合入：共享冷恢复形状门、持久等待携 typed refusal 注册，按每个等待首个原因计数，不放开既有禁区。

[#18166](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18166.md) 已合入：command-step真实freeze与共享恢复shape，最终补bare-load保护；后续Hooks/MCP另案。

[#18186](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18186.md) 仅设计修正合入：原回收保护要求后续由18234实现，受限MCP审批由18236接线。

[#18195](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18195.md) 已合入：名称/测试对齐既有36 UTF16单元门，不改变生产长度算法。

[#18218](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18218.md) 仅设计/测试合入：核配置owner与启动Hook/原prompt历史；不等于新增原生Hooks停靠代码。

[#18231](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18231.md) 仅设计/测试合入：核public-children既有Shell原reservation恢复，不新增普通Shell停靠。

[#18234](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18234.md) 已合入：sealedFor仅给无Action证书的owner回收证明，idle/expedite共用。

[#18236](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18236.md) 已合入：owner限定、Hook结果digest只读恢复、MCP原目录/输入核对及bare-load保护；非任意Hooks/MCP放行。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 当前open：状态/boot/model/定义投影改命名值，保wire/digest与动态扩展，不是schema迁移。

当前资格不再沿用旧日期段的图片/lineage/wake/Hooks/MCP一概拒绝：原输入、保存计划、owner、Hook结果和MCP原目录仍逐项校验。wake owner无SQL Turn，background staged wake保原证书并使其到期；command-step wake、activation Hook owner等仍拒绝。action-parking默认关闭且要求wake-dispatch，MCP还需可保留连接；不等于部署已开启。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## W48 恢复与停靠覆盖增量，2026-11-24

main `2fef40262f36`；本节更新北京时间11-23创建的个人PR，保留旧日期史料，重叠状态与实现边界以本快照为准。

[#18125](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18125.md) 已合入：application/context 双加载器发现、按 factory Class 去重，保真正重复 kind 拒绝和原后端校验。

[#18157](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18157.md) 已合入：共享冷恢复形状门、持久等待携 typed refusal 注册，按每个等待首个原因计数，不放开既有禁区。

[#18166](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18166.md) 当前 open：真实冻结 command-step waiter，共享扩展恢复形状门；普通 Hooks/MCP 批次不因此开放。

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

[#18048](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18048.md) 已合入：新资源/pack/output key 改可读身份与 slot，已有对象继续按 SQL 保存的 object_key 读取，不迁移旧对象。

[#18058](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md) 当前 open：按类别收紧身份准入并改部分 VARCHAR，跨表协调键用有界可逆 ASCII refs；仍有二进制列及 stage hash，不是全库完成。

[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 当前 open：WeakMap 注册/冻结 waiter、带 prompt/expiry/revision 的 seal、Turn CAS 和事务解除停靠；默认关闭且要求 wake dispatch。

[#18118](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18118.md) 已合入：K8s 分发/脚本及旧验收资源冷归档，删除 hosted-csi Session 链；保活跃 managed-csi worker 协议，旧 prepare 字段显式拒绝。

当前 main V1 为48业务表、无数字reader协商；Action parking及完整身份迁移候选不是 main 承诺。旧日期段保留，重叠状态、列/索引、路径及阶段边界以本节为准，PR 按 createdAt 固定归属周。本次仅静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## 同行键清理、被动唤醒与后台观测候选，2026-11-22

main `14b52c7e1606`：[#17944](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 已合入最终版（+1468/-20，14文件）：无stage内容准入保完整贡献/摘要，逐包 degradedComponents 从active bundle公开；staged失败不降级、64KiB仍fail-closed。

[#17953](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 当前 open：worker 捕获/outbox、Broker 单拉取者 staging、先 attach 后 drain 和后台 seal 候选；main 无第48表及3b接线。

[#17958](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17958.md) 已合入：逻辑 alias 保 alias_key，物理 owner 保 storage_key；删重复列/唯一键并同步注册、迁移和 admission。

[#17959](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17959.md) 已合入：getter 去重入锁、callback setter 保锁，placements 用单 monitor；空 legacy guard 改调原 SQL 锁。

[#17960](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17960.md) 仅设计合入：修正74/128与73/256身份预算，保 receipt 生成身份，区分同行冗余键和跨表原子簇。

[#18019](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18019.md) 已合入：同行 hash 改原业务键、保 VARBINARY/登记标记/跨表与生成身份，前缀仅非唯一索引；不是全库去哈希。

当前 main 仍47业务表、无数字reader协商；原3a到期仍active的描述已由 transport passive 修正取代。3b仅 open 候选，不把设计或测试定义当已部署能力。

本次仅核完整 diff/文件、源码与测试定义并静态审计，未运行产品、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期段，重叠状态、键路径与方案以本节为准，createdAt 周归属不变。

## 版本事实、wake戳与恢复收敛，2026-11-21

main `0ca8266fff86`：[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md)已合入最终+5800/-724、73文件：保SQL/GC/未知PUT债务边界，最终撤回PUBLIC Session的channel scope-key join，发现SQL移ChildResultRelayQueries；后续正文回收见17907。原规模不计后续PR。

[#17864](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17864.md) 数字storage-reader头/字段/bean已删除；has_activity_diagnostics单调事实保restore重建。新header省minimumReader、显式旧字段仍验证；Action普通v3/批量question v4。V1仍47表、重建开发catalog，不是reader5继续协商或旧状态兼容。

[#17871](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17871.md) ordinary files用lifecycle2，external-files保1；SSH/pool按feature/profile/isolation与配置准入child，root才launch。已受理SSH attach/background面依持久publicChildAgentsVersion，新建开关关闭不剥离既有面。

[#17908](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17908.md) 默认wake-dispatch.enabled=false，acquire/renew grant广告后才放行未来未尝试wake。正常seal认证精确revision，acquire清戳；现有兜底到期跳proof后被动load，无戳保旧证明。transport未来/空pending给NOT_DUE，到期仍原activateForWake；不新增dispatcher。

[#17944](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 当前open无stage时只用内容视图过profile门，保完整贡献/摘要；逐包degradedComponents持久进bundle并从active快照公开。staged失败不降级，64KiB仍fail-closed，不能作为main能力承诺。

本次仅核完整diff/文件、源码与测试定义并做静态审计；未运行产品、构建、CI、MySQL、Hosted、OSS、性能、provider或浏览器验收。保留旧日期段，重叠状态/路径/reader与方案以本节为准，不移动createdAt周归属。

## MCP挂起保活与SQL候选，2026-11-20

main `41f98a638dc4`：[#17749](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17749.md) 已合入可选 MCP parking：`HostedMcpSession:suspend/park` 仅保settled/active原owner，重开 acquire→status→revalidate，HTTP5秒ping（-32601可接受），替代落定后退役旧配置。`RuntimeBrokerService:mcpParkable/reclaimParkedMcp` 只在回收job装配时广告，排除external；mount claim防后继被释放。默认mcp-parking.enabled=false、idle30分钟、scan1分钟、batch100（1至1000）；维护busy只加速下一趟，仍核SEALED。worker原16连接quota仅选其他owner闲300秒且无pending的最旧连接。pending配置/操作仍阻挂起，client-files按active判断；park保留存储成员资格，不是跨主机连接恢复。

[#17753](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17753.md) 已把`creationToolProfile`移至`AgentSessionAdmissions`，facade委派与decomposition清单同步，不改profile/权限或门禁阈值；[#17703](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17703.md) 默认Skills发现/receipt pin语义不变。

[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md) 当前 open diff，不能作为 main 能力承诺：canonical键/窄投影/EXISTS、UNION两臂先有序LIMIT、请求内授权去重与32事务聚合，保原鉴权/预算；automation的is_run_terminal由projection与root锁下结算维护，active计数单SQL、blocking候选keyset。退役直接enqueue/撤queued，补偿按32源id固定轮次且活行也推进。pack新增PUT闭合/active range键，十分钟过期只退役，未知PUT保删除债务；对象IO在短事务外，同长摘要见证闭合后才收对象与精确SQL身份，Session GC等pack债务。不是纯索引改动，也不是实测容量承诺。

当前main V1重数47业务表/reader5（后续含ma_pr_watch_binding）；SQL候选也47表/reader5但列、索引与pack唯一键不同。既有46表日期段是历史；按baseline策略重建开发catalog，不新增升级链，也不据相同reader认定兼容。

本次只核diff、完整文件、源码与测试定义，未运行产品、CI、MySQL、Hosted、OSS、provider、浏览器或性能验收。下方日期段保留历史；重叠状态、表数与路径以本节为准，不移动createdAt归属周。

## 恢复前置与默认 Skills，2026-11-19

main `164bb1eb58bb`：[#17703](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17703.md) 已合入：授权发现默认 Skill→原不可变发布→创建 receipt pin；隐藏默认 revision，按已安装配置读目录。 `ManagedSkillCatalogSource` 只在权限/profile/导入 gate 允许时做事务外发现；显式 extensions:[] 跳默认，最多32默认 pin/256目录，编译后512KiB body与联合 UTF-8 预算由同源 entry 校验。`ManagedSkillCatalogService:get` 优先已安装配置、无 revision 才初始 pin；非 invocable/command 不显示，覆盖不全拒绝。V1 ma_extension_package 增 standalone_skill_json/is_catalog_listed，表数46/reader5不变不代表旧 catalog 兼容；自动默认 revision 不进显式 Workspace list。

本次只核 diff、完整文件、源码和测试定义，未运行产品、CI、数据库、Hosted、业务 provider 或浏览器验收。保留后续旧日期段；重叠状态/路径以上述新快照为准，不改变创建周。

## 最终恢复、模型接入与设计边界，2026-11-18

main `b3291cb932b9`：[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 已入 main；Kubernetes/CSI Java 冷归档不接活动 reactor/CI，唯一 V1 仍 46 表/reader 5，不证明旧 catalog 兼容。

[#17439](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17439.md) 已入 main；Hook 字符串 metadata/HTTP if 保闭集校验和私有 control 投影。

[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅 `stack/17247-external-content-base` 功能分支 merged，未在 main，不能作为 main 能力承诺；默认关闭 content-only 受原 actor/writer/config/lineage 约束。

[#17480](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 已入 main；共享 Workspace 按完整 request slot 找原 READY owner，保 scope/generation/drain，不 provision 替代者。

[#17510](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17510.md) 已合入：两端与 launcher 限 canonical origin，保 HTTP loopback；不是通用 SSRF 方案。 `managed-runtime-broker-url.ts:resolveManagedRuntimeBrokerBaseUrl` 与 `HarnessBrokerUrl:read`、pool launcher 同步拒非标准 IPv4/端口/path；HTTPS 不替代出站授权。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、Hosted、浏览器、真实 provider 或平台验收。下方日期段保留历史；重叠状态、路径与边界以本节为准，不移动 PR 创建周。

## 归档、外部内容与恢复候选，2026-11-17

main `1e455fd68a26`：[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 删除活动 Kubernetes Runtime、CSI/resident 与 Kubernetes discovery 配置，static discovery 保留；归档不接 Maven/CI，不能仅恢复 YAML。[#17439](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17439.md) 四类 hook 接受字符串 description/statusMessage，HTTP 接受字符串 if，保闭集/类型校验；command/http/function 公开 control 摘要不泄露这些 worker 私有配置。

[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅功能分支默认关闭 workspace-content-agents-enabled，使用 external-files/2 content-only profile；无 MCP/hook/settingsRevision、Plan/memory/capture 或 child worktree/snapshot，资源 pin 必须匹配原 configuration operation，不等于完整开发包执行。[#17480](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17480.md) 共享 Workspace 扩展控制 owner 修复仍当前 open diff，不能作为 main 能力承诺；找不到原 owner 不创建替代 Runtime。

本次只核源码、diff、完整文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方日期段保留历史；重叠的状态、路径与配置边界以本节为准，旧周 PR 不按后续合入时间移动。

#17450 的 merge 目标为 `stack/17247-external-content-base`，不是 main；本节有关 content child 的说明仅为功能分支观察，不能作为 main 能力承诺。

## 锁与收敛边界，2026-11-14

main `7fab512f79d9`：[#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md) 已合入独立默认关闭 object-storage.enabled、OSS 读免重复 versioning probe、三类启动入口池默认值，以及 sessionWorktreeScheduler 的 defaultCandidate=false；[#17139](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17139.md) 用实际 bean 枚举补嵌入隔离回归。MaintenanceObjectStores.settingsOss 仍依赖 publication 开关，Spring bean 独立不代表所有维护入口已独立。

[#17064](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17064.md) 已落地一个 exec 分发与普通 library，admin/loader.main 保维护命令；[#17139](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17139.md) 删除 v0.26.3/v0.26.5 条件 repair 与三份 patch，不承诺旧 tag backfill，保 Javadoc gate。模块/Settings/preflight/schema 重设计只在后续计划中，不写成现行配置契约。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/仓外宿主或平台验收。下方日期段保留历史，重叠状态、表数、锁/读取和分发边界以本节为准。

## CSI、pack 与同步标题边界，2026-11-13

main `19c6af15b730`：[#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md) 当前 open diff 将对象存储 bean 改由独立 object-storage.enabled（默认 false）控制，不再与 Tool Publication bean/开关绑定；open/openRange 不再逐次探测 versioning，写/删保探测与既有长度/digest 校验。ManagedDataSourceDefaults 在 URL/绑定完成后统一 MySQL/MariaDB strict SQL mode 与 statement cache 默认值，接入三类启动入口。未修改资源业务 reader，不承诺关开关仍可读旧资源。

[#17064](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17064.md) 当前 open diff 删除六类 operator classifier 的重复打包，保普通 library 和 exec，维护命令通过 admin launcher/PropertiesLauncher loader.main 运行，reference package 同步去独立 recovery 副本。两项都不能作为 main 能力承诺；现行多 classifier 的外部脚本不能提前按候选名称迁移。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方旧日期内容保留历史；重叠的状态、预算、路径与实现边界以本节为准。

## 主干存储与生命周期边界，2026-11-12

main `3c0140f98c26`：[#16882](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16882.md) 已合入 ManagedExtensionSource 与 ExtensionArchiveStorage。业务 provider 用 tenant/actor/Workspace/deadline resolve/open 精确 revision，拒绝 latest；原 archiveId 不下发为地址/凭据。importSource 在 SQL 事务外授权、限时暂存、核 digest 后交 Harness prepare，再沿持久幂等 operation 发布 provenance/归档。

list/get/settings/selection 重查来源权限；受理前冻结完整 selection，事务内只核 pin/package/有效期，不远调 provider。默认目录归档可由业务 bean 替换，下载改已验证临时文件 lease。需要多副本共享持久存储与 provider 授权/超时/不可变契约，不自动提供任何业务后端或允许自动 apply。

本次只核代码、diff、文件和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台故障验收。下方旧日期内容保留历史；与本节重叠的状态、schema、已删除路径和实现边界以本节为准。

## Harness capability 定义同源，2026-11-11

main `74b8cde46612` 的 [#16763](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16763.md) 已合入包内 `HarnessFeature` enum；token 与审批基础依赖集中在 `in(advertised)`，单实例与池连接器共用。原 SessionStore 开关、public child 非池/lifecycle 检查仍在，单实例协商失败返回 false。它只消除重复定义，不新增执行授权，token 存在不替代 owner、attachment 和实际入口校验。

锚点为 `packages/managed-agent-server/adapters/src/main/java/com/alibaba/qwen/code/managedagent/harness/HarnessFeature.java:in`、`HarnessPoolConnector` 与 `QwenHostedHarnessConnector`。验证需覆盖缺基础 token、协商失败和关闭 SessionStore；本次只核 diff/main/测试定义，未运行 Java 或真实 Harness。下方旧日期保留历史，本节仅更新该重构，不重新认定其他候选能力状态。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) archive/MCP 纯 prepare/preview、幂等发布和显式 apply 已合入；[#16638](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 原 Runtime Skill 扫描/快照/导入也已独立合入 main，source_changed 拒绝，不自动 apply。[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 个人 OAuth 已改目标 main、head 未变，仍 open；其旧基底重叠 diff 不能当净新增，候选 OAuth schema 尚未整合主干 Mem0 表。[#16640](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 的资源清单仍只做被动观察。最终 [#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 还拒绝非字符串 recipe type；无 Workspace 的指定 operation 查询返回 missing，静态 Skill 刷新失败保旧清单并报错，复合包无法编辑时恢复独立 MCP 控件。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 纯包准备、Runtime Skill 与个人授权分开，2026-11-09

main `9da77be628da`：[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 open diff 仅 archive/Skill/MCP 输入规范化、Hosted 纯 prepare/preview/inspection、原幂等发布/settings 和显式 idle apply；默认自助开关、operator/allowlist、原 package namespace/pin/config revision 不取消，不启动模型/MCP/脚本。[#16638](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 当前 open diff 依赖它，才增加原 owner/generation 可信根 Skill 扫描/双摘要快照、分块下载/显式导入，source_changed 拒绝且不回退 daemon/home。[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 同样依赖它，才增加默认关闭的个人 HTTP OAuth、加密两表和 execution actor；PKCE/state/browser nonce、原 config/grant generation 与刷新/撤销 CAS 保隔离，child/automation 不隐式继承。两切片都不属于 [#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 diff 或 main。[#16640](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 已合入的资源清单只读原配置/发现/最近失败，live unknown，不主动探测健康。

周更补充：[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 diff 对 MCP 地址只接受已声明完整 settings 占位符，并用安全替代值复核 recipe 地址；编辑/再发布保留可选 timeout（安全整数 1–600000）。canApply 元数据与原 SHELL/MCP/FILES/READ 入口对齐，保 ACTIVE、非 child、idle，FILES_V3 不泛化。包安装/编辑需权限及 import/preview/lookup/inspect 能力；不能开编辑器时保留独立 MCP 管理控件，发布/激活仍不同于在线。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## 自助导入与个人 OAuth 当前方案，2026-11-08

main `a32684604a12`：[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 open diff，不能作为 main 能力承诺：operator+部署 allowlist 先检查，Java 将有界输入交认证 Hosted 纯准备/预览/inspection，再复用原精确包发布/settings/config_install；预览不创建 revision、不启 Runtime/模型/MCP/脚本。Runtime Skill 显式快照核原 owner/generation，拒绝变化/越界；apply 仍需 idle/expectedConfigRevision，其他 Session 不随包更新。独立 MCP 表单秘密只引用声明 settings，Workspace 服务凭据与个人 HTTP OAuth 分开。个人 grant/attempt 加密持久、PKCE/state/browser nonce/actor、refresh/revoke generation CAS 与原 executionActor 约束，默认关闭并要求已证明隔离 profile/provider；同 UID 不自动隔离，撤销不能瞬间收回已交付 token。不搬 daemon 凭据，不重跑结果不明的 MCP 调用。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## 固定扩展包最终实现，2026-10-26 周更

[#15490](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15490.md) 已以 head `099f5f46621d`、merge `41ce46af24c0` 合入 main `49569f16a5a3`，发布/执行仍默认关闭且受 allowedActors 限制。最终实现从原始 git/npm/release/目录/archive 编译目标 platform/arch 的静态 Skills、commands、agents、context、MCP、Hooks、settings，去私有凭据、验路径/资源类型与预算，拒动态 Skill 权限/Hook/model/path 及 LSP/channel/workflow/executor。不读已安装宿主配置作为 Session authority，不隐式 watcher 热载。

Workspace OPERATOR+部署 allowedActors/开关控制发布，100 MiB archive 以实际 bytes 摘要与签名校验、fsync/不可覆盖文件和 SQL PREPARING→PUBLISHED 保存；settings 原 scope/revision 加密、只返回键名。目录 256 包、Session 32 pins，固定 packageRevision/digest/settingsRevision；唯一 V1 在队列 35 表上增三包表，当前 main 共 38 表，开发目录重建，不维护旧升级链。

配置沿唯一 config_install 链保存 effective bundle、原 Runtime/root/generation、两端 stage/enable ACK；preparing→prepared→committed→active，提交改变唯一 binding 后再激活/回读。初始化只允许已协商 lifecycle 的 Shell/MCP profile，并在持久创建 receipt 前拒 Files/Read/未协商；后续 apply 需原 Session 空闲、无活 Turn/待批/child。原未知操作保持屏障，显式恢复旧内容要求原停止证明并使用更新 revision，不回退代数或重跑未知执行。普通查询只读已提交记录。

command 文件/Shell 预处理经过原权限/Hook/Action 和耐久 tool_stage；包 agent 的原 bundle/模型/工具快照不能扩权。Linux delegated cgroup 与 macOS developer process-group 明确分型，不将组消失当整机/进程树恢复证明。独立 MCP 未变精确 pin 可保留，其他 Session 不随包更新被全局重置。完整七组件、MySQL/跨进程、Linux/SSH/macOS 故障和多副本 archive 仍需独立验收；本次仅核代码/文档，未运行这些门禁。以下早期全量设计不等于该已合入切片全部支持。

> **v1.10 Workspace 接线：** [v1.10 契约收敛](managed-agent-contract-closure.md)第 4 节冻结 `managed-context/1` 外层 `ContextBinding`，映射 ActivationGrant、InvocationBinding、config_install、两端安装回执及 journal/checkpoint/RestoreBundle。复用既有 `config.bound/domain.committed`，不修改严格 Tool v2 内层或增加另一份配置权威；未协商或 revision/digest/generation 不匹配时不开 gate。

> **阶段 H 统一设计（2026-09-20，HTML v1.7）：** 本文继续作为 MCP/Hooks 的字段级规范；它们与 Channels、自动化、子 Agent、后台 Shell、Monitor 的共同 owner、任务投影、Runtime hold 和恢复规则见[扩展运行时设计](managed-agent-extension-runtime.md)。

> **普通工具接线（2026-09-20，HTML v1.7；工具契约源自 v1.4）：** 普通工具 Bundle 的字段、共享定义发布、只读装载与摘要分型按[首版接线设计](managed-agent-ordinary-tools-integration.md#2-bundle-发布与装载)执行；未启用扩展不隐式发现。

> **HTML 对齐（2026-09-18）：** 版本化 AgentBundle 为 Harness 提供模型、instructions、Tool Schema、Skill 静态描述、MCP 能力快照和权限摘要，Runtime ready 后核验 revision/digest。Workspace 工具、MCP 和本地副作用在 Runtime 执行；未迁移的 Hooks/动态 MCP/Extension 使新 Session 保留 Legacy，完整扩展按 H 启用。以[HTML 双链路基准](managed-agent-dual-path-architecture.html)与[Markdown 方案](managed-agent-java-hosted-runtime.md)为准。

> **首版运行范围（2026-09-19）：** [静态 Bundle 契约](managed-agent-first-runtime.md#4-静态-agentbundle-与工具范围)要求可信发布步骤预先生成完整不可变配置，Harness 无需启动 Runtime 即可读取；缺快照拒绝准入。首版 definition 固定，升级使用新 Session；下文完整 SourceReader、发现和热更新属于 H 的扩展，不参与首轮隐式初始化。

> 首版只支持普通工具，以 Read、Write、Edit 和前台 Shell 为最小验收集。自动记忆、子 Agent、后台 Shell 暂不涉及；复用现有配置表达该范围，未启用扩展的 Bundle 目录为空，不要求准备其快照。下文保留全量目标，不将这些能力的迁移或专项验收作为本轮前提。

更新日期：2026-09-11；生产源码基线 `a836081466`，既有设计基线 `4cacfbd0ed`。本文定义[全量覆盖表](managed-agent-full-design.md)的 C03/C07/C08/C09，采用[Session 存储](managed-agent-session-storage.md)、[私有协议](managed-agent-control-protocol.md)、[完整 Harness](managed-agent-harness.md)与[coordinator](managed-agent-coordinator.md)的身份、提交和生命周期契约。第 1 节描述现有源码；其后新增类型、版本化适配与恢复保证均待实现和验收。

首阶段仍延期完整 Skills/MCP/Hooks 迁移，详细设计在本文完成。未具备相应能力的新 Session 按正向兼容证明固定 legacy；已存在 Managed 遇到不支持的变更明确拒绝或阻塞恢复，不切换引擎重跑。独立 CLI/TUI 与旧公开返回、错误时机和输入额度保持原兼容边界。

## 1. 当前事实：不能省略的来源与消费者

| 域          | 当前来源、顺序与读站点                                                                                                                                                                                                                                                                                                                                                                  | 下游实际消费者/差异                                                                                                                                                                                                                                                           |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 根          | `config/environment.ts:109` home dotenv 可预解析 QWEN_HOME/QWEN_RUNTIME_DIR；`storage-paths-lite.ts:36–66` 的 global/system/default settings 路径仍读 process.env；Core `config/storage.ts:153–209` pinned runtime context 只固定 runtimeBaseDir，global Qwen 路径仍读 process.env                                                                                                      | settings、OAuth、commands、Skills、extensions、memory、audit、trust/MCP approvals、transcripts/locks 均须固定到正确根；当前传 runtimeEnvironment 不是这些根全部隔离的证明                                                                                                     |
| settings    | `settings.ts:436` defaults < user < trusted workspace < system，按既有字段 merge strategy；项目 restricted 字段先剥离；`:797–835,1095–1185` snapshot 只读/内存迁移/显式 env 插值与 trust，但路径 getter 仍是全局的                                                                                                                                                                      | `loadCliConfig:1270+` 组装 cwd、模型、权限、工具、safe/bare、MCP、memory、extensions、Skills；selector、bootstrap、per-Session new/load/resume、reload 必须使用同一输入集合                                                                                                   |
| dotenv/env  | `environment.ts:267–355` 从真实 cwd 向上寻找首个 `.qwen/.env` 或 `.env`，然后 global Qwen/home 候选；遇到 home 使用 home 候选。用户级文件豁免项目 trust，项目按其目录 trust。`:523–585` baseEnv 先占值，dotenv 按顺序填 unset/空值，再 settings.env 填 unset；loader/private/project 禁用变量沿现有过滤                                                                                 | host bootstrap env 与 workspace effectiveEnv 不是同一对象；settings 的显式 env 插值不再补隐式 home fallback。MCP stdio `mcp-client.ts:2557`、命令 Hook `hookRunner.ts:1081` 仍继承 process.env，HTTP Hook env 插值也未吃 workspace 快照                                       |
| argv / 请求 | `config.ts:1180` `--mcp-config` 支持文件/JSON；`:1972` session MCP < CLI MCP。`managed-agent-channel.ts:95–195` 克隆 argv，重置 host Session ID/resume 标记，私有父能力和 workspace 实路径匹配后装配完整 ACP host                                                                                                                                                                       | argv 相对路径须固定原解析 cwd；session/new 的 cwd、MCP、trust、模型/模式和 load/resume 元数据不能被 bootstrap argv 覆盖；认证/TLS/代理和私有 daemon 环境不能跟普通项目 env 混合                                                                                               |
| MCP 来源    | `mcpServers.ts`：user/default < `.mcp.json` < workspace/system < session < CLI；Core `config.ts:6539–6579` 再补缺省的 active-extension server（同名 first active wins），runtime overlay 最后覆盖；safe 保留显式 top-tier，bare 在组装阶段剥掉 ambient                                                                                                                                  | name allowlist、disabled/excluded、pending approval 是独立 admission，不等于没有配置。`.mcp.json` approval 绑定 project+name+精确配置 hash（`mcpApprovals.ts:20–49`），发现与资源 lazy-spawn 都先 gate                                                                        |
| extension   | `extensionManager.ts:1263–1318` 用 ExtensionStore 一致快照读取 global/user 安装或 linked sources；`:1503–1680` Qwen / agent-plugin 格式、manifest MCP、skills、内嵌/独立 hooks 文件，替换 extension root 变量；启用/禁用与 workspace 偏好参与 active                                                                                                                                    | 不是独立第二区域：扩展产物注入 SkillManager、HookRegistry、MCP map、context/commands/subagents；sources 无 watcher，`:1429` source fingerprint 再检查；linked source 也不能仅凭目录空/工具数零判定支持                                                                        |
| 初始化      | Core `Config.initializeOnce:3051` writer/owner 激活在 initializeInternal 前；`:3110–3500` FileService→Prompt/ResourceRegistry→extension 首读→HookSystem→SubagentManager→SkillManager/curator/watch→PermissionManager→session agents→extension integration→hierarchical memory→ToolRegistry/MCP discovery→LlmClient/模型 warm                                                            | `refreshHierarchicalMemory:3973` QWEN.md/AGENTS/rules/extension context、conditional rules 和 InstructionsLoaded callback；safe 不读 context，bare explicitOnly。初始化本身会写 cache/curator/Goal，不能拿完整 Config 初始化当 selector 的只读探针                            |
| Skills      | `skill-manager.ts:281–355` project > user > extension > bundled；`:913–986` project provider 配置目录、QWEN_HOME 用户目录、home 兼容目录、custom dirs、active extensions、bundled；safe 仅 bundled，bare 无；projectRoot==home 跳过 project                                                                                                                                             | cached listing、模型 available_skills、Skill tool 校验/调用、slash/completion、context 计量、子 agent 均是消费者；`loadSkillForRuntime:391` 重新按名字解析文件，并非按发现时内容执行。`:423` refresh 重建 paths activation，`:542,578` path activation/watch 通知下游         |
| Skill 执行  | `tools/skill.ts:525–739` 再校验 disabled/conditional、加载正文、去重、session allowedTools、session hooks、modelOverride；`SkillCommandLoader.ts:145–190` slash 同样加 permission rules，写/清除 skill args 文件再提交正文；两条现有路径副作用不完全相同                                                                                                                                | `registerSkillHooks.ts:69–99` skillRoot+完整配置去重，Hook 持续到 Session end（unload 不注销）；`skills/symlinkScope.ts:10–34` 明确允许用户管理的外部软链目录，不能迁移时一概加根内约束                                                                                       |
| Hook 来源   | `LoadedSettings.getUserHooks/getProjectHooks:689–704` 读取原 user/workspace，但 CLI `config.ts:2277–2282` 的 userHooks 在 undefined 时回退 merged hooks，且一直传 deprecated hooks；Core `Config.get*Hooks:8321–8351` 也会回退 deprecated merged hooks（project 仍受 trust gate）。`HookRegistry:254–276,455` 按 project→user→system→extensions 排序，另拼动态 session/skill/agent 注册 | **System 枚举不代表独立 source 装载，但 system/default 定义可能经 merged fallback 实际执行并标为 User/Project。**不能只读两个 getter 就说 system/default 不运行。目标保留原 effective plan 的 fallback 行为和真实来源诊断，不能迁移时新增/丢失/重复命令                       |
| Hook 执行   | `HookPlanner:109–145` matcher+去重，任一 sequential 即全批 sequential；`HookEventHandler:810–930` registry plan 后拼 session hooks，统一 runner/aggregator。`hookRunner:847–970` parallel Promise.all；sequential 把成功输出变成下一项 input，遇 abort 停后续，不能擅改成“第一个 block 就 break”                                                                                        | 4 runner：command（含 async）、HTTP、prompt、function。prompt `promptHookRunner:215–323` 当前/显式模型，override resolveForModel(failClosed)，ContentGenerator，500 output token；非阻断错误与 cancelled 区分。function 持有 callback/context/messages/回调，不能 JSON 序列化 |

表内 settings/environment/mcpServers/mcpApprovals/config 装配位于 `packages/cli/src/config/`，managed-agent-channel 位于 `packages/cli/src/serve/`；Core 的 config、tools、skills、hooks、extension 文件位于 `packages/core/src/`。公开 Bridge 方法采用[268 项逐方法映射](managed-agent-session-method-map.md)，本专项不替换其同步/异步返回形状。

## 2. 配置归属、根和凭据类型

选择**一个来源解析器、Harness/Runtime 两个执行视图、Session 唯一版本事实**。CLI 层保留 settings/env/argv 原生解析与 merge 算法，Core 接收已解析不可变输入；不复制配置解析到 Runtime。文件读取改为可注入 SourceReader，解析器不依赖某个物理 host 的全局 env/cwd。Workspace 控制层拥有读取与更新；Session authority 提交版本；Harness 消费模型/提示/权限视图；Runtime 消费文件/命令/网络视图。每个 view 都引用同一 bundle revision，不传完整 Config。

```ts
type RootSnapshotRef = DurableRef & {
  kind: 'managed-root-snapshot';
  schemaVersion: 1;
};
type ActivationFence = Pick<
  ActivationGrant,
  'activationId' | 'epoch' | 'workerId' | 'subject' | 'definitionRevision'
> & { sessionKey: SessionKey; workspaceGeneration: number };
interface SecretHandle {
  v: 1;
  bindingId: string;
  brokerId: string;
  scope: {
    tenantId: string;
    workspaceId: string;
    sessionId?: string;
    clientId?: string;
  };
  purpose: 'model' | 'mcp' | 'hook' | 'runtime_environment';
  credentialGeneration: number;
  audienceRef: DurableRef;
  expiresAt: number;
}
type ConfigSourceKind =
  | 'system-defaults'
  | 'system'
  | 'user'
  | 'project'
  | 'dotenv'
  | 'argv'
  | 'session'
  | 'extension'
  | 'runtime'
  | 'client'
  | 'bundled';
interface SourceStamp {
  sourceId: string;
  kind: ConfigSourceKind;
  ownerScope: string;
  sourceRevision: string;
  presence: 'present' | 'absent';
  digest?: string;
} // 错误不是 absent
interface SourceError {
  sourceId: string;
  code: 'unreadable' | 'invalid' | 'changed' | 'unsupported_version';
  detailRef?: DurableRef;
}
interface RootSnapshot {
  v: 1;
  hostId: string;
  workspaceId: string;
  generation: number;
  launchCwd: string;
  cwd: string;
  projectRoot: string;
  osHome: string;
  platform: string;
  configRoot: string;
  runtimeBaseDir: string;
  paths: RootPaths;
  sources: SourceStamp[];
}
interface RootPaths {
  userSettings: string;
  systemSettings: string;
  systemDefaults: string;
  workspaceSettings: string;
  projectMcp: string;
  trustFile: string;
  mcpApprovals: string;
  oauthRoot: string;
  commands: string[];
  skills: string[];
  extensionStore: string;
  memory: string[];
}
interface ConfigReadRequest {
  root: RootSnapshotRef;
  argvRef: DurableRef;
  sessionOverridesRef: DurableRef;
  baseEnvironmentHandle: SecretHandle;
  trustRevision: number;
  expectedSourceRevision?: string;
}
interface EffectiveConfigBundle {
  v: 1;
  revision: number;
  definitionRevision: number;
  root: RootSnapshotRef;
  sources: SourceStamp[];
  trustRevision: number;
  permissionRevision: number;
  modelPolicyRef: DurableRef;
  harnessViewRef: DurableRef;
  runtimeViewRef: DurableRef;
  skillCatalogRef: DurableRef;
  mcpCatalogRef: DurableRef;
  hookCatalogRef: DurableRef;
  privateBindings: SecretHandle[];
}
interface ConfigSnapshotResolver {
  read(request: ConfigReadRequest): Promise<PreparedConfigBundle>;
}
interface WorkspaceConfigurationController {
  prepare(request: ConfigReadRequest): Promise<PreparedConfigBundle>;
  install(request: ConfigInstallCommand): Promise<ConfigInstallReceipt>;
  status(request: ConfigOperationLookup): Promise<ConfigInstallStatus>;
}
type WorkspaceKey = { tenantId: string; workspaceId: string };
interface WorkspaceConfigCommandMeta {
  v: 1;
  workspaceKey: WorkspaceKey;
  workspaceGeneration: number;
  operation: 'config_install' | 'workspace_initialization';
  commandId: string;
  contentDigest: string;
}
type ConfigOperationLookup =
  | {
      scope: 'workspace';
      workspaceKey: WorkspaceKey;
      workspaceGeneration: number;
      operationId: string;
    }
  | { scope: 'session'; sessionKey: SessionKey; operationId: string };
type ConfigInstallCommand = {
  preparedId: string;
  expectedRevision: number;
  preparedBundleRef: DurableRef;
} & (
  | {
      scope: 'workspace';
      meta: WorkspaceConfigCommandMeta;
      operationGrant: WorkspaceOperationGrant;
    }
  | {
      scope: 'session';
      meta: CommandMeta;
      operationGrant: OperationGrant;
      workspaceInstallRef: DurableRef;
    }
);
type SessionCommitReceipt = CommitReceipt;
interface WorkspaceConfigCommitReceipt {
  workspaceKey: WorkspaceKey;
  workspaceGeneration: number;
  commandId: string;
  operationId: string;
  revision: number;
  installedSnapshotRef: DurableRef;
  metadataDigest: string;
  duplicate: boolean;
}
type ConfigInstallReceipt = {
  operationId: string;
  revision: number;
  bundleRef: DurableRef;
  stageAckRefs: DurableRef[];
  enableAckRefs: DurableRef[];
  state: 'committed' | 'active';
} & (
  | {
      scope: 'workspace';
      commit: WorkspaceConfigCommitReceipt;
      installedSnapshotRef: DurableRef;
    }
  | {
      scope: 'session';
      commit: SessionCommitReceipt;
      workspaceInstallRef: DurableRef;
    }
);
interface PreparedConfigBundle {
  preparedId: string;
  bundleRef: DurableRef;
  expectedRevision: number;
  sourceProofRef: DurableRef;
}
interface ConfigInstallStatus {
  operationId: string;
  revision: number;
  state:
    | 'prepared'
    | 'installing'
    | 'committed'
    | 'active'
    | 'retiring'
    | 'released'
    | 'rejected';
  receipt?: ConfigInstallReceipt;
  errorRef?: DurableRef;
}
```

`DurableRef`、SessionKey、CommandMeta、CommitReceipt、ActivationGrant、InvocationBinding、OperationGrant 与 WorkspaceOperationGrant 采用私有协议与存储规范。`RootSnapshotRef` 明确约束资源 kind/version，资源正文是本节 RootSnapshot；字节长度、digest、归属和引用闭包由原资源验证器核对。RootSnapshot/非秘密配置与组件 snapshot 都走同一资源格式，workspace 安装资产按存储 §2.1 的 workspace_owned 归属落盘，在 Session 创建前即可存在；Session 绑定先取得独立持久授权引用，再提交 config.bound。删除某个 Session 只释放其引用，不能删除仍安装的配置或其他 Session 正使用的 snapshot；Session 专用 snapshot 才使用 session_owned。不新建 Session journal。路径来自可信 root resolver，payload 不能任意指定其他 workspace 路径。SourceStamp 对 file/directory 保存一致快照身份证据，read 期间删除/替换/损坏拒绝；存在性不证明内容正确。完整文本/headers/env 不写 stamp、日志或索引；含 secret 的源使用 broker 的 opaque revision 或带密钥 fingerprint，避免对低熵凭据暴露裸 hash。

固定根步骤：从 host launch cwd、osHome、启动 env/argv 得到 user-level home override→canonical RootSnapshot→冻结 host bootstrap env→按每个候选目录 trust 解析 workspace env→以该 env 解析 settings→受控 session/argv 覆盖→扩展与三个 catalog。对依赖 settings 的 env 排除项复用原解析阶段次序，不引入循环 fixpoint。现有 relative custom paths/--mcp-config 路径在原解析 cwd 归一化后记录。Tool-only worker 使用 Runtime view，绝不通过重新读全局 settings 获取模型凭据。Runtime 仅能取得明确授予它的 MCP/Hook/命令环境 secret；model-purpose handle 只授予 Harness。

SourceReader 是只读文件域适配：本地复用受控 workspace 文件访问，远端使用已认证 Runtime 的 read-only source capability；读取来源不要求先创建 Harness，也不运行 Config.initialize。selector 读取失败返回未知兼容性，不能为探测开启 worker 工具执行、连接 MCP 或触发 Hook。实际写入、watch、curator、连接或脚本仍需下一节的资格。

RootSnapshot 必须实际注入：Storage/global getters、CLI lite getters、environment 候选查找、trust/MCP approvals、extensionStore、memory/rules、Skill custom path expansion、MCP cwd/env、Hook env interpolation、hostConfig/per-Session Config/worker bootstrap。绝不用临时改 process.env、process.chdir 或静态 Storage setter 模拟多 workspace。根发生变化创建新 workspace generation，原 generation 的 status/cancel/history/release 保留，不能让旧 invocation 读到新根。

Secrets 采用受信任进程内或认证 broker 的 purpose-scoped `SecretHandle`：它是可记录的定位引用，**不是持有即授权的 bearer token**。broker 每次根据真实连接核对 tenant/workspace、可选 session/client 限定、purpose、credentialGeneration、expiresAt 和 audienceRef；缺省 session 仅表示经过显式授权的 workspace 共享，client 范围不得跨连接 epoch。只保存引用/非敏感账号标识，运行时取值，不把 token/header/env 全量写 JSONL/模型上下文。配置文件内混合 secret 的原内容也由 secret store 保管，普通 DurableRef 只存去秘密后的对象。私有 ACP capability/daemon token/activation gate 不进入子命令 env。broker 缺失/过期返回 auth_required，不回退其他账号/root。正常 token refresh 可在核对同一账号、purpose 和 audience 后发布新 handle；记录 credential generation 变更，已开始请求保留原身份与回执，不因更新重发请求。恢复不能取得合法新 handle 时保持 credential_required。

## 3. 版本、更新、恢复的共同状态机

本节完整热更新机制在对应 H 能力验收后启用。首版静态 Bundle profile 不执行 definition 升级、动态发现或 watcher 驱动配置替换；保留原权限策略的审批决定，Agent 定义升级创建新 Session。

`read → prepared → installing → committed → active → retiring → released`；解析/信任/能力失败为 rejected，安装失败保留上版 active。安装状态属于配置操作，不是第二个模型 activation。安装过程中没有成功 ACK 前不得向新调用发布新版；commit 成功但 ACK 丢失按原 operationId 查询，不能重新提交等价变更。旧 revision 有 invocation/async Hook/MCP lease/continuation 引用时保持 retiring，真实 drain 后释放。

配置安装先区分作用域。workspace 安装由其控制 owner 持久接受 operation、颁发 WorkspaceOperationGrant，封相关新准入并按受影响范围取得 Session/文件 barrier；staging 文件、registry、连接和 watch 后提交实际 installed snapshot，再核对 enable ACK 和提交 enabled phase，返回 WorkspaceConfigCommitReceipt。没有用户 Session 也能执行这一路径，不创建假的 bootstrap Session 或 SessionCommitReceipt。workspace 操作的元数据与结果只描述工作区安装，不复制任何 Session 事实。

改变 definition、初始化依赖或根的已安装 snapshot，再逐个绑定 Session：coordinator 请求安全边界→authority 对配置绑定 operation 颁发 OperationGrant→staging 本 Session view 并核对 stage ACK→单 writer 提交 config_install 领域记录及 config.bound→启用 view、核验 enable ACK 并提交原 operation 的 enabled phase→返回 SessionCommitReceipt，下一 activation 使用新版。配置 revision 以各自 owner 为作用域，bundle revision 由引用单独标识，不假定 workspace revision 等于 Session revision。committed 可查询，但只有完整 enableAckRefs 的 active 回执可发布。多 Session 不存在跨文件原子绑定；未成功者保持已声明旧版或 blocked。

OperationGrant 采用私有协议的 `sessionKey/operationId/domain/operationRevision/ownerId/workspaceGeneration/resourceScope/leaseDurationMs/expiresAt`，Runtime 在单调 per-operation gate 下验证 phase 与原回执。它只授权既定配置操作，不授予模型推进；已 released 的 Harness activation 不会因维护而恢复。配置安装不能拿 stageGate/revokeGate 临时关闭后重开同一 epoch：撤销过的 activation 仍不可重开，下一 activation 必须重新安装其门禁。稳定 phaseOperationId 不随 grant 重领改变，撤销后的同 operationRevision 不可重开。

根版本按 workspace generation 固定，上述 definition 配置 revision 在 activation 安全边界切换；同 invocation 的 prepare/权限确认/preflight/execute/协议重试固定原 revision。当前 definition 已声明允许的原生活跃控制——模型选择、权限模式、Skills enabled/disabled 与 paths catalog、Skill 激活、session Hook/MCP 注册——使用各自领域 revision/调用快照，不改写 definition，也不自领新 epoch；复用各字段现有生效时机，每个新调用绑定其实际生效的组合 revision。字段不在该明确 live-control schema 中时按 definition 变更处理，不靠任意属性热赋值。模型媒体能力按 invocation 采样，不永久冻结到同 prompt；已有调用不随之后换模变化。已展示 approval 的参数/权限/definition 改变必须重新绑定或拒绝旧票。

用户授权的动态 operation 在原 activation 结束后仍可凭其窄 OperationGrant 完成已提交 phase；模型新产生的意图必须先验证当前 activationFence。未决更新在 checkpoint 中保留原 operation/phase，不被恢复当作已生效配置。trust 撤回立即阻断新副作用，存量取消按原 owner；不得通过撤权删掉结算能力。

watch/reload 不直接修改活跃 Config 的全局 Map：先做原生 reload/解析的 staged 副本，提交 catalog revision，再原子替换本 Session 的 view。单文件合法更新不等于全快照一致；任一必需来源 unreadable/unknown version 使新版本 rejected，保留旧版并显示错误。当前原生 best-effort 部分发现保留其 per-source error/stale 标志，不能把 partial snapshot 认证为“无能力配置”。

恢复读取 checkpoint 的根/各 catalog revision、动态注册、once 消耗、permission rules、模型选择和未决 binding；校验引用闭包、信任、credential 可取得、Runtime generation 仍可结算。原 bundle 不再可用则 `recovery_blocked(config_unavailable|trust_changed|credential_required|runtime_unknown)`。正常 user resume 可在安全边界绑定新版；同一次 activation recovery 不能重放 init 副作用、扩展安装、Skill allowedTools、Hook 或 MCP call。

## 4. C07：初始化、上下文、Skills 的明确接口

```ts
interface WorkspaceContextSnapshot {
  v: 1;
  revision: number;
  root: RootSnapshotRef;
  instructionRefs: DurableRef[];
  conditionalRulesRef: DurableRef;
  projectRoot: string;
  extensionRevision: number;
  errors: SourceError[];
}
interface SkillDescriptor {
  id: string;
  revision: number;
  name: string;
  level: 'project' | 'user' | 'extension' | 'bundled';
  source: SourceStamp;
  fileRef: DurableRef;
  assetRootCapability: string;
  flagsRef: DurableRef;
  allowedToolsRef?: DurableRef;
  hooksRef?: DurableRef;
  modelSelector?: string;
}
interface SkillCatalog {
  revision: number;
  descriptors: SkillDescriptor[];
  disabledNames: string[];
  disabledLevels: string[];
  pathActivations: string[];
  sourceErrors: SourceError[];
}
interface SkillActivationRequest {
  operationId: string;
  sessionKey: SessionKey;
  trigger:
    | { kind: 'model' | 'path'; activationFence: ActivationFence }
    | { kind: 'slash'; command: CommandMeta };
  skillId: string;
  skillRevision: number;
  argsRef?: DurableRef;
  expectedPermissionRevision: number;
}
interface SkillActivationReceipt {
  operationId: string;
  bodyRef: DurableRef;
  permissionRevision: number;
  hookRegistrationRefs: DurableRef[];
  modelSelectionRef?: DurableRef;
  argsResourceRef?: DurableRef;
}
```

文件/规则读取通过上述 SourceReader；Harness 复用原 memory parser、SkillManager/parser、Skill tool 与 slash 扩展算法的输入适配，保持模型可见列表、校验、正文来自同 revision。正文与 assets 分开：正文是已提交内容，脚本/附件通过 assetRootCapability 解析真实路径，Runtime 按现有工具权限读取执行；**读取 SKILL.md 不执行 shell**。若 slash/extension 命令有外部扩展步骤，作为单独有身份 Runtime invocation，不藏进 prompt 拼接。

明确保留 project>user>extension>bundled 去重、name 排序、priority 仅 UI、safe/bare、disabled、userInvocable/disableModelInvocation/paths gating、二次校验、同 Session 重复正文抑制。Skill source 变化后新调用用新版；已有加载记录保留原 body/permission/hooks 版本。用户合法跨目录软链保留，用来源信任+实际 target 身份+显式挂载能力授权；禁止把本地绝对路径原样当远端可读路径。远端无此挂载准确 unsupported_asset_root，不伪造技能为空。

Skill activation 由注册配置领域适配提交第 7 节的 `domain.committed`，recordRef 指向 SkillActivationReceipt 的领域记录：正文版本、新增 session permission rules、Hook registrations、模型 selector 及 args resource；这些内容不内联进 event payload。model/path 触发先核对当前 activation；用户 slash 在目录/Session 准入后接受独立 Skill operation，无需伪造尚不存在的模型 activation，生成 prompt 后再走原 submitInput。Runtime 写/清理 skill args 使用原 Skill operation 的 OperationGrant/phase receipt，保留其原 posting-authority 语义；失败不能保留旧 args 却声称已撤销。副作用回执和 domain commit 未齐之前保持 pending，恢复核对原回执，不再执行。不同调用入口保留现有差异，不能让 slash 默认新增其原本没有的 Hook 注册。

初始化分为 read/prepare 与 activate 两步：前者只构建快照；无 Session 的 workspace 初始化/curator/cache/watch/install 使用 WorkspaceOperationGrant 和 workspace 控制 receipt。已有 Session 的初始化在 writer、固定 engine 与对应 activation/OperationGrant 门禁校验后绑定已安装 snapshot，复用 Config 的必要装配顺序。模型推进必须另有 RunnableGrant，不能借初始化资格调用模型。所有物理 phase 都有明确 owner，不能 selector 启动。watcher 属 workspace Runtime，Session view 订阅版本；Harness detach 不停共享 watcher。workspace remove/reload/daemon close 按 generation 关闭新更新、drain 所有回调/写入再释放 watcher；子任务从父亲明确继承的 revision 构造自己的 view，禁止暗读主 workspace 的 Config。

## 5. C08：MCP 的完整域边界

选择 MCP connection/pool 在 Runtime 服务拥有，发现结果作为不可变 catalog 给 Harness；保留 McpClient/McpClientManager/McpTransportPool/SessionMcpView 算法与预算，不再在 Harness 另建客户端。进程共享与否由原 pool key/transport 策略决定，workspace 总预算/ProcessRegistry 必须对 legacy+Managed 共计；不能每个新 view 重置预算。

```ts
interface McpServerDescriptor {
  serverId: string;
  name: string;
  revision: number;
  source: SourceStamp;
  owner: 'workspace' | 'session' | 'client';
  transport: 'stdio' | 'streamable-http' | 'sse' | 'sdk';
  connectionRecipeRef: DurableRef;
  credentialBinding?: SecretHandle;
  admissionRef: DurableRef;
}
type DiscoveryState = 'complete' | 'partial' | 'failed' | 'stale';
interface McpCatalog {
  revision: number;
  server: McpServerDescriptor;
  connectionGeneration: number;
  toolsRef: DurableRef;
  resourcesRef: DurableRef;
  promptsRef: DurableRef;
  discovery: {
    tools: DiscoveryState;
    resources: DiscoveryState;
    prompts: DiscoveryState;
  };
}
interface ManagedMcpService {
  configure(request: McpConfigurationCommand): Promise<ConfigInstallReceipt>;
  discover(serverId: string, revision: number): Promise<McpCatalog>;
  invoke(request: McpOperationBinding): Promise<McpOperationReceipt>; // kind=tool_call|resource_read|prompt_get
  status(binding: McpOperationBinding): Promise<McpOperationStatus>;
  cancel(binding: McpOperationBinding): Promise<McpOperationStatus>;
  release(lease: McpLeaseBinding): Promise<DrainReceipt>;
}
```

`McpOperationBinding` 必需 sessionKey/operationId/configRevision/serverId/serverRevision/connectionGeneration/nativeRequestId/kind/argsRef/deadline。tool_call 必需 activationFence、executionCallId、definition digest、permission receipt；模型发起的 resource/prompt 意图同样先核对 activation。用户显式 resource_read/prompt_get 采用已受理 operation 的 OperationGrant，不伪造模型 grant；resource 有 URI、prompt 有 name/arguments，均必须来自本 session 允许的 server，不接受跨 workspace 的 serverName-only 调用。ManagedMcpService 实例绑定可信 Session/workspace 作用域，不能由方法参数切换 owner。

`McpConfigurationCommand` 使用 CommandMeta、OperationGrant、expectedRevision、action=add/remove/reload、source/owner 与 serverDescriptorRef；add/reload 必须提供经验证定义，remove 只引用原 server/revision。`McpOperationStatus` 返回 binding、phase、pending/settled/outcome_unknown 与 receiptRef；`McpOperationReceipt` 在 settled 时提供原 response/error ref 与 CommitReceipt；`McpLeaseBinding` 是 workspace/session/client owner、serverId/connectionGeneration/leaseId，`DrainReceipt` 记录原 lease、是否真实释放及残留 owner refs。类型按 action/phase 分型，禁止互不相干 optional 字段拼出成功。

旧 ACP resource/prompt 公共返回仍适配原 ReadResourceResult/GetPromptResult/错误形状；内部大数据走 DurableRef，不丢掉 resource blob、mimeType、完整 prompt messages/content union。旧 slash loader 首条文本/JSON.stringify 行为由旧适配保留，不能因新内部 DTO 悄改 UI。

连接状态固定 `configured/pending_approval/connecting/discovering/ready/degraded/auth_required/disconnected/retiring/released`，每一目录有 complete/partial/failed/stale 状态。`mcp-client.ts:733–780` 原生 tools/resources/prompts 并行发现，helper 会吞错误成 []；非 pool 资源空集也保留旧缓存（`:694–705`）。目标在共享 helper 返回领域状态，区分“合法空目录”与失败，旧公开列表仍兼容；跨 catalog 版本不能将失败的 [] 宣布为服务删除全部能力。

stdio：实际 cwd 和 scrubbed env 来自 Runtime view+server override；命令、args、plugin runtime paths 保留原校验；process lease 保活到最后 session/subscription/inflight 引用真实释放。HTTP/SSE：复用原 transport/HTTP compatibility/OAuth refresh/service-account/Google 凭据逻辑，持有 server session 与认证身份，release 对 Streamable HTTP 的终止 DELETE 有界等待（`mcp-client.ts:800+`），本地 transport abort 不等远端副作用撤销。SDK reverse transport：注册 clientId+connection epoch lease，在可信原客户端控制面代理，不能转换为 stdio/HTTP 或分享给其他 client。

resources/list/read、prompts/list/get 都经相同 trust/pending/disabled/budget/connection generation 检查（现有 readResource `mcp-client-manager.ts:2638+` 已有 lazy-spawn gate）。prompt get 会发网络请求，也有 operation receipt；结果是数据，不能授权额外工具或绕过 submitInput。资源订阅/更新和服务 list-changed 通知有 subscriptionId、server generation、catalog revision，旧 generation 通知丢弃，不全局广播。资源 URI 只交给原 server，不能直接在控制层当文件路径打开。

动态 workspace add/remove 更新 Workspace catalog，session add/remove 只改变 Session overlay，client 注入绑定 client lease；保留 settings shadow / runtime overlay、originatorClientId 和实际回执。相同 server 名的配置替换先 staged 新 connection，旧 binding 保留在 retiring，旧调用结束才 release；新 acquire 仍计原总预算，没容量就 wait/reject，不能临时超配。`accepted:true` 仍只代表控制操作准入，discover/connect 状态异步单独回报。

MCP 配置与非工具 resource/prompt 操作采用第 7 节领域记录引用；工具调用仍通过 acceptRuntimeReceipt 形成原 tool.receipt，不能改用 domain 来伪造物理结果。MCP cancel 记录 request 与本地 request settlement；远端确认不明为 outcome_unknown，不把 abort 当远端未执行。复用现有 guarded invocation 禁止内部 reconnect replay（`mcp-tool.ts:527–543`）；新 generation 可以为**后续明确新调用**重连，旧 call 不自动重发。保持原原生非 guard 路径的 trust+readOnly/idempotent 安全重试规则（`:448–523`），不得由远端自报 annotation 单独授予权限。Runtime 丢失且无回执阻塞恢复，server 提供明确查询/幂等协议才可注册额外恢复策略。

## 6. C09：Hooks 的确定性计划、位置和时序

Hook 编排留 Harness/注册领域适配，**执行位置按类型分派**：command 与 HTTP 由 Runtime；prompt 模型调用由 Harness（Tool-only Runtime 绝不认证或调用模型）；function 由可信 host 注册的 handler 保留本域，不能传函数字符串 eval。Runtime preflight 等待模型侧 Hook 时使用现有 invocation 的 pending request/同一个 coordinator owner；不得在 Harness 和 Session.close 各放一套模型 job registry。

```ts
interface HookDescriptor {
  hookId: string;
  revision: number;
  source: SourceStamp;
  executionSourceTag: string;
  registrationScope: 'configured' | 'session' | 'agent' | 'skill' | 'client';
  event: HookEventName;
  matcher?: string;
  sequential: boolean;
  kind: 'command' | 'http' | 'prompt' | 'function';
  definitionRef: DurableRef;
  handlerRef?: RegisteredHandlerRef;
  timeoutMs: number;
  async: boolean;
  onceKey?: string;
}
interface HookPlan {
  planId: string;
  catalogRevision: number;
  sourceResolution: 'native-hook-fallback/1';
  occurrenceId: string;
  event: HookEventName;
  inputRef: DurableRef;
  orderedHooks: Array<{ hookId: string; revision: number }>;
  strategy: 'parallel' | 'sequential';
  ownerScope: string;
}
interface HookExecutionBinding {
  hookExecutionId: string;
  occurrenceId: string;
  ordinal: number;
  sessionKey: SessionKey;
  operationGrant: OperationGrant;
  originatingActivation?: ActivationFence;
  modelActivation?: ActivationFence;
  planRef: DurableRef;
  inputRevision: number;
  runtimeBinding?: InvocationBinding;
  modelAttemptId?: string;
  handlerLease?: string;
}
interface HookReceipt {
  binding: HookExecutionBinding;
  state: 'settled' | 'outcome_unknown';
  outcome?: 'success' | 'blocking' | 'non_blocking_error' | 'cancelled';
  resultRef?: DurableRef;
  physicalStatus?: string;
}
```

`HookConfig/HookInput/HookOutput` 按现有类型完整封闭 union 编码，保留 source_type/source_id/transcript_path/cwd/event/timestamp、tool identity、permissionMode、additionalContext、updatedInput、continue/stop/decision/systemMessage/suppressOutput、artifacts。Runtime 需要读 transcript 时仅授予这一 Session 已提交只读 projection/受控本地副本，不能泄漏 Harness 主机绝对路径作为可执行权限。秘密 env/header 在执行时解析，错误与 telemetry 脱敏，不把完整 prompt/config 回显到用户。

计划先用原 registry+session manager+planner 生成并提交身份，执行结果按 **计划 ordinal** 聚合（不按完成顺序）。sequential 的每步 effective input 与已完成结果提交后才派下一项；parallel 任意回执乱序仍只聚合一次。保留原 matcher/tool aliases/agentScope、完整配置去重和当前 source 顺序。固定 `sourceResolution='native-hook-fallback/1'`：复用当前 separated user/project 与 merged fallback 的计算，不另拼 system/default 组；每项同时记录真实 SourceStamp 和原 execution source tag。因此 system/default、缺省 user/project、空对象与 undefined、trusted/untrusted 的组合均保留原 effective plan，不会因来源“清理”改变执行次数。

| 事件                                              | 目标位置/顺序，必须保留的现有语义                                                                                                                                                                                                                                                 |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SessionStart / InstructionsLoaded                 | 原逻辑 startup/resume/clear/compact 的 event occurrence；writer/owner 与 HookSystem/registry 就绪后、相关 context 消费前。`LlmClient.startChat:2167` SessionStart additionalContext 进入 chat。activation 重建不等一次新的用户 resume，不重复跑已提交 occurrence                  |
| UserPromptSubmit / UserPromptExpansion            | 原始提交与 slash 扩展分别触发；只有新的逻辑 occurrence 可运行。Hook 输出参与实际模型输入，submitted/display provenance 单独保留；阻断后不派模型，不能先 durable ACK 为模型已消费                                                                                                  |
| PermissionRequest / PermissionDenied → PreToolUse | ACP `Session:11906,12420` 的 permission gate 在 PreToolUse 前；Managed preflight 当前携带 worker Hook 回执。permission Hook 更新参数后重建/重校验 prepared input 与权限，不重用旧许可；PreToolUse 全通过、最终 guard 通过后才 execute                                             |
| PostToolUse / PostToolUseFailure → PostToolBatch  | ACP `Session:12820+` 以真实 native success/error/cancel 判定；物理工具完成与 Hook 失败分开记录；Runtime 已有 postHook 由 Harness 消费而不重跑。批次全部结算再 PostToolBatch。取消晚于 native success 不能篡改物理成功                                                             |
| MessageDisplay / Stop / StopFailure               | 保留显示流 occurrence 与终态事件区别、Stop 可要求 continuation/阻断、API 失败走 StopFailure。显示已发送与外部 Hook 完成分开记录，恢复不能重放整段流而再次发送同一副作用                                                                                                           |
| PreCompact / PostCompact                          | 压缩前策略→压缩结果提交→PostCompact；恢复引用压缩和 Hook 结果，不重新压缩/重复 Hook 来猜状态                                                                                                                                                                                      |
| SubagentStart / SubagentStop                      | 以稳定 child scope+creation/completion operationId 关联父子 receipt；不把父/子 Hook 注册合并成一个 Session 全局 map；child pending 阻止要求已完成的安全边界                                                                                                                       |
| TodoCreated / TodoCompleted                       | 沿原 HookPhase.validation 无副作用约定→Todo 原子提交→postWrite；validation/写入/postWrite receipt 独立，写后 Hook 失败不回滚已完成 Todo 或重复写                                                                                                                                  |
| Notification / SessionEnd / SessionDelete         | Notification 是独立 delivery occurrence。terminal close 在取消与工具/历史对账后、最终释放 Runtime/provider 和 writer 前发 End，并等 End 自身结果；detach 不发 End/Delete。显式 delete 后的 Hook 需要预备删除前只读 context，日志墓碑/receipt 保留，不能因历史已删除再拿不存在路径 |

命令 Hook 复用现有 process tree/TERM→KILL/wait/超时/output 算法；异步命令原语义是后台准入回执，**不是结果成功**，Runtime 持有 process/inflight lease 和最终结果。现有 MessageDisplay/StopFailure/SessionDelete surviving supervisor（`hookRunner.ts:1090+`）必须转为明确的 Runtime owned background binding；parent-independent 不得变成无 owner。取消/close drain 等真实退出后释放，不能仅清 AsyncHookRegistry。

HTTP 复用 allowedEnvVars、URL allowlist、DNS/private-host 政策与 timeout；新的显式 env 输入不能绕开这些。目标固定 redirect 策略为最多 5 次且每跳重新校验 scheme/URL/DNS/credential scope，禁止把当前自动 follow 当完整跨 host 授权。HTTP 已发出但结果未明不自动 retry。`once` 原实现按 URL+event、首次尝试前即消耗（`httpHookRunner.ts:154–169`），目标原子记录 once 消耗与 execution intent，失败也不自动恢复资格；不是“成功后一次”。

prompt Hook 沿原 model override failClosed、timeout、输出解析与 non_blocking_error 语义，返回 HookReceipt 的 orchestration 来源；模型 job 未 settled 时 Harness 驻留占槽，不标 durable_wait。未知模型、费用/权限拒绝与模型调用失败各返回现有事件适配应有的阻断/非阻断结果，不假装通过。

模型资格采用私有协议唯一 activation 的 subject 分型：`turn {turnId}` 或 `hook_operation {operationId,occurrenceId,event,phase,originTurnId?}`。已有有效 turn activation 内的 prompt Hook 绑定该 grant；无活 turn 或原 grant 已释放的 SessionEnd/SessionDelete/Notification/UserPromptExpansion 等合法 occurrence，由 authority 按已受理 Hook operation 领取 hook_operation activation，并填入 HookExecutionBinding.modelActivation。两种 subject 共享同一 Session 单调 epoch、唯一推进者、共享槽位与模型预算；Hook 用量关联 operation，并在有 originTurnId 时保留原 turn 归因，不复位原预算。

hook_operation 只调用已固定 plan 中的原 PromptHookRunner，不启动主 Agent、用户 turn、工具循环、Goal/cron 或初始化 Hook；没有资格时按原 operation/截止约束排队或返回明确不可执行结果，绝不借 OperationGrant 调模型。closing/deleting 只准入原维护操作合法的生命周期 occurrence，并在 Hook 结算前保留 writer/provider/模型凭据；其他新业务继续被封闭。authority 提交 model.attempt 与 domain.committed 的 hook_execution recordRef 后释放该 activation，不生成 turn.settled 或普通任务完成通知。SDK/function callback 不能利用这一 subject 发起未注册模型请求。

function Hook 只能通过预注册 `RegisteredHandlerRef {handlerId,codeVersion,owner,restoreCapability}` 重建；SDK callback 则绑定 client/host lease。未知 closure/无重连能力 handler 可以在原 host 驻留运行，但不得声明可 detach checkpoint；host 丢失返回 recovery_blocked(handler_unavailable)。onHookSuccess/messages context 同属 handler contract，不能只保存 callback 名字后丢掉这些回调副作用。

动态 add/remove、Skill 注册与 agent 限定注册提交第 7 节 `domain.committed` 的 hook_registration 记录引用，Hook catalog revision 单调；已开始 occurrence 固定旧 plan，remove 只停止未来匹配，旧 receipts 可结算。复用 Session 唯一 journal 的 registered hook execution 记录，不另外保存一套可独立写入的 Session 历史。command/HTTP 即使外部效应不明也有结算状态，不得为了允许恢复造成功。

## 7. 领域记录与协议一致性

本节七个 ExtensionDomain 与[存储 §3.1](managed-agent-session-storage.md#31-domain-注册索引)逐项对应；以本节定义正文，以存储索引校验完整名称集合。认识全部名称不提前启用 Skills/MCP/Hooks 或完整初始化，仍按各专项阶段与实际 capability 放行。

所有写入 Session 的扩展领域事实只使用存储规范已有的 `kind='domain.committed'`。event payload 只携带 domain/version/operationId/recordRef，详细输入、状态、输出和错误先存为受控内容资源；不增加 skill.activated、hook.executed 等竞争 event kind。`config.bound` 是原协议的配置绑定事件，与 config_install 领域提交在同一 Session 事务内产生；不在它内联第二份领域内容。workspace scope 的配置/初始化先保存在 workspace 控制 owner 的操作元数据中，返回 WorkspaceConfigCommitReceipt，不产生 Session 事件；后续 Session 绑定只引用该安装结果，不再复制安装历史。

```ts
type ExtensionDomain =
  | 'config_install'
  | 'workspace_initialization'
  | 'skill_activation'
  | 'mcp_configuration'
  | 'mcp_operation'
  | 'hook_registration'
  | 'hook_execution';
interface ExtensionDomainEventPayload {
  domain: ExtensionDomain;
  version: 1;
  operationId: string;
  recordRef: DurableRef;
}
```

| domain                   | recordRef 的内容 schema v1 / 生产者 / 校验                                                                                                                                              |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config_install           | 操作 phase、原/新 bundleRef、sourceProofRef、OperationGrant 引用、stage/enable ACK refs；WorkspaceConfigurationController，通过 authority 条件提交；enabled phase 未提交不能投影 active |
| workspace_initialization | root/config revision、FileService/registry/context/curator/watch 各阶段、原 Runtime phase receipts、资源引用；受控初始化适配，不把读快照当初始化完成                                    |
| skill_activation         | SkillActivationReceipt、原入口 cause/args、原 model activation、permission/hook catalog revision 和 Runtime args phase receipts；Skill 领域适配；模型/slash 差异及原 ID 去重            |
| mcp_configuration        | source/overlay owner、server revision、连接 generation、discover 状态与原 acquire/release phase receipts；MCP 配置适配，禁止 Session overlay 写成 workspace 广播                        |
| mcp_operation            | resource_read/prompt_get 的 McpOperationBinding、原请求/结果 refs、settled/unknown；可信 MCP Runtime 回执适配；tool_call 另走 tool.receipt，不以此旁路权限与物理结算                    |
| hook_registration        | 原 registration operation、来源、catalog revision、add/remove、descriptor refs、once 状态与 owner lease；Hook 领域适配，必须能重建当前计划                                              |
| hook_execution           | plan/binding、原 input revision、执行 phase/ordinal、Runtime/model/handler receipt ref、aggregate ref；可信各执行域回执汇合入口，不接受 Harness 自报命令已退出                          |

每种 recordRef 的 kind 固定为 `managed-<domain>`，schemaVersion=1；validator 按 domain 核对 kind/schema/归属/摘要/引用闭包及合法状态转换，不开放任意 JSON 内容。领域 operationId 幂等范围与原 CommandMeta 一致。物理工作开始前提交 intent/phase，之后按原 RuntimeReceiptStore 与 coordinator 查询，不因领域 record 缺失重做。不同来源 ToolOutcomeRef 仍受可信定义限制；领域回执不能代替 Runtime gate/物理结果。

配置/Skill/Hook 注册续存于 checkpoint 的 config/definition 和后续工作引用；Hook/MCP 未决调用续存于原 invocation/operation 与 scope lineage。A/D 需要本轮结果和引用闭包完成；B/C 只有 waiter 与原 Runtime/operation owner 已转交才可 detach。prompt Hook 模型请求或不可恢复 callback 活跃时继续驻留；配置维护 grant 不增加新的安全点。

所有新 control/event/资源采用存储规范的 8 MiB/1 MiB/256 项/深度 64 和分片规则，旧 MCP/Hook/Skill 输入输出的合法总量不因内部 envelope 缩小而丢失。catalog 列表分页并固定 revision，跨页 revision 改变返回 conflict 后重读；大正文、资源、prompt messages 用完整 refs。错误使用私有协议类别，具体配置原因放有界 errorRef（例如 source_changed、credential_required、handler_unavailable），不随意增加不受验证的顶层错误枚举。

## 8. 实施顺序与验收 E01–E07

C03 根与严格读取进入 R2.1/2.2；完整初始化/Skills 属 R5.F1，MCP 属 R5.F4，Hooks 属 R5.F5。先根/版本 gate，再初始化/Skills，之后 MCP，最后完整 Hook 分派与事件回执。各域契约已在本文确定，实施按片验证后再扩大 selector 的支持证明，不提前取消首阶段延期规则。

| 编号 | 能力与必须通过的场景                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E01  | C03 来源/根/凭据：两 workspace 不同 QWEN_HOME/runtime/system roots、dotenv/env/argv、trust；selector/bootstrap/new/load/resume/worker/reload 读取同一有效根；nearest dotenv/home redirect/baseEnv 空值/excluded keys/merge precedence；错误根与凭据 audience 被拒绝，无 process.env/cwd 污染。纯 probe 无目录/迁移/连接/Hook；缺省正常，损坏/unknown version/非普通文件/dangling symlink/读时删换拒绝，不降格为空                                                                                         |
| E02  | C03 初始化/版本：writer/owner 错误在 Goal/curator/cache/watch 前拒绝；source stage 失败保留旧版，commit 后 ACK 丢失可查原结果；无Session workspace安装返回Workspace receipt且不造Session；跨 Session 逐个绑定可观察而不假称原子；ConfigInstall 不重开旧 epoch；旧 invocation 固定原版，撤信任封新派发，旧 generation cleanup 可达；parent/child 不借 primary Config，恢复不重复 init 副作用                                                                                                               |
| E03  | C07 Skills/指令：context/rules/extension 与 InstructionsLoaded 次数、project>user>extension>bundled、name排序/priority、safe/bare、disabled、paths、model/slash 差异；合法外部软链/远端无挂载、发现后换文件、重复加载、模型/UI/校验同 revision；权限/Hook/模型选择与 args 写入/撤销的前后崩溃恢复均不复用旧 authority 或重复副作用                                                                                                                                                                        |
| E04  | C08 来源/发现：defaults/user/project/system/session/CLI/extensions/runtime/client 冲突和 shadow/remove、allow/excluded/pending；pending 连 lazy resource spawn 也拒绝；stdio/HTTP/SSE/SDK、resource-only/prompt-only、合法空与 partial failure、catalog分页/blob/多消息prompt；旧通知不改新版，client lease 不跨会话借用                                                                                                                                                                                  |
| E05  | C08 生命周期：legacy/Managed 共用总预算和 process owner、同名替换新旧 generation、OAuth过期/错误账号、SDK失联、重发现仅影响新调用；cancel 后迟到成功、远端 outcome_unknown、不重放 guarded call、HTTP终止 DELETE超时、close/reload全drain；所有 phase/ACK窗口恢复查询原调用，无假成功或提前释放                                                                                                                                                                                                           |
| E06  | C09 来源/时序：system-only/default-only、user present/project absent、空对象/undefined/trust 的 merged fallback 矩阵与原生次数一致；extension/skill/agent/SDK注册、四种runner、parallel乱序/sequential变参、permission重校验、Pre拒绝未执行/Post失败工具已成功/PostToolBatch只一次；完整触发矩阵、Todo validation/postWrite、parent/child隔离和外部旧返回保持                                                                                                                                             |
| E07  | C09 取消/恢复：intent/Runtime结果/Session ACK各窗口丢失，once 首次失败后恢复不重试，async surviving process实际退出，HTTP已发结果未知，prompt Hook计费与流中detach拒绝，function handler失联blocked；无活turn的End/Delete/Notification/Expansion使用hook_operation，与turn竞争时唯一epoch/槽位且不生成用户turn/任务通知，不重跑init/Goal；activation recovery不重复startup/resume/Stop/End；detach不发End，close等End结果后释放，Delete墓碑可结算；HTTP重定向每跳策略、env/凭据脱敏、旧清理权限无新派发权 |

通过条件包括原入口行为、协议回执、物理进程/文件/网络副作用、Session 记录和最后清理的对应证据；单元测试或 catalog 能展示不能单独证明迁移完成。新增接口必须接到真实生产者/消费者后才记为实现，验收表存在不代表产品已通过。
