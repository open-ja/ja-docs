---
title: 变更日志与 v0.3.7 升级指南
description: Ja 0.3.7 变更日志（纯 JDK JSON、统一 ja_schema_meta、5 表 ACID WAL v2、23 个共享 Ja*Properties、ImageContent URL、Starter 元数据与优雅停机排空）及历史版本对照。
---

<!-- @author kongweiguang -->

## v0.3.7 (2027-01-01)

全面收敛为纯 JDK JSON + **5 表 ACID WAL v2** 架构（**18 个 Maven Reactor 工程 / 17 个子模块，66 个签名构件 / 132 文件**）：统一 `ja_schema_meta` 元数据表、SQL 下推索引与物理 WAL 压缩、多模态 `ImageContent.url(...)`、**23 个共享 `Ja*Properties`**（`ja-starter-common`）、Spring 配置元数据与优雅停机排空，并完成安全/SSRF/虚拟线程去 Pin 化与真实 Magpie / PG16 / MySQL 8.4 / Redis 7 全链路验收。

### 新增
- **统一元数据表与 WAL 物理压缩（`ja-core`、`ja-store-jdbc`、`ja-skills`）**：
  - 将各组件独立的版本表统一收敛为 `ja_schema_meta (component VARCHAR(64) PK, schema_version INT, updated_at BIGINT)`，由 `agent-store`（v2）与 `agent-skills` 共用。
  - `ja_session_index` 扩展 `version`、`tip_entry_id`、`active_run_id` 与 `metadata_json` 列及 5 个二级索引，支持 SQL 下推查询 `listSessionSnapshots`、`listPendingWorkSessionIndex`、`listOpenSuspensionSessionIndex`、`listArchivedSessionIndexBefore` 与 `listChildCandidateSessionIndex`。
  - `StateMachineAgentStore` 新增自动物理 WAL 压缩（`state-checkpoint`）、单遍 WAL 回放、PostgreSQL 事务级 `idle_in_transaction_session_timeout` 与数据库时钟对齐，并通过 `tryWithSessionLock` 统一 `FOR UPDATE SKIP LOCKED` 抢占。
- **自包含 5 表 ACID WAL v2 JDBC 存储（`ja-store-jdbc`）**：统一为 `ja_schema_meta`、`ja_session_index`、`ja_session_wal`、内联 `payload_bytes` 的 `ja_session_attachment` 与 `ja_tool_output`（`JdbcToolOutputStore`），同时保留自定义 `AttachmentBlobStore` Bean 扩展能力。
- **多模态 `ImageContent.url(...)`（`ja-ai`、`ja-protocol`）**：OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 `ja-protocol` 原生支持外部 HTTP(S) 图片 URL，并经无 DNS 阻塞 `ImageUrlValidator` / `ProtocolMediaGuard` 校验与查询串脱敏。
- **Starter 元数据与运维生命周期（`ja-starter-common`、`ja-spring-boot-starter`、`ja-solon-starter`）**：
  - 抽取 `ja-starter-common` 统一复用全部 **23** 个 `Ja*Properties`。
  - 新增 `META-INF/additional-spring-configuration-metadata.json`（28 个配置组、152 项属性）与 `SpringConfigurationMetadataContractTest`。
  - 抽取脱敏探针 `JaHealthProbe`（查询 `ja_schema_meta WHERE component = 'agent-store'`，异常仅输出 ANSI `sqlState` 与 `errorCode`）。
  - 新增优雅停机排空 `JaRuntimeDrainLifecycle`（Spring Boot `SmartLifecycle`）与 `preStop()`（Solon）；暴露 `AgentSseBridge.activeConnectionCount()` 并自动绑定 SSE / 沙箱活跃指标。
  - 新增 `ja.agent.redis.permit-renew-interval`（`JaRedisProperties`、`JaRedisSupport` 与 Solon `JaPropertiesBinder`）。

