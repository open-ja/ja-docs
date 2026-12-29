---
title: 变更日志与 v0.3.5 升级指南
description: Ja 0.3.5 变更日志（18 工程 4 大正交分层、12 表 JDBC 零 BLOB、S3/Local/K8s/Redis、Phase 11/12 硬化与移除 9 个旧构造）及历史版本对照。
---

<!-- @author kongweiguang -->

## [0.3.5] — 2026-12-29（4 层模块重组与 Phase 11 / 12 生产闭环）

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
