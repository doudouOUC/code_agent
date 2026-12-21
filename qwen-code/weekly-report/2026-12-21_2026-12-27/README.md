# qwen-code PRs · 2026-12-21 ~ 2026-12-27 (W52 日更至 12-21)

> 仅收录 @doudouOUC 在北京时间12-21创建的个人PR；日更及W52当前累计UTC半开窗口 `[2026-12-20T16:00:00Z, 2026-12-21T16:00:00Z)`。按createdAt降序分页200候选越过下界后独立过滤作者/创建时间，共12个，9 merged / 3 open / 0 closed；不因更新、关闭或合入时间补收，不移动旧周。对照main `932f68e11bf2`，9个merge commit均为main祖先；三个open按各自固定head记录，不能作为main能力承诺。W51及此前归档保持不动。

**主题**: Journal合批、准入锁与读缩减、Hook启动门禁；schema/诊断/OSS候选

**PR 统计**: 12 PRs - 9 merged / 3 open / 0 closed
**当前已合并 PR 代码量**: +2,970 / -233，61 个文件变更
**全量代码量**: +7,115 / -647，128 个文件变更
**类型分布**: perf ×7, fix ×2, feat ×2, test ×1
**范围 (scope)**: managed-agent ×11, cli ×1

---

## PR 明细

