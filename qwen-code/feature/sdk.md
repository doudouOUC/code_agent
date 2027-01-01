# SDK (Python / TypeScript / Java) 技术方案

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

本轮刷新导入HTTP最终公开DTO/能力拒绝与模型receipt最终范围，没有发布SDK。旧UI候选仍保留旧基线；不能仅凭旧stack服务相同推导兼容，也不能将private import callback当作普通writer授权入口。

对照main `7efe2f06b0be`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

模型reasoning options与none已通过Server契约接线；Java direct host入口不新增公开REST绕目录字段。disabled-skills/1、turnSettings和冻结值进入Harness/SDK wire，不代表发行新版本。候选导入HTTP/API和wake设置明确标为open。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23385](https://github.com/QwenLM/qwen-code/pull/23385)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23385|PR #23385]]。
- [#23401](https://github.com/QwenLM/qwen-code/pull/23401)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23401|PR #23401]]。
- [#23433](https://github.com/QwenLM/qwen-code/pull/23433)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23433|PR #23433]]。
- [#23479](https://github.com/QwenLM/qwen-code/pull/23479)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23479|PR #23479]]。
- [#23490](https://github.com/QwenLM/qwen-code/pull/23490)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23490|PR #23490]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23516](https://github.com/QwenLM/qwen-code/pull/23516)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23516|PR #23516]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

host-instructions/1与WriterGrant turnSettings、统一turn-settings:query已进入契约；旧shell-environment查询仍保留，Harness原admission/wake恢复。公共additional_instructions不是秘密通道，不等于SDK新版本已发行。委派Task目标ID仅只读，Server开放候选没有完整SDK/Harness创建wire。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

Shell环境字段与shell-environment/1已随最终diff进入main；仍需部署allowlist与支持的Worker。新增恢复事件为非终态，数据只含Turn ID和code；API契约合入不代表SDK已发行或实际进程验收。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。
- [#22950](https://github.com/QwenLM/qwen-code/pull/22950)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22950|PR #22950]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

Java SDK可选模型窗口/reasoning/hostCatalog及question开关沿create/load/Turn请求传递，不是SDK发行证明。环境字段和旧Worker拒绝marker仍只在open head，不能写成现有SDK保证。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22794](https://github.com/QwenLM/qwen-code/pull/22794)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22794|PR #22794]]。
- [#22813](https://github.com/QwenLM/qwen-code/pull/22813)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22813|PR #22813]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22488](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22488.md)、[#22520](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22520.md)。

Java SDK新增可选savedReplySequence并沿adapter传递；未报值保旧尾部撤回策略，不代表SDK发行。扩展包manifest与degraded enum含workflows但不执行。OpenAPI版本元数据candidate与main相同值不能当PR已合入或发布证明。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22367](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22367.md)、[#22406](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22406.md)。

Broker新增原Harness Session下execution owner查询，返回ID双校验，旧Broker404不当作成功证明。删除activateForWake/runContextCompression死契约，保实际prepared compression/recoverForWake；未宣称SDK发行或实际升级验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21876](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21891](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)。

SDK的HostedPermissionRules和Core共享64 allow/32 ask/32 deny、总64且8192UTF8 JSON预算。SubmitHarnessTurn模型selection新增可选reasoningEffort，老重载保留；缺Harness能力必须拒绝显式要求，变更不代表SDK已发布。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 恢复镜像、流式收尾与Boot验收边界，2026-12-16

北京时间12-15新增14个本人PR均merged，W51累计37 merged / 0 open / 0 closed；对照main `cab776b00ca8`。本节替代旧日期重叠现状，保留原PR范围；四个原候选已合，历史候选措辞只记录旧快照。

[#20669](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20669.md)。

Java SDK模块AGENTS明确client与高层qwencode所有权、定向验证和依赖边界，QWEN转向共享规则。这里只更新开发契约，没有新SDK协议、发布或客户端功能交付。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20393](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20393.md)、[#20536](../weekly-report/2026-12-14_2026-12-20/implementations/pr-20536.md)。

TypeScript AcpWsTransport新增每次connect的getProtocols和Client-MCP帧入口，保旧构造参数兼容；初始化超时/失败清理旧socket，notify补回Session范围。Managed WebShell有自己的http/ws/auto客户端，不能把此diff当SDK发行；auto仅在可回退建连失败前退HTTP，不在mutation后双发。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## W50独立周更复核，2026-12-14

北京时间12-14周一上午独立复核12-07至12-13完整创建周：99个 @doudouOUC PR，98 merged / 0 open / 1 closed；main `87934284a4e4`。本节替代较早日期的重叠现状，保留原始PR范围和历史正文。

[#20223](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)。

当前main的@qwen-code/sdk-protocol为private协议包，SDK daemon/ui/normalizer旧路径为re-export；这是共享定义组织，不是本周PR新增发布。Java attachment heartbeat默认0的既有边界保持：writer/activation、ingest和work-poll未关闭。

本次只复核完整PR inventories/diff、固定heads及最新main并执行文档/源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、浏览器、provider或性能验收。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#20223](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20223.md)。

Java控制面的Harness heartbeat-interval默认从30s改0s，原SDK可配置心跳机制仍在；不把本改动写成SDK协议删除或所有heartbeat关闭，也没有本轮SDK发行验收。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#20050](../weekly-report/2026-12-07_2026-12-13/implementations/pr-20050.md)。

Python SDK统一正有限timeout与fork组合校验，串行start/close、长stderr有界分段、stdout取消后排空，Query统一终态并防permission callback自等待；异常按接收者克隆。仅源码/测试定义核对，没有发布、真实CLI或跨平台运行。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 请求预算、Turn槽位与模型轮次，2026-12-07

main `03ee6bfaef7f`；12-06新建本人PR新增7个，W49累计87个：84 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19250](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 已合入：原Harness终态退休SDK prompt标记，下一prompt有界等待清理。

19250最终SDK observeTerminal/activePromptId已合入，UUID规范化后按原prompt退休标记；Managed调用仍要求原Harness terminal/source_key证明。没有SDK发行或最低运行版本变化；请求预算改动另归19270。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## Pull轮询、权限合入与ingest后续，2026-12-06

main `df5fbc2cd0a0`；12-05新建本人PR新增8个，W49累计80个：77 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19250](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19250.md) 当前open diff：原Harness终态证明退休SDK prompt标记，下一prompt有界等清理。

[#19169](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 已合入：默认关闭的策略门与Skill持久激活授权；19242修可写事务。

19250当前open diff增加observeTerminal/activePromptId并按原prompt退休标记。Managed端只认可带source_key的原Harness terminal，SDK公开入口仍要求调用方给出正确证明；无SDK发行或最低版本变化。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## 锁优化后续与扩展权限边界，2026-12-05

main `e474234acb96`；12-04新建本人PR日更，新增10个，W49累计72个：68 merged / 3 open / 1 closed。本节取代旧日期重叠现状，保留原PR和创建周。

[#19169](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 当前open diff：策略约束的allowedTools与先持久激活；main尚无该能力。

19169候选导出portable rule校验并同步HostedPermissionRules适配；原授权优先级仍需候选端到端验证。本轮无SDK发行或最低运行版本变化；19168的新deadline overload也不等于所有现有调用方已传入。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、MCP实进程、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期历史及独立调度设计保留。

## Pull无TCP与多副本部署/恢复，2026-12-04

main `5376e2a4b495`；12-03新建本人PR日更，新增19个，W49累计62个：60 merged / 2 open / 0 closed。本节取代旧日期重叠现状，保留原PR范围和创建周。

[#19060](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19060.md) 已合入：持久claim/hash恢复后向原holder尽力取消，无新认领。

[#19063](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19063.md) 已合入：Pull模式无TCP，原Express handler经内存HTTP分发，健康/排空转文件。

[#19076](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19076.md) 已合入：仅原holder的无attachment push，精确epoch缓存/heartbeat退役。

[#19085](../weekly-report/2026-11-30_2026-12-06/implementations/pr-19085.md) 已合入：CI JDK21矩阵与gate选择，未宣称SDK最低运行版本提高。

[#18948](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 已合入：P6统一Hosted Pull，后续main已共享契约/无TCP；非部署验收。

[#18955](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 已合入：SQL ACP多副本关联/代际SSE及最终取消竞态处理；未独立验收。

[#18981](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 已合入：external Workspace/独立scratch按原身份冷接管。

19076 SDK新增原holder无attachment push和本地retire；无TCP仅替换Harness入站形态，原HTTP body/headers/解析仍在。19085仅CI验证收敛JDK21，SDK compiler.release仍11，不据此宣布最低运行版本或发行变更。

本次核对完整changed files/patch、固定PR head和最新main，并执行文档引用/统计/源码静态审计。未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。 验证入口见实现页，旧日期历史及独立调度设计保留。

## P5交付与P6/ACP/内存候选边界，2026-12-03

main `d6a7128438d7`；本节为12-02新建PR日更，取代下方旧日期重叠现状，不改原PR范围或创建周。新增15个本人PR，W49累计43个：39 merged / 4 open / 0 closed。

[#18930](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18930.md) 已合入：pull-only 大包走交付时签名对象链接，原准备链与容量/期限保留。

[#18948](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 当前 open diff：已有 Pull-only 重构代码和配置清理，main 尚未删除 Push。

[#18955](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 当前 open diff：SQL连接/原请求关联、代际SSE与客户端重连；main仍进程内ACP试点。

[#18981](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18981.md) 当前 open diff：扩展外部请求的原Session冷接管，main仍仅external-files。

main仍50表且保混合/Push路径；18948候选才删除静态发现/配置并统一holder调度。18930已让具备对象存储/feature的pull-only包准备走签名链接，不能再用旧“包准备仍依赖Push”描述当前main。18953仅派发lease/retry/ingest统一DBclock，claim/preparation与业务时间不可混同。

main ACP仍进程内文本/permission pilot。18955候选已实现SQL原prompt/Action关联、SSE代际与Last-Event-ID恢复、签名代理和有限重连，不重提prompt；尚无本次跨副本/browser验收。18981候选扩外部Workspace/独立scratch冷接管；main仍external-files限定。

本次核对完整 changed files/patch、固定 PR head 与最新 main，并执行文档引用、统计及源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、OSS、Kubernetes、provider、性能或浏览器验收。各验证入口见对应实现文档，保留下方旧日期历史及独立调度设计。

## P3/P5后续实现、ACP与CI边界，2026-12-02

main `0155cf6e140f`；本节为12-01新建PR日更，取代下方旧日期重叠现状，不改原PR范围/创建周。新增16个本人PR；W49累计28个，27 merged / 1 open / 0 closed。

[#18783](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18783.md) 已合入：create 绑定原 Session，poll 文档可结束正在等待的协商。

[#18849](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18849.md) 已合入：认证HTTP/SSE ACP文本/permission试点，显式WebShell开关；多副本/完整协议待验。

[#18870](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18870.md) 已合入：holder上的side-query/client-files，路径限定剥凭据、原身份与nonce派生恢复。

ACP公共认证POST/GET/DELETE /acp复用MA Session/Turn/Action；WebShell仅显式acpConversationCwd+baseUrl启用文本/permission试点。原REST保留；断流重连load但不自动重提，结构化question/完整ACP方法/stdio直连与多副本无缝接管未交付。

原SDK的HttpClient注入继续承载holder通道；create及不带Session路径的调用绑定选定Session。side-query的prepare携tenant/session，submit/status/cancel沿同一holder选择；凭据在请求入库前剥离，交付时按原身份/nonce恢复，原hash校验保持。没有借此发布新版SDK，也不能把未知写入安全重试。

本次完整核对 changed files/patch、固定 PR head 与 main，执行文档引用/统计/源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、provider、性能或浏览器验收。 保留下方旧日期历史与独立调度设计。

## P1.2接线、P3前两步与外部Runtime恢复，2026-12-01

main `347961396523`；本节按11-30创建窗口整理，重叠现状取代下方旧日期“holder尚未接线”等口径，保留各PR原范围与历史。W49新增12个本人PR，均merged main；不移动旧周PR。

[#18688](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18688.md) 已合入：调用方HttpClient承载原SDK协商与调用，生命周期仍归调用方。

[#18690](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18690.md) 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。

[#18705](../weekly-report/2026-11-30_2026-12-06/implementations/pr-18705.md) 已合入：pull-held原Turn lease先交接再events/push，取消经通道并保单终态。

P1.2现在有SDK注入→SQL请求→私有poll→原loopback→reply链路；pull-held的原stream入口改为先交Turn lease再events/push，取消保holder并跨Java节流。池外poller须ingest/能力门，poll文档缓存60秒，45秒停滞停止writer续租；共享Bearer仍属同信任域。client-files注册不能恢复token而拒走通道，side query/包准备和无live holder的lifecycle仍有push依赖。不是全局无Java执行、逐实例认证或已完成部署验收。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## SDK通用注入与holder通道边界，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

[#18682](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

通用HttpClient注入覆盖能力协商与Session请求，调用方保有该对象，close不替其关闭；未注入沿用默认HTTP构造，注入后builder connectTimeout/sslContext不再应用。没有生产holder transport调用方；也不代表公开强类型ManagedAgentClient已合入或SDK已发行。

本次只做完整周分页、PR文件/patch与源码、格式/引用/命令静态复核；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。后续main事实不倒算为本周PR原始diff，也不新增窗口外/其他作者PR条目。

## P1.1 CLI、公开 Skills 与 P1.2 候选，2026-11-30

main `e890893740a8`；本节整理11-29日更，重叠状态和能力取代旧日期口径。

[#18626](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md) 已合入：opt-in CLI广告/轮询、容量门、reservation去重与self-load，补齐P1.1；非P1.2去直连。

[#18638](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18638.md) 仅dev/managed-agent已合入、未进入main：独立park观察lane，按boot/event/placement锁内fence。

[#18682](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md) 当前open：request持久化/凭据恢复、full poll与CLI executor已有代码，但feature广告/Java transport/reply面未齐。

18626已补work-pull/1广告与实际CLI loop：显式work URL/instance、cold-open余量、Bearer/契约、self-load、原reservation去重；Java harness-pull仍默认关闭，配置匹配后P1.1成立。18624隔离慢attempt并保同boot串行；18650仅给出跨Java/健康双Harness测试定义，P1.1仍可直连静态成员。此处取代旧日期“CLI poller尚缺”，不等价P1.2。

18682当前open diff不是空schema：有placement-fenced JDBC request、凭据redact/restore、full poll/显式pullHeld及CLI unary executor/events-push/watchdog；但未广告holder-channel/1，Java/SDK transport、reply HTTP和完整holder路由仍未接齐，不能承诺非成员/全量stream-free P1.2。

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。

[#18557](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18557.md) 已合入：默认关闭的fresh ingest选择、原子RUNNING owner转交、取消优先认领和重放202推送；非全量无stream。

[#18592](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18592.md) 已合入：默认关闭P1.1私有poll/claim与30秒push fallback；当前CLI poller和P1.2 holder通道仍未实现。

event-ingest.enabled现在已由18557接到fresh submit与原子RUNNING owner转交，默认false；成功后Java不再为该Turn开stream，取消仍可立即认领，重放202重启推送。关闭/能力不足及已有恢复保stream；这取代旧日期“尚未接线”，不代表部署已开启或Java死亡连续执行已验。

P1.1的30秒DB reservation、私有poll、静态成员容量门与30秒push fallback已合；harness-pull.enabled默认false。当前CLI/Core没有work-pull/1广告或poll loop，P1.2 holder-channel/请求回复表和未配置成员仍仅设计，不能把服务端片段说成已运行的完整pull或取消Java直连。

本次仅完整diff/文件、源码、引用、格式和命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及现有调度设计，createdAt归属周不变。

## 多实例恢复与停靠释放，2026-11-27

main `afcc98595ac6`；本节更新11-26日更，重叠状态/实现取代下方旧日期观察。

[#18440](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18440.md) 已合入：私有认证下无client只读status，2秒有界和精确placement/prompt核对；不加载或接管Session。

本次仅文档/源码静态核验，未执行产品测试、构建、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留完整旧日期史料和createdAt周归属，不采用旧段状态作为当前承诺。

## 强类型公开Java客户端候选，2026-11-26

main `be11490df47e`；本节更新11-25日更。

[#18247](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md) 当前open：命名请求/DTO、分页和SSE payload已扩展，保签名、未知写不重试及调用方resync回补。

候选现为命名builder/DTO与SSE payload，不再沿用下方旧日期“全Map”口径；开放schema仍保JSON，分页/重连/Items水位回补由调用者负责，mutation未知结果不自动重试。并非SDK已发行。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。

[#18247](../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md) 当前open：公开Java客户端与签名transport/SSE候选，写入不自动重试，分页/重连由调用者负责。

Java公开客户端仍候选：caller保幂等键、未知结果不自动重试，SSE resync由调用方回补Items/重连；不是Hosted私有connector的新发行，也不表示Python/TypeScript已有同等封装。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## 客户端交接与发行边界，2026-11-22

main `14b52c7e1606`：[#17961](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17961.md) 已合入：adopt/client/close 统一 clientLock，map 清理与旧 client close 留锁外；非 SDK wire/发行变更。

本次仅核完整 diff/文件、源码与测试定义并静态审计，未运行产品、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期段，重叠状态、键路径与方案以本节为准，createdAt 周归属不变。

## 恢复前置与默认 Skills，2026-11-19

main `164bb1eb58bb`：[#17681](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17681.md) 已合入：SDK 退役精确引用通知与两缓存清理，暂态分类和等待老化保错误码。 `HostedHarnessClient:onAttachmentRetirement` 仅通知精确引用，connector 按对象身份清两类缓存/marker；generation/pool 等待以当前阶段 max(1,budget)×4 的无进展计数老化，不是墙钟 deadline。closing/open_busy 与 teardown_blocked 分开，SDK 合入不等于已发行。

本次只核 diff、完整文件、源码和测试定义，未运行产品、CI、数据库、Hosted、业务 provider 或浏览器验收。保留后续旧日期段；重叠状态/路径以上述新快照为准，不改变创建周。

## Hosted 私有旁路查询契约，2026-11-11

main `74b8cde46612` 的 [#16758](../weekly-report/2026-11-09_2026-11-15/implementations/pr-16758.md) 已同步 Java Hosted 客户端、OpenAPI 和生成类型的 side-query claim、输入/资源、进度/结果与取消接口。服务绑定原 instance/boot/generation/token、冻结模型/历史并校验输入；tenant/Session/actor 私有隔离及原幂等键不因 SDK 透传而省略。它是不启动主 Runtime、无工具的旁路模型查询，不是子任务执行接口，也不自动扩展其他语言 SDK 的公开能力。

服务 sideQueriesEnabled 与浏览器自动 Recap 均默认关闭；当前 main reader 5、唯一 V1/42 表取代下方旧日期的 4/40 快照。应验证双 actor、原 claim/资源授权、取消/过期和序列化契约；本次仅核源码及测试定义，未运行 SDK、产品、CI、真实 Harness/模型或发行验证。合入不等于新 SDK 版本已发布。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16640](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) resources/agent-trace、[#16641](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 模型/context、[#16642](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) activity 的 API/生成类型已合入 main，reader floor 4；[#16499](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍仅旧功能分支 merged，[#16475](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭。

[#16500](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) archive/MCP 纯 prepare/preview、幂等发布和显式 apply 已合入；[#16638](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 原 Runtime Skill 扫描/快照/导入也已独立合入 main，source_changed 拒绝，不自动 apply。[#16647](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 个人 OAuth 已改目标 main、head 未变，仍 open；其旧基底重叠 diff 不能当净新增，候选 OAuth schema 尚未整合主干 Mem0 表。

[#16488](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 最终已合入 Mem0，合入提交标题虽保留 Holo，实际适配器为 Mem0；显式 memory_store_id、owner_only、原 receipt/unknown 与默认关闭保持，不隐式给 child/automation 继承。主干唯一 V1 当前 40 表；Java SDK/生成契约落地不等于发行与真实 provider 验收。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 已合入资源查询与分支 DTO 分开，2026-11-09

main `9da77be628da`：[#16640](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 已合入 Java SDK resources/agent-trace 与生成契约，服务端原 tenant/actor/Session 授权不因 DTO 省略。[#16475](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭，[#16641](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 当前 open diff 才接模型/context；[#16488](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 Mem0 方案仍未合入。[#16500](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 收窄为包 preparation/inspection/publish/apply，Runtime Skill [#16638](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 和个人 OAuth [#16647](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 为其上的当前 open diff；精确 owner/generation、包 pin/config revision 和 actor/credential generation 不因透传放宽。不承诺其他公共 SDK 或真实部署验收。

周更补充：[#16641](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 当前候选 OpenAPI 将非 null contextWindowSize 最小值对齐为 1，未知仍 null；共享 fixture 覆盖零窗口与重复 coverage gap 拒绝，不把 API schema 改动误作部署证据。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## 候选诊断、记忆和自助扩展接线，2026-11-08

main `a32684604a12`：[#16475](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md)/[#16488](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md)/[#16500](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 均为当前 open diff：SDK/OpenAPI/生成 WebShell 类型分别接诊断读取、可选个人 Store 创建/恢复参数、纯包准备与 MCP OAuth 操作；[#16499](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) merged 只在诊断功能分支。原 tenant/actor/Session/attachment、包 pin/settings/config revision 与 credential generation 校验不因 DTO 透传而放宽。不宣称 Python/TypeScript 公共 SDK、真实 provider、跨语言部署或浏览器完整验收。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## 结构化答案与回放诊断，2026-11-07

main `45cde869985a`：[#16433](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16433.md) 的 Java HostedHarnessClient 增 resolveQuestion，QwenHostedHarnessConnector 在已认证的原 attachment 上送 answers/inputRevision/policyRevision，permission overload 保留；不是给任意客户端造用户投票。题答先经 Java/TS 同构规范化、原资源摘要与 outbox 一次结算。[#16413](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16413.md) 同步 TypeScript daemon status 的 eventRingMaxBytes 和每 Session ring count/bytes/earliest/evictions/availableCommandsSnapshotBytes；SSE/浏览器不暴露 Skill 正文，ACP live 和原 ID 最新快照仍可完整。新增 DTO/字段不等于 Python/TS 公共客户端已有完整 question 高层封装或真实端到端验收。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实模型或平台测试；下方带日期内容保留历史口径。

### Session 模型摘要与可选后端，2026-11-04

main `da42e5714ad0` 已合入 [#16153](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16153.md)：Java CreateHarnessSession/LoadHarnessSession 显式带 modelConfigDigest，创建要求 Managed Session Store，load 的 lifecycle/foreground/child/stopped 副本均保留；HostedHarnessClient 以 session-model-config/1 协商。定义只持摘要，core HTTP client 在原 writer token/generation/Workspace/lifecycle 下请求有界私有 model-config:query，坏响应/缺密钥/摘要冲突不回退宿主连接。公共创建完整配置、私有 SDK 摘要和浏览器编辑器是不同层，不宣称 Python/TypeScript 公共 SDK 或 UI 全面支持。

[#16141](../weekly-report/2026-11-02_2026-11-08/implementations/pr-16141.md) 已将 Runtime 拆到十三生产 Maven 模块，普通 library 的五 provider 依赖为 runtime/optional，消费者显式带选中 provider；完整 exec 仍含实现。ServiceLoader 只登记 factory，缺包/歧义拒绝，无 local 自动回退；安装 JAR 不证明 SSH/Kubernetes/external 恢复或普通最小 classpath 验收。旧 adapters 实现类型/包的直接消费者需迁移，本次未运行 SDK、Maven、宿主或平台验证，下方按日期阅读。

### 已合入模块/消息接口与 open 候选，2026-11-02

main `dd020ddfcc25` 已合入 [#15871](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15871.md)：SDK/OSS/MQ 适配在 adapters，Boot 在 server，verification 不安装/发布，library 不夹默认 application 配置，exec/维护产物在 server/target。配置/CLI 传入测试 fork，单模块旧路径不再是 main 锚点；普通依赖、exec、维护工具、发行和真实运行仍分别验证。

已合入 [#15870](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15870.md) 统一默认 live 消息页/导出，删除公共快照/view，保留 native journal 快照；旧签名/十进制 transcript cursor 不跨实现复用，limit 1–100、投影 pending/changed 与页过大分别处理。原 [#15865](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15865.md) provider Item/coveredSequence/SSE 去重保留，成员范围不冻结正文；[#15839](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15839.md) 的 canonical recent/lookup 独立，其旧签名快照分支不再存在。不能宣称所有公开 SDK 已有同等封装。

[#15696](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15696.md) 已关闭未合入，关闭前 head `194469a54723`：旧目录/公共 snapshot 的 41 表历史方案，不是 38 表多模块 main 的整合版本。原拟内部 includeNativeHistory/nativeHistory version1、原 token/范围、固定 revision/sequence/digest 与 Promise/scan 消费必须配套；冷 view 不可用不是空，recordHistory 可重开，ACP bulk 超限显式失败，冻结 branch point/最后可见 chunk 不能丢。这些不作为已发布 SDK 承诺；主干 reader2/原 native 恢复仍按下方已合入边界。

已合入 [#15745](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15745.md) 保可选 worktree（base_ref/baseRef）、descriptor/管理和互斥文件 locator，原 key/target/revision 贯穿恢复，未 READY 不执行，不能泛化任意 ref UI 或 Java/Python 独立封装。已合入 [#15813](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15813.md) activationLeaseRenewal 无能力沿原事件式路径；原 lease/head expiry 更新不改 journal bytes/revision/sequence/digest。

open [#15879](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15879.md) head `2382bcce7d6b` 给原 Java create/load 与 Hosted 定义 pin fileRewindEnabled=false，恢复重述并拒 rewind，默认省略保持旧语义；E2B Volume/原身份/关闭证明见 [候选专题](managed-agents/managed-agent-external-runtime-e2b.md)，不是当前 main 能力。已合入 [#15927](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15927.md) 用相同 job-local repo/reactor version 分别跑普通/启用宿主，拒空选择；SDK 边界在一般 transport 映射前保空闲流 typed failure/idleTimeout/原异常链，包括延迟 stream/observe next，不把旧 SDK 类型泄漏到控制面。定义/合入不等于实际运行通过，本次未执行 SDK/源码、规模、MySQL、宿主或平台验收。

### HTTP 恢复与 reader 匹配，2026-10-27

main `ca9d5f7ffab9` 的 [#15569](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15569.md)/[#15599](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15599.md) 在内部 HTTP Managed store 的 restore 请求显式 includeNativeSnapshot，默认响应仍保留原扁平 head；有 descriptor 时严验原 scope/页链/资源/sequence/digest/checkpoint 后接 tail，最后重验 writer/head。无 descriptor 沿原交易路径，已选坏 snapshot 不静默回退；最终两份 diff 重叠，不是两套 wire 协议，也未由本次验证跨语言/数据库资格。

[#15626](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15626.md) 本地 reader 的内部签名改为 options，必须传 runtimeBaseDir/sessionKey 才能解析 snapshot manifest/资源；lock format2 与 minimumReader2 防旧 writer，物理冻结 offset 保留。不要将本地格式等同于 HTTP committed-prefix-v1，或据相同逻辑 v1 推断旧 writer/SDK 可混跑。

[#15616](../weekly-report/2026-10-26_2026-11-01/implementations/pr-15616.md) 删除 Public/WebShell cwd 新提交 API 及 WebShell 的 java-managed-agent-client/provider/type 接线，旧 CWD_CHANGE query/settle 仍可读取。不是宣称 Java SDK 所有历史方法都已删除；旧调用方须停止提交已退役 route。模型/审批/Plan 按独立 context capability，以下旧 cwd 能力描述按原日期保留。本次未执行 SDK、源码或真实环境门禁。

### 固定扩展包客户端最终实现，2026-10-26 周更

[#15490](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15490.md) 已以 head `099f5f46621d`、merge `41ce46af24c0` 合入 main `49569f16a5a3`，发布/执行默认关闭。Java ManagedExtensionsClient、Hosted create/load 和 TS DaemonClient 同步包发布/精确 pin、加密 settings 修订、Session query/apply/continue/recover-previous。上传签名覆盖真实 archive bytes；不能用包显示版本代替 digest/packageRevision/settingsRevision。确定 revision 拒绝可刷新，未知继续原 key/operation；普通查询不自动提交配置。初始选择只允许已协商 lifecycle 的 Shell/MCP；普通 child launch 仍为 v1 八字段，显式包 agent 使用 v2 九字段快照核对原 bundle/工具/模型，不代表任意旧客户端或无约束远端 child 兼容。

main `49569f16a5a3` 已包含 [#15449](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 的 HTTP store user-message-queue/1，原 writer claim 与消费回执分开；35 表为队列切片，扩展包另加三表后当前唯一 V1 共 38 表，不因 schemaVersion=1 可混跑。下面 10-25 的八字段/32 表描述是当时主干，不含后续包 agent 变体。整套 Server/SDK/Harness/外部 writer 匹配升级，开发 catalog 重建；本次未运行 SDK/跨语言或真实环境门禁。

### Session 规则与 Auto wire，2026-10-25

main `395c7a820a47` 的 [#15448](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15448.md) 在 approval-selection/1 上分别广告 permission-rules/1、auto-approval/1。Java HostedPermissionRules、SubmitHarnessTurn/Hosted client、TS HTTP store 和 WebShell 同步封闭 allow/ask/deny：每类≤32、合计≤64、单条 UTF-8≤512 bytes、对象≤8192 bytes；仅工具/Shell/Web domain/MCP pattern，不支持宿主文件路径。准入负载和读响应省略全空规则；更新请求省略规则则保留原值，显式三个空列表才清除。原 Session/Turn 快照、正 revision、receipt/CAS 与 capability 检查必须匹配。

规则编辑空闲；live 只切模式且规则不变，requiresHumanDecision=true 的 Action 不因 yolo 自动放行。公开子 launch 将 auto 收窄为 default，不把父规则加入既有八字段快照。当前唯一 V1/32 表原地增规则列，开发库重建，不提供混版本 consumer/外部 writer 兼容保证。本次未运行 SDK/跨语言、模型或数据库验收。

### 当前 Managed 强协议，2026-10-24

main `eeb853048aa3` 的 [#15263](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15263.md) 移除 admissionProfile/durable_operations 与旧字段别名；submit/cancel 统一原 operation，取消查询是必要能力，itemId/epoch-ms/v3 cursor 与显式 nullable checkpoint 字段不能缺省。独立 ManagedRuntimeBrokerClient 保留执行身份、8 MiB 响应和同键 prepare 有限重试；不等于其他控制 RPC 可盲重放。Server/Broker/Harness/SDK/外部 writer 必须匹配切换，V1/32 表开发目录重建，没有旧目录自动升级/回滚保证。

[#15330](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15330.md) 只接受 Shell/1，含 glob 并默认广告 lifecycle v2；自定义列表全量替代、显式空禁用，local launcher 继承同 contract。旧 Shell/2 create/load/definition 明确拒绝，不是静默别名；原 close/receipt 与活 Turn 屏障保持。下方 Shell/2、V17 或旧双 admission 的日期段落仅是演进历史。本次未运行 SDK/跨语言或部署验证。

### W43 先前快照协议与 Java 包边界，2026-10-23 (历史对照)

[#15100](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15100.md) WebShell lifecycle/provider 与 reading export 复用原 operation/snapshot 权威；[#15104](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15104.md) 增显式压缩提交/查询及 Hosted client DTO，expectedCompactionRevision 与原 idempotencyKey 不可省略，压缩完成须回读 summary revision。[#15119](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15119.md) MCP 管理闭合请求/响应只传管理员 pin 与原 command/revision，不传配置秘密；[#15131](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15131.md) 增 recovery status/recheck、精确 target 和 recoveryCleanupOnly，不能把只清理 load 当普通执行。

[#15171](../weekly-report/2026-10-19_2026-10-25/implementations/pr-15171.md) Java create/load 与 TS 原 admission 传 publicChildAgentsVersion，V17 旧行默认0，新 root 资格由服务端决定。子 launch 固定实际 prepared model/auth/endpoint/provider pin、当前批准模式/revision、原 Skills ref，缺 pin 或版本不匹配拒绝，子不可手动改配置。新增协议消费者必须匹配升级，保留取消/cleanup 原权威；没有本次跨语言运行验证。

main `c61044fae46c` 已合入 [#14628](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14628.md)：含附件的完整编码输入 8 MiB、hosted-model-request 32 MiB，普通 inline resource 仍 64 KiB；仅内部 commit DTO mapper 放宽 base64 字符串。[#14704](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14704.md) 同步 GIF 签名与 image/jpg→image/jpeg，保留原 bytes/digest、图片模型能力和不支持类型拒绝。下方 48 KiB/V10/OpenAPI 1.65.0 是 W42 快照，不是当前上限/版本。

[#14710](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14710.md) 不拆 artifact 或部署：共享请求模型/异常离开 HTTP api，SQL 聚合在 persistence，业务职责包与 Broker provisioning/transport/security 分层；pom/launcher/测试和文档路径同步更新。按源 AGENTS 安装当前 sdk-java/qwencode 后使用 packages/managed-agent-server 的 JDK 21 Maven gate，原生测试先构建 Core/CLI。本次未运行源码、JAR、数据库或浏览器验收，源设计的验证报告不挪用到本次快照。

[#14916](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14916.md) 在 WebShell provider/client 增 mcp.list 与 actor 保护 POST session-mcp/query，返回保存目录而非直接连接，生成 types/契约同步。[#14920](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14920.md) 增 liveSupported 与 live-approval-selection/1（且要求 approval-selection/1）；内部 approval:query 使用原 writer token/generation，返回 mode/revision 或不适用 null。消费方串行检查单调 revision，不以新模式重写旧 Turn/Hook；Plan/模型仍空闲、旧 host 缺能力保留原行为。当前服务目录 V1–V17、32 业务表，公共 SDK 身份/原 receipt 权威不变。本次未运行 SDK、跨语言契约或浏览器门禁。

[#14930](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14930.md) 在 Java CreateHarnessSession/LoadHarnessSession 与 TypeScript daemon 请求增加可选 sessionSkillsRef，Workspace-qualified workspaceSkillsSnapshot 只从可信 active generation 导出启用正文。Java receipt/资源固定创建快照，Hosted session-skills/2 缺能力拒绝；不重扫最新宿主或把 assets/base_directory 当作可执行迁移。model_invocable/user_invocable 与 clientInitiatedSkills 保持原调用来源，模型结果预算在保存与恢复共用。

[#14987](../weekly-report/2026-10-19_2026-10-25/implementations/pr-14987.md) 新增 WebShell sessions/rename 的 requestId/idempotencyKey/sessionId/title 请求与 replay 结果，生成 types/provider/client 同步；只复用原 fenced title 服务，不新增另一公共 SDK 改名权威。UI capability/原 actor 授权、未知结果原键和 provider/Session abort 仍不可省略。本次仅核对 wire/调用与 main，未运行 SDK、跨语言契约或浏览器。

> **2026-10-15 Java Hosted 增量：** merged [#14124](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14124.md) 的 `CreateHarnessSession.Builder:captureBytes` 是可选 `[1, 2^41]` 字段，旧请求省略它；Java Connector 只在 publication enabled 的原 Shell/1、Shell/2、内部 team-lead create 传既有 execution-bytes，load 恢复原预算，不携带新部署值或云凭证。raw capture 与 Session/tenant 额外开销分开，publication/原始 Artifact/GC 独立开关保持不变，详见[完整工具结果](managed-agents/managed-agent-tool-result-artifacts.zh-CN.md)。本次未执行 SDK/真实云门禁。

> **2026-10-16 静态规则最终实现：** [#14186](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14186.md) 已 merged，server 使用 qwencode/qwen-code-checks.xml、纳入测试源码；SDK/Broker 不因此全量切换规则。最终 workflow 新增 Ubuntu/Java21 独立 server Checkstyle 步骤，不依赖 MySQL/host lock；workflow 仍按 schedule/dispatch 触发。历史 head `89aa735ba955` 的错误不在最终两文件 diff 中；前次在 main `01d97f571a66` 对 BrokerSecurity/SessionLifecycleCoordinator 做 JDK 21 parse，零 syntax errors。本次没有复跑；仅两文件语法证据，不代表完整 Maven/Checkstyle/行为测试或 CI 已验证。

### W42 Java 应用与协议增量

已合入 [#14280](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14280.md) 直接声明 Commons Lang/Codec 并复用固定 mapper/摘要组件，保留 canonical JSON、UTF-8/hex、流式长度前缀、HMAC 恒定比较及异常映射。专用标题空白与 ASCII-only 协议不改成通用判断；不产生新的 SDK 用户能力。

已合入 [#14307](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14307.md) 的 XML 三字符替换、LF 去空行及 HttpRange，保留旧 ASCII/逗号/错误门禁；这是独立于 #14280 的后续最终 diff。已合入 [#14277](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14277.md)，main `79362c2ecc21` 的 server/Broker 源码、资源和测试位于 packages/managed-agent-server，不再先安装独立 Broker 产物。进入该目录先执行 `mvn -f ../sdk-java/qwencode/pom.xml -DskipTests -Dgpg.skip=true install`，再跑 verify/对应双 Checkstyle/故障 profile；SDK package 和 Java 包名保留。

已合入 [#14316](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14316.md)，通过 `model-selection/1` 将可选模型 ID/revision 固定进 Hosted admission 和每 Turn 快照；模型凭证留服务端，原 prepared request 不改写。V4/V5 已落地；后续已合入 [#14323](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14323.md) 的 V6/`approval-selection/1`，Session override 与不可变 Turn 策略分开，revision 0 省略在线字段保持原请求 digest；非零变更缺能力拒绝执行，但取消/cleanup 保留。没有改成全局默认 yolo。

已合入 [#14370](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14370.md) 将 server 私有 ToolPublicationObjectStore 的 validateConfiguration/错误分类与 OSS 默认 Bean 解耦；不是新增公共 SDK 后端，也不实现 S3/迁移。全实例同 SQL 必须用同一存储及原 key，独立维护启动器仍 OSS 专用。本文仅核对源码/引用，未执行组件、真实云或部署验收。

已合入 [#14484](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14484.md)，最终 head `078e540799b2` 为合资格保存定义的已有会话增加双能力协商：approval-selection/1 加 agent-definition-approval-selection/1。Session kind/digest 判断由持有原 Session 的 Java Connector 完成，本切片的 SDK approvalSelection builder/wire 与 revision 0 省略规则不改；原初始定义、admission/digest 与 Turn 快照保持。缺新能力拒绝已覆盖会话执行，取消/cleanup 与原回执读取保留；本切片不新增公共 SDK 参数或 schema。旧 Java writer 会忽略自定义覆盖，必须全实例隔离升级，不能凭无 schema 迁移宣称回滚兼容。本次未执行 SDK/Harness 或部署门禁。

已合入 [#14531](../weekly-report/2026-10-12_2026-10-18/implementations/pr-14531.md) 在原 approval selection 增加独立 planMode，并分别协商 plan-mode/1、input-attachments/1。Java SubmitHarnessTurn/Connector 发送原 Turn 的正 revision 快照；revision 0 仍不发送新审批字段，缺所需能力拒绝，不降级为执行。附件沿原 input blocks 和 digest，限编码 48 KiB 的文本/PNG/JPEG/WebP，不增加远端 URL 或宿主路径读取权限。主干当前 OpenAPI 1.65.0、canonical V10 与生成的 WebShell 类型已同步；SDK、数据库及浏览器本次未运行。

> 适用范围：qwen-code 对外的编程式 SDK——Python SDK（`packages/sdk-python`，子进程驱动 CLI）、TypeScript daemon SDK（`packages/sdk-typescript/src/daemon`，HTTP/SSE 连接 `qwen serve` 守护进程；#8002 已合入 workspace file read cursor paging，#8572 已合入的 REST SSE stream id / connect reason / previous stream lineage 诊断，#8691 已合入 restore timeout derivation，#8939 已合入 TS restore epoch / partial replay diagnostics 与 same-session refresh recovery 口径，#9007 已合入 ACP HTTP pre-attach counters，#9055 已合入 selective restore 对既有 load/resume contract 的 additive compatibility，#9180 已合入 Web Shell file chip 所需的本地 UI transcript metadata，#9261 已合入 workspace session live-state SDK surface，#9380 已合入 daemon status child heap measurement types，#9396 已合入 live-state `updatedAt` optional field；#10294 已在 #10179 merged daemon API 上增加 standalone lifecycle/recovery surface，#11812 已补普通 HTTP 非回环浏览器缺少 `crypto.randomUUID()` 时的安全 UUID v4 fallback），以及 #7463/#7603 已合入的 Java daemon transport alpha 与可靠性 follow-up（`packages/sdk-java/qwencode/src/main/java/com/alibaba/qwen/code/daemon`）。
>
> 代码锚点均以 `file:symbol` 形式给出。Python SDK 在 `main` 分支；TS daemon SDK 的 daemon 相关部分已随 #4490 进入 `main`，早期段落保留的 `daemon_mode_b_main` 锚点仅用于解释演进来源。

---

## 1. 背景与动机

qwen-code 的主入口是交互式 CLI（TUI）与一次性非交互模式。但越来越多的场景需要**编程式驱动 agent**：CI/CD 流水线里跑代码修复、上层应用把 qwen 当作一个「会用工具的模型」嵌入、批处理多个仓库、或在远端把 agent 当作长生命周期服务对接。这正是 issue **#3010** 提出 Python SDK 的初衷。

多条独立但互补的诉求催生了几套 SDK surface：

1. **本地子进程式（Python SDK，#3010 / #3494）**：调用方在本机拉起一个 `qwen` CLI 子进程，通过 `stdin/stdout` 上的 **stream-json** 协议双向通信。它不引入新的运行时——CLI 已有的非交互控制协议（control request/response、`can_use_tool` 权限回调）被原样复用，SDK 只是这套协议的 Python 客户端。优点是零额外部署、与本机 CLI 行为一致；适合脚本、CI、本地自动化。

2. **远程守护进程式（TS daemon SDK，#4226 / #4360）**：调用方通过 HTTP + SSE 连接一个常驻的 `qwen serve` 守护进程（见 daemon/serve 技术方案）。一个 daemon 绑定一个 workspace，多个客户端（Web UI、IDE、TUI、第三方适配器）可同时 attach 到同一会话，共享 MCP 连接池、跨客户端权限协商、断线重连续传事件。#8002 还把 workspace text file read 的 `cursor`、`hasMore` 与 `nextCursor` 暴露为 additive 字段；#8572 已合入后让 REST SSE transport 学习 accepted stream id，并向 daemon 报告可解释的 reconnect reason 和 previous stream lineage；#8691 已合入，让 load/resume restore 根据 server budget 派生客户端 timeout。#8743 的 selective restore 目前是 daemon 内部 projection 设计，不要求 SDK 发送新字段；#8939 已合入，在 TS daemon client/types 上暴露 restore epoch 与 partial replay diagnostics，服务 WebUI same-session refresh fail-closed 校验。适合「agent 即服务」的远程、多端、协作场景。

3. **Java daemon transport alpha（#7463/#7603）**：在既有 `com.alibaba:qwencode-sdk` artifact 中新增 Java 11 HTTP/SSE daemon transport，面向 JVM 应用提供 admission watermark、resumable SSE、typed/raw events、permission response、prompt terminal correlation、bounded promptText、resource cleanup 和 fail-closed exception taxonomy。#7603 已补齐 Java 对 #7458 event epoch、SSE/JSON malformed path、terminal-before-202 与 teardown ordering 的消费边界。

这些线**协议不同、不可互换**：Python SDK 说的是 stream-json（stdio）；TS/Java daemon SDK 说的是 HTTP admission + SSE event stream。`DaemonClient` 在文档里被明确定位为 `ProcessTransport` 的「兄弟」而非替代（见 `DaemonClient.ts` 头部注释）。本方案分别详解它们，并在第 6 节描述支撑 Python SDK 上架 PyPI 的发布工具链。

---

## 2. 整体架构

这些 SDK 共享「把 agent 当作可编程对象」的目标，但落在不同的进程边界与协议上。

```mermaid
flowchart TB
    subgraph PY["Python SDK (packages/sdk-python)  ── 本地子进程线"]
        direction TB
        APP1["调用方代码<br/>async query() / query_sync()"]
        Q["Query (query.py)<br/>异步迭代器 + 控制协议路由"]
        SQ["SyncQuery (sync_query.py)<br/>后台线程跑 asyncio loop"]
        PT["ProcessTransport (transport.py)<br/>asyncio.create_subprocess_exec"]
        APP1 -->|"str / AsyncIterable[SDKUserMessage]"| Q
        APP1 -.->|同步入口| SQ -->|run_coroutine_threadsafe| Q
        Q --> PT
    end

    CLI["qwen CLI 子进程<br/>--input-format stream-json<br/>--output-format stream-json --channel=SDK"]
    PT <-->|"stdin/stdout: JSON Lines<br/>(SDKMessage + control_request/response)"| CLI

    subgraph TS["TS daemon SDK (packages/sdk-typescript/src/daemon) ── 远程守护进程线"]
        direction TB
        APP2["调用方 / Web UI / IDE 适配器"]
        DSC["DaemonSessionClient.ts<br/>会话作用域包装 + SSE 续传状态"]
        DC["DaemonClient.ts<br/>HTTP 客户端 (fetchWithTimeout)"]
        EV["events.ts<br/>asKnownDaemonEvent + reduceDaemonSessionEvent"]
        NM["ui/normalizer.ts<br/>serverTimestamp / provenance 消费"]
        APP2 --> DSC --> DC
        APP2 -->|订阅事件| EV
        EV --> NM
    end

    DAEMON["qwen serve 守护进程<br/>(HTTP + SSE, primary legacy + multi-workspace runtimes)"]
    DC <-->|"HTTP: POST /session, /prompt, ..."| DAEMON
    DC <==>|"SSE: GET /session/:id/events<br/>(DaemonEvent 帧流)"| DAEMON

    style PY fill:#eef7ff,stroke:#3b82f6
    style TS fill:#f0fff4,stroke:#22c55e
```

关键区分点：

| 维度 | Python SDK | TS daemon SDK | Java daemon SDK alpha |
| --- | --- | --- | --- |
| 进程边界 | 本机 fork 一个 CLI 子进程 | 通过网络连远端常驻 daemon | 通过网络连远端常驻 daemon |
| 传输协议 | stdio 上的 stream-json（JSON Lines） | HTTP（请求/响应）+ SSE（事件流） | HTTP admission + resumable SSE |
| 入口符号 | `query()` / `query_sync()` | `DaemonClient` / `DaemonSessionClient` | `DaemonClient` / `DaemonSessionClient` / `DaemonSession` |
| 多客户端 | 否（1 调用方 = 1 子进程） | 是（多端 attach 同一会话） | 是（daemon thread-scoped session） |
| 包名/版本 | PyPI `qwen-code-sdk` (`pyproject.toml`) | npm `@qwen-code/sdk` (`package.json` v0.1.8) | Maven `com.alibaba:qwencode-sdk`，#7463 准备 `0.1.0-alpha` |
| 权限模型 | `can_use_tool` 异步回调（拉模式） | SSE `permission_request` 事件 + `respondToPermission`（推模式 + 投票） | typed events + permission response API |

> 注：TS SDK 包内也有一套子进程式 `query()`（`packages/sdk-typescript/src/query/createQuery.ts`），与 Python SDK 同构；但本方案第 4 节聚焦其 **daemon** 部分，因为那是 TS 侧独有、与 Python SDK 形成对照的能力。

---

## 3. Python SDK 详解

包结构（`packages/sdk-python/src/qwen_code_sdk/`）：`query.py`（异步核心）、`sync_query.py`（同步包装）、`transport.py`（子进程传输）、`types.py`（类型与选项解析）、`protocol.py`（协议消息 + TypeGuard）、`validation.py`（选项校验）、`errors.py`（错误分层）、`json_lines.py`（JSON Lines 序列化）、`__init__.py`（公共导出）。

### 3.1 async `query()` 与 sync `query_sync()`

**异步入口** `query()`（`query.py:589`）是一个工厂函数：归一化选项 → 校验 → 计算 `session_id` → 构造 `ProcessTransport` 与 `Query`，返回一个 `Query` 对象。`Query`（`query.py:54`）本身是一个**异步迭代器**（实现 `__aiter__`/`__anext__`，`query.py:559`），也是异步上下文管理器（`__aenter__`/`__aexit__` 自动 `close()`）。典型用法：

```python
async for message in query("修复 README 里的拼写错误", options):
    ...   # message: SDKMessage 联合体
```

`Query` 采用**惰性启动**：`_ensure_started()`（`query.py:87`）在首次迭代/首次控制调用时才拉起子进程，并启动三个后台 task：
- `_message_router()`（`query.py:141`）——从传输读取消息、分发，结束时投递终止哨兵 `_DONE`；
- `_initialize()`（`query.py:110`）——发送 `initialize` 控制请求完成握手；
- 输入 task——单轮 prompt 走 `_send_single_turn_prompt()`（`query.py:117`），流式 prompt 走 `stream_input()`（`query.py:439`）。

消息经 `asyncio.Queue`（`_message_queue`）解耦：router 投递 `SDKMessage`/异常/`_DONE`，`__anext__` 消费。出现 `result` 消息时（单轮模式）会主动 `end_input()` 关闭 stdin（`query.py:174-178`）。

**会话 id 策略**（`query.py:600`）：`resume`/`session_id` 优先；否则在非 `continue_session` 时生成一个 `uuid4()`。运行中若收到带 `session_id` 的消息且当前未锁定，会回填并锁定（`_maybe_update_session_id`，`query.py:190`）。

**同步入口** `query_sync()`（`__init__.py:57`）返回 `SyncQuery`（`sync_query.py:20`）。其实现要点：在构造时新建一个独立的 `asyncio` 事件循环并在**守护线程**里 `run_forever()`（`sync_query.py:34-40, 57`），通过 `asyncio.run_coroutine_threadsafe` 把异步 `Query` 的迭代桥接成线程安全的 `queue.Queue`（`_consume()`，`sync_query.py:70`）。`SyncQuery` 实现普通的 `__iter__`/`__next__`，对调用方完全是同步的；同步控制方法（`interrupt`/`set_model`/`set_permission_mode`/`supported_commands`/`mcp_server_status`）都通过 `run_coroutine_threadsafe(...).result(timeout=control_request_timeout + 5s)` 转发到后台循环。`close()`（`sync_query.py:152`）有专门的顺序：先关 `Query`，再等 `_consume()` 投出 `_STOP`（避免阻塞在 `queue.get()` 的消费者死锁），最后停循环、join 线程。`__del__`（`sync_query.py:196`）在未显式关闭时发 `ResourceWarning` 并兜底清理。

### 3.2 `ProcessTransport` 与 `build_cli_arguments`

`ProcessTransport`（`transport.py:47`）封装子进程生命周期：

- `prepare_spawn_info()`（`transport.py:26`）解析可执行文件——纯命令名直接用（默认 `qwen`）；`.py` 用 `sys.executable` 跑；`.js/.mjs/.cjs` 用 `node` 跑；其余按绝对路径执行。这让 SDK 既能对接已安装的 `qwen`，也能对接仓库里的 `dist/cli.js`（发布流水线 smoke 测试正是这么用的）。
- `start()`（`transport.py:64`）用 `asyncio.create_subprocess_exec` 拉起进程，`stdin/stdout` 接 PIPE；`stderr` 仅在 `debug` 或传了 `stderr` 回调时接 PIPE（否则 `DEVNULL`），并由 `_forward_stderr()`（`transport.py:91`）逐行转发。环境变量是 `{**os.environ, **options.env}` 合并。
- `read_messages()`（`transport.py:131`）是异步生成器：逐行读 stdout、`strip` 后用 `parse_json_line` 解析，**JSON 解析失败的行静默跳过**（容忍 CLI 偶发的非协议输出），EOF 时 `_finalize_exit()` 检查退出码（非 0 → `ProcessExitError`）。
- 写侧 `write()`/`drain()`/`end_input()`/`close()` 管理 stdin 与优雅退出（`close()` 先 `terminate()`，5s 超时再 `kill()`，`transport.py:186-193`）。

`build_cli_arguments(options)`（`transport.py:197`）是 Python 选项到 CLI flag 的唯一映射点，固定头部为：

```
--input-format stream-json --output-format stream-json --channel=SDK
```

`--channel=SDK` 标识这是 SDK 发起的会话（用于 CLI 侧遥测/行为区分）。随后按需追加：`--model`、`--system-prompt`/`--append-system-prompt`、`--approval-mode <permission_mode>`、`--max-session-turns`、`--core-tools`/`--exclude-tools`/`--allowed-tools`（逗号拼接）、`--auth-type`、`--include-partial-messages`，以及会话续接三选一：`--resume <id>` / `--continue` / `--session-id <id>`（`transport.py:236-241`）。

### 3.3 控制协议与权限回调（`can_use_tool`）

SDK 与 CLI 之间除了普通的 `SDKMessage`，还有一条**控制信道**（control request/response），双向复用同一 stdio。

**SDK → CLI（出站请求）**：`_send_control_request(subtype, data)`（`query.py:355`）生成 `uuid4` 作为 `request_id`，登记一个带超时的 `_PendingControlRequest`，写出 `{"type":"control_request","request_id":...,"request":{"subtype":...}}`，返回一个 `Future`。除 `initialize` 外都会先 `await _wait_initialized()` 等握手完成。超时由 `loop.call_later(timeout.control_request, ...)` 触发，抛 `ControlRequestTimeoutError`。对外暴露的控制方法（均先 `_ensure_started()`）：`interrupt()`、`set_permission_mode(mode)`、`set_model(model)`、`supported_commands()`、`mcp_server_status()`（`query.py:465-483`）。

**CLI → SDK（入站请求）**：`_route_message` 收到 `control_request` 时起一个后台 task 处理（`_start_incoming_control_request`，`query.py:199`）。`_handle_control_request`（`query.py:219`）按 `subtype` 分派：
- `can_use_tool` → 走权限回调（下述）；
- `mcp_message` → 抛 `RuntimeError("mcp_message is unsupported in python sdk v1")`；
- 其它未知子类型 → 抛 `RuntimeError`。
处理完用 `_send_control_response`（`query.py:406`）回 success/error。

**权限回调** `_handle_permission_request`（`query.py:254`）是 SDK 的核心扩展点。当 CLI 想执行一个需要批准的工具时，发来 `can_use_tool` 请求，SDK 调用用户提供的 `options.can_use_tool` 协程：

```python
CanUseTool = Callable[[str, dict, CanUseToolContext], Awaitable[PermissionResult]]
```

- 若**未提供** `can_use_tool`，默认 `{"behavior":"deny","message":"Denied"}`（安全默认拒绝，`query.py:264`）。
- 回调在 `asyncio.wait_for(timeout=timeout.can_use_tool)` 下执行；超时/取消/异常都归一为 deny（带说明消息，`query.py:278-294`），保证 CLI 侧永远拿到响应而不会挂死。
- 结果按 `behavior` 整形：`allow` 回 `{"behavior":"allow","updatedInput":...}`（允许改写工具入参）；`deny` 回 `{"behavior":"deny","message":...,(可选)"interrupt":...}`（`query.py:296-312`）。
- `CanUseToolContext`（`types.py:49`）携带 `cancel_event`、`suggestions`（权限建议）、`blocked_path`，供回调做更细的决策。

**取消语义**：CLI 可发 `control_cancel_request`，`_handle_control_cancel_request`（`query.py:336`）会同时取消「在途的出站请求」（置 `AbortError`）和「正在处理的入站请求」（设 `cancel_event` 并 cancel task）。

### 3.4 类型与校验（`types.py` / `validation.py`）

**双形态选项**：`QueryOptions`（`types.py:119`，dataclass）是规范内部表示；`QueryOptionsDict`（`types.py:95`，`TypedDict, total=False`）是给调用方的友好字面量形态。`query()` 接受 `QueryOptions | QueryOptionsDict | Mapping | None`，统一经 `QueryOptions.from_mapping()`（`types.py:143`）解析。解析阶段做**严格逐字段类型检查**（`_as_optional_str`/`_int`/`_bool`/`_str_list`/`_str_dict`/`_nested_dict`，`types.py:189+`），类型不符立刻抛 `TypeError`，避免错误的入参悄悄漏到 CLI。

`can_use_tool`/`stderr` 回调在解析期就做签名校验（`_validate_can_use_tool_callable`，`types.py:231`）：必须是协程函数、且能接受恰好 3 个（resp. 1 个）位置参数（`_supports_argument_count`，`types.py:260`，兼容 `*args`）。

**枚举类型别名**：`PermissionMode = Literal["default","plan","auto-edit","yolo"]`、`AuthType = Literal["openai","anthropic","qwen-oauth","gemini","vertex-ai"]`（`types.py:18`）。`TimeoutOptions`（`types.py:69`）三项默认 60s：`can_use_tool` / `control_request` / `stream_close`。

**语义校验** `validate_query_options()`（`validation.py:19`）在 `from_mapping` 之后运行，覆盖跨字段约束：
- `permission_mode` / `auth_type` 必须在白名单内；
- `resume` 与 `continue_session` 互斥；`session_id` 不能与 `resume`/`continue_session` 并用（`validation.py:38-50`）；
- `session_id`/`resume` 必须是合法 **RFC 4122 UUID**（`validate_session_id`，`validation.py:83`）；
- `max_session_turns >= -1`；`path_to_qwen_executable` 非空白；
- **`mcp_servers` 在 v1 直接拒绝**（`validation.py:67`，抛 `ValidationError` 提示用 TS SDK）——这是 Python SDK v1 的明确范围边界。

### 3.5 错误分层（`errors.py`）

错误以 `QwenSDKError`（`errors.py:6`）为基类，便于调用方一处 `except`：

| 异常 | 触发场景 |
| --- | --- |
| `QwenSDKError` | 所有 SDK 错误基类 |
| `ValidationError` | 选项非法（来自 `validation.py`） |
| `AbortError` | 操作被调用方/传输中止（如控制请求被取消） |
| `ProcessExitError` | CLI 子进程非 0 退出（携带 `exit_code`，`errors.py:18`） |
| `ControlRequestTimeoutError` | 控制请求等待响应超时 |

`_finish_with_error()`（`query.py:547`）是错误终结路径：标记关闭、failing 所有在途控制请求、取消入站请求、关闭传输，并把异常投进消息队列让 `__anext__` 抛出——保证迭代器消费者一定能感知失败。

### 3.6 真实 smoke（`smoke_real.py`，无 mock）

`packages/sdk-python/scripts/smoke_real.py` 是面向维护者的**真端到端**验证脚本，刻意不使用任何 test double（`smoke_real.py:2-3`）。它直接 `import qwen_code_sdk` 并对真实 `qwen` CLI + 真实模型跑三个阶段：

1. **async 单轮**（`run_async_single`，`smoke_real.py:151`）：`query("Reply exactly with SDK_REAL_ASYNC_OK")`，校验 assistant 文本与 result 文本都含 token。
2. **async 控制**（`run_async_controls`，`smoke_real.py:181`）：用一个受 `asyncio.Event` 门控的流式 prompt，先后调用 `supported_commands()`、`set_permission_mode("plan"/"yolo")`、可选 `set_model()`，再放行 prompt 并验证收到 system/result 消息。
3. **sync**（`run_sync_with_timeout`，`smoke_real.py:271`）：在工作线程里跑 `query_sync(...)` 并带超时兜底。

入口 `main()`（`smoke_real.py:327`）先 `check_qwen_cli_available()` 预检 `--version`，每个阶段用 `run_stage(asyncio.wait_for(...))` 加超时，最终输出结构化 JSON（`ok`/`stage`/各阶段结果）。仓库通过 `npm run smoke:sdk:python` 调用它；CI 在发布流水线里用 `dist/cli.js` 作为被测 CLI（见第 6 节）。该脚本还硬性要求 Python ≥ 3.10（`smoke_real.py:12-23`）。

> 注意：smoke 覆盖了 `supported_commands` 控制路径，但**未**调用 `mcp_server_status()`——后者的端到端核验缺口见第 8 节。

---

## 4. TS daemon SDK 详解

目录 `packages/sdk-typescript/src/daemon/`：`DaemonClient.ts`（HTTP 客户端）、`DaemonSessionClient.ts`（会话作用域包装）、`events.ts`（类型化事件 schema + 归一/reducer）、`types.ts`（wire 类型）、`sse.ts`（SSE 解析）、`DaemonAuthFlow.ts`（设备码登录助手）、`ui/normalizer.ts`（UI 事件归一）。包名 `@qwen-code/sdk`。

### 4.1 `DaemonClient`：HTTP 客户端

`DaemonClient`（`DaemonClient.ts:283`）是对 daemon HTTP 路由的薄封装，定位为「`ProcessTransport` 的兄弟」（头部注释）。要点：

- **构造与鉴权**：`DaemonClientOptions`（`DaemonClient.ts:75`）含 `baseUrl`、`token`、可注入 `fetch`、`fetchTimeoutMs`（默认 30s）。`baseUrl` 末尾斜杠用手写循环 `stripTrailingSlashes` 去除（规避 CodeQL ReDoS 误报，`DaemonClient.ts:132`）。token 缺省时回退读环境变量 `QWEN_SERVER_TOKEN`（`readTokenFromEnv`，`DaemonClient.ts:164`），且做了浏览器安全（`globalThis.process` 间接访问）、trim、空串视为未设三重防御——这是为了让 SDK 能被 `@qwen-code/webui` 直接 import。
- **超时模型** `fetchWithTimeout`（`DaemonClient.ts:334`）：短命方法套 `fetchTimeoutMs`，且把 body 读取也纳入计时窗口（避免代理 mid-body 卡死）；`prompt()` 与 SSE 订阅**绕过**该超时（模型+工具回合可达数分钟），靠 `AbortSignal` 取消。`restartMcpServer`/runtime MCP 增删用更宽的 `MCP_RESTART_DEFAULT_TIMEOUT_MS = MCP_RESTART_SERVER_DEADLINE_MS + MCP_RESTART_CLIENT_HEADROOM_MS`（300s + 30s = 330s），两个常量从 `@qwen-code/acp-bridge/mcpTimeouts` 共享导入（#4658），bridge 侧的 race deadline 也引用同一 `MCP_RESTART_SERVER_DEADLINE_MS`，消除了之前 SDK 硬编码 `330_000` / bridge 硬编码 `300_000` 的文档级耦合（`DaemonClient.ts:107-110`）。多信号用 `composeAbortSignals`（`AbortSignal.any` + polyfill，`DaemonClient.ts:2002`）合并。
- **错误模型** `DaemonHttpError`（`DaemonClient.ts:185`）：所有非 2xx 抛出，携带 `status` 与 `body`（先 `text()` 再尝试 JSON.parse，避免流被消费两次），让调用方按标准语义分支（404 缺会话 / 401 token / 400 入参 / 500 agent 失败）。
- **路由覆盖**（节选）：lifecycle/discovery（`health`/`capabilities`）、workspace 只读（`workspaceMcp`/`workspaceSkills`/`workspaceProviders`/`workspaceTools`/`workspaceEnv`/`workspacePreflight`）、workspace 文件读写（`readWorkspaceFile`/`writeWorkspaceFile`/`editWorkspaceFile`/`fileStat`/`dirList`/`glob`）、workspace memory（`workspaceMemory`/`writeWorkspaceMemory`）、workspace agents CRUD、会话（`createOrAttachSession`/`listWorkspaceSessions`/`loadSession`/`resumeSession`/`closeSession`）、prompt（`prompt`/`promptNonBlocking`）、事件订阅（`subscribeEvents`）、权限（`respondToPermission`/`respondToSessionPermission`）、auth 设备码（`startDeviceFlow`/`getDeviceFlow`/`cancelDeviceFlow`/`getAuthStatus`，懒构造的 `auth` 访问器返回 `DaemonAuthFlow`）。
- **能力门控约定**：大量方法的 JSDoc 要求调用前先 `caps.features.includes('<tag>')` 预检（如 `workspace_memory`/`session_recap`/`prompt_absolute_deadline`），老 daemon 缺失能力时返回 404。`requireWorkspaceCwd(caps)`（`types.ts`）在需要非空 `workspaceCwd` 时抛 `DaemonCapabilityMissingError` 而非让调用点踩 undefined。
- **阻塞 vs 非阻塞 prompt**：`prompt()`（`DaemonClient.ts:1405`）兼容旧版 200 直返与新版 202 + SSE。202 时它**临时**开一条 SSE 订阅等匹配 `promptId` 的 `turn_complete`/`turn_error`（`_awaitTurnComplete` + `matchTurnEvent`，`DaemonClient.ts:1474, 2054`）。#7400 后 daemon bridge 对每个 202 accepted `promptId` 提供 exactly-once formal terminal：正常完成、queued removal、deadline、close/kill/crash/shutdown 都会走 `turn_complete` 或 `turn_error`，因此 SDK 不需要自行猜测这些失败路径。已维护长连 SSE 的调用方应改用 `promptNonBlocking()`（`DaemonClient.ts:1450`，只返回 `{promptId,lastEventId}`）以避免多开一条连接。
- **SSE 订阅** `subscribeEvents`（`DaemonClient.ts:1564`）：仅对**连接阶段**（请求→收到响应头）套 `fetchTimeoutMs`，body 流本身长寿不计时；校验 `content-type` 必须含 `text/event-stream`（防代理把 SSE 替换成 JSON/HTML 导致「静默零事件」）；用 `Last-Event-ID` 头实现断点续传，可选 `?maxQueued=N`；最终 `yield* parseSseStream(res.body, signal)` 产出 `DaemonEvent` 帧。#7269 修复 REST SSE request cleanup：每条订阅登记 request-local `AbortController`，iterator early return/consumer throw/stream error/connect error/dispose 都会 abort 底层 fetch 并 cancel body stream，防 EventBus subscriber 与 pending read 泄漏。#8572 merged diff 额外发送 `X-Qwen-Client-Id`、`connectReason`、`previousStreamId`，并从 `X-Qwen-SSE-Stream-Id` response header 学习 daemon accepted stream id；这些字段仅用于诊断，旧 daemon 或剥离 header 时继续按原 cursor 工作。

### 4.2 workspace file read cursor fields（#8002）

#8002 扩展 `DaemonClient.readWorkspaceFile()` 与 `WorkspaceDaemonClient.readFile()` 的请求/响应类型。请求可带 opaque `cursor`，并要求调用方不要同时传 `line`；响应可包含 `hasMore` 与 `nextCursor`。客户端应先 gate `workspace_file_read_cursor` capability，再展示“下一页”按钮或自动继续读取。

这些字段只是 HTTP `/file` 的 additive protocol mirror：cursor 绑定服务端 snapshot/descriptor，不能被当成长期 bookmark；遇到 `hash_mismatch` 应提示文件已替换或截断并重新从 `line` 读取。旧 daemon 不返回这些字段时，SDK 保持原有一次性 line-window 行为。

### 4.3 `DaemonSessionClient`：会话作用域包装

`DaemonSessionClient`（`DaemonSessionClient.ts:64`）把「每个方法都要传 `sessionId`」的 `DaemonClient` 收敛为「绑定一个会话」的适配器层，面向 TUI/IDE/Web/channel 后端。它**刻意不解释事件负载**——类型化 reducer 属于 schema 层（其 docstring 明确指向 `events.ts` 的 `asKnownDaemonEvent`/`reduceDaemonSessionEvent`，这是 #4226 修正的指引）。要点：

- **三种入口**：`createOrAttach`/`load`/`resume`（静态工厂，`DaemonSessionClient.ts:90/130/166`）。它们会按窗口需要把首个订阅的 `lastEventId` 播种为 `0`（从 daemon replay ring 头部回放），以免会话创建/恢复期间产生的事件（如 MCP 预热的 `mcp_budget_warning`、`available_commands_update`）落在 ring 里却早于首次 `events()` 而丢失。
- **SSE 续传状态**：内部维护 `lastSeenEventId`，每收到带 `id` 的事件就 `Math.max` 更新（`iterateEvents`，`DaemonSessionClient.ts`）。`events()`（`DaemonSessionClient.ts`）默认 `resume:true`，自动用上次游标续传；`setLastEventId`/`lastEventId` 暴露给需要持久化游标的适配器。`subscribeEvents` 是 `events` 的 `@deprecated` 别名。
- **event epoch（#7458/#7619）**：daemon 提供 `eventEpoch` 后，TS SDK 会从 create/load/resume response、non-blocking prompt 202 envelope 和 SSE response header 学习 epoch，把它与 `lastSeenEventId` 一起保存；后续 reconnect 在 `Last-Event-ID` 旁回传 epoch，daemon 若发现 epoch mismatch 会强制 `state_resync_required{detail:'epoch_mismatch'}`。旧 daemon 不下发 epoch 时，SDK 自动回落到既有 numeric heuristic。#7619 进一步把 SDK 注释修正为显式 `detail` 字段，避免消费者误解为任意 index signature。
- **REST stream lineage（#8572 merged）**：`DaemonSessionClient` 维护 `lastAcceptedRestStreamId` 和 `hasAcceptedRestStream`；REST 订阅默认首连 `initial`、后续 `resume`，WebUI 等调用方可传白名单 `sseConnectReason`。SDK 会在运行时删除 untyped caller 传入的 `clientId`、`previousSseStreamId` 和 `onSseStreamAccepted`，避免外部覆盖 session-owned stream identity。
- **单订阅保护**：`openEventSubscription` 用 `acquire`/`release` 闸保证同一会话同时只有一条活跃订阅（否则抛错提示复用现有 generator）。
- **prompt 关联**：当已有活跃订阅时，`prompt()` 走 `promptNonBlocking` 并把 `promptId` 登记到 `_pendingPrompts`，由订阅循环里的 `_dispatchTurnEvent` 用 `matchTurnEvent` 完成 resolve/reject（复用 `DaemonClient` 的同一匹配逻辑），从而**不额外开 SSE 连接**。`AbortSignal` 触发时会 `cancel()` 会话并 reject；daemon-side terminal latch 会把并发 cancel/remove/deadline/teardown 竞态折叠成一个 terminal。
- 其余方法（`setModel`/`recap`/`shellCommand`/`context`/`contextUsage`/`supportedCommands`/`tasks`/`respondToPermission`/`heartbeat`/`updateMetadata`/`close`）都是绑定 `sessionId`+`clientId` 的转发。

#### 4.3.1 standalone session lifecycle（#10179 merged / #10294 merged）

#10179 已在 daemon 合入 `standalone_sessions_v1` 与 `/standalone/sessions` lifecycle route。#10294 已给 TypeScript SDK 增加 capability-gated create/list/page/get/load/resume/repair-directory/rename/export/archive/unarchive/delete，以及严格的 response runtime validators；SDK request 不接受 `cwd`/`workspaceCwd`，避免跨到普通 workspace restore。

create 在 dispatch 前使用 caller UUID；未提供时优先调用 `globalThis.crypto.randomUUID()`。#11812 已补普通 HTTP 非回环页面的兼容路径：当 native API 缺失但 `crypto.getRandomValues()` 可用时，用16个安全随机字节设置UUID v4 version/variant位并格式化为小写ID；不使用`Math.random()`。outcome-unknown response、transport failure、timeout 或 malformed success 后仍只按唯一一次 create 的该 UUID 做一次 exact lookup，返回 existing/creating/not-found/unavailable recovery context 并抛 `DaemonStandaloneCreationOutcomeUnknownError`，不自动重试 create。显式 caller ID 不访问 browser crypto；`DaemonSessionClient` 保存显式 `standalone` 或 `workspace` restore strategy，断线重附着不会 fallback primary。

### 4.4 Java daemon transport alpha（#7463 / #7603）

#7463 在 `packages/sdk-java/qwencode` 现有 Maven artifact 中新增 Java 11 daemon transport，而不是新建第二个 artifact。它的目标是把 HTTP admission、SSE reconnect、event cursor、terminal correlation、permission/cancel、lifecycle cleanup 和 failure taxonomy 做成可复用客户端，而不是让每个 JVM 应用手写 daemon protocol。

主要类型：

- `DaemonClient`: daemon HTTP client，负责 create/load/resume、prompt admission、capabilities、permission response、cancel、heartbeat、close/detach 等路由。
- `DaemonSessionClient`: 绑定一个 session/clientId，维护 SSE cursor 和 prompt pending map。
- `DaemonEvent` / `PromptTerminal` / `PromptAcceptance` / `PromptTextResult`: typed event、admission 和 terminal result。
- `SseReader`: strict SSE parser，校验 UTF-8、JSON、frame shape、event id gap 与 compressed stream。
- `DaemonHttpException`、`PromptAdmissionUnknownException`、`PromptOutcomeIndeterminateException`、`MutationOutcomeUnknownException`、`DetachOutcomeUnknownException` 等 exception 类型：把“无法证明成功”的路径 fail closed。

传输策略是 **non-retried POST admission + resumable SSE**。prompt admission 成功后，从 daemon 返回的 watermark 开始订阅 SSE；客户端发送 `Accept-Encoding: identity`，用 `Last-Event-ID` 续传，只在 observer 成功处理事件后推进 cursor，并对 replayed events 去重。`promptText()` 只是 bounded convenience API，底层仍依赖 typed terminal；如果 terminal 缺失、事件 gap、压缩流、observer failure 或 mutation response 丢失，API 不返回部分成功。

该 PR 还补 daemon/ACP contract，使 Java client 可以依赖“每个 admitted prompt 有一个 correlated terminal、deadline 覆盖 queue+execution、queued/running cancel 可区分、teardown terminal 先于 session failure、close/detach/destroy 资源有界”。这些能力与 #7386/#7400/#7453 的 daemon 可靠性工作直接相关。

#7603 在此基础上消费 #7458 的 restart-safe cursor。`PromptAcceptance` 保存 optional `eventEpoch`，Java client 在初始 SSE request 和 reconnect 上发送 `X-Qwen-Event-Epoch`，并从 validated SSE response 学习 epoch；response epoch mismatch 会在消费事件前 fail closed。该 follow-up 还收紧 truncated JSON、null data、SSE gap、terminal-before-202 buffering 和 teardown ordering，并通过 `scripts/run-java-daemon-sdk-e2e.ts` 扩展 real daemon E2E。

### 4.5 协议补全的 SDK 消费（#4360：serverTimestamp / provenance / errorKind / state_resync_required）


- **`serverTimestamp`**（daemon 权威时间戳）：daemon 在 `formatSseFrame` 写帧边界 stamp 到 `_meta.serverTimestamp`（保留既有 `_meta` 键）。SDK 的 `ui/normalizer.ts:extractServerTimestamp`（`normalizer.ts:350`）按**三处候选顺序**读取并容忍缺失：① 顶层 `event.serverTimestamp` ② `event._meta.serverTimestamp`（Anthropic 约定）③ `event.data._meta.serverTimestamp`（sessionUpdate 嵌套位置），均非有限数则 `undefined`。这种「读 daemon 最终落在哪就读哪」的设计使 SDK 无需与 daemon 协调发版即可消费。
- **`provenance`**（工具来源）：daemon 的 `ToolCallEmitter.resolveToolProvenance` 在 emitStart/Result/Error 都 stamp `{provenance:'builtin'|'mcp'|'subagent', serverId?}`（让重连客户端能从任一 update 重建来源）。SDK 在 `normalizer.ts:extractToolProvenance`（`normalizer.ts:597`）消费：优先显式 `provenance` 字段，否则用 `mcp__<server>__<tool>` 命名启发式回退，真未知时 UI 默认 `'unknown'`。
- **`errorKind`**（结构化错误分类）：`stream_error` 帧通过 daemon 的 `mapDomainErrorToErrorKind` stamp。SDK 侧 `DaemonStreamErrorData.errorKind`（`events.ts:268`）类型为 `DaemonErrorKind | (string & {})`——`DaemonErrorKind` 是闭集 taxonomy（`types.ts:DAEMON_ERROR_KINDS`，含 `missing_binary`/`blocked_egress`/`auth_env_error`/`init_timeout`/`protocol_error`/`missing_file`/`parse_error`/`budget_exhausted`，并由 #4514 追加 `prompt_deadline_exceeded`/`writer_idle_timeout` 等），`(string & {})` 加宽保留对未来新种类的前向兼容与 IDE 自动补全。UI 据此做类型化重试/补救（`init_timeout` 重试 vs `missing_binary` 提示安装）而非正则匹配错误字符串。
- **`state_resync_required`**（SSE 续传 gap 检测）：daemon 的 `eventBus.subscribe()` 回放路径发现 `earliest > lastEventId + 1`（ring 已驱逐了客户端缺失的区间）时，force-push 一个**无 `id` 的合成 resync 帧** `{type:'state_resync_required', data:{reason:'ring_evicted', lastDeliveredId, earliestAvailableId}}`。#7458 已在 `eventEpoch` mismatch 时使用 `detail:'epoch_mismatch'` 表达 daemon restart stale cursor；#7622 在 replay byte budget 超限时使用 `reason:'replay_budget_exceeded'`。SDK reducer 收到后置 `awaitingResync = true`（`events.ts` 的 `state_resync_required` case），随后**自动跳过所有非终止 delta 事件**（仍推进 `lastEventId`），仅放行 `RESYNC_PASSTHROUGH_TYPES`（`events.ts:1117`：`state_resync_required` 自身 + `session_died`/`session_closed`/`client_evicted`/`stream_error` 终止帧）。消费方恢复契约：检测到 `awaitingResync` 后调用 `loadSession` 取 daemon 权威快照，再用 `createDaemonSessionViewState({...})` 重建视图态（新实例隐式清零该标志）。daemon 在合成帧后**继续回放**而非断流（网络友好，SDK 可后续算 diff）。

---

## 5. 关键流程（时序图 / 调用链）

### 5.1 Python `query()` → 拉起 CLI → 流式消息 → 权限回调往返 → 结束

```mermaid
sequenceDiagram
    autonumber
    participant App as 调用方
    participant Q as Query (query.py)
    participant PT as ProcessTransport
    participant CLI as qwen CLI 子进程

    App->>Q: query(prompt, options)
    Note over Q: validate_query_options + 计算 session_id
    App->>Q: async for message in q (首次)
    Q->>Q: _ensure_started()
    Q->>PT: start()
    PT->>CLI: spawn (build_cli_arguments:<br/>--input-format/--output-format stream-json --channel=SDK ...)
    Q->>CLI: control_request {subtype:"initialize"}
    CLI-->>Q: control_response {success}
    Q->>CLI: SDKUserMessage (单轮 prompt)
    loop 流式输出
        CLI-->>Q: assistant / stream_event / system 消息
        Q-->>App: yield SDKMessage
    end
    rect rgb(255,245,230)
        Note over CLI,Q: 工具需批准
        CLI->>Q: control_request {subtype:"can_use_tool", tool_name, input}
        Q->>App: await can_use_tool(name, input, ctx)
        App-->>Q: PermissionResult (allow / deny)
        Q->>CLI: control_response {behavior:"allow", updatedInput}
    end
    CLI-->>Q: result 消息 (subtype: success)
    Q->>PT: end_input() (单轮关闭 stdin)
    Q-->>App: yield result
    CLI-->>PT: EOF (退出码 0)
    Q-->>App: StopAsyncIteration (投递 _DONE)
    App->>Q: await q.close() / async with 退出
```

### 5.2 发布流水线：get-release-version → PyPI Trusted Publishing → tag

```mermaid
sequenceDiagram
    autonumber
    participant Op as 维护者 (workflow_dispatch)
    participant WF as release-sdk-python.yml
    participant GRV as get-release-version.js
    participant PyPI as PyPI (releases JSON)
    participant Git as git tags / GH releases
    participant Smoke as smoke_real.py
    participant Pub as pypa/gh-action-pypi-publish

    Op->>WF: 触发 (type=stable/preview/nightly, dry_run)
    Note over WF: 校验 ref==main, 输入合法性
    WF->>GRV: node get-release-version.js --type=...
    GRV->>PyPI: fetch /pypi/qwen-code-sdk/json (30s 超时)
    GRV->>Git: git tag -l / gh release view (冲突检测)
    GRV-->>WF: {releaseTag, releaseVersion(PEP440), packageVersion, previousReleaseTag, resumeExistingRelease}
    WF->>WF: 改写 pyproject.toml version (本地)
    WF->>WF: ruff / mypy / pytest 质量门
    WF->>Smoke: python smoke_real.py --qwen dist/cli.js --json-only
    Smoke-->>WF: {ok:true}
    alt dry_run == false
        WF->>Pub: 上传 dist/ (OIDC id-token, 无长期密钥)
        Pub->>PyPI: Trusted Publishing 发布 qwen-code-sdk
        WF->>Git: gh release create sdk-python-vX.Y.Z<br/>--generate-notes --notes-start-tag sdk-python-v<prev>
        WF->>Git: 创建/合并 release 分支 PR (stable)
    else dry_run == true
        WF->>WF: 仅 ls dist/ 展示产物
    end
```

调用链锚点：`.github/workflows/release-sdk-python.yml`（job `release-sdk-python`）→ `node packages/sdk-python/scripts/get-release-version.js`（`getVersion`，`get-release-version.js:458`）→ 质量门 `ruff/mypy/pytest`（workflow `Run Python quality gates` step）→ `smoke_real.py`（`Run real smoke test` step，被测 CLI 为 `dist/cli.js`）→ `pypa/gh-action-pypi-publish`（SHA 钉死）→ `gh release create`。

---

## 6. 发布工具链

Python SDK 上架 PyPI 由一组协作的脚本与 workflow 支撑，核心目标是**版本可推导、发布可审计、无长期密钥、notes 不线性膨胀**。

### 6.1 PEP 440 版本推导（`get-release-version.js`，#3833 网络超时 / #3832 TAG_PREFIX）

`get-release-version.js` 是 SDK 的版本「单一事实源」。`parseVersion`（`get-release-version.js:37`）识别三种 PEP 440 形态：稳定 `X.Y.Z`、预览 `X.Y.Zrc N`、nightly `X.Y.Z.devN`，并区分 `releaseVersion`（带 `-preview.N`/`-nightly.<ts>.<sha>` 的 tag 形态）与 `packageVersion`（PyPI 包形态 `rcN`/`.devN`）。`getVersion`（`get-release-version.js:458`）按 `--type` 分派 nightly/preview/stable，`getNextBaseVersion`（`get-release-version.js:201`）综合 PyPI 上最新 stable/preview/nightly 与 `pyproject.toml` 当前版本推导下一个 base，并在 while 循环里做**三方冲突检测**：`getReleaseState`（`get-release-version.js:275`）同时查 PyPI（`packageVersionExistsOnPyPI`）、本地 git tag、GitHub release，冲突则 bump 或报错；还能识别「PyPI 已发但缺 GH release」的中断恢复（`resumeExistingRelease`）。

两个相关修复：
- **#3833 网络超时**：所有网络/本地命令都有超时常量——`NETWORK_COMMAND_TIMEOUT_MS = 30_000`（PyPI fetch 用 `AbortSignal.timeout`、`gh release view`）、`LOCAL_COMMAND_TIMEOUT_MS = 10_000`（`git rev-parse`/`git tag -l`），并用 `isTimeoutError`（`get-release-version.js:262`）把超时翻译成可读错误，避免本机 git/网络无响应时整个发布挂死。
- **#3832 TAG_PREFIX 标准化**：`TAG_PREFIX = 'sdk-python-v'`（`get-release-version.js:23`）统一带 `v` 后缀，使 git tag / GH release 命名一致（`sdk-python-vX.Y.Z`）。

### 6.2 共享 release helpers（#3834）

`scripts/lib/release-helpers.js` 抽出被 SDK 与主包发布共用的工具：`getArgs()`（解析 `--key=value`/裸 flag）、`readJson()`、`validateVersion(version, format, name)`（按 `X.Y.Z` / `X.Y.Z-preview.N` 正则校验）、`isExpectedMissingGitHubRelease(error)`（判定 `gh release view` 的「release not found / Not Found」为预期缺失而非真失败）。`get-release-version.js` 顶部即 `import { getArgs, isExpectedMissingGitHubRelease, validateVersion } from '../../../scripts/lib/release-helpers.js'`（`get-release-version.js:13`），消除了 SDK 与主包发布逻辑的重复。

### 6.3 PyPI OIDC Trusted Publishing + SHA 钉死 actions（#3685）

`release-sdk-python.yml`（#3685 引入）的安全要点：
- **OIDC Trusted Publishing**：job 声明 `permissions: id-token: write`（`release-sdk-python.yml:48-52`）并使用 `pypa/gh-action-pypi-publish`，**无需在仓库存任何 PyPI 长期 token**——发布凭据由 GitHub OIDC 短时签发，PyPI 侧按「可信发布者」校验。
- **第三方 actions 全部 SHA 钉死**：`actions/checkout@de0fac2...`、`actions/setup-node@48b55a0...`、`actions/setup-python@a309ff8...`、`pypa/gh-action-pypi-publish@cef2210...`（`release-sdk-python.yml:103/139/206/349`），杜绝 tag 漂移导致的供应链风险。
- **权限/分支护栏**：workflow 仅允许从受保护的 `main` 触发、`ref` 必须是 `main`（`release-sdk-python.yml:77-93`）；`dry_run=false` 时禁止 `force_skip_tests`；`environment: production-release` 提供发布审批闸。
- **可恢复发布**：`skip-existing` 绑定 `resumeExistingRelease`（`release-sdk-python.yml:353`），中断重跑时已上传产物不报错；版本写入走临时 stash + restore 的方式只在 release 分支上持久化（`Create and switch to a release branch` step）。

### 6.4 `--generate-notes` 解决 notes 线性增长（#3835）

早期发布把上一版的 release notes **逐字继承**进新版，导致 notes 随版本线性膨胀（每版都包含全部历史）。#3835 改为用 GitHub 原生 `gh release create --generate-notes --notes-start-tag <previous-tag>`（`release-sdk-python.yml:407-408`）：notes 只覆盖 `previousReleaseTag` 到当前 tag 之间的增量提交。并有降级兜底——若上一个 tag 在 git 中不存在（如此前发了 PyPI 却没建 tag），跳过 `--generate-notes` 改用静态 notes（`release-sdk-python.yml:409-417`），避免 PyPI 发布后 `gh release create` 失败。preview/nightly 与「首个 stable」因 `previousReleaseTag` 为空也走静态 notes，避免把非 SDK 提交混入。

---

## 7. 涉及 PR

| PR | 状态 | 子主题 | 作用 |
| --- | --- | --- | --- |
| #3010 | issue | Python SDK 需求 | 提出编程式驱动 agent 的 Python SDK 诉求（本方案 Python 线的源头） |
| #3494 | MERGED | Python SDK 实现 | 落地 `packages/sdk-python` 全包：async `query`/sync `query_sync`、`ProcessTransport`、控制协议、权限回调、`smoke_real.py` |
| #3492 | CLOSED | （标题为）smoke test | #3494 的重复尝试，标题写「real smoke test」实则提交整包 SDK（24 文件）；被关闭 |
| #3493 | CLOSED | （标题为）smoke test | 同 #3492 的另一重复 PR，同样标题/内容错配；被关闭 |
| #3995 | MERGED | 文档扩展 | 扩充 Python SDK 使用文档 |
| #3685 | MERGED | PyPI 发布 workflow | 引入 `release-sdk-python.yml`：OIDC Trusted Publishing + SHA 钉死 actions |
| #3834 | MERGED | 共享 release helpers | 抽出 `scripts/lib/release-helpers.js`，SDK 与主包复用 |
| #3833 | MERGED | 网络超时 | 给版本助手加 PyPI/git/gh 命令超时，防发布挂死 |
| #3832 | MERGED | TAG_PREFIX 标准化 | `TAG_PREFIX = 'sdk-python-v'`，统一 tag 命名带 `v` |
| #3835 | MERGED | `--generate-notes` | 用增量 notes 替代逐字继承，解决 notes 线性膨胀 |
| #4226 | MERGED | 能力 tag + 公共面 pin | daemon 通告 `typed_event_schema` 能力；`daemon-public-surface.test.ts` 围栏两跳 re-export |
| #4360 | MERGED | 协议补全（F4 前置） | daemon stamp `serverTimestamp`/`provenance`/`errorKind` + 发 `state_resync_required`；SDK reducer/normalizer 消费 |
| #7269 | MERGED | REST SSE cleanup | `RestSseTransport` 跟踪 active request controllers，iterator/dispose/error 时 abort fetch 并 cancel body stream，保证 SSE request 生命周期与 consumer 生命周期绑定。 |
| #8002 | MERGED | workspace file read cursor paging | 为 TS daemon SDK / workspace client 暴露 `cursor` request 与 `hasMore`/`nextCursor` response 字段，配合 `workspace_file_read_cursor` capability。 |
| #8415 | MERGED | caller-supplied session ID override | TS/Java/daemon MCP surface 暴露 session id override，必须 gate `session_id_override` capability 并验证 daemon 返回 id 是否 honor 请求。 |
| #8572 | MERGED | REST SSE stream observability | TS daemon SDK / WebUI 传递 connect reason、previous stream lineage，并从 `X-Qwen-SSE-Stream-Id` 学习 accepted stream id；字段仅用于诊断，兼容旧 daemon。 |
| #8691 | MERGED | restore timeout derivation | TS daemon SDK 从 capabilities 学习 `limits.sessionRestoreTimeoutMs`，按 per-request/global/server/default 顺序派生 load/resume request timeout，不把 `timeoutMs` 写入 body。 |
| #8743 | CLOSED BY #9055 | selective session restore design | docs-only 设计已由 #9055 runtime PR 承接；public SDK 仍按 additive compatibility 处理。 |
| #8939 | MERGED | same-session refresh diagnostics | 在 TS daemon SDK 上暴露 restore epoch / partial replay diagnostics，用于 WebUI same-session refresh 事务候选 fail-closed 校验。 |
| #9007 | MERGED | ACP HTTP pre-attach diagnostics | 在 daemon status / TS SDK types 上暴露 ACP HTTP pre-attach limits、frames/bytes、pending delivery 与 guard failures。 |
| #9055 | MERGED | selective session restore compatibility | load/resume API 兼容旧客户端，pagination/partial/projection 信息保持 optional/additive。 |
| #9180 | MERGED | Web Shell file metadata | 在 SDK daemon UI local transcript block 上增加 files metadata，仅用于本地乐观 user bubble file chip；daemon replay 仍降级为 token 文本。 |
| #9261 | MERGED | workspace session live-state SDK surface | 新增 `DaemonSessionCatalogVersion`、`DaemonWorkspaceSessionLiveState`、`getWorkspaceSessionLiveState()` 与 `getSessionLiveState()`，调用方仍需 gate `workspace_session_live_state`。 |
| #9380 | MERGED | daemon status child heap measurement types | 追加 ACP child old-generation peak heap status optional fields，未采样时 `heap:null`。 |
| #9396 | MERGED | live-state activity watermark | 在 `DaemonSessionLiveState` 上追加 optional `updatedAt`，不改变 response v1 或 capability。 |
| #9626 | MERGED | session storage conflict repair | 最终在 TS daemon SDK 的 archive/unarchive options 中追加 `resolveConflicts`，并在结果中追加 `resolvedConflicts`；调用前必须 gate `session_storage_conflict_repair`，默认 conflict 从 HTTP 200 batch `errors` 读取。 |
| #10179 | MERGED | standalone daemon REST lifecycle | 条件广告 `standalone_sessions_v1` 并提供 exact-owner create/list/get/load/resume/repair/metadata/export/archive/unarchive/delete route；该 PR 本身不含 SDK。 |
| #10294 | MERGED | standalone TypeScript SDK | 最终为完整 standalone lifecycle 增加 capability gate、strict validators、explicit restore strategy 与 outcome-unknown exact recovery，不自动重试 create。 |
| #11812 | MERGED | standalone HTTP UUID fallback | `randomUUID()`缺失时用`getRandomValues()`生成规范UUID v4；caller ID与outcome-unknown exact recovery不变。 |

---

## 8. 已知限制 / 后续

结合代码与 review 反馈，记录当前缺口与后续方向：

1. **#3492 / #3493 标题与内容错配**：两个 PR 标题均为「Add Python SDK real smoke test」，描述也只讲 smoke test，但 `gh pr diff` 显示它们实际改动是**整包 SDK**（`packages/sdk-python/src/**` 全部源文件、`tests/**`、`docs/developers/sdk-python.md`、`.github/workflows/sdk-python.yml`、`README.md` 共 24 文件）。二者作为 #3494 的重复实现被关闭。后续 PR 标题/描述应与实际变更范围一致，避免 review 误判规模。

2. **#3494 夹带无关 SettingsDialog 测试**：合入的 Python SDK 实现 PR #3494 里除 `packages/sdk-python/**` 与文档外，还包含一个与 SDK 无关的 `packages/cli/src/ui/components/SettingsDialog.test.tsx` 改动。这类「顺手带入」的跨域文件应拆分到独立 PR，保持发布单元聚焦。

3. **`mcp_server_status` 控制子类型缺端到端核验**：Python SDK 暴露了 `Query.mcp_server_status()` / `SyncQuery.mcp_server_status()`（`query.py:481`、`sync_query.py:137`），CLI 侧也确有处理器（`packages/cli/src/nonInteractive/control/controllers/sdkMcpController.ts` 的 `mcp_server_status` case）。但 `smoke_real.py` 只跑了 `supported_commands()` 而**未**调用 `mcp_server_status()`，且 Python SDK v1 在 `validation.py:67` 直接拒绝 `mcp_servers` 配置——意味着 SDK 端根本无法注册 SDK-MCP server，该控制路径实际上无法被有意义地端到端验证。后续应在 smoke 或集成测试中补一条 `mcp_server_status` 往返用例，并明确「无 SDK-MCP server 时返回空」的契约。

4. **TS `narrowDaemonEvent` 注释引用不存在的符号**：`packages/cli/src/serve/capabilities.ts:57` 的注释写道「`narrowDaemonEvent` falls back to `kind: 'unknown'` for daemons that don't advertise the tag」，但 SDK 中**并不存在** `narrowDaemonEvent` 这个符号——实际的归一函数是 `asKnownDaemonEvent`（`events.ts:1222`），且其语义是「不识别则返回 `undefined`」而非「回退到 `kind:'unknown'`」（`kind:'unknown'` 是 `ui/normalizer.ts` 里 UI 层 provenance 的默认值，与事件归一无关）。该注释会误导读者，应改为引用 `asKnownDaemonEvent` 并修正其回退语义描述。

5. **范围边界（非缺陷，记录待演进）**：Python SDK v1 不支持 `mcp_servers`、入站 `mcp_message` 控制子类型直接判为 unsupported（`query.py:235`）；这些是有意的 v1 边界，TS/Java daemon SDK 提供了对应的更完整能力（runtime MCP 增删、guardrail 事件、远端 daemon session 等）。跨 SDK 的能力对齐可作为后续方向。

6. **workspace file read cursor paging 是 additive SDK surface**。#8002 已合入，但 client 仍必须 gate `workspace_file_read_cursor`，并兼容旧 daemon 不返回 `hasMore`/`nextCursor`。

7. **caller-supplied session ID override 已合入**。#8415 让 TS/Java/daemon MCP 在 request 中带 `sessionId`，并要求 daemon capability gate 与 response verification；旧 daemon 或未广告 capability 的 daemon 必须走自动生成 session id，不能把本地 requested id 当作已创建事实。

8. **REST SSE stream observability 已按 merged diff 更新**。#8572 的 stream id、connect reason 和 previous stream lineage 只是诊断面，不能替代 `eventEpoch` / `Last-Event-ID` cursor、session id 或 client id；header 被代理剥离时客户端必须继续正常工作。

9. **restore timeout derivation 已合入**。#8691 的 server restore budget 只是 client timer hint；旧 daemon 缺 `limits.sessionRestoreTimeoutMs` 时必须回落默认 70s，`restore_timeout` 后仍要按 retryable error 和后续 session 状态处理。

10. **selective session restore、ACP HTTP pre-attach counters、Web Shell file metadata、live-state SDK surface、child heap status block 与 live-state `updatedAt` 已分别由 #9055/#9007/#9180/#9261/#9380/#9396 合入**。#9055 对 SDK contract 保持 additive：旧 daemon 缺 replay pagination/partial/projection-specific fields 时仍按既有 load/resume 语义降级；#9261 的 live-state methods/types 已落地但调用方仍需 gate `workspace_session_live_state`。#9380 的 child heap status block 与 #9396 的 live-state `updatedAt` 都按 optional/additive 字段处理，旧 daemon 缺席时客户端保持兼容。

11. **same-session refresh diagnostics 已合入**。#8939 在 TS daemon SDK 类型/诊断上暴露 restore epoch 与 partial replay diagnostics；字段保持 optional/additive，旧 daemon 仍按缺失字段兼容。

12. **#9626 已合入**。`resolveConflicts` / `resolvedConflicts` 和 `session_storage_conflict_repair` 是 additive SDK surface；未广告 capability 的 daemon 必须保持默认 conflict 行为，客户端不能试探性发送 repair option。

13. **#10294/#11812 已合入**。standalone TypeScript methods、runtime validators与recovery error已进入发布SDK契约；#11812进一步让普通HTTP非回环WebShell可在native `randomUUID()`缺失时用安全随机字节创建UUID v4，且不改变单次create与exact recovery边界。

14. **#10554 已合入**。`DaemonClient.setUserLanguage()` 与 `SetUserLanguageResult` 是 additive surface；consumer 必须先 gate `user_language_sync`，零 session 是成功，`refresh.failed` 表示持久化后仍有 runtime/session 未刷新。

---

## 9. 各 PR 代码贡献

### #3494 — Python SDK 实现

- `transport.py:ProcessTransport`：封装 CLI 子进程生命周期（`start` / `read_messages` / `close`），`asyncio.create_subprocess_exec` + PIPE；`prepare_spawn_info` 按后缀 `.py`/`.js`/命令名分派可执行文件。
- `transport.py:build_cli_arguments`：Python 选项→CLI flag 唯一映射点，固定头部 `--input-format stream-json --output-format stream-json --channel=SDK`；按需追加 `--model`/`--approval-mode`/`--resume`/`--session-id` 等。
- `query.py:query` / `query.py:Query`：异步工厂 + 异步迭代器（`__aiter__`/`__anext__`），惰性启动 `_ensure_started`；`_message_router` 分发消息，`_handle_permission_request` 路由 `can_use_tool` 回调。
- `sync_query.py:SyncQuery` / `__init__.py:query_sync`：守护线程跑独立 `asyncio` 事件循环，`run_coroutine_threadsafe` 桥接同步 `__iter__`/`__next__`；`close()` 先关 `Query` 再停循环防死锁。
- `smoke_real.py`：真端到端验证脚本（无 mock），三阶段 async 单轮 / async 控制 / sync，输出结构化 JSON；CI 用 `dist/cli.js` 作被测 CLI。

### #3685 — PyPI 发布 workflow

- `.github/workflows/release-sdk-python.yml`：完整发布流水线，`permissions: id-token: write` 启用 OIDC Trusted Publishing；`pypa/gh-action-pypi-publish` SHA 钉死，无长期 PyPI token。
- `release-sdk-python.yml`：分支/ref 护栏（仅 `main`）、`dry_run=false` 禁止 `force_skip_tests`、`environment: production-release` 审批闸。
- `release-sdk-python.yml`：版本写入走临时 stash + release 分支持久化；`skip-existing` 绑定 `resumeExistingRelease` 支持中断重跑。

### #3832–3835 — release helpers cluster

- `get-release-version.js:TAG_PREFIX`（#3832）：从 `'sdk-python-'` 改为 `'sdk-python-v'`，统一 tag 命名；`getReleaseState` 参数从 `releaseTag` 改为 `releaseVersion`，消除 `v` 拼接不一致。
- `get-release-version.js:NETWORK_COMMAND_TIMEOUT_MS` / `LOCAL_COMMAND_TIMEOUT_MS`（#3833）：PyPI fetch 用 `AbortSignal.timeout(30s)`、`git tag -l` / `git rev-parse` 用 `execSync timeout:10s`；`isTimeoutError` 统一识别 `ETIMEDOUT`/`killed+SIGTERM`。
- `scripts/lib/release-helpers.js`（#3834）：抽出 `getArgs` / `readJson` / `validateVersion` / `isExpectedMissingGitHubRelease` 供 SDK 与主包发布共用，消除重复实现。
- `release-sdk-python.yml`（#3835）：`gh release create --generate-notes --notes-start-tag <previous-tag>` 替代逐字继承 notes；前一 tag 不存在时降级静态 notes；preview/nightly 跳过 `--generate-notes` 避免混入非 SDK 提交。

### #3995 — Python SDK docs 扩充

- `docs/developers/sdk-python.md`：从 168 行扩充至约 450 行；新增 `Sync Usage`、`QueryOptions` 完整选项表、`Permission Handling` 回调示例（含 `project_path` 路径围栏）、`Multi-Turn Sessions` 异步迭代器用法、`Runtime Controls` 在线控制示例、`Session Resume` 续接模式。
- `docs/developers/sdk-python.md`：Quick Start 改用 `async with query(...)` 上下文管理器 + `is_sdk_assistant_message` 流式打印；新增 `extract_text` / `print_result` 辅助函数；`asyncio.run()` 与事件循环共存说明。
- `README.md`：`TypeScript SDK` 改为 `SDKs (TypeScript, Python, Java)`，新增 Python SDK 代码示例与链接。

### #7269 — REST SSE request cleanup

- `RestSseTransport.subscribeEvents()`：为每次 SSE 请求创建 request-local `AbortController` 并登记 active set，连接超时、caller signal 与 request controller 组合为 fetch signal。
- `RestSseTransport.dispose()`：幂等 abort 所有 active SSE 请求，清空 active set，使外部 dispose 能立即释放底层 HTTP/TCP 和 daemon EventBus subscriber。
- `sse.ts:parseSseStream`：iterator cleanup 时 cancel response body stream；测试覆盖 early return、consumer throw、stream error、connect error、dispose 和多订阅 pending read。

### #8415 — caller-supplied session ID override（merged）

- TS daemon client、Java daemon SDK 与 daemon MCP route table 新增 optional `sessionId` request surface；调用前必须确认 daemon 广告 `session_id_override`。
- SDK 发送后必须比较 response 中的 session id 和 requested id；不一致映射为 typed failure，避免调用方把 orphan 或自动生成 id 误绑定到外部 thread。
- ACP 路径通过 `_meta["qwen-code/sessionId"]` 传递，REST 路径通过 `POST /session` body 传递；两者都强制 thread-scoped session。

### #8572 — REST SSE stream observability（已合入）

- `RestSseTransport.subscribeEvents()`：发送 `X-Qwen-Client-Id`、`connectReason`、`previousStreamId`，并校验/学习 `X-Qwen-SSE-Stream-Id`。
- `DaemonSessionClient.events()`：基于是否已有 accepted REST stream 自动选择 `initial` / `resume`，并允许调用方传有限 `sseConnectReason`。
- `DaemonSessionClient.events()`：运行时删除 untyped JS caller 传入的 `clientId`、`previousSseStreamId` 和 `onSseStreamAccepted`，防止伪造 session-owned lineage。
- `DaemonSessionProvider.tsx`：WebUI 在 prompt restart、normal stream end、transport error、state resync 四类可判定场景填 reason，其余场景交给 SDK 默认。

### #8691 — restore timeout derivation（merged）

- `DaemonClient.capabilities()`：缓存 `/capabilities.limits.sessionRestoreTimeoutMs`，供后续 load/resume 派生 timeout。
- `DaemonClient.loadSession()` / `resumeSession()`：timeout 优先级为 per-request `timeoutMs`、显式全局 `fetchTimeoutMs`、server budget + 10s、默认 70s；`timeoutMs:0` 禁用客户端 timer。
- request serialization：`timeoutMs` 是 SDK-side 计时参数，不进入 daemon request body，避免旧 daemon 将未知 body 字段当协议输入。
- WebUI restore action：复用同一 SDK timeout 口径，并把 retryable `restore_timeout` 与普通 attach/transport error 区分。

### #8743 / #9055 — selective session restore（design → runtime merged）

- #8743 docs-only draft 不新增 SDK request/response 字段，不改变 `loadSession()` / `resumeSession()` 的 public signature；runtime 实现已由 #9055 承接。
- 后续若 daemon 暴露 replay anchor、partial replay 或 bounded replay error，必须保持 optional/additive；旧 daemon 和旧 SDK 仍按现有 full/recent replay 行为工作。

### #8939 — same-session refresh diagnostics（已合入）

- `DaemonSessionClient` 与 TS daemon types/tests 已增加 restore epoch 与 partial replay diagnostics，服务 WebUI same-session refresh candidate staging 与 fail-closed 校验。

### #9007 — ACP HTTP pre-attach diagnostics（已合入）

- 已合入，在 daemon status 与 TS SDK types 上增加 ACP HTTP pre-attach limit、current/high-water frame/byte usage、pending delivery ownership、guard failure、mount attribution 与 per-connection owned frames/bytes。
- 字段保持 optional/additive，旧 daemon/旧 SDK 仍按现有 restore result 行为工作。

### #9180 — Web Shell file metadata（已合入）

- 已合入，在 `packages/sdk-typescript/src/daemon/ui/types.ts`、`transcript.ts` 和 `store.ts` 上增加 local-only `files` metadata，用于 Web Shell optimistic user message 展示 filename/size/mime。
- metadata 不进入 daemon persisted transcript，也不改变 public wire event；reload 或 peer client 只能看到 `@attachment:///name` token 文本。

### #9261 — workspace session live-state SDK surface（已合入）

- 已合入 `DaemonClient.getWorkspaceSessionLiveState(workspaceCwd)` 与 `WorkspaceDaemonClient.getSessionLiveState()`，返回 workspace-scoped live session volatile snapshot 和 daemon-local `catalogVersion`。
- 类型为 additive：`DaemonSessionCatalogVersion`、`DaemonSessionLiveState`、`DaemonWorkspaceSessionLiveState`。SDK helper 走 native REST 并正确编码 workspace selector；调用方仍需要先检查 daemon 是否广告 `workspace_session_live_state`，旧 daemon 不支持时回退 full catalog path。

### #9380 / #9396 — child heap status and live-state watermark（已合入）

- #9380 已合入，在 daemon status SDK types 中增加 `runtime.memory.children.heap`，表示 ACP child old-generation peak measurement。缺席或 `null` 代表未采样，不能解释为零需求；多个 child 的 heap peak 是 per-child maxima，不与 RSS 一样求和。
- #9396 已合入，在 `DaemonSessionLiveState.updatedAt` 上补 optional activity watermark。该字段是 volatile recency signal，不替代 `catalogVersion`，旧 daemon/旧 SDK 可按缺失字段兼容。

### #9626 — session storage conflict repair（merged）

- 最终为 `archiveSessions` / `unarchiveSessions` 增加 options overload：只有客户端确认 `session_storage_conflict_repair` 后才发送 `resolveConflicts:true`。
- response 中的 `resolvedConflicts` 是 optional/additive，表示 keep-destination repair 实际丢弃了另一状态副本；它不表示 transcript merge，也不改变 delete 的 delete-both 语义。
- 默认 archive/unarchive conflict 现在作为 HTTP 200 batch `errors` 返回；SDK 不能再只依赖 workspace-qualified HTTP 409 envelope。旧 SDK、旧 daemon 和未广告 capability 的 daemon 都应保持默认 fail-closed conflict。

### #10554 — sessionless user-language SDK（merged）

- `DaemonClient.setUserLanguage(language, opts)` 调用 process-global `POST /language`；`opts` 只包含 optional `syncOutputLanguage` 与 client ID，不接受 workspace/session selector。
- `SetUserLanguageResult` additive 返回 resolved language、nullable output language，以及 `{runtimes,sessions,failed}` refresh summary；零 runtime/session 仍是成功。
- SDK helper 不自动 capability preflight；调用方必须先检查 `user_language_sync`，旧 daemon 会 404。

### #10571 — daemon JSON-RPC error detail（merged）

- `DaemonClient` 共享 HTTP error formatter 只在 generic `Internal error` + numeric JSON-RPC code + 5xx 形状下，按 `data` 字符串、`data.details`、`data.message` 的顺序保留首个非空详情。
- 具体顶层 error、4xx、非数字 code、非 JSON body 和原 status/response 不被新规则改写，因此这是错误消息保真，不是新 wire shape。

### #10643 — worktree session metadata（merged）

- 最终增加 capability-gated worktree request/result metadata；客户端必须同时验证 canonical path 和 per-response `persisted-v1` attestation，不能只因 daemon 宣告 `session_worktree_persistence_v1` 就当作 attachment 成功。

### #10719 — standalone session options（merged）

- 最终增加 capability-gated `getStandaloneSessionOptions()`，严格验证只读 provider/model/config-options response，不接受 workspace/session selector，也不返回 internal Conversations cwd 或 ACP state。
- WebShell 用该结果在零 session 时 hydrate model/reasoning controls；旧 daemon、缺 capability 或 invalid response 继续按 daemon default 创建。

### #10751 — session turn navigation SDK（merged Phase 1）

- 最终在 `DaemonSessionClient` 增加 capability-gated sparse turn-index、snapshot pagination 与 snapshot-bound transcript anchor API；owner-resolved 与 workspace client 使用同一 additive response contract。
- 客户端必须把 server snapshot 原样带到后续分页和 `atRecordId` 读取，不能跨 snapshot 复用 ordinal/cursor；ordinal 只用于当前 snapshot 展示，durable identity 是 user-record UUID。
- SDK validator 对 page size、label/detail 和 anchor fields 有界校验。浏览器 page table/virtualized rail 不属于该 SDK PR。

### #11812 — standalone HTTP UUID fallback（merged）

- `createStandaloneSessionId()`优先使用native `crypto.randomUUID()`；普通HTTP非回环来源缺少该API时，从`crypto.getRandomValues(new Uint8Array(16))`生成随机字节并设置UUID v4 version/variant位。
- caller提供`sessionId`时不读取browser crypto，仍统一小写；未提供ID时两条生成路径都把同一ID交给唯一一次POST与timeout/outcome-unknown exact lookup，不自动重试create。
- 单测覆盖全0/全255字节、前导零、version/variant位、caller ID无crypto与native/fallback两条recovery路径；该修复不新增route、capability或依赖。

### #11015 — worktree reset SDK（open）

- 当前 open diff新增 capability-gated worktree reset request/response，必须同时验证 replacement session、canonical path与 per-response `persisted-v1`，不能只依赖 capability。
- superseded restore的 typed replacement ID用于 Channel registry自愈；无 worktree response只清理 stale cached claim，带 worktree但证明/路径不符仍拒绝。
- PR仍为 open，reset methods和 types不能视为当前发布 SDK契约。

### #11911 — ACP child count admission status（merged）

- daemon status types additive支持`childHeap.mode:'admit'`、`admissionEnforced`与`committedAcpChildren`；旧daemon省略字段时兼容。
- `limits.memory.enforced:false`仍只表示modeled heap ceiling未应用，不否定显式count gate。

### #12008 — workspace runtime stop SDK（merged）

- 最终增加只读stop options、exact confirmation和typed receipt/error；management方法固定走REST且不得自动重复POST。
- lost response/partial outcome必须刷新matching receipt，只有`stopped && released`才允许caller自行决定是否继续；readback成功后也可能保留先前teardown warning。normalizer把已知close reason转换为可读文案，未知token降级为通用提示；该surface已进入发布SDK。

### #12301 / #12390 / #12391 / #12438 / #12445 — Java Runtime Broker state（foundations merged）

- #12301 已合入独立 Java 21 `runtime-broker` 模块，定义 tenant/scope-aware Runtime Binding、Runtime Session、乐观版本、operation lease 与线程安全内存 Repository；它不含 Spring、HTTP 或真实 Runtime provision。
- #12390 已合入 DataSource-only JDBC binding/session Repository 与三表 schema。scope slot 行锁、数据库时钟 lease、version/generation fencing 和 terminal Session 语义可跨 Repository 实例保持；Tool Execution、Spring/Flyway 接线及 Runtime reconcile 不在该 PR。
- #12391 已合入 Tool Execution identity、dispatch claim、UNKNOWN no-replay 与 open cancellation path 的内存参考实现；没有 JDBC、真实 dispatch 或 public API，调用方不能把它视为已发布 SDK surface。
- #12438 已合入无框架 `RuntimeBrokerService`，组合 resolver/provisioner/transport 与三类 Repository，编排 acquire/control/dispatch/cancel/release 和 claim renewal；持久 `READY` 缺少本进程 live lease 时失败关闭，不提供重启 reconcile。
- #12445 已合入第四张 `qwen_tool_execution` 表和 DataSource-only JDBC Repository，持久化幂等身份、dispatch fencing、取消、`UNKNOWN` 与结果；#12458 是已关闭且由它取代的平行实现。
- #12477/#12478 已合入，分别补 transport 前 owner/generation 最终复核和不受 JDBC session time zone 影响、秒级存储安全的数据库时钟；#12522/#12552/#12627/#12637/#12654 已合入 Java HTTP attestation client、本地进程采用、持久 binding 恢复基础、v2 execute/status/cancel HTTP 方法与 Hosted Harness 私有 client。后续主干已挂载 worker 工具路由并扩展本地 provisioner；跨 Broker 接管与完整 Java 产品链路仍需验收。
- 新模块只在 Java 21 matrix 编译/测试，现有 Java SDK 的 Java 11 release target 与 Java 11/17 兼容覆盖不变。

### #12353 — ACP child heap enforcement status（open draft）

- 当前 open draft 把 `ChildHeapMode` 扩为 `off|observe|admit|enforce`，并继续通过 daemon status SDK types 暴露 `limits.memory.enforced`；只有 count admission 与 managed child heap wiring 均生效时该字段才为 true。
- 这是 additive status/type 观察，不提供远程切换 heap mode 的 SDK 方法；默认 `observe` 与旧 daemon 缺字段兼容边界不变。PR 未合入，调用方不能提前依赖 `enforce`。

_生成于 2026-05-31；按个人 PR 口径更新于 2026-09-23_
