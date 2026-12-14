# Managed Agent Server 对接 RocketMQ LiteTopic 分阶段落地方案

## Boot租约落地、MQ重试与ACP客户端，2026-12-15

北京时间12-14创建的23个本人PR：19 merged / 4 open / 0 closed，归属W51；对照main `c7a599c700de`。本节替代旧日期中重叠的现状，保留原PR范围与历史设计；open仅为当前diff。

[#20387](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20387.md)、[#20388](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20388.md)、[#20490](../../weekly-report/2026-12-14_2026-12-20/implementations/pr-20490.md)。

本节仅把原阶段计划中已落实的wake-bootstrap分片与producer retry标为代码已合，并校准64字符派生名及双线程scheduler。重试probe先行、最大32 retry in-flight、1至15秒退避，健康面报buffered/dropped；不把测试定义视为本轮MQ故障实测，也不整篇改写原计划。

本次只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 停靠观测、MQ降级与独立指标导出，2026-12-13

北京时间12-12新增13个本人PR，均merged；W50累计84个，83 merged / 0 open / 1 closed；main `90b3d5dbd67f`。本节替代旧日期中重叠的现状；历史正文/创建周保留，open不作为main承诺。

[#20052](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20052.md)、[#20067](../../weekly-report/2026-12-07_2026-12-13/implementations/pr-20067.md)。

原阶段计划保留；当前已完成的只是启动不可达降级、重探测与客户端/Helm配置。协议/ACL/TLS拒绝仍失败关闭，MQ不可用时没有durable outbox，不自动交付分片订阅、Runtime控制快车道或多租户限流。

本次核对完整PR diff/changed files、固定head与最新main，执行文档/作者/引用/统计及源码静态审计；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、Helm/Kubernetes、provider、浏览器或性能验收。以下仅是复核入口。 复核命令见对应实现页。


> - **制定日期**：2026-12-10
> - **qwen-code 主干基线**：校准至 `2026-12-07` 至 `2026-12-10` 主干演进（[`e4c0f9105856`](https://github.com/QwenLM/qwen-code/commit/e4c0f9105856) / [`53d54b743f2`](https://github.com/QwenLM/qwen-code/commit/53d54b743f2)）
> - **前置姊妹篇**：`managed-agent-rocketmq-litetopic-feasibility.md`（可行性与架构增效分析）
> - **涉及模块范围**：`packages/managed-agent-server/{contracts,adapters,control-plane,persistence,server,verification}`、`packages/cli/src/serve/**`、`deploy/kubernetes/chart/**`、`docs/design/`
> - **核心攻坚的未决 Issue**：[#14249](https://github.com/QwenLM/qwen-code/issues/14249)、[#18888](https://github.com/QwenLM/qwen-code/issues/18888)、[#18945](https://github.com/QwenLM/qwen-code/issues/18945)（剩余跨副本扫描与取消延迟）、[#19188](https://github.com/QwenLM/qwen-code/issues/19188)（Item 1 认领加载 1s 空窗与驻留容量边界）、[#19732](https://github.com/QwenLM/qwen-code/issues/19732)、[#19733](https://github.com/QwenLM/qwen-code/issues/19733)、[#19734](https://github.com/QwenLM/qwen-code/issues/19734)

---

## 0. 方案目标与最新主干基线校准

本方案旨在不推翻 MySQL 单事务状态权威、不破坏本地单机零依赖模式（`qwen serve --managed --open`）的前提下，基于主干已合入的 `EventTransport` 接缝与 `MQ2b`能力，分三期将 Apache RocketMQ `5.5.0+` LiteTopic 纵深推进至**跨副本中继唤醒、流式输出预览旁路、Harness 控制快车道与多租户非阻塞流控**。

由于 `qwen-code` 主干近期密集落地了大批调度、合并提交与多副本改造，开工前需严格区分**主干已解决基线**与**剩余真实瓶颈**，避免重复建设：

| 演进领域 | 主干已合入基线（无需重复开发） | 主干现存未决瓶颈（本方案直接攻坚目标） |
| --- | --- | --- |
| **事件传输与多副本控制面** | `publishAfterCommit` 接缝、`MQ2b` 跨节点唤醒、`#18594` 延迟主题会话资源 GC 测试、`#18948` 纯拉取调度、`#18955` 无状态多副本 ACP v1、`#19031` Helm 控制面与 Harness 拆分 | 1. `#14249`：`event-transport.enabled=true` 时 Broker 不可达仍会硬阻断控制面启动；<br>2. 单客户端 `2,000` 订阅硬上限（`42902`）在 `#17527` 空闲会话高频挂起/恢复下缺乏分片池保护；<br>3. `#18945` 剩余项：跨副本 `ManagedSideQueryService.cancel` 仍有 `1 s` SQL 对账延迟，`HostedCleanupRetryCoordinator`、`JdbcWakeRecoveryStore`、`ChildResultRelay`、`SessionMessageRelay` 仍按副本重复轮询数据库 |
| **流式摄取与数据库 CPU 瓶颈** | `#19314` 流式文本 `200 ms / 3 KiB` 合并（高密流式单 Turn 日志增量提交从 `1,500` 次降至 `~151` 次）、`#19324` 减少日志事务语句、`#19478` 单事务写文本并续期租约、`#19497` / `#19502` 单查询校验租约与写者 | 1. `#19733`（`main@53d54b743f2` 实测）：同机部署下单个驻留 Turn 消耗 `351 ms` CPU，其中 **MySQL 与 Java 占 `82%`**（仅会话所有权与锁即占 `33.4 ms`），Harness 仅占 `18%`，同机稳态上限卡在 `7 Turns/s`；<br>2. `#19734`：高密流式输出下 Harness Node.js 主线程在 `4 offered Turns/s` 即饱和，新增 MQ 客户端严禁抢占主线程 CPU |
| **Work-Poll 调度延迟与冷启动容量** | `#19289` 空闲槽位投递、`#19302` 死持有者立即关闭排队请求、`#19355` 截止时间等待修正、`#19367` 纯放置认领立即重轮询、`#19385` `0.5 s` 关闭失主请求、`#19405` 批量加载负载；`#19232` 稀疏流回放 `7,526/7,526` 零探测风暴；`#19188` 单副本单轮询认领准入已合入 | 1. `#19188` Item 1：认领加载期未获写者锁前仍触发 `1,003 ms` 轮询暂停，阻塞同实例其他驻留会话的 Cancel / Approval（超出 `250 ms` P3 预算 `4` 倍）；<br>2. `#19188` Item 5：`QWEN_HOSTED_HARNESS_MAX_SESSIONS` 容量定标待收口；<br>3. `#19732`（延续 `#19580`）：空闲挂起会话批量重开时，单 Harness 冷启动吞吐卡在 `3 cold Turns/s`（`4/s` 时主线程事件循环达 `96%`） |
| **外部操作与多租户流量治理** | `#19168` 已修复 `#19166` 扩展源码包同步导入忽略调用方截止时间的问题 | 1. `POST /session/:id/recap` 等纯算力消耗端点及多租户并发 Turn 缺乏非阻塞细粒度流控；<br>2. `#18888` 外部工作区执行与长耗时 MCP 工具缺少统一的异步进度与结算通知管道 |

---

## 1. 架构红线与仓库门禁约束

所有代码切片在提交 PR 前必须满足根目录 `AGENTS.md` 与 `packages/managed-agent-server/AGENTS.md` 的硬性门禁：

1. **双语设计文档与 E2E 测试计划同步交付**：凡跨越多个文件或涉及控制面与 Harness 协议交互的切片（P2、P3 及 P1 配置扩展），必须先在 `docs/design/` 下成对提交英文 `.md` 与中文 `.zh-CN.md` 设计文档（包含双向语言链接，结构、决策、约束与验收标准严格一致）；影响用户可观测行为时须在 `.qwen/e2e-tests/` 补充端到端验证计划。
2. **ArchUnit 六模块依赖隔离（`ModuleArchitectureTest`）**：
   - `contracts`：仅放置跨模块纯接口与值对象 `record`（如 `EventTransport` 扩展契约），**零 Spring、零 SQL、零网络/进程 I/O、零 RocketMQ SDK 依赖**。
   - `adapters`：唯一允许引入 `org.apache.rocketmq:rocketmq-client-java` 依赖的模块，封装分片消费池、生产者及断路器。
   - `control-plane`：编排 `OwnerSubscriptions`、`ChildResultRelay`、`SessionMessageRelay`、`ManagedSideQueryService` 的唤醒与退订逻辑，**保持零 SQL 依赖**。
   - `persistence`：继续通过单个本地 MySQL 事务原子维护事件序号、Turn 状态、写者代际栅栏（Generation Fencing）与幂等收据；MQ 发送严格置于 `ManagedAgentStore.publishAfterCommit` 的 `afterCommit()` 之后。
   - `server`：在 `ManagedAgentProperties` 与 `EventTransportConfiguration` 中维护配置属性（显式标注 `@DurationUnit` 避免时间单位陷阱）与条件化 Spring Bean 装配。
   - `runtime-broker`：保持零 Spring、零 SQL 依赖。
3. **默认关闭与零外部中间件底线**：所有新增开关默认 `false`；当 `qwen.managed-agent.event-transport.enabled=false` 时不创建任何 RocketMQ 客户端连接或后台对账线程，保障 `qwen serve --managed --open` 与 Tier 1 单机参考部署开箱即用。
4. **明确量化验收水位（"Done when" Gate）**：参照 `#19734` 评审要求，每个性能类 PR 必须在设计文档与 Issue 中声明固定硬件规格下的绝对吞吐（`completions/s`）、P95 延迟（`ms`）或单 Turn CPU 耗时目标值，禁止使用无基线的相对描述。

---

## 2. RocketMQ 5.5+ 主题拓扑规划与双端 SDK 选型

### 2.1 三父主题物理隔离拓扑

为防止高频打字机预览帧阻塞取消/审批控制信令或跨会话状态中继，生产集群按流量特征预置 **3 个独立的 `LITE` 父主题**：

| 父主题名称 | 适用阶段 | LiteTopic 路由键格式 | 消费组名称与订阅模式 | 建议空闲 TTL | 核心职责与流量特征 |
| --- | --- | --- | --- | --- | --- |
| `qwen-managed-events` | P1（复用扩展） | `evt/{sessionId}`<br>`relay/{sessionId}` | `GID_qwen_events`<br>`Exclusive`（排他顺序） | `1440` 分钟（24h） | 跨控制面唤醒物化、`ChildResultRelay` / `SessionMessageRelay` 保序唤醒、跨副本侧边查询取消 |
| `qwen-managed-preview` | P2（新增） | `preview/{sessionId}` | `GID_qwen_preview`<br>`Shared`（按连接动态订阅） | `60` 分钟（1h） | 承接 `#19314` `200 ms / 3 KiB` 合并后的未闭合流式预览帧（约 `5-10 TPS/会话`），支撑无状态 SSE 网关按 Offset 断点续推 |
| `qwen-managed-control` | P2（新增） | `ctrl/{harnessId}`<br>`quota/{tenantId}` | `GID_qwen_control`（`Exclusive`）<br>`GID_qwen_quota`（`Shared`） | `1440` 分钟（24h） | Harness 取消/审批/新指令快车道唤醒（绕过 `1,003 ms` 认领空窗），以及按租户维度的 `ConsumeResultSuspend` 非阻塞限流 |

集群初始化参考命令（要求 RocketMQ Server `5.5.0+`，开启 LMQ 与 RocksDB 索引引擎并部署 gRPC Proxy）：

```bash
# 1. Broker 核心配置 (conf/broker.conf)
cat >> conf/broker.conf << 'EOF'
enableLmq=true
enableMultiDispatch=true
storeType=defaultRocksDB
EOF

# 2. 创建三个 LITE 类型父主题并配置空闲自动回收 TTL（分钟）
sh bin/mqadmin updateTopic -b localhost:10911 -t qwen-managed-events \
  -a +message.type=LITE,+lite.topic.expiration=1440
sh bin/mqadmin updateTopic -b localhost:10911 -t qwen-managed-preview \
  -a +message.type=LITE,+lite.topic.expiration=60
sh bin/mqadmin updateTopic -b localhost:10911 -t qwen-managed-control \
  -a +message.type=LITE,+lite.topic.expiration=1440

# 3. 创建绑定对应父主题的 Lite 消费组
sh bin/mqadmin updateSubGroup -b localhost:10911 -g GID_qwen_events \
  -o true --attributes +lite.bind.topic=qwen-managed-events,+lite.sub.model=Exclusive
sh bin/mqadmin updateSubGroup -b localhost:10911 -g GID_qwen_preview \
  -o true --attributes +lite.bind.topic=qwen-managed-preview,+lite.sub.model=Shared
sh bin/mqadmin updateSubGroup -b localhost:10911 -g GID_qwen_control \
  -o true --attributes +lite.bind.topic=qwen-managed-control,+lite.sub.model=Exclusive
sh bin/mqadmin updateSubGroup -b localhost:10911 -g GID_qwen_quota \
  -o true --attributes +lite.bind.topic=qwen-managed-control,+lite.sub.model=Shared
```

### 2.2 双端 SDK 精确选型（防坑红线）

| 运行端 | 植入位置 | 必须使用的官方包与最低版本 | 严禁误用的包及原因 |
| --- | --- | --- | --- |
| **Java 控制面** | `packages/managed-agent-server/adapters/pom.xml` | `org.apache.rocketmq:rocketmq-client-java` >= `5.2.2` | **严禁使用** `rocketmq-v5-client-spring-boot-starter`（如 `2.3.6`）：其传递依赖锁定在 `5.0.7`，完全缺失 `LitePushConsumer`、`OffsetOption` 与 `ConsumeResultSuspend` 接口 |
| **Node.js Harness** | `packages/cli/package.json`（仅 P2 引入） | `rocketmq-client-nodejs` >= `1.1.0`（纯 `@grpc/grpc-js` 实现） | **严禁使用** `apache-rocketmq`（`1.0.0-rc1`）：系 2019 年基于 C++ 动态库封装的旧版客户端，不支持 gRPC v5 协议与 LiteTopic，且不兼容现代 Linux 容器环境 |

---

## 3. 分阶段工程改造蓝图（P1 -> P2 -> P3）

```mermaid
flowchart LR
  P1["P1：纯 Java 控制面收割\n- ShardedLiteConsumerPool 防 42902\n- #14249 启动降级断路器\n- Relay 与跨副本取消事件化 (#18945)"] --> P2["P2：双端核心吞吐与延迟突破\n- preview/{sessionId} 削减 #19733 82% DB/Java CPU\n- worker_threads 隔离保护 #19734 主线程\n- ctrl/{harnessId} 消除 #19188 1s 认领空窗\n- quota/{tenantId} Suspend 非阻塞流控"] --> P3["P3：Serverless Harness 终态\n- 衔接 #17527 空闲会话挂起\n- 突破 #19732 3 cold Turns/s 上限\n- 手脑分离无状态单步 Worker 池"]
```

### 3.1 第一阶段（P1）：控制面弹性加固与跨副本中继事件化（零 Harness 改动）

本阶段所有变更严格收敛在 `packages/managed-agent-server` 内部，无需改动 TypeScript CLI 或跨语言协议，可独立快速合入。

#### LT-P1-001：分片式 `LitePushConsumer` 连接池与会话挂起确定性退订

| 字段 | 内容 |
| --- | --- |
| 阶段优先级 | P1（控制面基础底座，最高优先） |
| 关联主干问题 | 单客户端默认 `lite_subscription_quota = 2000`（超限抛 `42902`）；主干落地 `#17527` 空闲会话挂起后会话生命周期高频轮转，若仅靠服务端 TTL 删除 LiteTopic 而不显式调用 `unsubscribeLite()`，幽灵订阅将持续占用实例总配额直至耗尽 |
| 涉及模块与路径 | `adapters`（新增 `ShardedLiteConsumerPool`）、`control-plane`（`OwnerSubscriptions.java`）、`server`（`ManagedAgentProperties.java`） |
| 核心改造方案 | 1. 按单客户端安全水位 `maxSubscriptionsPerClient = 1500` 构建 `N` 分片 `LitePushConsumer` 池，通过 `Math.floorMod(liteTopic.hashCode(), shardCount)` 确定性路由订阅与退订；<br>2. 正确处理服务端下发的遥测配额与 `NotifyUnsubscribeLiteCommand` 退订通知；<br>3. 在会话进入空闲挂起（Idle Suspension）、关闭或客户端断连时立即触发 `unsubscribeLite()`，并由 `OwnerSubscriptions.reconcile()` 每秒按本地活跃持有的 `attachedSessions` 差集做兜底清理 |
| 降级与兼容边界 | 仅替换底层消费者容器包装，对外 `EventTransport` 语义零变化 |

#### LT-P1-002：启动探针软降级断路器（修复 `#14249`）

| 字段 | 内容 |
| --- | --- |
| 阶段优先级 | P1（高可用加固） |
| 关联主干问题 | `#14249`：开启 `qwen.managed-agent.event-transport.enabled=true` 后，若启动时刻 RocketMQ Broker 暂不可达或磁盘满载（`#15892`），`EventTransportConfiguration` 双探针失败会导致整个控制面进程无法启动 |
| 涉及模块与路径 | `server`（`EventTransportConfiguration.java`）、`adapters`（传输断路器状态机） |
| 核心改造方案 | 新增 `startup-fail-fast` 配置（默认 `false`）。当启动或运行期捕获 Broker 网络不可达异常时，将传输层切换至 `DEGRADED_SQL_FALLBACK` 模式：放行 Spring 容器启动，临时恢复原有的 SQL 定时对账频率，并由后台单线程每 `10 s` 探测 Broker 健康度，恢复连通并完成 `OwnerSubscriptions` 全量重对齐后自动切回事件驱动模式（注：主题未开启 `+message.type=LITE` 等静态配置错误仍保持快速失败） |
| 降级与兼容边界 | CI 门禁测试可显式设置 `startup-fail-fast=true` 保持严格断言；生产环境默认软降级保活 |

#### LT-P1-003：跨会话中继与跨副本侧边查询取消事件化（收口 `#18945` 扫描与延迟缺口）

| 字段 | 内容 |
| --- | --- |
| 阶段优先级 | P1（低侵入提效） |
| 关联主干问题 | `#18945`：多副本下 `HostedCleanupRetryCoordinator`、`JdbcWakeRecoveryStore.pendingProofs`、`ChildResultRelay`（V54 `qwen_managed_child_relay`）与 `SessionMessageRelay`（V64 `qwen_managed_session_message_relay`）在每个副本重复轮询数据库；跨副本 `ManagedSideQueryService.cancel` 需等待归属副本 `1 s` 一次的 SQL 对账 |
| 涉及模块与路径 | `control-plane`（`ChildResultRelay`、`SessionMessageRelay`、`ManagedSideQueryService`、`OwnerSubscriptions`）、`persistence`（`publishAfterCommit` 事件源扩展） |
| 核心改造方案 | 1. 在 `qwen_managed_child_relay` 状态写入、`qwen_managed_session_message_relay` 提交 `planned` 消息及侧边查询标记取消的同一个 SQL 事务 `afterCommit` 钩子中，向 `qwen-managed-events` 的 `relay/{targetSessionId}` 发送 `< 256 B` 的轻量唤醒帧 `{ sessionId, kind, revision }`；<br>2. 依托 `GID_qwen_events` 的 `Exclusive` 单队列单线程排他投递，目标会话持有副本按严格提交序单点触发中继推进或立即中止本进程侧边查询（无需多副本并发争抢数据库行租约）；<br>3. 当断路器处于健康状态时，将各副本的全表/全日志后台扫描周期从秒级拉长至 `30-60 s` 仅作崩溃漏发兜底 |
| 降级与兼容边界 | 数据库表结构与 V54/V64 状态机完全不变；一旦 MQ 消息丢失或断路器降级，兜底 SQL 扫描确保最终一致性 |

---

### 3.2 第二阶段（P2）：流式预览旁路、Worker 线程隔离与控制快车道

本阶段涉及 Java 控制面与 Node.js `Hosted Harness` 双端协同，须通过 **Harness 能力令牌（Capability Token）** 灰度协商：Harness 在工作拉取握手中声明 `litetopic-preview/1` 与 `litetopic-control/1`（存储在 `#18945` 已落地的共享 SQL 能力契约表中），未声明该令牌的旧版 Harness Pod 自动沿用现有 HTTP 路径，确保滚动升级平滑兼容。

#### LT-P2-001：流式预览旁路与无状态 SSE 续推（攻坚 `#19733` 82% 数据库/Java CPU 墙）

| 字段 | 内容 |
| --- | --- |
| 阶段优先级 | P2（核心吞吐突破） |
| 关联主干问题 | `#19733`（`main@53d54b743f2`）：即使合入了 `#19314`（`200 ms / 3 KiB` 合并）与 `#19478` 单事务优化，高密流式单 Turn 仍产生约 `145-151` 次日志增量提交事务，导致单驻留 Turn `351 ms` CPU 中 **MySQL + Java 占 `82%`**，限制稳态 Turn 速率 |
| 涉及模块与路径 | `packages/cli/src/serve/`（`event-ingest.ts`、新增 `litetopic-worker-bridge.ts`）、`control-plane`（`SessionEventHub`）、`server`（SSE 流控制器） |
| 核心改造方案 | 1. **预览与持久化分离**：Hosted Harness 保留 `#19314` 的首帧即发 + `200 ms / 3 KiB` 聚合窗口（单会话速率稳定在 `5-10 TPS`，仅占单 LiteTopic `200 TPS` 硬上限的 `< 5%`），但未闭合的中间流式文本/思考增量帧不再调用 HTTP `HarnessEventIngest` 落库，而是直接发往 `qwen-managed-preview` 的 `preview/{sessionId}`（携带 `{ turnId, blockIndex, previewSeq, delta }`）；<br>2. **块级权威落盘**：仅当完整文本块、推理思考块、工具调用请求闭合或 Turn 进入终态时，才通过 HTTP `HarnessEventIngest` 写入 MySQL 权威事件日志，将单 Turn 数据库写入从百余次压缩至个位数块提交；<br>3. **无状态 SSE 断点续推**：任意控制面副本接收前端 SSE 连接时，解析 `Last-Event-ID`（`sse-last-event-id.ts`）：已闭合历史块从 MySQL 读取，当前活跃块通过 `subscribeLite("preview/" + sessionId, OffsetOption)` 从 Broker RocksDB 持久化位点无缝续推；Socket 关闭或触发 `60 s` `Writer-Stall Reaper` 时立即执行 `unsubscribeLite()` |
| 降级与兼容边界 | **主线程保护硬约束（针对 `#19734`）**：Harness 侧严禁在主事件循环中运行 `@grpc/grpc-js` 与 Protobuf 编码，必须通过 `node:worker_threads` 独立工作线程持有 `rocketmq-client-nodejs` `Producer`，主线程仅通过 `MessagePort` 投递合并后的字符串切片，降低而非增加主线程 CPU 占用 |

#### LT-P2-002：Harness 控制信令快车道与容量门限（解决 `#19188` Item 1 与 Item 5）

| 字段 | 内容 |
| --- | --- |
| 阶段优先级 | P2（交互延迟达标） |
| 关联主干问题 | `#19188`（`main@e4c0f9105856` 审查仍未决）：Item 1 认领加载未获写者锁期间触发 `1,003 ms` 轮询暂停，导致该 Harness 持有的所有其他会话在取消（Cancel）、权限审批（Approval）与新 Turn 提交时被迫等待，超出 `250 ms` P3 预算 `4` 倍；Item 5 参考 Helm Chart 缺乏默认驻留会话上限 |
| 涉及模块与路径 | `deploy/kubernetes/chart/templates/deployment-harness.yaml`、`packages/cli/src/serve/hosted-harness-work-poll.ts`、`control-plane`（`HarnessCoordinator` / `HarnessWorkPoll`） |
| 核心改造方案 | 1. **Helm 驻留容量收敛**：在 `deployment-harness.yaml` 与 `values.yaml` 中按 Pod CPU/内存规格设置 `QWEN_HOSTED_HARNESS_MAX_SESSIONS` 默认值（结合 `#19734` 主线程水位建议单 4 vCPU Pod 设为 `64-128` 驻留上限，同时限制并发活跃 Turn 槽位）；<br>2. **控制快车道唤醒**：每个 Harness Pod 在上述 `worker_threads` 桥接器中用 `LitePushConsumer` 排他订阅 `qwen-managed-control` 下的 `ctrl/{harnessInstanceId}`；<br>3. 当控制面受理已驻留会话的 **Cancel**、**Approval** 或高优中断指令时，完成 SQL 状态落盘后立即向 `ctrl/{harnessInstanceId}` 发送唤醒帧：若此时主线程正处于 `1,003 ms` 轮询暂停窗口，快车道信令直接唤醒本地 `AbortController` 或立即提前触发一次定向拉取，将 P95 控制到达延迟压降至 `61-122 ms`（满足 `< 250 ms` P3 预算） |
| 降级与兼容边界 | Work-Poll 仍是任务认领与所有权转移的权威通道；快车道仅充当低延迟加速与中断信号，即使快车道丢包也会由下一次 Work-Poll 兜底送达 |

#### LT-P2-003：租户级 `ConsumeResultSuspend` 非阻塞流控与外部工具异步通知

| 字段 | 内容 |
| --- | --- |
| 阶段优先级 | P2（多租户稳定性与流程简化） |
| 关联主干问题 | `POST /session/:id/recap` 等侧边查询无 v1 限流保护；多租户突发流量缺乏非阻塞隔离原语；`#18888` 外部工作区执行与长耗时 MCP 工具需简化轮询等待 |
| 涉及模块与路径 | `adapters`（限流策略钩子）、`control-plane`（侧边查询与异步任务协调器）、`runtime-broker`（外部执行完成通知接缝） |
| 核心改造方案 | 1. 将 `/recap` 侧边查询、后台自动化调度请求按 `quota/{tenantId}` 投递至 `qwen-managed-control`；消费监听器检查该租户实时令牌桶/并发配额，超限时返回 `ConsumeResultSuspend.of(Duration.ofMillis(200~2000))`，由 Broker 仅挂起该租户通道，物理消费线程零阻塞立即服务其他租户；<br>2. 对长耗时 MCP 工具调用与外部工作区任务建立 `task/{executionId}` 进度与终态唤醒通道，替代高频状态轮询 |
| 降级与兼容边界 | 被 `Suspend` 挂起的消息不计入失败重试次数、不进入死信队列，配额恢复后按原序自动恢复投递 |

---

### 3.3 第三阶段（P3）：衔接空闲会话挂起（`#17527`）演进至无状态单步 Worker 池

| 字段 | 内容 |
| --- | --- |
| 阶段优先级 | P3（面向十万至百万级长程会话的云原生终态） |
| 关联主干问题 | 主干已合入 `#17527`（空闲会话挂起迈向无状态 Hosted Harness 设计），但 `#19732`（延续 `#19580`）实测表明，当大量空闲挂起会话同时重开时，单个 Harness 主线程因完整的会话冷恢复开销卡在 `3 cold Turns/s`（`4/s` 时事件循环利用率达 `96%`，最老认领等待达 `66.02 s`） |
| 涉及模块与路径 | `docs/design/`（独立架构演进设计）、`control-plane`、`runtime-broker`、`packages/cli/src/serve/` |
| 核心改造方案 | 对标 Qoder Serverless Harness“手脑分离（Brain-Hands Separation）”架构，在 `#17527` 基础上将**会话上下文存储**与**单步计算执行**彻底解耦：<br>1. 拆分**模型推理池（Brain）**与**按需沙箱/工具池（Hands）**，通过会话步级 LiteTopic 异步交接原子指令；<br>2. Worker 从 LiteTopic 拉取单步模型推理命令（仅携带增量上下文快照引用而非全量重放冷加载全部历史事件），完成单轮模型响应或远程 MCP 调用后写回事件流并**立即释放进程槽位归还共享池**；<br>3. 在等待用户人工审批、子 Agent（`H4b`/`H4c`/`H4e`）汇聚或外部沙箱长耗时编译期间，Harness 计算实例实现 **零驻留内存占用、零激活/写者租约续期心跳**，仅在真正执行本地文件与 Shell I/O 时按需挂载沙箱 |
| 降级与兼容边界 | 属于跨代架构演进，须在 P1/P2 稳定运行且单集群并发驻留会话突破万级规模后再立项推进 |

---

## 4. 核心配置与关键代码骨架

### 4.1 `ManagedAgentProperties` 配置扩展参考（`application.yml`）

注意保持与现有 `ManagedAgentProperties`（含 36 处 `@DurationUnit` 显式时间单位约束）一致，所有新增时间字段显式绑定 `Duration` 格式：

```yaml
qwen:
  managed-agent:
    event-transport:
      enabled: false                          # 默认关闭：单机 qwen serve --managed 零外部依赖
      startup-fail-fast: false                # P1 (#14249)：false 时 Broker 不可达自动降级为 SQL 对账，不阻断启动
      degraded-probe-interval: 10s            # P1：降级态下后台重连探测周期
      endpoints: "rmq-proxy.internal:8081"    # RocketMQ 5.5+ gRPC Proxy 接入点
      owner-reconcile-interval: 1s            # 存量配置：写者归属对账与幽灵订阅回收周期
      fallback-relay-scan-interval: 45s       # P1 (#18945)：事件唤醒健康时，Relay 全表兜底巡检降频至 45s
      consumer-pool:
        shards: 4                             # P1：分片消费者实例数（4 * 1500 = 单节点支撑 6000 并发订阅）
        max-subscriptions-per-shard: 1500     # P1：低于服务端 2000 硬上限，为会话挂起/重开瞬态留出 500 缓冲
      topics:
        events: "qwen-managed-events"         # P1 复用：跨节点唤醒 + Child/SessionMessage 中继 + 跨副本取消
        preview: "qwen-managed-preview"       # P2 新增：200ms 合并流式预览旁路（卸载 #19733 MySQL 写负载）
        control: "qwen-managed-control"       # P2 新增：Harness 控制快车道（#19188）与租户 Suspend 流控
      features:
        relay-wakeup-enabled: true            # P1 子开关：接管中继与跨副本侧边查询取消唤醒
        stream-preview-bypass-enabled: false  # P2 子开关：启用流式预览绕过 MySQL（需 Harness 上报能力令牌）
        harness-fast-control-enabled: false   # P2 子开关：启用 ctrl/{harnessId} 取消/审批快车道
        tenant-suspend-throttle-enabled: false # P2 子开关：启用 quota/{tenantId} 非阻塞流控
```

### 4.2 Java `adapters` 模块：支持位点续传与 `Suspend` 流控的分片消费池

以下代码基于原生 `org.apache.rocketmq:rocketmq-client-java`（`5.2.2+`）编写，严格位于 `adapters` 模块内，同时支持 **P1 分片防 `42902` 泄漏**、**P2 SSE 断点位点续传（`OffsetOption`）** 与 **租户级 `ConsumeResultSuspend` 非阻塞挂起**：

```java
package com.alibaba.qwen.code.managedagent.adapters.rocketmq;

import java.time.Duration;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Function;
import org.apache.rocketmq.client.apis.ClientConfiguration;
import org.apache.rocketmq.client.apis.ClientException;
import org.apache.rocketmq.client.apis.ClientServiceProvider;
import org.apache.rocketmq.client.apis.consumer.ConsumeResult;
import org.apache.rocketmq.client.apis.consumer.ConsumeResultSuspend;
import org.apache.rocketmq.client.apis.consumer.LitePushConsumer;
import org.apache.rocketmq.client.apis.consumer.OffsetOption;
import org.apache.rocketmq.client.apis.exception.LiteSubscriptionQuotaExceededException;
import org.apache.rocketmq.client.apis.message.MessageView;

public final class ShardedLiteConsumerPool implements AutoCloseable {

    private final List<LitePushConsumer> shards;
    private final List<Set<String>> activeSubscriptions;
    private final int maxSubscriptionsPerShard;

    public ShardedLiteConsumerPool(
            ClientServiceProvider provider,
            ClientConfiguration clientConfig,
            String consumerGroup,
            String parentTopic,
            int shardCount,
            int maxSubscriptionsPerShard,
            Function<MessageView, Duration> suspendPolicy,
            Function<MessageView, Boolean> messageHandler) throws ClientException {
        this.maxSubscriptionsPerShard = maxSubscriptionsPerShard;
        this.shards = new ArrayList<>(shardCount);
        this.activeSubscriptions = new ArrayList<>(shardCount);

        for (int i = 0; i < shardCount; i++) {
            this.activeSubscriptions.add(ConcurrentHashMap.newKeySet());
            LitePushConsumer consumer = provider.newLitePushConsumerBuilder()
                .setClientConfiguration(clientConfig)
                .setConsumerGroup(consumerGroup)
                .bindTopic(parentTopic)
                .setMessageListener(view -> {
                    boolean handled = messageHandler.apply(view);
                    if (!handled) {
                        return ConsumeResult.FAILURE;
                    }
                    Duration pause = suspendPolicy.apply(view);
                    if (pause != null && !pause.isZero() && !pause.isNegative()) {
                        // 仅暂停当前 LiteTopic 拉取，物理消费线程立即释放服务其他通道
                        return ConsumeResultSuspend.of(pause);
                    }
                    return ConsumeResult.SUCCESS;
                })
                .build();
            this.shards.add(consumer);
        }
    }

    /** 标准订阅（适用于跨节点唤醒、Relay 保序中继与控制快车道） */
    public void subscribe(String liteTopic) throws ClientException {
        subscribe(liteTopic, null);
    }

    /** 带精确位点策略订阅（适用于 P2 无状态 SSE 网关携带 Last-Event-ID 断线重连续推） */
    public void subscribe(String liteTopic, OffsetOption offsetOption) throws ClientException {
        int shardIdx = shardIndex(liteTopic);
        Set<String> shardSet = activeSubscriptions.get(shardIdx);
        if (shardSet.contains(liteTopic) && offsetOption == null) {
            return;
        }
        if (!shardSet.contains(liteTopic) && shardSet.size() >= maxSubscriptionsPerShard) {
            throw new IllegalStateException(
                "LitePushConsumer shard " + shardIdx + " hit watermark: " + maxSubscriptionsPerShard);
        }
        try {
            if (offsetOption != null) {
                shards.get(shardIdx).subscribeLite(liteTopic, offsetOption);
            } else {
                shards.get(shardIdx).subscribeLite(liteTopic);
            }
            shardSet.add(liteTopic);
        } catch (LiteSubscriptionQuotaExceededException ex) {
            // 捕获 42902：上层应立即触发一次差集对账回收幽灵订阅并记录配额告警
            throw ex;
        }
    }

    /** 会话进入 #17527 空闲挂起、关闭或 SSE 客户端断连时必须显式调用，释放服务端实例级配额 */
    public void unsubscribe(String liteTopic) throws ClientException {
        int shardIdx = shardIndex(liteTopic);
        if (activeSubscriptions.get(shardIdx).remove(liteTopic)) {
            shards.get(shardIdx).unsubscribeLite(liteTopic);
        }
    }

    /** 由 OwnerSubscriptions.reconcile() 周期性驱动，确保任何失活或漂移会话的订阅零残留 */
    public void reconcileExpectedSet(Set<String> expectedLiteTopics) throws ClientException {
        for (int i = 0; i < shards.size(); i++) {
            for (String current : Set.copyOf(activeSubscriptions.get(i))) {
                if (!expectedLiteTopics.contains(current)) {
                    unsubscribe(current);
                }
            }
        }
    }

    private int shardIndex(String liteTopic) {
        return Math.floorMod(liteTopic.hashCode(), shards.size());
    }

    @Override
    public void close() throws Exception {
        for (LitePushConsumer consumer : shards) {
            consumer.close();
        }
    }
}
```

### 4.3 Node.js Harness 侧：隔离在 `worker_threads` 的非阻塞传输桥（规避 `#19734` 主线程争用）

针对 `#19734` 揭示的“高密流式输出下 Harness 主线程在 `4 offered Turns/s` 饱和”问题，P2 在 `packages/cli/src/serve/` 中接入 `rocketmq-client-nodejs@1.1.0+` 时，采用 **主线程零 gRPC 开销** 的 Worker 隔离模型：

```typescript
// packages/cli/src/serve/litetopic-worker-entry.ts (运行在独立 node:worker_threads 中)
import { parentPort, workerData } from 'node:worker_threads';
// 需安装官方纯 gRPC 客户端 rocketmq-client-nodejs >= 1.1.0
import { Producer, LitePushConsumer, ConsumeResult } from 'rocketmq-client-nodejs';

interface PreviewFrameMsg {
  kind: 'publish_preview';
  sessionId: string;
  payloadJson: string;
}

async function bootTransportWorker(): Promise<void> {
  const { endpoints, previewTopic, controlTopic, controlGroup, harnessId } = workerData;

  const producer = new Producer({
    endpoints,
    topics: [previewTopic],
  });
  await producer.startup();

  // 1. 接收主线程已按 200ms / 3KiB (#19314) 合并好的流式预览帧，在 Worker 线程完成 Protobuf/gRPC 发送
  parentPort?.on('message', async (msg: PreviewFrameMsg) => {
    if (msg.kind !== 'publish_preview') return;
    try {
      await producer.send({
        topic: previewTopic,
        liteTopic: `preview/${msg.sessionId}`,
        body: Buffer.from(msg.payloadJson, 'utf8'),
      });
    } catch (err) {
      // 预览旁路发送失败不中断主Turn推理，权威块闭合仍走持久化落盘
      parentPort?.postMessage({ kind: 'preview_warn', sessionId: msg.sessionId, error: String(err) });
    }
  });

  // 2. 订阅 ctrl/{harnessId} 控制快车道，绕过 #19188 Item 1 认领加载期的 1,003ms 轮询暂停空窗
  const controlConsumer = new LitePushConsumer({
    endpoints,
    consumerGroup: controlGroup,
    bindTopic: controlTopic,
    messageListener: {
      async consume(view: { body: Buffer }) {
        parentPort?.postMessage({
          kind: 'fast_control_signal',
          rawJson: view.body.toString('utf8'),
        });
        return ConsumeResult.SUCCESS;
      },
    },
  });
  await controlConsumer.startup();
  await controlConsumer.subscribeLite(`ctrl/${harnessId}`);
}

void bootTransportWorker();
```

---

## 5. 验证门禁与性能验收矩阵（Verification Matrix）

按照 `packages/managed-agent-server` 验证规范，H2 或内存假队列不能作为合并依据，所有切片必须通过 `verification` 模块下基于真实 **RocketMQ 5.5.1+ 与 MySQL 8.4（Java 21）** 的完整套件及明确的性能水位门禁：

| 验收维度 | 执行套件 / 基准 Fixture | 明确通过判据（"Done when" Criteria） |
| --- | --- | --- |
| **架构与契约合规** | `ModuleArchitectureTest` + `ManagedAgentApiContractTest` + `SurfaceRegistryGateTest` | 六模块零违规跨层引用；`contracts` / `runtime-broker` 零 Spring 依赖；OpenAPI 表面契约零意外漂移；中英双语设计文档互链完整 |
| **配额分片与挂起防泄漏（P1）** | `EventTransportBrokerGate`（RocketMQ 5.5.1） | 单节点模拟超过 `2,500` 个活跃会话订阅与 `#17527` 空闲挂起/重开循环，零 `LiteSubscriptionQuotaExceededException`（`42902`）；会话挂起或 SSE 断连后 `<= 1.5 s` 内服务端活跃订阅计数精确回落 |
| **故障降级与精确一次推进（P1）** | `EventTransportMultiNodeGate`（双 JVM + RocketMQ 5.5.1 + MySQL 8.4） | 1. Broker 启动期不可达时控制面成功以 `DEGRADED_SQL_FALLBACK` 拉起，Broker 恢复后自动切回事件唤醒（`#14249`）；<br>2. 注入消息重复、乱序与丢失 ACK，`ChildResultRelay` 与 `SessionMessageRelay` 权威状态精确推进一次，跨副本侧边查询取消 P95 `< 100 ms` |
| **流式落库与 CPU 削减（P2，对标 `#19733` / `#19734`）** | `#19733` 同机 4 vCPU / 8 GiB ARM64 压测 Fixture + `#19734` J5 高密流式压测 | 1. 高密流式（20-50 chunks/s）单 Turn MySQL 写入事务从 `~150` 次降至 `<= 10` 次（降幅 `>= 90%`），单驻留 Turn 的 MySQL + Java 合计 CPU 耗时相较 `main@53d54b743f2` 基线（`~288 ms`）下降 `>= 40%`；<br>2. J5 高密流式下 Harness 主线程在 `>= 6 completions/s` 稳态吞吐下不发生队列持续积压，且最终落盘文本与前端接收流式字节 100% 逐字节一致 |
| **控制快车道交互延迟（P2，对标 `#19188` Item 1）** | P3.0 认领加载并发延迟 Fixture（Session A 持有加载中 Claim，同时取消/审批驻留 Session B） | 在并发冷会话认领加载期间，同 Harness 已驻留会话的 Cancel 与 Approval 端到端到达延迟从 `~1,003 ms` 收敛至 **P95 `< 250 ms`** |

---

## 6. 推荐 PR 拆分与落地顺序

为契合 `qwen-code` 核心基础设施门禁审查节奏（控制单 PR 生产代码变更规模与审查半径），建议按以下 4 个独立切片依次推进：

1. **Slice 1（纯 Java 内部重构，最小风险起步）**：在 `adapters` 与 `server` 落地 `ShardedLiteConsumerPool` 与 `#14249` 启动软降级断路器，补齐 `2,500+` 订阅分片与挂起退订回归测试。
2. **Slice 2（纯 Java 控制面提效）**：将 `ManagedSideQueryService.cancel`、`ChildResultRelay` 与 `SessionMessageRelay` 接入 `qwen-managed-events` 的 `afterCommit` 排他唤醒，并将健康态下的多副本 SQL 兜底轮询周期拉长至 `45 s`。
3. **Slice 3（双语设计先行 + 控制快车道与租户流控）**：提交双语设计文档，在 Helm Chart 收口 `QWEN_HOSTED_HARNESS_MAX_SESSIONS` 定标，落地 `qwen-managed-control` 下的 `ctrl/{harnessId}` 快车道（解决 `#19188` Item 1 `1,003 ms` 阻塞）与 `quota/{tenantId}` `ConsumeResultSuspend` 限流。
4. **Slice 4（双语设计先行 + 流式预览旁路与无状态 SSE）**：落地 Node.js `worker_threads` 预览发送桥与 Java 无状态 SSE `OffsetOption` 断点续推，完成 `#19733` 与 `#19734` 压测验收。
