# 2026-11-30 ~ 2026-12-06 PR 实现文档

| PR | 状态 | 标题 | 实现文档 |
|---|---|---|---|
| [#18684](https://github.com/QwenLM/qwen-code/pull/18684) | merged | feat(managed-agent): Store holder requests for pull-held Sessions (P1.2) | [pr-18684.md](pr-18684.md) |
| [#18688](https://github.com/QwenLM/qwen-code/pull/18688) | merged | feat(sdk-java): Let the Hosted Harness client use a supplied HttpClient | [pr-18688.md](pr-18688.md) |
| [#18690](https://github.com/QwenLM/qwen-code/pull/18690) | merged | feat(managed-agent): Connect the P1.2 holder channel end to end | [pr-18690.md](pr-18690.md) |
| [#18705](https://github.com/QwenLM/qwen-code/pull/18705) | merged | feat(managed-agent): Make pull-held Turns stream-free (P1.2 step 3a) | [pr-18705.md](pr-18705.md) |
| [#18708](https://github.com/QwenLM/qwen-code/pull/18708) | merged | feat(managed-agent): Let pollers outside the pool claim pull-held Sessions (P1.2 step 3b) | [pr-18708.md](pr-18708.md) |
| [#18720](https://github.com/QwenLM/qwen-code/pull/18720) | merged | fix(managed-agent): Fence holder requests on release | [pr-18720.md](pr-18720.md) |
| [#18722](https://github.com/QwenLM/qwen-code/pull/18722) | merged | docs(managed-agent): Design Harness pull for Turn dispatch and live signals (P3) | [pr-18722.md](pr-18722.md) |
| [#18725](https://github.com/QwenLM/qwen-code/pull/18725) | merged | test(managed-agent): Mount the Harness work routes in the surface gates | [pr-18725.md](pr-18725.md) |
| [#18728](https://github.com/QwenLM/qwen-code/pull/18728) | merged | fix(managed-agent): Resume original external Workspace provision during drain | [pr-18728.md](pr-18728.md) |
| [#18736](https://github.com/QwenLM/qwen-code/pull/18736) | merged | feat(cli): Cap the Sessions a Hosted Harness claims (P3.1) | [pr-18736.md](pr-18736.md) |
| [#18737](https://github.com/QwenLM/qwen-code/pull/18737) | merged | feat(managed-agent): Place new Sessions by Harness claim (P3.2) | [pr-18737.md](pr-18737.md) |
| [#18751](https://github.com/QwenLM/qwen-code/pull/18751) | merged | fix(managed-agent): Resolve external file sessions across Broker replicas | [pr-18751.md](pr-18751.md) |
| [#18783](https://github.com/QwenLM/qwen-code/pull/18783) | merged | fix(managed-agent): Unblock holder-channel negotiation and queue creates on their Session | [pr-18783.md](pr-18783.md) |
| [#18797](https://github.com/QwenLM/qwen-code/pull/18797) | merged | test(managed-agent): Measure push and pull latency on the same load (P3.0) | [pr-18797.md](pr-18797.md) |
| [#18803](https://github.com/QwenLM/qwen-code/pull/18803) | merged | fix(managed-agent): Run user-message queue transactions at READ COMMITTED | [pr-18803.md](pr-18803.md) |
| [#18808](https://github.com/QwenLM/qwen-code/pull/18808) | merged | feat(managed-agent): Wake pull-holder waits from a 50 ms tick (P3.3) | [pr-18808.md](pr-18808.md) |
| [#18816](https://github.com/QwenLM/qwen-code/pull/18816) | merged | fix(serve): Let a Hosted status read wait out a finished Turn's cleanup | [pr-18816.md](pr-18816.md) |
| [#18819](https://github.com/QwenLM/qwen-code/pull/18819) | merged | docs(managed-agent): Design the zero-Push launch for Harness pull (P5) | [pr-18819.md](pr-18819.md) |
| [#18822](https://github.com/QwenLM/qwen-code/pull/18822) | merged | test(managed-agent): Record where recovery stops after a pull holder stalls or drains (P5.0) | [pr-18822.md](pr-18822.md) |
| [#18825](https://github.com/QwenLM/qwen-code/pull/18825) | merged | feat(managed-agent): Serve a Harness pool without members through polls (P5.1) | [pr-18825.md](pr-18825.md) |
| [#18828](https://github.com/QwenLM/qwen-code/pull/18828) | merged | test(managed-agent): Run the P5.0 experiment on durable local Runtimes | [pr-18828.md](pr-18828.md) |
| [#18837](https://github.com/QwenLM/qwen-code/pull/18837) | merged | feat(managed-agent): Report Harness claim demand as gauges (P5.5a) | [pr-18837.md](pr-18837.md) |
| [#18839](https://github.com/QwenLM/qwen-code/pull/18839) | merged | feat(managed-agent): Shorten recovery after a pull holder stalls or drains (P5.4) | [pr-18839.md](pr-18839.md) |
| [#18845](https://github.com/QwenLM/qwen-code/pull/18845) | merged | feat(managed-agent): Claim Sessions for lifecycle operations in pull-only mode (P5.2) | [pr-18845.md](pr-18845.md) |
| [#18849](https://github.com/QwenLM/qwen-code/pull/18849) | merged | feat(managed-agent): Add an ACP v1 conversation pilot | [pr-18849.md](pr-18849.md) |
| [#18861](https://github.com/QwenLM/qwen-code/pull/18861) | merged | ci(managed-agent): Deduplicate Runtime Broker tests in the MySQL job | [pr-18861.md](pr-18861.md) |
| [#18870](https://github.com/QwenLM/qwen-code/pull/18870) | merged | feat(managed-agent): derive channel credentials and route pull-only side queries and client files (P5.3) | [pr-18870.md](pr-18870.md) |
| [#18878](https://github.com/QwenLM/qwen-code/pull/18878) | merged | fix(managed-agent): Unblock the MySQL CI unit-test phase | [pr-18878.md](pr-18878.md) |
| [#18886](https://github.com/QwenLM/qwen-code/pull/18886) | merged | feat(kubernetes): Run the reference chart's Harnesses pull-only (P5.5b) | [pr-18886.md](pr-18886.md) |
| [#18902](https://github.com/QwenLM/qwen-code/pull/18902) | merged | test(managed-agent): Add the P5.6 combined launch gate for zero-member pull | [pr-18902.md](pr-18902.md) |
| [#18915](https://github.com/QwenLM/qwen-code/pull/18915) | merged | fix(managed-agent): Enforce pull claim deadline during runtime preparation and complete P5.6 gate cases | [pr-18915.md](pr-18915.md) |
| [#18924](https://github.com/QwenLM/qwen-code/pull/18924) | merged | fix(managed-agent): Recover unbound Session creation after deadlocks | [pr-18924.md](pr-18924.md) |
| [#18926](https://github.com/QwenLM/qwen-code/pull/18926) | merged | fix(cli): Drain async Hooks during Hosted Session deletion | [pr-18926.md](pr-18926.md) |
| [#18930](https://github.com/QwenLM/qwen-code/pull/18930) | merged | feat(managed-agent): Prepare packages in pull-only mode through object links | [pr-18930.md](pr-18930.md) |
| [#18934](https://github.com/QwenLM/qwen-code/pull/18934) | merged | perf(managed-agent): Batch Hosted Harness message reads | [pr-18934.md](pr-18934.md) |
| [#18942](https://github.com/QwenLM/qwen-code/pull/18942) | merged | refactor(managed-agent): remove Session-create warm | [pr-18942.md](pr-18942.md) |
| [#18948](https://github.com/QwenLM/qwen-code/pull/18948) | merged | feat(managed-agent): Unify Hosted Harness on pull scheduling and remove push mode (P6.1-P6.3) | [pr-18948.md](pr-18948.md) |
| [#18953](https://github.com/QwenLM/qwen-code/pull/18953) | merged | fix(managed-agent): Run Turn dispatch leases on database time | [pr-18953.md](pr-18953.md) |
| [#18955](https://github.com/QwenLM/qwen-code/pull/18955) | merged | feat(managed-agent): Make ACP v1 stateless across replicas and harden P0 | [pr-18955.md](pr-18955.md) |
| [#18972](https://github.com/QwenLM/qwen-code/pull/18972) | merged | fix(managed-agent): Release external Runtime placement slots on binding retirement | [pr-18972.md](pr-18972.md) |
| [#18979](https://github.com/QwenLM/qwen-code/pull/18979) | merged | perf(managed-agent): Reduce resident memory in Managed Session authority | [pr-18979.md](pr-18979.md) |
| [#18981](https://github.com/QwenLM/qwen-code/pull/18981) | merged | fix(managed-agent): Adopt all external Runtime bindings across Broker replicas | [pr-18981.md](pr-18981.md) |
| [#18994](https://github.com/QwenLM/qwen-code/pull/18994) | merged | fix(managed-agent): Allow lifecycle v2 neverInitialized on zero-activity dedicated bindings | [pr-18994.md](pr-18994.md) |
| [#19001](https://github.com/QwenLM/qwen-code/pull/19001) | merged | fix(managed-agent): Harden Pull claim checks and locking for mixed Harness versions | [pr-19001.md](pr-19001.md) |
| [#19002](https://github.com/QwenLM/qwen-code/pull/19002) | merged | feat(serve): Allow opt-in HTTP work and Session Store origin for Hosted Harness | [pr-19002.md](pr-19002.md) |
| [#19009](https://github.com/QwenLM/qwen-code/pull/19009) | merged | feat(managed-agent): Support native TLS on the internal listener | [pr-19009.md](pr-19009.md) |
| [#19022](https://github.com/QwenLM/qwen-code/pull/19022) | merged | feat(managed-agent): Share Hosted Harness feature contract across replicas in SQL | [pr-19022.md](pr-19022.md) |
| [#19031](https://github.com/QwenLM/qwen-code/pull/19031) | merged | feat(managed-agent): separate multi-replica Helm Deployments over internal HTTPS | [pr-19031.md](pr-19031.md) |
| [#19053](https://github.com/QwenLM/qwen-code/pull/19053) | merged | ci: Parallelize Managed Agent Java validation | [pr-19053.md](pr-19053.md) |
| [#19054](https://github.com/QwenLM/qwen-code/pull/19054) | merged | fix(managed-agent): harden multi-replica Helm chart TLS guards and tests | [pr-19054.md](pr-19054.md) |
| [#19055](https://github.com/QwenLM/qwen-code/pull/19055) | merged | fix(managed-agent): skip Runtime warm for unbound text Sessions | [pr-19055.md](pr-19055.md) |
| [#19059](https://github.com/QwenLM/qwen-code/pull/19059) | merged | fix(managed-agent): harden shared Harness contract overlap, retry, and logging | [pr-19059.md](pr-19059.md) |
| [#19060](https://github.com/QwenLM/qwen-code/pull/19060) | merged | feat(managed-agent): forward side-query cancel across replicas via persisted claim | [pr-19060.md](pr-19060.md) |
| [#19062](https://github.com/QwenLM/qwen-code/pull/19062) | merged | feat(managed-agent): deduplicate cleanup retry and wake proof scans across replicas | [pr-19062.md](pr-19062.md) |
| [#19063](https://github.com/QwenLM/qwen-code/pull/19063) | merged | feat(managed-agent): run pull-mode Hosted Harness without a TCP listener | [pr-19063.md](pr-19063.md) |
| [#19064](https://github.com/QwenLM/qwen-code/pull/19064) | merged | fix(serve): Wait for local capabilities before starting Hosted Harness work polls | [pr-19064.md](pr-19064.md) |
| [#19074](https://github.com/QwenLM/qwen-code/pull/19074) | merged | fix(managed-agent): Run remaining concurrent Session writes at READ COMMITTED and retry deadlock victims | [pr-19074.md](pr-19074.md) |
| [#19076](https://github.com/QwenLM/qwen-code/pull/19076) | merged | fix(managed-agent): support unattached holder event push and evict stale attachment cache | [pr-19076.md](pr-19076.md) |
| [#19085](https://github.com/QwenLM/qwen-code/pull/19085) | merged | ci(sdk-java): Run Java CI on JDK 21 only | [pr-19085.md](pr-19085.md) |
| [#19102](https://github.com/QwenLM/qwen-code/pull/19102) | merged | perf(managed-agent): reduce redundant SQL locks and Java pinning (batch 1) | [pr-19102.md](pr-19102.md) |
| [#19103](https://github.com/QwenLM/qwen-code/pull/19103) | merged | perf(managed-agent): move OSS I/O off DB locks and cut publication/GC contention (batch 2) | [pr-19103.md](pr-19103.md) |
| [#19104](https://github.com/QwenLM/qwen-code/pull/19104) | merged | perf(managed-agent): downgrade read locks to FOR SHARE, defer stream locks, and convert CAS paths (batch 3) | [pr-19104.md](pr-19104.md) |
| [#19115](https://github.com/QwenLM/qwen-code/pull/19115) | closed | fix(managed-agent): preserve HTTP 413 on extension package upload | [pr-19115.md](pr-19115.md) |
| [#19139](https://github.com/QwenLM/qwen-code/pull/19139) | merged | fix(managed-agent): stop activation lease renewal on Hosted Harness work-poll stall | [pr-19139.md](pr-19139.md) |
| [#19140](https://github.com/QwenLM/qwen-code/pull/19140) | merged | perf(managed-agent): harden lock follow-ups and test coverage | [pr-19140.md](pr-19140.md) |
| [#19144](https://github.com/QwenLM/qwen-code/pull/19144) | merged | fix(managed-agent): harden draining placement retryability and warm retries | [pr-19144.md](pr-19144.md) |
| [#19147](https://github.com/QwenLM/qwen-code/pull/19147) | merged | fix(managed-agent): fix storage lock order IT and trim over-defensive lock checks | [pr-19147.md](pr-19147.md) |
| [#19168](https://github.com/QwenLM/qwen-code/pull/19168) | merged | fix(managed-agent): bound extension source import by caller deadline | [pr-19168.md](pr-19168.md) |
| [#19169](https://github.com/QwenLM/qwen-code/pull/19169) | merged | feat(managed-agent): support extension Skill allowedTools with permission policy | [pr-19169.md](pr-19169.md) |
| [#19173](https://github.com/QwenLM/qwen-code/pull/19173) | merged | feat(managed-agent): support policy-gated MCP trust in extension packages | [pr-19173.md](pr-19173.md) |
| [#19176](https://github.com/QwenLM/qwen-code/pull/19176) | merged | feat(managed-agent): support approvalMode for extension subagents | [pr-19176.md](pr-19176.md) |
| [#19178](https://github.com/QwenLM/qwen-code/pull/19178) | merged | feat(managed-agent): support MCP description and discoveryTimeoutMs in extensions | [pr-19178.md](pr-19178.md) |
| [#19191](https://github.com/QwenLM/qwen-code/pull/19191) | merged | perf(cli): skip Hosted Harness instance counters while accepting work | [pr-19191.md](pr-19191.md) |
| [#19194](https://github.com/QwenLM/qwen-code/pull/19194) | merged | perf(managed-agent): keep the Harness work poll open over claims already loading | [pr-19194.md](pr-19194.md) |
| [#19196](https://github.com/QwenLM/qwen-code/pull/19196) | merged | feat(kubernetes): expose the Harness resident Session limit in the chart | [pr-19196.md](pr-19196.md) |
| [#19202](https://github.com/QwenLM/qwen-code/pull/19202) | merged | perf(managed-agent): serialize work-poll claims and bound lifecycle claim guards | [pr-19202.md](pr-19202.md) |
| [#19233](https://github.com/QwenLM/qwen-code/pull/19233) | merged | fix(managed-agent): adopt Turn admissions whose 202 reply was lost | [pr-19233.md](pr-19233.md) |
| [#19242](https://github.com/QwenLM/qwen-code/pull/19242) | merged | fix(managed-agent): Use a writable transaction for skill grants | [pr-19242.md](pr-19242.md) |
| [#19250](https://github.com/QwenLM/qwen-code/pull/19250) | merged | perf(managed-agent): retire ingest-settled prompts without a status probe | [pr-19250.md](pr-19250.md) |
| [#19251](https://github.com/QwenLM/qwen-code/pull/19251) | merged | perf(cli): skip expired Hosted Harness requests and back off event ingest | [pr-19251.md](pr-19251.md) |
| [#19270](https://github.com/QwenLM/qwen-code/pull/19270) | merged | perf(managed-agent): start the Harness reply deadline at delivery | [pr-19270.md](pr-19270.md) |
| [#19274](https://github.com/QwenLM/qwen-code/pull/19274) | merged | perf(core): commit Hosted model requests without re-parsing them | [pr-19274.md](pr-19274.md) |
| [#19280](https://github.com/QwenLM/qwen-code/pull/19280) | merged | feat(managed-agent): enforce maxTurns for extension subagents | [pr-19280.md](pr-19280.md) |
| [#19287](https://github.com/QwenLM/qwen-code/pull/19287) | merged | perf(core): commit a Hosted model request again without reading it back | [pr-19287.md](pr-19287.md) |
| [#19289](https://github.com/QwenLM/qwen-code/pull/19289) | merged | perf(managed-agent): deliver Hosted prompts only into free Harness Turn slots | [pr-19289.md](pr-19289.md) |
| [#19302](https://github.com/QwenLM/qwen-code/pull/19302) | merged | fix(managed-agent): stop renewing a queued Hosted prompt once its holder is dead | [pr-19302.md](pr-19302.md) |
| [#19305](https://github.com/QwenLM/qwen-code/pull/19305) | merged | perf(core): describe a Hosted journal commit without re-validating its copy | [pr-19305.md](pr-19305.md) |

_按个人 PR 口径更新于 2026-12-07_
