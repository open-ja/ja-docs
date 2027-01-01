---
title: Changelog & v0.3.7 Migration
description: Ja 0.3.7 changelog (pure-JDK JSON, unified ja_schema_meta, 5-table ACID WAL v2, 23 shared Ja*Properties, ImageContent URLs, Spring metadata & graceful drain) and prior release notes.
---

{/* @author kongweiguang */}

## v0.3.7 (2027-01-01)

Consolidates Ja onto pure-JDK JSON and the self-contained **5-table ACID WAL v2** architecture (**18 Maven reactor projects / 17 child modules, 66 signed artifacts / 132 files**), unifies `ja_schema_meta` across `ja-store-jdbc` and `ja-skills`, adds SQL-pushed-down index queries and automatic physical WAL compaction, introduces multimodal `ImageContent.url(...)`, consolidates **23 shared `Ja*Properties`** via `ja-starter-common` with Spring configuration metadata and graceful drain lifecycle, and completes security, SSRF, virtual-thread, and real-world Magpie / PG16 / MySQL 8.4 / Redis 7 verification.

### Added
- **Unified schema metadata & physical WAL compaction (`ja-core`, `ja-store-jdbc`, `ja-skills`)**:
  - Replaced per-component version tables with unified `ja_schema_meta (component VARCHAR(64) PK, schema_version INT, updated_at BIGINT)` shared by `agent-store` (v2) and `agent-skills`.
  - Expanded `ja_session_index` with `version`, `tip_entry_id`, `active_run_id`, and `metadata_json` plus five secondary indexes enabling SQL-pushed-down `listSessionSnapshots`, `listPendingWorkSessionIndex`, `listOpenSuspensionSessionIndex`, `listArchivedSessionIndexBefore`, and `listChildCandidateSessionIndex`.
  - Added automatic physical WAL compaction (`state-checkpoint`) in `StateMachineAgentStore`, single-pass WAL replay, PostgreSQL transaction-local `idle_in_transaction_session_timeout` + DB clock alignment, and unified `FOR UPDATE SKIP LOCKED` claim handling via `tryWithSessionLock`.
- **Self-contained 5-table ACID WAL v2 JDBC store (`ja-store-jdbc`)**: Consolidated persistence onto `ja_schema_meta`, `ja_session_index`, `ja_session_wal`, `ja_session_attachment` (inline `payload_bytes`), and `ja_tool_output` (`JdbcToolOutputStore`), while preserving custom `AttachmentBlobStore` bean extensibility.
- **Multimodal `ImageContent.url(...)` (`ja-ai`, `ja-protocol`)**: Added external HTTP(S) image URL support across OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and `ja-protocol` with DNS-free syntactic SSRF checks (`ImageUrlValidator` / `ProtocolMediaGuard`) and query-string redaction.
- **Starter metadata & operational lifecycle (`ja-starter-common`, `ja-spring-boot-starter`, `ja-solon-starter`)**:
  - Consolidated **23** shared `Ja*Properties` classes 1:1 across Spring Boot and Solon in `ja-starter-common`.
  - Added `META-INF/additional-spring-configuration-metadata.json` covering all **23** `Ja*Properties` classes (28 groups, 152 properties) with `SpringConfigurationMetadataContractTest`.
  - Extracted sanitized `JaHealthProbe` filtering `ja_schema_meta WHERE component = 'agent-store'` and emitting only ANSI `sqlState`/`errorCode`.
  - Added graceful drain lifecycle hooks (`JaRuntimeDrainLifecycle` in Spring Boot, `preStop()` in Solon); exposed `AgentSseBridge.activeConnectionCount()` and auto-bound SSE/sandbox gauges.
  - Added `ja.agent.redis.permit-renew-interval` across `JaRedisProperties`, `JaRedisSupport`, and Solon `JaPropertiesBinder`.

