# 最终工具响应预算技术方案

## Shell残留、未提交恢复与Plan和压缩候选，2026-12-28

工具结果引用已合入。只有read_file允许且Session可回读原完整提交文本才广告tool-result://；canonical callId+摘要匹配，仅读同Session。虚拟行最长2000字符、8000/半预算为软目标，首行可超软目标，inline Store另有硬限；因此并非严格8k字符硬上限。

对照main `c147580e271f`；以下状态为本次快照，旧日期段落保留原时点，不代替当前状态。本轮仅核对PR完整diff、changed files、固定head和main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。

- [#22730](https://github.com/QwenLM/qwen-code/pull/22730)（merged）：Hosted截断工具响应提示本地输出文件不可靠，模型需从当前Session已提交结果中按页重读完整文本。 完整方案：[[qwen-code/weekly-report/2026-12-21_2026-12-27/implementations/pr-22730|PR #22730]]。


> 适用范围：`QwenLM/qwen-code` 的 Core scheduler、interactive TUI、headless、ACP session、Agent runtime 与 speculative follow-up。
> 当前记录：#7323 已合入；#7470 已合入并补 Shell 无 artifact truncation 回归测试；#8450 已合入，只在 ACP transport 边界裁剪 textual tool-result projection；#9012 已合入，在 Headless JSON/stream-json/SDK/subagent/Dual Output 边界裁剪 `tool_result.content`，不改变 canonical transcript、producer artifact 或 model-facing response；#9039 已合入 opt-in、privacy-safe 的 tool-result boundary diagnostics，不记录正文或 raw id；#11727已合入producer预算单一决策。

---

## 1. 背景与动机

qwen-code 已有多层工具输出治理，但它们原本各自为政：

- Shell producer 约 30K 字符触发截断并落文件；
- generic tool result 约 2K 字符触发持久化 preview；
- Core scheduler 对一批 completed tool call 做 aggregate offload；
- interactive、headless、ACP、Agent、speculation 还会在 scheduler 外组合 duplicate、skipped、cancelled 或 synthetic response。

旧 scheduler 会把“已经出现 truncation marker”当作不需要 aggregate budget 的信号。这样多个 producer-local 已截断结果仍可能合计超过 `toolOutputBatchBudget`。此外，不同 runtime 录制到 transcript 的 parts 可能和下一次发给模型的 parts 不一致，或者因为缺少结构化元数据而重复持久化同一段输出。

#7323 的目标是把“最终发给模型、同时录进 transcript 的 tool response batch”变成唯一权威边界：最后一个聚合点必须做一次 deterministic budget finalization，成功后记录和发送使用同一份 finalized parts。

---

## 2. 整体架构

```mermaid
flowchart TD
    PROD["Tool producer<br/>Shell / MCP / generic"] --> META["ToolResult.persistedOutputFiles?"]
    PROD --> PREVIEW["producer-local model preview"]
    META --> AGG["runtime aggregation boundary"]
    PREVIEW --> AGG

    AGG --> FINAL["finalizeToolResponses(config, entries)"]
    FINAL -->|"fits budget"| SAME["keep parts unchanged"]
    FINAL -->|"exceeds budget"| ALLOC["max-min water-fill allocation"]
    ALLOC --> REUSE["reuse producer artifact paths"]
    ALLOC --> PERSIST["persist once when no artifact metadata"]
    REUSE --> CAP["no-I/O hard cap"]
    PERSIST --> CAP
    CAP --> RECORD["record finalized parts"]
    CAP --> SEND["send finalized parts to model"]

    SEND --> GUARD["GeminiChat send-boundary guard<br/>tool-response-only no-I/O cap"]
```

关键不变量：

1. 预算约束的是 model-facing tool response text，不约束 rich display、media parts 或普通 assistant/user text。
2. `functionResponse.response.output`、`error` 和 top-level text 可以被缩短；response order、function identity 和 non-text parts 必须保留。
3. producer 已经持久化的 artifact path 要复用，不能靠人类可读 truncation text 反推。
4. persistence failure 不允许打破预算：最后有一层不做 I/O 的 hard cap。
5. finalized parts 同时用于下一次 model request 和 chat recording。
6. 成功 `enter_plan_mode` 的 output 是 lifecycle policy，不能作为普通诊断输出被截断。

---

## 3. 子系统详解

### 3.1 结构化持久化元数据

#7323 给 `ToolResult` 与 `ToolCallResponseInfo` 增加内部字段 `persistedOutputFiles?: string[]`：

- `undefined`: producer 没有做过持久化判断；
- `[]`: producer 判断过，但没有可复用文件；
- 非空数组: producer 已经把完整输出写入这些 artifact path。

该字段只服务 runtime 内部预算决策，不进入 hook serialization、ACP wire payload、JSON output、telemetry attributes 或 persisted UI metadata。hook 如果重建 response，不会自动继承 metadata，除非 runtime 显式复制。

#7470 锁定了 `[]` 这个 sentinel 的行为：Shell producer 可能因为输出超过直接模型预算而返回短 preview，但完整输出保存失败或没有生成 artifact。此时必须写 `persistedOutputFiles: []`，表示 producer 已经判断过且没有可复用文件；finalizer 看到空数组后按“无 artifact metadata”路径继续预算，而不是误以为 producer 未判断、再尝试从人类可读 preview 反推完整输出。

### 3.2 producer-local preview

producer 仍负责本地体验和首层防护，但不再承担最终 aggregate enforcement：

- Shell 保留当前约 30K trigger，并返回约 4K head/tail 模型预览，exit/error 信息仍可见；
- MCP large output 保留完整 transformed rich display，模型侧给约 2K preview；
- generic `persistAndTruncateToolResult()` 返回 primary/fallback writer 的实际 path，供后续 finalizer 复用。

因此“已经 producer 截断”不再意味着“batch 已满足最终预算”。

### 3.3 shared finalizer

`packages/core/src/utils/tool-response-finalizer.ts` 是唯一共享实现：

- `collectTextSlots()` 按 response order 收集 bounded text slot：top-level `text`、`functionResponse.response.output`、`error`；
- `allocateTextBudget()` 用 max-min water-fill 给各 slot 分配字符预算，小结果可完整保留，大结果公平分摊剩余预算；
- `fitText()` 在预算内写入 artifact path header、head/tail preview，并避免切断 UTF-16 surrogate pair；
- `finalizeToolResponses()` 先复用 `persistedOutputFiles`，必要时对未持久化 entry 调一次 `persistAndTruncateToolResult()`，失败则用空 metadata 继续；
- `enforceFunctionResponseBudget()` 是无 I/O 的发送边界兜底，只处理 function response 文本。

`toolResponseTextLength()` 用返回后的 parts 重新计算 model-facing 长度，供 `contentLength` 与测试断言使用。

### 3.4 runtime 聚合边界

#7323 把 finalizer 接入所有“最后聚合点”：

| runtime | finalization 边界 |
|---|---|
| Core scheduler | `PostToolBatch` hook 前 finalize，hook 可能追加/替换 response 后再 finalize 一次 |
| interactive TUI | executable、duplicate、synthetic response 按 call order 合并后，record/submit 前 finalize |
| headless | 整个 turn 的 duplicate、skipped、cancelled、executed response 在外层一次 finalize |
| ACP session | pending tool result records 带 ordinal/sequence 排序，record/return 前 finalize |
| Agent runtime | aggregate model-facing result append history 前 finalize |
| speculation | speculative loop 写入 history / emit tool result 前 finalize |
| GeminiChat send boundary | 对任何漏过外层的 function response 做 no-I/O safety cap |

这条设计把“录制内容”和“下一轮请求内容”绑定为同一份 finalized parts，避免 resume/replay 和 live request 看到不同版本。

### 3.5 `enter_plan_mode` 例外

成功 `enter_plan_mode` 返回的是 Plan mode lifecycle policy。截断它会改变后续执行规则，而不是缩短诊断输出。因此 finalizer 按 tool name 把它的 successful output 排除在 ordinary output allocation 外。

失败 text 不安装 lifecycle policy，仍按普通 tool error 参与预算。同批其它工具输出也不因 `enter_plan_mode` 存在而逃过预算。

### 3.6 Headless transport projection（#9012）

#9012 已合入，把 Headless JSON、stream-json、SDK subagent、Dual Output 等非交互输出面的 `tool_result.content` 限制在 JSON 字符串序列化后 65,536 UTF-8 bytes。裁剪只发生在 transport-display projection：输出 deterministic 20/80 head-tail preview 与 marker，保留工具 call id、状态、producer artifact、canonical transcript 和 model-facing finalizer 的既有语义；Dual Output protocol 升到 v2，旧消费者仍可按缺失字段降级。

### 3.7 Privacy-safe boundary diagnostics（#9039 merged）

#9039 已合入，解决的是“无法定位 tool result 在 producer、finalizer、recording、ACP/Headless projection、writer frame 之间何处首次变化”的排障缺口。实现只在 file debug logging 启用时记录 eligible 边界的 byte/character size、process-local HMAC-SHA-256、mutation state、closed artifact state/kind summary 和 writer frame size；不写 result text、prompt、session/prompt/tool-call raw id、tool name、artifact path/title/url 或文件路径。该能力是诊断面，不改变预算、裁剪、录制或发送逻辑。

---

## 4. 设计边界

- 预算单位仍是字符，不是 tokenizer 精确 token 或 wire byte。
- media parts 不计入当前预算；未来可单独设计 media-specific budget。
- rich UI display 与 model response 分离；Ctrl+O transcript 只能展开 UI/history 已保留的 detail，不能恢复被 model response budget 或历史 display compaction 移除的内容。
- existing sessions 不迁移；只有新录制的 tool result 获得更强一致性。
- storage lifecycle、artifact hash、cleanup policy 和远端 artifact retrieval 都是后续独立问题。

---

## 5. 验证方式

- `packages/core/src/utils/tool-response-finalizer.test.ts`: allocation、artifact reuse、persistence failure、surrogate safety、media preservation、Plan mode exception。
- `packages/core/src/utils/truncation.test.ts`, `packages/core/src/tools/shell.test.ts`, `packages/core/src/tools/mcp-tool.test.ts`: producer preview 与 metadata。
- `packages/core/src/tools/shell.test.ts`: #7470 增加 Shell truncation without artifact 回归，断言保留短 preview、移除原始超长 model content、返回空 artifact list。
- `packages/core/src/core/coreToolScheduler.test.ts`: pre/post hook finalization、record/send equality。
- `packages/cli/src/ui/hooks/useGeminiStream.test.tsx`, `packages/cli/src/nonInteractiveCli.test.ts`, `packages/cli/src/acp-integration/session/Session.test.ts`: interactive/headless/ACP 聚合边界。
- `packages/core/src/agents/runtime/agent-core.test.ts`, `packages/core/src/followup/speculation.test.ts`, `packages/core/src/core/geminiChat.test.ts`: Agent/speculation/send guard。

---

## 6. 涉及 PR

| PR | 状态 | 子主题 | 作用 |
|---|---|---|---|
| [#7323](https://github.com/QwenLM/qwen-code/pull/7323) | merged | final tool response budget | 增加结构化 persisted-output metadata、共享 finalizer、runtime aggregation boundaries、send-boundary guard 和 Plan mode policy exception。 |
| [#7470](https://github.com/QwenLM/qwen-code/pull/7470) | merged | Shell truncation without artifact regression | 为 Shell producer 没有 artifact 但已有短 preview 的路径补测试，固定 `persistedOutputFiles: []` sentinel 和三态语义。 |
| [#8450](https://github.com/QwenLM/qwen-code/pull/8450) | merged | ACP textual tool-result projection | 在 ACP live/history/subagent replay transport 上对 canonical text blocks 和 string `rawOutput` 做 65,536 byte JSON budget；不改变 model-facing finalizer、canonical transcript 或 offline export。 |
| [#9012](https://github.com/QwenLM/qwen-code/pull/9012) | merged | Headless tool_result content projection | 在 Headless JSON/stream-json/SDK/subagent/Dual Output 边界把文本 `tool_result.content` 投影为 65,536 byte JSON 字符串预览，并把 Dual Output protocol 提升到 v2。 |
| [#9039](https://github.com/QwenLM/qwen-code/pull/9039) | merged | privacy-safe boundary diagnostics | 增加 opt-in boundary observation，用 size、HMAC、mutation state 与 closed artifact summary 诊断 producer/finalizer/transport/writer 差异；不记录正文、raw id、tool name 或 artifact path。 |
| [#11727](https://github.com/QwenLM/qwen-code/pull/11727) | merged | Shell producer budget owner | 用内部标记让已按Shell预算处理的正文跳过更低generic single-result gate，并补metadata预留、timeout封顶与artifact三态一致性。 |

---

## 7. Shell producer预算单一决策（#11727 merged）

旧实现中Shell先按自身预算生成head-and-tail正文，scheduler随后还会用更低的generic single-result threshold做head-only持久化。默认配置下落在两者之间的结果会由第二道策略重新决定，丢失尾部exit code、signal和错误摘要。

#11727最终在内部`ToolResult`增加`outputBudgetApplied`。只有真正执行过producer预算检查的字符串正文才设置，未发生截断也要标记；background、spawn/setup failure不按工具身份推断。scheduler的成功与soft-failure路径只让该正文跳过generic single-result gate；普通错误路径还要求`errorMessage === llmContent`，因此独立错误或追加Hook上下文后仍受门槛保护。timeout分支对带标记detail按工具声明预算再次封顶并保留新artifact，没有标记时仍走generic gate。

Shell用同一metadata列表计算并追加long-run advisory和AI attribution warning，正文预算至少1字符，metadata预留最多占显式阈值的一半，避免极小阈值把尾部状态挤没。成功、combined和timeout截断共享artifact三态映射。该标记不替代`persistedOutputFiles`，也不绕过Shell per-tool/combined pass、aggregate batch finalizer或send边界no-I/O cap；attribution warning异常摘要另限制为120字符。外部function response、Hook、ACP、JSON、telemetry和持久化UI schema均不增加字段。

完整实现见 [[qwen-code/weekly-report/2026-09-07_2026-09-13/implementations/pr-11727|PR #11727 最终实现]]。

---

## 8. 已知限制 / 后续

- #7323/#7470 已合入；文档记录当前 main 的最终实现方案。
- #8450/#9012/#9039/#11727 已合入；#8450/#9012 是 transport-display projection，#9039 是诊断面，#11727修复Shell producer与generic gate的决策次序。后续如字段集合、预算、marker 或 diagnostics schema 调整，需要按新 diff 再更新。
- 不提供精确 token 预算，不改变 provider context window 估算与自动压缩策略。
- 不保证 artifact path 在远端 UI 中可直接读取；这里只保证模型响应里有可诊断的 path reference。
- 后续如要在 Ctrl+O transcript 中读取完整 artifact，需要独立设计权限、路径暴露、大小限制和 UI streaming。

_按个人 PR 口径更新于 2026-09-14_