### 变更与修复
- **纯 JDK JSON 与精简架构**：移除自研 `JsonValue` AST（全面切换为 Jackson Databind 驱动的 `Map<String, Object>` / `List<Object>` / `JsonMaps`）；移除独立模块 `ja-blob-s3` 与 `ja-skills-jdbc`（JDBC 技能源并入 `ja-skills`）；移除冗余 `ServiceLoader` SPI（`ProviderRegistryFactory` / `DefaultProviderRegistryFactory` 与 `ToolObjectScanner`）；`ja-store-jdbc` InnoDB 写事务降至 `READ COMMITTED`；拆分 `ExternalPostgresDatabaseIT` 实现 PG16 / MySQL 8.4 CI 零跳过。
- **安全与虚拟线程去 Pin 化**：清空 NetworkNT 默认 `SchemaLoaders` 并启用 256 条 LRU 缓存；`AskUserTool` 递归禁用 `$ref`/`$dynamicRef`/`$recursiveRef`/`$id`/`$schema`；统一 `ImageUrlValidator` 与 `ProtocolMediaGuard` 阻止 `.local`/`.internal`/无点主机名；`OkHttpTransport` 跨源重定向自动剥离敏感请求头；`OkHttpStreamableTransport` 增加 DNS 层 SSRF 校验；核心、Redis、Skills、MCP 与沙箱全面以 `ReentrantLock`/`Condition` 替代 `synchronized`。
- **本地存储、核心与协议硬化**：`LocalStorageBundle` 级联删除 Blob 与工具输出、对称 50 MiB 上限与 SHA-256 校验；修复 `PrepareToolsPhase` 非 `ask_user` `InputSubmission` 参数叠加与校验、`RunTransitionRules.evaluateRenew` 单调租约、`ReadToolOutputTool` 64 KiB UTF-8 截断、`GoogleGeminiProvider.sanitizeSchema` 上下文感知与 nullable 转换、`ja-protocol` 流式会话 `turn.started`/`turn.end` 与重放收口、`DockerSandboxFiles` `onTaint` 接线与沙箱工具异步卸载至虚拟线程。

### 从 `0.3.6` 升级至 `0.3.7` 迁移要点

| 变更维度 | `0.3.6` 写法 / 行为 | `0.3.7` 新写法 / 行为 |
| --- | --- | --- |
| Maven 版本坐标 | `0.3.6`（19 工程 / 18 子模块） | **`0.3.7`**（18 工程 / 17 子模块，66 签名构件） |
| JSON 表达 | `JsonValue` / `JsonObject` AST | 纯 JDK `Map<String, Object>` / `List<Object>` / `JsonMaps` |
| JDBC Schema | 12 表 / `ja_schema_version` | **5 表 ACID WAL v2** / 统一 `ja_schema_meta`（内联附件 BLOB + `ja_tool_output`） |
| 外部 Blob / Skills JDBC | `ja-blob-s3` / `ja-skills-jdbc` 独立模块 | 已移除；JDBC 模式自带内联附件与 `JdbcToolOutputStore`，Skills JDBC 位于 `ja-skills` |
| Starter 属性类 | 双框架各自维护 25 个 `Ja*Properties` | 由 **`ja-starter-common`** 共享 **23** 个 `Ja*Properties`（附完整 Spring 元数据） |

## v0.3.6 (2026-12-30)

Phase 13 正式发布：新增 `ja-protocol` 多协议转接器模块（当前精简后为 **18 个 Maven Reactor 工程 / 17 个子模块，66 个签名构件 / 132 文件**）、延迟工具搜索（BM25 + Prompt Cache 前缀锚定）、可插拔协议流底座 `WireEventTranslator`、**23 个共享 `Ja*Properties`**（经 `ja-starter-common` 由 Spring Boot 与 Solon 1:1 复用）以及 **5 表 ACID WAL v2** 存储架构。

