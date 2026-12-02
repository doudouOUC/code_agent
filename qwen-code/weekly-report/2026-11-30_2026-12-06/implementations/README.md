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
| [#18948](https://github.com/QwenLM/qwen-code/pull/18948) | open | feat(managed-agent): Unify Hosted Harness on pull scheduling and remove push mode (P6.1-P6.3) | [pr-18948.md](pr-18948.md) |
| [#18953](https://github.com/QwenLM/qwen-code/pull/18953) | merged | fix(managed-agent): Run Turn dispatch leases on database time | [pr-18953.md](pr-18953.md) |
| [#18955](https://github.com/QwenLM/qwen-code/pull/18955) | open | feat(managed-agent): Make ACP v1 stateless across replicas and harden P0 | [pr-18955.md](pr-18955.md) |
| [#18972](https://github.com/QwenLM/qwen-code/pull/18972) | merged | fix(managed-agent): Release external Runtime placement slots on binding retirement | [pr-18972.md](pr-18972.md) |
| [#18979](https://github.com/QwenLM/qwen-code/pull/18979) | open | perf(managed-agent): Reduce resident memory in Managed Session authority | [pr-18979.md](pr-18979.md) |
| [#18981](https://github.com/QwenLM/qwen-code/pull/18981) | open | fix(managed-agent): Adopt all external Runtime bindings across Broker replicas | [pr-18981.md](pr-18981.md) |
| [#18994](https://github.com/QwenLM/qwen-code/pull/18994) | merged | fix(managed-agent): Allow lifecycle v2 neverInitialized on zero-activity dedicated bindings | [pr-18994.md](pr-18994.md) |

_按个人 PR 口径更新于 2026-12-03_
