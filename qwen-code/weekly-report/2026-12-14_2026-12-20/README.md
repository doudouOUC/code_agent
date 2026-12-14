# qwen-code PRs · 2026-12-14 ~ 2026-12-20 (W51 日更至 12-14)

> 仅收录北京时间2026-12-14由 @doudouOUC 创建的个人PR，UTC半开窗口 `[2026-12-13T16:00:00Z, 2026-12-14T16:00:00Z)`。按createdAt降序分页200候选越过下界后独立过滤作者/创建时间，共23个；不因更新、关闭或合入时间补收。W51首日累计与本日集合相同，旧周不移动。快照对照main `c7a599c700de`，19个merge commit均为main祖先，4个open只能记录当前diff；状态、规模来自同一快照。

**主题**: Boot租约、MQ唤醒/重试、ACP工具与追踪候选

**PR 统计**: 23 PRs - 19 merged / 4 open / 0 closed
**当前已合并 PR 代码量**: +17,723 / -2,392，365 个文件变更
**全量代码量**: +21,906 / -2,983，462 个文件变更
**类型分布**: feat ×8, fix ×7, perf ×5, test ×1, chore ×1, ci ×1
**范围 (scope)**: web-shell ×3, managed-agent ×11, core ×6, serve,core ×1, serve ×1, unscoped ×1

---

## PR 明细

