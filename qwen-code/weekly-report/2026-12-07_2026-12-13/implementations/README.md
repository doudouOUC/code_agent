# 2026-12-07 ~ 2026-12-13 PR 实现文档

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
| [#19396](https://github.com/QwenLM/qwen-code/pull/19396) | open | feat(managed-agent): align /acp transport, errors, session/permission, usage, and WebSocket (P1) | [pr-19396.md](pr-19396.md) |
| [#19397](https://github.com/QwenLM/qwen-code/pull/19397) | merged | test(managed-agent): add MySQL 8.4 Hosted cleanup retention replay and schema rollback acceptance | [pr-19397.md](pr-19397.md) |
| [#19405](https://github.com/QwenLM/qwen-code/pull/19405) | merged | perf(managed-agent): batch Hosted work-poll body and workspace reads | [pr-19405.md](pr-19405.md) |
| [#19409](https://github.com/QwenLM/qwen-code/pull/19409) | open | feat(managed-agent): remove Runtime Broker retention toggle after acceptance | [pr-19409.md](pr-19409.md) |

_按个人 PR 口径更新于 2026-12-08_
