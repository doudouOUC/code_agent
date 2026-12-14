# 2026-12-14 ~ 2026-12-20 PR 实现文档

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
| [#20544](https://github.com/QwenLM/qwen-code/pull/20544) | open | fix(managed-agent): harden end-to-end OpenTelemetry tracing and correlation | [pr-20544.md](pr-20544.md) |
| [#20554](https://github.com/QwenLM/qwen-code/pull/20554) | open | feat(managed-agent): add phase timings to Worker and Harness traces | [pr-20554.md](pr-20554.md) |
| [#20567](https://github.com/QwenLM/qwen-code/pull/20567) | open | perf(core): compute restored Hosted commit digests with less CPU | [pr-20567.md](pr-20567.md) |
| [#20569](https://github.com/QwenLM/qwen-code/pull/20569) | open | fix(managed-agent): answer an undelivered automation operation as retryable | [pr-20569.md](pr-20569.md) |

_按个人 PR 口径更新于 2026-12-15_