| PR | 状态 | 作者 | 标题 | 代码量 | 文件数 | 创建时间(UTC) | 合并/关闭时间(UTC) |
|---|---|---|---|---:|---:|---|---|
| [#21693](https://github.com/QwenLM/qwen-code/pull/21693) | merged | @doudouOUC | perf(managed-agent): issue fewer statements per journal commit | +109/-16 | 3 | 2026-12-21 03:55:58 | 2026-12-21 05:25:12 |
| [#21694](https://github.com/QwenLM/qwen-code/pull/21694) | merged | @doudouOUC | perf(managed-agent): skip active Turn reads the attachment gate cannot use | +112/-5 | 3 | 2026-12-21 04:08:40 | 2026-12-21 05:25:00 |
| [#21696](https://github.com/QwenLM/qwen-code/pull/21696) | merged | @doudouOUC | perf(managed-agent): re-acquire established writers without the tenant guards | +376/-44 | 10 | 2026-12-21 04:12:40 | 2026-12-21 07:05:00 |
| [#21702](https://github.com/QwenLM/qwen-code/pull/21702) | merged | @doudouOUC | perf(managed-agent): drop two reads from public Turn admission | +55/-5 | 6 | 2026-12-21 06:03:51 | 2026-12-21 07:08:52 |
| [#21724](https://github.com/QwenLM/qwen-code/pull/21724) | merged | @doudouOUC | fix(cli): hold an async Hook's running answer until its process owner starts | +96/-5 | 2 | 2026-12-21 07:40:23 | 2026-12-21 08:37:33 |
| [#21731](https://github.com/QwenLM/qwen-code/pull/21731) | merged | @doudouOUC | perf(managed-agent): drop a worktree read and a stream read from Turn dispatch | +38/-21 | 7 | 2026-12-21 08:36:20 | 2026-12-21 08:54:48 |
| [#21737](https://github.com/QwenLM/qwen-code/pull/21737) | merged | @doudouOUC | fix(managed-agent): validate commit credentials before transaction and align commit tests | +23/-7 | 3 | 2026-12-21 09:18:14 | 2026-12-21 11:32:16 |
| [#21738](https://github.com/QwenLM/qwen-code/pull/21738) | open | @doudouOUC | feat(managed-agent): let older builds start on compatible newer schemas | +786/-54 | 15 | 2026-12-21 09:24:58 | - |
| [#21739](https://github.com/QwenLM/qwen-code/pull/21739) | open | @doudouOUC | feat(managed-agent): allow disabling Turn and Tool phase timing persistence independently of OpenTelemetry | +1624/-123 | 38 | 2026-12-21 09:37:00 | - |
| [#21748](https://github.com/QwenLM/qwen-code/pull/21748) | merged | @doudouOUC | perf(managed-agent): send adjacent Hosted journal commits in one Store transaction | +2150/-127 | 26 | 2026-12-21 10:46:15 | 2026-12-21 15:49:54 |
| [#21764](https://github.com/QwenLM/qwen-code/pull/21764) | merged | @doudouOUC | test(managed-agent): avoid Windows timer rounding in coordination scheduler race jitter | +11/-3 | 1 | 2026-12-21 11:29:04 | 2026-12-21 11:53:15 |
| [#21800](https://github.com/QwenLM/qwen-code/pull/21800) | open | @doudouOUC | perf(managed-agent): support OSS object storage for projected message bodies and session GC | +1735/-237 | 14 | 2026-12-21 15:29:57 | - |

---

## PR 解决问题、实现方式与 feature 处理

| PR | 解决了什么问题 | 最终怎么实现（open/closed 只登记当前观察） | 对应 feature 文档 |
|---|---|---|---|
| [#21693](https://github.com/QwenLM/qwen-code/pull/21693) | 一笔journal commit逐个锁已存在资源；同一活动诊断event反复读写相同record，即使body不变。 | 已合入：JournalResourceWrites先探测存在的resourceId，再一次IN查询锁这些行；无bytes的缺失资源仍查找并拒绝，unique插入竞争仍验证胜者。 | 更新Feature总览、Managed总览、存储与事件架构、可观测性总览；完整实现见 [implementations/pr-21693.md](implementations/pr-21693.md)。 |
| [#21694](https://github.com/QwenLM/qwen-code/pull/21694) | dispatch两次经过审批能力检查，都先读取active Turn，即使该profile及Harness根本不会拒绝附件且审批没有变更。 | 已合入：QwenHostedHarnessConnector先计算attachmentsRefusable：external profile或Harness不支持input attachments时才为附件检查读取active Turn；审批selection实际改变且尚未读时再加载。 | 更新Feature总览、Managed总览、配置与扩展、客户端与投影；完整实现见 [implementations/pr-21694.md](implementations/pr-21694.md)。 |
| [#21696](https://github.com/QwenLM/qwen-code/pull/21696) | 已建立Managed Session head的writer重新acquire仍排队在tenant placement/publication guard后，造成跨Session竞争。 | 已合入：WriterReacquisitionGuards只在已有MANAGED_SESSION head且storage不是EXTERNAL/EPHEMERAL时允许略过两条tenant guard；带RuntimeLifecycleAuthority、首次/无head及外部存储沿用原有placement再publication顺序和有界等待。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证；完整实现见 [implementations/pr-21696.md](implementations/pr-21696.md)。 |
| [#21702](https://github.com/QwenLM/qwen-code/pull/21702) | 公开Turn admission结束后又读worktree ready，响应装配还用通用operation入口重复读取Session等信息。 | 已合入：submitTurnInner对非replayed admission传worktreeChecked，dispatch可复用同一准入事务刚确认的ready；dispatcher claim后仍复查，replay路径不借此绕过自己的规则。 | 更新Feature总览、Managed总览、存储与事件架构、自动任务与交付、客户端与投影；完整实现见 [implementations/pr-21702.md](implementations/pr-21702.md)。 |
| [#21724](https://github.com/QwenLM/qwen-code/pull/21724) | async command Hook在extension process owner还没启动时可能先被250ms答复或status/replay答复成running，调用方据此提前继续。 | 已合入：async extension-owner command的首次及重放/status/cancel答复等待started，非owner保250ms窗口，保持原取消和未知结果语义。 | 更新Feature总览、Managed总览、Hooks、自动任务与交付、恢复与验证；完整实现见 [implementations/pr-21724.md](implementations/pr-21724.md)。 |
| [#21731](https://github.com/QwenLM/qwen-code/pull/21731) | claim已检查worktree，首次runClaimed又查；记录admission只需Session锁却读取完整row及stream快照。 | 已合入：首次runClaimed复用claim的worktree检查，recovery重入前仍检查worktree，CANCELLING仍可继续。 | 更新Feature总览、Managed总览、存储与事件架构、自动任务与交付、恢复与验证；完整实现见 [implementations/pr-21731.md](implementations/pr-21731.md)。 |
| [#21737](https://github.com/QwenLM/qwen-code/pull/21737) | 无OSS候选的单笔commit在进入commit事务后才拒绝无效writer凭证，测试路径也需对齐事务前准入。 | 已合入：JdbcManagedSessionStore对所有commit先validateScope和requireCredential，再进行可选OSS诊断正文预取和RC commit事务；锁内JournalCommit仍重验writer/lease/placement，前置校验不替代权威准入。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证；完整实现见 [implementations/pr-21737.md](implementations/pr-21737.md)。 |
| [#21738](https://github.com/QwenLM/qwen-code/pull/21738) | 即使未来迁移只增加兼容字段/表，旧build也按未知版本和精确结构直接拒绝，无法按声明的兼容策略并行运行。 | 当前open diff：要求每条高于本build最新版本的Flyway记录均success且description以compat空格前缀开头（对应compat_文件名）。 | 更新Feature总览、Managed总览、存储与事件架构、配置与扩展、恢复与验证；完整当前观察见 [implementations/pr-21738.md](implementations/pr-21738.md)。 |
| [#21739](https://github.com/QwenLM/qwen-code/pull/21739) | 已用外部OTel看耗时的部署仍写读Turn/Tool phase_timings_json，缺少只停诊断SQL、不停Trace的配置。 | 当前open diff：增加diagnostics.phase-timings-persistence-enabled，默认true，环境变量QWEN_MANAGED_AGENT_DIAGNOSTICS_PHASE_TIMINGS_PERSISTENCE_ENABLED。 | 更新Feature总览、Managed总览、存储与事件架构、配置与扩展、恢复与验证、可观测性总览、指标与计时、日志关联、客户端与投影；完整当前观察见 [implementations/pr-21739.md](implementations/pr-21739.md)。 |
| [#21748](https://github.com/QwenLM/qwen-code/pull/21748) | 相邻message/model-attempt/batch-plan提交各自付出HTTP、事务及相同准入开销，但不能合并原始commit身份或在外部副作用前漏持久化。 | 已合入：WriterGrant.commitBatches协商后，客户端只暂存batchWithNext标记的commitMessage/hostedModelAttempt/hostedBatchPlan；至多8笔，记录与base64资源计入原8MiB客户端预算。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证、自动任务与交付、客户端与投影、Hooks；完整实现见 [implementations/pr-21748.md](implementations/pr-21748.md)。 |
| [#21764](https://github.com/QwenLM/qwen-code/pull/21764) | 竞态测试用亚毫秒parkNanos制造jitter，Windows定时取整可能把短等待拉长并拖过测试超时。 | 已合入：仅在CoordinationSchedulerTest两段竞态循环中，把LockSupport.parkNanos替换为System.nanoTime截止时间加Thread.onSpinWait的短自旋；保原取消/完成/执行状态断言。 | 更新Feature总览、Managed总览、恢复与验证；完整实现见 [implementations/pr-21764.md](implementations/pr-21764.md)。 |
| [#21800](https://github.com/QwenLM/qwen-code/pull/21800) | private Managed消息已有OSS路径，但公开ma_message大正文、搜索/child relay读取和Session/projection GC仍主要假设inline，外置会读不回或泄漏。 | 当前open diff：在配置与objectStore齐备时把超过64KiB的managed-message-parts投影正文存OSS，否则保inline；resourceId按原Session/item/revision/digest，额外UUID对象key，重复身份仍校验完整内容，事务rollback/重复上传做best-effort对象清理。 | 更新Feature总览、Managed总览、存储与事件架构、配置与扩展、恢复与验证、客户端与投影；完整当前观察见 [implementations/pr-21800.md](implementations/pr-21800.md)。 |

## PR 对应 feature 覆盖

| feature 文档 | 本周新增/复核 PR | 文档动作 |
|---|---|---|
| [Feature总览](../../feature/README.md) | #21693(merged), #21694(merged), #21696(merged), #21702(merged), #21724(merged), #21731(merged), #21737(merged), #21738(open), #21739(open), #21748(merged), #21764(merged), #21800(open) | 最小增量区分main与候选，保留原专题历史。 |
| [Managed总览](../../feature/managed-agents/README.md) | #21693(merged), #21694(merged), #21696(merged), #21702(merged), #21724(merged), #21731(merged), #21737(merged), #21738(open), #21739(open), #21748(merged), #21764(merged), #21800(open) | 最小增量区分main与候选，保留原专题历史。 |
| [存储与事件架构](../../feature/managed-agents/managed-agent-storage-event-architecture.md) | #21693(merged), #21696(merged), #21702(merged), #21731(merged), #21737(merged), #21738(open), #21739(open), #21748(merged), #21800(open) | 最小增量区分main与候选，保留原专题历史。 |
| [恢复与验证](../../feature/managed-agents/managed-agent-recovery-operations.md) | #21696(merged), #21724(merged), #21731(merged), #21737(merged), #21738(open), #21739(open), #21748(merged), #21764(merged), #21800(open) | 最小增量区分main与候选，保留原专题历史。 |
| [配置与扩展](../../feature/managed-agents/managed-agent-config-extensions.md) | #21694(merged), #21738(open), #21739(open), #21800(open) | 最小增量区分main与候选，保留原专题历史。 |
| [自动任务与交付](../../feature/managed-agents/managed-agent-automation.md) | #21702(merged), #21724(merged), #21731(merged), #21748(merged) | 最小增量区分main与候选，保留原专题历史。 |
| [客户端与投影](../../feature/managed-agents/managed-agent-client-surfaces.md) | #21694(merged), #21702(merged), #21739(open), #21748(merged), #21800(open) | 最小增量区分main与候选，保留原专题历史。 |
| [Hooks](../../feature/hooks.md) | #21724(merged), #21748(merged) | 最小增量区分main与候选，保留原专题历史。 |
| [可观测性总览](../../feature/telemetry-observability/README.md) | #21693(merged), #21739(open) | 最小增量区分main与候选，保留原专题历史。 |
| [指标与计时](../../feature/telemetry-observability/06-genai-ttft-retry-and-metrics.md) | #21739(open) | 最小增量区分main与候选，保留原专题历史。 |
| [日志关联](../../feature/telemetry-observability/05-correlation-and-daemon-telemetry.md) | #21739(open) | 最小增量区分main与候选，保留原专题历史。 |

_按个人 PR 口径更新于 2026-12-22_
