# Managed 普通客户端、交互与事件投影

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

公开JSONL HTTP已重基并合入main，UI候选尚保留旧stack；公开入口落地不等于UI交付或二者兼容已验收。Rules GET/POST公开导入仅本地/SSH候选。关闭的live-overlay测试只调整测试时间基准，不是本轮生产列表或ETag修复。

对照main `7efe2f06b0be`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23436](https://github.com/QwenLM/qwen-code/pull/23436)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23436|PR #23436]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。
- [#23583](https://github.com/QwenLM/qwen-code/pull/23583)（closed）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23583|PR #23583]]。
- [#23733](https://github.com/QwenLM/qwen-code/pull/23733)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23733|PR #23733]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

Managed创建/切模型UI依据options提供tier、toggle或none，能力缺失不展示；切换保目标支持的原effort并验revision/响应。JSONL导入对话框、HTTP与worker编排仍open，无本轮浏览器或上传验收。readonly delegation Task ID不替代授权。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23367](https://github.com/QwenLM/qwen-code/pull/23367)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23367|PR #23367]]。
- [#23401](https://github.com/QwenLM/qwen-code/pull/23401)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23401|PR #23401]]。
- [#23424](https://github.com/QwenLM/qwen-code/pull/23424)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23424|PR #23424]]。
- [#23433](https://github.com/QwenLM/qwen-code/pull/23433)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23433|PR #23433]]。
- [#23436](https://github.com/QwenLM/qwen-code/pull/23436)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23436|PR #23436]]。
- [#23490](https://github.com/QwenLM/qwen-code/pull/23490)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23490|PR #23490]]。
- [#23497](https://github.com/QwenLM/qwen-code/pull/23497)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23497|PR #23497]]。
- [#23510](https://github.com/QwenLM/qwen-code/pull/23510)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23510|PR #23510]]。
- [#23523](https://github.com/QwenLM/qwen-code/pull/23523)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23523|PR #23523]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

Task投影只读增加委派target Session/Turn ID，不形成新执行入口。instructions GET沿Session读权；PUT需feature/capability，绑定Workspace还需operator，并按revision/receipt替换。创建/消息additional_instructions按各自原准入冻结；这不是新增WebShell UI。client-files在service/store两侧校验序列化大小，默认60KiB、硬上限16MiB-1。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。
- [#23146](https://github.com/QwenLM/qwen-code/pull/23146)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23146|PR #23146]]。
- [#23183](https://github.com/QwenLM/qwen-code/pull/23183)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23183|PR #23183]]。
- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。
- [#23343](https://github.com/QwenLM/qwen-code/pull/23343)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23343|PR #23343]]。


## 恢复阻塞通知、Worker迁移与Shell环境最终范围，2026-12-30

WebShell将turn.recovery_blocked映射context_changed并刷新恢复查询，不造终态。发布Agent可见模型options放开了内建ID限制；委派目标ID、精确取消与跨WorkspaceAction边界仍只有设计。

对照main `84d61dcd9d54`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22950](https://github.com/QwenLM/qwen-code/pull/22950)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22950|PR #22950]]。
- [#22956](https://github.com/QwenLM/qwen-code/pull/22956)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22956|PR #22956]]。


## 平台扩展包、动态模型目录与外部Worker恢复，2026-12-29

batch-get按Session微任务合批、最多20 item ID并共享同ID waiter；逐项limit与明确404旧路由可回单查，单个取消不影响其他waiter。question开关缺省true、false固定进durable定义，直接调用也按denied而非只隐藏声明。

对照main `f085d2da444b`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#22790](https://github.com/QwenLM/qwen-code/pull/22790)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22790|PR #22790]]。
- [#22791](https://github.com/QwenLM/qwen-code/pull/22791)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22791|PR #22791]]。
- [#22794](https://github.com/QwenLM/qwen-code/pull/22794)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22794|PR #22794]]。
- [#22806](https://github.com/QwenLM/qwen-code/pull/22806)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22806|PR #22806]]。
- [#22943](https://github.com/QwenLM/qwen-code/pull/22943)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-22943|PR #22943]]。


## W52独立周更复核，2026-12-28

原question准入现在还受Session级结构化问题开关约束；关闭值需Harness支持对应能力。恢复recheck仍面向原公开Turn与原native input，202只是请求被接纳，不等于已ready/清理完毕；未执行浏览器、SDK发布或部署验收。 当前document runtime基线已继续调整为2180518；原两次预算PR的数值保留历史，不是本轮实测。

对照main `aec49460549d`；旧日期段落保留原时点，本段校准当前状态。仅核对固定head、完整diff/changed files、main及文档/源码静态检查；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22497](https://github.com/QwenLM/qwen-code/pull/22497)（open）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22497|PR #22497]]。
- [#22656](https://github.com/QwenLM/qwen-code/pull/22656)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22656|PR #22656]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22748](https://github.com/QwenLM/qwen-code/pull/22748)（merged）：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22748|PR #22748]]。


## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

重命名不启动Harness，stats.unavailable修正transcript-stub文案；document字节基线按PR记录校准，不代表本轮实测。旧版本PR已closed，最终0diff，本页只留历史观察，不能由相同版本推断其合入。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22492](https://github.com/QwenLM/qwen-code/pull/22492)（merged）：原questionsAdmitted一律排除Hook/MCP，使这些Session不能走持久question Action向用户确认。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22492|PR #22492]]。
- [#22542](https://github.com/QwenLM/qwen-code/pull/22542)（closed）：此前候选希望独立递增API契约版本号；当前关闭快照的head/base比较已为空，仅保留历史单行变化。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22542|PR #22542]]。
- [#22651](https://github.com/QwenLM/qwen-code/pull/22651)（merged）：SQL标题已经持久化，通知一个没有Turn的Session却产生新claim demand，没人消费reservation。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22651|PR #22651]]。
- [#22656](https://github.com/QwenLM/qwen-code/pull/22656)（merged）：main的导出JS变化让固定byte baseline落后，预算门禁需要和当前构建输入对齐。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22656|PR #22656]]。
- [#22663](https://github.com/QwenLM/qwen-code/pull/22663)（open）：Plan准入按是否有Hook/MCP整体排除，配置owner空闲仍阻止政策修改；Hook allow不能替代用户批准退出Plan。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22663|PR #22663]]。
- [#22707](https://github.com/QwenLM/qwen-code/pull/22707)（open）：已有历史的Session末次Turn容量不足未提交时，恢复只看最后SQL终态，找不到Harness可能仍持有的前一input。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22707|PR #22707]]。
- [#22730](https://github.com/QwenLM/qwen-code/pull/22730)（merged）：Hosted截断工具响应提示本地输出文件不可靠，模型需从当前Session已提交结果中按页重读完整文本。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22730|PR #22730]]。
- [#22748](https://github.com/QwenLM/qwen-code/pull/22748)（merged）：Usage & Time不可用提示沿tokenUsage键被transcript-stubbed，导出/消息bundle得不到正确文案。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22748|PR #22748]]。


## 保存回复、扩展包降级与导入持久化候选，2026-12-27

北京时间12-26新增14个本人PR；W52累计113个，107 merged / 5 open / 1 closed，对照main `165a77199976`。107个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22488](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22488.md)、[#22492](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22492.md)、[#22497](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22497.md)、[#22519](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22519.md)、[#22520](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22520.md)、[#22542](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22542.md)。

ACP/WebShell原已保存回复在接管后保留，未保存尾部仍可撤回。扩展包预览明确workflows不运行；错误可含受限reasons。question Hooks/MCP方案仍open，只有用户能回答，PermissionRequest allow不代答。OpenAPI main已1.171.0与版本PR仍open分开记。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Hook恢复、步骤交接与私有导入worker，2026-12-26

北京时间12-25新增27个本人PR；W52累计99个，97 merged / 1 open / 1 closed，对照main `e6b407567514`。97个merge commit均在main ancestry内；open按固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)、[#22347](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22347.md)、[#22348](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22348.md)、[#22361](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22361.md)、[#22454](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22454.md)。

ACP/WebShell展示原提交轮次usage与毫秒duration；缺input/output历史不填零，取消无回复用取消行elapsedMs。内部events/push精确允许无client identity，原writer/Session fence不删。私有JSONL start不是公开上传UI；Event Inbox标签仅测试断言调整。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## External恢复、Drain交接与历史读优化，2026-12-25

北京时间12-24新增16个本人PR；W52累计72个，69 merged / 2 open / 1 closed，对照main `dbc335a20804`。69个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22011](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22063](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22095](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)、[#22165](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22165.md)、[#22185](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22185.md)、[#22252](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22252.md)、[#22303](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22303.md)。

latency fixture等待公开客户端看到首帧才放第二delta，5秒超时仅为测试防挂，不是产品节拍。主干扩展恢复与内部ingest不改变公开SSE身份；JSONL仍只有Core流式规划候选，新增严格tool pairing、恢复计数歧义拒绝等，并无上传服务或导入UI。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 数据库时钟、流式降载与常驻事件，2026-12-24

北京时间12-23新增27个本人PR；W52累计56个，53 merged / 2 open / 1 closed，对照main `b9013c266de4`。53个merge commit均在main ancestry内；open按各自固定head，不作main承诺。本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)、[#22003](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22003.md)、[#22011](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22011.md)、[#22063](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22063.md)、[#22095](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22095.md)、[#22103](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22103.md)、[#22140](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22140.md)、[#22144](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-22144.md)。

Hosted首text/thought仍立即flush，两秒后窗口200→500ms；provider字节前8read立即，其后最长200ms目标64KiB；OpenAI/Anthropic只合已解码纯text或thought，不跨usage/finish/tool。公开SSE不因旧内部Java消费路径删除而移除。候选JSONL仅规划public/hot输出，无上传API或成品导入UI。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 合批恢复、增量schema与Session配置，2026-12-23

北京时间12-22新增17个本人PR；W52累计29个，28 merged / 0 open / 1 closed，对照main `82fca851cb9e`。28个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变原PR范围与创建周。

[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)、[#21872](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21872.md)、[#21873](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21873.md)、[#21875](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21875.md)、[#21876](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21876.md)、[#21891](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21891.md)、[#21912](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21912.md)。

user-messages/{messageId}是actor+Session visibility+Workspace READ的只读Receipt，claimed+terminal映射recovery_blocked，consumedSequence只给consumed；不claim/启动Harness。external已发布root可选择审批，但无public children，external shell仍仅default/auto-edit。推理强度的API/provider类型与读回同步，不表示新增可见UI控件。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Journal合批、writer再准入与可选诊断候选，2026-12-22

北京时间12-21新增12个本人PR，归W52；9 merged / 3 open / 0 closed，对照main `932f68e11bf2`。9个merge commit均在main ancestry内；本节替代较早日期的重叠现状，不改变各PR原始范围和创建周。

[#21694](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21694.md)、[#21702](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21702.md)、[#21739](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21739.md)、[#21748](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21748.md)、[#21800](../../weekly-report/2026-12-21_2026-12-27/implementations/pr-21800.md)。

21694只在附件拒绝或审批变化确需时读active Turn，external/不支持附件仍拒绝。21702响应走Turn command专用operation读取。21800候选公开投影支持双存储，页字节上限不变，不构成无限大历史页面或JSONL导入交付。21739候选缺失计时返回null而非0，traceId规则独立。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 压缩历史投影、诊断写入与大消息候选，2026-12-21

北京时间12-20新增10个本人PR，8 merged / 2 open；W51累计77 merged / 2 open / 0 closed，对照main `9d26a8cc75d1`。77个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#21335](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21335.md)、[#21505](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21505.md)、[#21516](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21516.md)、[#21530](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21530.md)、[#21545](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21545.md)、[#21562](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21562.md)。

21545改变模型context资源读取，不删除完整public历史。21562候选只在tail可与同一activeTurn拼接时让ACP从covered cut接流；阻塞事件/未知Turn仍等待，跨页漂移有界还原，帧/连接身份保留。21530公开/WebShell导入端点仍是设计。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#21317](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21317.md)、[#21335](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21335.md)。

guidance debug从结尾claim开始到下一回复首文本/ended，Session/prompt身份不变，assistant先于guidance提交。它不是composer入队到显示的完整延迟；claim重试不新建Turn或message identity。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## guard锁序、分组Hooks与JDBC最终范围，2026-12-19

北京时间12-18新增7个本人PR，6 merged / 1 open；W51累计61 merged / 1 open / 0 closed，对照main `a13497a89386`。61个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)。

原dev的async Hook提前回答现已进入main，客户端仍须读后续状态，running不是结果成功。250ms兜底与快速命令同RTT结算保留，原取消和进程owner证明没有被早答替代。既有ACP元数据读取和tenant/actor边界不变。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 元数据快读、事件锁域与分支迁移，2026-12-18

北京时间12-17新增8个本人PR，7 merged / 1 open；W51累计52 merged / 3 open / 0 closed，对照main `a644f4695a81`。merged中50个在main，2个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20953](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)、[#20960](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20960.md)、[#21081](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-21081.md)。

ACP resume/context/context_usage/artifacts/tasks及若干元数据前置改专用读取，授权仍执行，但不会附带实时Harness恢复投影；新工作继续原完整准入。20953已合入main，client-files单次读/清理改SUPPORTS，注册/交付多步写仍有原事务；侧查询快prefix不作为mutation授权。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## seal预算、游标推送与锁优化候选，2026-12-17

北京时间12-16新增10个本人PR，7 merged / 3 open；W51累计44 merged / 3 open / 0 closed，对照main `609b4b916fda`。merged中43个在main，1个仅dev分支；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20703](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20856](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20856.md)、[#20889](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20889.md)、[#20953](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20953.md)。

Thought/text等公开更新继续原节拍；仅无update/_meta的managed_journal_event可延后，未知类型按公开处理。async Hook提前回答只合dev分支，结果仍需后续状态，main未交付。client-files的SUPPORTS轮询和side-query context快路属于20953 open diff，不作为现行客户端承诺。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 恢复镜像、流式收尾与Boot验收边界，2026-12-16

北京时间12-15新增14个本人PR均merged，W51累计37 merged / 0 open / 0 closed；对照main `cab776b00ca8`。本节替代旧日期重叠现状，保留原PR范围；四个原候选已合，历史候选措辞只记录旧快照。

[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)、[#20688](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20688.md)、[#20690](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20690.md)、[#20703](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20703.md)、[#20724](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20724.md)。

Stop草稿乐观流式，阻断则撤回再续轮；有资格MessageDisplay仍缓冲。临时Thought映射agent_thought_chunk，text映射agent_message_chunk，共序号/anchor；thought-only不让最终可见回复被误去重。final output复用流UUID且避免双写。工具详情设计校准的是现有notes/缓存和edit/write兜底，不是新生产接口或error字段展示。Trace响应关联已合，traceId不构成授权。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20386](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20386.md)、[#20393](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20393.md)、[#20467](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20467.md)、[#20486](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20486.md)、[#20536](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20536.md)、[#20544](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20544.md)。

Managed终态工具卡片的通用及内置详情渲染路径可按Session/clientId读原保存详情，标注输入过大/结果缺失/媒体省略；20486再以loader/callId/status/revision缓存成功结果。ACP P2-c-web接ticket WS、模式/问题/附件等能力，20536才把auto设默认并挂上local-files同连接桥；不是通用WS代理或完整Daemon API。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## W50独立周更复核，2026-12-14

北京时间12-14周一上午独立复核12-07至12-13完整创建周：99个 @doudouOUC PR，98 merged / 0 open / 1 closed；main `87934284a4e4`。本节替代较早日期的重叠现状，保留原始PR范围和历史正文。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#20231](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20268](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20268.md)。

当前WebShell由ManagedTrajectoryView把Managed transcript、事件和executor diagnostics适配到共用TrajectoryPanel；按provider.storageKey/sessionId隔离并传clientId。没有记录的历史model timing/每轮tokens保持缺失，不推导为0；cursor失效/stream gap走重同步。原saved tool details仍是有界读取。审批config options复用服务端实际profile能力，而非固定展示全部模式。

本次只复核完整PR inventories/diff、固定heads及最新main并执行文档/源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、浏览器、provider或性能验收。


## ACP控制扩展、空闲降载与boot租约提案，2026-12-14

北京时间12-13新增15个本人PR，均merged；W50累计99个，98 merged / 0 open / 1 closed；main `b096fb3f1544`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#20208](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20208.md)、[#20231](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20231.md)、[#20233](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20233.md)、[#20268](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20268.md)。

ACP P2-b新增异步btw/recap/shell和虚拟Workspace文件方法，P2-c有浏览器单次ticket、仅local-files同socket复用及_qwen/notify。工具详情扩展到有原记录且预算可读的通用调用，明确input/result/error/media状态；不是任意文件/MCP授权或完整Daemon对齐。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#20047](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20047.md)。

本轮只在Managed HTTP内部claim分流及Harness报告中改变控制面路径；纯Python CLI SDK的验证/管道/Query修正在SDK专题，不冒充新增Managed API或发行。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 指令固定、热路径降载与临时文本对账，2026-12-12

北京时间12-11新增13个本人PR，均merged；W50累计71个，70 merged / 0 open / 1 closed；main `d55e7fb88be6`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19917](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19917.md)、[#19975](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19975.md)。

公开Workspace与me instructions API使用原Tenant/actor，operator sync不是公开业务凭据入口。既有非空pin不会随设置自动更新，空pin会再解析。临时文本收敛到原public事件与stream.reconciled，客户端不能据此承诺逐token历史永存。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## 后台Trace、存储热锁与单次解码边界，2026-12-11

北京时间12-10新增18个本人PR：17 merged / 1 open / 0 closed；W50累计58个，56 merged / 1 open / 1 closed；main `7529f257a007`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)、[#19737](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19737.md)。

createWorkspaceSession的Java重载可带小写RFC4122 v1–5 UUID，旧重载仍自动生成；requestDigest和原receipt限定重放，已有跨tenant ID拒绝。未新增公开HTTP/OpenAPI字段，不承诺新全局唯一约束或已验证跨tenant并发。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## Tracing、冷开恢复与P2-a最终范围，2026-12-10

北京时间12-09新增14个本人PR：13 merged / 0 open / 1 closed；W50累计40个，39 merged / 0 open / 1 closed；main `02e2dd895050`。本节覆盖下方旧日期中重叠的现状；关闭方案不算main能力，创建周和历史正文不移动。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

ACP P2-a已合入且最终16文件：bulk按gmt_modified续期/过期、detail才投影细项、paused/recovery_blocked状态与SDK detach合成204已补；有界context/artifacts/tasks与原授权仍保留。旧日期候选描述以本节和最终实现页为准。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## ingest降载、ACP互通与Shell捕获，2026-12-09

北京时间12-08新增11个本人PR：10 merged / 1 open；W50累计26个，25 merged / 1 open / 0 closed；main `ad796ee67cdf`。本节明确覆盖下方旧日期中重叠的现状，保留原PR创建周及独立设计。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)、[#19480](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19480.md)、[#19527](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19527.md)、[#19543](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19543.md)。

ACP P1已合入，HTTP/WS权限请求共用映射；WS合成事件id非持久cursor，无Last-Event-ID也通过generation接管。Shell预览失败不再阻止退出结算。P2-a仅open方法子集，context/artifacts/tasks投影有边界，不能视为完整Daemon parity。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


## W50首日：请求围栏、ACP与Hook输入，2026-12-08

北京时间12-07新建15个本人PR：13 merged / 2 open / 0 closed；主干对照 `5afe3392f9e7`。两个未合入PR仅登记当前open diff，本节覆盖下方旧日期中重叠的现状，不移动原创建周。

[#19391](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19391.md)、[#19396](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-19396.md)。

主干ACP P0以HTTP POST+SSE支持会话list/resume/close、模式/模型配置及工具/计划/问题帧，authenticate复用既有HTTP认证，不新增OAuth。P1 open diff才扩10MiB、POST先于GET、session/permission、鲜活context usage与有界WebSocket pumps；不能混成已落地能力或完整Daemon兼容结论。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 验证命令见实现页；历史正文及独立设计保留。


## 请求预算、Turn槽位与模型轮次，2026-12-07

main `03ee6bfaef7f`；12-06新建本人PR新增7个，W49累计87个：84 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19280](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19280.md) 已合入：扩展maxTurns约束模型轮次，原prompt stamp延续恢复预算。

扩展agent maxTurns进入编译contributions与原child descriptor；普通恢复和接管重建模型轮次，旧记录无stamp时保计数回退。不新增plan/auto/bubble执行模式，不修改父审批或默认授权。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## Pull轮询、权限合入与ingest后续，2026-12-06

main `df5fbc2cd0a0`；12-05新建本人PR新增8个，W49累计80个：77 merged / 2 open / 1 closed。本节取代旧日期重叠现状，原创建周与历史保留。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 已合入：默认关闭的策略门与Skill持久激活授权；19242修可写事务。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 已合入：声明/pin/发布者策略交集的MCP trust，显式规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 已合入：子代理模式受声明/父/策略上限，includeSubagents显式查询。

19169/19173/19176已合入，旧日期中的open仅是历史。授权响应以includeMcpTrust/includeSubagents显式选择可选字段，Skill先持久激活；客户端有诊断/类型并不代表策略默认授权或发行验收。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期及独立调度设计保持原文。


## 锁优化后续与扩展权限边界，2026-12-05

main `e474234acb96`；12-04新建本人PR日更，新增10个，W49累计72个：68 merged / 3 open / 1 closed。本节取代旧日期重叠现状，保留原PR和创建周。

[#19169](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19169.md) 当前open diff：策略约束的allowedTools与先持久激活；main尚无该能力。

[#19173](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19173.md) 当前open diff：trust须发布者/pin/策略授权，显式审批规则优先。

[#19176](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19176.md) 当前open diff：子代理模式取声明/父/策略最低权限，SQL重验原launch。

[#19178](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19178.md) 已合入：MCP描述与可选发现总预算；不含trust权限候选。

诊断与OpenAPI已支持19178的MCP描述；三项权限候选的公开诊断/类型仅作候选观察。Skill先持久激活，trust须原pin和发布者策略，child mode受父/声明/策略最低权限；不能视为当前main客户端已支持。

本次核对完整changed files/patch、固定PR head与最新main，执行文档/引用/统计及源码静态审计；未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、MCP实进程、Helm/Kubernetes、provider、性能或浏览器验收。以下仅列复核入口。 验证命令见实现页；下方旧日期历史及独立调度设计保留。

## Pull无TCP与多副本部署/恢复，2026-12-04

main `5376e2a4b495`；12-03新建本人PR日更，新增19个，W49累计62个：60 merged / 2 open / 0 closed。本节取代旧日期重叠现状，保留原PR范围和创建周。

[#19060](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-19060.md) 已合入：持久claim/hash恢复后向原holder尽力取消，无新认领。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 已合入：P6统一Hosted Pull，后续main已共享契约/无TCP；非部署验收。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 已合入：SQL ACP多副本关联/代际SSE及最终取消竞态处理；未独立验收。

ACP最终head补ADMITTING取消标记、orphan Turn尽力取消、审批ID回读与有界清理。公共Session/Turn/Action、签名/tenant/actor及原事件游标仍复用；不是完整ACP协议或本次浏览器/多副本验收。side-query取消和unattached push不创造新执行身份。

本次核对完整changed files/patch、固定PR head和最新main，并执行文档引用/统计/源码静态审计。未运行产品测试、build/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、性能或浏览器验收。 验证入口见实现页，旧日期历史及独立调度设计保留。

## P5交付与P6/ACP/内存候选边界，2026-12-03

main `d6a7128438d7`；本节为12-02新建PR日更，取代下方旧日期重叠现状，不改原PR范围或创建周。新增15个本人PR，W49累计43个：39 merged / 4 open / 0 closed。

[#18924](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18924.md) 已合入：unbound 创建仅重试真正 deadlock victim，保原 receipt/actor/digest。

[#18930](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18930.md) 已合入：pull-only 大包走交付时签名对象链接，原准备链与容量/期限保留。

[#18948](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18948.md) 当前 open diff：已有 Pull-only 重构代码和配置清理，main 尚未删除 Push。

[#18955](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18955.md) 当前 open diff：SQL连接/原请求关联、代际SSE与客户端重连；main仍进程内ACP试点。

main ACP仍进程内文本/permission pilot。18955候选已实现SQL原prompt/Action关联、SSE代际与Last-Event-ID恢复、签名代理和有限重连，不重提prompt；尚无本次跨副本/browser验收。18981候选扩外部Workspace/独立scratch冷接管；main仍external-files限定。

本次核对完整 changed files/patch、固定 PR head 与最新 main，并执行文档引用、统计及源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、OSS、Kubernetes、provider、性能或浏览器验收。各验证入口见对应实现文档，保留下方旧日期历史及独立调度设计。

## P3/P5后续实现、ACP与CI边界，2026-12-02

main `0155cf6e140f`；本节为12-01新建PR日更，取代下方旧日期重叠现状，不改原PR范围/创建周。新增16个本人PR；W49累计28个，27 merged / 1 open / 0 closed。

[#18816](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18816.md) 已合入：attached 无 prompt 状态读最多等2秒 cleanup，不改变 busy/cleanup 准入。

[#18825](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18825.md) 已合入：空池pull-only、首poller契约、可选readiness贡献及默认120秒claim期限。

[#18849](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18849.md) 已合入：认证HTTP/SSE ACP文本/permission试点，显式WebShell开关；多副本/完整协议待验。

[#18870](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18870.md) 已合入：holder上的side-query/client-files，路径限定剥凭据、原身份与nonce派生恢复。

ACP公共认证POST/GET/DELETE /acp复用MA Session/Turn/Action；WebShell仅显式acpConversationCwd+baseUrl启用文本/permission试点。原REST保留；断流重连load但不自动重提，结构化question/完整ACP方法/stdio直连与多副本无缝接管未交付。

本次完整核对 changed files/patch、固定 PR head 与 main，执行文档引用/统计/源码静态审计；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、provider、性能或浏览器验收。 保留下方旧日期历史与独立调度设计。

## P1.2接线、P3前两步与外部Runtime恢复，2026-12-01

main `347961396523`；本节按11-30创建窗口整理，重叠现状取代下方旧日期“holder尚未接线”等口径，保留各PR原范围与历史。W49新增12个本人PR，均merged main；不移动旧周PR。

[#18690](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18690.md) 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。

[#18708](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18708.md) 已合入：ingest/能力门下允许池外poller，既有holder在关claim后仍可收请求。

[#18725](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18725.md) 仅测试合入：开启pool使surface门真正挂载work routes，不改生产准入。

[#18737](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18737.md) 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。

[#18751](../../weekly-report/2026-11-30_2026-12-06/implementations/pr-18751.md) 已合入：external-files冷副本attest/adopt原Session，无新acquire或常规请求重派发。

P1.2现在有SDK注入→SQL请求→私有poll→原loopback→reply链路；pull-held的原stream入口改为先交Turn lease再events/push，取消保holder并跨Java节流。池外poller须ingest/能力门，poll文档缓存60秒，45秒停滞停止writer续租；共享Bearer仍属同信任域。client-files注册不能恢复token而拒走通道，side query/包准备和无live holder的lifecycle仍有push依赖。不是全局无Java执行、逐实例认证或已完成部署验收。

本次仅完整changed files/patch、固定源码、文档/命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、Hosted、RocketMQ、Kubernetes、业务provider、性能或浏览器验收。保留原设计文件和旧日期内容；合入不等于默认开启或本次独立通过。

## 公开目录与holder调用边界，2026-11-30 周更

main `a4429a752137`；独立复核北京时间11-23至11-29完整创建周。本节取代下方同日凌晨及更早日期的重叠现状，旧日期和固定PR原范围保留。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md)固定head仍为候选：full poll、凭据恢复、CLI unary executor等不等于完整P1.2。最新main已另行具备ma_harness_request/JDBC生命周期原语和HostedHarnessClient.Builder.httpClient通用注入，但生产work poll/reply与holder transport尚未接线，也没有holder-channel/1广告；不能再说main完全没有请求表或通用注入入口，也不能反推完整通道可用。

公开GET Session skills沿用WebShell读授权/no-store与metadata-only目录；Java harness-pull/event-ingest仍默认关闭，CLI work URL与instance为显式opt-in。此处不修改安装、模型执行或权限规则。

本次只做完整周分页、PR文件/patch与源码、格式/引用/命令静态复核；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。后续main事实不倒算为本周PR原始diff，也不新增窗口外/其他作者PR条目。

## P1.1 CLI、公开 Skills 与 P1.2 候选，2026-11-30

main `e890893740a8`；本节整理11-29日更，重叠状态和能力取代旧日期口径。

[#18626](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18626.md) 已合入：opt-in CLI广告/轮询、容量门、reservation去重与self-load，补齐P1.1；非P1.2去直连。

[#18671](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18671.md) 仅测试合入：双Java故障、批次重放/乱序、取消及stream/ingest事件等价定义；无本次测量结果。

[#18674](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18674.md) 已合入：公开GET skills复用WebShell目录和读授权/no-store，仅metadata，不启动Harness。

[#18682](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18682.md) 当前open：request持久化/凭据恢复、full poll与CLI executor已有代码，但feature广告/Java transport/reply面未齐。

18626已补work-pull/1广告与实际CLI loop：显式work URL/instance、cold-open余量、Bearer/契约、self-load、原reservation去重；Java harness-pull仍默认关闭，配置匹配后P1.1成立。18624隔离慢attempt并保同boot串行；18650仅给出跨Java/健康双Harness测试定义，P1.1仍可直连静态成员。此处取代旧日期“CLI poller尚缺”，不等价P1.2。

18682当前open diff不是空schema：有placement-fenced JDBC request、凭据redact/restore、full poll/显式pullHeld及CLI unary executor/events-push/watchdog；但未广告holder-channel/1，Java/SDK transport、reply HTTP和完整holder路由仍未接齐，不能承诺非成员/全量stream-free P1.2。

公开GET Session skills与旧WebShell POST共用READER_ACTOR/当前读授权和no-store目录，仅names/descriptions；初始/active配置来源沿用既有服务，不触发安装、Runtime/Harness或SDK发行。

本次仅文件/diff、源码、引用、格式和命令静态核验；未执行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、业务provider、性能或浏览器验收。P1.1/P4测试合入不等于本次独立通过，旧日期史料与现有设计保留。

## fresh ingest、P1 服务端与 GC MQ，2026-11-29

main `885bdc7f26ad`；本节更新11-28日更，重叠能力、配置与路径取代下方旧日期口径。

[#18592](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18592.md) 已合入：默认关闭P1.1私有poll/claim与30秒push fallback；当前CLI poller和P1.2 holder通道仍未实现。

P1.1的30秒DB reservation、私有poll、静态成员容量门与30秒push fallback已合；harness-pull.enabled默认false。当前CLI/Core没有work-pull/1广告或poll loop，P1.2 holder-channel/请求回复表和未配置成员仍仅设计，不能把服务端片段说成已运行的完整pull或取消Java直连。

本次仅完整diff/文件、源码、引用、格式和命令静态核验；未运行产品测试、构建、typecheck、CI、MySQL、RocketMQ、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及现有调度设计，createdAt归属周不变。

## 共享 Broker 入口与事件 ingest 前两片，2026-11-28

main `95502a5c27b9`；本节更新11-27日更，重叠状态、配置和路径取代下方旧日期口径。

[#18497](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18497.md) 已合入：Broker迁入Spring私有listener，保token/容量门，移除专用socket配置并更新本地两端口和chart origin。

Broker已复用Spring私有HTTP面，保Bearer与32线程/64排队、8MiB门；非loopback公共绑定要求隔离internal listener。专用host/port配置不再使用，chart Broker与Store同loopback8081，managed-local读取兼容旧brokerPort但只分配两端口。代理可达性与目标部署未实测。

本次仅文档/源码静态核验，未运行产品测试、构建、typecheck、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留旧日期史料及已有调度设计，不改createdAt周归属。

## 多实例恢复与停靠释放，2026-11-27

main `afcc98595ac6`；本节更新11-26日更，重叠状态/实现取代下方旧日期观察。

[#18426](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18426.md) 已合入：SQL哈希ticket、DB时钟30秒和条件DELETE单次消费；upgrade重读binding，配额是软预算。

[#18431](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18431.md) 已合入：200ms固定延迟批读订阅Session水位，通知后按原cursor回SQL；非消息总线或延迟SLA。

[#18440](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18440.md) 已合入：私有认证下无client只读status，2秒有界和精确placement/prompt核对；不加载或接管Session。

本次仅文档/源码静态核验，未执行产品测试、构建、CI、MySQL、Hosted、Kubernetes、provider、性能或浏览器验收。保留完整旧日期史料和createdAt周归属，不采用旧段状态作为当前承诺。

## S8a、职责拆分与验收边界，2026-11-26

main `be11490df47e`；本节更新11-25日更。

[#18247](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md) 当前open：命名请求/DTO、分页和SSE payload已扩展，保签名、未知写不重试及调用方resync回补。

[#18290](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18290.md) 已合入：16职责模块、原注册顺序/状态作用域与re-export保留；非新协议或pull调度实现。

候选现为命名builder/DTO与SSE payload，不再沿用下方旧日期“全Map”口径；开放schema仍保JSON，分页/重连/Items水位回补由调用者负责，mutation未知结果不自动重试。并非SDK已发行。

本次只做文档与源码静态审计，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。旧日期内容保留，重叠状态/范围/代码路径以上述快照为准，createdAt周归属不变。

## W48 停靠覆盖与客户端边界，2026-11-25

main `f38f6fe7c3e2`；本节新增/复核11-24日更范围。

[#18132](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18132.md) 已合入：本地未准入取消查询 Session 最后 accepted input，只按完整 cleanup 证据定向 recheck，缺证据保持保守。

[#18212](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18212.md) 已合入：仅本地未准入取消允许旧cleanup欠账，保锁/准入识别和后续清理证明。

[#18247](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18247.md) 当前open：公开Java客户端与签名transport/SSE候选，写入不自动重试，分页/重连由调用者负责。

Java公开客户端仍候选：caller保幂等键、未知结果不自动重试，SSE resync由调用方回补Items/重连；不是Hosted私有connector的新发行，也不表示Python/TypeScript已有同等封装。

本次仅核完整diff/文件、源码与测试定义，未运行产品测试、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期史料，重叠状态/资格/路径以本节为准，不改变createdAt归属周。

## W48 恢复与停靠覆盖增量，2026-11-24

main `2fef40262f36`；本节更新北京时间11-23创建的个人PR，保留旧日期史料，重叠状态与实现边界以本快照为准。

[#18132](../../weekly-report/2026-11-23_2026-11-29/implementations/pr-18132.md) 已合入：本地未准入取消查询 Session 最后 accepted input，只按完整 cleanup 证据定向 recheck，缺证据保持保守。

本次仅完整diff、源码/测试定义与文档静态核验，未运行产品测试、构建、CI、MySQL、Hosted、provider、OSS、性能或浏览器验收。

## 扩展组件降级已合入，2026-11-22

main `14b52c7e1606`：[#17944](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 已合入最终版（+1468/-20，14文件）：无stage内容准入保完整贡献/摘要，逐包 degradedComponents 从active bundle公开；staged失败不降级、64KiB仍fail-closed。

本次仅核完整 diff/文件、源码与测试定义并静态审计，未运行产品、构建、CI、MySQL、Hosted、OSS、provider、性能或浏览器验收。保留旧日期段，重叠状态、键路径与方案以本节为准，createdAt 周归属不变。

## 版本事实、wake戳与恢复收敛，2026-11-21

main `0ca8266fff86`：[#17866](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17866.md) MarkdownImage只把本地路径/实时加载失败降为可选择文本，保共享isSafeImageSrc、同源asset与document不回显URL/data。selectionClipboard保alt及原Markdown引用；不是浏览器本地文件读取能力。

[#17886](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17886.md) ACTIVE head可凭同turn的native来源terminal、无cached attachment/active Turn/其他durable义务返回ready；SQL终态/缓存空单项不足。recheck typed decline409，其他不可达503并保cause。

[#17944](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17944.md) 当前open无stage时只用内容视图过profile门，保完整贡献/摘要；逐包degradedComponents持久进bundle并从active快照公开。staged失败不降级，64KiB仍fail-closed，不能作为main能力承诺。

本次仅核完整diff/文件、源码与测试定义并做静态审计；未运行产品、构建、CI、MySQL、Hosted、OSS、性能、provider或浏览器验收。保留旧日期段，重叠状态/路径/reader与方案以本节为准，不移动createdAt周归属。

## 恢复前置与默认 Skills，2026-11-19

main `164bb1eb58bb`：[#17703](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17703.md) 已合入：授权发现默认 Skill→原不可变发布→创建 receipt pin；隐藏默认 revision，按已安装配置读目录。 `ManagedSkillCatalogSource` 只在权限/profile/导入 gate 允许时做事务外发现；显式 extensions:[] 跳默认，最多32默认 pin/256目录，编译后512KiB body与联合 UTF-8 预算由同源 entry 校验。`ManagedSkillCatalogService:get` 优先已安装配置、无 revision 才初始 pin；非 invocable/command 不显示，覆盖不全拒绝。V1 ma_extension_package 增 standalone_skill_json/is_catalog_listed，表数46/reader5不变不代表旧 catalog 兼容；自动默认 revision 不进显式 Workspace list。

本次只核 diff、完整文件、源码和测试定义，未运行产品、CI、数据库、Hosted、业务 provider 或浏览器验收。保留后续旧日期段；重叠状态/路径以上述新快照为准，不改变创建周。

## 最终恢复、模型接入与设计边界，2026-11-18

main `b3291cb932b9`：[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) 当前 open diff 的 Public API/Web Shell 迁移仍不能作为 main 能力承诺，兼容入口保留。

[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅 `stack/17247-external-content-base` 功能分支 merged，未在 main，不能作为 main 能力承诺；默认关闭 content-only 受原 actor/writer/config/lineage 约束。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、Hosted、浏览器、真实 provider 或平台验收。下方日期段保留历史；重叠状态、路径与边界以本节为准，不移动 PR 创建周。

## 归档、外部内容与恢复候选，2026-11-17

main `1e455fd68a26`：[#17450](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17450.md) 仅功能分支 merged 的 external content child 仍受默认关闭开关与受限 profile，不应在客户端展示为外部 Shell/完整插件。[#17449](../../weekly-report/2026-11-16_2026-11-22/implementations/pr-17449.md) 仍当前 open diff，不能作为 main 能力承诺：候选补 PublicSession/能力、模型/审批/transcript/文件入口，client 转 /v1/agents，adapter 保组件 camelCase；只为 Session/Turn/Event/Item 做秒转毫秒，事件 data 不改键，其他 family 不重复换算。

候选生成器仅选非 planned Public operation，local proxy 保 traversal 拒绝；旧 WebShell compatibility 入口仍存在，不写成旧 API 已删除。需要实际浏览器 SSE 重连、分页/导出、文件流和认证拒绝验收，本次未执行。

本次只核源码、diff、完整文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方日期段保留历史；重叠的状态、路径与配置边界以本节为准，旧周 PR 不按后续合入时间移动。

#17450 的 merge 目标为 `stack/17247-external-content-base`，不是 main；本节有关 content child 的说明仅为功能分支观察，不能作为 main 能力承诺。

## W46 完整周复核，2026-11-16

main `516e963f7a40`：[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 放宽的是独立 Managed Web 的非空浏览器 HTTP token，不是签名密钥或所有传输的认证要求。当前 Session terminal 路径可转发 WebSocket upgrade，仅传握手白名单、不转发 cookie/Authorization，控制面消费一次性 ticket；这段后续主干上下文不属于该 PR 的新增规模，也不证明终端、浏览器或部署验收通过。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、OSS、浏览器或平台验收；下方带日期内容保留历史，重叠口径以本节为准。

## 锁与收敛边界，2026-11-14

main `7fab512f79d9`：[#17074](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17074.md) 已在同步 rename 去 tenant guard：先锁目标 Session，再查不带锁的 receipt，同键异 Session 竞争交唯一键仲裁；SQL 标题权威、actor/digest/revision 与提交后 best-effort 通知未改。并发新增用例为 H2，本次未运行，不代表 MySQL 已验收。

[#17139](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17139.md) 收敛设计提议未来由 Public 吸收交互能力再迁移 WebShell/宿主；本 PR 并未删除当前 WebShell 路由、生成客户端或模型。设计页引用的仓外宿主事实本次未独立取证，不能承诺宿主改造已完成。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/仓外宿主或平台验收。下方日期段保留历史，重叠状态、表数、锁/读取和分发边界以本节为准。

## CSI、pack 与同步标题边界，2026-11-13

main `19c6af15b730`：[#17006](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17006.md)/[#17043](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-17043.md) 已使 public/WebShell 的 SQL title 成为显示权威：原授权与同键 digest 检查后同步 SQL 结算，HTTP 200 不要求 Harness journal 同步成功，不新增响应字段。通知在提交后 best-effort，revision>0 才发；旧 FAILED/PENDING 键重新结算会发新 revision，COMPLETED replay 返回当前 SQL 标题且不重发。

WebShell renameSupported 仍依赖 Harness available/supportsFencedTitles，不能从 SQL 独立结算推导 UI 无条件启用。OpenAPI/生成 TS 描述同步，响应标题可能已被后来改名覆盖；通知失败允许 journal 滞后，不是持久通知重试协议。

本次只核源码、diff、文件清单和测试定义，未运行产品/CI/MySQL/OSS/浏览器或平台验收。下方旧日期内容保留历史；重叠的状态、预算、路径与实现边界以本节为准。

## 持久私有 BTW 与返回 Recap，2026-11-11

main `74b8cde46612` 的 [#16758](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16758.md) 已合入 `/btw`、`/recap`、历史面板和取消。`use-managed-side-queries.ts` 按 provider/actor/Session 保存原 intent/queryId，刷新或提交丢答先确认原键，不另造模型请求。`ManagedSideQueryPanel.tsx` 展示独立结果；旁路问答不进入主历史，也不调用工具或启动主 Runtime。

服务端 `sideQueriesEnabled` 与浏览器自动 Recap 均默认 false。自动模式只在离开至少 5 分钟后、前台交互且主任务 idle 时尝试，内容版本/主输入边界、已完成轮数和同内容去重共同约束；迟到结果还需展示门禁，不是后台定时生成。服务的 tenant/actor 授权、冻结前缀和 claim 失效拒绝不能由客户端本地标记替代。

[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 已合入的非空短 token 保持原 bearerAuth/Host/Origin，签名密钥至少 32 个 UTF-8 字节且不能共用。验证应覆盖双 actor、刷新/丢答/取消、冷 Session、前台切换和 late result；本次仅核代码/测试定义，未运行浏览器、真实模型或产品测试。下方旧日期的 reader 4 已被当前 main reader 5 取代，其余不重叠历史保持。

## 发布前主干与候选边界，2026-11-10

main `e5eb6a177560`：[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md) 模型/context 与 [#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) activity 已合入，main reader floor 4/CSI /3；[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 已改目标最新 main，但 Tool v4/floor 5 仍 open。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭，[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仍只合入旧功能分支。

[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) archive/MCP 纯 prepare/preview、幂等发布和显式 apply 已合入；[#16638](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md) 原 Runtime Skill 扫描/快照/导入也已独立合入 main，source_changed 拒绝，不自动 apply。[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 个人 OAuth 已改目标 main、head 未变，仍 open；其旧基底重叠 diff 不能当净新增，候选 OAuth schema 尚未整合主干 Mem0 表。包编辑失败的独立 MCP 回退、静态 Skill 刷新保旧清单/显式报错已合入。

[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 最终已合入 Mem0，合入提交标题虽保留 Holo，实际适配器为 Mem0；显式 memory_store_id、owner_only、原 receipt/unknown 与默认关闭保持，不隐式给 child/automation 继承。

[#16723](../../weekly-report/2026-11-09_2026-11-15/implementations/pr-16723.md) 已合入：独立 Managed Web 浏览器 token 取消 32 字节下限，仍先选参数/环境后 trim 并拒绝空白，签名密钥至少 32 个 UTF-8 字节，且不能与浏览器 token 共用。bearerAuth、原 Host/Origin 和签名代理不变，短 token 不代表安全部署。

本次仅核源码、diff 与测试定义，未运行产品、CI、数据库、Hosted、浏览器或真实 provider 测试。下方带日期内容保留历史，旧 open/基底/表数状态以上述最新复核为准；合入不等于部署或平台验收。

## 主干两类诊断与候选管理界面，2026-11-09

main `9da77be628da`：[#16640](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16640.md) 已合入 WebShell resources/agents 两页签、覆盖状态和直接 child 分页/独立授权链接，非 context/stats/activity 全套。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 已关闭，[#16641](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16641.md)/[#16642](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16642.md) 当前 open diff 才补模型/活动视图；[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 仅旧分支 merged，[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 当前测量仍 open。[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 个人 Mem0 只透传绑定，不新增独立记忆管理页。[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 open diff 仅安装预览/发布/apply，Runtime Skill importer 与个人 OAuth panel 分别在 [#16638](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16638.md)/[#16647](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16647.md) 当前 open diff；发布、激活、发现和授权不是同一状态。

周更补充：[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 diff 只有具备 canPublish/canApply、导入/预览/lookup 和相应 inspect 能力才显示包安装/编辑；不能打开包编辑器时仍有独立 MCP 控件，避免包来源标记屏蔽可用操作。编辑/再发布保原 timeout，不因此承诺真实浏览器验收。

本次只核源码与文档，未运行产品、CI、MySQL、Hosted、浏览器或真实 provider 测试。下方旧日期段落保留历史，状态/基底/拆分范围以本节为准。

## 并发问题与未合主干管理视图，2026-11-08

main `a32684604a12`：[#16484](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16484.md) 已让父页呈现/定位子问题，按 Action/request/revision 隔离当前页面草稿与提交态，避免多题串答；错误/未确认不丢草稿，冷重载重查 pending，不承诺未提交草稿持久。[#16475](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16475.md) 当前 open diff 提供被动 context/stats/resources/trace，[#16499](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16499.md) 功能分支内已合入 activity 与惰性子树，均非 main；[#16498](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16498.md) 当前 open diff 再加测量展示。[#16488](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16488.md) 当前 open diff 仅透传个人 memory_store_id/owner-only，不新增独立记忆管理页。[#16500](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16500.md) 当前 open diff 才补 Skill/MCP 安装预览、显式 apply 与 OAuth；发布、激活、在线和已授权是不同状态。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实 provider 或平台测试；下方带日期内容保留历史口径。

## 持久问题表单与原答复，2026-11-07

main `45cde869985a`：[#16433](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16433.md) 已把 question Action 接入 Public/WebShell：public 用 snake_case，内部/浏览器用 camelCase，答案只能选原 question/option ID 与合法文本，Java 做原题/修订/策略/权限校验。ManagedQuestionForm 复用 radio/checkbox/textarea、要求所有题有答案、到期/无权限禁用、UTF-8 32 KiB 上限；use-managed-actions 以 Action/revision/规范化答案算 SHA-256 key、防并发重复，失败/未确认保当前草稿，确认 operation 后才隐藏，冷重载重新列 pending Action。没有答案 localStorage，页面重载不承诺保存未提交草稿；过期取消不造答案，yolo/auto 不代答。原 permission 与问答分支封闭，UI 接入不扩大 profile 能力。

本次仅核文档与源码证据，未运行 Java、Node、CI、MySQL、Hosted、浏览器、真实模型或平台测试；下方带日期内容保留历史口径。

## 队列、命令与 rewind 并发，2026-11-06

main `11f6163f0fd7`：[#16327](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16327.md) 不改 wire：队列 startNext 先 Session 锁、Harness 提交后派发；Workspace 创建先锁目标行，Resident 保守 guard 与默认租户扫描仍在。[#16329](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16329.md) 只令指定 Session 命令共享 storage fence，actor/revision/空闲/幂等不变。[#16369](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16369.md) 不再因邻居成员伪造 rewind conflict，直转原 worker；原 Runtime Session pending 阻普通执行/再 rewind/mount handback，未知只留自身标志，邻居可执行/上传/rewind。原文件 digest/mode 乐观检查不是 merge 或多文件事务；没有新增 UI、权限或任意文件并发无冲突保证。

本次仅核文档与源码证据，未运行 Java、MySQL、Hosted、SSH/CSI、浏览器、压力或 CI 测试；下方带日期内容为历史快照。

## 读取预检与审批一致性，2026-11-05

main `624d10532ab8` 已合入 [#16225](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16225.md) 的指定 Session 命令去 tenant guard，但 Session/权限/receipt/revision 围栏保留，rename 初次受理仍有租户锁。[#16229](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16229.md) 仅按 Node/CLI 文件身份缓存成功 help；每次文件操作仍执行，read 能力不自动授予 upload。

[#16283](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16283.md)/[#16312](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16312.md) 让目录、文件和 worktree source 使用独立读快照与显式无 storage 行锁路径，I/O 后另取新快照校验 ACL/binding/revision/原 marker；读取不是持久执行资格，上传/创建/worktree 最终 admission 仍锁定并拒绝变更。[#16296](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16296.md) 审批变更先由 receipt 唯一键仲裁、再读当前审批行并检查 revision CAS，失败回滚结果/事件；无新增 UI 或权限。源码/文档核验不代表本次浏览器、MySQL 或 Hosted 验收，下方为历史对照。

## Session 模型配置与共享上传，2026-11-04

main `da42e5714ad0` 已合入 [#16153](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16153.md)：Public/WebShell 创建接收完整 model_config/modelConfig，Workspace 创建与 modelId 互斥；只接受四种协议、精确端点 allowlist、受限采样参数和 8 KiB 配置，新准入需 Session Store/加密服务与 session-model-config/1。原 receipt 先回读，摘要参与幂等而非明文 key；配置 Session 不宣传目录模型切换。类型生成和 API 入参不等于 WebShell 已提供秘密连接编辑器，也不等于公共 SDK 均有封装。文本/workflow/Hook/压缩沿原摘要私有读取，不回退宿主同名配置。

已合入 [#16212](../../weekly-report/2026-11-02_2026-11-08/implementations/pr-16212.md) 已让上传共享物理成员计数，同 ID 原 receipt 仲裁、未知保成员/只查询原进程、终态只扣一次；不新增前端并发调度或同路径写冲突协议。main 上传不再独占 holder，但不能把测试定义当实际并发/浏览器验收。本次未运行产品、组件、浏览器或真实模型/上传验收，下方为历史快照。

## 双投影共享投递循环，2026-11-02

main `dd020ddfcc25` 已合入 [#15952](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15952.md)：Public/WebShell 仍分别同步做 Session 可读准入，再将事件/resync 转换函数传给同一私有 stream 循环。Public 秒、WebShell 毫秒和各自 payload 不混用；正常 SSE ID/event name/删除判断取原 EventRecord，resync 无 ID 且随后结束，不推进客户端缺失事件的游标。保先订阅后 replay、满页补读、overflow reconcile、keepalive 与原权限复查间隔；不改变客户端 wire、EventHub 或 SQL，不把缓存 read grant 解释成每帧重新授权。四组合回归断言覆盖 Public/WebShell × replay/live 的 ID、事件名、顺序、投影单位和删除后结束；本次未运行源码、组件或浏览器验收。

## 主 Session worktree 已合入，2026-11-02

main `dd020ddfcc25` 已包含 [#15745](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15745.md)（merge `4afe1a28fd84`）的主 Session worktree。WebShell 在 composer 内切换当前目录/worktree、显示当前分支、打开 retained worktree 管理；创建 worktree:{} 使用冻结 HEAD，API 的 baseRef 能力不等于界面已有任意 ref 选择器。pending 保存原模式/key，响应核原 Session/Workspace/target，不换身份重试。未 READY 保留原队列查询/编辑/撤回和取消，拒新入队/resume/rename；已提交 Turn 不能仅因 checkout 受阻改成已失败。

创建 composer 选 worktree 时暂停目录引用/上传，普通输入附件仍按原能力可用；创建后的 Session 在 ready 前禁附件和目录访问。ready 后 file locator 只传 Session，由服务端解析原 target 和 worktree revision，不能让 workspace+cwd 浏览私有目录。stale 引用要求重选、文字草稿保留；准备/等待/failed/blocked 和 cleanup blocker 均可见。close/archive/delete 留 checkout，显式管理 cleanup 仍需原 owner/当前权限、终态/排空和 Git 安全检查；不提供 force 或删分支捷径。本次仅核代码/文档，未运行组件、浏览器或 Runtime 验收。

## 默认实时消息页与兼容边界，2026-11-02

[#15839](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15839.md) 的签名公共快照页和 [#15865](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15865.md) 的显式 messages view 已被后续 [#15870](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15870.md) 统一为默认 live ma_message，limit 1–100、元数据先选且合计至多 8 MiB，按 firstSequence/itemId keyset；投影落后/换代拒假空、要求等待或 resync。

Java provider 不再传 view，以 coveredSequence 接 SSE 并按 itemId 覆盖去重；旧页替换已覆盖的原内容，保留水位之后事件，同序号 Item 用 UTF-8 字节序且不互相覆盖。live 导出固定首序号成员范围，不冻结后续正文，明确标 live；main 已删除公共快照，保留 NATIVE_SNAPSHOT。旧签名/十进制 transcript cursor 要丢弃重载，101–1000 的旧事件 limit 不再接受；投影换代需重载、落后可等待重试，单个过大 Item 即使 limit=1 仍可能拒绝。审批/任务/运行状态不由 Item 页替代，本次未运行组件、浏览器或数据库门禁。

## Hosted 身份与前台参数，2026-10-28

main `32f6713ce639` 已包含 [#15670](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15670.md)：Hosted 文本/Hook/workflow/压缩配置以原 store Session ID、chatRecording=false 和内部 sessionIdGenerated=true 跳过本地 transcript 占用扫描，不改普通用户 ID 的大小写冲突检查。直接/延迟 Hosted profile 不做本地分支 preparation 恢复或 PR timer；普通 daemon 仍保留。

Shell 声明和输入按实际 backgroundShellAdmitted：有能力时显式 false 归一化为 boolean false，缺能力仍拒显式字段，畸形值不误报功能整体不可用。此修复不扩大后台/Monitor 能力、不绕 publisher/领域 owner/原 Broker 准入；本次未运行组件、源码或模型验收。

## 上传与管理入口，2026-10-27

main `ca9d5f7ffab9` 的 [#15586](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15586.md) 仅在 provider/query 明确返回上传能力时启用 LOCAL/SSH_LOCAL 文件上传，最大 8 MiB。上传绑定原 source/scopeRevision/cwd，网络或 5xx 后只查询原 upload ID，确认相同 path/size/原身份后才生成 Workspace 引用；scope 切换或 abort 不回写旧 composer。该引用不是任意二进制模型附件，不覆盖既有文件或自动创建父目录。[#15588](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15588.md) 只补上传 query 参数、octet-stream、原 ID 和授权错误码 fixture，不是本次上传验收通过。

[#15616](../../weekly-report/2026-10-26_2026-11-01/implementations/pr-15616.md) 将改名放入 Session actions，支持未选中 Session 的原目标 ID，结果不套用到当前选中项；扩展/MCP 汇入统一 plugin manager，home 重复 Workspace/control 和创建区管理 Skills 快捷入口移除。cwdChange 固定 false，公开 /sessions/{id}/cwd、WebShell /sessions/cwd/change、client/provider/hook/生成类型的新提交均退役；旧 operation 查询/结算与原 context 协议保留，模型/审批/Plan 仍按独立 context predicate。下方旧 cwd 交互为历史设计，不是当前可用按钮/API；本次未运行组件、浏览器或真实 Runtime。

## 队列、输入框与工具准入，2026-10-26

main `49569f16a5a3` 的 [#15449](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 已支持 user-message-queue/1。忙时文本/文本文件以原 key 入队，queued 可编辑、blocked 可显式丢弃但不重发；已认领原 revision/Turn/prompt 保留，迟到提交回执仍可 consumed。原命令 close 后仍可回读，新的修改要求 ACTIVE；claim 不表示已被模型看到。队列切片使 V1 成为 35 表，后续扩展包合入后当前为 38 表。[#15496](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15496.md) 给权限 dialog key 增专用前缀，原 composer 的 DOM/草稿不因规则重渲染重建。

[#15457](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15457.md) 原 scope capability 决定 resident 仅声明 Read/Write/Edit（Plan 保留本地退出），伪造调用和旧客户端在派发前被持久拒绝；普通 profile 的 web_fetch 不受该 resident 收窄影响。[#15497](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15497.md) 缺 publication/领域 funnel/开关时隐藏 monitor/is_background，声明与执行同条件，前台说明仍警告 Shell 修改不备份。

[#15490](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15490.md) 已合入但发布/执行默认关闭：目录最多 256 包，Session 最多 32 精确 pin；确定 revision 拒绝刷新解锁，未知保留原请求键，初始选择只接已协商 lifecycle 的 Shell/MCP。[#15492](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15492.md) 仍 open：managed-web-config 网关隔离 daemon，固定 tenant/actor，loopback API、独立 ≥32-byte browser/signing keys，Managed-only 路由只恢复 managedSession。最新 head `2936f4db0f3e` 仅在目标 URL 变化时写 history，保留其他 query/hash；烟测沿原编码 cursor 分页查找长历史中的 assistant/本次 marker，不以首页为空判失败。本次未执行组件/浏览器/部署验收。

## Session 规则与队列历史候选，2026-10-25

main `395c7a820a47` 的 [#15448](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15448.md) 分别协商 permission-rules/1、auto-approval/1；WebShell 三类规则编辑/清空、stale revision 重载、原键 pending 与回读确认，忙/待批/未结算 Session 禁改规则。省略保留、显式空清除，CAS/actor/OPERATOR 不变；模式切换仍按原 live 能力，不改原 Turn 快照。

规则 deny→ask→allow 优先，再走原 profile/模式或 Auto；规则 ask、Hook ask、exit_plan_mode 持久 requiresHumanDecision，切 yolo 也不自动批准。Auto 用原用户 bytes/模型工具调用，不用工具输出或 Agent 消息授权，MCP 不分类、缺证据/unavailable 转人工；allow 不突破工具/Plan/Runtime 资格。web_fetch 也受规则和 Auto 控制，先前 default/auto-edit 出站 ask 描述是没有显式规则时的默认，不是所有策略下强制询问。

[#15449](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15449.md) 在该快照时为 open，现已 merged：忙时文字/文本文件通过原 key 入队，最多 32 项，queued 可 CAS 编辑/撤回、claimed 不可改，恢复阻塞不自行重发；每秒查询按 provider/Session/序号隔离迟到结果。图片仍空闲提交。消息在模型轮次边界先经 Hook/耐久 user record，再投影 consumed；排队或 claimed 不等于模型已看到，也不是取消在途工具。最终合入与迟到回执边界以上文为准，Auto/池组合需真实环境另验。本次未执行组件、浏览器、模型或数据库门禁。

## 当前客户端协议与导航，2026-10-24

main `eeb853048aa3` 已合入 [#15263](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15263.md)：submit/cancel 总是持久 operation，客户端必须核对原 Session/Turn/operationId，取消依 queryCancelOperation 终态清 pending。移除 admissionProfile/durable_operations、environmentId/workspaceCwd 旧别名、日期字符串回退和无 itemId 工具投影。列表只接受绑定 archiveState/titleQuery 的 v3 cursor；旧 cursor 不静默适配。下面旧日期协议描述不作为现行兼容保证。

[#15330](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15330.md) 只接受 Shell/1，glob 与默认 lifecycle v2 已接通，显式空列表仍禁用，旧 Shell/2 明确拒绝。close/活动 delete 走原 stop，archive/unarchive 要求原关闭证明且 unarchive 仍 CLOSED；活前台 Turn/取消/待批不越过屏障。[#15313](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15313.md) 的 web_fetch 在 default/auto-edit 请求出站批准，GitHub raw 规范发生在审批前；真实执行仍在 Runtime，逐跳仅同 origin/公网 HTTPS，无宿主 cache/辅助模型/文件写入，各返回 16 KiB 预算。

[#15331](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15331.md) 的 ManagedSessionNavigationRow 复用 daemon 布局、tooltip、ID 复制与键盘行为，保留操作宽度，tooltip 不造 connection/client 数。ManagedArchivedSessions 按 archived/50/cursor 独立加载、ID 去重并取消失效请求；统一底部 Archived 只合并呈现与已加载计数，各后端权限/动作仍隔离，错误不假装空列表。本次仅核对代码，没有组件/浏览器/网络验证。

## W43 先前快照客户端增量，2026-10-23 (历史对照)

[#15094](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15094.md) 恢复阻塞时保留取消、禁新输入；[#15131](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15131.md) 查询 recovering/awaiting_evidence/cleanup_pending/ready/operator_required，可见时 5 秒观察精确原 Turn，切换 abort，recheck 不允许换 prompt 或重放未知工具。不可恢复时只生成有界、可审阅文字 handoff，不自动执行或迁移 checkpoint。[#15170](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15170.md) 统一运行反馈，完成后停止 spinner，不改变执行权威。

[#15100](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15100.md) 生命周期操作发送前存原意图，未知响应沿原键/operationId；close_archive 先确认 close，再走独立 archive，202 不算完成。archive filter 在 SQL keyset 固定；阅读导出固定 lastSequence/watermark，拒绝跨 scope/重复分页，32 MiB 上限及安全 HTML/图片策略保留。它不是备份或工具全文导出。[#15104](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15104.md) 手动压缩保存原 expectedCompactionRevision/key，未知结果不换键；完成后需 summary revision 追齐才解除 pending，noop/失败明确反馈。

[#15119](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15119.md) 在 #14916 只读目录之上增加独立管理页，空闲 OPERATOR 可 add/edit/remove/enable/disable/reload/restart 管理员已发布 pin，不输入 command/env/secrets；原命令按 provider/client/Workspace/Session 保存并验证 action/server/revision，恢复只继续原操作。[#15171](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15171.md) 新合资格 root 可一层委派，任务详情/父级审批携带实际 childSessionId、stopRequested、approvalMode，activeChildCount 来自 SQL；子视图只读，委派执行仍可经原授权工具修改共享文件，但不能独立发 Turn 或改模型/审批/Plan/cwd，stopRequested 不代表已停。

main `c61044fae46c` 已合入 [#14602](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14602.md)：原切片目录来自可读 Session 的 pinned definition（当前优先创建快照，见后续增量），菜单懒加载；前导有效 /skill 通过原工具 Turn 在首次模型请求前加载，恢复不重复，静态加载允许 Plan。[#14604](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14604.md) 的 Read/Shell 详情展开后才请求，按原 item/Turn/call 追溯持久 journal/resource，读取前后授权，8 MiB/512 页硬预算；loader/call/status/revision 隔离迟到响应，返回有界预览与结构化 Shell outcome，不伪造全文。

[#14628](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14628.md) 将含附件的完整规范化编码输入提升到 8 MiB（不是单文件原始大小），大 pending 先保存 IndexedDB，sessionStorage 留原 key 的引用，保存失败不换键发送。[#14704](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14704.md) 同步 Java/Hosted/WebShell 接受 GIF87a/GIF89a 并把 image/jpg 规范为 image/jpeg；canonical base64/签名、模型 image 能力和原输入摘要保留，不增加 URL/任意宿主文件访问。

[#14639](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14639.md) 从授权 LOCAL/SSH_LOCAL Workspace/cwd 选择最多 24 KiB 的非空 UTF-8 文本快照，scope revision 和 SHA-256 随草稿保存；发送前复核，读未完成禁止提交，切换 scope 拒绝旧引用，不按路径静默重读。查询有 4096 扫描项/50 返回项/32 深度/约 2 秒预算，拒绝 symlink/保留目录，不支持 CSI/二进制浏览。

[#14916](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14916.md) 新增 actor 保护的 session-mcp/query，复用持久 Session catalog；菜单列三类能力计数和 complete/partial/failed/stale，不重连/刷新或执行 MCP。provider/client/Session scope 与 abort 防迟到结果污染，已释放连接不冒充 live；partial tool 描述携带 JSON 转义原 server/tool 身份，执行名字/schema 不变。

[#14920](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14920.md) 仅在 approval-selection/1 + live-approval-selection/1 下允许公开 bound files/1、shell/1、shell/2 在运行/等待中切 default/auto-edit/yolo，保留 OWNER/OPERATOR、expected revision、原键与回执；关闭/取消/恢复阻塞拒绝。Plan 与模型仍要求空闲。Hosted 后续工具/Hook 检查读单调 revision，缺失/回退拒绝；普通策略等待在当前不需询问时经原 Action allow，明确 Hook ask/exit_plan_mode 不自动通过。已执行工具不撤回，原 Turn/Hook 审计字节不重写。[#14763](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14763.md) 让停放取消只从原 prompt 终态恢复已取消/未取消，停止请求或未知证据不显示成功。

#14487/#14523 现已 merged，当前私有文件及冷恢复以 [#14695](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14695.md) 为准；下方旧 open head 和 48 KiB 限制仅是 W42 历史观察，不是当前行为。本次仅独立核对 diff、changed files、关键调用与主干，未运行源码、浏览器、真实 MySQL/OSS/CSI/SSH/模型或部署验收。

[#14930](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14930.md) 扩展 #14602：新建时从显式选择的可信 daemon/Workspace 取启用 Skills 正文，正式提交重新快照，原 pending key/body 固定相同来源字节；存入 SESSION_CREATE_ACTOR receipt，并用 session-skills/2 的原 sessionSkillsRef 沿 create/load/恢复。现有会话不随宿主配置变化，无快照才读原定义。model_invocable/user_invocable 分别约束模型与用户；不复制脚本/assets/宿主路径，原 Hook/Skill 独立批次和模型结果预算保留。

[#14970](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14970.md) 默认关闭、原切片仅 OPEN/loopback/trusted actor 的单用户 LOCAL 导入（当前 #14928 也允许 signed loopback）；绝对路径 canonical 校验及原 native identity 两次复核，仓库外根登记/原授权根复用，不复制项目。[#14987](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14987.md) 改名 adapter 复用既有 creator/OPERATOR、receipt/revision/fenced title delivery，ACTIVE + title 能力才广告 canRename；UI 256 上限/IME/busy，未知结果重试同标题原键，切 provider/Session 隔离迟到响应。

[#15061](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15061.md) 最终只是 WebShell：同 sidebar 展示 daemon 与 Managed 分组，按 provider.storageKey/Workspace 分页/搜索/展开；显式目标必须 get 并验证原 ID/canCreateSession，失败不静默默认。dirty cwd/pending/编码/未知创建阻止误切；已有会话只开创建对话框，关闭后的迟到成功不强制导航。执行选择不统一后端权限或主机路径。[#14928](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-14928.md) 现已合入同一普通 daemon 前门/boot/延迟 ACP、安全模型目录与 signed loopback 导入，部署仍需精确资产/Java21/私有状态。[#15040](../../weekly-report/2026-10-19_2026-10-25/implementations/pr-15040.md) 仅保留关闭历史，不将 UI 或最终启动器交付记到该 closed PR。

> **2026-10-19 W42 归档快照（主干 `79362c2ecc21`）：** 既有客户端能力保持；#14484 已保存定义审批、#14526 单次自动化取消、#14531 Plan/内联附件现已合入。#14290 搜索、#14487 私有 CSI 文件、#14523 回执完整恢复及 #14599 创建预热仍 open。以下历史设计不表示全部交付；本次未运行组件/浏览器或真实宿主门禁。

### 已合入的子 Agent 任务面板

`ManagedSessionsPage.tsx` 按容器 1100px 阈值选择 360px 侧栏或 Dialog，关闭后归还焦点。`use-managed-tasks.ts` 对原 task API 每页 50 条做查询，面板打开且页面可见时每 3 秒轮询；混合页只过滤 child_agent，不扫描其它页或声称有 child 总数。task/Session 身份、owner/generation/AbortController 隔离旧请求，终态不回退，events 按 cursor 去重；游标过期显示历史缺口。artifactRefs 通过既有授权 reader 读取，不新增公共最终结果。

`use-managed-task-cancel.ts` 先保存按 provider/Session 分区的原 task/idempotencyKey 再 POST，存储失败不发送。显式 productScope 与当前 capability 限定新取消；operation completed 只表示原停止请求被接受，仍查询 task 真终态，自然完成不改成 cancelled。30 秒确认预算后保留 stopping/unconfirmed，重放拒绝不证明未受理；刷新优先查询原 operationId，未知 ID 的意图只能恢复原键。capability 撤销后仍有保存意图的恢复入口，不额外锁住聊天输入。

### 标准 UI 的最终实现

#13973 最终合入 `72316e6608d7`，复用 WelcomeHeader/MessageList/ChatEditor 和 frame/theme；model presets 是宿主发布的 AgentDefinition ID，仅新建时选择，不热改现有 Session。初始 input_text 与原 Workspace/cwd/key 一次创建并核验 admission，未确认重试原 payload/key；拿到 sessionId 后读回失败仅重读。受理确认才 commit，按原 provider/Session 和原 draftText 精确清草稿，跨 Session 重试和较新不同草稿不丢失；empty-only provider 保持兼容。Managed 明确禁用 Shell mode、附件、slash commands 和 daemon Workspace 特性，!/? 保留字面语义。标准视觉组件不能扩大执行权限，现有 cwd/进度/审批/取消屏障仍保留。

放弃未知创建恢复原 initial input、清本地 pending/commit callback，并由 `WorkspaceBindingCreator:onAbandoned` 刷新 Session 列表，允许重新发现服务器已创建但响应丢失的 Session。仅 pending 且不 busy 显示恢复行；含初始输入与空创建分别提示风险，不能凭放弃断言原输入未执行。

上述 #13973 禁用附件、#14323 最初不覆盖固定定义是各自合入范围；当前 main 已由 #14484/#14531 分别扩展，不能作为当前一律拒绝附件/定义改策的结论。

### 私有 CSI 文本的最终实现

已合入 [#14081](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14081.md)，最终 head `d4ee6e1dbdba`，继承已合入 #13996/#14069，不复制 schema 或沿用旧 stacked 测试资格。Hosted-only `QWEN_HOSTED_CSI_SESSION_STORE_URL` 使认证 primary listener 提供 private attach/text/history；固定原 canonical Session UUID、writer/binding generation 1、activation epoch 1，text/history 前 fresh acquire 核验原准入。只生产纯文本与已结算 history，不安装 file toolTurn 或生命周期，也不是标准 UI/public CSI selector。

`hosted-csi-session.ts` 续租失效阻塞 owner 并 abort 原 prompt；`http-managed-session-store.ts:stopLocal` 停本地续租/写入而不 seal authority，shutdown 不 release Runtime。普通 route 拒绝私有 owner 的大小写变体，原 prompt/相同文本只在本进程复用原结果，不承诺跨 boot exactly-once。真实模型、SQL/CSI 正向链路与部署仍须独立验收。

### 首页与工具集合的实施增量

[#14290](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14290.md) 当前 /3 profile 新增受限 glob/grep_search/list_directory，开关默认关闭且只影响内置新会话。名称准入、只读原生审批、恢复和生命周期显式扩展，不能授权同名 MCP；worker 在五秒、目录 ownership、48 KiB 编码预算内运行，持久结果后才继续模型。/1、/2 与既有 Session 不被部署开关重写。

已合入 [#14306](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14306.md)，在 Hosted fresh model request 之前由实际声明名称设 prompt snapshot，空集表示无工具；agent 只有实际声明才可达。名称集合或 Workspace context 变化合并一次 refresh，schema/描述继续更新 tools；preparedRecovery 沿原请求不重绘。不是过滤用户/AgentDefinition/Workspace 自带文本中的全部工具名称。

已合入 [#14316](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14316.md)，托管导航以 portal 放进原 sidebar，App 持久化本地/托管 URL，隐藏状态保留但不捕获键盘，Java ID 不进入 daemon；草稿和原未确认请求不跨后端。服务端 options 驱动初始审批；只有已配置模型目录和空闲/expected revision 允许换模型。原意图发出前持久化、响应后读回确认，Turn/model-admission 固定模型快照；最近成功 usage 才显示上下文，缺失保持未知。工作区创建使用受控根目录与原 actor receipt，不接受浏览器宿主路径。V4/V5 已进入 main，SSH V7 也已合入，非旧 V4 冲突；不能当成纯前端改动或生产已验收。

后续已合入 [#14323](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14323.md)：内置 public bound qwen-code Session 可显式 Shell yolo，原 owner 且当前 OPERATOR 在空闲状态按 expected revision 改下一 Turn 策略；固定定义不 override。V6 保存当前 override/原 Turn 快照，SDK/Harness 的 approval-selection/1 仅非零 revision 发送在线字段；恢复不读会话当前策略。UI 原键/意图先落盘，读回 revision 才解锁，旧摘要不回退。部署默认仍非 Full Access，Hook deny/ask 保留；本次未复验进程/浏览器，原 whole-Java warm 超时报告不算通过。

已合入 [#14319](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14319.md) 将静态 Skill 正文/ref 和管理员 MCP/独立 Hook pin 固定在定义及 Session；不发现宿主 Skill、执行其脚本或读取最新定义。Skill 独立批次，混合工具先拒绝；恢复沿原 Hook deny/effective input，无 marker 记未执行拒绝，已有 marker 无结算则 blocked，不重跑。缺失/损坏 ref 拒绝；历史无 pin MCP Session 须独立审计，不能假设不存在。

已合入 [#14357](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14357.md) 的 Linux/MySQL HostedExtensionsIT，用真实 stdio MCP/command Hook 和受控模型核验 pin、Harness 替换、取消/close 及一次效果 UNKNOWN 不重放；本次未运行。它不增加生产能力、不支持 SSH MCP/Hook，也不证明真实模型/凭证或跨机器验收。

已合入 [#14318](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14318.md)，最终 head `1a32fe4dbc47` 的 SSH 登记 UI 只展示授权静态节点，检查目录不授予登记权限；独立 workspaces/register 沿原 operation/幂等键读回后选工作区，本地 workspaces/create 不复用。默认关闭，仅 files/1 和 foreground shell/1，拒绝后台/Monitor/MCP/Hook/child Workspace。已合入 [#14307](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14307.md) 的 Artifact 单 Range 在旧 ASCII/错误门禁后复用 HttpRange，不扩权限。以上源码、浏览器、物理重启及远端完整链路本次均未执行。

### 目录、进度与审批后续，2026-10-18

已合入 [#14405](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14405.md)：只对 OWNER 的 ACTIVE ROOT、原已验证 LOCAL storage 枚举真实直接子目录，扫描最多 1024 项/返回 100 项，排除 symlink/保留目录；授权 route 可返回执行宿主根路径。原 actor receipt 固定源 generation/storage/cwd，pending 与最终提交再验；只建共享原 storage 的逻辑别名，默认 cwd 从 completed receipt 恢复，不提供子目录隔离。WebShell 保留原键/目录/草稿和选择，放弃不证明服务端未创建。后续 [#14442](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14442.md) 扩到 macOS native identity，但不开放 SSH/CSI 目录浏览或任意客户端路径。

#14405 的 hosted-tool-progress.ts 从原 intent/receipt/已提交结果按 batch/ordinal 映射原 call，投影状态不泄露参数或输出；重放保留 startTime，完成时对齐 assistant 时间。轮数读配置而非固定 16，正上限才触发 hosted_turn_limit_exceeded。已合入 [#14436](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14436.md) 把 raw/content 都不存在与真实空字符串分开，活动状态继续等待；提示不增加结果或停止证明。

已合入 [#14484](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14484.md)，最终 head `078e540799b2` 扩已有已保存定义会话的下一用户 Turn 审批覆盖：精确 files/1、shell/1,/2，owner+当前 OPERATOR、原空闲/CAS/回执和 V6 快照。固定定义/创建初始策略不改，正 revision 执行同时要求 approval-selection/1 与 agent-definition-approval-selection/1；缺能力拒绝，不回退初始策略。读回/已授权回执与取消清理保留，旧 Java writer 必须隔离升级，不能因本 PR 无 schema 变化认为兼容。本次未执行源码/浏览器/数据库验收。

### Plan、附件与单 run 取消，2026-10-19

已合入 [#14531](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14531.md)：Plan 是独立布尔值，保留 default/auto-edit/yolo 和原 Turn 快照。仅合资格无 Hook 的根 public files/1、shell/1,/2；规划只读 read_file/glob，exit_plan_mode 必须单独批次且有非空有界 Markdown，yolo 也须原 owner+当前 OPERATOR 批准。原 Action/continuation 核验后，同 Turn 沿原执行权限继续；Java 按匹配 revision 关闭 Session Plan 并递增 revision，不改写在途快照。无批准或拒绝不解除只读，MCP/CSI/child 不由此开放。

#14531 的 input-attachments/1 支持 UTF-8 文本及签名匹配的 canonical base64 PNG/JPEG/WebP，含附件的完整规范化 input 编码限 48 KiB/最多 100 blocks。Java/Hosted 双端验证，拒绝 URL/宿主路径和 PDF/Office/音视频，不写 Workspace 文件。原 input resource、请求 digest、Item 与 pending 键保留附件；重载恢复原字节且不覆盖较新草稿，图片模型无 image 能力明确失败。plan-mode/1 与附件能力分别协商；本次未运行组件、浏览器或真实模型。

已合入 [#14526](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14526.md)：automation_run 进入既有任务取消接口，schedule/occurrence/run ID 精确对应，稳定 cancel_run 只取消原 wake Turn；intent 直接结算、排队在模型执行前保存 cancelled，运行中仅匹配原 active prompt 才 abort。不退休 schedule、不取消其它 run，取消 ACK 不证明完成；此类 operation 必须观察原 run cancelled 终态，区别于其它任务仅接受停止请求的结果。

### 私有 CSI 文件入口的 open 观察

W42 历史 open 观察（当前已合入；最终边界见本文 W43 增量）：open [#14487](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14487.md) `76902629d1d9` 才接原 read_file/write_file/edit：首代 writer/activation、完整原批次/修改备份准备/receipt/history 和最终输出原子提交；prepare 丢响应后独立回读一次、限 5 秒，保留原错误，结果先经封闭 schema 校验，拒绝外部 function 身份再发布 receipt。不提供公共选择器或冷恢复。open [#14523](../../weekly-report/2026-10-12_2026-10-18/implementations/pr-14523.md) 是 stacked 的回执完整冷恢复，严格限定原单输入/单批次、全部 settled receipt 与双 lease 到期；只补原消息/checkpoint，不重跑工具。它仍基于 `57c3a24470e7`，不能自动继承 #14487 的最新 head。本次未执行源码/MySQL/CSI 验收，主干仍只有 #14081 的私有纯文本范围。

> **HTML 对齐（2026-09-18）：** 托管前端继续访问 Java 产品 REST/SSE；Java 内部复用 qwen serve Session/Prompt/Load/Resume/SSE，普通 /session + executionEngines 保留。HTML 未冻结 JavaAgentProvider 类名，也不要求 Java 暴露全部 daemon 管理路由；公共 API 和投影在 D 实现。以[HTML 双链路基准](managed-agent-dual-path-architecture.html)与[Markdown 方案](managed-agent-java-hosted-runtime.md)为准。

> **首版运行范围（2026-09-19）：** [运行契约](managed-agent-first-runtime.md#7-审批与用户问答)要求已开放能力的审批/问答经过 Java 回到原持久仲裁；复用既有产品入口、SSE 和历史查询。独立公共 Item/eventSequence 投影属于 D，不阻塞首版 Hosted 运行；首版 accepted 必须等待 qwen 持久受理。

> **统一 Session 身份（2026-09-20，HTML v1.7）：** Java 在创建前分配的 RFC UUID `sessionId` 同时用于公共 Agent API、qwen Session Authority、Managed Harness、JSONL 和 Runtime Broker scope，不再维护公共 Session 到 Harness Session 的映射。ACP client/attachment、Harness boot/instance、Runtime Session 与执行 ID 仍保持内部化。

> **v1.6 接口冻结：** 公共 REST 与 WebShell adapter 的路由、DTO、错误、幂等、分页和 SSE 语义以 [API 契约](managed-agent-api-contract.md)及 [OpenAPI](managed-agent-public-api.openapi.yaml)为单一来源。当前 Java/TypeScript 尚未由该 Schema 生成，属于实现与契约测试缺口。

更新日期：2026-09-11；基于源码 `a836081466` 和三层设计 `4cacfbd0ed`。本稿细化 C05/C14/C15/C18 的 Web Shell、REST、ACP、SDK 和管理路径；是待实现设计，现有公开接口仍按[兼容映射](managed-agent-session-method-map.md)逐项保留，独立 Managed 实验页不替代普通入口。

## 0. HTML 当前客户端链路

```text
托管前端 -> Java 产品 REST/SSE -> qwen serve Session/Prompt/Load/Resume/SSE
                                      -> 固定 Legacy / Managed owner
本地前端 -> qwen serve 原有会话接口
```

浏览器只访问 Java 的必要产品路由，不直连 Harness/Broker/Runtime；内部保留普通 `/session + executionEngines`。HTML 未指定 JavaAgentProvider，也未要求 Java 模拟全部 daemon 管理接口。阶段 D 提供 Agent、Session、Event、Turn、Item 的稳定公共资源；公共 Session UUID 直接传给 qwen/Harness，ACP attachment、Harness boot/instance、Runtime Session 和 execution ID 不作为公共 ID。

| 层次 | 提交 / 查询 | 事件与恢复 |
| --- | --- | --- |
| 当前产品入口 | `/sessions`、`/sessions/{id}/prompt`、`/cancel` | `/sessions/{id}/events`，Java 产品 SSE |
| Java→qwen serve | `/session`、`/session/{id}/prompt`、`/cancel`、`/resume` | `/events` 与 daemon Load/Resume/SSE 契约 |
| 阶段 D 公共 Agent API | `/v1/agents`、`/v1/agents/sessions`、Session events/turns/items/artifacts | 单调 eventSequence、Last-Event-ID；公共 Item/Turn 从权威记录投影；字段以 OpenAPI 为准 |

所有可重试写请求使用调用前确定的稳定幂等键；首版等待 qwen 输入及 WakeIntent 持久提交后返回 accepted，Java 不提前 ACK 并另建异步交付队列。断线不取消后台 Turn。Cancel 是持久输入事件，不能把 HTTP 关闭或接受回执当作物理完成。私有 eventEpoch/sequence、旧实验 cursor 与公共 eventSequence 必须显式映射，不互相替代。

旧 `/managed/sessions*` 实验页面和事件存储不升级为公共 API。只有 Java 覆盖 admission、事件、查询与幂等后才退役过渡控制面；不提前删除尚有消费者的实验入口。

验收覆盖同 daemon 双引擎、冷恢复 sticky owner、Managed 失败不转 Legacy、公共 SSE 重连无重复、取消可追踪及内部地址/凭据不泄漏。原 JavaAgentProvider/managedLastSequence 路线保存在[历史产品方案](managed-agent-java-hosted-runtime-history.md)，不是 HTML 冻结契约。

以下各节为普通 daemon 兼容与完整客户端行为的专项约束；其阶段范围按 A～H 映射，不把完整能力清单都视作第一阶段已开放。

## 1. 入口与路由归属

| 接口组                                      | 所属范围与调用链                                                              | 兼容要求                                                                             |
| ------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| capabilities / daemon配置 / 共享注册表管理  | process-global；仅声明已实现能力，mutation使用其原管理owner                   | 不从一个Session的能力扩大整个daemon支持面；auth/rate limit原顺序保留                 |
| workspace列表/信任/目录服务                 | resolved selected-runtime；使用其env、FS、trust和generation                   | unknown/removed/bootstrapping/draining不能回primary；工作区管理与Session引擎选择分开 |
| new/create（含仅创建与初始prompt）          | 持久workspace内的admission，selector与paired Bridge                           | 创建仅持久身份不跑模型；初始prompt另提交；普通ID reservation/同步错误保持            |
| prompt/cancel/permission/活事件             | live-session-owner；Bridge→绑定SessionExecutor→authority/coordinator          | 不因当前请求来源更换engine；取消定位原turn/调用；旧方法可选性和返回类型保持          |
| list/title/archive/export/transcript/冷恢复 | persisted-workspace scoped；Repository/authority，必要时兼容legacycontrol传输 | Managed读取不需要Harness；老controlSlot行为不改变成新强保证；不展示Tool-onlySession  |
| fork/rewind/delete                          | 原Session维护owner，关闭/锁/版本检查后执行专项协议                            | 无执行暂停证明不修改历史；新fork有新ID，当前Session不跨engine重放                    |
| Channels/Live/Standalone/定时               | 先解析可信来源与purpose，再进入上述同一接缝                                   | 普通SDK成功不代表这些入口已迁移；各自目录锁、交付、run和父子身份保留                 |

实现位置：CLI `serve/routes/session.ts`、`serve/acp-http/dispatch.ts`、server的workspace解析及archive/list；ACP Bridge与bridgeTypes；Web Shell的DaemonClient/WorkspaceProvider/SessionView；Standalone/Live协调器。旧方法的精确返回与调用者在268项附录中列明，不另建一套Managed公共REST。

## 2. 受理、终态和物理完成

普通REST prompt仍返回已有202 `{promptId,lastEventId,eventEpoch}`，但Managed适配等待输入+唤醒的持久ACK后才响应。同步admission ticket仍先检查Session、队列、ID、workspace与用途；onPromptAdmitted/完成Promise的时机分别保留。客户端断线不等于撤销已接受输入，重复请求使用同业务ID查原结果。

authority投影维护 `turnId/promptId → inputId/terminal event/physical holds`。用户正式消息只出现一次；模型流preview带attemptId且可丢弃，模型完成内容和ToolOutcomeRef提交后才合并为正式历史。内容块、tool IDs、模型切换、用量、stopReason、附件和引用保持原形状；display裁剪不修改模型恢复内容。

deadline、用户cancel和原操作实际结算可先后到达。外部已经发出的正式 turn_error/turn_complete 不再被迟到工具结果改写为另一终态；物理晚成功单独保留结果并更新原调用投影，后续执行仍受未决安全屏障约束。内部turn.settled仅一个正式终态，`pendingOwnersRef`可以非空；最后一个physical hold消失不额外触发第二次任务完成通知。

## 3. 历史、流与恢复游标

Session authority是正式事件唯一来源；Bridge live bus是有界投影缓存。订阅先读固定throughSequence快照，注册后补齐大于该位置的事件，再持续追流；按eventId去重。projection revision或Bridge eventEpoch变化时客户端重读快照，不把旧bus整数cursor直接当authoritysequence。

| 事件/投影          | 正式来源                                      | 客户端行为                                                                                      |
| ------------------ | --------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| user消息/排队      | input.accepted                                | 原inputId去重，发送失败可准确区分未受理与已受理后断线                                           |
| assistant/tool内容 | message.committed / tool.receipt              | 按message/call/part归并，保留并行工具ordinal；不从preview制造完整结果                           |
| 工具运行与进度     | 已提交意图/原Runtime进度                      | 展示工具名、状态和输出；进度丢失可显示缺口，不能把0字节当空闲                                   |
| 等待审批/问答      | action.changed(state=requested)及当前决策投影 | 只恢复仍pending的请求；过期、已决、被改参旧票据不可再次授权                                     |
| 用量               | model attempt正式usage与已提交累计            | 以attemptId/receipt去重；provider未提供为unknown，不使用0；重试费用保留attempt归属              |
| 终态/通知          | authority正式turn终态                         | 继续映射现有turn_complete/turn_error；不能由Artifact callback或UI idle推断完成                  |
| 恢复被阻塞         | 原调用/配置/存储的可公开原因                  | 显示“上次操作结果待确认”等可操作信息，提供查原状态/取消/另开任务，不暴露lease、secret或内部路径 |

冷历史分页沿原cursor形状，通过适配返回user/assistant/tool/Goal/artifact/压缩/分支投影。无live对象照常可读；未知格式严格恢复拒绝，展示容错不能静默写回。目录合并持久记录与活状态，以逻辑Session ID去重，worker/runtime ID仅作受控诊断。

## 4. 权限和用户问答

保留first-responder、consensus、local-only等已实现策略。`votePermission/respondToPermission`的同步boolean仍表示原协议的登记结果；最终决策持久化由内部异步仲裁门槛完成。Harness派发只消费最终decision receipt，不能据中间投票true执行工具。

Action记录包含 `requestId, kind, source, inputRevision, optionsRef, policyRevision, createdAt, expiresAt?, state, decisionRef?`。source 是封闭 union：`tool_call {sourceCallId,executionCallId}`、`automation_run {runId,occurrenceId,targetRef}`、`team_plan {teamId,requestId,childRunId,planRevision}`、`user_operation {operationId,originClientRef}`；由已认证来源选择并校验原记录，不接受模型自报 scheduler/leader 身份。旧权限工具的 sourceCallId 从 tool_call 分型投影，非工具确认不造假 call ID。Runtime工具另带原prepare/ref；纯问答不创建Runtime。重连根据authority重建action和新连接waiter，不恢复旧Promise；重复响应查原decision，冲突、改参或过期按原协议返回拒绝。新参数必须新prepare/revision和重新审批，旧版票据不可升级。

创建与决定分别校验：tool_call 由有效 Harness 经 appendExecution 请求；其余三类只由注册适配器经私有 requestAction 请求，actor/来源矩阵以[存储 §3](managed-agent-session-storage.md#3-事件-union-与生产消费链)为准。客户端没有任意创建 action 的权限，原用户操作入口由服务端适配；所有最终决定仍走 resolveAction 和原仲裁。UI 从已提交 requested 投影展示非工具确认，不依赖活 Harness、正在生成的 turn 或伪造 sourceCallId；重连/重复点击只消费原 requestId 与版本。

无客户端时保持原用途的超时/自动拒绝规则：foreground需要交互的调用等待其原deadline或授权client重连；非交互明确不支持的询问准确失败；已持久支持detachable wait时可释放Harness。legacy ACP当前无live stream的拒绝行为保留；Managed新的持久等待通过协商能力接入，不能让不支持客户端永久挂住。关闭/取消先提交取消意图，再结束原waiter；与可恢复detach分别处理。

## 5. Web Shell 状态与可操作性

普通SessionView继续使用现有组件和交互，不新增要求用户选择engine的控制。运行时有明确的生成/工具运行/等待授权状态；没有assistant内容时也能显示已接受输入和当前工作。流暂断显示重连并后台读取正式状态，不一直维持无法恢复的loading。

Send的可用性沿原普通入口的并发/排队契约：空输入、提交中的同一请求、关闭或超限准确禁用并给出原因；运行中的后续输入按原队列能力处理，不能因Managed未释放一个布尔busy永远无法发送。cancel在无活Harness而原工具仍运行时也能调用coordinator；按钮受取消状态控制，不只依赖本地streamingState。

终态到达后结束对应prompt的生成状态，保留其他prompt/后台工作的占用。terminal已发但原副作用待结算时，输入框不自动触发危险续轮；展示待确认原因和可用操作。页面重载根据持久snapshot恢复消息、审批、队列及取消状态，无需实验URL参数。

通知只消费最小 `{sessionId,promptId,outcome}`，结合原用户开关、后台/失焦状态以及站点/OS权限；重放终态不会再次通知，打开过的历史任务不补发完成提醒。父任务接受和Channels发送走各自持久outbox，不用浏览器通知完成作为业务交付证明。

## 6. 客户端版本与有限默认

定时任务由新能力 `scheduled_task_server_run_v1` 在显示 Run 入口前协商；新 Managed 任务采用服务端统一受理/派发，不能让旧客户端沿先 prompt 后登记 run 的路径重复发送。未协商的客户端仅得到该类任务只读/明确不支持的入口；legacy 任务保留旧协议。详见[自动任务与交付](managed-agent-automation.md)。

能力声明区分 `session_schema`, `durable_admission`, `durable_actions`, `harness_restore`, `runtime_receipts`, `artifact_resources`, `scheduled_task_server_run_v1`，服务器只发布实际实现且满足该workspace/config/platform组合的能力。新client可以消费增强投影，旧client仍走相同公开DTO；无法无损适配的增强操作准确unsupported，不偷偷改成legacy执行。

新默认按purpose、配置快照和平台proof选择；同一workspace可以并存legacy与Managed，旧Session沿固定owner。开关关闭只影响后续新建，保留已存在Managed authority和恢复client；不可停用它们的reader再要求旧引擎执行。发布回退必须包含新格式reader/maintenance兼容版本，或关闭旧Session执行只提供导出，不删除格式guard。

## 7. 普通入口验收

| 编号 | 场景与通过条件                                                                                                                     |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------- |
| U01  | 四处factory与Web Shell/REST/ACP/SDK create→prompt→工具→final；持久ACK、实际engine与真实物理结果对应，无实验flag                    |
| U02  | 首轮失败后继续、队列满/重复/断线/重载；Send和cancel可恢复，消息不重复，未知受理可查原ID                                            |
| U03  | ask-user/权限策略、改参、重复票、无client、换连接、close/detach竞争；无旧票据新授权，无永久孤儿waiter                              |
| U04  | preview中断、换model attempt、完整正式内容、超大媒体与慢SSE；历史及用量完整去重，未收到usage不记0                                  |
| U05  | turn terminal与物理晚成功/父接受/通知并发；单正式终态、单通知，原结果不被cancel覆盖                                                |
| U06  | cold history、archive/export、旧reader/新schema、workspace remove/replacement；不启动无关Harness，不回primary、不暴露workerSession |
| U07  | 浏览器后台/失焦和两层通知权限、完成后重开旧页面；真正新完成才通知，历史重放不通知                                                  |

本轮不运行这些产品验收。实施必须保留源码版本、普通入口请求/事件与物理证据，不能把文档矩阵或实验页面通过写成全量客户端支持。