### Changed & Fixed
- **Pure-JDK JSON & architectural restraint**: Removed custom `JsonValue` AST in favor of standard `Map<String, Object>` / `List<Object>` / `JsonMaps` backed by Jackson Databind; removed standalone `ja-blob-s3` and `ja-skills-jdbc` modules (folding optional JDBC skills support into `ja-skills`); removed redundant `ServiceLoader` SPIs (`ProviderRegistryFactory` / `DefaultProviderRegistryFactory` and `ToolObjectScanner`); lowered InnoDB writable transactions to `READ COMMITTED` in `ja-store-jdbc`; split `ExternalPostgresDatabaseIT` so PostgreSQL 16 and MySQL 8.4 CI runs execute with zero skips.
- **Security & virtual-thread unpinning**: Cleared default NetworkNT `SchemaLoaders` with a 256-entry LRU cache; recursively rejected `$ref`/`$dynamicRef`/`$recursiveRef`/`$id`/`$schema` in `AskUserTool`; unified `ImageUrlValidator` and `ProtocolMediaGuard` to block `.local`/`.internal`/dotless hosts; stripped sensitive headers on cross-origin redirects in `OkHttpTransport`; added DNS-time SSRF validation to `OkHttpStreamableTransport`; replaced `synchronized` monitors with `ReentrantLock`/`Condition` across core, Redis, Skills, MCP, and Sandbox.
- **Storage, core & protocol hardening**: Cascaded blob/tool-output deletes, symmetric 50 MiB limit, and SHA-256 read verification in `LocalStorageBundle`; fixed `PrepareToolsPhase` non-`ask_user` `InputSubmission` overlay + schema validation, monotonic `leaseUntil`, 64 KiB UTF-8 `ReadToolOutputTool` cap, context-aware `GoogleGeminiProvider.sanitizeSchema`, `ja-protocol` `turn.started`/`turn.end` and replay dispatch, `DockerSandboxFiles` `onTaint`, and virtual-thread offloading for blocking sandbox tools.

### Upgrade Guide from `0.3.6` to `0.3.7`

| Area | `0.3.6` | `0.3.7` |
| --- | --- | --- |
| Maven coordinates | `0.3.6` (19 projects / 18 child modules) | **`0.3.7`** (18 projects / 17 child modules, 66 signed artifacts) |
| JSON model | `JsonValue` / `JsonObject` AST | Pure-JDK `Map<String, Object>` / `List<Object>` / `JsonMaps` |
| JDBC schema | 12 tables / `ja_schema_version` | **5-table ACID WAL v2** / unified `ja_schema_meta` (inline BLOBs + `ja_tool_output`) |
| External blob / JDBC skills | Standalone `ja-blob-s3` / `ja-skills-jdbc` | Removed; JDBC stores attachments inline with `JdbcToolOutputStore`, JDBC skills live in `ja-skills` |
| Starter properties | 25 duplicated `Ja*Properties` per starter | **23** shared `Ja*Properties` in **`ja-starter-common`** (+ Spring metadata) |

## v0.3.6 (2026-12-30)

Phase 13 release introducing the zero-framework `ja-protocol` multi-protocol adapter module (**18 Maven reactor projects / 17 child modules, 66 signed artifacts / 132 files** after clean-slate consolidation), Deferred Tool Search with BM25 and Prompt Cache prefix anchoring, the pluggable `WireEventTranslator` wire-delivery layer, **23 shared `Ja*Properties`** via `ja-starter-common` mirrored 1:1 across Spring Boot and Solon, and the **5-table ACID WAL v2** storage layout.