### 新增与核心能力（Phase 13）
- **新增 `ja-protocol` 多协议转接器模块**：零 Web 框架依赖，提供 `ProtocolAdapter`、`ProtocolAdapterRegistry`、`ProtocolAdapters`、`ProtocolMediaPolicy`、`ProtocolMediaGuard` 与 `ProtocolErrorPayload`，内置 **5 套协议适配器**——OpenAI Chat Completions（`openai-chat`）、Anthropic Messages（`anthropic-messages`）、Google Gemini（`google-gemini`）、AG-UI 1.0（`ag-ui`）与 Vercel AI SDK UI Message Stream v1（`vercel-ai-sdk`），5 套适配器统一暴露 `requestConverter()`（`parse(String)` / `toRunRequest(...)`）。
- **延迟工具搜索（Deferred Tool Search）**：新增 `@JaTool(deferred = true, tags = ...)`、`ToolFlags.deferred` / `tags`、`ToolSearchOptions`、`ToolSearchStrategy`、纯 JDK 字段加权 **`Bm25ToolSearchStrategy`**（支持驼峰/下划线 + CJK unigram/bigram 分词与 DAG 记忆化 Schema 索引）、内置 **`ToolSearchTool`**（`tool_search`）、零 DDL `RunCheckpoint.discoveredTools` 持久化、`AccessScope` 交集校验，以及 **`AnthropicMessagesProvider`** 的 Prompt Cache 前缀锚定（`stableToolPrefixCount`）。
- **可插拔协议流底座与外部记忆钩子**：新增 **`WireEventTranslator`**、**`WireTranslationSession`**、**`WireSessionContext`**（含 **`WireHistoryLookup`**，防止高速模型先完成导致空 SSE 流）、**`WireCompletionContext`**、**`WireFrame.Kind`**（`NAMED_EVENT` / `DATA` / `RAW_DATA` / `COMMENT`）与 5 参 `EventDelivery.open(..., WireEventTranslator)`；`TurnContext` 新增 **`turnInputMessages()`** 与 **`latestUserText()`**；`AgentRuntime.Builder` 新增可配置 **`contributorTimeout(Duration)`**（`ja.agent.context.contributor-timeout`）。
- **MCP 配置升级与注解解析（`ja-mcp`）**：统一为 **`McpServerConfig.http(id, uri)`** 与 **`McpServerConfig.builder(id, uri)`**，新增 **`deferTools(boolean)`**、**`trustReadOnlyAnnotations(boolean)`** 及 **`McpToolAnnotations`** 解析。
- **双框架 Starter 增强（`ja-spring-boot-starter` / `ja-solon-starter`）**：Spring Boot 与 Solon 1:1 镜像 **25 个 `Ja*Properties`** 配置类，新增 `ja.agent.tool-search.*`（`JaToolSearchAutoConfiguration`）、`ja.agent.context.contributor-timeout`（`JaContextProperties`）与 `ja.agent.protocol.*`（`JaProtocolAutoConfiguration` + **`ProtocolSseBridge`**，不强占默认 HTTP 路由）。

### 持久化与内核硬化
- **MySQL 8+ 与 12 表 JDBC 深化（`ja-store-jdbc`）**：MySQL 方言明确面向 **MySQL 8+**（`ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin`，不支持 MariaDB）；`ja_tool_intent` 新增独立可空 `projected_result_json` 与 `NOT NULL tool_origin_json`；`ja_checkpoint` 规范化持久化 `(tenant_id, user_id, session_id, run_id, revision, payload_json, updated_at_ms)`；优化树形会话血缘查询为数据库侧 **递归 CTE（Recursive CTE）**，并加固 Schema 校验与迁移边界。
- **JSONL 本地存储原子提交与分段锁硬化（`ja-store-local`）**：加固 `JsonlAgentStore` 原子写入提交、尾行截断恢复与按会话粒度分段锁（Striped Lock），消除高并发写争用与重启残留半行风险。
- **运行时、事件交付与分布式修复**：修复 `EventDelivery` 终态 TOCTOU 竞态与流中途连续序号断层检测（`DeliverySequenceTracker`）、`DefaultAgentRun` 全部 31 种 `AgentEvent`（28 里程碑 + 3 非里程碑）游标追踪、`PrepareTurnPhase` 外置附件零 BLOB IO 解码（`MessageCodec.fromJsonWithoutAttachments`）、`ExtensionRegistry` 动态 MCP 工具/提示分段重名冲突拦截、`RedisExecutionAdmission.acquireLease` 冷启动误超时，以及 Spring/Solon `AgentSseBridge` 响应头顺序与超时收口一致性。
- **发布工程**：Maven Central 签名校验升级至 **70 个签名构件（140 文件）**。

### 从 `0.3.5` 升级至 `0.3.6` 迁移要点

