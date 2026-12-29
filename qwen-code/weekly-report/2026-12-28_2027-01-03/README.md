# qwen-code PRs · 2026-12-28 ~ 2027-01-03 (W53 日更至 12-29)

> 仅收录 QwenLM/qwen-code 中 author:doudouOUC 且 createdAt 命中北京时间窗口的个人PR。12月29日日更窗口为 `[2026-12-28T16:00:00Z, 2026-12-29T16:00:00Z)`，本周累计 `[2026-12-27T16:00:00Z, 2026-12-29T16:00:00Z)`；按createdAt降序分页300候选越过下界后独立过滤。新增5个（4 merged/1 open），累计21个（20 merged/1 open/0 closed），原#22813合入属于状态刷新而非新增。不按更新、关闭或合入时间补收，不移动创建周。对照main `84d61dcd9d54`，20个merge commit均在main；仅#23118仍open且只有设计，不能作为main能力承诺。W52及此前归档保持不变。

**主题**: 恢复block通知、固定包Worker迁移、Shell环境最终范围；跨Workspace委派仍设计

**PR 统计**: 21 PRs - 20 merged / 1 open / 0 closed
**当前已合并 PR 代码量**: +23,214 / -2,051，489 个文件变更
**全量代码量**: +24,064 / -2,051，491 个文件变更
**类型分布**: fix ×6, test ×3, docs ×3, feat ×9
**范围 (scope)**: ci ×1, managed-agent ×15, core ×1, managed-agent,web-shell ×1, serve ×2, design ×1

---

## PR 明细

