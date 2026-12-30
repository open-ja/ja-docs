---
title: Modules & Dependencies
description: Complete matrix of all 19 Maven reactor projects (18 child modules) across 4 orthogonal layers, root packages, managed versions, Jackson 2 rationale, and Maven Enforcer rules.
---

{/* @author kongweiguang */}

The root Maven Reactor of Ja `0.3.6` contains **19 projects** (`ja-parent` + **18 child modules**), all published under groupId `io.github.kongweiguang` at `https://github.com/open-ja/ja`.

## 1. Import `ja-bom`

`ja-bom` manages **only Ja module versions**—it will never override your Spring Boot or Jackson BOM:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.github.kongweiguang</groupId>
      <artifactId>ja-bom</artifactId>
      <version>0.3.6</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

## 2. Complete Module Matrix (19 Projects / 18 Child Modules)

| Layer | ArtifactId | Root Package | Responsibility |
| --- | --- | --- | --- |
| POM | `ja-parent` | — | Parent POM (Checkstyle / SpotBugs / Enforcer / Javadoc / release gates) |
| Core | `ja-bom` | — | Standalone Bill of Materials (manages Ja artifacts only) |
| Core | `ja-ai` | `io.github.kongweiguang.ja.ai` | 4 native wire protocols + Mock, `ModelEventSink`, `OkHttpTransportOptions`, `RetryDecision`, multimodal |
| Core | `ja-core` | `io.github.kongweiguang.ja.agent` | `Ja`, `AgentRuntime`, `drain()`, `RunEngine`, 5-port `AgentStore`, Deferred Tool Search (`tool_search` / `Bm25ToolSearchStrategy`), `WireEventTranslator`, `TurnContext.latestUserText()`, `ToolOrigin`, `InputGuardrail`/`OutputGuardrail`, `BlobToolOutputStore`, `ReadToolOutputTool`, `PAUSED`, `EXTERNAL_CALL`, `AccessScope`, `SegmentLease` |
| Storage | `ja-store-local` | `io.github.kongweiguang.ja.store.local` | `LocalStorageBundle`, `JsonlAgentStore`, `LocalFileAttachmentBlobStore` (single 64-char SHA-256 hash dir), `LocalFileToolOutputStore` |
| Storage | `ja-store-jdbc` | `io.github.kongweiguang.ja.store.jdbc` | **12 tables** (`ja_schema_version` + 11 store tables incl. `ja_run_command`), scalar `estimated_cost_*` + `idx_ja_run_cost`, zero DB BLOBs, `FOR UPDATE SKIP LOCKED` |
| Storage | `ja-blob-s3` | `io.github.kongweiguang.ja.blob.s3` | `S3AttachmentBlobStore` (`resolveStorageKey`, `deleteByPrefix`, SHA-256 & `maxObjectBytes` verification) |
| Sandbox | `ja-sandbox-core` | `io.github.kongweiguang.ja.sandbox` | Pure-JDK `SandboxProvider`, `SandboxExtension`, `LocalSandboxProvider`, `ManagedSandboxProvider` (`destroyOnClose`), atomic `SandboxStateStore` |
| Sandbox | `ja-sandbox-docker` | `io.github.kongweiguang.ja.sandbox.docker` | `DockerSandboxProvider`, `DockerSandboxBackend`, `DockerSecurityPolicy`, container reuse, `OUTCOME_UNKNOWN` |
| Sandbox | `ja-sandbox-k8s` | `io.github.kongweiguang.ja.sandbox.k8s` | `KubernetesSandboxProvider`, `KubernetesSandboxBackend`, non-root hardened Pods, `activeDeadlineSeconds` |
| Capabilities | `ja-skills` | `io.github.kongweiguang.ja.skills` | Lazy `SKILL.md`, `SkillScope`, `SkillsExtension.scoped(...)`, `onSnapshotChanged` |
| Capabilities | `ja-skills-jdbc` | `io.github.kongweiguang.ja.skills.jdbc` | `ja_schema_version` + `ja_skill` (`updated_at_ms BIGINT NOT NULL`), `JdbcSkillSchema.ddlScript(Dialect)`, `JdbcSkillWriter` |
| Capabilities | `ja-mcp` | `io.github.kongweiguang.ja.mcp` | Streamable HTTP / stdio, `McpEndpointPolicy`, `DispatchState`, `deferTools` / `trustReadOnlyAnnotations`, LRU+TTL sessions, `onSnapshotChanged` |
| Capabilities | `ja-protocol` | `io.github.kongweiguang.ja.protocol` | Zero-framework wire protocol adapters (OpenAI Chat, Anthropic Messages, Google Gemini, AG-UI 1.0, Vercel AI SDK v1), `ProtocolAdapter`, `ProtocolAdapters`, `ProtocolMediaPolicy` |
| Capabilities | `ja-observability` | `io.github.kongweiguang.ja.observability` | **37** low-cardinality metrics, 7 Observations, `OtelExecutionTraceBridge` |
| Capabilities | `ja-redis` | `io.github.kongweiguang.ja.redis` | `RedisOptions`, `RedisLiveEventChannel` (PING watchdog + reconciliation), `RedisExecutionAdmission` (Lua `TIME` + `EVALSHA`) |
| Starters | `ja-spring-boot-starter` | `io.github.kongweiguang.ja.spring` | Spring Boot 3.5 auto-config, unified `ja.storage.*`, `ja.agent.tool-search.*` / `protocol.*` / `context.contributor-timeout`, `ModelRouteResolver`, `JaHealthIndicator`, `AgentSseBridge` / `ProtocolSseBridge` |
| Starters | `ja-solon-starter` | `io.github.kongweiguang.ja.solon` | Solon 4.1 SPI plugin (`JaSolonPlugin`, 1:1 mirror of Spring Boot), unified `ja.storage.*`, `ja.agent.tool-search.*` / `protocol.*` / `context.contributor-timeout`, `ModelRouteResolver`, `AgentSseBridge` / `ProtocolSseBridge` |
| Core | `ja-testkit` | `io.github.kongweiguang.ja.testkit` | `test`-scope deterministic DSL, `ManualClock`, `FaultInjectingStore`, `StoreContract` |

