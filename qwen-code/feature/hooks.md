# Hooks / submitted prompt provenance 与命令进程生命周期

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

共享External候选将每binding的Hook/MCP预加载与close置于独立slot生命周期，单槽drain不关整个进程；恢复失败保留已知槽拒绝边界。相关Hosted gate只是定义，未执行真实Hook/MCP或容器替换验收。

对照main `7efe2f06b0be`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23731](https://github.com/QwenLM/qwen-code/pull/23731)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23731|PR #23731]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

Worker后台监督不替代Hook/MCP原owner和终态close。Linux扩展Shell环境IT现在使用委派cgroup并聚合清理错误，其他系统保developer-process-group；这是测试前置定义，不是本轮真实Hook/进程验收。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23420](https://github.com/QwenLM/qwen-code/pull/23420)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23420|PR #23420]]。
- [#23477](https://github.com/QwenLM/qwen-code/pull/23477)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23477|PR #23477]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

commit-batch只新增白名单/hold guard等测试定义，lifecycle authority存在时不hold、Broker请求前flush。关闭Stage调用贯通当前cleanup authority，Hook/MCP由自身终态close；不以stopRequested替代Worker实际执行结果，也不因后台hold跳过身份围栏。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23161](https://github.com/QwenLM/qwen-code/pull/23161)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23161|PR #23161]]。
- [#23162](https://github.com/QwenLM/qwen-code/pull/23162)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23162|PR #23162]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

带终止证明时先为旧MCP连接提交释放，再记录新root和新Hook/MCP owner。取消或已有结算证据的Hook可收尾，未见证的效果不因换Worker变成成功；同一固定包按原revision恢复到后继Runtime。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22959](https://github.com/QwenLM/qwen-code/pull/22959)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22959|PR #22959]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

平台Hook/MCP通过固定扩展包交付；chart external模式仍推迟。HTTP Hook仅检查已知metadata地址与请求前解析时点，不能把文档注释当新安全保护，Worker网络策略仍是边界；预发矩阵未在本轮执行。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22781](https://github.com/QwenLM/qwen-code/pull/22781)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22781|PR #22781]]。
- [#22786](https://github.com/QwenLM/qwen-code/pull/22786)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22786|PR #22786]]。
- [#22794](https://github.com/QwenLM/qwen-code/pull/22794)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22794|PR #22794]]。
- [#22847](https://github.com/QwenLM/qwen-code/pull/22847)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22847|PR #22847]]。
- [#22848](https://github.com/QwenLM/qwen-code/pull/22848)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22848|PR #22848]]。


## W52独立周更复核，2026-12-28

公共question/exit_plan_mode为humanOnly，PermissionRequest allow不能代答或改写审批负载。Plan对activation Hook owner的窄live例外不放开冷接管/停靠；私网HTTP Hook只增加显式开关，不删除URL allowlist。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

问答和截断模型回复恢复已合：pending Hook或保存请求之后创建Hook的证据都阻止再请求并记录跳过原因，PermissionRequest allow不可代用户回答。Plan exit humanOnly、activation owner live验证及私网回调都是open增量，不混为主干。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：原questionsAdmitted一律排除Hook/MCP，使这些Session不能走持久question Action向用户确认。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22495](https://github.com/QwenLM/qwen-code/pull/22495)（merged）：被拒绝batch后内存committedSequence可能超过Store确认尾部，旧writer无法再提交取消/结算，重复recheck又可能重发模型。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22495|PR #22495]]。
- [#22546](https://github.com/QwenLM/qwen-code/pull/22546)（merged）：原prepareModel及模型恢复排除Hook Session，已保存模型请求不能在这些Session上恢复。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22546|PR #22546]]。
- [#22648](https://github.com/QwenLM/qwen-code/pull/22648)（merged）：短暂Broker失联导致正在运行的原工具被过早报告未知，prepare/ack的重复预算也需要合并而非重新起算。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22648|PR #22648]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（open）：Plan准入按是否有Hook/MCP整体排除，配置owner空闲仍阻止政策修改；Hook allow不能替代用户批准退出Plan。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22714](https://github.com/QwenLM/qwen-code/pull/22714)（open）：Hosted Worker未把已有HTTP Hook私网策略传给HookRunner，部署方无法显式允许内网回调。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22714|PR #22714]]。
- [#22730](https://github.com/QwenLM/qwen-code/pull/22730)（merged）：Hosted截断工具响应提示本地输出文件不可靠，模型需从当前Session已提交结果中按页重读完整文本。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22730|PR #22730]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22478](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)、[#22482](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22482.md)、[#22485](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22485.md)、[#22492](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22492.md)、[#22495](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22495.md)、[#22520](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22520.md)、[#22546](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22546.md)。

main的工具claim预算与Hook共用180秒常量，取消只停拒绝重试后发原执行cancel。问答候选在所有模式运行PreToolUse/PermissionRequest，deny可拒绝而allow不能代替用户；Hook/MCP仍持mount。截断回复重试候选遇后续Hook执行证据拒绝，防止Hook见过结果后再生成。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22354](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22354.md)、[#22362](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22362.md)、[#22366](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22366.md)、[#22367](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22367.md)、[#22384](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22384.md)、[#22409](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22409.md)、[#22414](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22414.md)、[#22426](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22426.md)、[#22428](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22428.md)、[#22445](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22445.md)、[#22450](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22450.md)、[#22478](../weekly-report/2026-12-21_2026-12-27/implementations/pr-22478.md)。

取消与恢复按原Action/RuntimeSession/execution ID推进。明确refused不代表Worker收到，unanswered不代表未执行；running刷新答复窗口，控制等待180秒、总660秒，原工具恢复630秒仍受Turn截止。drain/evict把观察交给后继，不误发工具cancel；真实cancel/deadline才中断等待。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21724](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21748](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21858](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21858.md)、[#21904](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21904.md)、[#21937](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21937.md)。

Hook先读Store的路径不能hold tool_result，初始Hook Session input也不hold；保持持久化先于依赖读取。async owner started门禁仍保留。无需把合批能力解释为Hook副作用exactly-once；本轮未运行真实Hook进程。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Journal合批、writer再准入与可选诊断候选，2026-12-22

北京时间12-21新增12个本人PR，归W52；9 merged / 3 open / 0 closed，对照main `932f68e11bf2`。9个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变各PR原始范围和创建周。

[#21724](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21724.md)、[#21748](../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)。

21724已合：async且由extension process owner执行的command，首次和status/replay/cancel答复都等started，不再由250ms窗口提前回答running；非owner路径保原窗口。21748的Hook成功输出可参与指定相邻提交合批，但外部依赖边界仍需flush，不承诺Hook副作用exactly-once。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 压缩历史投影、诊断写入与大消息候选，2026-12-21

北京时间12-20新增10个本人PR，8 merged / 2 open；W51累计77 merged / 2 open / 0 closed，对照main `9d26a8cc75d1`。77个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#21287](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21475](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)。

21475以原head合入main：Core/Hosted同步UserPromptSubmit command的exit2/blocking结果在无output时也补拒绝；明确block/deny保留，async与其它错误不泛化。原组内串行/跨组并发、receipt恢复和owner证明不改变。本轮没有真实Hook命令验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#21287](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)、[#21475](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21475.md)。

21475仍open：只给同步UserPromptSubmit command的exit2/blocking补拒绝output；Core保原stderr/stdout处理，Hosted可识别无output旧receipt。原明确block/deny不改，async与其它错误不泛化；21287的组内顺序、跨组并发及旧plan恢复不变。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## guard锁序、分组Hooks与JDBC最终范围，2026-12-19

北京时间12-18新增7个本人PR，6 merged / 1 open；W51累计61 merged / 1 open / 0 closed，对照main `a13497a89386`。61个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#21287](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21287.md)。

sequential:true已从事件全局开关改为声明组内顺序；Core Registry/Planner保每Hook组身份，同组输入链，独立组并发，输出按原声明序聚合，portable在native后见最终输入。Hosted新plan记group scope；旧无scope plan恢复继续旧事件级语义，无label的旧descriptor在新plan归legacy组。原once、取消及进程owner证明继续适用，无本轮真实Hook进程/跨版本或性能验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


> 适用范围：`UserPromptSubmit` hook 的 submitted prompt provenance，以及 command hook 的进程树回收。
> 关键 PR：[#7762](https://github.com/QwenLM/qwen-code/pull/7762)、[#7877](https://github.com/QwenLM/qwen-code/pull/7877)、[#10100](https://github.com/QwenLM/qwen-code/pull/10100)（merged）、[#10288](https://github.com/QwenLM/qwen-code/pull/10288)（merged）、[#10512](https://github.com/QwenLM/qwen-code/pull/10512)（closed）、[#11455](https://github.com/QwenLM/qwen-code/pull/11455)（merged）。
> 说明：本文只按 @doudouOUC 个人 PR 记录已合入能力；字段是 optional additive surface，旧 hook consumer 不应假定它总存在。

---

## 1. 背景与动机

`UserPromptSubmit` hook 原有 `prompt` 字段表示最终送入模型的 model-bound prompt。这个字符串可能已经被 reminder、file/resource expansion、slash command、extension、vision 和其它系统上下文扩展过，因此适合描述模型输入，但不适合回答“用户刚才实际提交了什么”。

PR #7762 的目标是在不改变模型输入、不改变 hook 顺序、不破坏现有 hook consumer 的前提下，为安全审计、日志和同进程 hook 增加一个用户提交文本的 provenance 线索。

PR #7877 进一步落地了这个字段的一个具体消费者：External Context Auto Recall hook 只用 `submitted_prompt` 构造 provider query，而不把 model-bound `prompt`、`@file` expansion、reminder 或其它系统上下文发给外部 provider。

PR #11455 已把同一producer边界补到WebShell、daemon/ACP admission和Session路径。支持的客户端逐请求显式声明扩展前原文，transport只沿受信任context转发；没有声明的scheduled task、sub-session、Live或其它机器输入不能从request text推断provenance。

---

## 2. 整体架构

新增字段是 `UserPromptSubmit.submitted_prompt?: string`。它与既有 `prompt` 并存：

- `prompt`: 仍是 hook 过去看到的 model-bound prompt，保持兼容。
- `submitted_prompt`: 只在 producer 能证明这是 fresh user submission 的文本投影时提供；不能证明时省略，而不是猜测。

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant TUI as TUI UserQuery
  participant EXP as Expansion pipeline
  participant HK as UserPromptSubmit hook
  participant LLM as Model prompt

  U->>TUI: 输入文本
  TUI->>TUI: 捕获 trimmed submitted_prompt projection
  TUI->>EXP: 文件/resource/slash/extension/vision 扩展
  EXP->>HK: { prompt: modelBoundPrompt, submitted_prompt?: projection }
  EXP->>LLM: modelBoundPrompt
```

---

## 3. 子系统详解

### 3.1 hook schema 与兼容性

`submitted_prompt` 是可选字段。hook runner、配置 schema、日志与文档都按 additive field 处理：旧 consumer 继续读取 `prompt`，新 consumer 可以检测 `submitted_prompt` 是否存在。strict-schema consumer 的迁移方式是忽略未知字段或升级 schema，而不是要求 qwen-code 永远填充该字段。

### 3.2 生产者边界

TUI 只在 fresh `UserQuery` 上生成 `submitted_prompt`，并在 prompt expansion 之前捕获 trimmed text projection。large paste 不展开完整内容，使用 compact placeholder projection，避免把本来已经压缩展示的大段输入完整复制给 hook。

以下路径会省略字段：ambiguous batches、edited restorations、same-turn steering、recursive continuations、retries、machine traffic、unsupported producers、`--prompt-interactive` startup、Vim NORMAL direct submissions、image-only。共同原则是：只要不能证明这是用户刚提交的文本，就不制造 provenance。

### 3.3 恢复、延迟 turn 与取消

deferred turn 与 exact in-memory restoration 通过 sidecar 传递 provenance，因此可以继续给 hook 提供原始提交投影。edited restoration 语义不同，字段会被省略。

取消恢复路径保留 main-turn ownership，同时允许并发 `/btw` side question。coupled history guard 只在最新 persisted user entry 仍属于被取消 main turn 时移除该 entry，避免清理取消主 turn 时误删 side question 或后续输入。

### 3.4 安全与隐私边界

`submitted_prompt` 是同进程 trusted function-hook 的输入字段，不是跨权限边界的安全证明。它不替代 `prompt`，不改变模型上下文，也不自动净化用户文本。hook author 仍要把它当作用户可控文本处理，并遵守原有 hook 数据处理约束。

### 3.5 Auto Recall consumer（#7877）

External Context Auto Recall 是 `submitted_prompt` 的已合入消费者。hook entry 只处理 `hook_event_name === 'UserPromptSubmit'` 且 `submitted_prompt` 为非空字符串的 payload；legacy `prompt` only、invalid JSON、image-only、unsupported producer 或无法证明 fresh user submission 的输入都 no-op。

该 hook 先做 repository root realpath containment，再对 `submitted_prompt` 做 whitespace normalization、常见 accidental secret pattern 过滤和 512 code point 上限。provider 返回的检索结果不会改变 `prompt` 字段，而是通过 `hookSpecificOutput.additionalContext` 追加到 user-layer context，并包在 `untrusted_external_context` envelope 中。它证明 `submitted_prompt` 可以作为“用户提交文本 provenance”，但不把字段升级为安全认证或权限边界。

### 3.6 WebShell 与 ACP session producer（#11455 merged）

#11455最终采用显式逐请求声明，而不是从所有fresh ACP request推断。WebShell在host preparation、slash command改写和附件展开前捕获composer文本，通过public `_meta["qwen.submittedPrompt"]`随普通或本地queued submission发送；generic action、手动scheduled run、retry及server-restored queue不生成声明。其它ACP/daemon客户端也必须按合格请求显式opt in。

REST/ACP admission把合格public声明放入bridge context，同时排除带channel worker metadata的请求。bridge剥离public/private键，只沿trusted context注入private `qwen.daemon.submittedPrompt`，并排除channel与promoted mid-turn；直接ACP客户端可用public键opt in，但不能伪造private父级声明。Session只对fresh、非channel且声明非空白的turn发布`submitted_prompt`，保留原始空白；缺失、非法或空白值不回退request text、`promptDisplayText`或resource内容。字段仍是caller声明的用户可控线索，不是认证或DLP证明。

---

### 3.7 command hook process lifecycle（#10100 merged）

#10100 最终实现把 command hook 的 ownership 从直接 child 提升为受控进程树。POSIX spawn 使用 detached process group；timeout/cancel 先向 group 发送 SIGTERM，最多等待 2 秒，再对仍存活 group 发送 SIGKILL。root child 先 close 不会取消 escalation，完成路径对 child close 与 stdout/stderr drain 最多再等待 1 秒，超时后主动 destroy stream，避免孙进程持 pipe 让 hook 无界悬挂。

HookRunner 维护活跃 process-group registry，并在 SIGHUP、SIGINT、SIGQUIT、SIGTERM 与父进程退出时同步兜底清理。Windows 通过绝对 `%SystemRoot%\System32\taskkill.exe /f /t /pid` 回收 tree，taskkill 受 2 秒上限约束，失败时回退直接 child kill。清理幂等，且不使用 `ChildProcess.killed` 作为退出证明。

POSIX 主动逃逸进程组和 Windows/Linux 实机行为仍未在该 PR 中验证，因此回收保证只覆盖 owned process group 与已知平台机制。

### 3.8 fire-and-forget supervisor ownership（#10288 merged）

#10288 已合入，在 #10100 的父退出清理上补一条事件契约例外：`MessageDisplay`、`StopFailure` 和 `SessionDelete` 本来就忽略输出并允许在 Qwen 退出后完成。Qwen 先把完整输入写入 mode-0600 临时文件，再启动 detached、unref 且标准流独立的 Node supervisor；supervisor 启动真实 hook、持有 timeout，并在 POSIX 上持续监督 owned process group，即使根进程先于后代退出也不会提前结束监督。

显式 AbortSignal 会转发给 supervisor 并继续回收完整进程树；用户 `NODE_OPTIONS` 只从内部 supervisor 环境移除，真实 hook 启动时恢复。普通 `async:true` hook 继续捕获输出并保持 process-scoped。该实现只改变三个 output-ignored 事件，不能推广到任意 async hook。

### 3.9 supervisor hardening 关闭方案（#10512 closed）

#10512 在关闭前尝试补齐 #10288 的非阻塞 hardening：拒绝非正数/非有限 timeout、给 Node eval argv 增加 `--`、从内部 supervisor 隔离 `NODE_OPTIONS`/`LD_PRELOAD`/`DYLD_INSERT_LIBRARIES` 并仅向真实 hook 恢复、对齐 Windows taskkill fallback，以及让 deadline 当前 turn 已送达的自然 exit 0/124 优先于 timeout。

该 PR 已关闭未合入。当前 `main` 只包含 #10288 的 supervisor/input/process-group 生命周期，不应把 #10512 的 timeout validation、loader env 隔离、near-deadline 判定或 Windows parity 写成已落地行为。

---

## 4. 关键代码路径

| 路径 | 作用 |
|---|---|
| `packages/core/src/hooks/` | `UserPromptSubmit` payload schema、hook runner 与测试。 |
| `packages/core/src/config/config.ts` | hook 配置/schema 装配。 |
| `packages/core/src/core/client.ts` | prompt lifecycle 与 submitted prompt 传递边界。 |
| `packages/cli/src/ui/` | fresh `UserQuery`、restore/deferred、large paste 与 cancellation ownership。 |
| `integration-tests/interactive/submitted-prompt-provenance.test.ts` | 真实交互 hook E2E，验证 expansion boundary 与 ToolResult 省略。 |
| `docs/users/features/hooks.md` | 用户可见 hook 字段文档。 |
| `docs/design/submitted-prompt-provenance.md` | 字段语义、兼容性与省略条件设计。 |
| `integrations/external-context/src/auto-recall.ts` | #7877 的 Auto Recall hook consumer，使用 `submitted_prompt` 作为唯一 provider query 来源。 |
| `packages/web-shell/client/App.tsx`、`components/ChatPane.tsx`与`hooks/useQueuedPrompts.ts` | #11455 merged WebShell producer；在提交边界捕获原始composer文本并与prepared/queued payload分开传递。 |
| `packages/cli/src/serve/routes/session.ts`、`serve/acp-http/dispatch.ts`与`packages/acp-bridge/src/bridge.ts` | 消费public声明、剥离可伪造metadata，并只从受信任request context重建private声明。 |
| `packages/cli/src/acp-integration/session/Session.ts` | 仅在fresh、非channel、非空白显式声明上向Hook发布`submitted_prompt`。 |
| `packages/core/src/hooks/hookRunner.ts` | #10100 merged command hook process-group registry、TERM→KILL、bounded close/stdio drain；#10288 merged mode-0600 input staging、detached supervisor 与 abort forwarding；#10512 closed hardening 不计入运行时。 |
| `packages/core/src/hooks/hook-runner.process.test.ts` | #10100 真实进程树/信号/orphan 测试；#10288 merged explicit/natural parent exit、timeout、root-before-descendant、5 MiB input 与 cleanup 测试。 |

---

## 5. 验证方式

PR #7762 覆盖 Core 测试、CLI 测试、build、bundle、typecheck、lint，以及真实 interactive command-hook E2E。E2E 的关键断言是：hook 能看到提交原文投影，但 `prompt` 仍保持扩展后的模型输入；ToolResult 与其它非 fresh user submission 不能误填 `submitted_prompt`。

PR #7877 追加 external-context auto recall E2E，验证 `@file` expansion 不会送到 provider，但模型上下文仍能看到 expanded file 与 retrieved context；同时覆盖 missing/invalid `submitted_prompt` no-op、root containment、query bounds、timeout fail-open 与 context envelope budget。

PR #11455 最终声明root build/bundle/typecheck/lint/format、五个WebShell suite共1,383项及50项定向backend测试通过；重建daemon的九个场景覆盖显式/缺失/非法声明和tool-result continuation只检索一次。早期869项Session与Holo结果早于显式声明修正，只作为历史证据。本次核对merged head、38个changed files与最新`main`落点，未复跑或连接真实provider。

PR #10100 最终声明 49 项 hook 测试以及聚焦 build/typecheck/lint/format；真实进程 harness 在 macOS 验证孙进程、root early-exit、TERM 无响应和 stream drain。#10288 最终声明 Core build/typecheck、776 项 hooks 测试和 changed-file checks，另验证显式/自然 parent exit、timeout、root-before-descendant、5 MiB input、exit 124、`NODE_OPTIONS` 隔离、0600 staging 与 cleanup。#10512 closed 方案声明 786 项本地 hooks 测试、93 项 focused HookRunner 测试与 5/5 deadline probe，但不能替代 merged 证据。Windows/Linux 尚未验证。

---

## 6. 涉及 PR

| PR | 状态 | 子主题 | 作用 |
|---|---|---|---|
| [#7762](https://github.com/QwenLM/qwen-code/pull/7762) | MERGED | submitted prompt provenance | 给 `UserPromptSubmit` 增加 optional `submitted_prompt`，TUI fresh `UserQuery` 捕获扩展前文本投影，恢复/取消路径保留可证明 provenance，不能证明的 producer 省略字段。 |
| [#7877](https://github.com/QwenLM/qwen-code/pull/7877) | MERGED | external context auto recall | 用 `submitted_prompt` 作为 external-context auto recall 的唯一 query 来源，返回 user-layer untrusted `additionalContext`，并保持 `prompt` / hook order / chaining 兼容。 |
| [#10100](https://github.com/QwenLM/qwen-code/pull/10100) | MERGED | command hook process lifecycle | 最终实现于 POSIX 管理独立 process group、TERM→KILL 与 bounded drain，在 Windows 使用有界 taskkill tree，并给父进程退出/信号增加幂等兜底清理。 |
| [#10288](https://github.com/QwenLM/qwen-code/pull/10288) | MERGED | fire-and-forget hook lifecycle | 最终让三个 output-ignored 事件使用 staged input + detached supervisor；普通 async hook 保持 process-scoped，显式 cancellation 继续回收 owned tree。 |
| [#10512](https://github.com/QwenLM/qwen-code/pull/10512) | CLOSED | surviving supervisor hardening | 关闭前方案覆盖 timeout/argv/loader env/Windows fallback/deadline race；未合入，不属于 `main`。 |
| [#11455](https://github.com/QwenLM/qwen-code/pull/11455) | MERGED | ACP submitted prompt provenance | WebShell和显式opt-in客户端逐请求声明原始文本，daemon/bridge建立public-to-private trust边界，Session只对fresh、非channel、非空白声明发布optional字段。 |

---

## 7. 已知限制 / 后续

1. **字段不保证存在**。`submitted_prompt` 是 provenance 线索，不是所有 hook payload 的必填字段；consumer 必须继续兼容缺失。
2. **image-only 与 machine-generated turn 不提供原文投影**。这些路径没有同样明确的 fresh text submission，当前选择省略而不是猜测。
3. **large paste 是 compact projection**。hook 看到的是占位式投影，不是完整大段粘贴内容；这是为了与现有大粘贴处理和数据最小化保持一致。
4. **`submitted_prompt` 不是安全认证**。#7877 证明它可作为 provider query 来源，但 hook 仍必须把字段视为用户可控文本，不能把它当权限证明。
5. **#10100/#10288 已合入，#10512 已关闭未合入**。process-group ownership 与三个 fire-and-forget 事件的 supervisor 例外已进入 `main`；外部 SIGKILL 可能留下 staged input/独立 group，主动逃逸 group 的后代也不在回收保证内。#10512 的额外 hardening 不能视为已落地。
6. **#11455已合入但producer仍须显式声明**。daemon/ACP不会从普通request text或display projection推断`submitted_prompt`；channel human/automation因共用marker在当前版本都被排除，单个Auto Recall profile仍只绑定一个repository root/scope。

_按个人 PR 口径更新于 2026-09-11_