| 变更维度 | `0.3.5` 写法 / 行为 | `0.3.6` 新写法 / 行为 |
| --- | --- | --- |
| Maven 版本坐标 | `0.3.5`（18 工程 / 17 子模块） | **`0.3.6`**（19 工程 / 18 子模块，新增可选模块 `ja-protocol`） |
| MCP HTTP 配置构造 | `new McpServerConfig(id, uri)`（旧 2 参构造已移除） | **`McpServerConfig.http(id, uri)`** 或 **`McpServerConfig.builder(id, uri)...build()`**（支持 `.deferTools(...)` / `.trustReadOnlyAnnotations(...)`） |
| 延迟工具搜索与协议桥接 | — | 按需开启 `ja.agent.tool-search.enabled=true` 或引入 `ja-protocol` + 注入 **`ProtocolSseBridge`** |
| JDBC / MySQL 约束 | 12 表零 BLOB | 需确保 MySQL 版本为 **MySQL 8+**（不支持 MariaDB），并核对 `ja_tool_intent`（`projected_result_json` / `tool_origin_json`）与 `ja_checkpoint` 表结构 |

## v0.3.5 (2026-12-29)

### 架构与模块重组（18 个 Reactor 工程 / 17 个子模块）
- **统一短坐标与正交分层**：所有子模块去掉冗余 `agent-` 前缀，包名与 ArtifactId 严格对齐（`ja-core`、`ja-store-local`、`ja-store-jdbc`、`ja-blob-s3`、`ja-sandbox-core`、`ja-sandbox-docker`、`ja-sandbox-k8s`、`ja-skills`、`ja-skills-jdbc`、`ja-mcp`、`ja-observability`、`ja-redis`、`ja-spring-boot-starter`、`ja-solon-starter`、`ja-testkit`）。
- **新增 4 大模块**：
  - **`ja-store-local`**（`LocalStorageBundle`、`JsonlAgentStore`、`LocalFileAttachmentBlobStore`、`LocalFileToolOutputStore`，单个 64 位 SHA-256 哈希目录）；
  - **`ja-blob-s3`**（`S3AttachmentBlobStore`，兼容 S3/OSS/COS/MinIO，支持 `resolveStorageKey`、`deleteByPrefix`、SHA-256 与 `maxObjectBytes` 校验）；
  - **`ja-sandbox-k8s`**（`KubernetesSandboxProvider`、`KubernetesSandboxBackend`，基于 Fabric8 + `ManagedSandboxProvider`）；
  - **`ja-redis`**（`RedisOptions`、`RedisLiveEventChannel` 含 `JedisPubSubBridge` `disconnect()` + `onUnsubscribe` 对账 + `PING` 看门狗、`RedisExecutionAdmission` 含 Redis `TIME` Lua + `EVALSHA`）。
- **Starter 统一存储配置与类重命名**：移除旧版 `ja.agent.store.*`，统一为 **`ja.storage.mode`**（`auto` | `jdbc` | `local` | `ephemeral`，优先级 `JDBC > LOCAL > EPHEMERAL`）、`ja.storage.local.dir`（`./ja-data`）、`ja.storage.jdbc.auto-install-schema`（`false`），并新增 `ja.agent.redis.*`、`ja.agent.guardrail.*`、`ja.agent.tool-output.offload.*`、`ja.agent.blob.s3.*` 配置组。类重命名：`WorkspaceExtension` → `SandboxExtension`、`LocalWorkspaceProvider` → `LocalSandboxProvider`、`DockerWorkspaceProvider` → `DockerSandboxProvider`、`JaAgentHealthIndicator` → `JaHealthIndicator`、`JaAgentSolonPlugin` → `JaSolonPlugin`。