### Added (Phase 13)
- **New `ja-protocol` multi-protocol adapter module**: Zero web-framework dependencies; provides `ProtocolAdapter`, `ProtocolAdapterRegistry`, `ProtocolAdapters`, `ProtocolMediaPolicy`, `ProtocolMediaGuard`, and `ProtocolErrorPayload` covering **5 wire protocol adapters**—OpenAI Chat Completions (`openai-chat`), Anthropic Messages (`anthropic-messages`), Google Gemini (`google-gemini`), AG-UI 1.0 (`ag-ui`), and Vercel AI SDK UI Message Stream v1 (`vercel-ai-sdk`)—with unified `requestConverter()` (`parse(String)` / `toRunRequest(...)`) across all 5 adapters.
- **Deferred Tool Search (`ja-core`, `ja-ai`)**: Added `@JaTool(deferred = true, tags = ...)`, `ToolFlags.deferred` / `tags`, `ToolSearchOptions`, `ToolSearchStrategy`, pure-JDK field-weighted **`Bm25ToolSearchStrategy`** (camelCase/snake_case + CJK unigram/bigram tokenization and DAG-memoized schema indexing), built-in **`ToolSearchTool`** (`tool_search`), zero-DDL `RunCheckpoint.discoveredTools` persistence, fail-closed `AccessScope` intersection, and Prompt Cache prefix anchoring (`stableToolPrefixCount` in `AnthropicMessagesProvider`).
- **Pluggable wire delivery & memory hooks (`ja-core`)**: Added **`WireEventTranslator`**, **`WireTranslationSession`**, **`WireSessionContext`** (with **`WireHistoryLookup`** preventing empty SSE streams when fast models settle before attach), **`WireCompletionContext`**, **`WireFrame.Kind`** (`NAMED_EVENT`, `DATA`, `RAW_DATA`, `COMMENT`), and 5-arg `EventDelivery.open(..., WireEventTranslator)`; added **`TurnContext.turnInputMessages()`** / **`latestUserText()`** and configurable **`AgentRuntime.Builder.contributorTimeout(Duration)`** (`ja.agent.context.contributor-timeout`).
- **MCP config factory & tool annotations (`ja-mcp`)**: Standardized on **`McpServerConfig.http(id, uri)`** and **`McpServerConfig.builder(id, uri)`** with **`deferTools(boolean)`** and **`trustReadOnlyAnnotations(boolean)`**, plus **`McpToolAnnotations`** parsing.
- **Dual-starter auto-configuration & `ProtocolSseBridge` (`ja-spring-boot-starter`, `ja-solon-starter`)**: Mirrored **25 `Ja*Properties`** classes 1:1 across Spring Boot and Solon, adding `ja.agent.tool-search.*` (`JaToolSearchAutoConfiguration`), `ja.agent.context.contributor-timeout` (`JaContextProperties`), and `ja.agent.protocol.*` (`JaProtocolAutoConfiguration` + **`ProtocolSseBridge`**, without forcing default HTTP routes).

### Changed & Hardened
- **MySQL 8+ & 12-table JDBC hardening (`ja-store-jdbc`)**: MySQL dialect targets **MySQL 8+** (`ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin`, no MariaDB support); `ja_tool_intent` includes dedicated nullable `projected_result_json` and `NOT NULL tool_origin_json`; `ja_checkpoint` persists `(tenant_id, user_id, session_id, run_id, revision, payload_json, updated_at_ms)`; session lineage queries upgraded to SQL **recursive CTE** traversal alongside stricter schema verification.
- **JSONL local store atomic commit & striped locking (`ja-store-local`)**: Hardened `JsonlAgentStore` with atomic write commits, torn-tail crash recovery, and per-session striped locking to eliminate concurrent write contention and partial-line corruption on restart.
- **Runtime, event delivery & Redis root-cause fixes**: Fixed `EventDelivery` settled-state TOCTOU race and continuous mid-stream sequence gap detection (`DeliverySequenceTracker`), tracked all 31 `AgentEvent` records (28 milestones + 3 non-milestones) in `DefaultAgentRun`, prevented external-attachment decoding failure in `PrepareTurnPhase` via `MessageCodec.fromJsonWithoutAttachments`, rejected dynamic MCP tool/prompt-section collisions against base definitions in `ExtensionRegistry`, fixed `RedisExecutionAdmission.acquireLease` cold-start timeout false positive, and aligned Spring/Solon `AgentSseBridge` header order and timeout completion.
- **Release engineering**: Updated Maven Central release verification to **70 signed artifacts (140 files)** across 19 projects / 18 child modules.

### Upgrade Guide from `0.3.5` to `0.3.6`

