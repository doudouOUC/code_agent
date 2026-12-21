# 2026-12-14 ~ 2026-12-20 PR 实现文档

> W51独立周更核验（2026-12-21）：完整北京时间12-14至12-20创建集合79个本人PR，77 merged / 2 open / 0 closed；对照main `a4ec243455c6`。各PR原始范围、固定head、状态与规模保持独立记录。

| PR | 状态 | 标题 | 实现文档 |
|---|---|---|---|
| [#20386](https://github.com/QwenLM/qwen-code/pull/20386) | merged | feat(web-shell): load saved details for every Managed tool card | [pr-20386.md](pr-20386.md) |
| [#20387](https://github.com/QwenLM/qwen-code/pull/20387) | merged | fix(managed-agent): shard EventTransport wake-bootstrap LiteTopic | [pr-20387.md](pr-20387.md) |
| [#20388](https://github.com/QwenLM/qwen-code/pull/20388) | merged | fix(managed-agent): add bounded producer retry buffer for EventTransport | [pr-20388.md](pr-20388.md) |
| [#20390](https://github.com/QwenLM/qwen-code/pull/20390) | merged | perf(core): add exact fast paths to the trailing thinking-tag filter | [pr-20390.md](pr-20390.md) |
| [#20392](https://github.com/QwenLM/qwen-code/pull/20392) | merged | feat(managed-agent): judge Session head liveness through a boot-aware helper | [pr-20392.md](pr-20392.md) |
| [#20393](https://github.com/QwenLM/qwen-code/pull/20393) | merged | feat(managed-agent): align CLI gateway WS proxy, TS SDK, and WebShell /acp client (P2-c-web) | [pr-20393.md](pr-20393.md) |
| [#20423](https://github.com/QwenLM/qwen-code/pull/20423) | merged | perf(core): check restored Hosted journal records with less CPU | [pr-20423.md](pr-20423.md) |
| [#20467](https://github.com/QwenLM/qwen-code/pull/20467) | merged | feat(managed-agent): honor extension skillStates defaults | [pr-20467.md](pr-20467.md) |
| [#20471](https://github.com/QwenLM/qwen-code/pull/20471) | merged | feat(managed-agent): renew boot leases from the work poll and bound writers by them | [pr-20471.md](pr-20471.md) |
| [#20477](https://github.com/QwenLM/qwen-code/pull/20477) | merged | perf(core): stop calling Object.defineProperty on every streamed chunk | [pr-20477.md](pr-20477.md) |
| [#20479](https://github.com/QwenLM/qwen-code/pull/20479) | merged | feat(serve,core): take boot-bounded writer leases on the Hosted Harness | [pr-20479.md](pr-20479.md) |
| [#20485](https://github.com/QwenLM/qwen-code/pull/20485) | merged | perf(core): skip the UTF-8 and NFC round trips for ASCII Hosted stable IDs | [pr-20485.md](pr-20485.md) |
| [#20486](https://github.com/QwenLM/qwen-code/pull/20486) | merged | fix(web-shell): reuse cached Managed tool details when reopening a card | [pr-20486.md](pr-20486.md) |
| [#20490](https://github.com/QwenLM/qwen-code/pull/20490) | merged | fix(managed-agent): harden EventTransport scheduler concurrency, Helm shard validation, and docs | [pr-20490.md](pr-20490.md) |
| [#20491](https://github.com/QwenLM/qwen-code/pull/20491) | merged | test(managed-agent): pause the convoy case on the boot-aware head lock | [pr-20491.md](pr-20491.md) |
| [#20492](https://github.com/QwenLM/qwen-code/pull/20492) | merged | chore(core): note why the functionCalls class field needs define semantics | [pr-20492.md](pr-20492.md) |
| [#20514](https://github.com/QwenLM/qwen-code/pull/20514) | merged | fix(serve): evict superseded placement residents after boot-lease outage | [pr-20514.md](pr-20514.md) |
| [#20535](https://github.com/QwenLM/qwen-code/pull/20535) | merged | ci: reduce redundant PR jobs and Managed Agent test setup | [pr-20535.md](pr-20535.md) |
| [#20536](https://github.com/QwenLM/qwen-code/pull/20536) | merged | feat(web-shell): enable Managed ACP auto-WS, local-files Client-MCP wiring, and #20393 follow-ups | [pr-20536.md](pr-20536.md) |
| [#20544](https://github.com/QwenLM/qwen-code/pull/20544) | merged | fix(managed-agent): harden end-to-end OpenTelemetry tracing and correlation | [pr-20544.md](pr-20544.md) |
| [#20554](https://github.com/QwenLM/qwen-code/pull/20554) | merged | feat(managed-agent): add phase timings to Worker and Harness traces | [pr-20554.md](pr-20554.md) |
| [#20567](https://github.com/QwenLM/qwen-code/pull/20567) | merged | perf(core): compute restored Hosted commit digests with less CPU | [pr-20567.md](pr-20567.md) |
| [#20569](https://github.com/QwenLM/qwen-code/pull/20569) | merged | fix(managed-agent): answer an undelivered automation operation as retryable | [pr-20569.md](pr-20569.md) |
| [#20578](https://github.com/QwenLM/qwen-code/pull/20578) | merged | fix(managed-agent): reserve Harness claims only on fresh polls | [pr-20578.md](pr-20578.md) |
| [#20580](https://github.com/QwenLM/qwen-code/pull/20580) | merged | perf(core): arm the stream timeout timers once per stream instead of once per chunk | [pr-20580.md](pr-20580.md) |
| [#20582](https://github.com/QwenLM/qwen-code/pull/20582) | merged | test(managed-agent): pin the boot-lease grant and renewal window deferred from #20471 | [pr-20582.md](pr-20582.md) |
| [#20632](https://github.com/QwenLM/qwen-code/pull/20632) | merged | ci: shorten Web Shell smoke tests and shrink build downloads | [pr-20632.md](pr-20632.md) |
| [#20643](https://github.com/QwenLM/qwen-code/pull/20643) | merged | fix(review): Read GitHub PR author association via REST | [pr-20643.md](pr-20643.md) |
| [#20647](https://github.com/QwenLM/qwen-code/pull/20647) | merged | test(managed-agent): run the boot-lease fault cases in the Hosted fault gates | [pr-20647.md](pr-20647.md) |
| [#20649](https://github.com/QwenLM/qwen-code/pull/20649) | merged | test(cli): reduce core module loading in 21 test files | [pr-20649.md](pr-20649.md) |
| [#20668](https://github.com/QwenLM/qwen-code/pull/20668) | merged | feat(core,managed-agent): restore Hosted Sessions from a recovery image and journal tail | [pr-20668.md](pr-20668.md) |
| [#20669](https://github.com/QwenLM/qwen-code/pull/20669) | merged | docs(managed-agent): refresh module agent instructions and reference docs | [pr-20669.md](pr-20669.md) |
| [#20681](https://github.com/QwenLM/qwen-code/pull/20681) | merged | docs(managed-agent): record boot-lease phase 1 acceptance | [pr-20681.md](pr-20681.md) |
| [#20688](https://github.com/QwenLM/qwen-code/pull/20688) | merged | docs(web-shell): correct the Managed tool details designs after #20386 | [pr-20688.md](pr-20688.md) |
| [#20690](https://github.com/QwenLM/qwen-code/pull/20690) | merged | fix(managed-agent): stream Hosted text when Stop hooks are registered | [pr-20690.md](pr-20690.md) |
| [#20703](https://github.com/QwenLM/qwen-code/pull/20703) | merged | feat(managed-agent): stream Hosted Thought deltas over ephemeral event ingest | [pr-20703.md](pr-20703.md) |
| [#20724](https://github.com/QwenLM/qwen-code/pull/20724) | merged | perf(managed-agent): commit final Hosted output with its assistant message | [pr-20724.md](pr-20724.md) |
| [#20842](https://github.com/QwenLM/qwen-code/pull/20842) | merged | fix(core,managed-agent): bound how long a Hosted seal waits for recovery-image publication | [pr-20842.md](pr-20842.md) |
| [#20844](https://github.com/QwenLM/qwen-code/pull/20844) | merged | test(managed-agent): ignore local context-window probes in Hosted model fixtures | [pr-20844.md](pr-20844.md) |
| [#20854](https://github.com/QwenLM/qwen-code/pull/20854) | merged | docs(managed-agent): design deferring cursor-only event ingest pushes | [pr-20854.md](pr-20854.md) |
| [#20856](https://github.com/QwenLM/qwen-code/pull/20856) | merged | perf(cli): answer an async Hook command once its process owner starts | [pr-20856.md](pr-20856.md) |
| [#20863](https://github.com/QwenLM/qwen-code/pull/20863) | merged | perf(managed-agent): trim pool round trips on the Hosted dispatch path | [pr-20863.md](pr-20863.md) |
| [#20874](https://github.com/QwenLM/qwen-code/pull/20874) | merged | perf(cli): proceed on cgroup membership at once and time Hook stages | [pr-20874.md](pr-20874.md) |
| [#20889](https://github.com/QwenLM/qwen-code/pull/20889) | merged | perf(cli): defer cursor-only Hosted event ingest pushes | [pr-20889.md](pr-20889.md) |
| [#20927](https://github.com/QwenLM/qwen-code/pull/20927) | merged | perf(managed-agent): reduce redundant and read-only FOR UPDATE locks | [pr-20927.md](pr-20927.md) |
| [#20934](https://github.com/QwenLM/qwen-code/pull/20934) | merged | perf(managed-agent): shorten cross-instance poll ticks and add JDBC tracing spans | [pr-20934.md](pr-20934.md) |
| [#20953](https://github.com/QwenLM/qwen-code/pull/20953) | merged | perf(managed-agent): avoid unnecessary transactions and locks in side-query and client-files stores | [pr-20953.md](pr-20953.md) |
| [#20960](https://github.com/QwenLM/qwen-code/pull/20960) | merged | perf(managed-agent): skip Harness recovery probes on ACP Session reads (#20931) | [pr-20960.md](pr-20960.md) |
| [#20967](https://github.com/QwenLM/qwen-code/pull/20967) | merged | perf(managed-agent): drop transactions and repeated reads that only add statements | [pr-20967.md](pr-20967.md) |
| [#21030](https://github.com/QwenLM/qwen-code/pull/21030) | merged | fix(managed-agent): stop re-inserting existing rows when acquiring a writer | [pr-21030.md](pr-21030.md) |
| [#21064](https://github.com/QwenLM/qwen-code/pull/21064) | merged | fix(managed-agent): run tool publication receipt commits at READ COMMITTED | [pr-21064.md](pr-21064.md) |
| [#21069](https://github.com/QwenLM/qwen-code/pull/21069) | merged | fix(managed-agent): let concurrent tool publication admission attempts replay | [pr-21069.md](pr-21069.md) |
| [#21079](https://github.com/QwenLM/qwen-code/pull/21079) | merged | fix(managed-agent): Migrate output capture timestamps | [pr-21079.md](pr-21079.md) |
| [#21081](https://github.com/QwenLM/qwen-code/pull/21081) | merged | perf(managed-agent): ingest Harness event batches without the Session row lock | [pr-21081.md](pr-21081.md) |
| [#21148](https://github.com/QwenLM/qwen-code/pull/21148) | merged | test(core): make the MCP OAuth lock contention peer-token test deterministic | [pr-21148.md](pr-21148.md) |
| [#21160](https://github.com/QwenLM/qwen-code/pull/21160) | merged | refactor(managed-agent): lock tenant guards and Session roots before creating them | [pr-21160.md](pr-21160.md) |
| [#21182](https://github.com/QwenLM/qwen-code/pull/21182) | merged | refactor(managed-agent): move ma_session and ma_tenant_guard to id primary keys | [pr-21182.md](pr-21182.md) |
| [#21245](https://github.com/QwenLM/qwen-code/pull/21245) | merged | perf(managed-agent): skip holder-wait reads the background check already made | [pr-21245.md](pr-21245.md) |
| [#21259](https://github.com/QwenLM/qwen-code/pull/21259) | merged | fix(managed-agent): order ma_tenant_guard unique business key by guard_domain DESC | [pr-21259.md](pr-21259.md) |
| [#21270](https://github.com/QwenLM/qwen-code/pull/21270) | merged | refactor(managed-agent): use ascending guard_domain values to drop DESC index | [pr-21270.md](pr-21270.md) |
| [#21287](https://github.com/QwenLM/qwen-code/pull/21287) | merged | perf(hooks): scope sequential: true to its declaring group | [pr-21287.md](pr-21287.md) |
| [#21306](https://github.com/QwenLM/qwen-code/pull/21306) | merged | fix(managed-agent): Allow missing CHECK constraints during startup validation | [pr-21306.md](pr-21306.md) |
| [#21312](https://github.com/QwenLM/qwen-code/pull/21312) | merged | perf(core): reuse local context-window probe answers across Config builds | [pr-21312.md](pr-21312.md) |
| [#21313](https://github.com/QwenLM/qwen-code/pull/21313) | merged | test(managed-agent): pin REPEATABLE READ for the admission read-view test | [pr-21313.md](pr-21313.md) |
| [#21317](https://github.com/QwenLM/qwen-code/pull/21317) | merged | fix(managed-agent): retry a dropped user-message claim instead of failing the Turn | [pr-21317.md](pr-21317.md) |
| [#21335](https://github.com/QwenLM/qwen-code/pull/21335) | merged | feat(serve): time queued input joining a Hosted Turn in debug mode | [pr-21335.md](pr-21335.md) |
| [#21342](https://github.com/QwenLM/qwen-code/pull/21342) | merged | perf(core,cli): stop building local tools for every Hosted Turn | [pr-21342.md](pr-21342.md) |
| [#21475](https://github.com/QwenLM/qwen-code/pull/21475) | merged | fix(hooks): block UserPromptSubmit when command exits 2 with empty stderr | [pr-21475.md](pr-21475.md) |
| [#21492](https://github.com/QwenLM/qwen-code/pull/21492) | merged | perf(core): format the context date without an Intl formatter | [pr-21492.md](pr-21492.md) |
| [#21504](https://github.com/QwenLM/qwen-code/pull/21504) | merged | perf(core): stop copying model statistics that are only checked | [pr-21504.md](pr-21504.md) |
| [#21505](https://github.com/QwenLM/qwen-code/pull/21505) | merged | fix(serve): settle inflated manual hosted compression as noop | [pr-21505.md](pr-21505.md) |
| [#21507](https://github.com/QwenLM/qwen-code/pull/21507) | merged | perf(core): skip repeated checks when the authority digests a commit | [pr-21507.md](pr-21507.md) |
| [#21508](https://github.com/QwenLM/qwen-code/pull/21508) | merged | perf(managed-agent): write Turn phase timings with one conditional UPDATE | [pr-21508.md](pr-21508.md) |
| [#21516](https://github.com/QwenLM/qwen-code/pull/21516) | merged | perf(serve): drop two Store calls when queued input joins a Hosted Turn | [pr-21516.md](pr-21516.md) |
| [#21530](https://github.com/QwenLM/qwen-code/pull/21530) | merged | docs(design): add cloud managed agent native JSONL session import design | [pr-21530.md](pr-21530.md) |
| [#21544](https://github.com/QwenLM/qwen-code/pull/21544) | merged | fix(core): keep cached Hosted resources out of the shared Buffer pool | [pr-21544.md](pr-21544.md) |
| [#21545](https://github.com/QwenLM/qwen-code/pull/21545) | merged | perf(core,serve): skip pre-compaction message reads in managed model history projection | [pr-21545.md](pr-21545.md) |
| [#21562](https://github.com/QwenLM/qwen-code/pull/21562) | open | perf(managed-agent): reduce session/load latency and repeated reads during active streaming | [pr-21562.md](pr-21562.md) |
| [#21563](https://github.com/QwenLM/qwen-code/pull/21563) | open | perf(managed-agent): externalize oversized managed messages directly to OSS | [pr-21563.md](pr-21563.md) |

_按个人 PR 口径更新于 2026-12-21_