### Phase 11 & 12 生产硬化与破坏性清理
- **三层内容与工具守卫**：新增 **`InputGuardrail`** 与 **`OutputGuardrail`**（内置提示词注入、PII 脱敏、长度上限与有界输出重试）。
- **工具输出卸载与无状态 Blob**：新增无状态 **`BlobToolOutputStore`**、`AttachmentBlobStore.{resolveStorageKey,deleteByPrefix}`、`OffloadingToolOutputProjector` 与内置 **`ReadToolOutputTool`**。
- **12 表 JDBC 与零 DB BLOB**：`ja-store-jdbc` 扩展至 **12 表**（`ja_schema_version` + 11 业务表），新增 **`ja_run_command`**（`STEER` / `FOLLOW_UP` / `PAUSE` / `RESUME` 执行前排空、事务化拒收与 `FinishRun` 原子校验）、标量列 `estimated_cost_currency`/`estimated_cost_amount` + `idx_ja_run_cost`、`ja_session` + `ja_run` 上的 **`FOR UPDATE SKIP LOCKED`**；附件载荷彻底移出数据库。`ja_skill` 表新增必填 `updated_at_ms BIGINT NOT NULL`。
- **暂停与外部工具执行**：新增 **`RunState.PAUSED`**、**`SuspensionKind.EXTERNAL_CALL`** 与 **`ToolExecutionTarget.EXTERNAL`**。
- **韧性与多副本硬化**：`ManagedSandboxProvider` 新增 `destroyOnClose(boolean)` 与原子 `SandboxStateStore.putIfAbsent`/`deleteIfMatches`；`ExecutionAdmission` 新增 `activeLocalRuns()`/`activeLocalTools()`；`AccessScope` 彻底 fail-closed（移除 `fromLegacyAllowlist`）；恢复扫描启用 jitter + shuffle + `SKIP LOCKED`；租约续期改为共享 `SegmentLease` 定时器派发虚拟线程；清理移除 9 个历史遗留构造函数。

### 从 `0.3.4` 升级至 `0.3.5` 对照表

| 变更维度 | `0.3.4` 旧写法 | `0.3.5` 新写法 |
| --- | --- | --- |
| 模块坐标 | `ja-agent-*` | 短坐标：`ja-core`、`ja-store-jdbc`、`ja-store-local`、`ja-blob-s3`、`ja-sandbox-core`、`ja-sandbox-docker`、`ja-sandbox-k8s`、`ja-skills`、`ja-skills-jdbc`、`ja-mcp`、`ja-observability`、`ja-redis`、`ja-spring-boot-starter`、`ja-solon-starter`、`ja-testkit` |
| 扩展与 Starter 包名 | `ja.agent.{store.jdbc,store.local,workspace,mcp,skills,observability,spring,solon,testkit}` | `ja.{store.jdbc,store.local,sandbox,mcp,skills,observability,spring,solon,testkit}` |
| 沙箱与 Starter 类名 | `WorkspaceExtension` / `LocalWorkspaceProvider` / `DockerWorkspaceProvider` / `JaAgentHealthIndicator` / `JaAgentSolonPlugin` | **`SandboxExtension`** / **`LocalSandboxProvider`** / **`DockerSandboxProvider`** / **`JaHealthIndicator`** / **`JaSolonPlugin`** |
| Starter 存储 YAML | `ja.agent.store.*` | **`ja.storage.*`**（`mode: auto \| jdbc \| local \| ephemeral`） |
| JDBC 表结构 | 10 表（含 BLOB） | **`ja_schema_version` + 11 表共 12 表（零 DB BLOB + `ja_run_command`）** |

## [0.3.4] — 2026-12-24（StdioMcpClient 闭环与动态版本化 RunProfile）

### 新增
- **完整 stdio MCP 客户端与共享协议层（`ja-agent-mcp`）**：新增 **`StdioMcpClient`**（实现 `McpClient` / `McpResourceClient` / `McpPromptClient`）、**`McpServerConfig.stdio(...)`**（百分号编码不透明 `stdio:<id>` URI）、**`McpExtension.stdio(...)`**（`ResourceOwnership.OWNED`）、`McpClient.environmentFingerprint()`、`StdioMcpTransport.environmentFingerprint()`、共享组合类 `McpProtocolOperations` / `McpExchange`，以及绑定具体 `ProcessGeneration` 的 `StdioSession`（单代单次握手与重启后工具 Schema 漂移拦截）。
- **共享 `AgentRuntime` 与动态版本化 `RunProfile`（`ja-agent-core`）**：新增 **`RunProfileResolver`** SPI、**`InMemoryRunProfileRegistry`**（原子不可变快照、同版本不可变、历史版本保留与租户撤销 tombstone）、**`ProfileCeiling`**、三态 **`AccessScope`**（`ALL` / `NONE` / `ONLY`）、声明式 **`ApprovalConstraints`** 与 **`ApprovalPolicy.tighten(...)`**、纯动态 `AgentRuntime` 模式，以及作用域诊断 `validateProfile(SessionKey, String)` / `describeProfile(SessionKey, String)`。