| Area | `0.3.5` | `0.3.6` |
| --- | --- | --- |
| Maven coordinates | `0.3.5` (18 projects / 17 child modules) | **`0.3.6`** (19 projects / 18 child modules, adding optional `ja-protocol`) |
| MCP HTTP config creation | Legacy 2-arg `new McpServerConfig(id, uri)` (removed) | **`McpServerConfig.http(id, uri)`** or **`McpServerConfig.builder(id, uri)...build()`** (with `.deferTools(...)` / `.trustReadOnlyAnnotations(...)`) |
| Deferred tool search & protocol bridge | — | Enable `ja.agent.tool-search.enabled=true` or add `ja-protocol` + inject **`ProtocolSseBridge`** |
| JDBC / MySQL requirements | 12-table zero-BLOB schema | Ensure **MySQL 8+** (MariaDB unsupported) and verify `ja_tool_intent` (`projected_result_json` / `tool_origin_json`) and `ja_checkpoint` columns |

## v0.3.5 (2026-12-29)

### Added
- **4 orthogonal layers (18 Maven reactor projects / 17 child modules)** under `io.github.kongweiguang`:
  - **Storage (`storage/`)**: **`ja-store-local`** (`LocalStorageBundle`, `JsonlAgentStore`, `LocalFileAttachmentBlobStore`, `LocalFileToolOutputStore` with single 64-char SHA-256 hash dir), **`ja-store-jdbc`** (**12 tables** = `ja_schema_version` + 11 store tables incl. `ja_run_command`, scalar `estimated_cost_currency`/`estimated_cost_amount` + `idx_ja_run_cost`, zero DB BLOBs, `FOR UPDATE SKIP LOCKED` on `ja_session` and `ja_run`), and **`ja-blob-s3`** (`S3AttachmentBlobStore` with `resolveStorageKey`, `deleteByPrefix`, SHA-256 & `maxObjectBytes` verification).
  - **Sandboxes (`sandbox/`)**: **`ja-sandbox-core`** (`SandboxProvider`, `SandboxExtension`, `LocalSandboxProvider`, `ManagedSandboxProvider` with `destroyOnClose(boolean)`, atomic `SandboxStateStore.putIfAbsent`/`deleteIfMatches`), **`ja-sandbox-docker`** (`DockerSandboxProvider`, `DockerSandboxBackend`), and **`ja-sandbox-k8s`** (`KubernetesSandboxProvider`, `KubernetesSandboxBackend` with hardened non-root Pods and `activeDeadlineSeconds`).
  - **Capabilities (`capabilities/`)**: **`ja-skills`**, **`ja-skills-jdbc`** (`ja_skill` with `updated_at_ms BIGINT NOT NULL`), **`ja-mcp`** (complete `StdioMcpClient` + Streamable HTTP), **`ja-observability`** (37 metrics, 7 Observations, `OtelExecutionTraceBridge`), and **`ja-redis`** (`RedisOptions`, `RedisLiveEventChannel` with `JedisPubSubBridge` `disconnect()` + `onUnsubscribe` reconciliation + `PING` watchdog, and `RedisExecutionAdmission` using Redis server `TIME` Lua scripts + `EVALSHA`).
  - **Starters (`starters/`)**: **`ja-spring-boot-starter`** (`JaHealthIndicator`, `Ja*AutoConfiguration`) and **`ja-solon-starter`** (`JaSolonPlugin`, `Ja*AutoConfiguration`), plus **`ja-testkit`**.
- **Phase 11 & 12 core runtime capabilities (`ja-core`)**:
  - **`InputGuardrail` / `OutputGuardrail`** content safety SPI with built-in prompt-injection blocking, PII redaction, and length caps (`ja.agent.guardrail.*`).
  - **Stateless `BlobToolOutputStore`** backed by `AttachmentBlobStore.{resolveStorageKey,deleteByPrefix}` + built-in **`ReadToolOutputTool`** (`read_tool_output`, `prunable = false`, `ja.agent.tool-output.offload.*`).
  - **`RunState.PAUSED`** explicit non-terminal pause state releasing threads and leases until resumed.
  - **`SuspensionKind.EXTERNAL_CALL`** (`ToolExecutionTarget.EXTERNAL`) for delegating tool calls to clients or remote workers via `submitSuspension`.
  - **Unified durable `ja_run_command`** table (pre-run drain, transactional rejection on terminal runs, atomic `FinishRun` check).
  - **`ExecutionAdmission.activeLocalRuns()` / `activeLocalTools()`** `O(1)` node-local counters for non-blocking `drain()` and health checks.

