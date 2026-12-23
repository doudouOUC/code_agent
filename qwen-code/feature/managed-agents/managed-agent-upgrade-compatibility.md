# Managed Agent 组件依赖与升级兼容

[English](managed-agent-upgrade-compatibility.en.md)

状态：分析文档，2026-12-23。源码基线为 QwenLM/qwen-code `main` 的 [`834dadae08`](https://github.com/QwenLM/qwen-code/commit/834dadae08b890537ce680d326c7cae36951a398)。本文说明各组件如何依赖、升级一个组件会影响谁、怎样保持兼容。

范围：MySQL、Java 控制面、Hosted Harness、External worker、External provider 和 WebShell。worker 以“多个 Session 共享一个 worker、使用持久存储”的形态为主。本地 worker、SSH worker、消息队列和对象存储不在范围内。

## 1. 结论

1. **Java 是中心。** 其他组件都只和 Java 直接通信，所以 Java 的接口和数据格式影响面最大。
2. **默认升级顺序**是 provider → MySQL 和 Java → worker → Harness → WebShell，回滚时反过来。
3. **只有 Java 与 Harness 之间会自动协商功能。** Java 不检查已有 worker 的版本，Harness 与 worker 之间也没有协商，这两处要靠顺序和测试保证。
4. **worker 重启会丢失内存状态。** 普通 Session 可以继续；装了扩展包或用了 MCP、Hook 的 Session 目前不能（§7）。
5. **官方口径是整套同版本升级。** 本文中“只升一部分”的做法在机制上可行，但每次都要先测混跑。

## 2. 组件与依赖关系

```mermaid
flowchart LR
  W[WebShell] --> J[Java 控制面]
  H[Hosted Harness] --> J
  J --> D[(MySQL)]
  J --> P[External provider]
  J --> R[External worker]
  H -. 声明工具，由 worker 执行 .-> R
  H -. 产生会话数据，经 Java 保存 .-> D
```

| 组件 | 职责 | 直接依赖 |
| --- | --- | --- |
| MySQL | 保存会话、任务、归属和租约 | 无 |
| Java 控制面 | 对外 API、会话存储、调度；内嵌 Runtime Broker，负责管理 worker | MySQL、provider、worker |
| Hosted Harness | 调用模型，编排每一轮对话和工具 | Java |
| External worker | 执行命令、文件操作、MCP 和 Hook | 由 provider 启动，由 Java 调用 |
| External provider | 由运维方实现，负责创建和查询 worker | 由 Java 调用 |
| WebShell | 用户界面 | Java |

实线是直接调用，虚线是间接依赖。间接依赖最容易漏掉：Harness 不连 worker 和 MySQL，但它声明的工具必须是 worker 能执行的，它产生的数据也必须是 Java 和旧版 Harness 能读的。

## 3. 升级一个组件会影响谁

| 升级 | 影响 | 什么时候出问题 |
| --- | --- | --- |
| MySQL 表结构 | Java | 删改字段、加约束、重建索引。只加可空字段通常没有影响 |
| Java | 全部组件 | 接口或数据格式变了，而其他组件还是旧版 |
| Harness | Java、worker | 使用了 Java 不认识的格式，或 worker 不支持的工具 |
| worker | 正在使用它的 Session | 重启会丢失内存状态 |
| provider | Java | 重启后丢了 worker 映射，或 worker 地址变了 |
| WebShell | 无 | 只要求 Java 已支持它用到的接口 |

Java 升级不会带动 worker 升级。Java 重启后会找回原来的 worker 继续使用，所以线上会长期存在“新 Java + 旧 worker”。

## 4. 典型的不兼容场景

| 场景 | 结果 | 例子 |
| --- | --- | --- |
| Harness 比 Java 新 | 写入被拒绝 | 审批数据增加字段后，旧 Java 会拒绝该审批的整笔写入（[设计](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-10-04-hosted-action-input-preview.zh-CN.md)） |
| 需要新 worker 的功能遇到旧 worker | 明确报错 | v0.31.0 的 worker 会创建缺失的子目录，v0.30.9 返回 409（[设计](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-12-21-external-workspace-shared-subdirectories.zh-CN.md)） |
| 同上 | **静默失效** | 本地 worker 的历史例子：旧 Java 或旧 worker 不支持读取 `QWEN.md` 时，所有 Session 都读不到，只有 Harness 日志有记录（[设计](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-10-01-hosted-workspace-context.zh-CN.md)） |
| 旧 Java 遇到新表结构 | 查询报错、写入阻塞，或无法重启 | V8、V10 迁移，见 §5.1 |
| 回滚后遇到新格式的数据 | 旧版不能继续执行 | 改过审批策略的 Session 不能在旧 Harness 上执行 |

静默失效最危险，因为接口和页面都看不出异常。混跑测试要检查功能结果，不能只看有没有报错。

## 5. 各接口如何保持兼容

### 5.1 Java 与 MySQL

**现有机制。** 新版 Java 启动时由 Flyway 自动迁移，不支持降级。迁移文件名以 `compat_` 开头，表示旧版 Java 也能在新表结构上启动；没有这个标记，旧版一旦重启就会被拒绝，回滚只能恢复备份（[兼容迁移设计](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-12-21-managed-schema-compatible-migrations.zh-CN.md)）。

**规则。**

- 只增不删：先加可空或有默认值的字段，隔一个版本再删除旧字段。
- 重建同名索引时，把删除和新建写在同一条 `ALTER TABLE` 里。
- 给大表加约束要单独安排时间。

**现状。** v0.31.0 的表结构是 V7，`main` 已到 V10，新增的三个迁移都没有 `compat_` 标记。V9 只删除未使用的索引，另外两个在线执行时有影响：

- V8 先删除再新建同名索引 `idx_ma_ref_resource`。两步之间，v0.31.0 指定该索引的两处查询会报 MySQL 错误 1176。
- V10 新增三个 `CHECK` 约束，只能用复制表的方式执行，期间 `ma_session`（两个约束）和 `ma_turn`（一个约束）不能写入。

新部署直接使用包含 V10 的版本，这些迁移就在空表上执行，没有上述影响。

### 5.2 Java 与 Harness

**现有机制。** Harness 上报自己支持的功能，Java 在 MySQL 中保存当前集群的功能基线（[共享合约设计](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-12-03-managed-harness-shared-contract.zh-CN.md)）：

- 新版功能覆盖旧版时，新旧 Harness 可以同时接活，适合逐个替换。
- 旧版全部退出且租约过期后（至少 60 秒），集群才启用新功能。
- 缺少某个功能的 Harness，不会被分配需要该功能的 Session。
- 如果新功能已经启用，回滚时旧版要等新版全部退出且租约过期后才能接活。从最后一个新版退出到租约过期，没有 Harness 可用。

Harness 退出时默认最多等待 45 秒。没跑完的任务要等租约过期后由其他 Harness 接管。

**规则。** 协商只覆盖功能开关，**不覆盖数据格式**。新格式要分两步发布：先让 Java 和 Harness 都能读，再让 Harness 开始写。

### 5.3 Java 与 worker

**现有机制。** Java 在创建 worker 时用 `workerVersion` 指明版本，provider 应启动对应的镜像（[provider 设计](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-10-23-external-runtime-provider.zh-CN.md)）。这个值是 Java 构建产物的版本；从源码构建时默认是 `0.1.0-alpha`，不对应任何发布，打包时要改成真实版本。

**没有的保障。** Java 不检查已有 worker 的版本。扩展执行设计要求 Java 和 worker [配套升级](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-11-22-external-workspace-extension-execution.zh-CN.md)；共享 worker 的 Shell、Skill 脚本、MCP 和 Hook 都走这条路径。

**规则。**

- 新 Java 至少要用上一版 worker 做混跑测试。
- 接口不兼容时，Java 和 worker 在停机窗口内一起换。
- 由 provider 记录每个 worker 的实际版本。

### 5.4 Harness 与 worker

**没有协商机制。** 设计文档写明，现有标识[不负责协商混合版本的工具集合](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-11-06-managed-basic-tools.zh-CN.md)。

**规则。**

- 新工具或新参数先在 worker 上线，再由 Harness 启用。
- 不改变已有工具档案（例如 `hosted-workspace-files/1`）的含义，需要改变时新增编号。

### 5.5 Java 与 provider

协议版本固定为 1，新字段以增量方式加入。provider 需要做到：

- 忽略不认识的请求字段。
- 同一个 `provisionRequestId` 始终返回同一个 worker，即使 `workerVersion` 变了。
- 持久保存 worker 映射，自身重启后不丢失，worker 地址不变。
- 不要把暂时联系不上的 worker 报告为 `GONE`。Java 收到 `GONE` 后会阻断该绑定，不会自动新建 worker。

以下配置参与 worker 身份校验，升级时不能改：provider ID、存储登记信息和挂载路径、扩展缓存目录。凭据密钥也不要在升级时轮换。

## 6. 发版流程

### 6.1 判断要升级哪些组件

| 改动内容 | 升级组件 | 影响 |
| --- | --- | --- |
| 只改页面 | WebShell | 无 |
| 提示词、模型调用 | Harness | 可逐个替换 |
| Java 内部逻辑 | Java | 短暂停机，或多副本滚动（新旧 Java 混跑未验证） |
| 增加表字段 | MySQL、Java | 同上，先确认迁移能否回滚 |
| 新工具或新参数 | Java、worker、Harness | 按顺序升级，worker 需要空闲 |
| 修复 worker 问题 | worker | 按 §7 替换 |
| 修改 Java 与 worker 的接口 | Java、worker | 停机 |

### 6.2 停机整套升级

混跑测试补齐之前，建议每次都用这个流程：

1. 停止入口流量，等待任务结束。
2. 按 §7 确认所有 worker 空闲。
3. 停止 Harness 和 Java，备份 MySQL。
4. 替换 worker。
5. 启动 Java，由它完成表结构迁移，再启动 Harness。
6. 执行一个真实任务：运行一条命令，读取一个旧文件，再各调用一次 MCP、Hook 和 Skill 脚本。
7. 恢复入口流量。

单机 systemd 部署可以使用自带的 [`qwen-managed-agent-upgrade`](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/users/managed-agent-reference-deployment.zh-CN.md) 命令，它不管理 External worker。Helm 部署时，官方要求 Java 与 Harness 镜像[来自同一源码版本](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/deploy/kubernetes/README.zh-CN.md)；一次 `helm upgrade` 同时更换两个镜像时，不保证先后顺序。官方 Chart 没有 External provider 的配置项，需要自行部署。

### 6.3 回滚

- worker 和 Harness 可以换回旧版，但要先确认旧版能读新版写过的数据。
- Java 能否回滚取决于表结构：新增迁移全部带 `compat_` 标记时可以直接回滚，否则要恢复备份，升级后写入的数据会丢失。

## 7. 替换共享的 External worker

worker 把 Session 上下文、执行记录和扩展激活状态保存在内存里，重启后都会丢失。替换只能在空闲时进行。

### 7.1 条件

1. 使用创建时的同一份 `boot.json` 和 `registration.json`。`boot.json` 包含 token，要加密保存。
2. worker 地址、挂载路径和扩展缓存目录不变。
3. 替换期间 provider 返回 `STARTING` 或 `UNKNOWN`。
4. 没有未释放的会话和未结束的执行，即下面两个计数都为 0。

```sql
SELECT b.tenant_id, b.workspace_id,
  (SELECT COUNT(*) FROM ma_runtime_session r
    WHERE r.binding_id = b.binding_id
      AND r.session_state NOT IN ('RELEASED','FAILED')) AS open_sessions,
  (SELECT COUNT(*) FROM ma_tool_execution e
    WHERE e.binding_id = b.binding_id
      AND e.execution_state NOT IN ('SETTLED','ABANDONED')) AS running_tools
FROM ma_runtime_binding b
WHERE b.provisioner_kind = 'external-workspace'
  AND b.binding_state NOT IN ('RELEASED','FAILED');
```

这条 SQL 查不出只使用 Skill 脚本的 Session，它们也会受 §7.2 的影响，需要从扩展安装记录中另查。

### 7.2 装了扩展包的 Session 不能继续

使用扩展包、MCP 或 Hook 的 Session，在 worker 替换后不能继续使用，空闲或挂起时替换也一样。原因有两处：

- **Java 不重装上下文。** 重新认领 External worker 时，`WorkspaceRuntimeTransport.reclaimMount` 只核对归属，不会重新安装 Session 上下文。
- **Harness 不重新激活扩展。** `HostedExtensionSession.continue` 看到扩展已是 `active` 就直接返回。

归档再恢复也不能绕过，恢复后的 Session 仍是已关闭状态。目前只能在替换前关闭这些 Session，用户需要新开对话，文件和历史仍会保留。

可行的修复方向是：Java 重新认领时重装上下文，Harness 加载时重新激活扩展。这同样能解决 worker 意外重启的问题。

## 8. 已知缺口

| 缺口 | 影响 | 建议 |
| --- | --- | --- |
| worker 重启后，装了扩展包的 Session 不能继续 | 每次替换 worker 都要关闭这些 Session；意外重启也会触发 | 按 §7.2 修复 |
| 混跑测试不足 | Harness 滚动测试默认使用同一个构建，除非设置 `-Dqwen.cli.previous-entry`；没有找到新旧 Java、新旧 worker 的组合测试 | CI 增加“上一个正式版 + 当前版” |
| V8–V10 没有 `compat_` 标记 | 从 v0.31.0 升级后不能直接回滚 Java | 新部署从包含 V10 的版本开始 |
| 共享 worker 没有更换身份的完整流程 | 持久存储的 worker 退役后，存储会一直锁定；该流程是为删除 Workspace 设计的 | 使用 §7 的原地替换，或增加解锁步骤 |

## 9. 验证记录

以下为 2026-12-23 在 macOS 上的本地验证。

**worker 替换。** 使用 npm 发布的 0.30.9 和 0.31.0，配置为共享 worker、持久存储、扩展执行档案，直接调用 worker 的 HTTP 接口：

| 操作 | 结果 |
| --- | --- |
| 用同一份 `boot.json` 从 0.30.9 换到 0.31.0 | 身份校验结果一致，新会话可以执行命令并读到旧文件 |
| 再换回 0.30.9 | 同样正常 |
| 继续使用替换前打开的会话 | 执行和释放都返回 409 |
| 命令执行中强制结束 worker | 重启后该命令状态为 `unknown` |

另外用 0.30.6 验证：重启后重新安装上下文，文件工具和释放都恢复正常；对没有重启的 worker 重复安装也没有副作用。0.30.6 不支持当前共享 worker 的 Shell 调用方式，这是一个实际的跨版本不兼容例子。

**表结构。** 在 MySQL 8.4.2 空表上确认了 §5.1 中 V8 的查询报错、V10 的锁行为，以及 §7.1 的 SQL 可以执行。没有测量大表耗时。

**没有验证：** Java、Harness 和 provider 参与的端到端升级，新旧 Java 混跑，MCP、Hook 和 Skill 脚本在替换后的实际表现（§7.2 来自读代码），以及 Linux 和 Kubernetes 环境。

## 10. 主要源码位置

| 内容 | 位置 |
| --- | --- |
| Harness 功能协商 | `HarnessPlacementStore.HarnessContract.satisfies`、`HarnessPoolConnector` |
| 表结构迁移与兼容判断 | `packages/managed-agent-server/persistence/src/main/resources/db/managed-schema/`、`ManagedSchemaCatalog.newerMigrationsCompatible` |
| worker 版本、身份和 `GONE` 处理 | `ExternalRuntimeProvisioner` |
| 重新认领 External worker | `WorkspaceRuntimeTransport.reclaimMount` |
| 扩展激活 | `packages/serve/src/hosted-extension-session.ts` |
| worker 执行记录 | `packages/serve/src/managed-runtime-tool-executor.ts` |
| Harness 滚动升级测试 | `HostedPublicWorkspaceIT.aRollingHarnessUpgradeKeepsClaimsAvailableOnBothReplicasOnMySql` |

相关文档：[Java 控制面多实例部署](managed-agent-java-multi-instance.zh-CN.md)、[Harness 拉模型调度](managed-agent-harness-pull-scheduling.zh-CN.md)、[Session 兼容接口](managed-agent-session-compatibility.md)。