### 变更与关键修复
- `RunProfile`、`RunProfileSnapshot`、`RunFingerprints`、`StoreRecordCodec` 兼容扩展 `version`、`toolScope`、`mcpServerScope`、`contextPolicy`、`approvalConstraints`、`maxTurns` 与 `fingerprintVersion`（**零 JDBC DDL 变更**，兼容读取并校验旧 v2 快照）。
- `RecoveryValidator` 拆分“pinned 历史定义校验”与“当前 active 授权/上限校验”（删除或撤权即 fail-closed，暂态故障返回非终态 `PROFILE_RESOLVER_UNAVAILABLE`）；`DefaultSubRunExecutor` 改为按 `SessionKey` 解析并继承/收紧父级约束与真实版本。
- 统一 HTTP 与 stdio JSON-RPC 信封校验及 ID 匹配（防 `"01"` 类非规范 ID 误匹配），将预执行协议错误（`-32700` / `-32600` / `-32601` / `-32602`）标为确定拒绝，将内部/未知错误（`-32603` / `-32000..-32099`）标为 `OUTCOME_UNKNOWN`。
- 根治空集合权限变全放行问题，移除 `AgentSession` 中所有 `resolveProfileOrDefault` 静默回退，在 `ToolBatchPreflight` 强制运行 `ApprovalArgumentProjector` 脱敏底线，将 per-run `effectiveApprovalPolicy` / `effectiveContextPolicy` / `effectiveMaxTurns` 贯穿至 `RequestPlanner` / `RunEngine` / `ToolBatchPreflight` / `ToolBatchExecutor` / durable abort，并拆分 caller-request 指纹以保证 Profile 热更新后同 `operationKey` 重试不冲突。

## [0.3.3] — 2026-12-24（统一架构与生产硬化正式版）

### 新增
- **运行时生命周期与治理**：`RuntimeState`（`RUNNING` / `DRAINING` / `CLOSING` / `CLOSED`）、两阶段优雅 **`AgentRuntime.drain(Duration) -> DrainResult`**、`ExecutionAdmissionController.tryAcquireRun(String)`、有界 **`PendingQueuePolicy`**（默认 `64` 条 / `2 MiB`）、**`CostPolicy`**（`TRACK_IF_AVAILABLE` / `REQUIRE_PRICING`）、`AgentSession.startWithProfileDefaults(ProfileRunRequest)` 与 **`JaErrorCode.RUN_ADMISSION_OUTCOME_UNKNOWN`（`C0409`）**。
- **耐久取消、游标与 Schema 版本表**：`CancellationIntent`、`CancelRequest`、`CancelResult`、`LeaseStatus`（`RENEWED` / `CANCEL_REQUESTED` / `FENCE_LOST`）、`RenewResult`、`RecoveryCursor`、`DueSuspensionCursor`、`RetentionBatchResult`、`ja_schema_version`（`'agent-store'` / `'agent-skills'`）、`JdbcAgentSchema.ddlScript(JdbcDialect)`、`JdbcSkillSchema.ddlScript(Dialect)`。
- **AI 传输与流式契约**：**`ModelEventSink`** 与 3 参 `ModelProvider.stream(req, cancel, ModelEventSink)`、**`OkHttpTransportOptions`**（`10s/120s/30s/null/128/64/16/5m`）、`RetryPolicy.evaluate(RetryContext) -> RetryDecision`、可空 `ToolCall.thoughtSignature`。
- **权威事件交付**：`DeliveryMode`（`REPLAY` | `LIVE`）、`LiveRunEvent`、`JournalCatchUpCoordinator`、`EventDeliveryOptions`；`EventDelivery.parseCursor` 同时兼容双游标与纯非负整数 journal 游标。
- **安全、隔离与可观测性**：密封 **`ToolOrigin`**（`Local` / `Extension` / `Mcp`）、MCP `DispatchState` / `McpEndpointPolicy` / `onSnapshotChanged`、Skills `onSnapshotChanged`、`WorkspacePolicy.maxScannedEntries`（`10_000`）、**`DockerSecurityPolicy`**（`--cap-drop=ALL`、`no-new-privileges`、`--pids-limit=256`、`network=none`）、`OtelExecutionTraceBridge` 自动装配以及 **7 项新增实时运维指标**（总计 **37 项**）。
- **Starter 与发布工程**：`ModelRouteResolver`、四协议 + `base-url` 统一路由（启动期无条件拦截旧 `endpoint` / `model-endpoint` 属性，含空白值与 Solon 字面量键）、`anonymous` / `model-anonymous` 匿名本地端点支持、`ja.agent.store.type=jdbc`（默认 `auto-install-schema=false`）、三态 `Boolean autoRecovery`、`model.temperature`、`http.*`、`sse.max-timeout`、`JaAgentHealthIndicator`（支持 `Supplier<AgentRuntime>` 热切换）、`EventDelivery.publishLive`（跨代并发单调有序发布）、`ModelProvider.hasCredential`（独立摘要 Provider 凭据校验同源）、`AgentExtension.borrowed(...)`、多币种 `RunStateSummary`（JDBC 单一 `REPEATABLE READ` 只读快照）、`AgentSession.cancel`/`cancelChild` 与 `StoredRun.effectiveState()`，以及 `publish.yml` 单次构建签名 + GPG 校验 + SHA-256 清单 + Sonatype Central Bundle 上传轮询。

