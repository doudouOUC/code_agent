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
| [#21991](https://github.com/QwenLM/qwen-code/pull/21991) | merged | feat(managed-agent): take turns between tenants for cold Session claims | [pr-21991.md](pr-21991.md) |
| [#21999](https://github.com/QwenLM/qwen-code/pull/21999) | merged | perf(cli): remember a missing package manifest lookup | [pr-21999.md](pr-21999.md) |
| [#22001](https://github.com/QwenLM/qwen-code/pull/22001) | merged | perf(core,serve): stop copying the prepared model request before saving it | [pr-22001.md](pr-22001.md) |
| [#22003](https://github.com/QwenLM/qwen-code/pull/22003) | open | feat(core): add streaming JSONL session import engine for managed runtime | [pr-22003.md](pr-22003.md) |
| [#22010](https://github.com/QwenLM/qwen-code/pull/22010) | merged | feat(managed-agent): take turns between tenants for queued user messages | [pr-22010.md](pr-22010.md) |
| [#22011](https://github.com/QwenLM/qwen-code/pull/22011) | merged | perf(serve): refresh long Hosted answers less often after two seconds | [pr-22011.md](pr-22011.md) |
| [#22017](https://github.com/QwenLM/qwen-code/pull/22017) | merged | fix(managed-agent): keep a live lease when one renewal fails | [pr-22017.md](pr-22017.md) |
| [#22018](https://github.com/QwenLM/qwen-code/pull/22018) | merged | perf(core): stop re-checking parsed events on every history projection | [pr-22018.md](pr-22018.md) |
| [#22027](https://github.com/QwenLM/qwen-code/pull/22027) | merged | perf(serve): stop re-reading finished cleanup records on every tool Turn | [pr-22027.md](pr-22027.md) |
| [#22044](https://github.com/QwenLM/qwen-code/pull/22044) | merged | fix(managed-agent): judge background claims by the database clock | [pr-22044.md](pr-22044.md) |
| [#22047](https://github.com/QwenLM/qwen-code/pull/22047) | merged | fix(managed-agent): free cold-open slots held by ended Turns and finished opens | [pr-22047.md](pr-22047.md) |
| [#22053](https://github.com/QwenLM/qwen-code/pull/22053) | merged | perf(core,serve): stop copying the Hosted history for read-only checks | [pr-22053.md](pr-22053.md) |
| [#22063](https://github.com/QwenLM/qwen-code/pull/22063) | merged | perf(serve): read dense Hosted model streams in batches | [pr-22063.md](pr-22063.md) |
| [#22069](https://github.com/QwenLM/qwen-code/pull/22069) | merged | perf(core): halve the per-Session resource cache and make it configurable | [pr-22069.md](pr-22069.md) |
| [#22072](https://github.com/QwenLM/qwen-code/pull/22072) | merged | fix(managed-agent): find claim candidates' heads by their unique key | [pr-22072.md](pr-22072.md) |
| [#22074](https://github.com/QwenLM/qwen-code/pull/22074) | merged | perf(managed-agent): work relay rows of different Sessions in parallel | [pr-22074.md](pr-22074.md) |
| [#22089](https://github.com/QwenLM/qwen-code/pull/22089) | merged | perf(managed-agent): renew a relay's claim while its step runs | [pr-22089.md](pr-22089.md) |
| [#22091](https://github.com/QwenLM/qwen-code/pull/22091) | merged | fix(managed-agent): keep a decision waiting until a Harness claims its Session | [pr-22091.md](pr-22091.md) |
| [#22095](https://github.com/QwenLM/qwen-code/pull/22095) | merged | perf(core): join decoded text in Hosted model streams | [pr-22095.md](pr-22095.md) |
| [#22096](https://github.com/QwenLM/qwen-code/pull/22096) | merged | perf(managed-agent): batch resource reads when loading a Session | [pr-22096.md](pr-22096.md) |
| [#22103](https://github.com/QwenLM/qwen-code/pull/22103) | merged | fix(serve): recover a Hosted Turn whose Harness died before its first model attempt | [pr-22103.md](pr-22103.md) |
| [#22104](https://github.com/QwenLM/qwen-code/pull/22104) | merged | perf(serve): skip settled Turns' model requests when loading a Session | [pr-22104.md](pr-22104.md) |
| [#22106](https://github.com/QwenLM/qwen-code/pull/22106) | merged | test(managed-agent): cover the last two claims on the database clock | [pr-22106.md](pr-22106.md) |
| [#22124](https://github.com/QwenLM/qwen-code/pull/22124) | merged | perf(core): compress old events of resident Hosted Sessions | [pr-22124.md](pr-22124.md) |
| [#22125](https://github.com/QwenLM/qwen-code/pull/22125) | merged | perf(serve): store the history once in a saved model request | [pr-22125.md](pr-22125.md) |
| [#22140](https://github.com/QwenLM/qwen-code/pull/22140) | merged | refactor(managed-agent): remove unused control-plane-to-harness SSE stream path | [pr-22140.md](pr-22140.md) |
| [#22144](https://github.com/QwenLM/qwen-code/pull/22144) | merged | feat(managed-agent): support hierarchical workspace instructions per working directory | [pr-22144.md](pr-22144.md) |
| [#22165](https://github.com/QwenLM/qwen-code/pull/22165) | merged | test(managed-agent): stream the latency preamble only as the client sees it | [pr-22165.md](pr-22165.md) |
| [#22185](https://github.com/QwenLM/qwen-code/pull/22185) | merged | fix(managed-agent): resume MCP and Hook Sessions after an External worker restart | [pr-22185.md](pr-22185.md) |
| [#22194](https://github.com/QwenLM/qwen-code/pull/22194) | merged | perf(serve): stop repeated Hosted reads from decoding the whole history | [pr-22194.md](pr-22194.md) |
| [#22202](https://github.com/QwenLM/qwen-code/pull/22202) | merged | perf(core): stop re-reading the whole history once message caches are full | [pr-22202.md](pr-22202.md) |
| [#22210](https://github.com/QwenLM/qwen-code/pull/22210) | merged | test(managed-agent): allow trailing compatible migrations in H2 upgrade smoke test | [pr-22210.md](pr-22210.md) |
| [#22213](https://github.com/QwenLM/qwen-code/pull/22213) | merged | fix(managed-agent): refuse a claim whose Turn already ended | [pr-22213.md](pr-22213.md) |
| [#22249](https://github.com/QwenLM/qwen-code/pull/22249) | merged | test(managed-agent): start the restarted External worker on a reserved port | [pr-22249.md](pr-22249.md) |
| [#22252](https://github.com/QwenLM/qwen-code/pull/22252) | merged | fix(managed-agent): continue a Turn whose External worker restarted during an approval | [pr-22252.md](pr-22252.md) |
| [#22257](https://github.com/QwenLM/qwen-code/pull/22257) | merged | fix(serve): keep extensions working when an External worker moves to another host | [pr-22257.md](pr-22257.md) |
| [#22258](https://github.com/QwenLM/qwen-code/pull/22258) | merged | perf(managed-agent): deliver up to 100 requests per Harness work poll | [pr-22258.md](pr-22258.md) |
| [#22260](https://github.com/QwenLM/qwen-code/pull/22260) | merged | fix(serve): hand over idle Hook and MCP Sessions when a Harness drains | [pr-22260.md](pr-22260.md) |
| [#22264](https://github.com/QwenLM/qwen-code/pull/22264) | merged | perf(serve): save message IDs instead of history in a model request | [pr-22264.md](pr-22264.md) |
| [#22266](https://github.com/QwenLM/qwen-code/pull/22266) | merged | fix(serve): keep an exiting Harness from taking a Session with it | [pr-22266.md](pr-22266.md) |
| [#22268](https://github.com/QwenLM/qwen-code/pull/22268) | merged | feat(kubernetes): expose the Harness drain limit in the chart | [pr-22268.md](pr-22268.md) |
| [#22273](https://github.com/QwenLM/qwen-code/pull/22273) | merged | test(managed-agent): let user message commands start their own transaction in the MySQL tests | [pr-22273.md](pr-22273.md) |
| [#22303](https://github.com/QwenLM/qwen-code/pull/22303) | open | feat(managed-agent): free a shared External worker that restarted during a tool call | [pr-22303.md](pr-22303.md) |

_按个人 PR 口径更新于 2026-12-25_