## 3. Dependency Baseline, Compiler & Logging Requirements

- **Java 21** (`--release 21` + **`-parameters`**, no `--enable-preview`; setup guide in [Quickstart](/en/guide/quickstart#prerequisites))
- **OkHttp `4.12.0`** · **Jackson `2.19.4`** · **NetworkNT JSON Schema `1.5.9`** · **SLF4J `2.0.17`** · **Spring Boot `3.5.14`** · **Solon `4.1.1`** · **Jedis `5.2.0`** (optional) · **OpenTelemetry API `1.48.0`** (optional) · **JUnit `5.12.2`**
- **Logging binding**: core libraries depend only on `slf4j-api`; supply `logback-classic` (or equivalent) in your application.
- **Maven Enforcer bans**: `tools.jackson.core:*`, `com.openai:*`, `com.anthropic:*`.

## 4. Why Pin Jackson 2.19.4 and Ban Jackson 3 & Vendor AI SDKs?

1. **Mainstream host ecosystem alignment**: Ja starters target **Spring Boot `3.5.14`** and **Solon `4.1.1`**, and schema validation uses **NetworkNT `1.5.9`**—all running on Jackson 2 (`com.fasterxml.jackson.*`). Pulling Jackson 3 (`tools.jackson.*`) into the core would create dual-Jackson classpaths where custom modules and serializers cannot interoperate.
2. **Clean domain isolation, low upgrade cost**: `ja-ai` encapsulates Jackson behind the **`JsonCodec`** port and an immutable **`JsonValue` / `JsonObject`** AST, leaking zero `JsonNode` or `ObjectMapper` types into public APIs.
3. **Transitive dependency hygiene**: Maven Enforcer bans `tools.jackson.core:*`, `com.openai:*`, and `com.anthropic:*` so third-party libraries cannot silently introduce conflicting runtimes or vendor SDK lock-in.