### 变更与关键修复
- `RunBudget.effectiveCostPolicy()` 在设置 `maxCost` 时自动升级为 `REQUIRE_PRICING`；`ModelProperties.credentialId` 默认为 `null`；`OkHttpStreamableTransport` 默认禁重定向；`McpServerConfig.toString()` 脱敏请求头。
- `QueueDrainMode` 迁移至 `io.github.kongweiguang.ja.agent.run`；`DefaultEventStream` 终态信号与 256 条历史缓冲解耦；`GoogleGeminiProvider` 要求显式终态 `finishReason`（提前 EOF 报 `C0200`）；`EventDelivery` 越过已恢复历史 `run.suspended` / `tool.outcome_unknown` 直达权威 DB 状态。
- 修复 `RunRecoveryScanner` 扫描边界稳定性、HITL 定时器精确 future 级重验防竞态、Owned 扩展全事务失败清理防误关、并发取消期间租约续期与 `OUTCOME_UNKNOWN` 并存防护，以及命令超时钳制；`AgentSession.cancel` 在落盘前统一脱敏取消原因。

### 从 `0.3.0–0.3.2` 迁移对照表

| 变更维度 | `0.3.0–0.3.2` 旧写法 | `0.3.3` 新写法 |
| --- | --- | --- |
| 扩展与 Starter 根包名 | `ja.{store.jdbc,skills,mcp,observability,spring,solon}` | **`ja.agent.{store.jdbc,skills,mcp,observability,spring,solon}`** |
| Store 实现类 | `InMemorySessionStore` / `JsonlSessionStore` / `JdbcSessionStore` | **`InMemoryAgentStore`** / **`JsonlAgentStore`** / **`JdbcAgentStore`** |
| Builder 注入存储 | `.sessionStore(store)` | **`.store(store)`** |
| 发起带幂等键运行 | `session.prompt(text, opKey)` | **`session.start(RunRequest.builder().text(text).operationKey(opKey).build())`** |
| 结构化运行返回 | `StructuredAgentRun<T>` / `.structuredResult()` | 统一 **`AgentRun<T>`** / **`.result()`** |
| HITL 审批挂起与恢复 | `agent.approval.*` / `pendingApprovals()` / `resume(...)` | **`agent.suspension.*`** / **`openSuspension(runId)`** / **`submitSuspension(...)`** |
| `QueueDrainMode` 包路径 | `ja.agent.internal.QueueDrainMode` | **`ja.agent.run.QueueDrainMode`** |
| JDBC 表结构 | 6 张旧表 | **`ja_schema_version` + 10 张统一新表**（遇旧表拒绝启动） |

## [0.3.2] — 2026-12-22
- 新增三层渐进式上下文压缩（`ObservationPruner` / `CompactionPlanner` / `ContextOverflowClassifier` / `UsageAnchor`）。

## [0.3.1] — 2026-12-22
- 新增 `ja-agent-solon-starter` 与官方 `SKILL.md`。

## [0.3.0] — 2026-12-22
- 首个发布至 Maven Central 的纯 Java 21 后端 Agent 运行时版本（7 个初始库模块）。
