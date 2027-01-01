# 系统提示词指引

## Rules落地、wake输入判定与共享Worker候选，2027-01-02

External Rules已合入，最终V29、5/100ms两轮尝试、slice让出与累计预算替代早期单次100ms描述，64KiB层为提示名称预留空间。本地/SSH候选只导入完整普通.md文件，旧worker/EXTERNAL不支持时拒绝，失败不写空snapshot，既有Session pin不变。

对照main `7efe2f06b0be`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。
- [#23733](https://github.com/QwenLM/qwen-code/pull/23733)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23733|PR #23733]]。


## 委派完整链路、模型声明与导入候选，2027-01-01

Skill禁用与宿主指令各自保原Turn设置。Rules候选将.qwen/rules pin到Session，成功工具批次命中路径才提交rules_state后激活；100ms解析/匹配预算和64KiB规则正文预算，不替代工具权限。候选迁移编号尚需和最新main重校。

对照main `621142b5147c`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23511](https://github.com/QwenLM/qwen-code/pull/23511)（open）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23511|PR #23511]]。


## 委派契约、Turn设置与有界文本迁移，2026-12-31

宿主additional_instructions作为最后一层Additional instructions加入原Agent/用户/Workspace上下文。文本64KiB UTF8且拒绝NUL/坏surrogate，省略继承、空串清空；不可变resource和Turn冻结保证恢复读取原值，不改全局Workspace指令，也不是权限/秘密边界。

对照main `eda2fe932ba7`；旧日期段落保留原时点，本段校准当前状态。仅源码及文档静态复核，未执行产品测试、build/typecheck、CI、SQL/进程/provider/浏览器或性能验收。

- [#23259](https://github.com/QwenLM/qwen-code/pull/23259)（merged）：[[qwen-code/weekly-report/2026-12-28_2027-01-03/implementations/pr-23259|PR #23259]]。


## 当前状态

#12360、#12546 与 #12784 已合入三轮系统提示词精简；结构验证不等于真实模型行为等价证明。

## 当前方案观察

`packages/core/src/core/prompts.ts:getCoreSystemPrompt` 在主会话提示词中合并重复的验证/报告要求，压缩 direct 与 CodeModeOnly 工具、subagent、代码搜索和 Git 指引，同时保持工具过滤依赖的 gated line prefix、模式问询、Todo 与安全章节。最终 head `0f8b00373a60` 补充了 `prompts.test.ts` 中的验证/报告规则、段落间隔和 CodeModeOnly 规则断言，快照、`ArenaManager` 测试与 context-token-governance 尺寸验证记录同步调整；调用 API 与模型路由不变。

#12784 第三轮进一步合并 Todo 指引、压缩注释规则并更新结构断言、快照及 token 测量；没有改变工具调用 API 或模型路由。

## 验证与限制

PR 的结构测试、快照和文本尺寸测量只能说明渲染和大致上下文成本，不能证明模型行为等价。合入后仍需同任务、同环境的真实模型 A/B；本文未本地复跑测试。代码路径：`packages/core/src/core/prompts.ts`、`packages/core/src/core/__snapshots__/prompts.test.ts.snap`。