### Changed & Removed
- **Unified starter storage config**: replaced previous store configuration keys and 0.x guards with **`ja.storage.mode`** (`auto` | `jdbc` | `local` | `ephemeral`, priority `JDBC > LOCAL > EPHEMERAL`), **`ja.storage.local.dir`** (`./ja-data`), and **`ja.storage.jdbc.auto-install-schema`** (`false`), alongside `ja.agent.redis.*`, `ja.agent.guardrail.*`, `ja.agent.tool-output.offload.*`, and `ja.agent.blob.s3.*`.
- **Resilience & concurrency hardening**: jittered backoff + candidate shuffling + `FOR UPDATE SKIP LOCKED` recovery; shared `SegmentLease` timer dispatching virtual-thread lease renewals; removed `fromLegacyAllowlist` so `AccessScope` always fails closed on empty allowlists.
- **Removed 9 legacy constructors** across storage, sandbox, starter, and core adapters to enforce single canonical dependency injection and fail-fast defaults.
- **Shortened module coordinates & packages**: dropped the redundant `-agent-` / `.agent.` infix from storage, sandbox, capability, starter, and testkit artifactIds and root packages; see [Modules & Dependencies](/en/reference/modules-and-deps) for the complete 1:1 table.

### Upgrade Guide from `0.3.4` to `0.3.5`

| Area | `0.3.4` | `0.3.5` |
| --- | --- | --- |
| Artifact coordinates | Prefixed extension/starter/core IDs | Short IDs: `ja-core`, `ja-store-local`, `ja-store-jdbc`, `ja-blob-s3`, `ja-sandbox-core`, `ja-sandbox-docker`, `ja-sandbox-k8s`, `ja-skills`, `ja-skills-jdbc`, `ja-mcp`, `ja-observability`, `ja-redis`, `ja-spring-boot-starter`, `ja-solon-starter`, `ja-testkit` |
| Starter storage YAML | Legacy `store.type` / `store.directory` keys | **`ja.storage.mode`**, **`ja.storage.local.dir`**, **`ja.storage.jdbc.auto-install-schema`** |
| Sandbox API | Legacy workspace extension/provider names | **`SandboxExtension`**, **`SandboxProvider`**, **`LocalSandboxProvider`**, **`DockerSandboxProvider`**, **`KubernetesSandboxProvider`** |
| Starter classes | Legacy health/plugin class names | **`JaHealthIndicator`**, **`JaSolonPlugin`** |
| JDBC schema | Earlier 10-table layout with BLOB columns | **12 tables** (`ja_schema_version` + 11 store tables incl. `ja_run_command`), zero DB BLOBs, scalar cost columns + `idx_ja_run_cost` |
| `AccessScope` | `fromLegacyAllowlist` helper | Removed; use **`AccessScope.only(ids)`** (empty normalizes to `NONE`) / `all()` / `none()` |

## [0.3.4] — 2026-12-24 (StdioMcpClient Closure & Dynamic Versioned RunProfile)

### Added
- **Complete stdio MCP client & shared protocol layer (`ja-mcp`)**: Added **`StdioMcpClient`** (`McpClient`, `McpResourceClient`, `McpPromptClient`), **`McpServerConfig.stdio(...)`** (percent-encoded opaque `stdio:<id>` URIs), **`McpExtension.stdio(...)`** (`ResourceOwnership.OWNED`), `McpClient.environmentFingerprint()`, `StdioMcpTransport.environmentFingerprint()`, composition helpers `McpProtocolOperations` / `McpExchange`, and generation-bound `StdioSession` (single-flight per-generation handshakes and restart tool-schema drift checks).
- **Dynamic versioned `RunProfile` on shared `AgentRuntime` (`ja-core`)**: Added **`RunProfileResolver`** SPI, **`InMemoryRunProfileRegistry`** (atomic immutable snapshots, per-version immutability, historical recovery retention, and tenant revocation tombstones), **`ProfileCeiling`**, three-state **`AccessScope`** (`ALL` / `NONE` / `ONLY`), declarative **`ApprovalConstraints`** with **`ApprovalPolicy.tighten(...)`**, pure-dynamic `AgentRuntime` mode, and scoped `validateProfile(SessionKey, String)` / `describeProfile(SessionKey, String)`.

