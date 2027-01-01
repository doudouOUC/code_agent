# Managed Session：记录格式、提交与协议限额

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

Rules新Session固定不可变资源、激活先提交rules_state，最终层预算包含遗漏名称/提示空间；模型receipt按原input首次绑定，恢复不读最新默认。丢失输入不会生成新的continuation链。LOCAL/SSH自动导入候选保留旧pin，并报告skipped/truncated而非承诺完整读取。

对照main `7efe2f06b0be`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。
- [#23577](https://github.com/QwenLM/qwen-code/pull/23577)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23577|PR #23577]]。
- [#23733](https://github.com/QwenLM/qwen-code/pull/23733)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23733|PR #23733]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

disabledSkills默认/单Turn覆盖、省略继承/空列表清空与首次wake绑定已进入持久设置；父Turn冻结值沿child/workflow/team。模型声明随Turn冻结，direct grant限制新准入；自启wake模型进一步固定仍是open候选。导入三个候选共享同一Service/Coordinator，不重复算服务上线。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。
- [#23385](https://github.com/QwenLM/qwen-code/pull/23385)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23385|PR #23385]]。
- [#23401](https://github.com/QwenLM/qwen-code/pull/23401)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23401|PR #23401]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

additional_instructions保存为不可变managed-host-instructions资源：Session默认revision与资源ID、Turn冻结资源ID；省略继承，空串清空，null拒绝，child/wake使用原绑定值。统一turn-settings查询保留旧Shell环境route，既有Turn不受以后默认改动影响。文本收窄须先清理历史超限行，不能只看当前writer。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23162](https://github.com/QwenLM/qwen-code/pull/23162)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23162|PR #23162]]。
- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。
- [#23287](https://github.com/QwenLM/qwen-code/pull/23287)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23287|PR #23287]]。
- [#23311](https://github.com/QwenLM/qwen-code/pull/23311)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23311|PR #23311]]。
- [#23326](https://github.com/QwenLM/qwen-code/pull/23326)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23326|PR #23326]]。
- [#23343](https://github.com/QwenLM/qwen-code/pull/23343)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23343|PR #23343]]。
- [#23351](https://github.com/QwenLM/qwen-code/pull/23351)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23351|PR #23351]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

Shell环境默认值完整替换与Turn冻结已合入，非null项的键名加值总8192字节；null删除项不计总字节数，仍须满足键数、键长及键名规则。扩展move保原固定包、配置revision和command，只用新root派生后继owner；不恢复丢失的旧文件撤销备份。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#22959](https://github.com/QwenLM/qwen-code/pull/22959)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22959|PR #22959]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

目录更新在新工作时重验模型/effort，并把上下文窗口和能力冻结到Turn/压缩请求；不追溯改旧Turn。环境候选也区分Session默认与原input/Turn冻结值，值是可读业务数据，不是凭据存储。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。


## W52独立周更复核，2026-12-28

导入候选仍是原head的持久任务、public batch checkpoint和直接详情资源引用观察；没有因周更而变成完整上传/分派/回调链路。main新增的问题开关迁移与导入候选不同，旧V1至V13基线仅保历史时点。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22497](https://github.com/QwenLM/qwen-code/pull/22497)（open）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22497|PR #22497]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

已合入恢复继续用Store确认durableSequence，不把被拒绝held batch的内存水位当持久progress；取消重开writer后原pusher按旧cursor在新Session续推。已合入的结果引用只回读本Session已提交tool_result并验证digest，不是通用文件URL或零IO。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22495](https://github.com/QwenLM/qwen-code/pull/22495)（merged）：被拒绝batch后内存committedSequence可能超过Store确认尾部，旧writer无法再提交取消/结算，重复recheck又可能重发模型。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22495|PR #22495]]。
- [#22546](https://github.com/QwenLM/qwen-code/pull/22546)（merged）：原prepareModel及模型恢复排除Hook Session，已保存模型请求不能在这些Session上恢复。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22546|PR #22546]]。
- [#22730](https://github.com/QwenLM/qwen-code/pull/22730)（merged）：Hosted截断工具响应提示本地输出文件不可靠，模型需从当前Session已提交结果中按页重读完整文本。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22730|PR #22730]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22488](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22488.md)、[#22495](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22495.md)、[#22497](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22497.md)、[#22546](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22546.md)。

跨Harness恢复保存assistant journal水位，下界前的公开回复不撤回，未保存尾部仍重建。导入详情候选用resourceId+entryKey定位单个有界bundle，避免扫描全历史；O(1)不等于零IO或不解析8MiB。writesStopped候选另提供durableSequence防内存已提交水位越过持久尾部。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22348](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22348.md)、[#22361](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22361.md)、[#22404](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22404.md)。

Core JSONL双遍引擎已合，Harness私有worker按源SHA/Range、generation与分阶段checkpoint写public/hot数据。源最多1GiB、hot32MiB、批次500 Turns/16MiB；Java仍无导入SQL任务和回调编排，内存tombstone不提供跨进程持久恢复authority。UUID索引新增最长簇诊断，不是新导入协议。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## External恢复、Drain交接与历史读优化，2026-12-25

北京时间12-24新增16个本人PR；W52累计72个，69 merged / 2 open / 1 closed，对照main `dbc335a20804`。69个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22018](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22069](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22096](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22104](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)、[#22194](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22194.md)、[#22202](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22202.md)、[#22264](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22264.md)。

反复热读用outline，只在需要input正文时按sequence读完整event；工具intent从本assistant提交处扫描。资源读回cache不为新正文驱逐旧正文，进程级body cache只向至少5分钟空闲store取空间；缺项仍回读durable。模型请求复用原message ID，保内嵌兼容与严格part匹配，并非压缩或省掉持久历史。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 数据库时钟、流式降载与常驻事件，2026-12-24

北京时间12-23新增27个本人PR；W52累计56个，53 merged / 2 open / 1 closed，对照main `b9013c266de4`。53个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22018](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22018.md)、[#22069](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22069.md)、[#22096](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22096.md)、[#22104](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22104.md)、[#22124](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22124.md)、[#22125](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22125.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)。

resident authority每64旧event做level1 deflate，保最新至少64对象与未结算delta前缀，热路用六类outline，完整读取按需解码；hash仅筛块，仍精确比ID。块/hash/outline仍随历史增长，不是常数空间。已settled模型recoveryRef加载可跳过；durable资源和未settled恢复保留，2类写后cache策略仍有效。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#20202](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20202.md)、[#20208](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20208.md)、[#20231](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20268](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20268.md)、[#20274](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20274.md)、[#20276](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20276.md)、[#20283](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20283.md)、[#20303](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20303.md)、[#20306](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20306.md)。

Runtime Session先insert、唯一键冲突后SHARE回读同身份，existingOnly仍要求READY。ACP控制回复发送时分配耐久序号；工具详情按原调用回读且有512页/8MiB预算，输入计数有界4096 UTF8字节。boot lease仍提案，V1只有ticket增表。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19798](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19933](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#20042](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20042.md)、[#20047](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20047.md)、[#20048](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20048.md)、[#20053](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20053.md)、[#20072](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20072.md)。

空用户消息claim的单SQL授权快照可免事务返回；非空重新在READ_COMMITTED下锁定授权和claim。journal refs一次多值INSERT、activation续租合并head写都保留原校验/事务，不是整个流程只剩一条SQL。main仍58表，新增本轮无DDL。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 指令固定、热路径降载与临时文本对账，2026-12-12

北京时间12-11新增13个本人PR，均merged；W50累计71个，70 merged / 0 open / 1 closed；main `d55e7fb88be6`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19790](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19888](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)、[#19894](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19894.md)、[#19901](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19901.md)、[#19917](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19917.md)、[#19926](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19926.md)、[#19929](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19929.md)、[#19933](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19933.md)、[#19949](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19949.md)、[#19953](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19953.md)、[#19959](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19959.md)、[#19975](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19975.md)。

新增个人/默认指令两表与Workspace字段；Session首次非空pin后恢复读原ref。只读授权单SQL无行锁，真正写入保留Session/head/owner围栏。parts事务内合写、projection_due_at固定due及Turn delta watermark各有不同职责；V1开发catalog需重建，无在线升级链。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 后台Trace、存储热锁与单次解码边界，2026-12-11

北京时间12-10新增18个本人PR：17 merged / 1 open / 0 closed；W50累计58个，56 merged / 1 open / 1 closed；main `7529f257a007`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19685](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19729](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)、[#19731](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19731.md)、[#19737](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19737.md)、[#19772](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19772.md)、[#19783](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19783.md)、[#19790](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19790.md)、[#19792](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19792.md)、[#19798](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19798.md)、[#19807](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19807.md)、[#19817](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19817.md)、[#19821](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19821.md)、[#19888](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19888.md)。

四类行增加trace-only列，Turn/message增加非唯一访问索引；main仍56表，V1重建无升级链。物化改锁stream、retirement与其串行，cursor-only保持原Turn/Session围栏；资源Map只活在同一提交事务。typed decoded line仍是候选。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## Tracing、冷开恢复与P2-a最终范围，2026-12-10

北京时间12-09新增14个本人PR：13 merged / 0 open / 1 closed；W50累计40个，39 merged / 0 open / 1 closed；main `02e2dd895050`。本节覆盖下方旧日期中重叠的现状；关闭方案不算main能力，创建周和历史正文不移动。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19559](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19559.md)、[#19581](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19581.md)、[#19635](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19635.md)、[#19640](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19640.md)、[#19685](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19685.md)、[#19688](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19688.md)、[#19729](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19729.md)。

ma_turn/ma_operation新增可空traceparent/tracestate，排除业务digest，main仍56表；V1开发catalog重建无升级链。restore页1000仍受8MiB限制，已解析行共享scan、诊断4来源预读仍顺序校验；record CPU优化已合入，非JSON.parse入口仍保对象校验。P2-a扩大method CHECK已进入main。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## ingest降载、ACP互通与Shell捕获，2026-12-09

北京时间12-08新增11个本人PR：10 merged / 1 open；W50累计26个，25 merged / 1 open / 0 closed；main `ad796ee67cdf`。本节明确覆盖下方旧日期中重叠的现状，保留原PR创建周及独立设计。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)、[#19439](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19439.md)、[#19478](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19478.md)、[#19497](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19497.md)、[#19502](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19502.md)、[#19522](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19522.md)、[#19542](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19542.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

ingest读取与写入优化不移除retired/writer/placement围栏；reply/undeliver按业务唯一键更新以避delivery交集锁。retention现在仅随Broker启用，旧toggle告警且无效。候选P2-a只改ACP method宽度和CHECK，main/candidate仍56表，V1重建不升级。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## W50首日：请求围栏、ACP与Hook输入，2026-12-08

北京时间12-07新建15个本人PR：13 merged / 2 open / 0 closed；主干对照 `5afe3392f9e7`。两个未合入PR仅登记当前open diff，本节覆盖下方旧日期中重叠的现状，不移动原创建周。

[#19313](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19313.md)、[#19314](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19314.md)、[#19316](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19316.md)、[#19320](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19320.md)、[#19324](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19324.md)、[#19328](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19328.md)、[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19393](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19393.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19397](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19397.md)、[#19405](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19405.md)、[#19409](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19409.md)。

引用缓存最多32项ref/nested而不保bytes；MYSQL_INLINE已物化读在授权、scope/digest验证后requireLive。journal提交复用根快照和records，ingest普通水位复用但终态仍读SQL。work-poll保逐项CAS后批读body。P0扩原ACP请求表stream_scope/emitted_event_id，仍56表；V1变动要求重建开发catalog，无原位升级链。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 验证命令见实现页；历史正文及独立设计保留。


## W49 周更复核，2026-12-07

独立核验北京时间11-30至12-06完整创建周，87个本人PR：86 merged / 0 open / 1 closed；86个merged均在main `085539c608d7`。本节覆盖下方日更中重叠的现状，旧日期快照及原PR范围保留。

[#18934](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18934.md)、[#19274](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19274.md)、[#19287](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md)、[#19305](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md)、[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md)。

19274声明nested refs、19287单项released是各自原增量；当前main为最多32项known ref/nested缓存，命中仍requireSameRef，未命中回原读取解析，clear清空，不缓存bytes。19305只减本地stringify副本的重复校验，外部/持久journal解析器不变。

MYSQL_INLINE单读/批读已持有并验证完整字节，返回前requireLive，不再为该分支建临时readlease或更新批读last_verified_at；非inline单读走原readResource。V1仍56表，两列delivery索引和三列turn_delivery索引并存，开发catalog须重建，无原位升级链。

本次核对完整PR diff/changed files、固定head和最新main，仅执行文档与源码静态检查；未运行产品测试、构建、CI、MySQL、Hosted或部署/性能验收。验证入口见实现页。


## 请求预算、Turn槽位与模型轮次，2026-12-07

main `03ee6bfaef7f`；12-06新建本人PR新增7个，W49累计87个：84 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19270](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19270.md) 已合入：Session交付重启回复期限，leased fresh ingest可续排队；死holder修正仍open。

[#19274](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19274.md) 已合入：模型发布声明nested refs，stage闭包免重复解析；后续释放缓存另归19287。

[#19280](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19280.md) 已合入：扩展maxTurns约束模型轮次，原prompt stamp延续恢复预算。

[#19287](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19287.md) 已合入：仅缓存最后一个释放声明的引用列表，重复提交仍验完整ref。

[#19289](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19289.md) 已合入：可选并发Turn槽位门先保cancel/decision，parent等待child暂让槽。

[#19305](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19305.md) 当前open diff：本地JSON副本保字节/深度门，外部记录parser不变。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 已合入：普通push在原writer/Session/Turn CAS条件下接纳遗失202。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 已合入：原Harness终态退休SDK prompt标记，下一prompt有界等待清理。

main仍56表；V1请求表已增加timeout_millis、is_turn_start并扩展delivery索引，无升级链。19274只复用staged声明引用，19287再保留单个released ref/nested而不保bytes，服务端完整性/闭包仍原路径。19305仅为本地提交描述副本减重复校验的open方案。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## Pull轮询、权限合入与ingest后续，2026-12-06

main `df5fbc2cd0a0`；12-05新建本人PR新增8个，W49累计80个：77 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19202](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19202.md) 已合入：副本内新claim串行，tenant guard超时后跳候选，保原身份锁序。

[#19233](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19233.md) 当前open diff：普通push可在严格CAS前提下接纳遗失202；main仍原not_ready拒绝。

[#19242](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19242.md) 已合入：Skill grants仅修事务可写性，原writer/policy授权不变。

[#19250](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 当前open diff：原Harness终态证明退休SDK prompt标记，下一prompt有界等清理。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 已合入：默认关闭的策略门与Skill持久激活授权；19242修可写事务。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 已合入：声明/pin/发布者策略交集的MCP trust，显式规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 已合入：子代理模式受声明/父/策略上限，includeSubagents显式查询。

main仍56表。19169最终增加的包权限元数据已经落地，无V2升级链；19242只修skill-grants鉴权upsert的可写事务。19233的admission CAS及19250的source_key终态证明均仍open，不当作当前main持久路径。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## 锁优化后续与扩展权限边界，2026-12-05

main `e474234acb96`；12-04新建本人PR日更，新增10个，W49累计72个：68 merged / 3 open / 1 closed。本节取代旧日期重叠现状，保留原PR和创建周。

[#19115](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19115.md) 关闭未合入：413分类与异常保真仅作历史方案观察。

[#19140](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19140.md) 已合入：锁级别/预读连接整理和回归定义；puller兜底后被19147撤回。

[#19147](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19147.md) 已合入：IT真实注册、移除puller回读、资源冲突读用SHARE。

[#19168](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19168.md) 已合入：显式caller deadline API贯穿source/poll准备；公共入口尚未传入。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 当前open diff：策略约束的allowedTools与先持久激活；main尚无该能力。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 当前open diff：trust须发布者/pin/策略授权，显式审批规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 当前open diff：子代理模式取声明/父/策略最低权限，SQL重验原launch。

[#19103](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19103.md) 已合入：OSS外移、operation粒度claim和三个索引；未执行并发/性能验收。

[#19104](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19104.md) 已合入：共享读锁、延迟stream与version CAS；后续修正另见实现页。

19115关闭未合入，413上传分类不记main修复。19168新增caller deadline API，但公共HTTP入口仍调用旧重载、阻塞I/O不保证即时中断；包对象/SQL请求清理和原完整性围栏继续有效。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、MCP实进程、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期历史及独立调度设计保留。

## Pull无TCP与多副本部署/恢复，2026-12-04

main `5376e2a4b495`；12-03新建本人PR日更，新增19个，W49累计62个：60 merged / 2 open / 0 closed。本节取代旧日期重叠现状，保留原PR范围和创建周。

[#19022](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19022.md) 已合入：SQL契约、lease/generation与跨副本readiness同步。

[#19062](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19062.md) 已合入：cleanup共享节奏、wake前缀继续点，main V1累计56表。

[#19074](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19074.md) 已合入：相关Session写用RC，真实deadlock在事务外有限重试。

[#19102](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19102.md) 已合入：减少重复读和monitor持有，未执行性能/并发验收。

[#19103](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19103.md) 当前open diff：OSS外移、operation粒度claim和三个索引，main未采用。

[#19104](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19104.md) 当前open diff：只读降共享锁与version CAS，main仍原写锁路径。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 已合入：SQL ACP多副本关联/代际SSE及最终取消竞态处理；未独立验收。

[#18979](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 已合入：有持久回读前提的authority历史淘汰，未报告堆实测。

[#18981](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 已合入：external Workspace/独立scratch按原身份冷接管。

main V1现56表：共享契约、三ACP表、cleanup retry/wake proof均已纳入，无V2升级链。19102已合入重复锁/Java pinning优化；19103/19104仍open，分别涉及OSS外移及publication/GC、FOR SHARE/延迟锁/CAS；候选仍56表，batch2另加三个索引。本次无MySQL/OSS并发或性能数值。

本次核对完整changed files/patch、固定PR head和最新main，并执行文档引用/统计/源码静态审计。未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。 验证入口见实现页，旧日期历史及独立调度设计保留。

## P5交付与P6/ACP/内存候选边界，2026-12-03

main `d6a7128438d7`；本节为12-02新建PR日更，取代下方旧日期重叠现状，不改原PR范围或创建周。新增15个本人PR，W49累计43个：39 merged / 4 open / 0 closed。

[#18924](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18924.md) 已合入：unbound 创建仅重试真正 deadlock victim，保原 receipt/actor/digest。

[#18930](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18930.md) 已合入：pull-only 大包走交付时签名对象链接，原准备链与容量/期限保留。

[#18934](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18934.md) 已合入：32项内联消息批读与256MiB可配 body cache，保逐项完整性。

[#18953](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18953.md) 已合入：Turn lease/重试/ingest 同 DB时间域，非所有业务时钟迁移。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 当前 open diff：SQL连接/原请求关联、代际SSE与客户端重连；main仍进程内ACP试点。

[#18972](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18972.md) 已合入：退役后按原请求清缓存，满容量时保守批量回收失效槽。

[#18979](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18979.md) 当前 open diff：有持久回读前提的历史淘汰，未报告堆内存实测收益。

[#18981](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 当前 open diff：扩展外部请求的原Session冷接管，main仍仅external-files。

[#18994](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18994.md) 已合入：专属binding行不等于实际Runtime活动，保其余零活动证明。

18934批读最多32项、每项64KiB内联message，保grant/retention/哈希与顺序；body cache默认256MiB。18979候选才添加authority历史淘汰：32MiB估算近期delta、64普通receipt及Store完整性回读，不是进程RSS硬上限。ACP候选18955新增3表到53，当前main没有这些表；V1重建无升级链。

本次核对完整 changed files/patch、固定 PR head 与最新 main，并执行文档引用、统计及源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、OSS、Kubernetes、provider、性能或浏览器验收。各验证入口见对应实现文档，保留下方旧日期历史及独立调度设计。

## P3/P5后续实现、ACP与CI边界，2026-12-02

main `0155cf6e140f`；本节为12-01新建PR日更，取代下方旧日期重叠现状，不改原PR范围/创建周。新增16个本人PR；W49累计28个，27 merged / 1 open / 0 closed。

[#18803](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18803.md) 已合入：消息队列内外事务使用 READ COMMITTED，保留 Session 锁与原幂等。

[#18808](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18808.md) 已合入：共享50ms批量唤醒，保SQL权威、5秒安全重查和协商100ms检查。

[#18822](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18822.md) 仅测试合入：记录停滞/drain后恢复位置，原用例只验证安全对照。

[#18837](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18837.md) 已合入：数据库级需求数/最老年龄gauge，5秒缓存、失败NaN；非autoscaler。

[#18839](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18839.md) 已合入：load先于请求、quiescing claim归还、虚拟线程同drive等待；不改停滞/lease窗口。

[#18845](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18845.md) 已合入：原operation围栏下生命周期placement-only claim，close无holder不伪造回答。

[#18870](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18870.md) 已合入：holder上的side-query/client-files，路径限定剥凭据、原身份与nonce派生恢复。

当前V1仍50表，没有新升级链。消息队列内外事务READ COMMITTED并保原Session锁。通道入库前剥writer/side-query claim/Store/client-files token，交付时按原身份与nonce派生恢复；持久请求仍保存正文和元数据，但不保存上述明文token，原凭据hash校验保持。不能把已交付未知写入当作安全重试。

本次完整核对 changed files/patch、固定 PR head 与 main，执行文档引用/统计/源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、provider、性能或浏览器验收。 保留下方旧日期历史与独立调度设计。

## P1.2接线、P3前两步与外部Runtime恢复，2026-12-01

main `347961396523`；本节按11-30创建窗口整理，重叠现状取代下方旧日期“holder尚未接线”等口径，保留各PR原范围与历史。W49新增12个本人PR，均merged main；不移动旧周PR。

[#18684](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18684.md) 已合入：请求表、DB deadline、boot/epoch围栏和交付证据；原PR不含通道接线。

[#18690](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18690.md) 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。

[#18705](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18705.md) 已合入：pull-held原Turn lease先交接再events/push，取消经通道并保单终态。

[#18720](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18720.md) 已合入：release原事务过期当前epoch请求，takeover继续撤销更旧epoch。

[#18728](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18728.md) 已合入：持久drain fence下重放原seed取得停机证明，不重新准入为READY。

[#18737](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18737.md) 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。

[#18751](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18751.md) 已合入：external-files冷副本attest/adopt原Session，无新acquire或常规请求重派发。

V1当前50表，ma_harness_request及ma_session pull-held标记已在main；release和takeover分别在原事务过期当前/旧epoch未完成请求，保交付证据。60秒有界sweep清deadline后10分钟数据；原地基线需重建开发目录，没有升级链。外部文件冷副本只attest/adopt原持久Session，drain首provision也只重放原seed并存DRAINING，不新建身份或宣称新READY。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## 请求表主干原语与候选目录差异，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

main和候选V1均为50表，但main没有is_harness_pull_held标记且请求契约/实现不同；同名表和相同数量不是目录兼容证明。main的enqueue锁Session核placement，交付/回复用DB deadline与boot CAS，close保留交付证据，takeover过期旧epoch、retirement/sweep有界清理；没有候选凭据恢复或自动sweep接线。V1仍按重建开发目录处理，无原地升级链。

本次只做完整周分页、PR文件/patch与源码、格式/引用/命令静态复核；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。后续main事实不倒算为本周PR原始diff，也不新增窗口外/其他作者PR条目。

## P1.1 CLI、公开 Skills 与 P1.2 候选，2026-11-30

main `e890893740a8`；本节整理11-29日更，重叠状态和能力取代旧日期口径。

[#18638](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18638.md) 仅dev/managed-agent已合入、未进入main：独立park观察lane，按boot/event/placement锁内fence。

[#18671](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18671.md) 仅测试合入：双Java故障、批次重放/乱序、取消及stream/ingest事件等价定义；无本次测量结果。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md) 当前open：request持久化/凭据恢复、full poll与CLI executor已有代码，但feature广告/Java transport/reply面未齐。

18682当前open diff不是空schema：有placement-fenced JDBC request、凭据redact/restore、full poll/显式pullHeld及CLI unary executor/events-push/watchdog；但未广告holder-channel/1，Java/SDK transport、reply HTTP和完整holder路由仍未接齐，不能承诺非成员/全量stream-free P1.2。

main V1仍49表；18682候选50表，新增ma_harness_request和pull-held标记，不能与main目录混用或以表数推兼容。18638只在dev的原attachment观察fence不倒算为main修复；均无原地升级链。

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。

[#18557](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18557.md) 已合入：默认关闭的fresh ingest选择、原子RUNNING owner转交、取消优先认领和重放202推送；非全量无stream。

[#18559](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18559.md) 已合入：默认关闭MySQL-only GC wake，SQL任务权威和1秒polling兜底；不含全量清理/receipt裁剪。

[#18589](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18589.md) 已合入：DB时钟30秒claim reservation，成功writer acquire消费；不绕过原takeover/lease证明。

[#18592](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18592.md) 已合入：默认关闭P1.1私有poll/claim与30秒push fallback；当前CLI poller和P1.2 holder通道仍未实现。

[#18594](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18594.md) CI定义已合入：MQ case强制参数、精确method选择与报告fail-closed；非本次实测CI通过。

[#18608](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18608.md) 已合入：GC source扫描USE改FORCE unique-id索引，更新查询预算测试识别；未量化性能。

event-ingest.enabled现在已由18557接到fresh submit与原子RUNNING owner转交，默认false；成功后Java不再为该Turn开stream，取消仍可立即认领，重放202重启推送。关闭/能力不足及已有恢复保stream；这取代旧日期“尚未接线”，不代表部署已开启或Java死亡连续执行已验。

P1.1的30秒DB reservation、私有poll、静态成员容量门与30秒push fallback已合；harness-pull.enabled默认false。当前CLI/Core没有work-pull/1广告或poll loop，P1.2 holder-channel/请求回复表和未配置成员仍仅设计，不能把服务端片段说成已运行的完整pull或取消Java直连。

GC MQ为默认关闭的MySQL-only wake：SQL operation/claim/generation/cursor仍权威，DELETE完成后尽力发独立DELAY topic/普通group，1秒polling保漏消息/后续页/lease恢复。worker可分离，三配置全空polling-only、部分配置拒启动；不实现外部对象清理或30-kind receipt裁剪。18594让CI强制精确case与报告，18608固定source索引；本次均未执行。

V1仍49表，18589在ma_session加demand/reservation两列与索引；按当前baseline重建开发目录，无升级链。P1.2设计的ma_harness_request和pull-held标记不在当前schema；并不以表数相同推断旧目录兼容。

本次仅完整diff/文件、源码、引用、格式和命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及现有调度设计，createdAt归属周不变。

## 共享 Broker 入口与事件 ingest 前两片，2026-11-28

main `95502a5c27b9`；本节更新11-27日更，重叠状态、配置和路径取代下方旧日期口径。

[#18506](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18506.md) 已合入：生成列待办索引与500键OR等值查询；保原结果语义，未独立验证执行计划或性能收益。

[#18509](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18509.md) 已合入：Store接收端与共用recorder，保writer/Turn owner和cursor；Java fresh提交选择/lease handoff仍未接线。

[#18519](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18519.md) 已合入：显式eventDelivery的Harness条件推送/heartbeat与封存marker；Java正常调度选择和owner转交尚缺。

ingest接收端要求原writer/placement和harness:boot Turn owner，条件推送器只在显式eventDelivery请求启动。Java/SDK正常提交选择与owner handoff尚缺，设计的开关也未接线；正常Turn仍用consumeStream，不是已启用的pull scheduling或无驻留Java执行。sealed park marker是一次尝试，失败仍依赖原lease恢复。

V1仍49表，新增replay floor generated flag/复合索引；旧开发目录重建，无升级链。水位查询仍500组精确tenant/session键，SQL改OR等值；未独立核执行计划或量化性能。

本次仅文档/源码静态核验，未运行产品测试、构建、typecheck、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及已有调度设计，不改createdAt周归属。

## 多实例恢复与停靠释放，2026-11-27

main `afcc98595ac6`；本节更新11-26日更，重叠状态/实现取代下方旧日期观察。

[#18353](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 已合入：最终为Shell/Hook/MCP闭合记录校验和publisher generation fencing；早期身份读取补丁不在最终diff。

[#18404](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18404.md) 已合入：协商后quiesce→seal→可重试ownership release；离任回收仍需精确SQL租约/seal证明。

[#18419](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18419.md) 已合入：原wake prompt上限统一128并扩展验收定义/CI预算；不改原身份或提供升级链。

[#18426](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18426.md) 已合入：SQL哈希ticket、DB时钟30秒和条件DELETE单次消费；upgrade重读binding，配额是软预算。

[#18443](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18443.md) 已合入：原锁/证明下RELEASED takeover将旧lease截至DB now，不抢占普通活写者。

V1因SQL终端票据增为49表，parked/action prompt上限128；开发旧目录重建，无升级链。ticket预算为并发可超出的软上限，票据只存hash；SSE通知仅促使按原cursor回读。

本次仅文档/源码静态核验，未执行产品测试、构建、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留完整旧日期史料和createdAt周归属，不采用旧段状态作为当前承诺。

## S8a、职责拆分与验收边界，2026-11-26

main `be11490df47e`；本节更新11-25日更。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 已合入：Runtime状态/Boot/模型配置和固定定义用命名值，保历史wire/digest与动态扩展。

[#18278](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18278.md) 已合入：四字段Object命名值替代Map索引，保历史数值/null、wire与摘要，不增值验证。

[#18353](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18353.md) 当前open：ResultSet共用UTF8身份读取消除String/byte[]假定，并增加version0两lane验收定义。

V1仍48业务表，未新增升级链或数字storage reader。闭合JSON与measurements命名投影保原wire/digest；18353只改身份读取，不放松同host目录重叠拒绝。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。

[#18151](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18151.md) 仅设计与实施前测试合入：按冷恢复前提分切片扩大停靠，未一次实现图片/wake/Hooks/MCP 等能力。

[#18186](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18186.md) 仅设计修正合入：原回收保护要求后续由18234实现，受限MCP审批由18236接线。

[#18187](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18187.md) 已合入：后台能力随 grant 协商，staged wake 使证书立即到期而保留原身份，事务解除 SQL 停靠。

[#18190](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18190.md) 已合入：资源/artifact 类型对齐，转换放在 probe 侧并保精确残余条件；MySQL 计划断言未独立执行。

[#18194](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18194.md) 已合入：wake owner 证书和 grant，不新建 ma_turn；按原输入/审批修订唤醒并保 cleanup 边界。

[#18195](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18195.md) 已合入：名称/测试对齐既有36 UTF16单元门，不改变生产长度算法。

[#18211](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18211.md) 仅测试合入：从索引名提升到实际复合键使用列，增加取消证据规模场景。

[#18234](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18234.md) 已合入：sealedFor仅给无Action证书的owner回收证明，idle/expedite共用。

[#18236](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18236.md) 已合入：owner限定、Hook结果digest只读恢复、MCP原目录/输入核对及bare-load保护；非任意Hooks/MCP放行。

[#18267](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18267.md) 当前open：状态/boot/model/定义投影改命名值，保wire/digest与动态扩展，不是schema迁移。

当前资格不再沿用旧日期段的图片/lineage/wake/Hooks/MCP一概拒绝：原输入、保存计划、owner、Hook结果和MCP原目录仍逐项校验。wake owner无SQL Turn，background staged wake保原证书并使其到期；command-step wake、activation Hook owner等仍拒绝。action-parking默认关闭且要求wake-dispatch，MCP还需可保留连接；不等于部署已开启。

main V1仍48业务表，新增wake_seal_parked_owner并对齐resource/artifact文本连接；无数字storage reader协商，开发catalog重建而非升级。闭合JSON候选未改DDL或持久wire。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## W48 恢复与停靠覆盖增量，2026-11-24

main `2fef40262f36`；本节更新北京时间11-23创建的个人PR，保留旧日期史料，重叠状态与实现边界以本快照为准。

[#18151](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18151.md) 仅设计与实施前测试合入：按冷恢复前提分切片扩大停靠，未一次实现图片/wake/Hooks/MCP 等能力。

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

[#18048](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18048.md) 已合入：新资源/pack/output key 改可读身份与 slot，已有对象继续按 SQL 保存的 object_key 读取，不迁移旧对象。

[#18058](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18058.md) 当前 open：按类别收紧身份准入并改部分 VARCHAR，跨表协调键用有界可逆 ASCII refs；仍有二进制列及 stage hash，不是全库完成。

[#18110](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18110.md) 已合入：资源 publish 先核单路径段，stop 先做 tenant 持久预检再 adopt，测试用 close 后惰性等待最终写链。

[#18115](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18115.md) 当前 open：WeakMap 注册/冻结 waiter、带 prompt/expiry/revision 的 seal、Turn CAS 和事务解除停靠；默认关闭且要求 wake dispatch。

当前 main V1 为48业务表、无数字reader协商；Action parking及完整身份迁移候选不是 main 承诺。旧日期段保留，重叠状态、列/索引、路径及阶段边界以本节为准，PR 按 createdAt 固定归属周。本次仅静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。

## 同行键清理、被动唤醒与后台观测候选，2026-11-22

main `14b52c7e1606`：[#17927](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17927.md) 已合入最终版（+839/-99，27文件）：guard 为 VARCHAR96/0900_bin，保参数化 SQL 与原锁域；最终另删 memory_store/package/settings 重复键，后续同行 scope 迁移由18019完成，不是全库 VARCHAR 转换。

[#17944](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 已合入最终版（+1468/-20，14文件）：无stage内容准入保完整贡献/摘要，逐包 degradedComponents 从active bundle公开；staged失败不降级、64KiB仍fail-closed。

[#17953](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17953.md) 当前 open：worker 捕获/outbox、Broker 单拉取者 staging、先 attach 后 drain 和后台 seal 候选；main 无第48表及3b接线。

[#17958](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17958.md) 已合入：逻辑 alias 保 alias_key，物理 owner 保 storage_key；删重复列/唯一键并同步注册、迁移和 admission。

[#17960](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17960.md) 仅设计合入：修正74/128与73/256身份预算，保 receipt 生成身份，区分同行冗余键和跨表原子簇。

[#18019](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-18019.md) 已合入：同行 hash 改原业务键、保 VARBINARY/登记标记/跨表与生成身份，前缀仅非唯一索引；不是全库去哈希。

当前 main 仍47业务表、无数字reader协商；原3a到期仍active的描述已由 transport passive 修正取代。3b仅 open 候选，不把设计或测试定义当已部署能力。

本次仅核完整 diff/文件、源码与测试定义并静态审计，未运行产品、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期段，重叠状态、键路径与方案以本节为准，createdAt 周归属不变。

## 版本事实、wake戳与恢复收敛，2026-11-21

main `0ca8266fff86`：[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md)已合入最终+5800/-724、73文件：保SQL/GC/未知PUT债务边界，最终撤回PUBLIC Session的channel scope-key join，发现SQL移ChildResultRelayQueries；后续正文回收见17907。原规模不计后续PR。

[#17864](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17864.md) 数字storage-reader头/字段/bean已删除；has_activity_diagnostics单调事实保restore重建。新header省minimumReader、显式旧字段仍验证；Action普通v3/批量question v4。V1仍47表、重建开发catalog，不是reader5继续协商或旧状态兼容。

[#17869](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17869.md) 原3a的独立dispatcher/四态proof/不入缓存路线由seal-time wake stamp替代，后续17908有代码；本 PR 仅为设计交付，不把历史H2复现当MySQL验收。

[#17886](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17886.md) ACTIVE head可凭同turn的native来源terminal、无cached attachment/active Turn/其他durable义务返回ready；SQL终态/缓存空单项不足。recheck typed decline409，其他不可达503并保cause。

[#17907](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17907.md) 正文回收撤ACTIVE-only，以coverage/PUT闭合及原锁证明推进SEALED包退出32项窗口；pristine/header/original receipt读SQL空正文时从pack按原revision/digest/length回读。

[#17908](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17908.md) 默认wake-dispatch.enabled=false，acquire/renew grant广告后才放行未来未尝试wake。正常seal认证精确revision，acquire清戳；现有兜底到期跳proof后被动load，无戳保旧证明。transport未来/空pending给NOT_DUE，到期仍原activateForWake；不新增dispatcher。

[#17912](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17912.md) 独立3b仍仅提案：worker捕获/Monitor策略/有序outbox，Broker现有租约下拉取stage，先attach后drain、稳定record水位幂等及仅排空终态wake。取代父设计持久worker授权/三方交接；stage原始字节不先于journal提交删，无3b运行时接线。

[#17927](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17927.md) 当前open只把ma_tenant_guard两domain改VARCHAR96/0900_bin可读scope，仍参数化插入/锁与timeout；全库去哈希只是计划，不能作为main能力承诺。

[#17944](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 当前open无stage时只用内容视图过profile门，保完整贡献/摘要；逐包degradedComponents持久进bundle并从active快照公开。staged失败不降级，64KiB仍fail-closed，不能作为main能力承诺。

[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) 的原设计/Phase1边界保留；当前状态由后续seal戳与native-terminal代码扩展，不再一律要求所有pending notBefore常驻，也不把所有ready概括为SEALED。

本次仅核完整diff/文件、源码与测试定义并做静态审计；未运行产品、构建、CI、MySQL、Hosted、OSS、性能、provider或浏览器验收。保留旧日期段，重叠状态/路径/reader与方案以本节为准，不移动createdAt周归属。

## MCP挂起保活与SQL候选，2026-11-20

main `41f98a638dc4`：[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) Phase 1 已合入：writer/activation释放和ready的durable证明已接线，仍要求无pending wake/Runtime/cleanup义务，不按缓存缺失或SEALED单项判健康。

[#17749](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17749.md) 已合入可选 MCP parking：`HostedMcpSession:suspend/park` 仅保settled/active原owner，重开 acquire→status→revalidate，HTTP5秒ping（-32601可接受），替代落定后退役旧配置。`RuntimeBrokerService:mcpParkable/reclaimParkedMcp` 只在回收job装配时广告，排除external；mount claim防后继被释放。默认mcp-parking.enabled=false、idle30分钟、scan1分钟、batch100（1至1000）；维护busy只加速下一趟，仍核SEALED。worker原16连接quota仅选其他owner闲300秒且无pending的最旧连接。pending配置/操作仍阻挂起，client-files按active判断；park保留存储成员资格，不是跨主机连接恢复。

[#17856](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17856.md) 当前 open diff，不能作为 main 能力承诺：canonical键/窄投影/EXISTS、UNION两臂先有序LIMIT、请求内授权去重与32事务聚合，保原鉴权/预算；automation的is_run_terminal由projection与root锁下结算维护，active计数单SQL、blocking候选keyset。退役直接enqueue/撤queued，补偿按32源id固定轮次且活行也推进。pack新增PUT闭合/active range键，十分钟过期只退役，未知PUT保删除债务；对象IO在短事务外，同长摘要见证闭合后才收对象与精确SQL身份，Session GC等pack债务。不是纯索引改动，也不是实测容量承诺。

当前main V1重数47业务表/reader5（后续含ma_pr_watch_binding）；SQL候选也47表/reader5但列、索引与pack唯一键不同。既有46表日期段是历史；按baseline策略重建开发catalog，不新增升级链，也不据相同reader认定兼容。

本次只核diff、完整文件、源码与测试定义，未运行产品、CI、MySQL、Hosted、OSS、provider、浏览器或性能验收。下方日期段保留历史；重叠状态、表数与路径以本节为准，不移动createdAt归属周。

## 恢复前置与默认 Skills，2026-11-19

main `164bb1eb58bb`：[#17690](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17690.md) 当前 open diff：idle gate/非终态 teardown/冷开、候选租约界自动清理与 durable recovery view；未在 main。 不能作为 main 能力承诺。候选 `hosted-session-suspension.ts` 有独立 gate、10分钟/10% jitter/8冷开/30秒等待/5次 teardown 参数；首次 teardown 后不回滚，按步骤非终态释放、停续租、seal 后才 stopLocal。cap 后清 gate 依赖 Session 租约+默认30秒请求超时+10秒 margin 的假设，真实迟到请求/旧资源义务尚未验证。候选 recovery view 要求 SEALED、released、activation/wake revision 同 journal 且无 durable work，不能只看缓存或 sealed。

[#17703](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17703.md) 已合入：授权发现默认 Skill→原不可变发布→创建 receipt pin；隐藏默认 revision，按已安装配置读目录。 `ManagedSkillCatalogSource` 只在权限/profile/导入 gate 允许时做事务外发现；显式 extensions:[] 跳默认，最多32默认 pin/256目录，编译后512KiB body与联合 UTF-8 预算由同源 entry 校验。`ManagedSkillCatalogService:get` 优先已安装配置、无 revision 才初始 pin；非 invocable/command 不显示，覆盖不全拒绝。V1 ma_extension_package 增 standalone_skill_json/is_catalog_listed，表数46/reader5不变不代表旧 catalog 兼容；自动默认 revision 不进显式 Workspace list。

本次只核 diff、完整文件、源码和测试定义，未运行产品、CI、数据库、Hosted、业务 provider 或浏览器验收。保留后续旧日期段；重叠状态/路径以上述新快照为准，不改变创建周。

## 最终恢复、模型接入与设计边界，2026-11-18

main `b3291cb932b9`：[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 已入 main；Kubernetes/CSI Java 冷归档不接活动 reactor/CI，唯一 V1 仍 46 表/reader 5，不证明旧 catalog 兼容。

[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅 `stack/17247-external-content-base` 功能分支 merged，未在 main，不能作为 main 能力承诺；默认关闭 content-only 受原 actor/writer/config/lineage 约束。

[#17459](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) 已入 main；精确 append records 按 landed/absent/unknown 结算，250ms 重读、30秒预算后额外读，absent 只原字节复投；最终增加 activation 分配 epoch 前先 settle。

[#17466](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17466.md) 已入 main；VolumeUUID 稳定身份与离线 plan/begin/retire/complete；混合 legacy plan/稳定 completion 核同卷锚点并保原稳定字节，拒错卷/替换/活跃 writer。

[#17509](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17509.md) 已合入：结构化 tokenizer 共用 splitter，保 catalog 严格拒绝；非 schema 升级。 `ManagedSchemaDdlParser:splitStatements/parse` 感知引号/注释/括号；不支持语法拒绝，无新迁移。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、Hosted、浏览器、真实 provider 或平台验收。下方日期段保留历史；重叠状态、路径与边界以本节为准，不移动 PR 创建周。

## 归档、外部内容与恢复候选，2026-11-17

main `1e455fd68a26`：[#17415](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17415.md) 去活动 CSI/resident guard、退役入口和专属 schema 字段；共享表与通用 journal/资源校验仍在，唯一 V1 46 表/reader 5，无在线升级链。下方历史 CsiPackRecords/ManagedLegacySessionGuard 等已随冷归档移出活动代码，不能再作为当前 reader/锁入口；不能据归档说明推断普通 OSS pack 也被删除。

[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅功能分支的 content-only 资源闭包按原 writer/config command/pin 授权并核长度/digest，单资源 64 KiB、总计 256 文件/8 MiB。[#17459](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17459.md) 保存精确 append 字节并按 landed/absent/unknown 结算、[#17466](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17466.md) 离线身份重认定仍仅当前 open diff，不能作为 main 能力承诺，也不允许新 key 重放未知副作用或强改存储身份。

本次只核源码、diff、完整文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方日期段保留历史；重叠的状态、路径与配置边界以本节为准，旧周 PR 不按后续合入时间移动。

#17450 的 merge 目标为 `stack/17247-external-content-base`，不是 main；本节有关 content child 的说明仅为功能分支观察，不能作为 main 能力承诺。

## W46 完整周复核，2026-11-16

main `516e963f7a40`：完整周窗口复核后仍为 36 merged / 1 open，唯一 V1 46 表/reader 5。已合入的 [#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md) pack-aware readers 与 [#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md) OSS 读取/独立 bean 开关边界仍适用；静态接线不等于真实 pack-only、正文删除或对象存储并发验收。[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 仍是旧基底 42 表/reader 6 的当前 open diff，不能作为 main 能力承诺，不与主干 OSS pack 混写。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、OSS、浏览器或平台验收；下方带日期内容保留历史，重叠口径以本节为准。

## 锁与收敛边界，2026-11-14

main `7fab512f79d9`：[#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md) 已把 activation lease、CSI admission/retirement、writer/native head 与维护入口接 pack fallback，inline 同样核 SQL 长度/摘要；无对象存储 fail closed。[#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md) 独立 object-storage.enabled 默认 false，但 MaintenanceObjectStores.settingsOss 仍受 publication 开关限制；不把所有 operator 接线概括为统一独立开关，也不承诺关开关后所有旧 locator 可读。基线现为 V1 46 表/reader 5。

[#17069](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17069.md) 普通可见未 pin root 只作一致读；pin/缺失转主键 FOR UPDATE，缺失仍有 gap。collector 直接 current read，保 publication→root→head 及等待期间 lease 可见性。[#17072](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17072.md) 去元数据与重复 root 锁，保启动生成列校验/marker 拒绝；[#17074](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17074.md) SQL rename Session-first、非锁定 replay、receipt 唯一键仲裁。[#17075](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17075.md) 删转发 alias 不改 DDL/catalog；[#17073](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17073.md) 只盘点，head claim mirror 未删除。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/仓外宿主或平台验收。下方日期段保留历史，重叠状态、表数、锁/读取和分发边界以本节为准。

## CSI、pack 与同步标题边界，2026-11-13

main `19c6af15b730`：[#16956](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16956.md)/[#16981](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16981.md) 将 CSI record/candidate/body/command 预算统一为 128/16/256/384 KiB，terminalHistory 检查实际 body 长度；[#16957](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16957.md) 删除闲置 checkpoint snapshot/log reader，未删当前 CSI authority。[#16984](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16984.md) 明确 JournalStoreRows.activationLeaseRow、JdbcCsiActivationAdmission、JdbcCsiExecutionAdmission 仍有直接正文读取，不能只凭 pack 已发布或 72 小时宽限开启 deletion-enabled。

[#16983](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16983.md) 为 ma_journal_pack 加 builder_id；同 builder/十分钟过期才可回收 BUILDING，其他活跃 builder 保唯一键冲突；状态迁移、水位 CAS、最终发布各须恰一行并同事务回滚。[#17047](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17047.md) 当前 open diff 才以 CsiPackRecords 优先 inline、否则 pack，并核 SQL 长度/摘要；main 尚无此 resolver，测试定义不构成 pack-only 资格。

[#17006](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17006.md)/[#17043](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17043.md) 已由 ma_session.title 与 title_revision 在本地 SQL 同步结算，保 actor/receipt 幂等，去除 RENAME delivery；Harness 标题只尽力同步，旧失败键新结算仍通知。[#16953](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) 已删除 InMemory 三 repository，H2 fixture 不替代 MySQL。[#17058](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17058.md) 仅当前 open diff 提议独立 object-storage.enabled 与 OSS 读免重复 probe，不能承诺关闭开关仍可读所有旧 locator。主干唯一 V1 44 表/reader 5，无升级链。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方旧日期内容保留历史；重叠的状态、预算、路径与实现边界以本节为准。

## 主干存储与生命周期边界，2026-11-12

main `3c0140f98c26`：[#16868](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16868.md) 已合入超限资源 allocate/upload/finalize，Controller 保 writer/Workspace 授权，SQL locator/长度/digest 决定原资源身份。TS 外置后只提交 ref；upload/finalize 仍有事务内对象 IO，不能套用 [#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 候选的事务外 IO/UNKNOWN 协议。pack 将连续 journal 逐事务 gzip，先独立提交 BUILDING、再外部 PUT/回读，最后原子提交 watermark/manifest/catalog；PUBLISHED→EVICTED 后仍可按 SQL 摘要解析，禁止把缺失 bytes 当空历史。开关 enabled/packJobEnabled/deletionEnabled 默认 false，16 MiB/4096 笔、72 小时宽限。

[#16840](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16840.md) 移除 publication 双模式/SQL execution_mode，仍用原异步 operation；[#16910](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16910.md) 删除 inventory 后只读原 Session 证据，[#16923](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16923.md)/[#16934](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16934.md) 保 128 KiB 正文与声明 base64 预算；[#16928](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16928.md) 删未调用 catalog/READY helper，不取消现行 Workspace/CSI authority。

[#16936](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16936.md) 无状态 fence 提取已合入；[#16953](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16953.md) InMemory 退役仍当前 open diff，不能作为 main 能力承诺。主干唯一 V1 为 44 表、reader 5，新增 pack 和来源表不形成升级链；[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 仍旧基底 42 表/reader 6，应与当前主干分开比较。

本次只核代码、diff、文件和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台故障验收。下方旧日期内容保留历史；与本节重叠的状态、schema、已删除路径和实现边界以本节为准。

## 私有账本与候选对象正文，2026-11-11

main `74b8cde46612` 唯一 V1 当前为 **42 张业务表、reader 5**。[#16758](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16758.md) 只新增 `ma_side_query`，`SideQueryConversation` 复用 `ma_session_record` 的 CONVERSATION 投影，不另建 conversation 表。`ManagedSideQueryStore` 按 tenant/Session/actor 冻结 prefix revision/sequence/digest、完成边界、模型和私有历史，原 claim 绑定一次无工具生成，单调结果/资源引用不改变主 journal。

[#16759](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16759.md) 已将 23 个 JDBC 实现改名，如 `JdbcManagedSessionStore`；接口/事务 facade、Session-before-Turn、资源/journal/head 原子提交与 reader 围栏保留，旁路新增类仍名 `ManagedSideQueryStore`。`ToolPublicationArtifactReader` 和 `ChildWorktreeOperations` 分清 adapter 与端口。默认 bean/logger 名会变，但不是 DDL/wire 变更。[#16822](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16822.md) 删除闲置 ApiModels 缩参构造器/转发，保 record 字段；仓外 Java 源码兼容不能从 wire 未改推断。

[#16837](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16837.md) 当前 open diff，不能作为 main 能力承诺：以 ImmutableObjectStore SPI/ServiceLoader 外置资源，SQL store_id/locator/digest/operation 仍权威；短事务 allocate、事务外一次 PUT/回读确认，UNKNOWN 沿原 locator 对账。journal manifest/epoch 支持 HOT→EVICTING→COLD 与 HYDRATING→验证 HOT，读/写/恢复须先 pinHot/ensureHot，不把缺失 bytes 当空历史。候选同为 42 表、reader 上限 5→6，修改唯一 V1 而非追加 migration；provider 未配置、新写/GC/归档/驱逐默认关闭。关闭新写也必须保现存对象 provider。

本次静态核对源码和测试定义，未运行数据库、插件、产品或恢复验收；应单独验证 writer/reader 5/6、GC 与读 lease、archive/hydrate 中断和旧 catalog 处理。下方旧日期表数、reader 及已改名路径仅作历史，不据数量相同证明兼容。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md)/[#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) 已将模型/context 和 activity 沿原 journal 原子投影落入 main，reader floor 4/CSI /3；[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 目标改最新 main，Tool v4/floor 5 仍 open。[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 最终已合入 Mem0，合入提交标题虽保留 Holo，实际适配器为 Mem0；显式 memory_store_id、owner_only、原 receipt/unknown 与默认关闭保持，不隐式给 child/automation 继承。主干唯一 V1 当前为 40 表，需重建旧 catalog。[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 自助安装已合入，[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) OAuth 仍 open：其旧基底候选 40 表由旧 38 表加 OAuth 两表组成，不含 main 的 Mem0 两表；数量相同不代表 schema 相同。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 只读资源落地与候选持久状态分层，2026-11-09

main `9da77be628da`：[#16640](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 已合入被动资源/直接 agent-trace，不新增表/reader floor。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 关闭未合入，[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 当前 open diff 才将模型/context v2 原子提交并推进 reader 3，[#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) 依赖其活动 evidence 推进 4，旧 [#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仅功能分支 merged、[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 当前测量方案 floor 5 不变。这些不是 DDL migration。[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 open diff 的个人 Store/owner_only 已用 Mem0；[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 收窄无 OAuth DDL，原两张 OAuth 表和 Session execution actor/config revision 在 [#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 当前 open diff。main 仍唯一 V1/38 业务表，无旧库升级证明。

周更补充：[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 当前 diff 明确 contextWindowSize 为正数或 null，Java/候选 OpenAPI 和共享拒绝 fixture 对齐；原 floor 3、原子投影与 gap 保留，未增加 DDL 或把候选数据当作 main。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## 诊断与个人状态仍为分支候选，2026-11-08

main `a32684604a12`：[#16484](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16484.md) 已合入：原 question Action/资源仍核 revision/call/runtime；可选 provisionerKind 只接受单 question 的 local-process，恢复核原 binding/generation/workspaceGeneration。[#16485](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16485.md) 维持原长度前缀/UTF-8 key，[#16486](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16486.md) 不改严格 JSON。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 当前 open diff 在原 journal 原子提交 context/model stats，基础 usage v2/floor 3；[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 的 activity/floor 4 仅合入其功能分支。[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 当前 open diff 增 tool.measured/floor 5，不能把这些 storage reader 版本当成 main 或 DDL migration。[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 open diff 的个人 Store/entry/owner_only 与 [#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 的 OAuth grant/attempt 都修改候选 V1，main 仍 38 业务表，无旧库升级。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## native 快照与 question 资源闭合，2026-11-07

main `45cde869985a`：[#16410](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16410.md) 普通 native snapshot writer 改 placement=false/publicationGuard=false，原 expected revision/sequence/digest 与读 lease 保留；build 在嵌套读取前不强行首锁 root，CSI pin 仍有 guard。[#16433](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16433.md) 增 question options v4、decision v2、hosted-user-question/1：ManagedActionJournalValidation 核 input/continuation/call/Runtime/资源原身份，ManagedUserQuestions 按原题/选项序 canonicalize，input 总 16 KiB、answers 32 KiB。JournalCommit 将这类可恢复 Action 的 reader floor 提升为 2，业务表仍 38、无新队列/迁移。只复用原 ACTION_RESPONSE/outbox 和 writer/activation/revision，不把答案或 question 标签当成新执行权限。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实模型或平台测试；下方带日期内容保留历史口径。

## 普通发布锁分流，2026-11-06

main `11f6163f0fd7`：[#16327](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16327.md) 的队列首锁 Session、创建首锁所选 Workspace；Resident 可能命中保 tenant guard，迁移以新 autocommit 连接核 committed idle+完整 Session profile。[#16329](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16329.md) 的模型/审批/管理/压缩/取消/Action 准入仍共享当前读。[#16335](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16335.md)/[#16354](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16354.md)/[#16370](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16370.md) 逐步将普通 publication CAS、合格 binding placement、物理 alias/owner 检查行锁移除，分别由 ToolPublicationCapacityStore、ToolPublicationPlacement:lockEntry、JournalFencing:requireSessionStorageOpenForRead 承担。root/head、原资源/receipt/afterCommit、CSI/authority 与 hosted.cleanup 的 placement-before-Session 不取消。普通物理检查只见事务 snapshot，不承诺刷新旧 RR；离线维护先停 writer。tenant bytes/active-captures 是允许短暂并发超量的聚合判断，Session 字节限额仍精确。

本次仅核文档与源码证据，未运行 Java、MySQL、Hosted、SSH/CSI、浏览器、压力或 CI 测试；下方带日期内容为历史快照。

## Session-first 与当前审批行，2026-11-05

main `624d10532ab8` 已合入 [#16223](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16223.md)/[#16225](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16225.md) 的指定 Turn/Session 命令 Session-first；缺失 receipt 普通 probe，唯一 key 冲突再当前读核语义，rename 初次准入仍保 tenant guard。迁移 prepare 锁住源 alias 后另以 autocommit 读 committed idle，不能用旧快照漏掉已受理 Turn。

[#16256](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16256.md)/[#16268](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16268.md) 保资源/journal/head 同事务和 afterCommit，但普通 commit/inline publication 改先锁原 Session，普通 storage alias/owner 用 FOR SHARE（H2 为 FOR UPDATE）。lifecycle authority 与 CSI 不按普通 lane 去锁，authority mirror 当前读持到事务结束。[#16275](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16275.md) 对含 hosted.cleanup 的 commit 在 Session 之前保有界 placement，未确认引用必须当前锁定核原 tenant/Workspace/workspaceGeneration/runtimeGeneration 的 binding，confirmed 只结算原引用。

[#16296](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16296.md) 同事务先插 receipt 唯一仲裁、再 FOR UPDATE 读当前 approval_revision/rules/plan，revision CAS 必须更新一行；失败回滚 receipt/公共事件，旧快照不能冒充当前审批。原写者/actor/状态/权限不放宽；本次未运行 Java、真实 MySQL 或 Hosted 测试。下方为有日期的历史实现快照。

## Store 分片、锁契约与加密配置，2026-11-04

main `da42e5714ad0` 已合入 [#16090](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16090.md)：ManagedSessionStore 仍是原 repository/事务 facade，八个 Journal 包内 final 普通对象分别持 row/fence/history/lifecycle/resource read/write/writer/commit 逻辑；生命周期依赖成对启用，CSI 只认同 DataSource 原 JDBC binding。资源、journal 与 head 仍同事务，原 replay/afterCommit 通知及 owner/native 准入、读 lease、完成重验保留，不把外部 I/O 包成长事务。[#16142](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16142.md) 再删内部默认重载，facade 显式传原 authority=null 等默认，不放宽 writer 权限。

已合入 [#16139](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16139.md) 在原 CSI check 后，仅本 DataSource 实际非 autocommit 事务连接复用已锁 root/head；standalone/别库事务不据全局事务状态省锁，heartbeat/replay/owner read 边界保留，SQL/事务轨迹仅证明所选场景。[#16143](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16143.md) 已改唯一 V1/38 表的自增 id、is_ 列和无 FK，原业务键保 UNIQUE；校验自增/signedness/索引前缀/无 FK，DDL 前要求 global/session 严格 SQL 模式，不提供旧库升级或混 writer 兼容。

[#16153](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16153.md) 在 ma_session 保存模型摘要/keyId/密文，同创建事务提交，子身份重新加密；journal/managed-definition 只保存摘要，不保存明文 key。model-config:query 需当前 tenant/Workspace/writer token+generation 和普通或原 lifecycle 授权，核摘要后 no-store 返回；坏记录/缺密钥拒绝，不回退宿主同名配置。allowlist、Session Store、SecretProtector 与能力门禁保留；CSI inventory 同步新列但私有模型活动仍受限制。本次未执行源码、数据库或 CSI 验收，下方为历史快照。

## 已关闭历史方案与主干消息投影，2026-11-02

main `dd020ddfcc25` 已合入 [#15870](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15870.md)，删除公共 ma_snapshot/SNAPSHOT owner，默认消息查询/导出转 live keyset；NATIVE_SNAPSHOT、canonical journal/checkpoint、工具捕获/制品和读 lease 仍保留。floor 由投影 coverage 支撑且保活跃 Turn，自动推进仍 opt-in，不物理删原事件。当前唯一 V1/38 业务表，开发 catalog 重建而非 V2 升级。

[#15696](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15696.md) 已关闭未合入，关闭前 head `194469a54723`：旧目录方案保留公共 snapshot/worktree 基础和两张查询表，共 41 表，不是当前 main 直接加两表。以下仅为历史设计：固定原 scope/committed sequence/digest，HTTP 另固定 revision、文件固定 generation；历史点查和迭代异步，默认事件页 100/上限 256，最近事件至多 1,024 项/8 MiB，历史 cache 至多 2,048 项/4 MiB。关闭不证明完整常驻目标已落地。

文件派生查询从本次完整验证的 canonical prefix 重建，64 KiB trie 与目录摘要/源 locator 保留旧 key/版本。完整覆盖与原事务核验才允许 absence，派生缺损可串行重建，canonical 损坏显式阻塞；未知 append 不变成未执行。HTTP、本地 snapshot+tail、activation/inbox v2 snapshot 使用流式 scanner/编码；scratch、写放大、冷扫描延迟和活跃上下文不固定。来源候选/正文限捕获 head，READ_COMMITTED 并发提交不混入原水位，冷读只用有效 read grant，不先续普通 writer。

该候选冻结 recent/all certified branch point：UUID 映射、原 record WeakMap/resolver，ACP 只缓冲一条有 checkpoint 的 assistant record，在最后非空可见 chunk 标边界；外部 parent 结束回溯、实际循环拒绝。launcher/scale fork 的 1 MiB 临时 direct-buffer 缓存参数只限单个缓存对象，外部文件 H2 JVM 需同参数，不是 RSS 上界或持久化变化。

已合入 [#15813](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15813.md) 只更新协商 HTTP 原 activation lease 两列及 head expiry，journal bytes/revision/sequence/digest 不变；未知同序号结算，无能力沿事件式路径。[#15839](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15839.md) 保留原 token/固定 throughRevision 的有界 recent/command lookup，不获取 writer；其公共签名快照页已经被 #15870 替代。这些局部能力不等于 #15696 完整常驻方案。本次未运行源码、规模、数据库或恢复资格；下方旧快照布局仅 native 部分仍适用，公共快照描述以本节为准。

## 当前快照布局，2026-10-27

main `ca9d5f7ffab9` 的 [#15566](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15566.md) 终态索引仅派生自原 activation/inbox journal，不靠索引重建不存在的执行事实。[#15569](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15569.md)/[#15599](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15599.md) 外置 native qwen-managed-native-session-snapshot/1、committed-prefix-v1 固定原 revision/sequence/digest/checkpoint 与资源 census；每页/单批至多 16 MiB，最多 100 页一批，原 writer/head 和 NATIVE_SNAPSHOT pins 贯穿发布/读取。HTTP 恢复验证 prefix+tail，不使用公共消息 snapshot 代替 native replay。

[#15626](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15626.md) 的 qwen-managed-local-journal-snapshot/1 是另一套本地物理布局，只在 certified sealed resume 完整准入后一次转换；new/static read/未提交尾部不触发，已有 base 不重复轮换。先持久原 bytes 页/manifest/资源闭包，再以 lock schema3/format2 围栏替换为必要 owner 前缀、minimumReader=managed-session/2 header 和紧邻 base。逻辑 UUID、sequence、commit digest 不变；读取将逻辑 prefix+物理 tail 交原 scanner，冻结 maxBytes 与 committed/uncommitted offsets 仍按物理位置换算。

资源只按 schema 声明的 ref 边遍历，opaque input/工具参数/replyContext 不猜引用；页、manifest 和 tail 依赖均核同 scope/bytes/摘要，title/source 用原 anchors 加已提交 tail。no-follow 读同一 generation，追加不等于允许前缀改写；不确定 rename 后保留 fence，旧 writer 不可接管。下方 2026-09 的格式/能力状态是历史设计，不是当前落地清单。本次未执行源码或真实文件系统门禁；完整 prefix 镜像不证明常数内存、历史删除、资源 GC 或跨主机恢复。

> **v1.10 Workspace 接线：** [v1.10 契约收敛](managed-agent-contract-closure.md)第 4 节冻结 `managed-context/1` 外层 `ContextBinding`，映射 ActivationGrant、InvocationBinding、config_install、两端安装回执及 journal/checkpoint/RestoreBundle。复用既有 `config.bound/domain.committed`，不修改严格 Tool v2 内层或增加另一份配置权威；未协商或 revision/digest/generation 不匹配时不开 gate。

> **普通工具接线（2026-09-20，HTML v1.7）：** 普通工具首版的 Bundle、工作区当前文件、稳定 ownerSessionId 的历史备份及 qwen 资源仓库分别按[存储与回收接线](managed-agent-ordinary-tools-integration.md#6-workspace-持久性与空闲环境回收)保存；计算环境回收不删除它们，history 元数据存在不等于备份 bytes 已可恢复。

> **HTML 对齐（2026-09-20）：** JSONL、SessionWriterLease、ChatRecord 和本地 lock schema 继续作为 qwen 侧执行权威/兼容存储的专项设计。Java 分配的 RFC UUID `sessionId` 同时标识公共 Session、qwen Session Authority、JSONL 与 Broker scope，不保存第二套 Harness Session ID；Java 仍保存公共投影、SessionBackendBinding、RuntimeBinding 和 Execution Ledger，G 才外置权威事件/checkpoint。两份投影不能相互覆盖原始执行事实。以[HTML 双链路基准](managed-agent-dual-path-architecture.html)与[Markdown 方案](managed-agent-java-hosted-runtime.md)为准。

> **Java 公开事件实现补充（2026-09-20）：** Java 侧的 MySQL 接受事务、Harness 有界批处理、提交后 SSE、短期 SQL 日志、MQ 分发、Item/Snapshot 物化和保留策略见[存储与事件设计](managed-agent-storage-event-architecture.md)。当前源码只完成 P0/P1 切片，仍按每个公开事件一条 SQL 记录兼容；这不改变下文 qwen 私有 JSONL/Session Authority 的权威地位，也不表示阶段 G 已完成。

> **首版运行范围（2026-09-19）：** 正式 Transcript/checkpoint、资源及 Broker Ledger 使用明确持久保存位置；首版单实例/原 owner，Pod 替换或原卷不可用准确阻塞，不创建空 Session 替代。独立公共 Item/eventSequence 归 D；见[部署与存储矩阵](managed-agent-first-runtime.md#5-session-归属存储与事件)。

更新日期：2026-09-20；历史源码基线 `a836081466`，本次修订基于方案 `2ec07afb72` 并对照 Managed 分支快照 `756087dbcd`。本文是全量目标的规范性设计，补齐[私有协议](managed-agent-control-protocol.md)原有的格式和限额冻结项。§1 的三个 subtype 与 header 字段、§2 的共用字段规则、§3 的封闭 kind、§5 的记录与事务限额，以及 §3.1 中除 v1.7 新增 `monitor_run` 外的 32 个 domain，已作为 `packages/core/src/managed-runtime/managed-session-records.ts` 落地；`monitor_run` 属于 H0 待实现 validator。§2.1 的本地资源仓库、RestoreBundle、§4 的事务提交和坏尾截断 lease 能力已经进入源码并有定向单测。仍未实现或验收：lock schema 3 的认证换锁、资源回收/孤儿/pin 闭包、扩展运行时适配器与完整投影，以及普通 factory 的默认接线。现有公开签名仍按[268 项兼容映射](managed-agent-session-method-map.md)保留。

## 0. HTML 的权威记录与公共投影

| 记录 | 第一阶段归属 | 后续演进 |
| --- | --- | --- |
| Session engine / 后端绑定 | qwen 固定执行 owner，Java 保存 SessionBackendBinding 路由 | 始终不能因重连或失败重选引擎 |
| 正式 Transcript / checkpoint / 执行恢复依据 | qwen Session Authority，复用本地 writer 与兼容约束 | G 外置到共享存储；明确唯一写入 authority 和 activation fencing |
| Agent/Session/Turn/Item/Artifact 公共 ID 与读模型 | Java 产品控制面；Session UUID 同值传给 qwen Authority/JSONL/Broker | D 建立稳定公共 API 和事件投影，不产生第二份权威模型历史或第二套 Harness Session ID |
| RuntimeBinding / ToolExecution | Java 内嵌 Broker 的 Repository / Ledger | Java 重启按原 executionCallId 查询，不换 Runtime 重放 |
| 物理工具回执 / 文件产物 | 原 Tool Runtime 与持久 Artifact 存储 | 未决调用或唯一副本未转存前不释放 |

首版复用现有产品 SSE 与 qwen 正式历史；D 开放的独立公共流才使用 eventSequence / Last-Event-ID。daemon eventEpoch、私有 sequence、JSONL 记录 UUID 和旧实验 cursor 各有命名空间，投影显式转换；这里的记录/游标身份不改变统一的 Session UUID。HTML 没有冻结 `chat_session` 等 Java 表结构；此前表映射保存在[历史产品方案](managed-agent-java-hosted-runtime-history.md)，不能替代目标权威边界。

下面的 JSONL/ChatRecord/lock schema 为局部存储及兼容的详细方案，其具体实现/测试状态沿原日期记录。不能因本文定义了 durable checkpoint，就宣称 G 的共享存储和跨实例恢复已验收。

## 1. 唯一载体与版本决策

普通 Managed 继续使用所属 workspace/runtimeBaseDir 下以统一 `sessionId` 定位的原 Session JSONL 路径，不新建一份竞争历史。增加三种 ChatRecord system subtype：`managed_session_header_v1`、`managed_session_event_v1`、`managed_session_commit_v1`。`uuid/parentUuid/sessionId/timestamp` 保留原字段，其中记录 `uuid` 与 Session UUID 是不同层级；event 内的领域内容是唯一事实，普通 user/assistant/tool/Goal/artifact 内容由 reader 投影产生，不再同时追加等价旧记录。legacy 和实验日志保持原格式。

header 记录 `formatVersion=1, minimumReader=managed-session/1, sessionKey, engine=managed, definitionRef, rootSnapshotRef, createdBy, baseTranscriptProof?`。历史导入保留已封存的旧记录前缀，header 引用其长度、hash 和活动尾；新事件从 sequence=1 起，所有新读者同时重建前缀与已提交增量。创建空会话只提交 header，不触发 prompt 或工具。

兼容保护不依赖旧 reader 理解新 subtype。Managed authority 的物理 writer 使用新增 lock schema 3，active/封存状态都保持该 schema；Managed 关闭保留经过核验的 sealed 3 锁，只有支持它的 authority 可以认证接管，不能按旧 release 删除为无锁。当前 schema 1/2 reader 对未知 schema 报 malformed 并拒绝，作为基线旧二进制的防写屏障。旧二进制的纯展示可能忽略新 subtype，须明确“不支持此版本”，不能把它的部分视图作为完整恢复依据。

schema 3 的取得必须保持旧 writer 也认识的排他屏障，不能先调用普通 `release()` 留出无锁窗口。现有 `readOwnedLock` 同时钉住 inode 与锁文件原始字节，因此不能改写锁后继续使用旧 lease；原 `sealForHandoff` / `takeOverSealed` 的认证交接使用 `<lockPath>.claim` 和精确文件替换，旧 acquire 在安装锁前后都会检查该 claim。schema 3 升级扩展这条交接路径，创建新 lease，不改变旧 lease 的自持检查。

容器升级顺序固定为：无活动执行且旧 writer 已排空、封存 → authority 取得同一 `.claim` → 核验旧 sealed 锁与 transcript 前缀，持久化原 operationId 的 plan/proof 和 schema-3 candidate → 在 claim 内按原身份保护替换主锁并同步文件/目录 → 以新 schema-3 lease 提交 header 与迁移完成事务 → 确认主锁及日志持久后按精确 owner 释放 claim。plan 保存原锁/前缀 proof、目标 owner/schema/candidate 摘要与阶段，只有校验依据，没有排他能力；排他来自 claim 与 schema-3 主锁。旧二进制在 claim 取得前可能赢得竞争，此时升级不得改写文件，返回冲突并重新排空核验。claim 存在期间旧 writer 拒绝取得锁；claim 撤除后 schema-3 主锁继续防写。

每个同步/替换窗口的崩溃都保留原 plan、claim、candidate 和已核验副本。新 authority 只有核验原 owner 已退出及全部身份/proof 后，才能认证接管 claim 并续做；不得先删 claim 再重试。schema 3 尚未发布时可在同一屏障内核验并恢复原封存锁；schema 3 已发布或新格式已有写入时，只沿新格式完成或保持 blocked，不降回 schema 2。无法证明阶段或 owner 时保留屏障；不以 lease 超时、空 PID 查询或前缀 hash 代替接管证明。该升级只处理既有 Managed 的记录容器，不原地转换 legacy engine。

迁移完成使用已注册 history_maintenance 的 `operation=format_upgrade, phase=committed`，保存原/新格式和完整源前缀 proof；其受控 recordRef 可作为 §2.2 的 restoreProofRef。早于 header 的 plan 只是该操作的交接材料，不是第二份会话日志，也不能单独当作已提交恢复起点。

锁 schema 3 增加 `formatVersion`，封存分型另有 `lastCommitSequence, committedPrefixHash`；原 owner、进程开始身份与 sealed transcript proof 保留。active 锁不逐次重写这些提交摘要，日志 commit marker 才是当前位置；封存先 flush 日志、核验完整前缀，再原子替换并同步锁及父目录。崩溃在二者之间由新 authority 认证原 active owner 和日志，不把陈旧锁摘要当最新提交。未知版本不能回收为 stale。更老、绕过 writer 协议的程序不在兼容保证内。格式转换生成独立新 Session 的方案见[工具与历史](managed-agent-tools-history.md)，不原地切换 executionEngine。

保留 sealed schema-3 锁会直接影响既有维护编排：归档、取消归档、删除、重命名和 fork 走的是同一把锁文件的 maintenance-lease 分支，对未知 schema 判 malformed 后整个操作失败。因此这些路径必须先认识 schema 3（能读取封存分型、核验 `lastCommitSequence/committedPrefixHash`、并在完成后写回同 schema），才允许启用 Managed 写能力；否则该 Session 的维护操作明确拒绝并说明原因。不允许用“按旧 release 删锁变无锁”绕过，那会同时丢掉封存证明和防写屏障。维护操作对 Managed 会话的准入还须遵守 §3 的 lifecycle 矩阵：活动会话先关闭，未知物理 owner 时不推进到 closed/deleted。

## 2. 字段与编码规则

以下为所有新 validator 共用的规则；不改变旧 DTO 的宽松展示读取。

| 类型                        | 规范                                                                                                                                                                                                                                                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| StableId                    | 非空 UTF-8 字符串，最多 512 字节，拒绝 NUL/控制字符；tenant/workspace/session 另取既有解析器和此上限的交集，不能借新协议扩大旧 ID                                                                                                                                                                                                          |
| Sequence / revision / epoch | 非负 safe integer；正式事件从 1 起；加一溢出前停止准入，不回绕。expectedSequence 可为 0                                                                                                                                                                                                                                                    |
| Digest                      | lowercase SHA-256 hex，64 字符；业务 JSON 复用现有 managed canonical JSON 排序/编码，资源用实际 bytes；新 validator 另拒绝非有限数字、原始 JSON 重复键、循环和 prototype 特殊键，不声称旧解析器已有全部检查                                                                                                                                |
| Time / deadline             | UTC Unix 毫秒 safe integer；期限只约束相应操作，不推断物理工作已结束；恢复不延长原 deadline                                                                                                                                                                                                                                                |
| SessionKey                  | tenantId/workspaceId/sessionId 全部必需；路由从可信连接解析，payload 只做一致性校验                                                                                                                                                                                                                                                        |
| CommandMeta                 | v=1、operation、commandId、SessionKey；写命令有 contentDigest；执行命令带 expectedSequence，actor 分为 Harness activation fence、原 Runtime receipt binding、OperationGrant 三种明确资格，用户提交/取消不伪造 Harness fence                                                                                                                |
| DurableRef                  | resourceId/kind/schemaVersion/byteLength/digest；所有权和访问方式由 authority registry 解析，不接受绝对路径或模型提供的 URL；落盘位置、枚举与回收规则见 §2.1                                                                                                                                                                               |
| Event                       | v=1、sequence/eventId、SessionKey、kind、occurredAt；Harness 推进记录必需 ActivationSubject/scopeId/activationId/epoch；turn subject 保留 turnId，hook_operation subject 保留 operationId/occurrenceId；原回执引用原 InvocationBinding；模型外领域维护使用 OperationGrant 审计绑定，不虚构活 activation，payload 按 kind 的封闭 union 校验 |
| Transaction                 | transactionId、commandId/operation/contentDigest、first/lastSequence、eventCount、eventsDigest、previousCommitDigest；commit marker 自含上述摘要与 actor 的非敏感审计来源                                                                                                                                                                  |
| RestoreBundle               | formatVersion、SessionKey、engine、throughSequence、baseProjectionRef、checkpointRef、restoreBasis、restoreProofRef、tailPage、pendingCommandsRef、config/definition refs、recoveryStatus；checkpoint/null 的合法组合见 §2.2                                                                                                               |

订阅 cursor 编码为 `session-events/1` 加 Session 身份、sequence 和 projection revision；由服务端校验，不跨 Session 复用。原 Bridge eventEpoch、整数 eventId、transcript UUID 仍由传输适配映射。所有 optional 字段在类型表中明确允许缺省；其他未知字段拒绝。新命令包含媒体/大历史时引用完整资源，不把模型 `Content` 转纯文本。

### 2.1 资源仓库的落盘、枚举与回收

`DurableRef` 的 wire 字段不变。所属 workspace 的可信 registry 为 resourceId 做唯一预留，并绑定为 `session_owned {sessionKey}` 或 `workspace_owned {workspaceKey}`，保存生产者、持有引用和访问策略；该归属由服务端建立，调用方不能通过 payload 自报 owner。Session authority 只管理自身引用，通过受权的 workspace registry 解析共享配置和 pinned 内容。无 Session 的配置/内容操作使用真实 WorkspaceKey，不创建假 Session。

| 事项       | v1 规则                                                                                                                                                                                                                                                      |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 根目录     | `session_owned` 在原 workspace/runtimeBaseDir 下的 `resources/<sessionId>/`；`workspace_owned` 在同一受控根的 `workspace-resources/`，由 workspace 控制 owner 持有，允许在 Session 创建前存在。不使用系统临时目录；workspace 资源不随某个 Session 移动或删除 |
| 命名       | `resourceId` 是服务端生成的不透明 StableId，路径为 `<root>/<kind>/<resourceId>`；不接受调用方给定路径片段，不用内容 digest 命名（避免跨 Session 去重把生命周期耦合起来）                                                                                     |
| 枚举权威   | Session 已提交事件/保留 checkpoint 的引用闭包，以及 workspace 已安装配置、显式用户 pin 和跨 Session 持有项共同决定可达性；各 owner 保存自己的事实，不复制 Session 历史。目录扫描只发现候选孤儿，不能据缺少 Session 引用推断 workspace 资源可删               |
| 回收       | 实际资源 owner 仅在零保留引用、零在途读取、无未结算 invocation/outbox/恢复依赖时执行；Session 删除只注销自己的持有项。workspace owner 在取得各来源持久释放证明后才能扣除引用，不以 Session 文件缺失或断连视为释放；Harness、Runtime、客户端不能直接删        |
| 已发布孤儿 | 资源发布成功而所属 owner 的引用事务未提交时，带发布 owner 与 commandId。Session owner 核验无 marker，workspace owner 核验无其控制提交；还须原生产者已退出、无任何合法持有/未决引用，才可回收。不设 TTL，不由旁路进程清理                                     |
| 归档与移动 | Session 私有目录与 transcript 使用同一维护 plan，逐文件原子操作与可恢复阶段保护；不声称跨文件瞬时原子。部分完成保留必要原副本及可读映射，核验全部闭包后才发布完成；workspace 资源保留独立位置，完整导出包按授权收齐实际 bytes                                |
| 删除       | 先到 `deleting`、封准入并排空工作，持久记录注销本 Session 引用和 tombstone/清理计划，再清理可回收的私有资源并提交 `deleted`。显式 pin、workspace 已安装配置和其他 Session 引用继续保留；unknown 保持 `deleting` 和恢复材料                                   |
| 读取       | 按可信 SessionKey 或 WorkspaceKey 解析 resourceId 的真实 owner，核验访问用途、持有项及 digest/byteLength。Session 私有 ref 不可直接跨 Session 使用；workspace ref 仅在所属控制授权或目标 Session 已取得授权持有项时可读；同 workspace 或知道 ID 不构成授权   |

Runtime 侧的临时输出目录不是资源仓库。需要跨 Harness 恢复的物理结果必须先转存进上述仓库并核验可读，authority 才 ACK 回执；否则该回执按未持久处理，见[私有协议](managed-agent-control-protocol.md)的回执保留规则。

跨 owner 引用使用原 operationId 的持有登记与幂等接收：先由资源 owner 持久保留，再由目标 Session 提交 receipt/ref，最后确认接收；不承诺跨文件原子。ACK 丢失先查原提交，不能提前回收。fork/copy 对 Session 私有内容建立目标独立副本，对 workspace 内容建立目标独立授权持有项；源删除不损坏目标。pin 先在 workspace owner 下持久化不可变副本和用户保留项，Session 仅保存其 receipt；unpin 释放用户保留项，仍有其他引用时不得删 bytes。具体操作与配额见[工具与历史](managed-agent-tools-history.md)§5。

### 2.2 恢复基础与空检查点

`restoreBasis` 是 `checkpoint | initial | history_rewind | history_copy | format_upgrade` 的封闭集合，由 authority 根据当前活动历史与已提交维护证明选择，Harness 不得自选降级路径。

| restoreBasis                                   | 必需组合与准入                                                                                                                                                                                                                                                            |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| checkpoint                                     | checkpointRef 非空，restoreProofRef=null；校验九组状态、覆盖范围、版本与资源，并对账之后事件和原调用。已引用的 checkpoint 缺失/损坏或不匹配时 blocked，不能改为 null                                                                                                      |
| initial                                        | checkpointRef=null、restoreProofRef=null；header/create 与原输入/队列事实完整，尚无模型 attempt、工具意图或其他执行 continuation。允许新建空会话及首轮执行前冷恢复，不把运行过的会话当空会话                                                                              |
| history_rewind / history_copy / format_upgrade | checkpointRef=null、restoreProofRef 非空，引用该已提交操作的完整 proof；baseProjectionRef 指向所选目标的已验证历史/恢复基础。要求模型/工具关系、配置、预算、父链、资源及消费位置可重建，目标不含待续执行；copy 包括 fork/convert/import。缺项或未决副作用不允许使用本分支 |

后三类有合法兼容 checkpoint 时优先走 checkpoint 分支；null 不是读取失败的默认值。合法无 checkpoint 的恢复只初始化一个已证明的执行起点，不重演工具；下一有效 activation 的 Harness 先从该基础建立并提交新的 before_model checkpoint，才允许模型请求或新工具派发。维护 OperationGrant 只能提交维护 proof，不能制造 checkpoint；初始 create/read 不启动 Harness。模型 continuation 中的审批/工具等待仍须相应 checkpoint 和原回执；模型外的非工具 action 直接从 Session 事实恢复展示与决定，不为等待确认要求 Harness 或检查点。

## 3. 事件 union 与生产消费链

“合法生产者”指**发起命令的 actor**，不是执行写入的人。所有事件一律由 Session authority 在单 writer 队列内校验并追加；actor 只能请求，无法自行落盘，也不能替另一类 actor 记事实。三类 actor 与其可发起的 kind 固定如下，其余组合在副作用前拒绝：

- **当前 activation 的 Harness**（持 activation fence）：`model.attempt`、`message.committed`（用户输入形态由下表的输入投影适配产生）、`tool.intent`、`context.compacted`、`checkpoint.committed`，以及 `action.changed` 的 tool_call requested 分支。它经 `appendExecution`/`commitCheckpoint` 发起；authority 校验 fence 与 expectedSequence 后提交。
- **coordinator**（持 activation 管理资格）：`activation.changed`。它经 `claimActivation`/`completeActivationInstall`/`renewActivation`/`releaseActivation` 发起，epoch 与 phase 由 authority 判定并写入；coordinator 不能自己造 epoch，也不能代 Harness 提交 checkpoint 或终态。
- **可信入口与领域适配**：`input.accepted`（普通入口/内部触发；同事务的 `wake.requested` 由 authority 内部生成，入口只能请求唤醒，不能自行写该事实）、`cancel.requested`（用户或生命周期 owner）、`action.changed` 的非工具 requested 分支（按下文来源矩阵经 requestAction）及最终决定（原仲裁入口）、`tool.receipt`（原 Runtime 回执入口或注册领域/编排适配）、`config.bound`/`lifecycle.changed`（配置与维护 owner，持 OperationGrant）、`domain.committed`（注册领域适配）、`turn.settled`（authority 核验 Harness 提交的终态或恢复结算）。

其中 `tool.receipt` 的工作区物理分支只能经 `acceptRuntimeReceipt` 进入，不能由 Harness 的 `appendExecution` 顺带提交——Harness 不是物理结果的可信来源。

| kind / payload 必需字段                                                                                                           | 合法生产者                             | 主要消费者与原子要求                                                                                                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| input.accepted：inputId/turnId/source/contentRef/deadline/admissionRef                                                            | 普通入口或可信内部适配                 | 队列、Harness、UI；与 wake.requested 同事务；UI 以同 inputId 合并受理与模型消费                                                                                                                                                                    |
| activation.changed：activationId/epoch/workerId/subject/phase/leaseDurationMs/expiresAt/installRef/boundaryRef                    | coordinator                            | 调度、Runtime gate、恢复；phase=installing/active/released/revoked：installing/active 必需 leaseDurationMs/expiresAt/installRef，前者 boundaryRef=null；released/revoked 必需 boundaryRef，expiresAt 为关闭时值，不准新执行                        |
| model.attempt：attemptId/routeRef/inputCheckpointRef/state/usageRef                                                               | 当前 Harness                           | 上下文与用量；state=started/output_committed/abandoned；started 的 usageRef=null，其余无 provider 用量也明确 null；正式输出与调用 ID 映射一起提交                                                                                                  |
| message.committed：messageId/role/contentRef/modelAttemptId?/parentMessageId                                                      | 当前 Harness或输入投影适配             | 原 user/assistant/tool 内容与 stopReason；保留完整内容 union 和工具批次 ordinal                                                                                                                                                                    |
| tool.intent：executionCallId/batchId/ordinal/toolDefinitionRef/argsRef/outcomeSource                                              | 当前 Harness                           | 权限和派发；生成无 provider callId 的稳定映射必须先提交，不能等 execute 后补                                                                                                                                                                       |
| action.changed：requestId/kind/source/inputRevision/optionsRef/state/decisionRef                                                  | 按来源矩阵请求；原仲裁作最终决定       | 问答/权限及非工具确认；source=tool_call/automation_run/team_plan/user_operation；state=requested/decided/cancelled/expired。decided 的 decisionRef 必须非空，其余为 null；取消/过期只由原生命周期 owner/受控期限处理提交，不把中间投票记成最终批准 |
| tool.receipt：executionCallId/ToolOutcomeRef/resultRef/resources/historyRevision                                                  | 原 Runtime 结算入口或注册领域/编排适配 | 模型和恢复；来源匹配工具定义，不能用 orchestration 冒充工作区物理成功                                                                                                                                                                              |
| checkpoint.committed：checkpointId/coveredSequence/previousCheckpointId/stateRef/boundary                                         | 当前 Harness                           | 恢复；九组字段见 Harness；引用闭包及覆盖前提核验后才 ACK。合法初始化的 before_model checkpoint 使用 boundary=null，不产生 HarnessBoundary 或终态                                                                                                   |
| context.compacted：compactionId/fromSequence/toSequence/summaryRef/replacedMessageIds/tokenCountsRef                              | 当前 Harness                           | 模型上下文重建与展示；原事件保留不删，压缩只追加覆盖范围；恢复按最新 compaction 组装上下文，展示仍可回放原始区段                                                                                                                                   |
| cancel.requested：requestId/target/reason/requestedBy                                                                             | 用户或原生命周期 owner                 | coordinator；原 invocation 取消与最终成功回执仍可分别记录                                                                                                                                                                                          |
| turn.settled：turnId/outcome/stopReason/resultRef/usageRef/pendingOwnersRef                                                       | authority 核验 Harness 或恢复结算      | 普通 turn_complete/turn_error、父任务和通知；同 turn 仅一个正式终态；工作完成与取消请求不混同                                                                                                                                                      |
| config.bound：revision/previousRevision/bundleRef/rootSnapshotRef；lifecycle.changed：operationId/from/to/reason/pendingOwnersRef | 配置/维护 owner                        | 配置单调 revision；lifecycle to=idle/active/closing/closed/archived/deleting/deleted/recovery_blocked，原状态按操作矩阵验证；未决 binding 保留受限结算，封闭后不能接新输入                                                                         |
| wake.requested：wakeId/reason/subject/sourceEventId/requiredSequence                                                              | authority 事务内部                     | 可重建调度索引；重复投递不重复创建领域输入                                                                                                                                                                                                         |
| domain.committed：domain/version/operationId/recordRef                                                                            | 注册领域适配                           | domain 的封闭集合以 §3.1 为唯一索引，使用各专项原名称和 schema，不另设 goal/todo/child_task/history_operation/memory 别名；未协商或未实现的 domain 拒绝，不能因列入目标表就启用。扩展遵循下文规则，禁止任意 append                                 |

追加、create、配置、维护、审批、activation 与领域命令全经过相同单 writer 条件提交。注册领域调用没有独立的第二个 Session 写入口。跨 Session 的父子事务使用持久 outbox 和接收去重，不能声称跨文件原子提交。

Action 请求的来源与资格固定如下。`requestAction` 只允许注册领域适配器为原已受理操作创建确认，不授予模型推进权，也不能调用该方法制造 tool_call；同 Session 的操作意图和 action 可同事务受理。跨 Session 先按原 outbox 接收固定身份，再创建 action，不借共享 workspace 越权。

| source         | 请求 actor 与核验依据                                                                                                                                              |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| tool_call      | 当前 Harness 通过 appendExecution，校验 activation fence、已提交 tool.intent/inputRevision；Runtime 权限另核验原 prepare/ref                                       |
| automation_run | 可信调度/手动运行适配器通过 requestAction，校验原 runId/occurrenceId、冻结 target 与该控制 Session 的授权；missed one-shot 确认不启动模型                          |
| team_plan      | 可信团队计划适配器通过 requestAction，校验原 team_plan 记录、childRunId/planRevision 及 leader 路由；模型产生的计划仍须原 activation 提交，不允许 adapter 伪造计划 |
| user_operation | 原已认证操作适配器通过 requestAction，核验原 operationId、实际 Session owner、originClientRef 和策略；模型不能自报为用户操作                                       |

最终决定统一经 resolveAction 进入原仲裁。请求创建者不因此获得批准权；版本变化、迟到、重复与过期按同一 requestId 的条件提交处理。action 的创建只发布等待投影，合法最终决定与必要后续输入/wake 或 outbox 才能推动原操作。没有 Session 的 workspace 维护继续原工作区交互，不为适配本表捏造 Session。

生命周期合法转换：create→idle；已受理输入使 idle→active；所有 turn 已终态且无运行队列使 active→idle；idle/active/recovery_blocked→closing，实际自有工作排空后 closing→closed；closed↔archived（unarchive 回 closed，不自动跑模型）；closed/archived→deleting→deleted。故障可使非 deleted 状态进入 recovery_blocked 并保存 intendedState，核验后恢复该合法阶段；有未知物理 owner 时不能 closing→closed 或 deleting→deleted。模型等待由 turn/checkpoint 表达，不改 lifecycle 为 closed。

**扩展规则。** 上表是封闭 union，reader 遇到未知的已提交 kind 一律判执行恢复失败（§4 规则 6），不跳过继续。因此新增 kind 或新增 `domain.committed` 的 domain 必须同时：提高 header 的 `minimumReader`（新读者要求）或在 `formatVersion` 内声明为“旧读者可安全忽略的附加事实”，二者取其一并写在本表；给出生产者、消费者和原子要求；更新 validator 与 §7 验收。不允许先加字段再补规范，也不允许用 `domain.committed` 当作绕过本规则的任意扩展口——它的 domain 集合同样封闭。选择“旧读者可忽略”这一档时，该 kind 不得承载恢复必需事实，否则旧读者会以不完整状态继续执行。

**旧 subtype 的归位。** 现有 transcript 还有若干不属于执行事实的 ChatRecord subtype，它们不新增顶层 kind，按下列方式落位，避免“既不在 union 里、又不许双写”的空档：会话标题与重命名归 `domain.committed` 的 `session_metadata`；`slash_command`、`at_command` 等用户输入形态与 UI 遥测、attribution 快照保留在 `message.committed` 的 `contentRef` 内容 union 中，reader 投影时还原原 subtype，不作为恢复必需事实；模型来源与父子记账已由 header、`config.bound`、`message.committed.parentMessageId` 和 checkpoint 覆盖，不另开记录。实时语音消息在 v1 没有对应归位，因此启用实时会话的入口继续固定 legacy，等[普通客户端专项](managed-agent-full-design.md)完成该切片后再纳入本表；在此之前不允许把它塞进 `message.committed` 充数。

### 3.1 domain 注册索引

下列 33 个名称构成全量目标的 v1 集合，event version=1、recordRef.kind=`managed-<domain>`、schemaVersion=1。正文 schema、生产者和消费/原子要求归对应专项；实现须从此索引检查完整集合，不得重新发明同义名。阶段、用途与 capability 决定当前可用子集：解析器认识一个名称不表示该功能已实现或获准执行。延期能力继续原准入规则，不提前扩大默认范围。新 domain 或正文的不兼容改动必须遵守上面的 reader/version 扩展规则。

| 专项/正文来源                                      | domain                                                                                                                                        |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| [配置与扩展](managed-agent-config-extensions.md)§7 | `config_install`、`workspace_initialization`、`skill_activation`、`mcp_configuration`、`mcp_operation`、`hook_registration`、`hook_execution` |
| [工具与历史](managed-agent-tools-history.md)§1.1   | `tool_stage`、`resource`、`publication`、`workspace_operation`、`history_rewind`、`history_copy`、`history_maintenance`                       |
| [自动任务](managed-agent-automation.md)§2          | `channel_route`、`channel_delivery`、`schedule`、`automation_run`、`child_run`、`child_acceptance`、`memory_job`                              |
| [扩展运行时](managed-agent-extension-runtime.md)§10 | `monitor_run`                                                                                                                               |
| [自动任务](managed-agent-automation.md)§5          | `goal_state`、`todo_state`、`plan_mode`                                                                                                       |
| [自动任务](managed-agent-automation.md)§6.1        | `team_state`、`team_task`、`team_message`、`team_plan`、`session_message`                                                                     |
| 本节、[工具与历史](managed-agent-tools-history.md)及[客户端](managed-agent-client-surfaces.md) | `session_metadata`、`file_history`、`session_source` |

`session_metadata` 正文为原 operationId、revision、previousRecordRef（首次为 null）和原标题值/清除语义；由受权重命名入口通过 authority 提交，目录/标题 reader 消费。`file_history` 保存 recorder 已持久接受的文件历史快照引用，`session_source` 保存创建来源的原记录形态；两者已经进入当前 validator，但是否启用仍由独立 admission allow-list 决定。涉及物理维护的 history_maintenance 只引用这些结果，不存第二份可独立更改的标题或备份。workspace 配置控制记录和 RuntimeReceiptStore 仍属各自 owner，本索引不要求把无 Session 事实写进 Session 日志。

## 4. 成功提交、损坏与重启

1. 在写入队列内验证 actor、scope、schema、幂等键、fence、sequence、容量和引用闭包。相同 operation+commandId 的原成功只返回原 receipt；业务内容不同报 conflict；未成功的 sequence 冲突可以重新读后提交同业务内容。
2. 大资源先写受控临时文件，流式算 hash，完成文件同步后原子发布并同步所属目录，再允许事务引用。失败不发 ACK。注意发布早于 commit marker：事务最终未提交时留下的是**已发布**孤儿，不是临时文件，因此不能靠临时目录清理兜底——它按 §2.1 的“已发布孤儿”规则，由实际 Session/workspace 资源 owner 在恢复扫描中按原 commandId、提交与全部持有项核验后回收。临时文件孤儿仍只由自身 owner 回收。
3. 连续追加 event records，再追加 commit marker。初版沿用现有 writer 的逐行 sync，不另实现未经证明的批处理提速；单 authority 队列保证不穿插其他事务。header/首次目录创建及必要改名同步父目录。逐行 sync 与“单事务最多 256 event”相乘决定最坏延迟：一次满额事务是 257 次 sync，单 Session 串行、且整个 authority 队列被它占住。因此 v1 加两条约束：一次逻辑事务的事件数应保持在个位数（典型 1～3 条，如 input+wake、model.attempt+message.committed），256 只是硬上限而非常规批量；满额事务的提交延迟预算按部署 profile 实测记录，超过 2 秒即视为该 profile 不适合逐行 sync，此时先降低单事务事件数或把内容移入资源，不得改为无证明的批量 sync，也不得为提速跳过 marker 前的同步。
4. 仅 marker 与全部事件/资源核对并完成同步后提升可见 committedSequence、投影和 ACK。现有 writer 的 strict append 已有文件 sync；新保证主要是多记录事务可见性、引用闭包与全部关键生产者等待，不能将其误写成原 writer 完全没有 sync。
5. ACK 丢失按原 commandId 找 marker；写失败停止新推进。完整已落盘 marker 可在恢复核验后确认，半行/无 marker 不构成受理或终态。
6. 读取完整已提交前缀，不把损坏中段或未知已提交 kind 跳过继续执行。尾部不完整事务只在独占 writer 下、确认没有 marker 且有完整前缀证明时截断；保留坏尾诊断副本。只读 owner/兼容探测不能触发修复。**实测补充（2026-09-11）**：现有 `SessionWriterLease.acquire` 会以 `SessionTranscriptChangedError` 拒绝在活动 writer 之外被改动过的 transcript，因此截断不能由 authority 直接改文件实现，必须作为 lease 能力提供。该能力已落地：`SessionWriterLease.truncateTo(byteLength)` 在同一 `runExclusive` 屏障与逐次归属校验下截断，并重建被钉住的 transcript 证明（滚动 hash 无法回退，故重读保留前缀重算）。authority 侧由 `LocalManagedSessionAuthority.recoverUncommittedTail` 显式发起：先扫描确认存在无 marker 的尾部与完整已提交前缀，把被丢弃字节另存为 `<transcript>.uncommitted-tail` 诊断副本，再截断。修复必须显式调用——`open()` 仍然报 `ManagedSessionUncommittedTailError` 并拒绝写入，只读 owner 与兼容探测不会触发修复。外部撕裂的尾部仍由 lease 在更低层先行拒绝，不进入 authority 的判定。
7. 不完整输入未 ACK 可由原 ID 重试；已经允许物理操作但回执未提交时，恢复查原执行账本，不能根据 Session 尾部缺失推导未执行。

Node 的 filehandle.sync 是文件同步操作；目录、文件系统和硬件的保证仍须按部署 profile 验证，不能宣称覆盖任意断电设备。[Node.js 22 文件 API](https://nodejs.org/docs/latest-v22.x/api/fs.html#filehandlesync)

## 5. 首版固定限额与兼容路径

下表的新值是本次设计决策，不是当前已生效配置；旧值来自上述源码基线。数值按编码后 UTF-8 bytes 计，媒体资源按原始 bytes 另计。新私有能力双方在握手公布 limits version=1，双方取较小值；低于一次最小合法 envelope 时拒绝安装。

| 项目                             | v1 选择                                                                                               | 超限/兼容行为                                                                                       |
| -------------------------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Session control 单请求/响应      | 8 MiB，JSON 深度 64；最多 256 个事件/命令项                                                           | 大内容换 DurableRef/分页；不能截断后 ACK；旧公开 API 的既有输入额度不因内部变小而减少               |
| 单 event / commit marker         | event 1 MiB，marker 64 KiB；单事务最多 256 event/8 MiB                                                | 超长正式内容先存资源；不可拆开的业务事务超过上限则拒绝，无部分可见                                  |
| readEvents                       | 默认 100、最大 256 项，单页 8 MiB                                                                     | 下一 cursor 精确覆盖已返回位置；单事件引用已符合 1 MiB；持续订阅慢消费者断连后可续读                |
| blob/chunk                       | 每片原始 1 MiB；描述清单页 256 项/1 MiB；资源流式 hash                                                | base64 膨胀计入传输；不限制合法历史总长度为单帧大小；总准入沿原附件/工具/备份限制和下面存储保留规则 |
| Runtime v2 input                 | 保持 256 KiB / 深度 64                                                                                | envelope 不扩大参数权限；大文本仍遵守原工具 API；另有原生资源输入工具才可引用                       |
| Runtime manifest/control/history | 1 MiB / 64 KiB / 8 MiB                                                                                | history 增强协议分页/增量，旧 v2 单次限额不改；新增控制证明用 refs 避免塞满 manifest                |
| Runtime result/media/progress    | 普通 8 MiB；媒体沿现有 64 MiB 减 64 KiB 包络；进度 1 MiB 环                                           | 正式结果超 native/传输上限准确报错，原物理结果保留；新持久资源路径由相应能力协商启用                |
| 普通 Bridge 配额                 | 复用有效 maxSessions；默认 32，pending prompts 默认 5，mid-turn 20，queued inline attachments 100 MiB | legacy/Managed 共用已有配额与同步准入；不把“持久输入”变成无上限排队                                 |
| Session activation               | 一个推进者，lease 60s，每 20s 续租；控制 RPC 10s 截止                                                 | 续租失败封新工作；查询重试用原 ID；10s 不是工具执行或物理取消 deadline                              |
| 提交延迟与事务规模               | 常规事务 1～3 event（硬上限仍为 256）；满额事务提交延迟预算 2s，按部署 profile 实测                   | 超预算先降事务事件数或把内容移入资源；不得改为无证明的批量 sync，也不得跳过 marker 前同步           |
| 错误详情                         | code 128、message 4096 UTF-8 bytes，附最多 16 个结构化引用                                            | 不含环境/密钥/任意文件；外部旧错误时机与字段经适配保留                                              |

容量拒绝发生于 input ACK 前。已提交输入不因投影队列暂满消失：authority 保留 wake，并暂停新的 admission。存储不新增用户历史自动过期；新输入/资源分配先核对该作用域的实际磁盘预算，至少保留 64 MiB 结算空间（与 workspace 共用一次，不按每 Session 重复预留）。空间不足停止新增工作，已准入回执使用保留空间；若仍耗尽，明确 storage_unavailable 并保留原副本，不能提前 release。管理员已有更严格磁盘额度优先，无法满足预留的部署不启用 Managed 写能力。

## 6. 迁移与实现接缝

新建 Managed 在 create 前协商 writer schema/Session reader/Runtime 控制能力。旧 legacy 从不原地改 engine；旧实验目录只提供显式位置适配，不按端口变化重新分配普通历史。已存在 managed 旧格式在无执行时可升级记录容器，顺序按 §1 的封存、claim 屏障内认证换锁、header/迁移提交、释放 claim 执行；旧文件前缀保持字节一致。失败保留可核验屏障，不通过普通 release 变成无锁，也不“修复”为 legacy。

需同时改造 Core ChatRecord union/reader、SessionWriterLease schema/认证交接、`packages/cli/src/serve/server/session-archive.ts` 等 maintenance-lease 消费者（受 §1 的 sealed schema-3 影响的归档/删除/重命名/fork）、ChatRecordingService 的 Managed sink，CLI authority/client/coordinator，所有生产正式记录的 ACP Session/LlmChat/Goal/文件历史适配，目录/历史/SDK投影。`packages/core/src/services/sessionService.ts` 的同步目录与标题读取（statSync 加尾部读取）目前直接解析 legacy 记录形状，对 Managed 会话会得到空标题或误判，必须有明确的 Managed 投影适配；该适配的实现与开销在默认选择 Managed 之前必须结清，否则会话列表会静默降级。使用目录版本升级不意味着重写整个 Session 类。Schema/validator 源码随实现进入 Core；本表和各领域表为字段规范，不把“文档存在”记作编译验证。

## 7. 存储与协议验收

| 编号 | 操作与通过条件                                                                                                                                                                                                                                                                                        |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| S01  | 每个事件/marker/资源同步前后杀自有进程；读取只见完整事务，原 commandId 可查询，不重复正式内容                                                                                                                                                                                                         |
| S02  | schema 2 二进制尝试打开 active/closed Managed schema 3；拒绝写入，原 transcript/lock 字节不变                                                                                                                                                                                                         |
| S03  | 1 MiB/8 MiB/256 项/深度 64 的边界与 UTF-8/base64 膨胀；恰好边界合法，超限准确失败，旧合法大输入通过 refs 完整恢复                                                                                                                                                                                     |
| S04  | 慢订阅、投影丢失、分页中断；从 authority sequence 补齐，不启动 Harness、不重复终态                                                                                                                                                                                                                    |
| S05  | 磁盘不足、writer 丢失、坏中段、半尾、跨 scope ref；封新推进，保留未决原调用，探测保持只读                                                                                                                                                                                                             |
| S06  | 原用户前缀/父子链/压缩/Goal/artifact/通知/用量/文件历史恢复对照；展示容错与执行严格检查各自保持                                                                                                                                                                                                       |
| S07  | 分别覆盖 Session/workspace 资源：无 Session 时安装配置；两个 Session 持有同一配置/pin；删除来源 Session 后目标 fork、配置和用户 pin 仍可读，最后 unpin/释放并排空读取后才回收。跨 owner 登记/ACK 丢失与已发布孤儿不误删；归档/移动各阶段中断仍可恢复；跨 Session 私有裸 ref 拒绝                      |
| S08  | schema-3 的归档/取消归档/删除/重命名/fork 保留认证封存。旧二进制在 claim 前竞争成功则升级无写入并拒绝；claim/candidate/主锁/header/完成提交/claim 释放每个窗口杀进程，成功核验旧封存态并持有 claim 后，旧 writer 不能取得写权，新 authority 核验后可续做；未知 owner 留屏障，不先删 claim 或降 schema |
| S09  | 提交延迟与投影：常规 1～3 event 事务和 256 event 满额事务分别实测延迟并对照 2s 预算；会话列表/标题的同步读取对 Managed 会话给出正确投影，不返回空标题或误判 legacy                                                                                                                                    |
| S10  | 从 §3.1 逐项对照 30 个 domain 的专项 schema/producer/consumer；已启用者可提交并正确投影，已知未启用者拒绝，旧别名/未知 domain 拒绝。未知已提交恢复事实不跳过，新版本按 minimumReader 协商，不以全量索引当功能已验收                                                                                   |
| S11  | 无活 Harness 时创建 automation_run/team_plan/user_operation 确认并在重连后读到；合法决定实际推进原操作，重复不重跑。错 source/目标/版本、伪造用户或 leader、未经 tool.intent 的 tool_call 均拒绝；请求者不能自行批准                                                                                  |
| S12  | 新建空会话/首轮前冷恢复、合法 rewind/copy/升级无 checkpoint 的 proof 均可建立新 checkpoint 后完成新 Read/final；已有 checkpoint 丢失、损坏、伪造 null、残留 continuation 或未决副作用保持 blocked，不重演旧工具                                                                                       |
