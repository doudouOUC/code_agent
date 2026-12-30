# 2026-12-28 ~ 2027-01-03 PR 实现文档

| PR | 状态 | 标题 | 实现文档 |
|---|---|---|---|
| [#22771](https://github.com/QwenLM/qwen-code/pull/22771) | merged | fix(ci): raise the Linux unit test step timeout to 60 minutes | [pr-22771.md](pr-22771.md) |
| [#22773](https://github.com/QwenLM/qwen-code/pull/22773) | merged | fix(managed-agent): Finish a running external Shell after a server restart | [pr-22773.md](pr-22773.md) |
| [#22780](https://github.com/QwenLM/qwen-code/pull/22780) | merged | test(core): pin local midday clock in midnight-sensitive usage dashboard tests | [pr-22780.md](pr-22780.md) |
| [#22781](https://github.com/QwenLM/qwen-code/pull/22781) | merged | docs(managed-agent): Design platform Hooks and MCP servers for Hosted Sessions | [pr-22781.md](pr-22781.md) |
| [#22786](https://github.com/QwenLM/qwen-code/pull/22786) | merged | feat(managed-agent): add platform packages to every new Session | [pr-22786.md](pr-22786.md) |
| [#22790](https://github.com/QwenLM/qwen-code/pull/22790) | merged | feat(managed-agent): support dynamic host model catalog and sync session context on switches | [pr-22790.md](pr-22790.md) |
| [#22791](https://github.com/QwenLM/qwen-code/pull/22791) | merged | feat(managed-agent,web-shell): batch tool call detail queries by item ID | [pr-22791.md](pr-22791.md) |
| [#22794](https://github.com/QwenLM/qwen-code/pull/22794) | merged | feat(managed-agent): allow disabling ask_user_question per session | [pr-22794.md](pr-22794.md) |
| [#22806](https://github.com/QwenLM/qwen-code/pull/22806) | merged | fix(managed-agent): Limit Session reads that ask a silent Harness | [pr-22806.md](pr-22806.md) |
| [#22813](https://github.com/QwenLM/qwen-code/pull/22813) | merged | feat(managed-agent): add Session and Turn environment variables for Shell tools | [pr-22813.md](pr-22813.md) |
| [#22843](https://github.com/QwenLM/qwen-code/pull/22843) | merged | test(managed-agent): repair connector tests after the question control | [pr-22843.md](pr-22843.md) |
| [#22845](https://github.com/QwenLM/qwen-code/pull/22845) | merged | test(serve): Keep storage restore tests off randomly assigned ports | [pr-22845.md](pr-22845.md) |
| [#22847](https://github.com/QwenLM/qwen-code/pull/22847) | merged | docs(managed-agent): plan platform packages for embedding hosts | [pr-22847.md](pr-22847.md) |
| [#22848](https://github.com/QwenLM/qwen-code/pull/22848) | merged | fix(managed-agent): refuse to start when platform packages cannot be stored | [pr-22848.md](pr-22848.md) |
| [#22864](https://github.com/QwenLM/qwen-code/pull/22864) | merged | feat(managed-agent): Replace an external Worker whose container is gone for good | [pr-22864.md](pr-22864.md) |
| [#22943](https://github.com/QwenLM/qwen-code/pull/22943) | merged | fix(managed-agent): Let a recovery recheck wait for a slow Harness | [pr-22943.md](pr-22943.md) |
| [#22950](https://github.com/QwenLM/qwen-code/pull/22950) | merged | feat(managed-agent): Tell clients when a Turn is blocked on recovery | [pr-22950.md](pr-22950.md) |
| [#22956](https://github.com/QwenLM/qwen-code/pull/22956) | merged | feat(managed-agent): Let published agents start on a catalog model | [pr-22956.md](pr-22956.md) |
| [#22959](https://github.com/QwenLM/qwen-code/pull/22959) | merged | feat(managed-agent): Move Sessions to the next Worker after their container is gone for good | [pr-22959.md](pr-22959.md) |
| [#22970](https://github.com/QwenLM/qwen-code/pull/22970) | merged | fix(serve): Refuse background Shell and Monitor on an external Worker | [pr-22970.md](pr-22970.md) |
| [#23118](https://github.com/QwenLM/qwen-code/pull/23118) | merged | docs(design): add managed agent cross-workspace delegation design | [pr-23118.md](pr-23118.md) |
| [#23130](https://github.com/QwenLM/qwen-code/pull/23130) | merged | docs(managed-agent): Design thinking off for catalog models | [pr-23130.md](pr-23130.md) |
| [#23146](https://github.com/QwenLM/qwen-code/pull/23146) | merged | feat(managed-agent): Add the session delegation record contract | [pr-23146.md](pr-23146.md) |
| [#23158](https://github.com/QwenLM/qwen-code/pull/23158) | merged | fix(managed-agent): Run child Sessions with the parent Turn's reasoning effort | [pr-23158.md](pr-23158.md) |
| [#23161](https://github.com/QwenLM/qwen-code/pull/23161) | merged | test(managed-agent): Pin commit-batch allowlist parity and hold guards | [pr-23161.md](pr-23161.md) |
| [#23162](https://github.com/QwenLM/qwen-code/pull/23162) | merged | fix(managed-agent): Let Sessions with background Shell runs close and keep working | [pr-23162.md](pr-23162.md) |
| [#23183](https://github.com/QwenLM/qwen-code/pull/23183) | open | feat(managed-agent): Dispatch, relay and stop cross-Workspace delegations | [pr-23183.md](pr-23183.md) |
| [#23185](https://github.com/QwenLM/qwen-code/pull/23185) | merged | fix(managed-agent): Run child agents that name a model when the parent has a catalog window | [pr-23185.md](pr-23185.md) |
| [#23193](https://github.com/QwenLM/qwen-code/pull/23193) | merged | fix(managed-agent): Run child agents that name another model at the parent Turn's effort | [pr-23193.md](pr-23193.md) |
| [#23194](https://github.com/QwenLM/qwen-code/pull/23194) | merged | fix(serve): Allow retiring extension Runtimes after detached background runs | [pr-23194.md](pr-23194.md) |
| [#23213](https://github.com/QwenLM/qwen-code/pull/23213) | merged | fix(managed-agent): Close Sessions whose given-up calls are proven stopped | [pr-23213.md](pr-23213.md) |
| [#23215](https://github.com/QwenLM/qwen-code/pull/23215) | merged | fix(managed-agent): Isolate ephemeral physical worker pool locks per seed | [pr-23215.md](pr-23215.md) |
| [#23224](https://github.com/QwenLM/qwen-code/pull/23224) | merged | feat(managed-agent): Turn thinking off in the Harness for declared catalog models | [pr-23224.md](pr-23224.md) |
| [#23228](https://github.com/QwenLM/qwen-code/pull/23228) | closed | docs(managed-agent): Design model selection supplied by an embedding host | [pr-23228.md](pr-23228.md) |
| [#23259](https://github.com/QwenLM/qwen-code/pull/23259) | merged | feat(managed-agent): Let a host set instructions for a Session or one Turn | [pr-23259.md](pr-23259.md) |
| [#23287](https://github.com/QwenLM/qwen-code/pull/23287) | merged | feat(managed-agent): support TEXT columns and narrow first batch in V18 | [pr-23287.md](pr-23287.md) |
| [#23311](https://github.com/QwenLM/qwen-code/pull/23311) | merged | feat(managed-agent): narrow remaining 18 Group A bounded text columns in V19 | [pr-23311.md](pr-23311.md) |
| [#23326](https://github.com/QwenLM/qwen-code/pull/23326) | merged | feat(managed-agent): narrow 10 proven bounded columns to MEDIUMTEXT in V20 | [pr-23326.md](pr-23326.md) |
| [#23343](https://github.com/QwenLM/qwen-code/pull/23343) | merged | feat(managed-agent): bound 15 remaining large-text writers before schema narrowing | [pr-23343.md](pr-23343.md) |
| [#23351](https://github.com/QwenLM/qwen-code/pull/23351) | open | feat(managed-agent): narrow 15 hardened large-text columns to TEXT and MEDIUMTEXT in V22 | [pr-23351.md](pr-23351.md) |

_按个人 PR 口径更新于 2026-12-31_