### Changed & Fixed
- Extended `RunProfile`, `RunProfileSnapshot`, `RunFingerprints`, and `StoreRecordCodec` (**zero JDBC DDL changes**, backward-compatible v2/v3 JSON decoding and fingerprint checks) with `version`, `toolScope`, `mcpServerScope`, `contextPolicy`, `approvalConstraints`, `maxTurns`, and `fingerprintVersion`.
- `RecoveryValidator` separates pinned historical definition checks from active authorization/ceilings (fail-closed on revocation/deletion; non-terminal `PROFILE_RESOLVER_UNAVAILABLE` on transient errors); `DefaultSubRunExecutor` resolves child profiles with `SessionKey`, preserves real versions, and inherits/tightens parent constraints.
- Unified JSON-RPC envelope validation and canonical ID matching across HTTP and stdio transports (preventing padded ids like `"01"` from colliding with `1`), classifying pre-execution protocol errors (`-32700`, `-32600`, `-32601`, `-32602`) as definitive rejections and server/internal errors (`-32603`, `-32000..-32099`) as `OUTCOME_UNKNOWN`.
- Eliminated empty-set allowlist privilege escalation via three-state `AccessScope`, removed silent `resolveProfileOrDefault` recovery fallbacks in `AgentSession`, enforced the runtime `ApprovalArgumentProjector` redaction floor in `ToolBatchPreflight`, propagated per-run `effectiveApprovalPolicy` / `effectiveContextPolicy` / `effectiveMaxTurns` across `RequestPlanner` / `RunEngine` / `ToolBatchPreflight` / `ToolBatchExecutor` / durable abort, and decoupled caller-request fingerprints so `operationKey` retries survive profile hot-updates.

## [0.3.3] — 2026-12-24 (Unified Architecture & Production-Hardened Release)

### Added
- **Runtime lifecycle & governance**: `RuntimeState` (`RUNNING` / `DRAINING` / `CLOSING` / `CLOSED`), two-phase graceful **`AgentRuntime.drain(Duration) -> DrainResult`**, `ExecutionAdmissionController.tryAcquireRun(String)`, bounded **`PendingQueuePolicy`** (default `64` items / `2 MiB`), **`CostPolicy`** (`TRACK_IF_AVAILABLE` / `REQUIRE_PRICING`), `AgentSession.startWithProfileDefaults(ProfileRunRequest)`, and **`JaErrorCode.RUN_ADMISSION_OUTCOME_UNKNOWN` (`C0409`)**.
- **Durable cancellation, cursors & schema versioning**: `CancellationIntent`, `CancelRequest`, `CancelResult`, `LeaseStatus` (`RENEWED` / `CANCEL_REQUESTED` / `FENCE_LOST`), `RenewResult`, `RecoveryCursor`, `DueSuspensionCursor`, `RetentionBatchResult`, `ja_schema_version` (`'agent-store'` / `'agent-skills'`), `JdbcAgentSchema.ddlScript(JdbcDialect)`, and `JdbcSkillSchema.ddlScript(Dialect)`.
- **AI transport & streaming contracts**: **`ModelEventSink`** and 3-arg `ModelProvider.stream(req, cancel, ModelEventSink)`, **`OkHttpTransportOptions`** (`10s/120s/30s/null/128/64/16/5m`), `RetryPolicy.evaluate(RetryContext) -> RetryDecision`, and nullable `ToolCall.thoughtSignature`.
- **Authoritative event delivery**: `DeliveryMode` (`REPLAY` | `LIVE`), `LiveRunEvent`, `JournalCatchUpCoordinator`, and `EventDeliveryOptions`; `EventDelivery.parseCursor` accepts both dual cursors and plain non-negative integer journal cursors.
- **Security, isolation & observability**: sealed **`ToolOrigin`** (`Local` / `Extension` / `Mcp`), MCP `DispatchState` / `McpEndpointPolicy` / `onSnapshotChanged`, Skills `onSnapshotChanged`, `WorkspacePolicy.maxScannedEntries` (`10_000`), **`DockerSecurityPolicy`** (`--cap-drop=ALL`, `no-new-privileges`, `--pids-limit=256`, `network=none`), auto-wired `OtelExecutionTraceBridge`, and **7 live operational metrics** (**37 total**).
- **Starters & release engineering**: `ModelRouteResolver`, unified 4-protocol + `base-url` routing (unconditionally rejecting removed `endpoint` / `model-endpoint` keys including blank values and Solon literal keys), `anonymous` / `model-anonymous` keyless local endpoint flags, legacy `store.type=jdbc` (default `auto-install-schema=false`), tri-state `Boolean autoRecovery`, `model.temperature`, `http.*`, `sse.max-timeout`, health indicator (with `Supplier<AgentRuntime>` for hot-swapped runtimes), `EventDelivery.publishLive` (atomic cross-generation monotonic live delivery), `ModelProvider.hasCredential` (provider-owned credential validation for standalone summary providers), `AgentExtension.borrowed(...)`, multi-currency `RunStateSummary` (single `REPEATABLE READ` read-only snapshot in JDBC), `AgentSession.cancel`/`cancelChild` and `StoredRun.effectiveState()`, plus `publish.yml` single-build signing + GPG verification + SHA-256 manifest + Sonatype Central bundle upload/polling.

