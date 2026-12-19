# auth / provider 技术方案

## 本地配置复用、消息重试与guidance计时，2026-12-20

北京时间12-19新增7个本人PR，5 merged / 2 open；W51累计67 merged / 2 open / 0 closed，对照main `5d9c367ca847`。67个merge commit均在main ancestry内，原dev两项也已进入main；具体归属见实现页。本节替代重叠旧现状，保留原范围和历史正文。

[#21312](../weekly-report/2026-12-14_2026-12-20/implementations/pr-21312.md)。

21312仅在applyLocalServerContextWindowProbe使用进程级60秒/64项Promise缓存，协议、trim URL、modelId和key指纹精确分区。原显式窗口配置与local endpoint策略优先，网络/解析失败和429/5xx不保留；可重用的无metadata答案也可能缓存。直接probe接口仍不缓存；服务器重启后可能短时旧值，无真实provider验收。

本轮只核对完整PR diff/changed files、固定head与最新main，并执行文档/源码静态检查；未运行产品测试、构建/typecheck、CI、MySQL、Hosted、OSS、RocketMQ、Helm/Kubernetes、provider、浏览器或性能验收。以下命令仅为复核建议。 定向入口见各实现页。


## 最终恢复、模型接入与设计边界，2026-11-18

main `b3291cb932b9`：[#17513](../weekly-report/2026-11-16_2026-11-22/implementations/pr-17513.md) 已合入：原生 effort 与预算、qwen4 DashScope TTL、image detail；真实 provider 未验收。 `packages/core/src/core/openaiContentGenerator/pipeline.ts` 将 qwen4-max 档位映射 low/high/xhigh（默认 high），thinking 预算 4096/131072/262144；最终禁用形状 cap 131072。`packages/core/src/core/openaiContentGenerator/provider/dashscope.ts` 仅 qwen4 + cacheRetention=1h 发 ttl，`packages/core/src/core/openaiContentGenerator/converter.ts` 仅设置时发 image_url.detail。其他 qwen4 不套新 ladder/预算，未测真实配额、命中或成本。

本次只核源码、diff、完整文件清单和测试定义，未运行产品测试、CI、MySQL、Hosted、浏览器、真实 provider 或平台验收。下方日期段保留历史；重叠状态、路径与边界以本节为准，不移动 PR 创建周。

> 范围：QwenLM/qwen-code 的认证（auth）与模型提供方（model providers）子系统。
> 代码定位：`provider` 配置解析、`apiKey` 跨重启保留、`qwen auth status` 识别、daemon 设备流均已随 #4490 进入 `main`；本文少量 `@daemon_mode_b_main` 标注保留原始撰写时语境，阅读时以当前 `main` 源码为准。
> 行号为撰写时快照，符号名（`file:symbol`）为稳定锚点。

---

## 1. 背景与动机

qwen-code 的「认证 + 模型」并不是单一来源，而是一个**多 provider、多配置层**的解析问题：

- **多 provider 形态**：
  - **Qwen OAuth**（`AuthType.QWEN_OAUTH`）——浏览器/设备授权，token 落盘 `~/.qwen/oauth_creds.json`，运行时动态注入；
  - **OpenAI-compatible**（`AuthType.USE_OPENAI`）——一个 authType 下挂着多个「provider 实例」：OpenRouter、阿里云 Coding Plan、ModelStudio Standard、以及任意自定义 BYOK endpoint，靠 `baseUrl + envKey` 区分；
  - **Gemini**（`AuthType.USE_GEMINI`）——支持自定义 `baseUrl`（代理/网关）；
  - **BYOK（Bring Your Own Key）**——用户在 `settings.json` 里直接写 `security.auth.apiKey` / `modelProviders`。

- **配置优先级冲突**：同一个 `apiKey` / `baseUrl` 可能同时来自 OAuth 凭据、`modelProviders[].envKey`、进程环境变量、`settings.json`、CLI flag。需要一套**带 source 溯源**的解析顺序，否则无法判断「这把 key 到底从哪来、能不能跨 provider 复用」。

- **重启丢 key（#3417/#3495）**：用户把 key 写在 `settings.security.auth.apiKey`，但 registry model 声明了 `envKey`（如 `CODING_PLAN_KEY`）。启动时若 `process.env[envKey]` 不存在，`applyResolvedModelDefaults` 会**清空** apiKey 再尝试从环境读取，结果把用户在 settings 里的合法 key 冲掉，重启即掉登录。

- **自定义 Gemini baseUrl 不生效（#3166/#3212）**：用户在 `modelProviders` 里给 Gemini 配了私有网关 `baseUrl`，但创建 Gemini content generator 时丢弃了它，请求仍打官方端点。

- **重复 model id provider 选择丢失（#5173/#5179）**：多个 `modelProviders.openai[]` 条目可以共享同一个 `id` 但指向不同 `baseUrl` / `envKey`。早期模型选择器只持久化 `model.name`，重启时按 id 取第一个 provider，导致用户选中的非首个 endpoint 被静默替换。

- **workspace provider default 与 session current model 混淆（#5638）**：daemon `GET /workspace/providers` 应表达“下一次新建 session 会用的 workspace catalog/default”，而不是某个 live ACP/session 的当前模型状态；已有 session 的 current model 应来自 session context。


- **`qwen auth status` 识别不全（#3612/#3623）**：OpenAI-compatible provider（尤其无 `envKey`、靠 `OPENAI_API_KEY` 或 `settings.security.auth.apiKey` 的）被误报为「未配置/不完整」。

- **交互菜单缺 API Key 入口（#3413/#3624）**：`qwen auth` 交互菜单只有 Coding Plan / OpenRouter / Qwen OAuth，没有「自带 API Key」的引导。

- **远程 daemon 登录（#4175 Wave4 / #4255）**：`qwen serve` 作为常驻 daemon 时，远端 SDK 客户端如何触发一次 Qwen 账号登录？不能在 daemon 上弹浏览器（可能是无头服务器），token 也必须落在 **daemon** 文件系统而非客户端。需要一条「daemon 代跑设备授权、客户端只显示 user code」的设备流（RFC 8628）。


- **OpenAI-compatible stream 卡死（#5827/#5845）**：OpenAI SDK 的 request `timeout` 通常只覆盖连接或首包；一旦流式响应已经开始但长时间没有新 chunk，旧实现可能一直挂住。需要 provider pipeline 内部的 inactivity timeout，让“无流量”也能 abort 并复用既有 retry 分类，同时允许部署通过环境变量统一覆盖默认 idle timeout。

- **OpenAI-compatible API 日志保留（#8862/#8893）**：`model.enableOpenAILogging` 会把 OpenAI-compatible 请求/响应落为本地 JSON 日志。缺少保留策略时，长期开启调试会持续增长 `~/.qwen/tmp` 或自定义日志目录；需要把 provider 日志清理纳入 interactive 与 non-interactive best-effort housekeeping，并让用户通过 settings 明确配置保留天数。

本方案的目标即：用**统一的 source 溯源 + 优先级**解决前四个配置问题，用**设备流注册表**解决远程登录，在全过程对凭据/密文做脱敏与原子落盘，并把 provider 侧调试日志纳入有界本地保留。

---

## 2. 整体架构

### 2.1 认证来源与解析优先级

运行期最终喂给 content generator 的是一份 `ContentGeneratorConfig`（`packages/core/src/core/contentGenerator.ts:ContentGeneratorConfig`，其中 `baseUrl?` 在 L78）。它由 `ModelsConfig`（`packages/core/src/models/modelsConfig.ts`）持有的 `_generationConfig` 解析得到，且**每个字段都带一个 source 标签**记录在 `generationConfigSources`，`kind` 取值约定：

| source kind | 含义 | 是否 provider 专属 |
|---|---|---|
| `modelProviders` | 来自 `settings.modelProviders[authType][].{baseUrl,envKey,...}` | 是（带 `authType`+`modelId`） |
| `env` | 来自 `process.env`；若 `via.modelProviders` 存在则为 provider 专属环境键 | 视 `via` 而定 |
| `settings` | 来自 `settings.security.auth.{apiKey,baseUrl}` 等「全局兜底」 | 否（provider-agnostic） |
| `cli` | 来自 `--openai-api-key`/`--model` 等命令行 | 否 |
| `programmatic` | 来自 `updateCredentials()` 运行时写入 | 否 |
| `computed` | 派生值（如 Qwen OAuth 占位 token、自动探测 contextWindow） | — |

**解析优先级**（高→低，体现在 `applyResolvedModelDefaults` 与 `syncAfterAuthRefresh`）：
1. Qwen OAuth 动态占位（`QWEN_OAUTH_DYNAMIC_TOKEN`，请求时替换真 token）；
2. provider 专属环境键 `process.env[model.envKey]`（→ `kind:'env'` 带 `via.modelProviders`）；
3. 同 provider 重启保留下来的已解析 key（#3495 的 save/restore，仅 `isUnchanged` 时）；
4. `settings` / `cli` / 通用 `env`（兜底，跨重启稳定）。

### 2.2 `auth status` 分类

`showAuthStatus`（`packages/cli/src/commands/auth/handler.ts`，合并于 commit `4ac9ec07`）在 `AuthType.USE_OPENAI` 下用一组判定把当前活动 provider 归类为 **OpenRouter / Coding Plan / ModelStudio Standard / 通用 OpenAI-compatible** 四类（详见 §3.3）。

> 注意：当前 `main` 上 `qwen auth` CLI 子命令**已被整体移除**，`packages/cli/src/commands/auth.ts:buildRemovalNotice` 改为引导用户使用会话内 `/auth` 与 `/doctor`。因此 §3.3/§3.4 描述的是 #3623/#3624 合并时点（commit `4ac9ec07`/`f0e8601`）的实现，设计逻辑仍是理解 provider 识别/BYOK 的核心；详见 §7。

### 2.3 daemon device-flow

`qwen serve` 暴露 4 条 `/workspace/auth/*` HTTP 路由，由 `DeviceFlowRegistry`（`deviceFlow.ts@daemon_mode_b_main`）作为「每 providerId 单例」的状态机：daemon 自己向 IdP 轮询，客户端只拿 `userCode + verificationUri`。密文（`device_code`/PKCE verifier）以 `BrandedSecret` 包裹，凭据由 `cacheQwenCredentials` 原子写入 `0o600`。

### 2.4 架构总览（mermaid）

```mermaid
flowchart TB
  subgraph Resolve["凭据解析层 (core)"]
    MP["settings.modelProviders[authType][]<br/>baseUrl / envKey / generationConfig"]
    ENV["process.env[envKey]"]
    SET["settings.security.auth.apiKey/baseUrl"]
    CLI["--openai-api-key / --model"]
    MC["ModelsConfig._generationConfig<br/>+ generationConfigSources(溯源)"]
    MP --> MC
    ENV --> MC
    SET --> MC
    CLI --> MC
    MC -->|"applyResolvedModelDefaults<br/>syncAfterAuthRefresh"| CGC["ContentGeneratorConfig<br/>(apiKey/baseUrl/model)"]
  end

  subgraph Gen["content generator 工厂"]
    CGC --> GEMI["createGeminiContentGenerator<br/>httpOptions.baseUrl 透传 (#3212)"]
    CGC --> OAI["openaiContentGenerator"]
    CGC --> QOA["Qwen OAuth (动态 token)"]
  end

  subgraph Status["auth status / 菜单 (cli, 合并时点)"]
    MC -.读取.-> ST["showAuthStatus 四路分类 (#3623)"]
    MENU["runInteractiveAuth + handleApiKeyAuth (#3624)"] -.写入.-> MP
  end

  subgraph Daemon["qwen serve device-flow (@daemon_mode_b_main)"]
    SDK["远端 SDK 客户端"] -->|"POST /workspace/auth/device-flow"| REG["DeviceFlowRegistry<br/>per-providerId 单例"]
    REG -->|"start/poll (PKCE S256)"| IDP["Qwen IdP (RFC8628)"]
    REG -->|"persist 成功"| CACHE["cacheQwenCredentials<br/>原子 0o600 落盘"]
    REG -->|"SSE 事件"| SDK
  end

  CACHE -.复用同一落盘逻辑.-> QOA
```

---

## 3. 子系统详解

### 3.1 provider 配置与 baseUrl 透传（#3212）

**问题**：`modelProviders` 里给 Gemini 配的自定义 `baseUrl` 被丢弃。

**配置链路**：
- schema：`packages/cli/src/config/settingsSchema.ts:modelProviders`（L292）；类型 `packages/core/src/models/types.ts:ModelConfig`（`baseUrl?` L55、`envKey?` 同结构、`ModelProvidersConfig` 按 authType 分组）。
- 落地到运行配置：`packages/core/src/models/modelsConfig.ts:applyResolvedModelDefaults` 把 registry model 的 `baseUrl` 写入 `_generationConfig.baseUrl` 并打 `kind:'modelProviders'` 标签：
  ```ts
  // modelsConfig.ts:applyResolvedModelDefaults
  this._generationConfig.baseUrl = model.baseUrl;
  this.generationConfigSources['baseUrl'] = { kind: 'modelProviders', authType, modelId, detail: 'baseUrl' };
  ```
- `_generationConfig` 解析为 `ContentGeneratorConfig`，`baseUrl` 字段保留（`contentGenerator.ts:ContentGeneratorConfig` L78）。

**修复点**：`packages/core/src/core/geminiContentGenerator/index.ts:createGeminiContentGenerator`。修复前 `const httpOptions = { headers }` 直接丢掉 `config.baseUrl`；修复后：
```ts
const httpOptions = config.baseUrl
  ? { headers, baseUrl: config.baseUrl }
  : { headers };
```
`@google/genai` 的 `GeminiContentGenerator` 读取 `httpOptions.baseUrl` 改写请求端点，自定义网关/代理生效。`baseUrl` 缺省时保持旧形状（仅 `headers`），向后兼容。两条单测覆盖「有 baseUrl 透传」「无 baseUrl 不变」。

#### 3.1.1 重复 model id 的 provider 选择持久化（#5179）

#5179 修的是 provider 解析的另一个 `baseUrl` 维度问题：同一个 model id（例如 `qwen3.7-max`）可能同时注册在 Token Plan、IdeaLab、BFF 等多个 OpenAI-compatible provider 上。选择器 live session 能选中非首个 provider，但持久化只写 `model.name`，下次启动按 id 匹配时会回到第一个 provider，`baseUrl`、`envKey`、`generationConfig` 都被静默替换。

修复方式是把 `model.baseUrl` 作为 `model.name` 的 disambiguator 一起持久化：启动解析和 pre-flight auth 优先按 `id + baseUrl` 精确匹配；如果对应 provider 被改名/删除，再回退首个 id 匹配以保持向后兼容。所有 id-only 写入路径（`/model <id>`、ACP `setModel`、`qwen/settings/setCoreValue`、provider install）会用空字符串 tombstone 清掉旧 `model.baseUrl`，避免低优先级 scope 的 stale baseUrl 在 settings merge 后继续影响新选择。

#### 3.1.7 workspace provider defaults 与 session context model（#5638）

#5638 把 daemon `GET /workspace/providers` 的语义从“可能借 live ACP/session config 的 provider 状态”收敛成“workspace 级 provider catalog + 下一次新建 session 的默认模型”。这属于 provider 状态来源边界：pre-session 页面和新建 session 入口需要的是 fresh workspace settings/env，而不是某个已有 session 的运行时模型。

实现方式：

- route 每次请求都在 daemon 侧从最新 workspace settings/env 构建 provider snapshot；
- 即使没有 live ACP channel，`initialized` 也可以代表 workspace provider snapshot 已可用，ACP live 状态单独通过 `acpChannelLive` 表达；
- 已有 session 初始化 current model / model list 时优先使用 session context model state，workspace providers 只做 fallback；
- session model 切换若持久化了新的 default model，会发 workspace settings change 信号，让缓存 workspace providers 的客户端重新拉取；
- duplicate model id 场景仍按 persisted baseUrl 精确标记 current，provider base URL 不泄露凭据。

这个 PR 的关键取舍是：`/workspace/providers` 不再适合作为“当前 session model”的真相源。需要显示 live session current model 的 WebUI/SDK 必须读 session context；需要显示“新建会话默认模型”的入口才读 workspace providers。

#### 3.1.8 OpenAI-compatible stream inactivity timeout（#5827/#5845）

#5827 补的是 content generator 运行时边界，而不是 provider 配置字段。问题在于 OpenAI-compatible 流式请求一旦拿到响应开始迭代，SDK 层 request timeout 往往不再覆盖“后续 chunk 长时间不来”的场景；对于代理、网关或模型服务半断开的连接，CLI/daemon 可能卡在 streaming turn。

实现方式：

- 在 `pipeline.executeStream` 内包一层 `withStreamInactivityTimeout`，而不是只依赖 OpenAI SDK 的 request timeout。
- 新增 `contentGenerator.streamIdleTimeoutMs` 配置，默认 120000ms；`<= 0` 表示禁用。
- 每收到任意 chunk 都重置 idle timer，包括普通文本、thinking/reasoning chunk 和其它流式事件。
- idle 超时后 abort 当前 per-request controller，并抛出合成 `ETIMEDOUT`，让既有 retry classifier 把它当作可重试 transport error。
- 用户主动 abort 仍保留 `AbortError` 语义，不被改写成 timeout。

#5845 给这条运行时保护补了部署级配置入口：`QWEN_STREAM_IDLE_TIMEOUT_MS`。解析优先级为：

1. 显式 `ContentGeneratorConfig.streamIdleTimeoutMs`，包括 `0` 禁用；
2. 合法的 `QWEN_STREAM_IDLE_TIMEOUT_MS` 非负整数毫秒值；
3. 默认 `120000`。

非法环境变量会被忽略并输出 debug warning，不影响启动。这样线上部署可以在不改 settings / provider preset 的情况下缩短或拉长 idle timeout；同时测试和调用方仍能通过显式 config 覆盖 env。

边界：如果已经向上游产出过部分 chunk，再发生 idle timeout，是否能重试取决于调用层对“已产生部分输出”的处理；#5827 的核心是让卡死连接可被关闭并进入既有错误分类，而不是重新定义所有 partial-output recovery。

### 3.2 apiKey 跨重启保留（#3495）

**问题（#3417）**：settings 来源的 apiKey 在重启时被 registry model 的 `envKey`「清空-重读」流程冲掉。

**清空-重读发生在** `modelsConfig.ts:applyResolvedModelDefaults`（L748+）：它先把 `_generationConfig.apiKey = undefined`（Qwen OAuth 例外，写占位 token），再 `if (model.envKey) { const apiKey = process.env[model.envKey]; if (apiKey) {...} }`。若环境变量缺失，apiKey 就停留在 `undefined`——这正是丢 key 的根因。

**修复点**：`modelsConfig.ts:syncAfterAuthRefresh`（L923-990）在调用 `applyResolvedModelDefaults` 之前**保存**当前已解析的 apiKey 与其 source，之后若被清空则**恢复**。核心三段：

```ts
// 1) “是否已应用过 provider 默认” 的可靠信号：baseUrl 的 source 是否为 modelProviders
const hasBeenApplied =
  this.generationConfigSources['baseUrl']?.kind === 'modelProviders';

// 2) provider 是否改变（热重载/同 id 换 envKey 或 baseUrl）
const isProviderChanged =
  hasBeenApplied &&
  (this._generationConfig.apiKeyEnvKey !== resolved.envKey ||
   this._generationConfig.baseUrl !== resolved.baseUrl);

// 3) 仅当 authType 与 modelId 都未变、且 provider 未变，才视为 “unchanged”
const isUnchanged =
  previousAuthType === authType &&
  this._generationConfig.model === modelId &&
  !isProviderChanged;

const savedApiKey       = isUnchanged ? this._generationConfig.apiKey : undefined;
const savedApiKeySource = isUnchanged ? {...this.generationConfigSources['apiKey']} : undefined;

this.applyResolvedModelDefaults(resolved);

// 恢复：仅当 unchanged 且默认应用后 apiKey 被清空
if (isUnchanged && !this._generationConfig.apiKey && savedApiKey) {
  this._generationConfig.apiKey = savedApiKey;
  if (savedApiKeySource) this.generationConfigSources['apiKey'] = savedApiKeySource;
}
```

**防跨 provider 泄漏（`isProviderChanged`）**：这是 review（wenshao/gpt-5.5）反复打磨出的关键防线：
- 切换到**不同 modelId** → `isUnchanged` 直接为 false（modelId 比较），旧 key 不会被带到新 provider；
- **同 modelId 热重载**改了 `envKey` 或 `baseUrl` → `isProviderChanged=true` → 不恢复（避免把旧凭据发到新 endpoint）；
- `hasBeenApplied` 用 **`baseUrl` source === `'modelProviders'`** 作为「是否已 apply 过」判据：启动首跑时 baseUrl source 还是 `settings`/`cli`，`hasBeenApplied=false`、跳过 provider 比较 → 兜底 key 得以保留；apply 之后 baseUrl source 恒为 `modelProviders`，才启用 envKey/baseUrl 比较。
  - 该判据是为修掉早期 `apiKeyEnvKey !== undefined` 判据的两个误报（无 `envKey` 模型、`baseUrl` 省略被 registry 归一化为默认 URL）而引入的（commit `0e3cb0a`，见 §7）。

**冷启动安全**：首次 `syncAfterAuthRefresh` 时 `previousAuthType` 为 `undefined ≠ authType` → `isUnchanged=false` → 不复用上次会话的陈旧 key。

**source-kind 无关**：保存/恢复对 source kind 不做白名单过滤（设计者 doudouOUC 的最终结论：`isUnchanged` 已比较 authType+modelId+apiKeyEnvKey+baseUrl 四维，provider 同一即安全；`programmatic`/provider-scoped env 在「同 provider 未变」前提下保留是正确行为）。

### 3.3 auth status 识别 OpenAI-compat（#3623，合并时点）

**文件**：`packages/cli/src/commands/auth/handler.ts:showAuthStatus`（commit `4ac9ec07`）。在 `selectedType === AuthType.USE_OPENAI` 分支内，先确定活动 provider：
```ts
const openAiProviders = mergedSettings.modelProviders?.[AuthType.USE_OPENAI] || [];
const activeConfig = modelName ? openAiProviders.find(c => c.id === modelName) : openAiProviders[0];
```
然后**四路分类**（互斥 `else if`）：

1. **OpenRouter** — `isActiveOpenRouter = isOpenRouterConfig(activeConfig)`；key 来源 `OPENROUTER_API_KEY`（`OPENROUTER_ENV_KEY`）。
2. **Coding Plan** — `detectedCodingPlanRegion`：`providerCodingPlanRegion = isCodingPlanConfig(activeConfig?.baseUrl, activeConfig?.envKey)`；当无 `activeConfig` 且无 `modelName` 时回退 `codingPlanRegion`（`mergedSettings.codingPlan?.region`）。key 来源 `CODING_PLAN_ENV_KEY`。
3. **ModelStudio Standard** — `isActiveStandard`：`activeConfig.envKey === DASHSCOPE_STANDARD_API_KEY_ENV_KEY` 且 `baseUrl ∈ ALIBABA_STANDARD_API_KEY_ENDPOINTS`。
4. **通用 OpenAI-compatible Provider** — `else if (activeConfig)`：这是 #3623 的核心增强。判定 `hasApiKey`：
   ```ts
   if (activeConfig.envKey) {
     hasApiKey = !!process.env[activeConfig.envKey] || !!mergedSettings.env?.[activeConfig.envKey];
   } else {
     hasApiKey = !!process.env['OPENAI_API_KEY']
              || !!mergedSettings.env?.['OPENAI_API_KEY']
              || !!mergedSettings.security?.auth?.apiKey;   // ← 新增 BYOK 兜底
   }
   ```
   有 key → 打印「`✓ OpenAI-compatible Provider`」并显示 `Base URL`（`activeConfig.baseUrl || settings.security.auth.baseUrl`）；无 key → 「`(Incomplete)`」。
5. **无 activeConfig 的兜底 else**：依次探测 `hasGenericApiKey`（`OPENAI_API_KEY`/`settings.security.auth.apiKey`）→ Coding Plan key → `hasCodingPlanMetadata`（加了 `!modelName` 守卫，避免选了具体 model 时误报陈旧 Coding Plan 元数据）。

**#3623 的关键修正**：
- 文案统一 `OpenAI-compatible API Key` → `OpenAI-compatible Provider`（更准确，因为不只 envKey 一种来源）；
- `MergedSettingsWithCodingPlan` 接口补 `security.auth.apiKey/baseUrl` 字段，使 BYOK 直写 settings 的用户能被识别；
- 修掉「选了具体 model 时仍回退到陈旧 codingPlan 元数据」的误报（`!modelName` 守卫）。

### 3.4 交互式 auth 菜单 + API Key/BYOK（#3624，合并时点）

**文件**：`packages/cli/src/commands/auth/handler.ts` + `packages/cli/src/commands/auth.ts`（commit `f0e8601`）。

- **菜单新增项**：`runInteractiveAuth` 的 `InteractiveSelector` 选项里插入 `{ value:'api-key', label:'API Key', description:'Bring your own API key' }`；命中后 `await handleApiKeyAuth()`。
- **子命令注册**：`auth.ts` 新增 `apiKeyCommand`（`command:'api-key'`）→ `handleApiKeyAuth()`，并入 `authCommand.builder`。
- **`handleApiKeyAuth()`** 弹二级菜单：
  - **Alibaba Cloud ModelStudio Standard** → `handleAlibabaStandardApiKeyAuth()`：选 region（`promptForStandardRegion`，4 个 `ALIBABA_STANDARD_API_KEY_ENDPOINTS`）→ 输 key（`promptForKey` 掩码）→ 输 model ids（`promptForModelIds`，逗号分隔、去重、默认 `qwen3.5-plus,glm-5,kimi-k2.5`）→ 持久化：写 `env.DASHSCOPE_STANDARD_API_KEY` + `modelProviders.openai`（过滤掉旧 Standard 与 Coding Plan 条目）+ `security.auth.selectedType` + `model.name`，并**清理陈旧 Coding Plan 状态**（`env.CODING_PLAN_KEY=''`、`codingPlan.region/version=''`），最后 `reloadModelProvidersConfig + refreshAuth`。
  - **Custom API Key** → `handleCustomApiKeyAuth()`：纯 BYOK，仅打印文档链接（`.../configuration/model-providers/`），引导用户自己改 `settings.json`。
- **输入原语重构**：`promptForAuthKey` 泛化为 `promptForInput(promptText, { mask?, defaultValue? })`（raw-mode 逐字符；`mask` 控制是否回显 `*`；空输入回落 `defaultValue`）；`promptForKey` = 掩码版包装。

### 3.5 daemon 设备流（#4255 + #4291 + #4305，`@daemon_mode_b_main`）

> 全部位于 `daemon_mode_b_main`：`packages/cli/src/serve/auth/deviceFlow.ts`、`.../qwenDeviceFlowProvider.ts`、`packages/core/src/qwen/qwenOAuth2.ts`、`packages/cli/src/serve/server.ts`。

#### 3.5.1 RFC 8628 + PKCE S256

- PKCE 在 `packages/core/src/qwen/qwenOAuth2.ts`（RFC 7636）：`generateCodeVerifier` = `crypto.randomBytes(32).toString('base64url')`；`generateCodeChallenge` = `sha256(verifier).digest('base64url')`；`generatePKCEPair` 组合二者。
- provider 起流：`qwenDeviceFlowProvider.ts:QwenOAuthDeviceFlowProvider.start` 调 `generatePKCEPair()`，以 `code_challenge` + `code_challenge_method:'S256'` 调 `client.requestDeviceAuthorization({...},{signal})`，返回 `DeviceFlowStartResult{ deviceCode, pkceVerifier, userCode, verificationUri, verificationUriComplete, expiresIn }`，其中 `deviceCode`/`pkceVerifier` 经 `brandSecret(...)` 包裹。
- 轮询：`QwenOAuthDeviceFlowProvider.poll` 解出 `DeviceFlowPollResult`（`pending`/`slow_down`/`success`/`error`），错误码经 `mapRfc8628OAuthCode(err.oauthError)` 归一化为 `DeviceFlowErrorKind`。

#### 3.5.2 BrandedSecret 令牌脱敏（冻结 + WeakMap）

`deviceFlow.ts`：`SECRET_BRAND: unique symbol` + `interface BrandedSecret<T>` + `brandSecret/unsafeRevealSecret` + 模块级 `const SECRETS = new WeakMap()`。设计要点：
- 早期用 `new String()` 包裹，被发现 `+`/模板字符串经 `Symbol.toPrimitive→valueOf` 仍泄漏原始值；
- 现形态为 `Object.freeze({ [SECRET_BRAND]:true, toString:()=>'[redacted]', toJSON:()=>'[redacted]', [Symbol.toPrimitive]:()=>'[redacted]' })`，真值存进 `WeakMap`，**唯一取回路径**是 `unsafeRevealSecret`（`unsafe` 前缀便于 grep / lint 限制）。
- 误用矩阵：`JSON.stringify`→`"[redacted]"`、`String(s)`→`[redacted]`、`+s`/`` `${s}` ``→`[redacted]`、`s.length`→`undefined`、`+s`→`NaN`。6 条 leak-path 测试守护。

#### 3.5.3 toPublicView 丢弃 userCode

`deviceFlow.ts:toPublicView(entry)` 是「内部 entry → 对外视图」的唯一收口。它**只有当 `entry.status === 'pending'` 时才附带 `userCode/verificationUri/verificationUriComplete/expiresAt/intervalMs`**；一旦终态（success/error/cancelled/expired），这些字段一律不出现：
```ts
if (entry.status === 'pending') {
  base.userCode = entry.userCode;
  base.verificationUri = entry.verificationUri;
  base.verificationUriComplete = entry.verificationUriComplete;
  base.expiresAt = entry.expiresAt; base.intervalMs = entry.intervalMs;
}
```
这样即便终态 entry 在 `TERMINAL_GRACE`（5min）窗口内仍可被 GET 观察结果，也不会再吐出可被偷窥的 `userCode`。

#### 3.5.4 cacheQwenCredentials 原子 0o600

`qwenOAuth2.ts:cacheQwenCredentials`（#4255 导出，供 daemon 复用）+ `QWEN_CREDENTIAL_FILE_MODE = 0o600`：
1. `mkdir -p`；
2. 写**临时文件** `${filePath}.tmp.${pid}.${randomUUID()}`，`writeFile(..., { mode: 0o600, signal? })`；
3. 显式 `fs.chmod(temp, 0o600)`——POSIX 上失败是**硬错误**（拒绝发布宽权限凭据），Windows 上降级为 debug 日志（依赖 NTFS ACL）；
4. `fs.rename(temp → filePath)` 原子替换（同文件系统内 POSIX/Windows 均原子），canonical 文件名在被 rename 前永远不含新 token；
5. 失败路径 best-effort `unlink(temp)`；
6. 成功后 `SharedTokenManager.getInstance().clearCache()`（避免同进程缓存读到旧空凭据而重复触发设备授权），clear 失败仅 warn。

`signal` 自 registry 的 `cancelController.signal` 一路透传到 `fs.writeFile`，配合 `DEVICE_FLOW_PERSIST_TIMEOUT_MS=30_000`，卡死磁盘可被 cancel/dispose 立即中断。

#### 3.5.5 4 路由门控（`server.ts`）

门控工厂 `mutate = createMutationGate({ tokenConfigured, requireAuth })`。`mutate({ strict:true })` 表示：即便 daemon 处于 loopback 无 token 默认姿态，也要求带 token。

| Method | Path | 实际门控（代码） | 行为 |
|---|---|---|---|
| `POST` | `/workspace/auth/device-flow` | `mutate({ strict:true })` | 起流/幂等接管；`providerId` 非空字符串校验（`invalid_request`）+ 运行时 provider map 校验（`unsupported_provider`）；fresh→201/`attached:false`，接管→200/`attached:true`；错误映射 409 `too_many_active_flows` / 502 `upstream_error` |
| `GET` | `/workspace/auth/device-flow/:id` | **`mutate({ strict:true })`** | 读单条状态；返回 `toDeviceFlowStateBody(view, clientId)`；`callerIsDeviceFlowInitiator` 不匹配则脱敏 verification 字段（并在 `isServeDebugMode()` 下打 stderr 面包屑） |
| `DELETE` | `/workspace/auth/device-flow/:id` | `mutate({ strict:true })` | 取消，幂等 204（终态/未知→204/404） |
| `GET` | `/workspace/auth/status` | **bearer-only**（非 strict） | 列 `pendingDeviceFlows`，**刻意省略 `userCode`**；含 `supportedDeviceFlowProviders` |

**关键设计**：`GET /workspace/auth/device-flow/:id` 因为会吐 `userCode/verificationUri`（同 loopback 主机上可被旁路偷窥），在 #4255 fold-in 3 被从 bearer-only **提升为 `strict`**，与 POST/DELETE 对齐；而 `GET /workspace/auth/status` 因为输出里**不含 userCode** 才保持 bearer-only。`GET :id` 还在 #4291 起跑 `parseClientIdHeader` 驱动 `callerIsInitiator` 门（畸形 `X-Qwen-Client-Id` → 400）。

#### 3.5.6 stderr 脱敏

`deviceFlow.ts:sanitizeForStderr(value)` + 正则 `SANITIZE_FOR_STDERR_RE`：把可伪造日志行/注入终端控制序列的字节替换为 `?`（长度保持）。覆盖 ASCII C0/C1+DEL，以及 round-5/round-6 追加的 Unicode 仿冒控制符——`U+200B-U+200F`（零宽 + LRM/RLM）、`U+2028-U+2029`（行/段分隔=终端换行）、`U+202A-U+202E`（bidi embedding/override）、`U+2066-U+2069`（bidi isolate，CVE-2021-42574 Trojan Source）、`U+FEFF`（BOM）。该 helper 被下沉到 `deviceFlow.ts` 供两层共享：`qwenDeviceFlowProvider.ts` 对 attacker-controlled 的 `err.oauthError`（#4291）与 `err.name`（#4305 #4）脱敏；registry 的 late-poll/late-rejection observer 对 `latePollResult.kind`/`lateErr.name` 脱敏（#4305 #7 改 `name+length` 模式，不再 slice 原始 message）。

### 3.6 OpenAI API 日志保留（#8862/#8893）

#8862/#8893 不是认证协议改动，但属于 OpenAI-compatible provider 的本地运行边界：开启 `model.enableOpenAILogging` 后，CLI 会在日志目录写入请求/响应 JSON 文件；这些文件可能含 prompt、工具结果和服务返回内容，必须有默认保留策略。

最终实现把清理放入 `packages/cli/src/utils/housekeeping`：

- settings schema 新增 `model.openAILogRetentionDays`，默认 7 天；设为 `0` 时只保留约 1 小时内日志，用于“尽快清掉”但避免删除刚写完的当前调试文件。
- `cleanupOldOpenAILogs` 只匹配 writer 自己生成的 OpenAI API 日志文件名，不扫描或删除同目录的其它用户文件。
- 每个日志目录有独立 marker，避免每次启动都遍历目录；若 OpenAI 日志 marker 缺失或过旧，会触发补偿扫描，不被通用 tmp marker 覆盖。
- 自定义日志目录只应用用户配置或系统默认保留天数，不继承内部 tmp 目录清理策略，避免在用户指定目录里扩大删除范围。
- #8862 先把任务挂在 interactive CLI housekeeping scheduler 上；#8893 再把同一 retention 逻辑接到 headless CLI、stream-json 与 ACP lifecycle 的 non-interactive queue。清理失败只记录告警，不阻断 CLI 启动、provider 初始化或正在进行的模型调用。
- 非交互队列按 log dir 去重、FIFO 串行；退出时拒绝新任务、丢弃等待项、abort 当前扫描并最多等待 250ms，因此它是 best-effort retention，不是写入路径同步清理。

### 3.7 model provider runtime sync（#10269 merged）

#10269 最终实现修复“settings 已提交、provider 列表已刷新，但既有 ACP child 和 live Session registry 仍陈旧”的多副本问题。provider install 或 model delete 成功持久化后，daemon 通过专用链路依次重建未来 child 使用的 parent effective env、通知 active workspace child 重载 persisted settings/environment，再刷新 bootstrap、初始化中与 live Session 的 model registry，并清理 per-model generator cache。parent env 的读取、重建或 apply 失败会保留先前有效 env，不发布半更新状态。

同步不隐式切换任何 Session 的当前模型，也不替换 active turn 已持有的 generator。mutation response 增加 optional `runtimeSync.status`：`applied` 表示父/子/session runtime 已同步，`deferred` 表示当前无 child、后续 child 从新状态启动，`failed` 表示 settings 已提交但 runtime 副本可能陈旧。失败不回滚 settings，也不改成 HTTP error；Web Shell 只对 `failed` 提示重试或重启。

这不是通用 settings watcher，也不覆盖 arbitrary settings hot reload 或 qualified multi-workspace mutation。

---

## 4. 关键流程（时序图 / 调用链）

### 4.1 daemon 设备流登录

```mermaid
sequenceDiagram
  autonumber
  participant SDK as 远端 SDK 客户端
  participant API as qwen serve 路由 (server.ts)
  participant REG as DeviceFlowRegistry (deviceFlow.ts)
  participant PRV as QwenOAuthDeviceFlowProvider
  participant IDP as Qwen IdP (RFC8628)
  participant FS as cacheQwenCredentials (0o600)

  SDK->>API: POST /workspace/auth/device-flow {providerId}
  Note over API: mutate(strict) + providerId 校验 + parseClientIdHeader
  API->>REG: start({providerId, initiatorClientId})
  REG->>PRV: start({signal})
  PRV->>PRV: generatePKCEPair() (S256)
  PRV->>IDP: requestDeviceAuthorization(code_challenge, S256)
  IDP-->>PRV: device_code,user_code,verification_uri,expires_in
  PRV-->>REG: DeviceFlowStartResult (deviceCode/pkceVerifier=BrandedSecret)
  REG-->>API: toPublicView(entry=pending) 含 userCode
  API-->>SDK: 201 {deviceFlowId,userCode,verificationUri} + SSE started
  Note over SDK: 客户端显示 userCode，用户去浏览器授权

  loop 每 intervalMs，daemon 自驱轮询
    REG->>PRV: poll({deviceCode,pkceVerifier},{signal})
    PRV->>IDP: pollDeviceToken(device_code, code_verifier)
    alt 还没批准
      IDP-->>PRV: authorization_pending / slow_down
      PRV-->>REG: {kind:'pending'|'slow_down'}
    else 用户已授权
      IDP-->>PRV: access_token,refresh_token,expiry
      PRV-->>REG: {kind:'success', persist({signal})}
      REG->>PRV: persist({signal})
      PRV->>FS: cacheQwenCredentials(creds,{signal}) [先落盘]
      FS->>FS: 写 temp(0o600)→chmod→rename→clearCache
      FS-->>PRV: ok
      PRV->>PRV: client.setCredentials(creds) [后内存]
      PRV-->>REG: {expiresAt}
      REG-->>SDK: SSE auth_device_flow_authorized
      Note over REG: transitionTerminal()=success；toPublicView 终态丢弃 userCode
    end
  end

  opt 客户端复查 / 取消
    SDK->>API: GET /:id (mutate strict, 非 initiator→脱敏)
    SDK->>API: DELETE /:id (mutate strict, 幂等 204)
  end
```

要点：客户端**全程不接触** `device_code`/verifier/token；daemon 自驱轮询（SDK 在不在线无所谓）；persist **先盘后内存**（盘写失败不留内存僵尸 token）；并发重复 POST 经 `inFlightStarts` Promise map 合并 + per-providerId 单例幂等接管。

### 4.2 apiKey 跨重启保留（save → 清空 → 恢复）

```mermaid
sequenceDiagram
  autonumber
  participant Boot as 启动 refreshAuth
  participant MC as ModelsConfig.syncAfterAuthRefresh
  participant APPLY as applyResolvedModelDefaults
  participant ENV as process.env[envKey]

  Boot->>MC: syncAfterAuthRefresh(USE_OPENAI, modelId)
  Note over MC: resolveCliGenerationConfig 已从 settings 解出 apiKey
  MC->>MC: hasBeenApplied = (baseUrl.source==='modelProviders')
  MC->>MC: isProviderChanged = hasBeenApplied && (envKey≠resolved.envKey || baseUrl≠resolved.baseUrl)
  MC->>MC: isUnchanged = prevAuth==auth && model==modelId && !isProviderChanged
  alt isUnchanged
    MC->>MC: savedApiKey = _generationConfig.apiKey (含 source 快照)
  end
  MC->>APPLY: applyResolvedModelDefaults(resolved)
  APPLY->>APPLY: apiKey = undefined
  APPLY->>ENV: 读 process.env[resolved.envKey]
  alt 环境变量缺失 (重启场景)
    ENV-->>APPLY: undefined → apiKey 仍空
  else 环境变量存在
    ENV-->>APPLY: 值 → apiKey=env (kind:'env',via.modelProviders)
  end
  APPLY-->>MC: 默认应用完毕
  opt isUnchanged && apiKey 为空 && savedApiKey 存在
    MC->>MC: 恢复 apiKey=savedApiKey + 恢复 source 快照
  end
  Note over MC: 跨 provider(不同 modelId / 变 envKey/baseUrl)→isUnchanged=false→不恢复
```

---

## 5. 关键设计决策与权衡

1. **apiKey 仅在「同 provider 未变」时保留，跨 provider 一律阻断**
   - 决策：以 `isUnchanged = authType 同 + modelId 同 + !isProviderChanged` 作为唯一恢复闸门，对 source kind **不做白名单**。
   - 权衡：放弃了「按 source.kind 精细授权」的方案（review 一度建议只保 `cli/settings/env-without-via`）。设计者判断 source.kind 猜测不可靠、复杂度高；改用「provider 身份相同即安全」的强不变量（四维比较），既挡住跨 provider 把 settings/通用 env key 泄漏给别的 endpoint，又让 `programmatic`/provider-scoped env 在「同 provider」前提下正确保留。
   - `hasBeenApplied` 用 `baseUrl.source==='modelProviders'` 而非 `apiKeyEnvKey!==undefined`，消除了无-envKey 模型与 baseUrl 归一化导致的两类误报。

2. **PKCE S256 取代 redirect-state**
   - 设备流没有回调 URL，无法用传统 `state` 防 CSRF/重放；改用 RFC 7636 PKCE：`code_challenge=sha256(verifier)`，`code_challenge_method:'S256'`，verifier 仅 daemon 持有并以 `BrandedSecret` 包裹。绑定授权请求与令牌兑换，杜绝 device_code 被旁路窃取后直接兑换。

3. **BrandedSecret（冻结对象 + WeakMap + unique symbol）防泄漏**
   - 不用 `new String()`（`Symbol.toPrimitive→valueOf` 会漏原值），改 frozen 对象四向 coercion 全返 `'[redacted]'`，真值存 WeakMap，仅 `unsafeRevealSecret` 可取。`unique symbol` 品牌让其它模块无法结构化伪造。代价：取真值要显式调用、可读性稍降，但换来「默认安全、误用即脱敏」。

4. **凭据 0o600 原子写（temp→chmod→rename）**
   - 旧形态 `writeFile(mode:0o600)` 后再 `chmod`，若 canonical 文件已存在且权限更宽，存在「新 token 短暂可被他人读」的窗口；新形态先写 0o600 临时文件、POSIX chmod 失败即硬错误拒发布、再原子 rename，canonical 名在 rename 前永不含新 token。clearCache 折叠进同一函数，保证所有调用方（含 daemon registry）一致。

5. **设备流 GET 用 strict 门控防 userCode 偷窥**
   - `GET /:id` 会吐 `userCode/verificationUri`，是同主机旁路偷窥的信息泄漏面，故与 POST/DELETE 同提升为 `mutate({strict:true})`，并叠加 `callerIsDeviceFlowInitiator` 按发起者 clientId 脱敏；`toPublicView` 终态丢弃 userCode 形成第二道闸。对照之下 `GET /workspace/auth/status` 因输出不含 userCode 才允许 bearer-only。

6. **persist 先盘后内存 + 全程 signal/timeout**
   - 盘写失败不更新内存 client，避免「本会话记得 token、重启即丢」的僵尸态；`signal` 从 registry `cancelController` 透传到 `fs.writeFile`，配 30s persist/poll/start 超时，杜绝非协作 provider 把 per-providerId 单例钉死到 sweeper 级过期。

---

## 6. 涉及 PR

| PR | 状态 | 子主题 | 作用 |
|---|---|---|---|
| #3212 | merged | provider baseUrl 透传 | `createGeminiContentGenerator` 将 `config.baseUrl` 注入 `httpOptions.baseUrl`，使 `modelProviders` 自定义 Gemini 网关生效（修 #3166） |
| #3495 | merged | apiKey 跨重启保留 | `syncAfterAuthRefresh` save/restore + `isProviderChanged`/`isUnchanged`，env 缺失时保留 settings/CLI 源 key 且阻断跨 provider 泄漏（修 #3417） |
| #3623 | merged | auth status 识别 | `showAuthStatus` 四路分类（OpenRouter/CodingPlan/Standard/通用 OpenAI-compat），通用分支兜底 `OPENAI_API_KEY`/`security.auth.apiKey`（修 #3612） |
| #3624 | merged | 交互菜单 API Key/BYOK | `runInteractiveAuth` 增 `api-key` 项 + `handleApiKeyAuth`（Standard 引导 / Custom 文档链接）+ `api-key` 子命令（修 #3413） |
| #4255 | merged | daemon 设备流主体 | RFC8628 设备流 registry + 4 路由 + 5 事件 + `BrandedSecret` + `cacheQwenCredentials` 导出/0o600/clearCache 折叠（#4175 Wave4 PR21） |
| #4291 | merged | #4255 review 跟进 | poll 超时竞速、poll catch 写原始 err.message、GET clientId 门控、`cancellerClientId` first-writer-wins、`sanitizeForStderr` 上提 |
| #4305 | merged | #4291 post-merge 跟进(7项) | late-poll 闭包解构防引用持有、`callerIsDeviceFlowInitiator` 抽公共 helper、`err.name` 脱敏、`isServeDebugMode()` 复用、late-rejection 改 name+length |
| #5179 | merged | duplicate model id provider persistence | 模型选择器持久化 `model.baseUrl`；启动解析/auth 校验按 `id + baseUrl` 精确匹配；id-only 写入路径用空串 tombstone 清除旧 disambiguator |
| #5638 | merged | workspace provider defaults | `GET /workspace/providers` 返回 fresh workspace settings/env catalog 和 next-session default；已有 session current model 改从 session context 读取 |
| #5769 | merged | duplicate display name disambiguation | active model display 按 resolved baseUrl 匹配重复 model id provider，再回退 id-only lookup |
| #5827 | merged | OpenAI stream inactivity timeout | 流式请求长时间无 chunk 时 abort per-request controller，合成 `ETIMEDOUT` 并复用既有 retry 分类；默认 120s，`<=0` 禁用 |
| #5845 | merged | stream idle timeout env override | 新增 `QWEN_STREAM_IDLE_TIMEOUT_MS`，显式 config > env > 默认；非法 env 忽略并 debug warning |
| #8862 | merged | OpenAI API log retention | 新增 `model.openAILogRetentionDays` 与 interactive housekeeping 清理，默认保留 7 天、`0` 约 1 小时，并按 writer-owned 文件名和 per-directory marker 限定删除范围 |
| #8893 | merged | non-interactive OpenAI log retention | headless CLI、stream-json 与 ACP lifecycle 启动同一 retention queue，按目录去重/FIFO 串行，退出时 best-effort abort/drain |
| #10269 | merged | model provider runtime sync | provider install/model delete 后同步 parent env、active ACP child 与所有 Session registry；响应以 optional applied/deferred/failed 表达运行时结果，不回滚已提交 settings。 |

---

## 7. 已知限制 / 后续

1. **#3495：一种 provider-baseUrl 配置仍可能丢 key**
   - `hasBeenApplied` 以 `baseUrl.source==='modelProviders'` 判定。若用户把 `baseUrl` 经 `modelProviders` 提供、且启动解析时 `baseUrl` 的 source 已被标为 `modelProviders`，则 `hasBeenApplied=true`；一旦启动态 `_generationConfig.baseUrl` 与 registry 归一化后的 `resolved.baseUrl` 有任何不一致（尾斜杠、省略后被补默认 URL 等），`isProviderChanged=true` → settings/CLI 兜底 key 不被恢复，重启仍掉。review（wenshao/gpt-5.5）连续指出 baseUrl 归一化比较的脆弱性，commit `0e3cb0a` 已修掉无-envKey 与省略-baseUrl 两个主要误报，但「provider 侧已带 baseUrl 来源」这一类仍依赖严格相等比较，属残留风险；更稳妥应「按 authType 默认 URL 归一化后再比较」。

2. **#3624：未按 issue 字面提供 Fireworks 专项入口**
   - issue #3413 期望对「自带 key 的第三方 provider」给出更具体的引导，但 `handleCustomApiKeyAuth()` 只打印通用 model-providers 文档链接，并未为 Fireworks（或其它具体厂商）提供专门的向导式 setup。Standard 分支只覆盖阿里云 ModelStudio，自定义 BYOK 仍需用户手改 `settings.json`。

3. **#4255：PR body 的 GET 门控表已过时（代码更严）**
   - #4255 描述里的路由表写 `GET /workspace/auth/device-flow/:id` 为「`bearerAuth` only」，但实际代码（fold-in 3 起）已是 `mutate({ strict:true })`。body 表是 fold-in 前的快照、未随提升同步，阅读 PR 描述会低估实际门控强度（代码比文档更严）。

4. **#4305：描述少报 rounds 5–6**
   - `SANITIZE_FOR_STDERR_RE` 的 Unicode 仿冒控制符覆盖（`U+2028-U+2029`、bidi embedding/override、`U+2066-U+2069` isolate=CVE-2021-42574 等）是跨 round-5/round-6 评审逐步补齐的（见 `deviceFlow.ts` 注释「Round-5 shipped without these; round-6 review caught it」）。但 #4305 的 7 项表格只列了 `err.name` 脱敏（#4）与 late-rejection name+length（#7），并未把「正则 Unicode 覆盖范围的 rounds 5–6 演进」显式登记，描述对该安全加固的 round 归属有遗漏。

5. **设备流 v1 仅支持 `qwen-oauth`**
   - `DEVICE_FLOW_SUPPORTED_PROVIDERS = ['qwen-oauth']`；其它 provider 需实现 `DeviceFlowProvider` 接口经 `deps.deviceFlowProviders` 注入。`GET /workspace/auth/status` 的 `providers:[]` 仍是最小实现，未来才接 `SharedTokenManager` 快照暴露 per-provider `ok/expired`。

6. **当前 main 已移除 `qwen auth` CLI**
   - §3.3/§3.4 描述的 `handler.ts:showAuthStatus`/`runInteractiveAuth`/`handleApiKeyAuth` 在 commit `4ac9ec07`/`f0e8601` 时点有效；当前 `main` 上 `packages/cli/src/commands/auth.ts` 已是 `buildRemovalNotice`，引导改用会话内 `/auth` 与 `/doctor`。本文相关章节应结合该迁移阅读。

7. **Requesty 当前只覆盖文本推理**

8. **provider identity 仍需沿 baseUrl/envKey 继续收敛**

9. **stream idle timeout 不等于 turn-level recovery**
   - #5827/#5845 只负责在 OpenAI-compatible stream 长时间无 chunk 时关闭请求并把错误归类为 retryable transport failure，并提供 env/config 两级超时配置。若超时前已经输出了部分内容，最终 UI/历史/重试是否能无缝恢复仍取决于上层 streaming pipeline；这些 PR 不新增 terminal `turn_error` SSE 或 partial-output replay 语义。

10. **Anthropic abort listener 隔离只覆盖 Anthropic generator**

11. **#8862/#8893：日志保留清理是 best-effort**
   - `model.openAILogRetentionDays` 会在 interactive 和 non-interactive 流程中触发后台清理，但写入路径不会同步删除日志；短进程退出时只等待有限 drain。自定义日志目录虽然会使用相同保留天数，但只清理 writer-owned OpenAI API 日志文件，不会替用户管理目录内其它调试产物。

12. **#10269 已合入，但不是通用 settings watcher**
   - `runtimeSync` 只由显式 provider mutation 触发，不会监控外部 settings 文件变化，也不会自动迁移当前模型；`failed` 仍要求调用方提示重试或重启。

---

## 8. 各 PR 代码贡献

### #3212 — Gemini baseUrl 透传

- **修复点**：`geminiContentGenerator/index.ts:createGeminiContentGenerator` 中 `httpOptions` 构造从 `{ headers }` 改为 `config.baseUrl ? { headers, baseUrl: config.baseUrl } : { headers }`，使 `modelProviders` 中配置的自定义 Gemini 网关/代理 baseUrl 经 `@google/genai` 的 `httpOptions.baseUrl` 透传到请求端点。
- **向后兼容**：`baseUrl` 缺省时保持旧对象形状（仅 `headers`），不引入 `undefined` 键。
- **测试**：`index.test.ts` 新增两条用例——「有 baseUrl 时 httpOptions 含 baseUrl」和「无 baseUrl 时 httpOptions 不含 baseUrl」，通过 `GeminiContentGenerator` mock 的 `calls[0][0]` 断言。

### #5179 — duplicate model id provider persistence

- `ModelDialog`：选择 duplicate-id provider 时同时持久化 `model.name` 与 `model.baseUrl`。
- `modelConfigUtils.ts:resolveCliGenerationConfig` / `auth.ts:validateAuthMethod`：优先按 `id + baseUrl` 精确解析 provider；精确项不存在时回退首个 id，保持旧配置兼容。
- `/model <id>`、ACP `setModel`、`qwen/settings/setCoreValue`、provider install：id-only 写入 `model.name` 时同步写空字符串 tombstone 清除 `model.baseUrl`，防止 stale disambiguator 跨 settings scope 生效。
- tests 覆盖 exact match、fallback、removed-provider、empty-string tombstone、argv 忽略 persisted baseUrl、pre-flight auth envKey、dialog/command/ACP/provider install 写入路径。

### #5638 — workspace provider defaults

- `workspace-providers-status.ts` / `server.ts`：`GET /workspace/providers` 由 daemon 侧 fresh workspace settings/env 构建 provider catalog 与 next-session default，不再依赖 live ACP/session config。
- `DaemonSessionProvider` / mappers：已有 session current model 优先来自 session context model state；workspace providers 只作为缺省 fallback，避免把 workspace default 误当 live session model。
- `bridge.ts` / ACP session context：session model change 持久化 default 时发 workspace settings change signal，驱动缓存 workspace providers 的客户端刷新。
- tests 覆盖 pre-session provider snapshot、duplicate model id + baseUrl 精确 current 标记、session context 覆盖 workspace default、provider base URL 凭据不外露。

### #5827 — OpenAI stream inactivity timeout

- **修复点**：在 OpenAI-compatible `pipeline.executeStream` 内增加 `withStreamInactivityTimeout`，覆盖“stream 已开始但后续 chunk 长时间不来”的半断开场景，而不是只依赖 SDK request timeout。
- **配置**：`contentGenerator.streamIdleTimeoutMs` 默认 120000ms；`<= 0` 禁用。#5845 之后还可用 `QWEN_STREAM_IDLE_TIMEOUT_MS` 提供部署级默认，显式 config 优先于 env。每个请求都有独立 controller，idle timeout 只 abort 当前请求。
- **计时语义**：任意 chunk 到达都会 reset timer，包括普通 content、thinking/reasoning 和其它流式事件；用户主动 abort 仍保持 `AbortError`，不会被误标成 timeout。
- **错误归类**：idle 超时抛合成 `ETIMEDOUT`，复用现有 retry classifier，把它归为可重试 transport error。该 PR 不新增 partial-output replay 或 turn-level terminal event。

### #5845 — stream idle timeout env override

- **配置入口**：新增 `QWEN_STREAM_IDLE_TIMEOUT_MS`，解析为非负整数毫秒；非法值忽略并通过 debug logger 记录。
- **优先级**：显式 `ContentGeneratorConfig.streamIdleTimeoutMs`（包括 0 禁用）> env > 默认 `120000`。
- **边界**：该 env 只提供 OpenAI-compatible stream inactivity timeout 的默认值，不改变用户主动 abort、partial-output recovery 或 retry classifier 的语义。

### #8862/#8893 — OpenAI API log retention

- **配置入口**：`settingsSchema.ts` 与 VS Code companion schema 新增 `model.openAILogRetentionDays`，默认 7 天；设置为 `0` 时保留约 1 小时内文件，作为“尽快清理历史日志”的安全下限。
- **清理实现**：`cleanupOldOpenAILogs` 只按 OpenAI API 日志 writer 的文件名模式匹配，删除超过 cutoff 的日志文件；非匹配文件、目录和其它工具产物不处理。
- **调度边界**：`scheduler.ts` 为 OpenAI 日志目录维护独立 marker；marker stale 或缺失时补偿运行，避免被通用 tmp marker 掩盖。自定义日志目录只使用用户/默认保留策略，不继承内部 tmp 目录策略。#8893 的 non-interactive queue 按目录去重、串行扫描，退出时 best-effort abort/drain。
- **验证**：housekeeping focused tests 覆盖默认 7 天、`0` 约 1 小时、writer-owned 匹配、marker catch-up、自定义目录策略、non-interactive dedupe/FIFO/abort 与清理失败不阻断启动。

### #3495 — apiKey 跨重启保留

- **save/restore 机制**：`modelsConfig.ts:syncAfterAuthRefresh` 在调用 `applyResolvedModelDefaults` 前保存当前 `apiKey` 和 `generationConfigSources['apiKey']`，apply 后若被清空则恢复。三层守卫——`isUnchanged = (previousAuthType===authType && model===modelId && !isProviderChanged)`；`hasBeenApplied = baseUrl.source==='modelProviders'`；`isProviderChanged = hasBeenApplied && (apiKeyEnvKey!==resolved.envKey || baseUrl!==resolved.baseUrl)`。
- **防跨 provider 泄漏**：切换 modelId → `isUnchanged=false`（不恢复）；同 modelId 但 envKey/baseUrl 变更 → `isProviderChanged=true`（不恢复）；冷启动 `previousAuthType=undefined` → `isUnchanged=false`（不复用陈旧 key）。
- **source-kind 无关**：恢复时不做 kind 白名单过滤，靠四维比较保证「同 provider 即安全」。
- **测试**：`modelsConfig.test.ts` 新增 11 条用例，覆盖 restart 场景（settings/CLI/env/programmatic key 保留）、cross-provider 阻断（不同 modelId/envKey 变更/baseUrl 变更/无 envKey+baseUrl 变更）、冷启动不保留。

### #3623 — OpenAI-compat auth status 识别

- **四路分类**：`handler.ts:showAuthStatus` 在 `AuthType.USE_OPENAI` 分支下依次判定 `isActiveOpenRouter`/`detectedCodingPlanRegion`/`isActiveStandard`/通用 `activeConfig`，互斥 `else if`。活动 provider 由 `activeConfig = modelName ? openAiProviders.find(c => c.id === modelName) : openAiProviders[0]` 确定。
- **通用 OpenAI-compat 分支**：无 `envKey` 时兜底检测 `OPENAI_API_KEY` / `settings.env['OPENAI_API_KEY']` / `settings.security.auth.apiKey`（新增 BYOK 兜底）；有 key → 打印 `OpenAI-compatible Provider` + baseUrl；无 key → `(Incomplete)`。
- **接口补齐**：`MergedSettingsWithCodingPlan` 新增 `security.auth.apiKey/baseUrl` 字段。防陈旧误报：`hasCodingPlanMetadata` 增加 `!modelName` 守卫。
- **测试**：`status.test.ts` 新增 14 条用例，涵盖 `OPENAI_API_KEY`/自定义 envKey/settings BYOK/envKey 缺失 Incomplete/无关 provider baseUrl 不泄漏/陈旧 Coding Plan 元数据不干扰等场景。

### #3624 — 交互菜单 API Key/BYOK

- **菜单扩展**：`handler.ts:runInteractiveAuth` 的 `InteractiveSelector` 选项新增 `{value:'api-key', label:'API Key', description:'Bring your own API key'}`；`auth.ts` 注册 `apiKeyCommand`（`command:'api-key'`）子命令。
- **handleApiKeyAuth 二级菜单**：`Alibaba Cloud ModelStudio Standard` → `handleAlibabaStandardApiKeyAuth()`：`promptForStandardRegion`（4 个 `ALIBABA_STANDARD_API_KEY_ENDPOINTS` 区域）→ `promptForKey`（掩码输入）→ `promptForModelIds`（逗号分隔、去重、默认 `qwen3.5-plus,glm-5,kimi-k2.5`）→ 持久化 `env.DASHSCOPE_STANDARD_API_KEY` + `modelProviders.openai`（过滤旧 Standard/Coding Plan）+ 清理陈旧 Coding Plan 状态。`Custom API Key` → 打印 model-providers 文档链接。
- **输入原语重构**：`promptForAuthKey` 泛化为 `promptForInput(promptText, {mask?, defaultValue?})`（raw-mode 逐字符；`mask` 控制回显 `*`；空输入回落 `defaultValue`）；`promptForKey` = 掩码版包装。
- **工具函数提取**：`createMinimalArgv` 和 `loadAuthConfig` 抽为顶层函数，消除 `handleQwenAuth` 中的重复代码。

### #4255 — daemon 设备流（device-flow PKCE）

- **PKCE S256**：`qwenOAuth2.ts:generateCodeVerifier` = `crypto.randomBytes(32).toString('base64url')`；`generateCodeChallenge` = `sha256(verifier).digest('base64url')`；`generatePKCEPair` 组合二者。`QwenOAuthDeviceFlowProvider.start` 以 `code_challenge + S256` 调 `requestDeviceAuthorization`，返回含 `BrandedSecret` 包裹的 `deviceCode/pkceVerifier`。
- **BrandedSecret 令牌脱敏**：`deviceFlow.ts` 中 `SECRET_BRAND: unique symbol` + `Object.freeze({toString/toJSON/[Symbol.toPrimitive] → '[redacted]'})` + `WeakMap` 存真值，唯一取回路径 `unsafeRevealSecret`。6 条 leak-path 测试守护（`JSON.stringify`/`String()`/模板字符串/`+`/`.length`/`Number()`）。
- **DeviceFlowRegistry 状态机**：per-providerId 单例 + `inFlightStarts` Promise map 并发合并；daemon 自驱轮询（间隔 `intervalMs`，`slow_down` 自动 ×1.5）；`transitionTerminal` 收口所有终态转换；`toPublicView` 终态丢弃 `userCode`；`TERMINAL_GRACE=5min` 窗口后清理。
- **凭据原子落盘**：`cacheQwenCredentials` 先写 `temp(0o600)` → `chmod(0o600)`（POSIX 失败即硬错误）→ `rename` 原子替换 → `clearCache()`。`signal` 从 registry 透传到 `fs.writeFile`，配合 `DEVICE_FLOW_PERSIST_TIMEOUT_MS=30_000`。
- **4 路由门控**：`POST/GET/:id/DELETE` 均 `mutate({strict:true})`；`GET /workspace/auth/status` bearer-only（不含 userCode）。`GET /:id` 叠加 `callerIsDeviceFlowInitiator` 按 `X-Qwen-Client-Id` 脱敏非发起者。`sanitizeForStderr` 覆盖 ASCII C0/C1 + Unicode 仿冒控制符（`U+200B-200F/2028-2029/202A-202E/2066-2069/FEFF`）。
