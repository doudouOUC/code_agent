# qwen-code PRs · 2026-12-07 ~ 2026-12-13 (W50 日更至 12-07)

> 本次仅整理北京时间2026-12-07创建的 @doudouOUC PR，UTC窗口 `[2026-12-06T16:00:00Z, 2026-12-07T16:00:00Z)`；W50当前累计窗口相同。独立按createdAt降序分页100个候选并越过下界后过滤author/createdAt，得到15个本人PR；不按更新、关闭或合入时间补收。北京时间2026-12-08凌晨快照，对照main `5afe3392f9e7`；13个merged均在main，2个open只登记当前diff，旧周归属不移动。

**主题**: 请求期限/所有权、journal降载、ACP P0/P1及Hook输入与保留清理

**PR 统计**: 15 PRs - 13 merged / 2 open / 0 closed
**当前已合并 PR 代码量**: +7,164 / -629，109 个文件变更
**全量代码量**: +9,596 / -1,014，137 个文件变更
**类型分布**: fix ×5, perf ×6, feat ×3, test ×1
**范围 (scope)**: managed-agent ×12, cli ×2, core ×1

---

## PR 明细

| PR | 状态 | 作者 | 标题 | 代码量 | 文件数 | 创建时间(UTC) | 合并/关闭时间(UTC) |
|---|---|---|---|---:|---:|---|---|
| [#19313](https://github.com/QwenLM/qwen-code/pull/19313) | merged | @doudouOUC | fix(managed-agent): keep default Hosted delivery in id order and count undriven recovered Turns | +179/-12 | 9 | 2026-12-06 16:32:27 | 2026-12-06 17:45:15 |
| [#19314](https://github.com/QwenLM/qwen-code/pull/19314) | merged | @doudouOUC | perf(cli): coalesce streamed Hosted text into fewer journal commits | +675/-24 | 12 | 2026-12-06 16:41:05 | 2026-12-06 17:47:19 |
| [#19316](https://github.com/QwenLM/qwen-code/pull/19316) | merged | @doudouOUC | perf(core): read a persisted Hosted definition once for the commits that close over it | +112/-15 | 2 | 2026-12-06 16:53:50 | 2026-12-06 17:43:10 |
| [#19320](https://github.com/QwenLM/qwen-code/pull/19320) | merged | @doudouOUC | perf(managed-agent): read inline Session resources without a read lease | +125/-30 | 5 | 2026-12-06 17:06:29 | 2026-12-06 18:05:56 |
| [#19324](https://github.com/QwenLM/qwen-code/pull/19324) | merged | @doudouOUC | perf(managed-agent): commit a journal transaction with fewer statements | +192/-136 | 19 | 2026-12-06 17:22:40 | 2026-12-07 02:19:03 |
| [#19328](https://github.com/QwenLM/qwen-code/pull/19328) | merged | @doudouOUC | perf(managed-agent): read the Turn once per Hosted event ingest push | +30/-11 | 3 | 2026-12-06 18:00:44 | 2026-12-07 03:41:55 |
| [#19355](https://github.com/QwenLM/qwen-code/pull/19355) | merged | @doudouOUC | fix(managed-agent): end a delivered Hosted request at its stored deadline | +62/-25 | 7 | 2026-12-07 02:53:15 | 2026-12-07 07:45:09 |
| [#19367](https://github.com/QwenLM/qwen-code/pull/19367) | merged | @doudouOUC | fix(cli): poll again at once after a new placement-only Hosted claim | +49/-4 | 4 | 2026-12-07 05:16:58 | 2026-12-07 09:33:00 |
| [#19385](https://github.com/QwenLM/qwen-code/pull/19385) | merged | @doudouOUC | fix(managed-agent): close open Hosted requests once their holder loses ownership | +287/-115 | 5 | 2026-12-07 08:48:41 | 2026-12-07 10:14:43 |
| [#19391](https://github.com/QwenLM/qwen-code/pull/19391) | merged | @doudouOUC | feat(managed-agent): align /acp with standard Daemon ACP capabilities (P0) | +2421/-125 | 11 | 2026-12-07 11:13:02 | 2026-12-07 15:20:09 |
| [#19393](https://github.com/QwenLM/qwen-code/pull/19393) | merged | @doudouOUC | fix(managed-agent): chunk Hosted Hook inputs above 60 KiB within the 8 MiB budget | +1722/-98 | 23 | 2026-12-07 11:44:50 | 2026-12-07 14:44:26 |
| [#19396](https://github.com/QwenLM/qwen-code/pull/19396) | open | @doudouOUC | feat(managed-agent): align /acp transport, errors, session/permission, usage, and WebSocket (P1) | +2192/-193 | 12 | 2026-12-07 12:10:19 | - |
| [#19397](https://github.com/QwenLM/qwen-code/pull/19397) | merged | @doudouOUC | test(managed-agent): add MySQL 8.4 Hosted cleanup retention replay and schema rollback acceptance | +1044/-0 | 2 | 2026-12-07 12:17:41 | 2026-12-07 12:54:36 |
| [#19405](https://github.com/QwenLM/qwen-code/pull/19405) | merged | @doudouOUC | perf(managed-agent): batch Hosted work-poll body and workspace reads | +266/-34 | 7 | 2026-12-07 13:42:19 | 2026-12-07 14:59:22 |
| [#19409](https://github.com/QwenLM/qwen-code/pull/19409) | open | @doudouOUC | feat(managed-agent): remove Runtime Broker retention toggle after acceptance | +240/-192 | 16 | 2026-12-07 14:00:49 | - |

---

## PR 解决问题、实现方式与 feature 处理

| PR | 解决了什么问题 | 最终怎么实现（open/closed 只登记当前观察） | 对应 feature 文档 |
|---|---|---|---|
| [#19313](https://github.com/QwenLM/qwen-code/pull/19313) | 三列delivery索引会让缺turnSlots的旧FIFO查询失去原访问路径；已恢复但尚未active的Turn也会被误认为空闲槽。 | 已合入：原两列(holder_boot_id,state) delivery索引恢复，另保留三列turn_delivery索引供分类交付；不把旧端缺省路径改成非prompt优先。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维、配置与扩展、自动任务与交付；完整实现见 [implementations/pr-19313.md](implementations/pr-19313.md)。 |
| [#19314](https://github.com/QwenLM/qwen-code/pull/19314) | 每个provider文本chunk都提交journal会放大SQL事务，同时必须保留首字可见性、撤回及终态前完整文本。 | 已合入：HostedTextDeltaStream首段仍立即commit；后续pending文本以200ms窗口合并，累计达到3072 UTF-8字节时提前flush，commitText仍按3KiB上限切分。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维、自动任务与交付；完整实现见 [implementations/pr-19314.md](implementations/pr-19314.md)。 |
| [#19316](https://github.com/QwenLM/qwen-code/pull/19316) | 模型请求与definition会被后续事务反复闭包提交，单项released缓存不能同时保留这些已知嵌套引用。 | 已合入：HTTP资源store将单项released改为最多32项known映射，仅保ref/nested，不保bytes。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维；完整实现见 [implementations/pr-19316.md](implementations/pr-19316.md)。 |
| [#19320](https://github.com/QwenLM/qwen-code/pull/19320) | MYSQL_INLINE字节已由查询完整取回，仍创建保留读租约和更新last_verified_at会增加非必要写语句。 | 已合入：owner单读先保credential、head/scope/readgrant检查，读出inline行后核对scope和存储完整性，返回前requireLive；缺失或非inline仍回原readResource。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维；完整实现见 [implementations/pr-19320.md](implementations/pr-19320.md)。 |
| [#19324](https://github.com/QwenLM/qwen-code/pull/19324) | 同一提交反复读Session/placement/storage/operation状态，多个投影还独立解析相同record bytes，增加语句和CPU工作。 | 已合入：lockCommitRoot以原FOR UPDATE根读一次返回placement、storageId、retention注册和retired状态，已注册根不再先做upsert；未注册仍补原锁/注册。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维；完整实现见 [implementations/pr-19324.md](implementations/pr-19324.md)。 |
| [#19328](https://github.com/QwenLM/qwen-code/pull/19328) | 非终态push在写事件和形成receipt时再次查询相同Turn，过滤掉的尾事件仍需要正确推进水位。 | 已合入：HarnessEventRecorder记录acceptedThrough，flush后该水位用于判断是否补记录过滤尾部。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维、自动任务与交付；完整实现见 [implementations/pr-19328.md](implementations/pr-19328.md)。 |
| [#19355](https://github.com/QwenLM/qwen-code/pull/19355) | Java发现交付状态变化时再给完整回复预算，会比SQL已存deadline多等一轮，延迟死holder后的重试。 | 已合入：HarnessRequestStore新增remainingMillis，JDBC以deadline减同一次查询的DB NOW，缺行返回0。 | 更新Feature 总览、Managed Agents、存储与事件架构、恢复与运维、自动任务与交付；完整实现见 [implementations/pr-19355.md](implementations/pr-19355.md)。 |
| [#19367](https://github.com/QwenLM/qwen-code/pull/19367) | load:null的新claim已完成placement，但CLI不计为fresh，可能带20秒长轮询参数等待原create请求。 | 已合入：poll结果中的新placement-only claim也计fresh；只有load非空才真正调用load。 | 更新Feature 总览、Managed Agents、存储与事件架构、恢复与运维、自动任务与交付；完整实现见 [implementations/pr-19367.md](implementations/pr-19367.md)。 |
| [#19385](https://github.com/QwenLM/qwen-code/pull/19385) | 原等待只在leased续期时检查holder；普通或已交付请求可能在死holder上等到完整回复期限。 | 已合入：HolderWaits保留50ms批查open items，并约每500ms为Session-item批查live pull-held集合；缺活holder时唤醒，仍有5秒安全重查。 | 更新Feature 总览、Managed Agents、存储与事件架构、恢复与运维、自动任务与交付；完整实现见 [implementations/pr-19385.md](implementations/pr-19385.md)。 |
| [#19391](https://github.com/QwenLM/qwen-code/pull/19391) | Managed /acp原有基础prompt/load不足以供标准客户端完成会话管理、模式/模型设置和工具/计划/问题交互。 | 已合入：initialize按实际能力声明loadSession、configOptions、image/embeddedContext和list/resume；新增authenticate、resume/list/close、set_config_option/set_mode/set_model等方法，复用原actor/Workspace授权、模型/审批revision CAS及CLOSE生命周期operation。 | 更新Feature 总览、Managed Agents、客户端与交互、配置与扩展、Session 存储、存储与事件架构、恢复与运维；完整实现见 [implementations/pr-19391.md](implementations/pr-19391.md)。 |
| [#19393](https://github.com/QwenLM/qwen-code/pull/19393) | Hook input嵌进60KiB计划资源会过早拒绝长工具输入；审批、取消、恢复和native快照必须能找到同一输入闭包。 | 已合入：小计划保原inline input；较大计划改存inputRef，超过60KiB的输入按原始字节切managed-hook-input-part并发布managed-hook-input-chunks清单。 | 更新Feature 总览、Managed Agents、配置与扩展、Session 存储、存储与事件架构、恢复与运维、自动任务与交付；完整实现见 [implementations/pr-19393.md](implementations/pr-19393.md)。 |
| [#19396](https://github.com/QwenLM/qwen-code/pull/19396) | P0依赖先开返回流及Session header，缺标准错误分类、显式permission RPC、usage事件和复用SQL状态的WebSocket传输。 | 当前open diff：HTTP/WS共用dispatchMessage与FrameSink，允许POST先于GET，Session可由params解析且有header时必须匹配，通知不发RPC回复；保严格JSON/frame/initialize检查、拒batch，扩错误分类及10MiB文本上限。 | 更新Feature 总览、Managed Agents、客户端与交互、配置与扩展、Session 存储、存储与事件架构、恢复与运维；完整当前观察见 [implementations/pr-19396.md](implementations/pr-19396.md)。 |
| [#19397](https://github.com/QwenLM/qwen-code/pull/19397) | H2不能证明MySQL保留清理原子性、原release重放，以及Flyway/Broker初始化或部分catalog回退拒绝。 | 已合入：只新增/扩展两个verification测试文件，无生产实现。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维、自动任务与交付、配置与扩展；完整实现见 [implementations/pr-19397.md](implementations/pr-19397.md)。 |
| [#19405](https://github.com/QwenLM/qwen-code/pull/19405) | 每个成功CAS交付都单独SELECT body，恢复writer凭据还逐Session查询workspace，放大一批请求的往返。 | 已合入：请求交付先收集成功CAS的id并累计原body预算，再一次id IN读取body，按claimed id原顺序重组；Session-free交付也复用批读，保PENDING/deadline及holder CAS，非prompt优先和turnSlots上限不变。 | 更新Feature 总览、Managed Agents、Session 存储、存储与事件架构、恢复与运维、自动任务与交付；完整实现见 [implementations/pr-19405.md](implementations/pr-19405.md)。 |
| [#19409](https://github.com/QwenLM/qwen-code/pull/19409) | Runtime Broker开启后仍可能因独立retention.enabled缺省false而不运行已配置的清理；现有开关回滚语义也需对应测试更新。 | 当前open diff：删独立retention.enabled及环境变量入口，仅以runtime-broker.enabled=true装配；保原max-age、batch及scan-delay。 | 更新Feature 总览、Managed Agents、配置与扩展、Session 存储、存储与事件架构、恢复与运维、自动任务与交付；完整当前观察见 [implementations/pr-19409.md](implementations/pr-19409.md)。 |

## PR 对应 feature 覆盖

| feature 文档 | 本周新增/复核 PR | 文档动作 |
|---|---|---|
| [Feature 总览](../../feature/README.md) | #19313(merged), #19314(merged), #19316(merged), #19320(merged), #19324(merged), #19328(merged), #19355(merged), #19367(merged), #19385(merged), #19391(merged), #19393(merged), #19396(open), #19397(merged), #19405(merged), #19409(open) | 增量区分main/open及验证边界，保留历史。 |
| [Managed Agents](../../feature/managed-agents/README.md) | #19313(merged), #19314(merged), #19316(merged), #19320(merged), #19324(merged), #19328(merged), #19355(merged), #19367(merged), #19385(merged), #19391(merged), #19393(merged), #19396(open), #19397(merged), #19405(merged), #19409(open) | 增量区分main/open及验证边界，保留历史。 |
| [Session 存储](../../feature/managed-agents/managed-agent-session-storage.md) | #19313(merged), #19314(merged), #19316(merged), #19320(merged), #19324(merged), #19328(merged), #19391(merged), #19393(merged), #19396(open), #19397(merged), #19405(merged), #19409(open) | 增量区分main/open及验证边界，保留历史。 |
| [存储与事件架构](../../feature/managed-agents/managed-agent-storage-event-architecture.md) | #19313(merged), #19314(merged), #19316(merged), #19320(merged), #19324(merged), #19328(merged), #19355(merged), #19367(merged), #19385(merged), #19391(merged), #19393(merged), #19396(open), #19397(merged), #19405(merged), #19409(open) | 增量区分main/open及验证边界，保留历史。 |
| [恢复与运维](../../feature/managed-agents/managed-agent-recovery-operations.md) | #19313(merged), #19314(merged), #19316(merged), #19320(merged), #19324(merged), #19328(merged), #19355(merged), #19367(merged), #19385(merged), #19391(merged), #19393(merged), #19396(open), #19397(merged), #19405(merged), #19409(open) | 增量区分main/open及验证边界，保留历史。 |
| [配置与扩展](../../feature/managed-agents/managed-agent-config-extensions.md) | #19313(merged), #19391(merged), #19393(merged), #19396(open), #19397(merged), #19409(open) | 增量区分main/open及验证边界，保留历史。 |
| [自动任务与交付](../../feature/managed-agents/managed-agent-automation.md) | #19313(merged), #19314(merged), #19328(merged), #19355(merged), #19367(merged), #19385(merged), #19393(merged), #19397(merged), #19405(merged), #19409(open) | 增量区分main/open及验证边界，保留历史。 |
| [客户端与交互](../../feature/managed-agents/managed-agent-client-surfaces.md) | #19391(merged), #19396(open) | 增量区分main/open及验证边界，保留历史。 |

_按个人 PR 口径更新于 2026-12-08_
