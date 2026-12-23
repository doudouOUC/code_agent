# Managed Agent Component Dependencies and Upgrade Compatibility

[中文](managed-agent-upgrade-compatibility.md)

Status: analysis document, 2026-12-23. The source baseline is QwenLM/qwen-code `main` at [`834dadae08`](https://github.com/QwenLM/qwen-code/commit/834dadae08b890537ce680d326c7cae36951a398). This document describes how the components depend on each other, what upgrading one of them affects, and how to stay compatible.

Scope: MySQL, the Java control plane, the Hosted Harness, the External worker, the External provider and WebShell. For workers, the main case is one worker shared by several Sessions on durable storage. Local workers, SSH workers, message queues and object storage are out of scope.

## 1. Conclusions

1. **Java is the center.** Every other component talks directly only to Java, so changes to its interfaces and data formats reach the furthest.
2. **The default upgrade order** is provider → MySQL and Java → worker → Harness → WebShell. Roll back in the reverse order.
3. **Only Java and the Harness negotiate features automatically.** Java does not check the version of an existing worker, and the Harness and the worker do not negotiate at all. Those two pairs rely on upgrade order and testing.
4. **A worker restart loses its in-memory state.** Ordinary Sessions can continue. Sessions with extension packages, MCP or Hooks currently cannot (§7).
5. **The official position is to upgrade everything to the same version.** The partial upgrades described here are possible by design, but test the mixed versions every time.

## 2. Components and dependencies

```mermaid
flowchart LR
  W[WebShell] --> J[Java control plane]
  H[Hosted Harness] --> J
  J --> D[(MySQL)]
  J --> P[External provider]
  J --> R[External worker]
  H -. declares tools that the worker runs .-> R
  H -. produces Session data that Java stores .-> D
```

| Component | Responsibility | Direct dependencies |
| --- | --- | --- |
| MySQL | Stores Sessions, tasks, ownership and leases | None |
| Java control plane | Public API, Session storage and scheduling; embeds the Runtime Broker, which manages workers | MySQL, provider, worker |
| Hosted Harness | Calls the model and runs each conversation turn and its tools | Java |
| External worker | Runs commands, file operations, MCP and Hooks | Started by the provider, called by Java |
| External provider | Implemented by the operator; creates and looks up workers | Called by Java |
| WebShell | User interface | Java |

Solid lines are direct calls and dotted lines are indirect dependencies. The indirect ones are the easiest to miss: the Harness connects to neither the worker nor MySQL, but the worker must be able to run the tools it declares, and Java and older Harness versions must be able to read the data it produces.

## 3. What upgrading a component affects

| Upgrade | Affects | When it breaks |
| --- | --- | --- |
| MySQL schema | Java | Columns are removed or changed, constraints are added, or indexes are rebuilt. Adding only nullable columns usually has no effect |
| Java | Every component | An interface or data format changes while other components are still on the old version |
| Harness | Java, worker | It uses a format Java does not know, or a tool the worker does not support |
| worker | Sessions using it | A restart loses its in-memory state |
| provider | Java | It loses its worker mapping after a restart, or a worker's address changes |
| WebShell | None | It only needs Java to support the interfaces it uses |

Upgrading Java does not upgrade the workers. After a restart, Java finds the original workers and keeps using them, so a new Java running with old workers is a normal, long-lived state in production.

## 4. Typical incompatibilities

| Case | Result | Example |
| --- | --- | --- |
| The Harness is newer than Java | Writes are refused | After a field was added to the approval data, an older Java refuses the whole write for that approval ([design](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-10-04-hosted-action-input-preview.md)) |
| A feature that needs a new worker meets an old one | Explicit error | A v0.31.0 worker creates missing subdirectories; v0.30.9 returns 409 ([design](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-12-21-external-workspace-shared-subdirectories.md)) |
| Same as above | **Silent failure** | A past example from the local worker: when an older Java or worker does not support reading `QWEN.md`, no Session gets it, and only the Harness log shows it ([design](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-10-01-hosted-workspace-context.md)) |
| An older Java meets a newer schema | Query errors, blocked writes, or no restart | Migrations V8 and V10, see §5.1 |
| Data in a new format after a rollback | The older version cannot continue | A Session whose approval policy was changed cannot run on an older Harness |

Silent failures are the most dangerous, because neither the API nor the UI shows a problem. Mixed-version tests must check that features work, not only that nothing reports an error.

## 5. How each interface stays compatible

### 5.1 Java and MySQL

**What exists.** A new Java migrates the schema through Flyway at startup. Downgrades are not supported. A migration file name that starts with `compat_` means an older Java can still start on the new schema. Without that marker, an older Java is refused as soon as it restarts, and a rollback requires restoring a backup ([compatible migrations design](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-12-21-managed-schema-compatible-migrations.md)).

**Rules.**

- Add first and remove later: add columns that are nullable or have a default, and drop the old ones a release later.
- When rebuilding an index under the same name, drop and create it in one `ALTER TABLE` statement.
- Schedule constraints on large tables separately.

**Current state.** v0.31.0 ships schema V7 and `main` is at V10. None of the three new migrations carries the `compat_` marker. V9 only drops unused indexes. The other two have an effect when they run on a live system:

- V8 drops the index `idx_ma_ref_resource` and then creates it again under the same name. Between the two steps, the two v0.31.0 queries that name this index fail with MySQL error 1176.
- V10 adds three `CHECK` constraints. MySQL can only do this by copying the table, so `ma_session` (two constraints) and `ma_turn` (one constraint) accept no writes while it runs.

A new deployment that starts on a version containing V10 runs these migrations on empty tables and avoids both effects.

### 5.2 Java and the Harness

**What exists.** Each Harness reports the features it supports, and Java stores the cluster's current feature baseline in MySQL ([shared contract design](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-12-03-managed-harness-shared-contract.md)):

- When the new version's features cover the old version's, both can take work at the same time, so Harnesses can be replaced one by one.
- The cluster enables the new features only after every old Harness has exited and the lease has expired (at least 60 seconds).
- A Harness that lacks a feature is not given Sessions that need it.
- If the new features are already enabled, a rolled-back Harness can take work only after every new one has exited and the lease has expired. From the last new Harness exiting until the lease expires, no Harness is available.

A Harness waits up to 45 seconds by default when it exits. Another Harness takes over unfinished tasks after their leases expire.

**Rules.** Negotiation covers feature switches only, **not data formats**. Release a new format in two steps: first make both Java and the Harness able to read it, then let the Harness write it.

### 5.3 Java and the worker

**What exists.** When Java creates a worker, it names the version in `workerVersion`, and the provider should start the matching image ([provider design](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-10-23-external-runtime-provider.md)). The value is the version of the Java build. A build from source sends `0.1.0-alpha` by default, which matches no release, so set a real version when packaging.

**What is missing.** Java does not check the version of an existing worker. The extension execution design requires Java and the worker to be [upgraded together](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-11-22-external-workspace-extension-execution.md). On a shared worker, Shell, Skill scripts, MCP and Hooks all use this path.

**Rules.**

- Test a new Java with at least the previous worker version.
- When the interface is incompatible, replace Java and the workers together in a maintenance window.
- Have the provider record the actual version of each worker.

### 5.4 The Harness and the worker

**There is no negotiation.** The design states that the existing identifiers [do not negotiate a mixed-version tool set](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/design/2026-11-06-managed-basic-tools.md).

**Rules.**

- Ship a new tool or parameter in the worker first, then enable it in the Harness.
- Do not change the meaning of an existing tool profile such as `hosted-workspace-files/1`. Add a new number instead.

### 5.5 Java and the provider

The protocol version is fixed at 1, and new fields are added incrementally. The provider must:

- Ignore request fields it does not know.
- Always return the same worker for the same `provisionRequestId`, even when `workerVersion` has changed.
- Store the worker mapping durably, so that it survives a provider restart and worker addresses do not change.
- Never report a worker that is only temporarily unreachable as `GONE`. When Java receives `GONE`, it blocks the binding and does not create a new worker.

These settings are part of the worker identity check and must not change during an upgrade: the provider ID, the storage registration and mount path, and the extension cache directory. Do not rotate the credential keys during an upgrade either.

## 6. Release process

### 6.1 Decide which components to upgrade

| Change | Components to upgrade | Effect |
| --- | --- | --- |
| UI only | WebShell | None |
| Prompts or model calls | Harness | Can be replaced one by one |
| Java internals | Java | Short downtime, or a rolling update across replicas (mixing old and new Java is not verified) |
| New table columns | MySQL, Java | Same as above; first confirm the migration can be rolled back |
| New tool or parameter | Java, worker, Harness | Upgrade in order; workers must be idle |
| Worker fix | worker | Replace as described in §7 |
| Change to the interface between Java and the worker | Java, worker | Downtime |

### 6.2 Upgrade everything with downtime

Until the mixed-version tests exist, use this process for every release:

1. Stop incoming traffic and wait for tasks to finish.
2. Confirm that every worker is idle, as described in §7.
3. Stop the Harness and Java, and back up MySQL.
4. Replace the workers.
5. Start Java, which migrates the schema, and then start the Harness.
6. Run a real task: run a command, read an existing file, and use MCP, a Hook and a Skill script once each.
7. Restore incoming traffic.

A single-host systemd deployment can use the bundled [`qwen-managed-agent-upgrade`](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/docs/users/managed-agent-reference-deployment.md) command, which does not manage External workers. For Helm, the official guide requires the Java and Harness images to come from [the same source revision](https://github.com/QwenLM/qwen-code/blob/834dadae08b890537ce680d326c7cae36951a398/deploy/kubernetes/README.md). A single `helm upgrade` that changes both images does not guarantee their order. The official chart has no settings for an External provider, so that part needs its own deployment.

### 6.3 Rollback

- Workers and Harnesses can return to the old version, but first confirm that it can read the data the new version wrote.
- Whether Java can roll back depends on the schema. If every new migration carries the `compat_` marker, it can roll back directly. Otherwise a backup must be restored, and data written after the upgrade is lost.

## 7. Replacing a shared External worker

A worker keeps Session contexts, execution records and extension activation state in memory, and a restart loses all of them. Replace a worker only when it is idle.

### 7.1 Conditions

1. Use the same `boot.json` and `registration.json` as when the worker was created. `boot.json` contains a token, so store it encrypted.
2. Keep the worker address, mount path and extension cache directory unchanged.
3. Have the provider return `STARTING` or `UNKNOWN` during the replacement.
4. There must be no unreleased Sessions and no unfinished executions: both counts below must be 0.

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

This query does not find Sessions that use only Skill scripts. They are also affected by §7.2, so look them up in the extension installation records.

### 7.2 Sessions with extension packages cannot continue

Sessions that use extension packages, MCP or Hooks cannot continue after their worker is replaced, even if they were idle or suspended at the time. There are two causes:

- **Java does not reinstall the context.** When it reclaims an External worker, `WorkspaceRuntimeTransport.reclaimMount` only checks ownership and does not install the Session context again.
- **The Harness does not reactivate the extensions.** `HostedExtensionSession.continue` returns as soon as it sees that an extension is already `active`.

Archiving and unarchiving does not help, because the restored Session is still closed. For now, the only option is to close these Sessions before the replacement. Users then need to start a new conversation; their files and history are kept.

A possible fix is for Java to reinstall the context when it reclaims a worker, and for the Harness to reactivate extensions when it loads a Session. The same fix would cover unexpected worker restarts.

## 8. Known gaps

| Gap | Effect | Recommendation |
| --- | --- | --- |
| Sessions with extension packages cannot continue after a worker restart | They must be closed for every worker replacement; an unexpected restart also triggers it | Fix as described in §7.2 |
| Not enough mixed-version testing | The rolling Harness test uses a single build unless `-Dqwen.cli.previous-entry` is set; no test was found that combines old and new Java, or old and new workers | Add "previous release + current version" runs to CI |
| V8–V10 lack the `compat_` marker | Java cannot roll back directly after an upgrade from v0.31.0 | Start new deployments on a version that contains V10 |
| No complete process for giving a shared worker a new identity | After a worker on durable storage is retired, the storage stays locked; that process was designed for deleting a Workspace | Use the in-place replacement in §7, or add an unlock step |

## 9. Verification record

These checks ran locally on macOS on 2026-12-23.

**Worker replacement.** Workers 0.30.9 and 0.31.0 as published on npm, configured as a shared worker on durable storage with the extension execution profile, called directly over the worker's HTTP interface:

| Action | Result |
| --- | --- |
| Replace 0.30.9 with 0.31.0 using the same `boot.json` | The identity check returns the same result, and a new Session can run commands and read the existing files |
| Return to 0.30.9 | Also works |
| Keep using a Session opened before the replacement | Execution and release both return 409 |
| Kill the worker while a command is running | After the restart, the command's state is `unknown` |

A separate check with 0.30.6 showed that installing the context again after a restart makes the file tool and release work again, and that installing it again on a worker that has not restarted has no side effects. Version 0.30.6 does not support the current way of calling Shell on a shared worker, which is a real example of a cross-version incompatibility.

**Schema.** On empty tables in MySQL 8.4.2, the V8 query error and the V10 locking behavior in §5.1 were confirmed, and the SQL in §7.1 runs. Timing on large tables was not measured.

**Not verified:** an end-to-end upgrade with Java, the Harness and a provider; mixing old and new Java; how MCP, Hooks and Skill scripts actually behave after a replacement (§7.2 comes from reading the code); and Linux and Kubernetes environments.

## 10. Main source locations

| Topic | Location |
| --- | --- |
| Harness feature negotiation | `HarnessPlacementStore.HarnessContract.satisfies`, `HarnessPoolConnector` |
| Schema migrations and the compatibility check | `packages/managed-agent-server/persistence/src/main/resources/db/managed-schema/`, `ManagedSchemaCatalog.newerMigrationsCompatible` |
| Worker version, identity and `GONE` handling | `ExternalRuntimeProvisioner` |
| Reclaiming an External worker | `WorkspaceRuntimeTransport.reclaimMount` |
| Extension activation | `packages/serve/src/hosted-extension-session.ts` |
| Worker execution records | `packages/serve/src/managed-runtime-tool-executor.ts` |
| Rolling Harness upgrade test | `HostedPublicWorkspaceIT.aRollingHarnessUpgradeKeepsClaimsAvailableOnBothReplicasOnMySql` |

Related documents: [Java control plane multi-instance deployment](managed-agent-java-multi-instance.md), [Harness pull scheduling](managed-agent-harness-pull-scheduling.md), [Session compatibility (Chinese)](managed-agent-session-compatibility.md).
