# Managed Agent Server 对接 RocketMQ LiteTopic 可行性与架构增效分析

## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20387](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20387.md)、[#20388](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20388.md)、[#20490](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20490.md)。

原可行性中的bootstrap单lane现已按Session分16片，1片可兼容旧名；生产者新增默认1024条内存重试，永久拒绝仍丢、溢出drop-newest、关闭丢剩余。SQL兜底仍在，尚不能由这些实现推导多租户控制快车道/预览旁路/持久outbox全部完成。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#20052](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20052.md)、[#20067](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20067.md)。

本节替代原2026-12-10基线中“Broker不可达硬阻断”与缺客户端/Chart配置的现状：已实现不可达启动降级和统一TLS/namespace/ACL配置。SQL保持权威，degraded publish可drop；分片池、预览旁路、控制快车道等原计划不因此自动完成，需另有实现与验收。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


> - **分析日期**：2026-12-10
> - **qwen-code 审计范围**：`packages/managed-agent-server/**`（六大 Maven 生产模块与 `verification` 门禁）、`packages/cli/src/serve/**`（Hosted Harness）、`deploy/kubernetes/**`、`docs/design/`
> - **核心关联 Issue / PR**：[#13200](https://github.com/QwenLM/qwen-code/issues/13200)、[#14249](https://github.com/QwenLM/qwen-code/issues/14249)、[#14753](https://github.com/QwenLM/qwen-code/issues/14753)、[#17542](https://github.com/QwenLM/qwen-code/issues/17542)、[#17727](https://github.com/QwenLM/qwen-code/issues/17727)、[#18594](https://github.com/QwenLM/qwen-code/pull/18594)、[#18833](https://github.com/QwenLM/qwen-code/issues/18833)、[#18873](https://github.com/QwenLM/qwen-code/issues/18873)、[#18888](https://github.com/QwenLM/qwen-code/issues/18888)、[#18945](https://github.com/QwenLM/qwen-code/issues/18945)、[#18948](https://github.com/QwenLM/qwen-code/pull/18948)、[#19031](https://github.com/QwenLM/qwen-code/pull/19031)、[#19166](https://github.com/QwenLM/qwen-code/issues/19166)、[#19188](https://github.com/QwenLM/qwen-code/issues/19188)、[#19232](https://github.com/QwenLM/qwen-code/issues/19232)、[#19314](https://github.com/QwenLM/qwen-code/pull/19314)、[#19367](https://github.com/QwenLM/qwen-code/pull/19367)、[#19478](https://github.com/QwenLM/qwen-code/pull/19478)
> - **对标中间件基线**：Apache RocketMQ `5.5.0+` LiteTopic（RIP-83）及多语言 gRPC SDK（`rocketmq-client-java@5.2.2+`、`rocketmq-client-nodejs@1.1.0+`）

---

## 0. 结论

**核心判断：不仅可行，而且 `qwen-code` 控制面已经在底层完成了初步接入，但真正的吞吐红利与流程简化空间仍未释放。**

代码库审计显示，`packages/managed-agent-server` 并非从零开始评估消息中间件：社区已在架构基线提案（`#13200`）中将 **Apache RocketMQ 5.5.0+ LiteTopic（RIP-83）** 确立为首选 P2 `EventTransport` 后端，随后通过 `MQ2b`合入了可选的 LiteTopic 日志事件传输实现（由 `qwen.managed-agent.event-transport.enabled` 开关控制，默认关闭），并在 CI 流水线中建立了基于 **RocketMQ 5.5.1 + MySQL 8.4** 的多节点故障门禁。然而，当前已落地的 `MQ2b` 严格局限于 **`ManagedAgentStore.publishAfterCommit` 之后的跨控制面节点唤醒与物化通知**；而在系统负载最重的四条核心链路上——**Hosted Harness 拉取式任务调度（`HarnessWorkPoll`）、高频流式输出写入（`HarnessEventIngest`）、多智能体跨会话异步中继（`ChildResultRelay` / `SessionMessageRelay`）以及多租户细粒度流控**——系统依然高度依赖 MySQL 表轮询、行锁竞争与单进程内存状态。

将 RocketMQ LiteTopic 从当前的“提交后通知窄通道”纵深扩展至数据平面与控制信令平面，结合现有代码路径的参数建模、同源生产系统 Qoder Cloud Agents（`qwen-code 1.0 Preview` 已融合 Qoder Harness 能力，其在日均 2,000 万任务规模下深度采用 LiteTopic）与阿里云 RocketMQ-A2A（FSE 2026）基准测试数据，预期可获得以下核心收益：

1. **流式写库压力大幅卸载**：通过 LiteTopic 实现“流式打字机预览与块级持久化分离”，按当前 `250 ms` 推送周期建模可削减约 **95%** 的流式 MySQL 写入事务（在 Qoder 对比逐帧落库的生产实践中降幅达 **99% 以上**）。
2. **控制交互延迟收敛至预算内**：利用事件驱动的 `Ready Set` 与专属控制通道替代轮询等待，可将跨副本取消、工具权限审批等交互延迟从认领加载阻塞下的最高 **1,000 ms** 压降至约 **61-122 ms（P95 单跳至双跳估算）**，稳定收敛于 `qwen-code` P3 阶段设定的 **250 ms** 交互预算之内。
3. **分布式状态与流控流程显著简化**：会话级专属 LiteTopic（`Session-as-Topic`）配合 Broker 端 RocksDB 位点持久化、TTL 自动回收与 `ConsumeResultSuspend` 非阻塞挂起，可消除多副本重复全表与日志扫描、前端粘性会话路由（Sticky Session）以及复杂的业务层多租户限流线程池管理。

> **架构红线与前置约束**：
> - **事务权威不可替代**：`managed-agent-server` 的单写者代际栅栏（Epoch / Generation Fencing）、幂等键裁决及运行时生命周期授权（`RuntimeLifecycleAuthority`）必须继续以 MySQL 单事务提交为唯一事实源，路线图中提及的远期 `P4 MQ-first` 接纳路径在缺乏持久化源日志前提下不宜引入。
> - **物理配额硬约束**：工程实现必须适配 LiteTopic **单队列最高 200 TPS 消费上限**（强制要求开启 `200 ms` 级文本合并推送）、**单客户端默认 2,000 订阅配额上限（错误码 `42902`）及 TTL 过期删除后在线订阅配额不自动释放的特殊规则**。
> - **单机零依赖底线**：必须保留 `event-transport.enabled=false` 的零外部中间件默认回退能力，保障单机开发者模式（`qwen serve --managed`）的轻量开箱体验。

---

## 1. 现状盘点：已落地的 MQ2b 基线与四大深层瓶颈

根据结构评审文档（`docs/design/2026-10-31-managed-agent-structure-review.md`），`packages/managed-agent-server` 已包含约 13.6 万行生产级 Java 代码与约 24.5 万行验证测试代码，通过 ArchUnit（`ModuleArchitectureTest`）强约束划分为 `contracts`（~24.0K 行）、`persistence`（~57.4K 行）、`control-plane`（~20.1K 行）、`adapters`（~15.5K 行）、`server`（~12.6K 行）与 `runtime-broker`（~6.4K 行）六大生产模块，对外暴露 187 个 HTTP 端点并在 V1 基线 Schema 中维护 38 张核心表，与运行在 Node.js 22+ 上的 TypeScript `Hosted Harness` 及外部沙箱 Worker 协同工作。

### 1.1 已落地基线：局限于提交后通知的控制面唤醒通道

在 `docs/design/2026-09-20-managed-agent-storage-event-architecture.md` 及补充提案 `#13200` 中，维护团队对比了 `rocketmq | redis-streams | sql` 三类传输后端，指出传统普通 Topic 面临“每会话一 Topic 导致元数据与空轮询 CPU 爆炸”或“共享 Topic 导致扇出过滤与队头阻塞”的两难，从而锁定 RocketMQ 5.5.0+ LiteTopic 作为 P2 事件传输标准。随后合入的 `MQ2b`在 `EventTransportConfiguration` 中落地了三项机制：

1. **事务接纳边界严格后置**：Session 事件序列递增、Turn 状态流转、Harness 游标推进均在单个 MySQL 本地事务中原子提交；仅当事务提交后，`ManagedAgentStore.publishAfterCommit` 通过 Spring `TransactionSynchronization.afterCommit()` 触发 `CommittedEventPublisher`，将通知副本发往父主题（如 `qwen-managed-events`，配置 `+message.type=LITE`）下的会话级 LiteTopic。
2. **写者归属动态对账与跨节点唤醒**：后台定时任务 `eventTransportOwnerReconcileTask`（生产默认 `owner-reconcile-interval=1s`）周期性执行 `OwnerSubscriptions.reconcile()`，检索当前节点挂载的 `attachedSessions` 与写者身份，动态调用 `subscribeLite` 与 `unsubscribeLite`，传递跨节点唤醒（Wakes）与物化通知（Materialization Notices）；`#18594` 还在双 JVM 多节点测试中引入了专用 RocketMQ 延迟主题以验证会话资源 GC。
3. **启动期能力探针校验**：当 `qwen.managed-agent.event-transport.enabled=true` 时，控制面在创建共享生产者前执行两项启动探针，强制检验 Broker 连通性、`enableLmq` 能力及预置消费组。

### 1.2 现状架构与深化对接目标架构对比

```mermaid
flowchart TB
  subgraph Current["现状架构（MQ2b 仅用于提交后跨节点唤醒）"]
    direction LR
    C_Client["Web / IDE 客户端"] -- "粘性 SSE / 重连查库回放" --> C_CP["Java 控制面多副本"]
    C_CP -- "1. Work-Poll 轮询争锁 (1s 认领暂停空窗)" --> C_DB[("MySQL 8.4\n权威状态 + 队列轮询 + 250ms 流式落库")]
    C_Harness["Node.js Hosted Harness"] -- "2. 每 200-250ms 流式写库事务" --> C_DB
    C_CP -- "3. 多副本重复分页扫描 Relay/Journal" --> C_DB
    C_CP -. "afterCommit 窄通道唤醒 MQ2b" .-> C_RMQ[["RocketMQ LiteTopic\n仅 qwen-managed-events"]]
  end

  subgraph Target["深化对接架构（MySQL 坚守事务权威 + LiteTopic 承载流式/信令/流控）"]
    direction LR
    T_Client["Web / IDE 客户端"] -- "无状态 SSE (Offset 断点续推)" --> T_CP["Java 控制面无状态副本"]
    T_CP -- "权威状态 / 幂等键 / 代际栅栏单事务提交" --> T_DB[("MySQL 8.4\n仅存权威事件块、状态检查点与栅栏")]
    T_Harness["Node.js Hosted Harness"] -- "仅块闭合时提交持久化事件" --> T_DB
    T_Harness -- "200ms 合并预览帧旁路直推" --> T_LT1[["LiteTopic: preview/{sessionId}"]]
    T_LT1 -- "按需订阅续推" --> T_CP
    T_CP -- "Cancel / Approval 快车道 (<250ms)" --> T_LT2[["LiteTopic: ctrl/{harnessId}"]]
    T_LT2 -- "Ready Set 精准唤醒" --> T_Harness
    T_CP -- "排他保序中继唤醒 & 租户 Suspend 流控" --> T_LT3[["LiteTopic: relay/{sessionId} & quota/{tenantId}"]]
  end
```

### 1.3 尚未触及的四大效率与流程复杂度痛点

随着 `#18948` 将 Hosted Harness 统一为纯拉取式调度（移除推送模式）以及 `#19031` 将 Kubernetes Helm 部署拆分为独立的多副本控制面与 `-harness` Deployment，“以关系型数据库表充当高并发 RPC 队列与实时流式管道”的瓶颈集中暴露：

1. **Hosted Harness 工作拉取（`HarnessWorkPoll`）的队头阻塞与惊群锁竞争（`#19188`、`#19232`）**：
   - **1 秒认领暂停阻塞**：当某个会话的认领（Claim）处于加载阶段尚未获取写者锁时，Java 侧在 `HarnessWorkPoll.java#L355-L369` 立即向轮询返回重提议并重复构建负载，触发 `hosted-harness-work-poll.ts#L563-L566` 暂停 **1 秒** 后再轮询。在此 1 秒无轮询打开的空窗期内，该 Harness 进程驻留的**所有其他活跃会话**的取消（Cancel）、权限审批（Approval）与新 Turn 提交全部等待，超出 P3 阶段 `250 ms` 交互预算达 4 倍（`#19367` 仅消除了纯放置类认领的 1 秒停顿，加载期认领阻塞仍需双端协议重构）。
   - **惊群抢锁与 4 线程池饥饿**：认领需求变化唤醒所有空闲 Poller 时，各 Poller 按相同顺序读取同一批候选行并在**获取行锁前**各自构建完整认领负载（`HarnessWorkPoll.java#L388-L401`），仅一个胜出、其余作废并排队等锁；同时认领、请求投递与 `50 ms` 唤醒滴答在 `HarnessWorkPoll.java#L55` 共享仅 **4 个工作线程**，一旦租户生命周期认领在 `JdbcHarnessPlacementStore.java#L525-L529` 无超时持有租户守卫锁，整个实例的请求投递即陷入停滞。
   - **入队超时与状态探测风暴**：`HarnessRequestChannel.java#L173-L196` 从**入队时刻**而非送达时刻起算 30 秒超时；叠加事件摄取路径未清理 `HostedHarnessClient.activePrompts` 内存账本，导致后续每轮 Turn 均先通过 `ma_harness_request` 发起 `GET /session/:id/status` 并在 Harness 事件循环上触发全日志扫描（`eventsInSequenceRange(1, sequence)`）。在 `32 req/s` 过载压测中，P95 入队前延迟高达 **101.66 秒**，其中 `89.99 秒` 消耗在 `GET /status` 探测上。
2. **高频流式输出（`HarnessEventIngest`）对 MySQL 的持续写放大**：
   - Hosted Harness 以 `250 ms` 为固定周期批量推送事件（`event-ingest.ts:210`，每批最多 64 条）。尽管 `#19314` 将流式文本合并为首帧立即提交、后续每 `200 ms` 或 `3 KiB` 提交一次，且 `#19328`、`#19478`、`#19497`、`#19502` 将单次推送压缩至单写事务与单次写者查询，但**每个 `200-250 ms` 的打字机增量切片仍需执行一次 MySQL 写事务**。在 1,000 并发流式 Turn 下产生约 `4,000 TPS` 数据库写入，4,000 并发流式 Turn 下达 `16,000 TPS`。
   - 此外，驻留会话各自通过独立定时器续期激活与写者租约产生约 `170 req/s` 背景请求（`#19232`），且健康汇报器在每次轮询后及每 5 秒复制并扫描所有驻留会话的已提交事件（`hosted-harness-session.ts#L140-L150`）。
3. **多副本内存状态割裂与跨会话中继的重复数据库扫描（`#18945`）**：
   - `HostedCleanupRetryCoordinator` 的在途集合与退避状态、`JdbcWakeRecoveryStore.pendingProofs` 的日志扫描进度均保存在单进程内存中，导致每个控制面副本在每个退避窗口重复检查同一批清理项、重扫同一批日志。
   - `ExternalRuntimeProvisioner.MAX_PLACEMENTS` 硬编码上限为 `1024` 且按进程驻留永不驱逐，非粘性路由下各副本最终占满相同绑定并返回 `503 runtime_external_capacity`。
   - `ManagedSideQueryService.cancel` 仅能立即中止本进程侧边查询，跨副本取消需等待归属副本每秒一次的 SQL 对账。
   - 多智能体协作中的 `ChildResultRelay`（扫描 Flyway V54 `qwen_managed_child_relay`）与 `SessionMessageRelay`（分页扫描 V64 `qwen_managed_session_message_relay` 并争抢租约）同样依赖多副本持续轮询数据库推进状态机。
4. **长耗时同步锁等待与缺乏细粒度非阻塞流控（`#19166`）**：
   - `#19166` 预生产事故显示，调用方在持有会话操作锁期间同步导入扩展源码包（`ManagedExtensionPackageService.java:202` 新建 `120 s` 窗口而忽略外层截止时间，`LinkedPackagePreparation.await` 上限达 `11 分钟`），单次持锁 `12,087 ms`，导致另一副本等待 `9,982 ms` 后因 `lock_unavailable` 触发 `SESSION_BUSY` 超时，原生会话绑定被迫推迟至约 28 秒后。
   - 诸如 `POST /session/:id/recap` 等触发快速模型侧边查询的纯成本端点在 v1 中无任何限流保护，缺乏基础设施级的每租户非阻塞背压机制。

---

## 2. 核心增效与流程简化场景：LiteTopic 可深化的四大演进方向

依托 RocketMQ 5.5.0+ LiteTopic 的底层原语——**父主题命名空间下的百万级动态子通道、替代海量 `ConsumeQueue` 小文件的 RocksDB 键值索引引擎（`LiteCQ`）、类 `epoll` 的 `Ready Set` 事件驱动合并拉取、下沉至 `ClientID` 维度的免重平衡排他订阅以及 `ConsumeResultSuspend` 通道级非阻塞挂起**——可针对性解耦上述瓶颈。

### 2.1 定量收益与容量边界测算基线

#### 表 1：控制信令交互延迟对比（对标 P3 阶段 250 ms 预算红线）

| 信令传输路径 | 典型延迟 (ms) | 对比 250 ms P3 预算 | 关键成因与机制说明 |
| --- | --- | --- | --- |
| Work-Poll 认领加载暂停阻塞 (`#19188`) | `1,000` | 超预算 `4.0x` | 认领加载未获写者锁期间遇到重提议暂停轮询 `1 s`，阻塞同实例其他会话请求 |
| 跨副本侧边查询取消对账 (`#18945`) | `1,000` | 超预算 `4.0x` | 非归属进程无法直接中止内存调用，需等待归属副本 `1 s` 周期 SQL 对账 |
| LiteTopic 双跳指令下发 + 执行回执 (P95) | `122` | 预算内 (`48.8%`) | 按 2.5M 会话 / 25k TPS 实测单跳 P95 `61 ms` 测算双跳往返，预留充足处理余量 |
| LiteTopic 单跳控制推送 (P95) | `61` | 预算内 (`24.4%`) | `Ready Set` 事件驱动精准唤醒，消除空轮询开销 |
| LiteTopic 单跳控制推送 (均值) | `26` | 预算内 (`10.4%`) | 6M-15M 会话 / 50k TPS 基准实测均值稳定在 `26 ms` |

#### 表 2：流式输出“预览与持久化分离”对 MySQL 写 TPS 的卸载测算

> 建模假设：20% 驻留会话处于活跃流式生成；现有模式按 `250 ms` 周期执行单事务落库（每秒 4 次）；解耦模式将 `200 ms` 预览帧直推 LiteTopic 旁路，仅在平均每 `5 s` 内容块闭合时写入 MySQL 一次；单 `LitePushConsumer` 按默认 `2,000` 订阅配额计算最小实例数。

| 驻留会话总数 | 并发活跃流式 Turn (20%) | 现有 250ms 持续落库 TPS | LiteTopic 旁路 + 5s 块落库 TPS | MySQL 写事务降幅 | 最小 LitePushConsumer 实例数 (@2,000 配额) |
| --- | --- | --- | --- | --- | --- |
| `100` | `20` | `80` | `4` | `-95.0%` | `1` |
| `1,000` | `200` | `800` | `40` | `-95.0%` | `1` |
| `5,000` | `1,000` | `4,000` | `200` | `-95.0%` | `3` |
| `20,000` | `4,000` | `16,000` | `800` | `-95.0%` | `10` |

#### 表 3：单会话 LiteTopic 队列 200 TPS 硬上限安全水位核算

| 流式推送模式 | 单通道消息速率 (TPS) | 单队列硬上限 (TPS) | 配额占用率 | 风险评估 |
| --- | --- | --- | --- | --- |
| 未合并高速模型逐 Token 推送 | `~120` | `200` | `60.0%` | **高风险**：叠加工具调用与状态帧极易触顶触发单通道限流 |
| `#19314` 合并推送 (`200 ms` / `3 KiB`) | `~5` | `200` | `2.5%` | **安全达标**：首帧即发保障 TTFT，后续聚合留有 `97.5%` 安全余量 |

### 2.2 方向一：流式输出“预览与持久化分离”与无状态 SSE 断线续传

当前 `HarnessEventIngest` 与 `SessionEventHub` 将实时打字机预览与权威状态持久化耦合在同一高频写库路径上。参考 Qoder Serverless Harness 生产实践（峰值每秒 `1,200-1,850` 任务、`116 万-185 万` 原始流式事件下将流式相关数据库写入削减 **99% 以上**），可引入独立预览父主题 `qwen-managed-preview`（`message.type=LITE`），按 `preview/{sessionId}` 动态生成会话通道：

- **写路径卸载**：Hosted Harness 复用 `#19314` 的 `200 ms` / `3 KiB` 帧合并逻辑，将未闭合的增量文本帧直接发往 `preview/{sessionId}` LiteTopic，完全绕过 MySQL；**仅当完整文本块、推理块或工具调用闭合结算时**，才通过事务路径落盘 MySQL 权威事件表。
- **无状态 SSE 续推**：控制面所有 SSE 节点均转为无状态网关。客户端因网络切换或滚动发布携带 `Last-Event-ID` 重连至任意副本时，新副本调用 `LitePushConsumer.subscribeLite("preview/" + sessionId, OffsetOption)`（支持零基显式 Offset、`LAST`、`MIN`、`MAX`、`TailN` 等策略），直接从 Broker 侧 RocksDB 持久化位点精确续推，旧副本在连接断开时调用 `unsubscribeLite()` 即可释放订阅，彻底省去负载均衡层粘性会话配置。

### 2.3 方向二：Hosted Harness 控制快车道与无状态单步 Worker 演进

根据 RocketMQ 5.x 多语言 gRPC SDK 矩阵，Node.js 官方客户端 **`rocketmq-client-nodejs`（`1.1.0+`）** 已完整支持 `Producer`、`LitePushConsumer` 与 `LiteSimpleConsumer`，运行在 Node.js 22+ 上的 Hosted Harness 可直接接入，形成两阶段演进：

- **短期“控制快车道”方案**：保留 SQL 放置认领事务作为写者所有权唯一裁决，为在线 Harness 实例建立 `ctrl/{harnessInstanceId}` 专属 LiteTopic。当发生 **Cancel**、**Approval**、**跨副本 `ManagedSideQueryService.cancel`** 或**已驻留会话的新 Turn 提交**时，控制面写库后立即向该通道推送轻量指令。依托 Broker `Ready Set` 将传统多通道轮询的 $O(N)$ 开销降为 $O(1)$ 合并拉取，绕开 `HarnessWorkPoll` 认领加载期的 `1,000 ms` 暂停空窗，使端到端控制延迟稳定落在 `250 ms` P3 预算内。
- **中长期“手脑分离”无状态 Worker 终态**：对标 Qoder Cloud Agents 架构，将常驻持有数百会话并高频续期租约的 Harness 改造为按步拉取 LiteTopic 指令的无状态计算池——单步推理或工具调用完成后写回事件总线并立即释放内存归还池中，等待人工审批或外部工具期间零实例占用、零租约心跳噪声（Qoder 生产数据显示会话启动 P99 `< 500 ms`，沙箱基础设施成本降至常驻模式的约 **1%**）。

### 2.4 方向三：多智能体编排与跨会话中继简化

针对 SubAgents（`H4b`）、Dynamic Workflows（`H4c`）及 Agent Teams Lead Mailbox（`H4e-b2`，复用 `H4d-b` `session_message` 血缘边）中的跨会话协同，可将 `ChildResultRelay` 与 `SessionMessageRelay` 统一接入 `relay/{targetSessionId}` LiteTopic（消费组配置为 `Exclusive` 排他模式）：

- **天然单队列顺序交接**：当父会话提交 `startChildRun` / `planned` 消息或子会话抵达终态时，由 `afterCommit` 钩子向 `relay/{targetSessionId}` 发送唤醒信令。由于每个 LiteTopic 仅含单个队列且排他模式下由唯一客户端单线程顺序处理，天然契合 `SessionMessageRelay`“同源同目标按提交序严格交接、最多 8 条在途”的保序要求，免去多副本并发争抢数据库租约锁的空转开销。
- **扩缩容零重平衡**：LiteTopic 订阅关系绑定在 `ClientID` 连接级别而非传统消费组级别，控制面副本扩缩容不触发全局 Rebalance；原有 SQL 轮询可降频为 `30-60 秒` 一次的兜底对账，根除多副本重复扫描（`#18945`）。

### 2.5 方向四：长耗时外部操作解耦与每租户非阻塞流控

- **异步包准备与外部工具结算**：针对扩展源码包导入（`#19166`）、外部工作区 Shell 执行（`#18888`）及长耗时 MCP 工具调用，引入 `task/{operationId}` LiteTopic，将“持会话锁同步等待 `120 s`”改为“记录幂等键与 `configurationPending` 后立即释放会话锁 + 异步进度与终态收据唤醒”，既满足同键安全重试返回已结算收据的契约，又消除跨副本 `SESSION_BUSY` 锁饥饿。
- **每租户 `ConsumeResultSuspend` 非阻塞流控**：将模型调度、`/session/:id/recap` 等高成本请求按 `quota/{tenantId}` 路由至专属 LiteTopic。当检测到某租户超出 QPS 或 Token 预算时，消费监听器直接返回 `ConsumeResultSuspend.of(Duration.ofMillis(500))`（支持 `50-5,000 ms` 动态分级调节）：Broker **仅暂停该租户 LiteTopic 的拉取**，物理消费线程立即归还线程池处理其他租户请求，且挂起消息不计入失败重试、不进死信队列（阿里云百炼网关同类实践使被拒请求比例降至原先的约 **1/10**）。

### 2.6 各子系统对接收益与改造评估汇总

| 目标子系统与当前实现 | 当前核心痛点与瓶颈 | LiteTopic 对接方案设计 | 预期效率提升 | 流程简化价值 | 改造侵入度 |
| --- | --- | --- | --- | --- | --- |
| **跨节点提交后通知**（`MQ2b`，`OwnerSubscriptions`） | `enabled=true` 时若 Broker 不可达直接阻断控制面启动（`#14249`） | 保持 `publishAfterCommit` 边界，增加启动降级断路器与订阅配额分片池 | 已具备 `Ready Set` $O(1)$ 合并拉取，基准 P95 `47-81 ms` | 免预建海量通知 Topic，闲置会话通道按 TTL 自动回收 | **极低**（存量加固） |
| **流式输出与前端 SSE**（`HarnessEventIngest` + `SessionEventHub`） | 每 `200-250 ms` 写一次 MySQL 事务；跨副本重连依赖查库回放 | 新增 `preview/{sessionId}` 直推合并预览帧；仅在内容块闭合时写 MySQL | **削减约 95%（250ms 基线）至 >99%（逐帧基线）流式写库 TPS** | **SSE 网关无状态化**，省去粘性路由，依托 Broker 位点精确断点续推 | **中等**（预览与持久化分离） |
| **Harness 控制与任务调度**（`HarnessWorkPoll` + `ma_harness_request`） | 认领加载暂停 `1 s` 阻塞同实例取消/审批；多 Poller 抢锁浪费负载；4 线程易饥饿 | Node.js Harness 引入 `rocketmq-client-nodejs@1.1.0+` 订阅控制快车道 | 取消/审批延迟从最高 `1,000 ms` 降至 **`61-122 ms`（达标 `250 ms` P3 预算）** | 消除无效负载预构建与 `30 s` 入队超时引发的状态探测风暴（`#19232`） | **中高**（Java/TS 双端能力协商） |
| **多智能体与跨会话中继**（`ChildResultRelay` / `SessionMessageRelay` / `#18945`） | 多副本重复全表分页扫描与日志重扫；跨副本侧边查询取消滞后 `1 s` | 事务提交后向 `relay/{sessionId}` 投递排他保序唤醒；SQL 降频为兜底对账 | 消除随副本数倍增的空转轮询；跨副本中断从 `1 s` 收敛至 `26-61 ms` | 单队列排他消费天然保障同会话边顺序交接，扩缩容零消费组重平衡 | **低至中等**（扩展现有 `EventTransport`） |
| **长耗时操作与多租户流控**（包导入 `#19166` / 外部工具 / `/recap`） | 同步等待持会话锁 `12.09 s` 致并发副本超时；缺乏每租户非阻塞背压 | `task/{opId}` 异步结算释放锁持有期；消费端按 `{tenantId}` 执行 `ConsumeResultSuspend` | 消除 `SESSION_BUSY` 锁等待超时；支持 `50-5,000 ms` 单通道限流且**零线程阻塞** | 免除手写多级优先级队列、分布式限流器及慢租户隔离线程池 | **中等**（需保持 `#19166` 幂等键兼容） |

---

## 3. 架构红线、配额约束与横向中间件对比

### 3.1 坚守 MySQL 状态权威与低延迟直连边界

1. **绝不以 MQ ACK 推断权威进度**：`managed-agent-server` 的高可靠性建立在数据库事务不变量之上，包括工作区与写者代际栅栏（`workspaceGeneration`、`#18873` 共享工作区退役栅栏）、跨关闭恢复授权（`#18833` `RuntimeLifecycleAuthority`）、幂等键重放防卫（`#17727` `ManagedAgentService.submitTurn`）以及基于真实执行证据的终态结算（`#17542` `TurnExecutionStore.markTurnRecoveryBlocked`）。消息队列仅负责传递有序事件副本与指令，数据库持久化检查点（Checkpoint）才是唯一事实源。
2. **强实时交互流严禁绕行 MQ**：伪终端按键流（WebSocket Terminal）、实时全双工语音（`Qwen Live`）及同步语言服务器（LSP）调用对延迟极度敏感，LiteTopic 数十毫秒的持久化转发会劣化手感，必须维持直连流式通道。

### 3.2 严控单队列 200 TPS 硬上限与单客户端 2,000 订阅配额陷阱

以下汇总阿里云 RocketMQ-A2A（FSE 2026）千万级会话实测延迟基准与商业版实例配额约束，作为容量规划依据：

#### 表 4：RocketMQ 5.5 LiteTopic 百万至千万级存量会话实测延迟基准（RocketMQ-A2A / FSE 2026）

| 集群规模与存量会话数 | 总吞吐负载 | 平均端到端延迟 (Avg) | P95 端到端延迟 | 集群资源表现与扩展规律 |
| --- | --- | --- | --- | --- |
| 5 Brokers / 250 万存量会话 | `12.5k TPS` | `~21 ms` | `~47 ms` | 常规负载基线 |
| 5 Brokers / 250 万存量会话 | `25k TPS` | `~29 ms` | `~61 ms` | 吞吐翻倍（同吞吐下若增至 600 万会话，CPU 达 `~84%` 接近饱和） |
| 10 Brokers / 600 万存量会话 | `50k TPS` | `~26 ms` | `~81 ms` | CPU 利用率约 `47%` |
| 10 Brokers / 1,500 万存量会话 | `50k TPS` | `~26 ms` | `~71 ms` | **存量会话扩容 2.5 倍，平均延迟持平**（调度开销仅取决于活跃会话数，活跃并发稳定在 20 万量级） |

#### 表 5：阿里云 RocketMQ 5.x 代表性规格最大活跃/可订阅 LiteTopic 配额上限

| 实例系列与代表规格 | 实例基础收发 TPS 上限 (ops/sec) | 最大创建或订阅 LiteTopic 总数 | 跑满配额所需最小消费者客户端数 (@2,000/客户端) |
| --- | --- | --- | --- |
| 标准版 `rmq.s2.2xlarge` | `2,000` | `150,000` | `75` |
| 标准版 `rmq.s2.6xlarge` | `6,000` | `300,000` | `150` |
| 专业版 `rmq.p2.30xlarge` | `30,000` | `1,000,000` | `500` |
| 专业版 `rmq.p2.200xlarge` | `200,000` | `4,500,000` | `2,250` |
| 铂金版 `rmq.u2.500xlarge` | `500,000` | `11,600,000` | `5,800` |
| 铂金版 `rmq.u2.1000xlarge` | `1,000,000` | `23,200,000` | `11,600` |

落地时必须防范三项工程陷阱：
1. **单队列 `200 TPS` 吞吐限制**：每个 LiteTopic 固定仅 1 个队列、单线程顺序消费，流式预览旁路必须强制绑定 `#19314` 的 `200 ms` / `3 KiB` 合并窗口。
2. **单客户端 `2,000` 订阅配额与“幽灵订阅配额泄漏”**：服务端默认下发 `lite_subscription_quota = 2000`，第 `2,001` 次 `subscribeLite()` 会在客户端直接抛出 `LiteSubscriptionQuotaExceededException`（错误码 `42902`）。**特殊规则在于：即使某个 LiteTopic 已因空闲 TTL 到期被服务端物理删除，只要仍有在线消费者保持对其的订阅关系，该订阅依然持续计入实例级有效订阅总配额，直至客户端显式调用 `unsubscribeLite()`**。因此必须在控制面与 Harness（需同步在 Helm Chart 中补齐 `#19188` 指出的 `QWEN_HOSTED_HARNESS_MAX_SESSIONS` 上限）实现按会话哈希分片的 `LitePushConsumer` 连接池，并在 SSE 断连、会话释放及 `OwnerSubscriptions.reconcile()` 对账时确定性执行退订。
3. **可观测性差异**：LiteTopic 支持消息堆积条数监控，但**不提供消息处理延迟时间（Lag Time）指标**，需由应用层在消息属性中注入生产时间戳自行采集端到端滞后。

### 3.3 SDK 选型防坑、ArchUnit 模块隔离与单机零依赖底线

- **Java SDK 版本防坑**：`rocketmq-v5-client-spring-boot-starter`（`2.3.6`）内置的客户端仍为 `rocketmq-client-java` `5.0.7`，**缺失全部 LiteTopic API**；必须在 `adapters` 模块直接依赖官方原生 gRPC SDK **`org.apache.rocketmq:rocketmq-client-java` `5.2.2+`**。
- **Node.js SDK 版本防坑**：NPM 上旧版 `apache-rocketmq`（`1.0.0-rc1`）是 2019 年基于 C++ 动态库封装的废弃包（仅支持 macOS 与 Ubuntu 14.04）；Hosted Harness 必须选用纯 gRPC 实现的 **`rocketmq-client-nodejs` `1.1.0+`**。
- **ArchUnit 模块隔离**：严守 `ModuleArchitectureTest` 约束——`contracts` 与 `runtime-broker` 保持零 Spring 依赖，`contracts`、`control-plane` 与 `runtime-broker` 保持零 SQL 依赖；所有 RocketMQ 客户端代码严格封装在 `adapters` 模块内，通过 `contracts` 暴露纯接口，由 `server` 模块统一装配。
- **本地单机零依赖底线**：支持 LiteTopic 的开源 RocketMQ 5.5+ 需要部署 NameServer、开启 `enableLmq=true` 与 `storeType=defaultRocksDB` 的 Broker 以及 gRPC Proxy。所有新增通道必须保持 `event-transport.enabled=false` 默认关闭且零 MQ Bean 初始化，同时修复 `#14249` 启动硬阻断问题，支持 Broker 不可达时平滑降级回 SQL 模式，确保 `qwen serve --managed --open` 单机体验不受影响。

### 3.4 横向中间件选型对比

| 评估维度 | 纯 MySQL 表轮询（当前默认基线） | RocketMQ 5.5.0+ LiteTopic | Redis Streams | NATS JetStream |
| --- | --- | --- | --- | --- |
| **端到端传输延迟** | `50-1,000 ms`（受轮询周期与锁竞争制约） | 基准实测均值 `21-29 ms`，P95 `47-81 ms` | 社区基准 P99 `0.8-2.1 ms` | 生产博客披露确认投递均值 `~0.8 ms` |
| **百万级会话通道开销** | 共享表索引与行锁争用随副本及并发增长恶化 | **原生强项**：RocksDB 索引 + TTL 自动回收 + `Ready Set` 按需唤醒 | 消息积压直接推高内存占用，需业务侧自管海量 Key 过期 | 分层 Subject 轻量，但长耗时 Agent 需专门调优 `ack-wait`（如 30 分钟）防重投 |
| **单会话细粒度非阻塞流控** | 无原生支持，需手写 SQL 配额与退避逻辑 | **原生 `ConsumeResultSuspend`**：毫秒级单通道暂停，零线程阻塞 | 无原生通道级挂起原语，限流需业务层丢弃或阻塞线程 | 无内置单 Subject 挂起原语，需在发布端自建队列深度准入控制 |
| **持久化与断线续传** | 事务级强一致落盘 | CommitLog 顺序写盘 + Broker 侧 RocksDB 位点持久化续传 | 偏重内存缓存，不适合长周期海量会话历史留存 | 支持嵌入式 Raft 流复制与按消费者位点重放 |
| **运维体积与生态契合度** | **零额外组件**（复用现有 MySQL 8） | 组件较重（NameServer + Broker + Proxy），但已接入仓库 CI 且与阿里云/Qoder 同源 | 部署简单，适合已有 Redis 且总吞吐 `< 10k-100k msg/s` 的过渡环境 | **运维极简**（`< 20 MB` 单二进制，单 Pod `256 MB` 内存可运行），K8s 亲和度高 |
| **最佳适用定位** | 本地开发（`qwen serve --managed`）及低并发单实例部署 | **企业级多副本托管集群（万级至百万级会话）、长程多智能体协同及阿里云生产底座** | 追求亚毫秒级转发、会话生命周期极短的中小规模环境 | 无现成 RocketMQ 运维团队、追求极简资源占用的私有化 K8s 集群 |

---

## 4. 分阶段演进路线图与验收要求

遵循仓库 `AGENTS.md`“简洁优先（Simplicity First）”、核心基础设施双层门禁以及“非琐碎改动先行提交中英双语同步设计文档（`docs/design/*.md` 与 `*.zh-CN.md`）”的工程规范，建议依托已合并的 `MQ2b` 基线分三期推进：

1. **第一阶段（控制面内部低侵入提效）**：保持 Node.js `Hosted Harness` 零改动，直接扩展 Java 侧 `EventTransport`。将 `ManagedSideQueryService.cancel` 跨副本中断、`ChildResultRelay`（`H4b`/`H4c`）及 `SessionMessageRelay`（`H4d-b`/`H4e-b2`）接入 `afterCommit` 后的目标会话 LiteTopic 排他唤醒，将多副本高频 SQL 扫描降为 `30-60 s` 兜底对账（化解 `#18945`）；同步在 `OwnerSubscriptions` 中落地分片式 `LitePushConsumer` 连接池（规避 `42902` 配额上限）与确定性 `unsubscribeLite()` 清理，并修复 `#14249` 启动硬阻断以支持自动降级（同时清理 `#14753` 指出的 `EventTransportBrokerGate` 共享 Mock 定时对账并发竞态）。
2. **第二阶段（流式预览旁路与控制快车道）**：提交中英双语设计切片并引入 Harness 能力协商令牌（Capability Token，确保旧版 Harness 安全兼容）。在 Harness 侧引入 `rocketmq-client-nodejs@1.1.0+`，将 `#19314` 合并后的 `200 ms / 3 KiB` 流式预览帧直推 `preview/{sessionId}` LiteTopic，由无状态控制面基于 `OffsetOption` 续推前端 SSE，卸载约 95% 以上的流式 MySQL 写事务；建立 `ctrl/{harnessInstanceId}` 快车道推送取消与审批并补齐 Helm `QWEN_HOSTED_HARNESS_MAX_SESSIONS` 上限，使交互延迟稳定达标 `250 ms` P3 预算；在模型请求与 `/recap` 入口落地按 `{tenantId}` 隔离的 `ConsumeResultSuspend` 非阻塞流控，并将 `#19166` 扩展包准备改造为异步结算释放会话锁。
3. **第三阶段（云原生 Serverless Harness 终态）**：面向十万至百万级并发长程会话，对标 Qoder Cloud Agents 将会话状态生命周期与 Harness 进程生命周期彻底解耦，演进为按步拉取 LiteTopic 指令的无状态 Worker 池，在等待人工审批、子智能体汇聚或外部沙箱执行期间实现计算容器零占用。

**强制验证门禁**：每一阶段切片均须在 `verification` 模块的 `EventTransportBrokerGate` 与 `EventTransportMultiNodeGate`（基于真实 **RocketMQ 5.5.1+ 与 MySQL 8.4** 集群，严禁仅依赖 H2 或内存替身）中覆盖消息重复、乱序、丢失 ACK、Broker 断网降级及订阅配额满载（`42902`）故障注入测试，确保在提效与简化编排流程的同时完整保留事务级状态确定性。