| PR | 状态 | 作者 | 标题 | 代码量 | 文件数 | 创建时间(UTC) | 合并/关闭时间(UTC) |
|---|---|---|---|---:|---:|---|---|
| [#20386](https://github.com/QwenLM/qwen-code/pull/20386) | merged | @doudouOUC | feat(web-shell): load saved details for every Managed tool card | +644/-104 | 20 | 2026-12-13 16:58:26 | 2026-12-14 06:02:54 |
| [#20387](https://github.com/QwenLM/qwen-code/pull/20387) | merged | @doudouOUC | fix(managed-agent): shard EventTransport wake-bootstrap LiteTopic | +582/-62 | 21 | 2026-12-13 17:04:15 | 2026-12-14 03:42:16 |
| [#20388](https://github.com/QwenLM/qwen-code/pull/20388) | merged | @doudouOUC | fix(managed-agent): add bounded producer retry buffer for EventTransport | +1915/-82 | 25 | 2026-12-13 17:04:45 | 2026-12-14 06:51:06 |
| [#20390](https://github.com/QwenLM/qwen-code/pull/20390) | merged | @doudouOUC | perf(core): add exact fast paths to the trailing thinking-tag filter | +43/-0 | 2 | 2026-12-13 17:10:06 | 2026-12-14 03:43:43 |
| [#20392](https://github.com/QwenLM/qwen-code/pull/20392) | merged | @doudouOUC | feat(managed-agent): judge Session head liveness through a boot-aware helper | +416/-76 | 30 | 2026-12-13 17:13:41 | 2026-12-14 03:58:45 |
| [#20393](https://github.com/QwenLM/qwen-code/pull/20393) | merged | @doudouOUC | feat(managed-agent): align CLI gateway WS proxy, TS SDK, and WebShell /acp client (P2-c-web) | +4613/-156 | 18 | 2026-12-13 17:22:11 | 2026-12-14 07:10:47 |
| [#20423](https://github.com/QwenLM/qwen-code/pull/20423) | merged | @doudouOUC | perf(core): check restored Hosted journal records with less CPU | +179/-14 | 4 | 2026-12-14 02:38:11 | 2026-12-14 03:55:45 |
| [#20467](https://github.com/QwenLM/qwen-code/pull/20467) | merged | @doudouOUC | feat(managed-agent): honor extension skillStates defaults | +1091/-25 | 8 | 2026-12-14 06:26:29 | 2026-12-14 07:38:59 |
| [#20471](https://github.com/QwenLM/qwen-code/pull/20471) | merged | @doudouOUC | feat(managed-agent): renew boot leases from the work poll and bound writers by them | +500/-70 | 27 | 2026-12-14 07:04:29 | 2026-12-14 08:12:45 |
| [#20477](https://github.com/QwenLM/qwen-code/pull/20477) | merged | @doudouOUC | perf(core): stop calling Object.defineProperty on every streamed chunk | +170/-35 | 4 | 2026-12-14 07:28:48 | 2026-12-14 08:32:18 |
| [#20479](https://github.com/QwenLM/qwen-code/pull/20479) | merged | @doudouOUC | feat(serve,core): take boot-bounded writer leases on the Hosted Harness | +758/-91 | 19 | 2026-12-14 07:37:24 | 2026-12-14 12:10:37 |
| [#20485](https://github.com/QwenLM/qwen-code/pull/20485) | merged | @doudouOUC | perf(core): skip the UTF-8 and NFC round trips for ASCII Hosted stable IDs | +37/-0 | 2 | 2026-12-14 08:07:27 | 2026-12-14 09:06:13 |
| [#20486](https://github.com/QwenLM/qwen-code/pull/20486) | merged | @doudouOUC | fix(web-shell): reuse cached Managed tool details when reopening a card | +292/-25 | 3 | 2026-12-14 08:09:52 | 2026-12-14 10:21:52 |
| [#20490](https://github.com/QwenLM/qwen-code/pull/20490) | merged | @doudouOUC | fix(managed-agent): harden EventTransport scheduler concurrency, Helm shard validation, and docs | +289/-46 | 18 | 2026-12-14 08:18:20 | 2026-12-14 09:15:13 |
| [#20491](https://github.com/QwenLM/qwen-code/pull/20491) | merged | @doudouOUC | test(managed-agent): pause the convoy case on the boot-aware head lock | +2/-1 | 1 | 2026-12-14 08:38:20 | 2026-12-14 09:12:05 |
| [#20492](https://github.com/QwenLM/qwen-code/pull/20492) | merged | @doudouOUC | chore(core): note why the functionCalls class field needs define semantics | +3/-1 | 1 | 2026-12-14 08:42:09 | 2026-12-14 09:49:36 |
| [#20514](https://github.com/QwenLM/qwen-code/pull/20514) | merged | @doudouOUC | fix(serve): evict superseded placement residents after boot-lease outage | +1186/-36 | 9 | 2026-12-14 11:02:59 | 2026-12-14 15:20:18 |
| [#20535](https://github.com/QwenLM/qwen-code/pull/20535) | merged | @doudouOUC | ci: reduce redundant PR jobs and Managed Agent test setup | +2246/-1501 | 133 | 2026-12-14 13:17:21 | 2026-12-14 15:18:13 |
| [#20536](https://github.com/QwenLM/qwen-code/pull/20536) | merged | @doudouOUC | feat(web-shell): enable Managed ACP auto-WS, local-files Client-MCP wiring, and #20393 follow-ups | +2757/-67 | 20 | 2026-12-14 13:25:48 | 2026-12-14 14:50:22 |
| [#20544](https://github.com/QwenLM/qwen-code/pull/20544) | open | @doudouOUC | fix(managed-agent): harden end-to-end OpenTelemetry tracing and correlation | +2348/-485 | 75 | 2026-12-14 14:20:49 | - |
| [#20554](https://github.com/QwenLM/qwen-code/pull/20554) | open | @doudouOUC | feat(managed-agent): add phase timings to Worker and Harness traces | +1725/-98 | 17 | 2026-12-14 15:34:26 | - |
| [#20567](https://github.com/QwenLM/qwen-code/pull/20567) | open | @doudouOUC | perf(core): compute restored Hosted commit digests with less CPU | +73/-6 | 3 | 2026-12-14 15:51:29 | - |
| [#20569](https://github.com/QwenLM/qwen-code/pull/20569) | open | @doudouOUC | fix(managed-agent): answer an undelivered automation operation as retryable | +37/-2 | 2 | 2026-12-14 15:58:37 | - |

---

## PR 解决问题、实现方式与 feature 处理

| PR | 解决了什么问题 | 最终怎么实现（open/closed 只登记当前观察） | 对应 feature 文档 |
|---|---|---|---|
| [#20386](https://github.com/QwenLM/qwen-code/pull/20386) | Managed卡片只有投影摘要时，除Shell/Read以外的工具展开也可能看不到已保存的输入或结果。 | 已合入：新增managedToolDetailsLoader，把带前缀callId的末段映射为itemId，按选中Session/clientId调用原toolDetails读取口。 | 更新Feature总览、Managed总览、客户端与投影；完整实现见 [implementations/pr-20386.md](implementations/pr-20386.md)。 |
| [#20387](https://github.com/QwenLM/qwen-code/pull/20387) | 所有未归属Session唤醒共用一个bootstrap LiteTopic，某成员持有未确认消息后故障会扩大阻塞范围。 | 已合入：WakeBootstrapLanes按Session字符串hash混合后floorMod选lane。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证、配置与扩展、LiteTopic可行性、LiteTopic阶段计划；完整实现见 [implementations/pr-20387.md](implementations/pr-20387.md)。 |
| [#20388](https://github.com/QwenLM/qwen-code/pull/20388) | Broker启动降级或异步发送瞬态失败时直接丢通知，会增加SQL轮询兜底延迟。 | 已合入：Publisher共享ProducerRetryBuffer处理journal/public发送。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证、配置与扩展、LiteTopic可行性、LiteTopic阶段计划；完整实现见 [implementations/pr-20388.md](implementations/pr-20388.md)。 |
| [#20390](https://github.com/QwenLM/qwen-code/pull/20390) | 流式普通文本及已判定literal内容仍重复执行尾标签扫描。 | 已合入：literalContent已锁定时直接releaseAll；无pending、非空行且新片段没有换行、markup或fence字符，并确认两种tail不含左尖括号时走普通文本快路。 | 更新Feature总览；完整实现见 [implementations/pr-20390.md](implementations/pr-20390.md)。 |
| [#20392](https://github.com/QwenLM/qwen-code/pull/20392) | 仅按writer/activation存储期限判定，会让已死亡Harness持有的长租约head继续阻挡恢复。 | 已合入：新增ma_harness_boot及head.writer_boot_epoch，HeadLiveness把writer/activation期限与原boot epoch的存活一起判定；epoch为空仍走旧期限。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证、自动任务与交付；完整实现见 [implementations/pr-20392.md](implementations/pr-20392.md)。 |
| [#20393](https://github.com/QwenLM/qwen-code/pull/20393) | Java已有ticket认证的ACP能力，但浏览器网关、SDK和Managed会话UI没有完整消费路径。 | 已合入：CLI仅把精确/managed/acp（managed-only为/acp）且携带qwen-bearer子协议的upgrade转给Java /acp，不转cookie/Authorization/HMAC。 | 更新Feature总览、Managed总览、客户端与投影、SDK、配置与扩展；完整实现见 [implementations/pr-20393.md](implementations/pr-20393.md)。 |
| [#20423](https://github.com/QwenLM/qwen-code/pull/20423) | 恢复同一条记录时，原始JSON扫描后又重复遍历event/commit字段结构。 | 已合入：合法JSON先JSON.parse，再汇总解析树的key数量、有限数与深度，并在原文数key；key数不符或深度超限回原重复key扫描器给出准确拒绝。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证；完整实现见 [implementations/pr-20423.md](implementations/pr-20423.md)。 |
| [#20467](https://github.com/QwenLM/qwen-code/pull/20467) | 标准扩展清单能声明默认关闭Skill，但Managed包编译未遵循，导致不期望的Skill进入贡献目录。 | 已合入：抽出parseSkillStates/resolveSkillDefaultEnabled与普通扩展共用：名称trim/lowercase且校验，值须boolean，未配置默认true。 | 更新Feature总览、Managed总览、配置与扩展、客户端与投影；完整实现见 [implementations/pr-20467.md](implementations/pr-20467.md)。 |
| [#20471](https://github.com/QwenLM/qwen-code/pull/20471) | boot-aware head判定需要真实boot期限、epoch推进及writer绑定，才能让长租约在进程失联后失效。 | 已合入：已认证且广告boot-lease/1的poll调用JdbcHarnessBootLeaseStore，DB时钟续60秒；本Java按boot缓存15秒续写节拍，过期后重续先增epoch，reply回bootLeaseEpoch。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证、自动任务与交付、配置与扩展；完整实现见 [implementations/pr-20471.md](implementations/pr-20471.md)。 |
| [#20477](https://github.com/QwenLM/qwen-code/pull/20477) | 每个流片段同步SDK functionCalls时使用Object.defineProperty，带来重复运行时调用。 | 已合入：把syncFunctionCallsField抽出；保留descriptor/原型查找与setter路径。 | 更新Feature总览；完整实现见 [implementations/pr-20477.md](implementations/pr-20477.md)。 |
| [#20479](https://github.com/QwenLM/qwen-code/pull/20479) | Server广告boot租约后，Harness还需调整writer/activation续租并能在boot epoch变化后重获权限。 | 已合入：pull Harness广告boot-lease/1；Store仅在grant.bootLease为true且原配置租期不少于60秒时选合同最大租期，较短显式配置保留。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证、自动任务与交付、配置与扩展；完整实现见 [implementations/pr-20479.md](implementations/pr-20479.md)。 |
| [#20485](https://github.com/QwenLM/qwen-code/pull/20485) | 恢复大量ASCII稳定ID时重复UTF-8 roundtrip和NFC检查。 | 已合入：先执行原boundedString（字节长度/控制字符等），仅printable ASCII直接返回；其他字符仍执行UTF-8可往返与NFC验证。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证；完整实现见 [implementations/pr-20485.md](implementations/pr-20485.md)。 |
| [#20486](https://github.com/QwenLM/qwen-code/pull/20486) | 卡片折叠卸载后再次展开会重新取同一终态详情，既浪费请求也可能持续显示loading。 | 已合入：以loader为WeakMap键、callId为内部Map键缓存成功详情，并要求status和toolDetailsRevision同时匹配。 | 更新Feature总览、Managed总览、客户端与投影；完整实现见 [implementations/pr-20486.md](implementations/pr-20486.md)。 |
| [#20490](https://github.com/QwenLM/qwen-code/pull/20490) | 同步Broker重连/owner reconcile可能占据单线程而延误重试，Chart与Java对分片名上限也需一致。 | 已合入：专用eventTransportScheduler池从1改2线程，让1秒flush不必总排在慢Broker任务后；重试缓冲仍靠原flushing/inFlight锁防重入。 | 更新Feature总览、Managed总览、存储与事件架构、配置与扩展、恢复与验证、LiteTopic可行性、LiteTopic阶段计划；完整实现见 [implementations/pr-20490.md](implementations/pr-20490.md)。 |
| [#20491](https://github.com/QwenLM/qwen-code/pull/20491) | 新增boot列子查询后，旧精确SQL拦截器不再命中真实head锁语句，会使锁序测试失去预期暂停点。 | 已合入：仅更新ManagedSessionGuardConvoyIT中ordinary authorization测试的预期SELECT，加入HeadLiveness.bootLeaseColumn，继续在原Session root先于head的路径制造交错；无生产修改。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证；完整实现见 [implementations/pr-20491.md](implementations/pr-20491.md)。 |
| [#20492](https://github.com/QwenLM/qwen-code/pull/20492) | 把class-field helper按assignment方式下编译会对getter-only SDK原型赋值并抛错，维护者需要知道这一约束。 | 已合入：只在function-calls-field.ts原说明后补两行：需要define class-field语义以遮蔽getter，不应改为assignment lowering；无控制流或测试变动。 | 更新Feature总览；完整实现见 [implementations/pr-20492.md](implementations/pr-20492.md)。 |
| [#20514](https://github.com/QwenLM/qwen-code/pull/20514) | boot失联后SQL可能已把Session交给新placement，旧Harness恢复却仍保留本地resident，阻挡同进程新epoch加载或继续回调写入。 | 已合入：renew恢复遇精确403 writer_credential_invalid或409 placement_changed/released/writer_conflict，且resident有placement时，进入单flight本地驱逐。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证、自动任务与交付；完整实现见 [implementations/pr-20514.md](implementations/pr-20514.md)。 |
| [#20535](https://github.com/QwenLM/qwen-code/pull/20535) | 已确定不需Node行为验证的PR仍占构建矩阵，Java/MySQL与Hosted重场景又集中在少数lane并重复初始化数据库。 | 已合入：仅trusted base分类成功且lint通过的docs_only/github_ci_only/java_only允许required聚合接受预期skipped，其余仍要求build/shards成功。 | 更新Feature总览、Managed总览、恢复与验证；完整实现见 [implementations/pr-20535.md](implementations/pr-20535.md)。 |
| [#20536](https://github.com/QwenLM/qwen-code/pull/20536) | P2-c-web有底层WS/MCP能力，但默认仍HTTP、挂载目录控制和能力探测没有形成真实使用路径。 | 已合入：ManagedAgentWebShell默认acpTransport=auto，保显式http/ws。 | 更新Feature总览、Managed总览、客户端与投影、SDK、配置与扩展；完整实现见 [implementations/pr-20536.md](implementations/pr-20536.md)。 |
| [#20544](https://github.com/QwenLM/qwen-code/pull/20544) | 异步回调、SQL Harness通道、Runtime和浏览器错误链可能丢parent/requestId，噪声span与原始错误字段还会污染观测。 | 当前open diff：在Java异步wrap恢复requestId/traceId/spanId，MQ发送与消费、Harness/Runtime回调保持原context，加入recordSafeError类名/领域码路径。 | 更新Feature总览、Managed总览、恢复与验证、客户端与投影、可观测性总览、Span树、上下文传播、敏感字段边界、日志关联、指标与计时；完整当前观察见 [implementations/pr-20544.md](implementations/pr-20544.md)。 |
| [#20554](https://github.com/QwenLM/qwen-code/pull/20554) | 单个HTTP或Harness exchange总时长不足以区分排队、连接、执行和读响应的成本。 | 当前open diff：在HarnessRequestChannel记录enqueue、queue wait及execution/outcome，优先SQL原始duration，无delivery观察时不伪造execution span字段。 | 更新Feature总览、Managed总览、可观测性总览、Span树、上下文传播、指标与计时；完整当前观察见 [implementations/pr-20554.md](implementations/pr-20554.md)。 |
| [#20567](https://github.com/QwenLM/qwen-code/pull/20567) | record parser已证明commit marker字段，但恢复又用通用managedToolDigest重复执行宽对象校验。 | 当前open diff：新增decodedManagedSessionCommitDigest，只给已解析marker按原canonical JSON排序/编码后SHA-256；storage解码改用该入口。 | 更新Feature总览、Managed总览、存储与事件架构、恢复与验证；完整当前观察见 [implementations/pr-20567.md](implementations/pr-20567.md)。 |
| [#20569](https://github.com/QwenLM/qwen-code/pull/20569) | 自动任务mutation尚未发给任何Harness就因placement变更/释放失败时，调用者可能误把可重试结果读作最终409。 | 当前open diff：仅在unobtained把harness_placement_changed与harness_placement_released两种ManagedAgentException加入unknown-answer映射，返回503 automation_operation_unknown并要求同key重试；原HarnessHttpFailure业务拒绝及其他领域错误保留原分类，不创建新operation。 | 更新Feature总览、Managed总览、恢复与验证、自动任务与交付；完整当前观察见 [implementations/pr-20569.md](implementations/pr-20569.md)。 |

## PR 对应 feature 覆盖

| feature 文档 | 本周新增/复核 PR | 文档动作 |
|---|---|---|
| [Feature总览](../../feature/README.md) | #20386(merged), #20387(merged), #20388(merged), #20390(merged), #20392(merged), #20393(merged), #20423(merged), #20467(merged), #20471(merged), #20477(merged), #20479(merged), #20485(merged), #20486(merged), #20490(merged), #20491(merged), #20492(merged), #20514(merged), #20535(merged), #20536(merged), #20544(open), #20554(open), #20567(open), #20569(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [Managed总览](../../feature/managed-agents/README.md) | #20386(merged), #20387(merged), #20388(merged), #20392(merged), #20393(merged), #20423(merged), #20467(merged), #20471(merged), #20479(merged), #20485(merged), #20486(merged), #20490(merged), #20491(merged), #20514(merged), #20535(merged), #20536(merged), #20544(open), #20554(open), #20567(open), #20569(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [存储与事件架构](../../feature/managed-agents/managed-agent-storage-event-architecture.md) | #20387(merged), #20388(merged), #20392(merged), #20423(merged), #20471(merged), #20479(merged), #20485(merged), #20490(merged), #20491(merged), #20514(merged), #20567(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [恢复与验证](../../feature/managed-agents/managed-agent-recovery-operations.md) | #20387(merged), #20388(merged), #20392(merged), #20423(merged), #20471(merged), #20479(merged), #20485(merged), #20490(merged), #20491(merged), #20514(merged), #20535(merged), #20544(open), #20567(open), #20569(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [配置与扩展](../../feature/managed-agents/managed-agent-config-extensions.md) | #20387(merged), #20388(merged), #20393(merged), #20467(merged), #20471(merged), #20479(merged), #20490(merged), #20536(merged) | 最小增量区分原范围、后续main和open，保留历史。 |
| [自动任务与交付](../../feature/managed-agents/managed-agent-automation.md) | #20392(merged), #20471(merged), #20479(merged), #20514(merged), #20569(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [客户端与投影](../../feature/managed-agents/managed-agent-client-surfaces.md) | #20386(merged), #20393(merged), #20467(merged), #20486(merged), #20536(merged), #20544(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [SDK](../../feature/sdk.md) | #20393(merged), #20536(merged) | 最小增量区分原范围、后续main和open，保留历史。 |
| [LiteTopic可行性](../../feature/managed-agents/managed-agent-rocketmq-litetopic-feasibility.md) | #20387(merged), #20388(merged), #20490(merged) | 最小增量区分原范围、后续main和open，保留历史。 |
| [LiteTopic阶段计划](../../feature/managed-agents/managed-agent-rocketmq-litetopic-implementation-plan.md) | #20387(merged), #20388(merged), #20490(merged) | 最小增量区分原范围、后续main和open，保留历史。 |
| [可观测性总览](../../feature/telemetry-observability/README.md) | #20544(open), #20554(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [Span树](../../feature/telemetry-observability/02-span-tree-and-creation.md) | #20544(open), #20554(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [上下文传播](../../feature/telemetry-observability/03-context-propagation-and-concurrency.md) | #20544(open), #20554(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [敏感字段边界](../../feature/telemetry-observability/04-sensitive-attributes-and-pii.md) | #20544(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [日志关联](../../feature/telemetry-observability/05-correlation-and-daemon-telemetry.md) | #20544(open) | 最小增量区分原范围、后续main和open，保留历史。 |
| [指标与计时](../../feature/telemetry-observability/06-genai-ttft-retry-and-metrics.md) | #20544(open), #20554(open) | 最小增量区分原范围、后续main和open，保留历史。 |

_按个人 PR 口径更新于 2026-12-15_
