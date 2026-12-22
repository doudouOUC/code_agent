# 2026-12-21 ~ 2026-12-27 PR 实现文档

| PR | 状态 | 标题 | 实现文档 |
|---|---|---|---|
| [#21693](https://github.com/QwenLM/qwen-code/pull/21693) | merged | perf(managed-agent): issue fewer statements per journal commit | [pr-21693.md](pr-21693.md) |
| [#21694](https://github.com/QwenLM/qwen-code/pull/21694) | merged | perf(managed-agent): skip active Turn reads the attachment gate cannot use | [pr-21694.md](pr-21694.md) |
| [#21696](https://github.com/QwenLM/qwen-code/pull/21696) | merged | perf(managed-agent): re-acquire established writers without the tenant guards | [pr-21696.md](pr-21696.md) |
| [#21702](https://github.com/QwenLM/qwen-code/pull/21702) | merged | perf(managed-agent): drop two reads from public Turn admission | [pr-21702.md](pr-21702.md) |
| [#21724](https://github.com/QwenLM/qwen-code/pull/21724) | merged | fix(cli): hold an async Hook's running answer until its process owner starts | [pr-21724.md](pr-21724.md) |
| [#21731](https://github.com/QwenLM/qwen-code/pull/21731) | merged | perf(managed-agent): drop a worktree read and a stream read from Turn dispatch | [pr-21731.md](pr-21731.md) |
| [#21737](https://github.com/QwenLM/qwen-code/pull/21737) | merged | fix(managed-agent): validate commit credentials before transaction and align commit tests | [pr-21737.md](pr-21737.md) |
| [#21738](https://github.com/QwenLM/qwen-code/pull/21738) | merged | feat(managed-agent): let older builds start on compatible newer schemas | [pr-21738.md](pr-21738.md) |
| [#21739](https://github.com/QwenLM/qwen-code/pull/21739) | merged | feat(managed-agent): allow disabling Turn and Tool phase timing persistence independently of OpenTelemetry | [pr-21739.md](pr-21739.md) |
| [#21748](https://github.com/QwenLM/qwen-code/pull/21748) | merged | perf(managed-agent): send adjacent Hosted journal commits in one Store transaction | [pr-21748.md](pr-21748.md) |
| [#21764](https://github.com/QwenLM/qwen-code/pull/21764) | merged | test(managed-agent): avoid Windows timer rounding in coordination scheduler race jitter | [pr-21764.md](pr-21764.md) |
| [#21800](https://github.com/QwenLM/qwen-code/pull/21800) | merged | perf(managed-agent): support OSS object storage for projected message bodies and session GC | [pr-21800.md](pr-21800.md) |
| [#21806](https://github.com/QwenLM/qwen-code/pull/21806) | merged | fix(managed-agent): keep activation renewal from racing Hosted commit batches | [pr-21806.md](pr-21806.md) |
| [#21841](https://github.com/QwenLM/qwen-code/pull/21841) | merged | feat(managed-agent): add multipart upload and object size support to object store | [pr-21841.md](pr-21841.md) |
| [#21858](https://github.com/QwenLM/qwen-code/pull/21858) | merged | fix(managed-agent): stop holding checkpoint-followed tool results and fix batch surface probe | [pr-21858.md](pr-21858.md) |
| [#21872](https://github.com/QwenLM/qwen-code/pull/21872) | closed | feat(managed-agent): add read-only queued user message receipt lookup | [pr-21872.md](pr-21872.md) |
| [#21873](https://github.com/QwenLM/qwen-code/pull/21873) | merged | feat(managed-agent): look up queued user message consumption by message ID | [pr-21873.md](pr-21873.md) |
| [#21875](https://github.com/QwenLM/qwen-code/pull/21875) | merged | feat(managed-agent): allow approval mode changes for published Agents on external tool profiles | [pr-21875.md](pr-21875.md) |
| [#21876](https://github.com/QwenLM/qwen-code/pull/21876) | merged | feat(managed-agent): support per-session reasoning effort through Hosted Harness | [pr-21876.md](pr-21876.md) |
| [#21888](https://github.com/QwenLM/qwen-code/pull/21888) | merged | perf(managed-agent): lead the resource-reference index with the Session | [pr-21888.md](pr-21888.md) |
| [#21891](https://github.com/QwenLM/qwen-code/pull/21891) | merged | feat(managed-agent): support up to 64 explicit allow rules within the existing permission budget | [pr-21891.md](pr-21891.md) |
| [#21897](https://github.com/QwenLM/qwen-code/pull/21897) | merged | test(managed-agent): follow the latest schema version in the embedding starter host | [pr-21897.md](pr-21897.md) |
| [#21899](https://github.com/QwenLM/qwen-code/pull/21899) | merged | perf(managed-agent): drop 23 unused managed-schema indexes | [pr-21899.md](pr-21899.md) |
| [#21904](https://github.com/QwenLM/qwen-code/pull/21904) | merged | fix(managed-agent): stop settling held commits as the commit behind them | [pr-21904.md](pr-21904.md) |
| [#21912](https://github.com/QwenLM/qwen-code/pull/21912) | merged | perf(managed-agent): create resource and public ids in time order | [pr-21912.md](pr-21912.md) |
| [#21913](https://github.com/QwenLM/qwen-code/pull/21913) | merged | perf(managed-agent): read waited holder items with per-tenant IN lists | [pr-21913.md](pr-21913.md) |
| [#21935](https://github.com/QwenLM/qwen-code/pull/21935) | merged | perf(core,cli): trim Hosted Turn costs that grow with Session history | [pr-21935.md](pr-21935.md) |
| [#21937](https://github.com/QwenLM/qwen-code/pull/21937) | merged | perf(serve): commit a Hosted Turn's input record with its first model attempt | [pr-21937.md](pr-21937.md) |
| [#21971](https://github.com/QwenLM/qwen-code/pull/21971) | merged | test(managed-agent): align retention schema assertions with the V9 index drop | [pr-21971.md](pr-21971.md) |

_按个人 PR 口径更新于 2026-12-23_