### Changed & Fixed
- `RunBudget.effectiveCostPolicy()` promotes to `REQUIRE_PRICING` when `maxCost` is set; `ModelProperties.credentialId` defaults to `null`; `OkHttpStreamableTransport` disables redirects by default; `McpServerConfig.toString()` redacts header values.
- `QueueDrainMode` moved to `io.github.kongweiguang.ja.agent.run`; `DefaultEventStream` decoupled terminal completion from the 256-item history buffer; `GoogleGeminiProvider` requires explicit terminal `finishReason` (premature EOF reports `C0200`); `EventDelivery` skips already-recovered historical `run.suspended` / `tool.outcome_unknown` milestones.
- Fixed `RunRecoveryScanner` boundary stability, exact future-identity HITL deadline revalidation against concurrent cancel/resolve, full-transaction owned-extension failure cleanup without closing already-registered instances, lease renewal during concurrent cancel, `OUTCOME_UNKNOWN` coexistence guards, clamped command timeouts, and pre-persistence cancellation reason sanitization.

### Migrating from `0.3.0–0.3.2` to `0.3.3`

| Area | Legacy `0.3.0–0.3.2` | New `0.3.3` |
| --- | --- | --- |
| Extension & starter root packages | `ja.{store.jdbc,skills,mcp,observability,spring,solon}` | Unified capability packages (later shortened in `0.3.5`) |
| Store classes | `InMemorySessionStore` / `JsonlSessionStore` / `JdbcSessionStore` | **`InMemoryAgentStore`** / **`JsonlAgentStore`** / **`JdbcAgentStore`** |
| Builder store setter | `.sessionStore(store)` | **`.store(store)`** |
| Start with idempotency key | `session.prompt(text, opKey)` | **`session.start(RunRequest.builder().text(text).operationKey(opKey).build())`** |
| Structured run return | `StructuredAgentRun<T>` / `.structuredResult()` | Unified **`AgentRun<T>`** / **`.result()`** |
| HITL approval suspend/resume | `agent.approval.*` / `pendingApprovals()` / `resume(...)` | **`agent.suspension.*`** / **`openSuspension(runId)`** / **`submitSuspension(...)`** |
| `QueueDrainMode` package | `ja.agent.internal.QueueDrainMode` | **`ja.agent.run.QueueDrainMode`** |
| JDBC schema | 6 legacy tables | `ja_schema_version` + unified tables (expanded to 12 zero-BLOB tables in `0.3.5`) |

## [0.3.2] — 2026-12-22
- Added 3-tier progressive context compaction (`ObservationPruner` / `CompactionPlanner` / `ContextOverflowClassifier` / `UsageAnchor`).

## [0.3.1] — 2026-12-22
- Added `ja-solon-starter` and official `SKILL.md`.

## [0.3.0] — 2026-12-22
- First Maven Central release of the pure Java 21 backend Agent runtime (7 initial library modules).
