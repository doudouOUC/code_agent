# qwen-code PRs · 2026-11-30 ~ 2026-12-06 (W49 日更至 11-30)

> 本次整理北京时间2026-11-30创建的 @doudouOUC 个人PR；UTC半开窗口 `[2026-11-29T16:00:00Z, 2026-11-30T16:00:00Z)`，共12个，均merged至main。新到旧分页越过下界后按author/createdAt独立过滤，不因合入、关闭或更新时间补收其他作者/周。状态/规模为北京时间2026-12-01凌晨快照，对照main `347961396523`。W48归档仍保原创建周，P1.2旧候选的后续代码不能倒算为其已合入。

**主题**: P1.2 holder通道、stream-free Turn与release围栏，P3容量/首次认领，外部Workspace drain及跨Broker文件恢复

**PR 统计**: 12 PRs - 12 merged / 0 open / 0 closed
**当前已合并 PR 代码量**: +6,023 / -576，151 个文件变更
**全量代码量**: +6,023 / -576，151 个文件变更
**类型分布**: feat ×7, fix ×3, docs ×1, test ×1
**范围 (scope)**: managed-agent ×10, sdk-java ×1, cli ×1

---

## PR 明细

| PR | 状态 | 作者 | 标题 | 代码量 | 文件数 | 创建时间(UTC) | 合并/关闭时间(UTC) |
|---|---|---|---|---:|---:|---|---|
| [#18684](https://github.com/QwenLM/qwen-code/pull/18684) | merged | @doudouOUC | feat(managed-agent): Store holder requests for pull-held Sessions (P1.2) | +589/-11 | 12 | 2026-11-29 16:16:53 | 2026-11-29 17:10:40 |
| [#18688](https://github.com/QwenLM/qwen-code/pull/18688) | merged | @doudouOUC | feat(sdk-java): Let the Hosted Harness client use a supplied HttpClient | +128/-9 | 2 | 2026-11-29 17:08:35 | 2026-11-29 17:53:51 |
| [#18690](https://github.com/QwenLM/qwen-code/pull/18690) | merged | @doudouOUC | feat(managed-agent): Connect the P1.2 holder channel end to end | +1706/-121 | 33 | 2026-11-29 18:10:37 | 2026-11-30 02:40:33 |
| [#18705](https://github.com/QwenLM/qwen-code/pull/18705) | merged | @doudouOUC | feat(managed-agent): Make pull-held Turns stream-free (P1.2 step 3a) | +766/-62 | 24 | 2026-11-30 03:47:06 | 2026-11-30 05:45:05 |
| [#18708](https://github.com/QwenLM/qwen-code/pull/18708) | merged | @doudouOUC | feat(managed-agent): Let pollers outside the pool claim pull-held Sessions (P1.2 step 3b) | +548/-96 | 20 | 2026-11-30 04:47:21 | 2026-11-30 06:38:29 |
| [#18720](https://github.com/QwenLM/qwen-code/pull/18720) | merged | @doudouOUC | fix(managed-agent): Fence holder requests on release | +163/-17 | 5 | 2026-11-30 07:17:38 | 2026-11-30 07:44:06 |
| [#18722](https://github.com/QwenLM/qwen-code/pull/18722) | merged | @doudouOUC | docs(managed-agent): Design Harness pull for Turn dispatch and live signals (P3) | +530/-0 | 2 | 2026-11-30 07:51:45 | 2026-11-30 09:42:56 |
| [#18725](https://github.com/QwenLM/qwen-code/pull/18725) | merged | @doudouOUC | test(managed-agent): Mount the Harness work routes in the surface gates | +3/-0 | 3 | 2026-11-30 08:27:00 | 2026-11-30 09:05:09 |
| [#18728](https://github.com/QwenLM/qwen-code/pull/18728) | merged | @doudouOUC | fix(managed-agent): Resume original external Workspace provision during drain | +445/-121 | 12 | 2026-11-30 08:47:19 | 2026-11-30 09:39:35 |
| [#18736](https://github.com/QwenLM/qwen-code/pull/18736) | merged | @doudouOUC | feat(cli): Cap the Sessions a Hosted Harness claims (P3.1) | +134/-15 | 11 | 2026-11-30 09:29:52 | 2026-11-30 14:52:09 |
| [#18737](https://github.com/QwenLM/qwen-code/pull/18737) | merged | @doudouOUC | feat(managed-agent): Place new Sessions by Harness claim (P3.2) | +641/-97 | 20 | 2026-11-30 09:35:09 | 2026-11-30 15:57:45 |
| [#18751](https://github.com/QwenLM/qwen-code/pull/18751) | merged | @doudouOUC | fix(managed-agent): Resolve external file sessions across Broker replicas | +370/-27 | 7 | 2026-11-30 11:31:24 | 2026-11-30 12:26:50 |

---

## PR 解决问题、实现方式与 feature 处理

| PR | 解决了什么问题 | 最终怎么实现（open/closed 只登记当前观察） | 对应 feature 文档 |
|---|---|---|---|
| [#18684](https://github.com/QwenLM/qwen-code/pull/18684) | 控制面进程内等待不能让另一 Java 副本交付同一 holder 请求；超时、换代及关闭时还需区分从未交付和可能已执行，不能盲目重试未知写入。 | 已合入：请求表、DB deadline、boot/epoch围栏和交付证据；原PR不含通道接线。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维；完整实现见 [implementations/pr-18684.md](implementations/pr-18684.md)。 |
| [#18688](https://github.com/QwenLM/qwen-code/pull/18688) | SDK 自建 HTTP 客户端时无法将原有能力协商、错误和 boot 校验复用于持久 holder 通道；重新实现整套 SDK 会分裂契约。 | 已合入：调用方HttpClient承载原SDK协商与调用，生命周期仍归调用方。 | 更新Feature 总览、Managed Agents、SDK、存储与事件架构、配置与扩展；完整实现见 [implementations/pr-18688.md](implementations/pr-18688.md)。 |
| [#18690](https://github.com/QwenLM/qwen-code/pull/18690) | 仅有请求表和SDK注入还不能将Session后续调用送到poller；直接HTTP与poll两套路径若混用，会丢失原placement围栏或把已执行但丢回复的写入重复执行。 | 已合入：SQL请求→holder poll→loopback→reply；原增量仍静态池，client-files注册不支持。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维、自动任务与交付、配置与扩展、客户端与交互、SDK；完整实现见 [implementations/pr-18690.md](implementations/pr-18690.md)。 |
| [#18705](https://github.com/QwenLM/qwen-code/pull/18705) | fresh ingest旁路不足以覆盖重新附着、blocked观察和已结算重放；这些路径若继续打开Harness事件流，会在只经poll可达的holder上失败。取消也不能抢走正推送终态的holder租约。 | 已合入：pull-held原Turn lease先交接再events/push，取消经通道并保单终态。 | 更新Feature 总览、Managed Agents、存储与事件架构、恢复与运维、自动任务与交付、Session 存储、SDK；完整实现见 [implementations/pr-18705.md](implementations/pr-18705.md)。 |
| [#18708](https://github.com/QwenLM/qwen-code/pull/18708) | 通道已接通但claim仍限定配置成员；Java不能主动访问未配置poller，也不能在尚未交付第一个请求时通过该通道完成自身capabilities协商。 | 已合入：ingest/能力门下允许池外poller，既有holder在关claim后仍可收请求。 | 更新Feature 总览、Managed Agents、存储与事件架构、恢复与运维、自动任务与交付、配置与扩展、客户端与交互；完整实现见 [implementations/pr-18708.md](implementations/pr-18708.md)。 |
| [#18720](https://github.com/QwenLM/qwen-code/pull/18720) | 请求在writer释放后、下一次takeover前仍处于PENDING/DELIVERED时，旧holder可能收到或回答已撤销placement的请求；不能只在epoch递增时围栏。 | 已合入：release原事务过期当前epoch请求，takeover继续撤销更旧epoch。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维；完整实现见 [implementations/pr-18720.md](implementations/pr-18720.md)。 |
| [#18722](https://github.com/QwenLM/qwen-code/pull/18722) | P1.2可交接已释放Session，但全新Session仍由Java先选成员；冷开并发不是常驻容量上限，claim重试及信号poll也尚无同负载延迟测量。 | 仅设计合入：P3.0–3.3分片；后续容量/首次认领实现另案，不等于测量验收。 | 更新Feature 总览、Managed Agents、存储与事件架构、恢复与运维、自动任务与交付、配置与扩展；完整实现见 [implementations/pr-18722.md](implementations/pr-18722.md)。 |
| [#18725](https://github.com/QwenLM/qwen-code/pull/18725) | work controller改为依赖pool开关后，surface测试只开harness-pull未开pool，可能在未挂载路由的上下文检查契约，失去真实覆盖。 | 仅测试合入：开启pool使surface门真正挂载work routes，不改生产准入。 | 更新Feature 总览、Managed Agents、客户端与交互、配置与扩展、恢复与运维；完整实现见 [implementations/pr-18725.md](implementations/pr-18725.md)。 |
| [#18728](https://github.com/QwenLM/qwen-code/pull/18728) | 外部Workspace首次provision已持久保存seed但尚无lease/attestation时，close/drain不能证明原worker已停；把它直接当不存在或另起身份都会破坏退休和清理。 | 已合入：持久drain fence下重放原seed取得停机证明，不重新准入为READY。 | 更新Feature 总览、Managed Agents、恢复与运维、存储与事件架构、Session 存储、配置与扩展；完整实现见 [implementations/pr-18728.md](implementations/pr-18728.md)。 |
| [#18736](https://github.com/QwenLM/qwen-code/pull/18736) | freeSlots只限制同时冷开8个，常驻数很大仍会继续认领；drain/重开时简单相加还会重复计同一个Session。 | 已合入：可选常驻claim上限，去重resident/opening；不限制push create或驱逐。 | 更新Feature 总览、Managed Agents、自动任务与交付、配置与扩展、恢复与运维、存储与事件架构；完整实现见 [implementations/pr-18736.md](implementations/pr-18736.md)。 |
| [#18737](https://github.com/QwenLM/qwen-code/pull/18737) | 没有placement/managed head的Session不能被旧takeover+passive load认领，第一Turn仍需静态push成员；只扩大候选集会把不存在的journal当作可load。 | 已合入：默认关闭的首次placement-only claim、原create经holder通道；保push fallback。 | 更新Feature 总览、Managed Agents、自动任务与交付、配置与扩展、Session 存储、存储与事件架构、恢复与运维、客户端与交互；完整实现见 [implementations/pr-18737.md](implementations/pr-18737.md)。 |
| [#18751](https://github.com/QwenLM/qwen-code/pull/18751) | 文件历史/工具请求落到未持本地Session缓存的Broker时会误报not found；release也可能缺原Runtime附着。新建Runtime或泛化所有provider的缓存回补都会越过原身份边界。 | 已合入：external-files冷副本attest/adopt原Session，无新acquire或常规请求重派发。 | 更新Feature 总览、Managed Agents、恢复与运维、存储与事件架构、Session 存储、客户端与交互；完整实现见 [implementations/pr-18751.md](implementations/pr-18751.md)。 |

## PR 对应 feature 覆盖

| feature 文档 | 本周新增/复核 PR | 文档动作 |
|---|---|---|
| [Feature 总览](../../feature/README.md) | #18684(merged), #18688(merged), #18690(merged), #18705(merged), #18708(merged), #18720(merged), #18722(merged), #18725(merged), #18728(merged), #18736(merged), #18737(merged), #18751(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |
| [Managed Agents](../../feature/managed-agents/README.md) | #18684(merged), #18688(merged), #18690(merged), #18705(merged), #18708(merged), #18720(merged), #18722(merged), #18725(merged), #18728(merged), #18736(merged), #18737(merged), #18751(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |
| [Session 存储](../../feature/managed-agents/managed-agent-session-storage.md) | #18684(merged), #18690(merged), #18705(merged), #18720(merged), #18728(merged), #18737(merged), #18751(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |
| [存储与事件架构](../../feature/managed-agents/managed-agent-storage-event-architecture.md) | #18684(merged), #18688(merged), #18690(merged), #18705(merged), #18708(merged), #18720(merged), #18722(merged), #18728(merged), #18736(merged), #18737(merged), #18751(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |
| [恢复与运维](../../feature/managed-agents/managed-agent-recovery-operations.md) | #18684(merged), #18690(merged), #18705(merged), #18708(merged), #18720(merged), #18722(merged), #18725(merged), #18728(merged), #18736(merged), #18737(merged), #18751(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |
| [配置与扩展](../../feature/managed-agents/managed-agent-config-extensions.md) | #18688(merged), #18690(merged), #18708(merged), #18722(merged), #18725(merged), #18728(merged), #18736(merged), #18737(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |
| [自动任务与交付](../../feature/managed-agents/managed-agent-automation.md) | #18690(merged), #18705(merged), #18708(merged), #18722(merged), #18736(merged), #18737(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |
| [客户端与交互](../../feature/managed-agents/managed-agent-client-surfaces.md) | #18690(merged), #18708(merged), #18725(merged), #18737(merged), #18751(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |
| [SDK](../../feature/sdk.md) | #18688(merged), #18690(merged), #18705(merged) | 按原diff与最新main增量同步，保留设计/启用/未执行验收边界。 |

_按个人 PR 口径更新于 2026-12-01_
