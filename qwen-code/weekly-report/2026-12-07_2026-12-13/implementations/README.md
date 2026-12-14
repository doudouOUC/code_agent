# 2026-12-07 ~ 2026-12-13 PR 实现文档

> W50周更：独立复核北京时间12-07至12-13完整创建集合，99个本人PR，98 merged / 0 open / 1 closed；状态与规模未变。实现页对照main `87934284a4e4`，保留各PR原始范围与后续演进。

| PR | 状态 | 标题 | 实现文档 |
|---|---|---|---|
| [#19313](https://github.com/QwenLM/qwen-code/pull/19313) | merged | fix(managed-agent): keep default Hosted delivery in id order and count undriven recovered Turns | [pr-19313.md](pr-19313.md) |
| [#19314](https://github.com/QwenLM/qwen-code/pull/19314) | merged | perf(cli): coalesce streamed Hosted text into fewer journal commits | [pr-19314.md](pr-19314.md) |
| [#19316](https://github.com/QwenLM/qwen-code/pull/19316) | merged | perf(core): read a persisted Hosted definition once for the commits that close over it | [pr-19316.md](pr-19316.md) |
| [#19320](https://github.com/QwenLM/qwen-code/pull/19320) | merged | perf(managed-agent): read inline Session resources without a read lease | [pr-19320.md](pr-19320.md) |
| [#19324](https://github.com/QwenLM/qwen-code/pull/19324) | merged | perf(managed-agent): commit a journal transaction with fewer statements | [pr-19324.md](pr-19324.md) |
| [#19328](https://github.com/QwenLM/qwen-code/pull/19328) | merged | perf(managed-agent): read the Turn once per Hosted event ingest push | [pr-19328.md](pr-19328.md) |
| [#19355](https://github.com/QwenLM/qwen-code/pull/19355) | merged | fix(managed-agent): end a delivered Hosted request at its stored deadline | [pr-19355.md](pr-19355.md) |
| [#19367](https://github.com/QwenLM/qwen-code/pull/19367) | merged | fix(cli): poll again at once after a new placement-only Hosted claim | [pr-19367.md](pr-19367.md) |
| [#19385](https://github.com/QwenLM/qwen-code/pull/19385) | merged | fix(managed-agent): close open Hosted requests once their holder loses ownership | [pr-19385.md](pr-19385.md) |
| [#19391](https://github.com/QwenLM/qwen-code/pull/19391) | merged | feat(managed-agent): align /acp with standard Daemon ACP capabilities (P0) | [pr-19391.md](pr-19391.md) |
| [#19393](https://github.com/QwenLM/qwen-code/pull/19393) | merged | fix(managed-agent): chunk Hosted Hook inputs above 60 KiB within the 8 MiB budget | [pr-19393.md](pr-19393.md) |
| [#19396](https://github.com/QwenLM/qwen-code/pull/19396) | merged | feat(managed-agent): align /acp transport, errors, session/permission, usage, and WebSocket (P1) | [pr-19396.md](pr-19396.md) |
| [#19397](https://github.com/QwenLM/qwen-code/pull/19397) | merged | test(managed-agent): add MySQL 8.4 Hosted cleanup retention replay and schema rollback acceptance | [pr-19397.md](pr-19397.md) |
| [#19405](https://github.com/QwenLM/qwen-code/pull/19405) | merged | perf(managed-agent): batch Hosted work-poll body and workspace reads | [pr-19405.md](pr-19405.md) |
| [#19409](https://github.com/QwenLM/qwen-code/pull/19409) | merged | feat(managed-agent): remove Runtime Broker retention toggle after acceptance | [pr-19409.md](pr-19409.md) |
| [#19439](https://github.com/QwenLM/qwen-code/pull/19439) | merged | fix(managed-agent): keep concurrent Harness replies from deadlocking on MySQL | [pr-19439.md](pr-19439.md) |
| [#19478](https://github.com/QwenLM/qwen-code/pull/19478) | merged | perf(managed-agent): record a Hosted event push in one write | [pr-19478.md](pr-19478.md) |
| [#19480](https://github.com/QwenLM/qwen-code/pull/19480) | merged | fix(managed-agent): harden /acp SDK wire interop and P1 follow-ups | [pr-19480.md](pr-19480.md) |
| [#19493](https://github.com/QwenLM/qwen-code/pull/19493) | merged | feat(serve): time Hosted Turns up to the first model event in debug mode | [pr-19493.md](pr-19493.md) |
| [#19497](https://github.com/QwenLM/qwen-code/pull/19497) | merged | perf(managed-agent): check the Turn lease in the event ingest Turn read | [pr-19497.md](pr-19497.md) |
| [#19502](https://github.com/QwenLM/qwen-code/pull/19502) | merged | perf(managed-agent): authenticate a Hosted event push with one query | [pr-19502.md](pr-19502.md) |
| [#19522](https://github.com/QwenLM/qwen-code/pull/19522) | merged | fix(managed-agent): release external Shell capture channels that settle as not_started | [pr-19522.md](pr-19522.md) |
| [#19527](https://github.com/QwenLM/qwen-code/pull/19527) | merged | fix(core): prevent unsupported detected encodings from crashing Shell exit previews | [pr-19527.md](pr-19527.md) |
| [#19538](https://github.com/QwenLM/qwen-code/pull/19538) | merged | fix(managed-agent): avoid repeat extension prepare before activation | [pr-19538.md](pr-19538.md) |
| [#19542](https://github.com/QwenLM/qwen-code/pull/19542) | merged | perf(managed-agent): reduce external Shell RTTs and preserve container HOME | [pr-19542.md](pr-19542.md) |
| [#19543](https://github.com/QwenLM/qwen-code/pull/19543) | merged | feat(managed-agent): add core _qwen/* session extensions and _meta.qwen.methods on /acp (P2-a) | [pr-19543.md](pr-19543.md) |
| [#19559](https://github.com/QwenLM/qwen-code/pull/19559) | merged | feat(managed-agent): add OpenTelemetry distributed tracing integration (Phase 1) | [pr-19559.md](pr-19559.md) |
| [#19563](https://github.com/QwenLM/qwen-code/pull/19563) | merged | fix(serve): keep the Harness directory out of Hosted Turns | [pr-19563.md](pr-19563.md) |
| [#19574](https://github.com/QwenLM/qwen-code/pull/19574) | merged | test(managed-agent): accept a retryable first push in the crash driver | [pr-19574.md](pr-19574.md) |
| [#19581](https://github.com/QwenLM/qwen-code/pull/19581) | merged | fix(managed-agent): keep cold-open slots for Hosted Turns still waiting | [pr-19581.md](pr-19581.md) |
| [#19635](https://github.com/QwenLM/qwen-code/pull/19635) | merged | perf(managed-agent): start a Hosted Turn with fewer Session Store round trips | [pr-19635.md](pr-19635.md) |
| [#19640](https://github.com/QwenLM/qwen-code/pull/19640) | merged | perf(managed-agent): read a Hosted Session's journal in fewer pages on cold open | [pr-19640.md](pr-19640.md) |
| [#19647](https://github.com/QwenLM/qwen-code/pull/19647) | closed | fix(managed-agent): version the external publication protocol and refuse mixed pairs at placement | [pr-19647.md](pr-19647.md) |
| [#19669](https://github.com/QwenLM/qwen-code/pull/19669) | merged | feat(managed-agent): name the worker release in external provision requests | [pr-19669.md](pr-19669.md) |
| [#19677](https://github.com/QwenLM/qwen-code/pull/19677) | merged | ci: Add hz17 and hz18 to Runner CLI updates | [pr-19677.md](pr-19677.md) |
| [#19678](https://github.com/QwenLM/qwen-code/pull/19678) | merged | feat(serve): split Hosted cold-open timing into stages in debug mode | [pr-19678.md](pr-19678.md) |
| [#19685](https://github.com/QwenLM/qwen-code/pull/19685) | merged | perf(core): read a reopened Session's execution diagnostics ahead of replay | [pr-19685.md](pr-19685.md) |
| [#19688](https://github.com/QwenLM/qwen-code/pull/19688) | merged | perf(core): scan a restored Hosted journal without parsing it again | [pr-19688.md](pr-19688.md) |
| [#19709](https://github.com/QwenLM/qwen-code/pull/19709) | merged | fix(managed-agent): record hosted interaction I/O attributes and stitch inbound traceparent | [pr-19709.md](pr-19709.md) |
| [#19729](https://github.com/QwenLM/qwen-code/pull/19729) | merged | perf(core): validate Hosted journal records with less CPU | [pr-19729.md](pr-19729.md) |
| [#19731](https://github.com/QwenLM/qwen-code/pull/19731) | merged | feat(managed-agent): trace automation, channel, side-query, relay and child Git work | [pr-19731.md](pr-19731.md) |
| [#19735](https://github.com/QwenLM/qwen-code/pull/19735) | merged | docs(design): judge text-coalescing latency at the highest matched rate | [pr-19735.md](pr-19735.md) |
| [#19736](https://github.com/QwenLM/qwen-code/pull/19736) | merged | fix(managed-agent): keep a failed trace lookup from deferring wake recovery | [pr-19736.md](pr-19736.md) |
| [#19737](https://github.com/QwenLM/qwen-code/pull/19737) | merged | feat(managed-agent): support caller-supplied session IDs on creation | [pr-19737.md](pr-19737.md) |
| [#19772](https://github.com/QwenLM/qwen-code/pull/19772) | merged | perf(core): cheaper id control-character check and a single-decode restore design | [pr-19772.md](pr-19772.md) |
| [#19776](https://github.com/QwenLM/qwen-code/pull/19776) | merged | feat(managed-agent): trace Broker observation pulls back to their tool call | [pr-19776.md](pr-19776.md) |
| [#19783](https://github.com/QwenLM/qwen-code/pull/19783) | merged | perf(managed-agent): index a Session's Turns by creation and its messages by Turn | [pr-19783.md](pr-19783.md) |
| [#19790](https://github.com/QwenLM/qwen-code/pull/19790) | merged | perf(managed-agent): authorize with one lock on the Session row | [pr-19790.md](pr-19790.md) |
| [#19791](https://github.com/QwenLM/qwen-code/pull/19791) | merged | feat(managed-agent): trace Broker attest, adopt, drain and parked MCP reclamation | [pr-19791.md](pr-19791.md) |
| [#19792](https://github.com/QwenLM/qwen-code/pull/19792) | merged | perf(managed-agent): read a commit's resource rows once | [pr-19792.md](pr-19792.md) |
| [#19795](https://github.com/QwenLM/qwen-code/pull/19795) | merged | perf(cli): skip empty initial event-ingest push on start | [pr-19795.md](pr-19795.md) |
| [#19798](https://github.com/QwenLM/qwen-code/pull/19798) | merged | perf(managed-agent): answer an empty user-message claim at once | [pr-19798.md](pr-19798.md) |
| [#19807](https://github.com/QwenLM/qwen-code/pull/19807) | merged | feat(managed-agent): trace publication upload, verification, artifact reads and package preparation | [pr-19807.md](pr-19807.md) |
| [#19817](https://github.com/QwenLM/qwen-code/pull/19817) | merged | perf(managed-agent): cut lock contention between event ingest and message materialization | [pr-19817.md](pr-19817.md) |
| [#19821](https://github.com/QwenLM/qwen-code/pull/19821) | merged | perf(core): keep the journal JSON walk free of named closures | [pr-19821.md](pr-19821.md) |
| [#19835](https://github.com/QwenLM/qwen-code/pull/19835) | merged | feat(managed-agent): trace RocketMQ event transport publish and consume | [pr-19835.md](pr-19835.md) |
| [#19841](https://github.com/QwenLM/qwen-code/pull/19841) | merged | fix(managed-agent): address Phase 1/2 trace accuracy, validation, and review follow-ups | [pr-19841.md](pr-19841.md) |
| [#19888](https://github.com/QwenLM/qwen-code/pull/19888) | merged | perf(core): decode each Hosted journal record once | [pr-19888.md](pr-19888.md) |
| [#19894](https://github.com/QwenLM/qwen-code/pull/19894) | merged | test(managed-agent): queue a message before checking the claim's Turn plan | [pr-19894.md](pr-19894.md) |
| [#19896](https://github.com/QwenLM/qwen-code/pull/19896) | merged | fix(managed-agent): address Java OpenTelemetry review follow-ups | [pr-19896.md](pr-19896.md) |
| [#19901](https://github.com/QwenLM/qwen-code/pull/19901) | merged | perf(managed-agent): trim duplicate session, head, and stream row locks | [pr-19901.md](pr-19901.md) |
| [#19902](https://github.com/QwenLM/qwen-code/pull/19902) | merged | fix(cli): address Hosted Harness OpenTelemetry review follow-ups | [pr-19902.md](pr-19902.md) |
| [#19917](https://github.com/QwenLM/qwen-code/pull/19917) | merged | feat(managed-agent): pin Hosted Workspace and user instructions from the Managed store | [pr-19917.md](pr-19917.md) |
| [#19926](https://github.com/QwenLM/qwen-code/pull/19926) | merged | perf(managed-agent): run read-only ordinary authorization in one lock-free query | [pr-19926.md](pr-19926.md) |
| [#19929](https://github.com/QwenLM/qwen-code/pull/19929) | merged | docs(design): record the Hosted single-decode cloud retest and correct the worker note | [pr-19929.md](pr-19929.md) |
| [#19933](https://github.com/QwenLM/qwen-code/pull/19933) | merged | perf(core): send Hosted Store requests through undici request() | [pr-19933.md](pr-19933.md) |
| [#19949](https://github.com/QwenLM/qwen-code/pull/19949) | merged | perf(core): reuse the authority's parsed bodies when appending to the Hosted Store | [pr-19949.md](pr-19949.md) |
| [#19953](https://github.com/QwenLM/qwen-code/pull/19953) | merged | perf(managed-agent): coalesce message projection writes and trim redundant hot-path queries | [pr-19953.md](pr-19953.md) |
| [#19959](https://github.com/QwenLM/qwen-code/pull/19959) | merged | perf(managed-agent): pace background materialization for continuing text deltas | [pr-19959.md](pr-19959.md) |
| [#19963](https://github.com/QwenLM/qwen-code/pull/19963) | merged | perf(cli): wake Hosted event ingest on first text delta and Turn settlement | [pr-19963.md](pr-19963.md) |
| [#19975](https://github.com/QwenLM/qwen-code/pull/19975) | merged | perf(managed-agent,cli): stream Hosted text deltas ephemerally over event ingest | [pr-19975.md](pr-19975.md) |
| [#20039](https://github.com/QwenLM/qwen-code/pull/20039) | merged | docs(managed-agent): Sync Action parking CI acceptance and rollout tracking | [pr-20039.md](pr-20039.md) |
| [#20042](https://github.com/QwenLM/qwen-code/pull/20042) | merged | docs(design): record the cloud J5 results for the Hosted Store transport and parsed append | [pr-20042.md](pr-20042.md) |
| [#20047](https://github.com/QwenLM/qwen-code/pull/20047) | merged | perf(managed-agent): answer empty user-message claims without a transaction | [pr-20047.md](pr-20047.md) |
| [#20048](https://github.com/QwenLM/qwen-code/pull/20048) | merged | feat(managed-agent): add Action parking observability and reopen latency split | [pr-20048.md](pr-20048.md) |
| [#20050](https://github.com/QwenLM/qwen-code/pull/20050) | merged | fix(sdk-python): harden validation, pipe draining, and query lifecycle | [pr-20050.md](pr-20050.md) |
| [#20052](https://github.com/QwenLM/qwen-code/pull/20052) | merged | fix(managed-agent): soft-degrade EventTransport startup on unreachable broker | [pr-20052.md](pr-20052.md) |
| [#20053](https://github.com/QwenLM/qwen-code/pull/20053) | merged | perf(managed-agent): insert a journal commit's resource refs in one statement | [pr-20053.md](pr-20053.md) |
| [#20067](https://github.com/QwenLM/qwen-code/pull/20067) | merged | feat(managed-agent): add RocketMQ EventTransport client config and Helm integration | [pr-20067.md](pr-20067.md) |
| [#20069](https://github.com/QwenLM/qwen-code/pull/20069) | merged | feat(telemetry): correlate tool spans with prompt IDs and structured metadata | [pr-20069.md](pr-20069.md) |
| [#20072](https://github.com/QwenLM/qwen-code/pull/20072) | merged | perf(managed-agent): renew a Hosted activation with one head write | [pr-20072.md](pr-20072.md) |
| [#20097](https://github.com/QwenLM/qwen-code/pull/20097) | merged | feat(managed-agent): add OTLP metrics export and operational meters | [pr-20097.md](pr-20097.md) |
| [#20126](https://github.com/QwenLM/qwen-code/pull/20126) | merged | feat(managed-agent): Add independent Action parking idle delay | [pr-20126.md](pr-20126.md) |
| [#20180](https://github.com/QwenLM/qwen-code/pull/20180) | merged | feat(telemetry): expose display-safe failure reason on model attempt traces | [pr-20180.md](pr-20180.md) |
| [#20202](https://github.com/QwenLM/qwen-code/pull/20202) | merged | fix(managed-agent): insert Runtime Sessions first to avoid gap-lock deadlocks | [pr-20202.md](pr-20202.md) |
| [#20206](https://github.com/QwenLM/qwen-code/pull/20206) | merged | perf(managed-agent): wake only the holder's poll when a request is queued | [pr-20206.md](pr-20206.md) |
| [#20208](https://github.com/QwenLM/qwen-code/pull/20208) | merged | feat(managed-agent): add async /acp control completion, side-queries, shell, and file extensions (P2-b) | [pr-20208.md](pr-20208.md) |
| [#20223](https://github.com/QwenLM/qwen-code/pull/20223) | merged | perf(managed-agent): stop scheduled attachment heartbeats over the holder channel | [pr-20223.md](pr-20223.md) |
| [#20230](https://github.com/QwenLM/qwen-code/pull/20230) | merged | perf(core): stop per-chunk abort-listener churn and closure naming in the model stream | [pr-20230.md](pr-20230.md) |
| [#20231](https://github.com/QwenLM/qwen-code/pull/20231) | merged | feat(managed-agent): read saved details for every recorded tool call | [pr-20231.md](pr-20231.md) |
| [#20233](https://github.com/QwenLM/qwen-code/pull/20233) | merged | feat(managed-agent): add browser /acp WS ticket auth, local-files Client-MCP multiplexing, and session _qwen/notify (P2-c) | [pr-20233.md](pr-20233.md) |
| [#20268](https://github.com/QwenLM/qwen-code/pull/20268) | merged | test(managed-agent): pin the remaining tool-details read branches and bound the input size check | [pr-20268.md](pr-20268.md) |
| [#20274](https://github.com/QwenLM/qwen-code/pull/20274) | merged | docs(managed-agent): design boot-bounded writer leases for pull Harness | [pr-20274.md](pr-20274.md) |
| [#20276](https://github.com/QwenLM/qwen-code/pull/20276) | merged | perf(managed-agent): trim idle background scanner round-trips | [pr-20276.md](pr-20276.md) |
| [#20283](https://github.com/QwenLM/qwen-code/pull/20283) | merged | docs(managed-agent): make boot lapses re-acquire in the boot lease design | [pr-20283.md](pr-20283.md) |
| [#20285](https://github.com/QwenLM/qwen-code/pull/20285) | merged | refactor(managed-agent): drop the ignored clock argument of findDeliverableOperations | [pr-20285.md](pr-20285.md) |
| [#20303](https://github.com/QwenLM/qwen-code/pull/20303) | merged | docs(managed-agent): fold the amendment review into the boot lease design | [pr-20303.md](pr-20303.md) |
| [#20306](https://github.com/QwenLM/qwen-code/pull/20306) | merged | perf(managed-agent): wake the message materializer on local commits | [pr-20306.md](pr-20306.md) |
| [#20315](https://github.com/QwenLM/qwen-code/pull/20315) | merged | perf(core): skip the per-chunk telemetry context entry when telemetry is off | [pr-20315.md](pr-20315.md) |

_按个人 PR 口径更新于 2026-12-14_