| PR | 状态 | 作者 | 标题 | 代码量 | 文件数 | 创建时间(UTC) | 合并/关闭时间(UTC) |
|---|---|---|---|---:|---:|---|---|
| [#22771](https://github.com/QwenLM/qwen-code/pull/22771) | merged | @doudouOUC | fix(ci): raise the Linux unit test step timeout to 60 minutes | +36/-41 | 5 | 2026-12-27 16:39:02 | 2026-12-27 17:53:24 |
| [#22773](https://github.com/QwenLM/qwen-code/pull/22773) | merged | @doudouOUC | fix(managed-agent): Finish a running external Shell after a server restart | +1075/-83 | 24 | 2026-12-27 16:47:40 | 2026-12-27 18:22:09 |
| [#22780](https://github.com/QwenLM/qwen-code/pull/22780) | merged | @doudouOUC | test(core): pin local midday clock in midnight-sensitive usage dashboard tests | +213/-195 | 1 | 2026-12-27 17:12:17 | 2026-12-27 17:29:16 |
| [#22781](https://github.com/QwenLM/qwen-code/pull/22781) | merged | @doudouOUC | docs(managed-agent): Design platform Hooks and MCP servers for Hosted Sessions | +276/-9 | 7 | 2026-12-27 17:14:56 | 2026-12-27 23:54:55 |
| [#22786](https://github.com/QwenLM/qwen-code/pull/22786) | merged | @doudouOUC | feat(managed-agent): add platform packages to every new Session | +990/-65 | 24 | 2026-12-27 17:54:35 | 2026-12-28 03:50:56 |
| [#22790](https://github.com/QwenLM/qwen-code/pull/22790) | merged | @doudouOUC | feat(managed-agent): support dynamic host model catalog and sync session context on switches | +5010/-287 | 84 | 2026-12-27 18:13:28 | 2026-12-28 12:44:39 |
| [#22791](https://github.com/QwenLM/qwen-code/pull/22791) | merged | @doudouOUC | feat(managed-agent,web-shell): batch tool call detail queries by item ID | +2739/-122 | 23 | 2026-12-27 18:14:11 | 2026-12-28 10:52:58 |
| [#22794](https://github.com/QwenLM/qwen-code/pull/22794) | merged | @doudouOUC | feat(managed-agent): allow disabling ask_user_question per session | +2227/-118 | 55 | 2026-12-27 18:30:49 | 2026-12-28 00:55:36 |
| [#22806](https://github.com/QwenLM/qwen-code/pull/22806) | merged | @doudouOUC | fix(managed-agent): Limit Session reads that ask a silent Harness | +78/-11 | 10 | 2026-12-28 00:42:31 | 2026-12-28 01:45:23 |
| [#22813](https://github.com/QwenLM/qwen-code/pull/22813) | merged | @doudouOUC | feat(managed-agent): add Session and Turn environment variables for Shell tools | +5551/-531 | 122 | 2026-12-28 01:38:35 | 2026-12-29 15:38:26 |
| [#22843](https://github.com/QwenLM/qwen-code/pull/22843) | merged | @doudouOUC | test(managed-agent): repair connector tests after the question control | +6/-0 | 1 | 2026-12-28 06:16:17 | 2026-12-28 06:35:04 |
| [#22845](https://github.com/QwenLM/qwen-code/pull/22845) | merged | @doudouOUC | test(serve): Keep storage restore tests off randomly assigned ports | +6/-2 | 2 | 2026-12-28 06:20:26 | 2026-12-28 06:45:17 |
| [#22847](https://github.com/QwenLM/qwen-code/pull/22847) | merged | @doudouOUC | docs(managed-agent): plan platform packages for embedding hosts | +102/-55 | 8 | 2026-12-28 06:31:59 | 2026-12-28 08:51:49 |
| [#22848](https://github.com/QwenLM/qwen-code/pull/22848) | merged | @doudouOUC | fix(managed-agent): refuse to start when platform packages cannot be stored | +38/-7 | 6 | 2026-12-28 06:38:00 | 2026-12-28 09:49:24 |
| [#22864](https://github.com/QwenLM/qwen-code/pull/22864) | merged | @doudouOUC | feat(managed-agent): Replace an external Worker whose container is gone for good | +2002/-105 | 33 | 2026-12-28 08:04:55 | 2026-12-28 15:07:08 |
| [#22943](https://github.com/QwenLM/qwen-code/pull/22943) | merged | @doudouOUC | fix(managed-agent): Let a recovery recheck wait for a slow Harness | +44/-11 | 7 | 2026-12-28 15:05:09 | 2026-12-28 16:07:14 |
| [#22950](https://github.com/QwenLM/qwen-code/pull/22950) | merged | @doudouOUC | feat(managed-agent): Tell clients when a Turn is blocked on recovery | +322/-45 | 12 | 2026-12-28 16:20:24 | 2026-12-28 17:20:54 |
| [#22956](https://github.com/QwenLM/qwen-code/pull/22956) | merged | @doudouOUC | feat(managed-agent): Let published agents start on a catalog model | +156/-33 | 13 | 2026-12-28 16:44:33 | 2026-12-29 11:08:12 |
| [#22959](https://github.com/QwenLM/qwen-code/pull/22959) | merged | @doudouOUC | feat(managed-agent): Move Sessions to the next Worker after their container is gone for good | +2194/-324 | 45 | 2026-12-28 17:02:01 | 2026-12-29 16:03:06 |
| [#22970](https://github.com/QwenLM/qwen-code/pull/22970) | merged | @doudouOUC | fix(serve): Refuse background Shell and Monitor on an external Worker | +149/-7 | 7 | 2026-12-28 18:09:13 | 2026-12-29 09:52:05 |
| [#23118](https://github.com/QwenLM/qwen-code/pull/23118) | open | @doudouOUC | docs(design): add managed agent cross-workspace delegation design | +850/-0 | 2 | 2026-12-29 15:12:49 | - |

---

## PR 解决问题、实现方式与 feature 处理

| PR | 解决了什么问题 | 最终怎么实现（open仅观察当前diff） | 对应 feature 文档 |
|---|---|---|---|
| [#22771](https://github.com/QwenLM/qwen-code/pull/22771) | Linux单测分片在原55分钟step预算内未结束，诊断与工作流门禁也需匹配新的时限。 | 已合入：只将Linux unit step的timeout-minutes由55改为60，并同步lane脚本、CI说明及workflow meta-tests；job总预算保75分钟，理论留15分钟给安装和诊断，但冷安装可先耗掉这部分余量。 | 更新Feature总览；完整实现见 [implementations/pr-22771.md](implementations/pr-22771.md)。 |
| [#22773](https://github.com/QwenLM/qwen-code/pull/22773) | 外部Worker仍在运行原Shell，发起它的Broker已退出；接管时直接fence旧dispatch会让原结果无法结算或丢失输出搬运。 | 已合入：SQL adoptDispatch仅接过已过期EXECUTING/CANCEL_REQUESTED claim，DB时钟校验且不改state/dispatchGeneration。 | 更新Feature总览、Managed总览、恢复与验证、存储与事件架构、自动任务与交付、Shell工具；完整实现见 [implementations/pr-22773.md](implementations/pr-22773.md)。 |
| [#22780](https://github.com/QwenLM/qwen-code/pull/22780) | 测试用真实Date.now并混用今天/昨天边界，午夜附近运行会落入不同日期，使usage聚合断言抖动。 | 已合入：仅修改usage dashboard测试：相关用例使用本地2026-05-25中午，vi.useFakeTimers只替换Date，在finally恢复真实时间；相对秒数、跨日及run-scoped聚合断言继续。 | 更新Feature总览；完整实现见 [implementations/pr-22780.md](implementations/pr-22780.md)。 |
| [#22781](https://github.com/QwenLM/qwen-code/pull/22781) | 嵌入宿主希望新Session无需调用方主动选择就带平台Hook/MCP，现有Skill默认项受调用方权限和空列表影响，不能提供这一保证。 | 已合入：原diff以英中设计提出部署级平台扩展包：部署身份导入、固定包和设置revision、强制合并pin且不能移除，不兼容profile或导入失败就拒绝创建；另列chart外部模式与真实预发验收矩阵。 | 更新Feature总览、Managed总览、配置与扩展、Hooks、自动任务与交付、恢复与验证；完整实现见 [implementations/pr-22781.md](implementations/pr-22781.md)。 |
| [#22786](https://github.com/QwenLM/qwen-code/pull/22786) | 普通创建者没有扩展管理权限或传空extensionPins时，会遗漏部署要求的平台Hook/MCP。 | 已合入：引入唯一ManagedPlatformPackageSource；默认File来源在启动读取JSON清单、设置和归档digest，最多32个不同ID，显式target限linux/darwin与x64/arm64/any，嵌入bean可替换文件来源。 | 更新Feature总览、Managed总览、配置与扩展、Hooks、权限系统、存储与事件架构、自动任务与交付、恢复与验证；完整实现见 [implementations/pr-22786.md](implementations/pr-22786.md)。 |
| [#22790](https://github.com/QwenLM/qwen-code/pull/22790) | 静态模型目录不能按租户/actor动态发布，模型切换后的context window及reasoning能力也未完整进入后续Turn和压缩配置。 | 已合入：新增operator保护的内部GET/PUT/DELETE `/internal/managed-model-catalog/v1/catalog`，X-Qwen-Tenant-Id隔离，256KiB严格JSON、最多256模型/每模型256 actor；revision CAS及相同更新重放，dynamic整表覆盖static，删除回static，空dynamic不回退。 | 更新Feature总览、Managed总览、配置与扩展、存储与事件架构、Session持久化、SDK、客户端与投影、上下文压缩、恢复与验证；完整实现见 [implementations/pr-22790.md](implementations/pr-22790.md)。 |
| [#22791](https://github.com/QwenLM/qwen-code/pull/22791) | 同一帧多个工具详情逐条请求并分别回扫journal，重复IO与解析，也缺少单批预算和取消共享规则。 | 已合入：新增WebShell POST `/api/agent/web-shell/v1/tool-details/batch-get`，1至20个item ID、稳定去重，Session/Workspace读授权前后重验。 | 更新Feature总览、Managed总览、客户端与投影、存储与事件架构、恢复与验证；完整实现见 [implementations/pr-22791.md](implementations/pr-22791.md)。 |
| [#22794](https://github.com/QwenLM/qwen-code/pull/22794) | 宿主不能为某个Session禁用ask_user_question，且开关若只在工具声明隐藏，模型直接调用或恢复后仍可能触发问题Action。 | 已合入：创建API增加可选ask_user_question_enabled/WebShell askUserQuestionEnabled，缺省true，进入创建语义digest与V14 SQL 0/1列；子Session继承。 | 更新Feature总览、Managed总览、配置与扩展、权限系统、Hooks、客户端与投影、SDK、存储与事件架构、恢复与验证；完整实现见 [implementations/pr-22794.md](implementations/pr-22794.md)。 |
| [#22806](https://github.com/QwenLM/qwen-code/pull/22806) | 普通Session view为了问已有holder的恢复状态，可能等待完整工具请求预算，使列表/读取长期挂起。 | 已合入：Hosted Pool的inspectRecovery通过select(...,false)只找现holder，beforeDeadline给2秒预算，无attachment返回null且不新claim/load。 | 更新Feature总览、Managed总览、客户端与投影、恢复与验证、自动任务与交付；完整实现见 [implementations/pr-22806.md](implementations/pr-22806.md)。 |
| [#22813](https://github.com/QwenLM/qwen-code/pull/22813) | 宿主希望把普通业务上下文交给Shell子进程，不能通过修改Worker全局process.env而串Session，也不能在恢复时改用最新默认值。 | 已合入：最终实现默认空shell-environment-keys关闭，配置allowlist后仅Shell profile可用；最多32键、键长128、每值1024 UTF8字节、非null条目的键名加值合计8192字节；null删除项不计总字节数，但仍受键数、键长及键名规则约束，拒绝控制字符、保留前缀/运行时加载键及秘密类名称。 | 更新Feature总览、Managed总览、配置与扩展、存储与事件架构、Session持久化、权限系统、Shell工具、SDK、自动任务与交付、恢复与验证；完整实现见 [implementations/pr-22813.md](implementations/pr-22813.md)。 |
| [#22843](https://github.com/QwenLM/qwen-code/pull/22843) | Mockito布尔默认false使旧测试Session意外落入关闭问题工具的能力路径，与真实默认true不符。 | 已合入：只在QwenHostedHarnessConnectorTest六处Session fixture显式stub askUserQuestionEnabled=true，保原模型、MCP、profile等场景断言；不改生产默认值或能力门禁。 | 更新Feature总览、Managed总览、配置与扩展、恢复与验证；完整实现见 [implementations/pr-22843.md](implementations/pr-22843.md)。 |
| [#22845](https://github.com/QwenLM/qwen-code/pull/22845) | storage doctor的虚构旧状态用高端口，可能恰好遇到并行测试服务，触发原本正确的live-port拒绝。 | 已合入：仅将两处测试state端口46200/47100改为1，避开系统给其他测试分配的ephemeral端口；原“记录端口仍live就拒绝restore”逻辑不变。 | 更新Feature总览、Managed总览、恢复与验证；完整实现见 [implementations/pr-22845.md](implementations/pr-22845.md)。 |
| [#22847](https://github.com/QwenLM/qwen-code/pull/22847) | 原设计把chart外部模式、平台包、Worker原地重启和容器丢失混在一起，容易误认为嵌入宿主还需provider URL或已有完整故障验收。 | 已合入：英中设计更新为平台包/私网开关已实现，chart external模式推迟；嵌入方可自供ManagedPlatformPackageSource与ExternalRuntimeClient bean。 | 更新Feature总览、Managed总览、配置与扩展、Hooks、权限系统、恢复与验证、自动任务与交付；完整实现见 [implementations/pr-22847.md](implementations/pr-22847.md)。 |
| [#22848](https://github.com/QwenLM/qwen-code/pull/22848) | 只校验文件配置与enabled，不足以覆盖嵌入SPI提供非空平台包但未配置归档存储的情况，服务启动后才在创建时失败。 | 已合入：configureSources选定唯一平台来源后，hasPlatformPackages且supported=false直接抛启动异常；supported检查扩展enabled与archives.configured。 | 更新Feature总览、Managed总览、配置与扩展、存储与事件架构、Hooks、恢复与验证；完整实现见 [implementations/pr-22848.md](implementations/pr-22848.md)。 |
| [#22864](https://github.com/QwenLM/qwen-code/pull/22864) | 网络失败不能证明原Worker已停止写；但provider已确认原容器永久消失时，旧EXTERNAL存储owner仍可能阻塞后继。 | 已合入：仅可重挂的非ephemeral shared external-workspace接受GONE且无endpoint的provider终止响应，termination字段必须精确匹配provisionRequestId、runtimeIncarnation及非空至多128字符terminationId，形成原generation的JOURNAL_LOST/WRITERS_STOPPED证据。 | 更新Feature总览、Managed总览、恢复与验证、存储与事件架构、自动任务与交付、Shell工具；完整实现见 [implementations/pr-22864.md](implementations/pr-22864.md)。 |
| [#22943](https://github.com/QwenLM/qwen-code/pull/22943) | 只读view新增2秒预算后，recheck若也走view路径会把慢但可用Harness误看作无证据，无法继续原清理。 | 已合入：SessionRecoveryService按publicView区分inspectRecovery与confirmRecovery；recheck动作、cleanupPrompt原目标查证都用完整请求预算，普通GET仍用2秒已有holder观察。 | 更新Feature总览、Managed总览、客户端与投影、恢复与验证、自动任务与交付；完整实现见 [implementations/pr-22943.md](implementations/pr-22943.md)。 |
| [#22950](https://github.com/QwenLM/qwen-code/pull/22950) | Turn被Runtime/Harness恢复门禁停住时，客户端缺少明确事件，容易持续显示运行中或只能靠轮询猜测。 | 已合入：把两类block写入收敛到AgentTurnHandOff：原dispatch owner与DB租约CAS成功后，在原事务追加非终态turn.recovery_blocked，data只含turnId和code。 | 更新Feature总览、Managed总览、客户端与投影、恢复与验证、存储与事件架构、SDK；完整实现见 [implementations/pr-22950.md](implementations/pr-22950.md)。 |
| [#22956](https://github.com/QwenLM/qwen-code/pull/22956) | 发布Agent的Session被限定只能沿AgentDefinition自带模型创建，即使调用者能看到目录模型，初始modelId/reasoning选择仍被内建qwen-code专用条件拒绝。 | 已合入：移除options与初始选择中的内建Agent ID限制，让绑定Workspace的发布Agent使用同一actor可见目录与Harness能力门禁。 | 更新Feature总览、Managed总览、配置与扩展、客户端与投影、SDK、Session持久化、自动任务与交付；完整实现见 [implementations/pr-22956.md](implementations/pr-22956.md)。 |
| [#22959](https://github.com/QwenLM/qwen-code/pull/22959) | 旧代次已被provider证明永久终止并可释放，但Session保存的扩展Runtime root、Hook/MCP owner和文件撤销备份仍指向旧Worker，下一轮不能正常继续。 | 已合入：Broker只在原身份终止证明成立时为runtime_broker_runtime_lost附terminated=true；相同错误码但无证明仍属未知。 | 更新Feature总览、Managed总览、恢复与验证、存储与事件架构、Session持久化、Hooks、自动任务与交付、Shell工具；完整实现见 [implementations/pr-22959.md](implementations/pr-22959.md)。 |
| [#22970](https://github.com/QwenLM/qwen-code/pull/22970) | 仅普通进程组执行扩展的Worker不能监督跨调用存活的后台Shell/Monitor；等Broker收到才拒绝会令已准入Turn无法干净结算。 | 已合入：新增supervisesDetachedWork，按MANAGED_EXTENSION_DEVELOPER_CAPABILITY_DIGEST识别无监督能力的Worker。 | 更新Feature总览、Managed总览、Shell工具、恢复与验证、自动任务与交付；完整实现见 [implementations/pr-22970.md](implementations/pr-22970.md)。 |
| [#23118](https://github.com/QwenLM/qwen-code/pull/23118) | 现有Hosted agent子会话继承同Workspace绑定且一次性关闭，无法保持目标Workspace权限/指令并持续跟进独立Session；直接复用用户队列还会把委派注入无关Turn。 | 当前open diff：只有英中设计，最新版本把Slice 1收敛为按必填Workspace ID创建独立Session B；新增create_sub_session/cross-workspace-delegation/1，不重载原agent。 | 更新Feature总览、Managed总览、自动任务与交付、权限系统、恢复与验证、存储与事件架构；完整当前观察见 [implementations/pr-23118.md](implementations/pr-23118.md)。 |

## PR 对应 feature 覆盖

| feature 文档 | 本周新增/复核 PR | 文档动作 |
|---|---|---|
| [Feature总览](../../feature/README.md) | #22771(merged), #22773(merged), #22780(merged), #22781(merged), #22786(merged), #22790(merged), #22791(merged), #22794(merged), #22806(merged), #22813(merged), #22843(merged), #22845(merged), #22847(merged), #22848(merged), #22864(merged), #22943(merged), #22950(merged), #22956(merged), #22959(merged), #22970(merged), #23118(open) | 增量校准实现/测试/设计边界；保留历史。 |
| [Managed总览](../../feature/managed-agents/README.md) | #22773(merged), #22781(merged), #22786(merged), #22790(merged), #22791(merged), #22794(merged), #22806(merged), #22813(merged), #22843(merged), #22845(merged), #22847(merged), #22848(merged), #22864(merged), #22943(merged), #22950(merged), #22956(merged), #22959(merged), #22970(merged), #23118(open) | 增量校准实现/测试/设计边界；保留历史。 |
| [存储与事件架构](../../feature/managed-agents/managed-agent-storage-event-architecture.md) | #22773(merged), #22786(merged), #22790(merged), #22791(merged), #22794(merged), #22813(merged), #22848(merged), #22864(merged), #22950(merged), #22959(merged), #23118(open) | 增量校准实现/测试/设计边界；保留历史。 |
| [恢复与验证](../../feature/managed-agents/managed-agent-recovery-operations.md) | #22773(merged), #22781(merged), #22786(merged), #22790(merged), #22791(merged), #22794(merged), #22806(merged), #22813(merged), #22843(merged), #22845(merged), #22847(merged), #22848(merged), #22864(merged), #22943(merged), #22950(merged), #22959(merged), #22970(merged), #23118(open) | 增量校准实现/测试/设计边界；保留历史。 |
| [配置与扩展](../../feature/managed-agents/managed-agent-config-extensions.md) | #22781(merged), #22786(merged), #22790(merged), #22794(merged), #22813(merged), #22843(merged), #22847(merged), #22848(merged), #22956(merged) | 增量校准实现/测试/设计边界；保留历史。 |
| [自动任务与交付](../../feature/managed-agents/managed-agent-automation.md) | #22773(merged), #22781(merged), #22786(merged), #22806(merged), #22813(merged), #22847(merged), #22864(merged), #22943(merged), #22956(merged), #22959(merged), #22970(merged), #23118(open) | 增量校准实现/测试/设计边界；保留历史。 |
| [客户端与投影](../../feature/managed-agents/managed-agent-client-surfaces.md) | #22790(merged), #22791(merged), #22794(merged), #22806(merged), #22943(merged), #22950(merged), #22956(merged) | 增量校准实现/测试/设计边界；保留历史。 |
| [Hooks](../../feature/hooks.md) | #22781(merged), #22786(merged), #22794(merged), #22847(merged), #22848(merged), #22959(merged) | 增量校准实现/测试/设计边界；保留历史。 |
| [SDK](../../feature/sdk.md) | #22790(merged), #22794(merged), #22813(merged), #22950(merged), #22956(merged) | 增量校准实现/测试/设计边界；保留历史。 |
| [权限系统](../../feature/permission-system.md) | #22786(merged), #22794(merged), #22813(merged), #22847(merged), #23118(open) | 增量校准实现/测试/设计边界；保留历史。 |
| [Session持久化](../../feature/managed-agents/managed-agent-session-storage.md) | #22790(merged), #22813(merged), #22956(merged), #22959(merged) | 增量校准实现/测试/设计边界；保留历史。 |
| [Shell工具](../../feature/shell-tool.md) | #22773(merged), #22813(merged), #22864(merged), #22959(merged), #22970(merged) | 增量校准实现/测试/设计边界；保留历史。 |
| [上下文压缩](../../feature/context-compression.md) | #22790(merged) | 增量校准实现/测试/设计边界；保留历史。 |

## 验证范围

本轮仅执行文档及源码静态复核，未执行产品测试或部署验收。实现页中的Java Maven命令从 `packages/managed-agent-server` 运行；Vitest命令从所标注的core、serve或web-shell package运行。open方案须使用所列候选head；集成/进程场景仍需各测试声明的独立MySQL、Harness及provider前置，不能将建议命令视为本轮通过记录。

_按个人 PR 口径更新于 2026-12-30_
