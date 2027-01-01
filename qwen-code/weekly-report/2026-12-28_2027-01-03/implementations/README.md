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
| [#23183](https://github.com/QwenLM/qwen-code/pull/23183) | merged | feat(managed-agent): Dispatch, relay and stop cross-Workspace delegations | [pr-23183.md](pr-23183.md) |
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
| [#23351](https://github.com/QwenLM/qwen-code/pull/23351) | merged | feat(managed-agent): narrow 15 hardened large-text columns to TEXT and MEDIUMTEXT in V22 | [pr-23351.md](pr-23351.md) |
| [#23360](https://github.com/QwenLM/qwen-code/pull/23360) | merged | test(managed-agent): disable durable physical worker pool guard tests on Windows | [pr-23360.md](pr-23360.md) |
| [#23367](https://github.com/QwenLM/qwen-code/pull/23367) | merged | feat(managed-agent): Delegate a task to a Session in another Workspace | [pr-23367.md](pr-23367.md) |
| [#23373](https://github.com/QwenLM/qwen-code/pull/23373) | merged | test(serve): match per-run webhook session title against recorded trigger time | [pr-23373.md](pr-23373.md) |
| [#23385](https://github.com/QwenLM/qwen-code/pull/23385) | merged | feat(managed-agent): Let embedding hosts select a model without a catalog | [pr-23385.md](pr-23385.md) |
| [#23401](https://github.com/QwenLM/qwen-code/pull/23401) | merged | feat(managed-agent): Let a host disable Skills for a Session or one Turn | [pr-23401.md](pr-23401.md) |
| [#23420](https://github.com/QwenLM/qwen-code/pull/23420) | merged | feat(managed-agent): Run background Shells and Monitors on external Workers | [pr-23420.md](pr-23420.md) |
| [#23423](https://github.com/QwenLM/qwen-code/pull/23423) | merged | fix(managed-agent): Move a Turn to a new container when the old one was just deleted | [pr-23423.md](pr-23423.md) |
| [#23424](https://github.com/QwenLM/qwen-code/pull/23424) | merged | fix(managed-agent): Leave a Session's first attachment to its Turn on rename | [pr-23424.md](pr-23424.md) |
| [#23433](https://github.com/QwenLM/qwen-code/pull/23433) | merged | feat(managed-agent): Let a catalog declare how a model turns thinking off | [pr-23433.md](pr-23433.md) |
| [#23435](https://github.com/QwenLM/qwen-code/pull/23435) | merged | fix(managed-agent): make worker environment routing optional and align Hosted IT expectations | [pr-23435.md](pr-23435.md) |
| [#23436](https://github.com/QwenLM/qwen-code/pull/23436) | merged | feat(managed-agent): Continue an existing Session in another Workspace | [pr-23436.md](pr-23436.md) |
| [#23461](https://github.com/QwenLM/qwen-code/pull/23461) | merged | fix(ci): Enable fastjson2 SafeMode for RocketMQ test processes | [pr-23461.md](pr-23461.md) |
| [#23474](https://github.com/QwenLM/qwen-code/pull/23474) | merged | feat(managed-agent): Turn on background work on external Workers by default | [pr-23474.md](pr-23474.md) |
| [#23476](https://github.com/QwenLM/qwen-code/pull/23476) | merged | fix(managed-agent): Let running delegations take turns in the relay scan | [pr-23476.md](pr-23476.md) |
| [#23477](https://github.com/QwenLM/qwen-code/pull/23477) | merged | test(managed-agent): pass delegated cgroup root to extension worker on Linux | [pr-23477.md](pr-23477.md) |
| [#23479](https://github.com/QwenLM/qwen-code/pull/23479) | merged | refactor(managed-agent): remove legacy SessionCreationCommand constructors | [pr-23479.md](pr-23479.md) |
| [#23481](https://github.com/QwenLM/qwen-code/pull/23481) | merged | fix(managed-agent): Refuse a Harness reply body its column cannot hold | [pr-23481.md](pr-23481.md) |
| [#23482](https://github.com/QwenLM/qwen-code/pull/23482) | merged | fix(managed-agent): Let child runs take turns in the relay scan | [pr-23482.md](pr-23482.md) |
| [#23490](https://github.com/QwenLM/qwen-code/pull/23490) | merged | feat(web-shell): add reasoning effort controls to Managed sessions | [pr-23490.md](pr-23490.md) |
| [#23493](https://github.com/QwenLM/qwen-code/pull/23493) | merged | perf(managed-agent): Stop the child relay scan from reading finished children | [pr-23493.md](pr-23493.md) |
| [#23494](https://github.com/QwenLM/qwen-code/pull/23494) | merged | fix(managed-agent): Turn external background work off for any value but 1 | [pr-23494.md](pr-23494.md) |
| [#23497](https://github.com/QwenLM/qwen-code/pull/23497) | merged | feat(managed-agent): add session import orchestration, work-poll dispatch, and internal callbacks | [pr-23497.md](pr-23497.md) |
| [#23510](https://github.com/QwenLM/qwen-code/pull/23510) | merged | feat(managed-agent): expose public and WebShell session import HTTP API and OpenAPI contract | [pr-23510.md](pr-23510.md) |
| [#23511](https://github.com/QwenLM/qwen-code/pull/23511) | merged | feat(managed-agent): Support .qwen/rules in Hosted Sessions of external Workspaces | [pr-23511.md](pr-23511.md) |
| [#23516](https://github.com/QwenLM/qwen-code/pull/23516) | merged | fix(managed-agent): Run Harness-started turns on the selected model | [pr-23516.md](pr-23516.md) |
| [#23523](https://github.com/QwenLM/qwen-code/pull/23523) | open | feat(web-shell): add cloud JSONL session import dialog and chunked upload flow | [pr-23523.md](pr-23523.md) |
| [#23526](https://github.com/QwenLM/qwen-code/pull/23526) | merged | fix(managed-agent): let a load answer while its Turn waits for a child, and test delegation crashes | [pr-23526.md](pr-23526.md) |
| [#23577](https://github.com/QwenLM/qwen-code/pull/23577) | merged | fix(serve): End a wake turn whose input the Store has lost | [pr-23577.md](pr-23577.md) |
| [#23583](https://github.com/QwenLM/qwen-code/pull/23583) | closed | test(serve): advance live session timestamp relative to persisted transcript time | [pr-23583.md](pr-23583.md) |
| [#23731](https://github.com/QwenLM/qwen-code/pull/23731) | open | feat(managed-agent): Serve several Workspaces in one external Worker | [pr-23731.md](pr-23731.md) |
| [#23733](https://github.com/QwenLM/qwen-code/pull/23733) | open | feat(managed-agent): Import .qwen/rules from local and SSH Workspaces | [pr-23733.md](pr-23733.md) |

_按个人 PR 口径更新于 2027-01-02_
