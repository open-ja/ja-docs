---
title: Architecture & Philosophy
description: Understand Ja 0.3.6's minimal microkernel philosophy, core object lifecycle, 19-project (18 child modules) layout across 4 orthogonal layers, and 8 runtime invariants.
---

<!-- @author kongweiguang -->

**Ja** is a backend AI Agent runtime framework written in **pure Java 21** and open-sourced under Apache-2.0. It organizes LLM inference, tool calling, session persistence, human-in-the-loop approvals, structured output, multimodal attachments, sub-run delegation, and workspace/sandbox execution into a server-side core with **clear boundaries, explicit state, auditability, and crash recovery**.

Unlike heavy all-in-one platforms, Ja follows **Pi's minimal runtime philosophy**: the core keeps only what an agent runtime strictly needs—zero Spring, Solon, JDBC, or Micrometer coupling, and zero Rust/Node.js build steps. Storage, protocols, skills, workspaces, sandboxes, and observability all plug in as optional edge extensions.

## Why Ja?

| Option | Strengths | Typical Limitations |
| --- | --- | --- |
| Calling vendor LLM SDKs directly | Fast to start, direct control | Lacks tree sessions, tool batching, approval suspend/resume, crash recovery, budget/loop guards, and unified streaming backpressure |
| Python / Node Agent frameworks | Broad community examples | Requires running a separate service alongside Java backends with extra deployment, monitoring, and auth sync overhead |
| Heavy all-in-one AI platforms | Bundled UI / gateway / vector DB | Tightly couples web frameworks, databases, and vendor SDKs—hard to embed in existing multi-tenant microservices |
| **Ja 0.3.6** | **Pure Java 21 embedded runtime, zero vendor SDK lock-in, transactional persistence, unified HITL suspension, crash recovery, native multi-tenancy** | Focuses on the backend core runtime and standard extensions; no bundled chat UI or vendor ecosystem lock-in |

## Ideal Use Cases

- **Enterprise business assistants & ticketing**: query orders, call internal RPCs/microservices, pause for human approval before refunds or high-risk changes, and seamlessly resume the same `AgentRun`.
- **Typed data extraction & workflow nodes**: use `OutputContract<T>` to strictly validate and decode inference results into Java Records inside approval workflows, risk pipelines, or scheduled jobs.
- **Long-horizon research & multi-step orchestration**: mid-run steering (`SteeringQueue`), queued follow-ups (`FollowUpQueue`), 3-tier progressive context compaction, sub-run delegation (`Sub-run`), and reconnectable SSE streaming.
- **Code/document analysis & isolated execution**: read/write files inside constrained directories via `ja-sandbox-core`, or run scripts and commands inside network-disabled Docker containers (`ja-sandbox-docker`) or hardened non-root Kubernetes Pods (`ja-sandbox-k8s`).

## Core Mental Model

Understanding Ja only requires 4 core objects and their lifecycle boundaries:

```mermaid
flowchart LR
    RT["AgentRuntime<br/>(app singleton · frozen config · executors)"]
    SS["AgentSession<br/>(isolated by SessionKey · serial per session)"]
    RUN["AgentRun&lt;T&gt;<br/>(single run · state / events / result / abort)"]
    ES["EventStream<br/>(isolated bounded buffer · milestone replay)"]
    RT --> SS --> RUN --> ES
```

### Golden Lifecycle Rules

1. **Share one `AgentRuntime` per application**: build a single instance via `Ja.agent()...build()` at startup; during shutdown call `runtime.drain(timeout)` for two-phase draining, then `runtime.close()` (or let Spring Boot / Solon handle disposal). **Never construct a new `AgentRuntime` per HTTP request.**
2. **Open `AgentSession` on demand**: after authenticating and authorizing ownership server-side, construct `new SessionKey(tenantId, userId, sessionId)` and call `runtime.openSession(key)`. Concurrent runs on the same `SessionKey` are strictly serialized, while distinct sessions execute in full parallel.
3. **Decouple runs from connections**: `AgentRun<T>` executes on JDK 21 virtual threads. SSE disconnects, page refreshes, or timeouts release only the subscription handle and **never abort the background `AgentRun`**; clients reconnect with `Last-Event-ID` to resume seamlessly.

## Module Layout & Repository Map

The root Maven Reactor contains **19 projects** (`ja-parent` + **18 child modules**, including **12 official optional extensions**), organized into core plus 4 orthogonal layers: `storage/`, `sandbox/`, `capabilities/`, and `starters/`:

```mermaid
flowchart TB
    subgraph Reactor["Ja 0.3.6 Maven Reactor (19 projects / 18 child modules)"]
        direction TB
        Starters["starters/<br/>ja-spring-boot-starter · ja-solon-starter"]
        CoreMod["Core<br/>ja-core · ja-ai"]
        StorageMod["storage/<br/>ja-store-local · ja-store-jdbc · ja-blob-s3"]
        SandboxMod["sandbox/<br/>ja-sandbox-core · ja-sandbox-docker · ja-sandbox-k8s"]
        CapMod["capabilities/<br/>ja-skills · ja-skills-jdbc · ja-mcp · ja-protocol · ja-observability · ja-redis"]
        Meta["Support<br/>ja-bom · ja-testkit"]
    end
    Starters --> CoreMod
    StorageMod --> CoreMod
    SandboxMod --> CoreMod
    CapMod --> CoreMod
    Meta -.versions/tests.-> CoreMod
```

### Capability-First Packages (1:1 with ArtifactId)

Ja `0.3.6` uses concise, orthogonal artifact names and matching root packages:

| Module | Root Package | Core Responsibility |
| --- | --- | --- |
| `ja-ai` | `io.github.kongweiguang.ja.ai` | `model` / `json` / `stream` / `error` / `spi` / `http` / `provider` / `media` |
| `ja-core` | `io.github.kongweiguang.ja.agent` | `Ja`, `AgentRuntime`, `AgentSession`, plus `run` / `session` / `store` / `tool` / `execution` / `suspension` / `context` / `middleware` / `governance` / `profile` / `subrun` / `output` / `extension` / `event` / `delivery` / `trace` |
| `ja-store-local` | `io.github.kongweiguang.ja.store.local` | `LocalStorageBundle`, `JsonlAgentStore`, `LocalFileAttachmentBlobStore`, `LocalFileToolOutputStore` |
| `ja-store-jdbc` | `io.github.kongweiguang.ja.store.jdbc` | `JdbcAgentStore`, `JdbcAgentSchema` (12 tables incl. `ja_run_command`, zero BLOBs, `ddlScript(JdbcDialect)`) |
| `ja-blob-s3` | `io.github.kongweiguang.ja.blob.s3` | `S3AttachmentBlobStore`, `S3BlobStoreOptions` (`resolveStorageKey`, `deleteByPrefix`, SHA-256 verification) |
| `ja-sandbox-core` | `io.github.kongweiguang.ja.sandbox` | `SandboxProvider`, `SandboxExtension`, `LocalSandboxProvider`, `ManagedSandboxProvider` (`destroyOnClose`) |
| `ja-sandbox-docker` | `io.github.kongweiguang.ja.sandbox.docker` | `DockerSandboxProvider`, `DockerSandboxBackend`, `DockerSandboxOptions`, `DockerSecurityPolicy` |
| `ja-sandbox-k8s` | `io.github.kongweiguang.ja.sandbox.k8s` | `KubernetesSandboxProvider`, `KubernetesSandboxBackend`, `KubernetesSandboxOptions` |
| `ja-skills` | `io.github.kongweiguang.ja.skills` | `SkillsExtension`, `SkillScope`, `SkillCatalog`, `source/*`, `markdown/*` |
| `ja-skills-jdbc` | `io.github.kongweiguang.ja.skills.jdbc` | `JdbcSkillSchema` (`ja_schema_version` + `ja_skill` w/ `updated_at_ms`), `JdbcSkillSource`, `JdbcSkillWriter` |
| `ja-mcp` | `io.github.kongweiguang.ja.mcp` | `McpExtension`, `McpClient`, `McpServerConfig` (`http`/`builder`/`deferTools`), `McpToolAnnotations`, `McpEndpointPolicy`, `DispatchState`, `transport/*` |
| `ja-protocol` | `io.github.kongweiguang.ja.protocol` | Zero-framework wire protocol adapters (OpenAI Chat, Anthropic Messages, Google Gemini, AG-UI 1.0, Vercel AI SDK v1), `ProtocolAdapter`, `ProtocolAdapters`, `ProtocolMediaPolicy` |
| `ja-observability` | `io.github.kongweiguang.ja.observability` | `JaObservability`, `ObservabilityMiddleware` (37 metrics + 7 Observations), `OtelExecutionTraceBridge` |
| `ja-redis` | `io.github.kongweiguang.ja.redis` | `RedisOptions`, `RedisLiveEventChannel`, `RedisExecutionAdmission` (Lua `TIME` + `EVALSHA`) |
| `ja-spring-boot-starter` | `io.github.kongweiguang.ja.spring` | `autoconfigure/*` (`ModelRouteResolver`, `JaHealthIndicator`, 25 `Ja*Properties`), `properties/*` (`ja.storage.*`), `web/AgentSseBridge`, `web/ProtocolSseBridge` |
| `ja-solon-starter` | `io.github.kongweiguang.ja.solon` | `JaSolonPlugin`, `autoconfigure/*` (25 `Ja*Properties`), `properties/*` (`ja.storage.*`), `web/AgentSseBridge`, `web/ProtocolSseBridge` |
| `ja-testkit` | `io.github.kongweiguang.ja.testkit` | `ScriptedModelScenario`, `RecordingTool`, `ApprovalScenario`, `ManualClock`, `FaultInjectingStore`, `StoreContract` |

## 8 Unbreakable Runtime Invariants

Whether running pure Java, Spring Boot, or Solon—and across Memory, JSONL, or JDBC—Ja enforces these 8 invariants inside the core runtime:

1. **Serial per session, parallel across sessions**: zero core `ThreadLocal` state; `RunContext`, `ToolCallContext`, and `CancellationToken` flow explicitly across JDK 21 virtual threads.
2. **Pi dual loop & separated queues**: the inner loop drives tool batches and `SteeringQueue`; the outer loop drains `FollowUpQueue` upon natural completion. Both support `ONE_AT_A_TIME` / `ALL` and are bounded by `PendingQueuePolicy` (default `64` items / `2 MiB`).
3. **Unified durable tool batches & original-order commits**: both ordinary and suspended batches commit `RunCommit.PrepareToolBatch` atomically before execution, persisting frozen `ToolIntent` records. Losing the lease fence throws `IntentFenceLostException` to hard-block side effects; parallel-safe batches run concurrently while results always commit in original assistant order.
4. **Never execute truncated calls**: when the model returns `StopReason.LENGTH` or Gemini ends early without a terminal `finishReason` (`C0200`), incomplete tool calls are never executed.
5. **Abort protocol closure**: cancellation closes every open suspension batch and synthesizes aborted `ToolResultMessage` entries for unexecuted calls—leaving zero dangling `toolCall` items. Ambiguous in-flight remote/container calls transition to `OUTCOME_UNKNOWN`.
6. **Large output head+tail protection**: `DefaultToolOutputProjector` caps individual tool outputs at **64 KiB / 2,000 lines** with UTF-8-safe head+tail truncation (honoring `prunable = false`).
7. **Tree Session + CAS optimistic locking**: entries are append-only; `branch(entryId)` moves only the `tip` pointer without copying history; stale writes or expired fences fail cleanly with `SessionConflictException` (`A0409`).
8. **Bounded backpressure, disconnect keepalive & redaction**: every subscriber gets an isolated bounded queue (slow consumers drop without blocking producers); terminal signals are decoupled from the 256-entry replay buffer; SSE disconnects never cancel background runs; event payloads and diagnostics recursively redact secrets.

## Stack Constraints

- **Java 21**: all modules compile with `--release 21` and `-parameters`; **no `--enable-preview`** required.
- **Zero vendor SDK pollution**: Maven Enforcer transitively bans `com.openai:*`, `com.anthropic:*`, and Jackson 3 (`tools.jackson.core:*`).
- **Core baseline**: HTTP/SSE via **OkHttp 4.12.0** (behind `HttpTransport`), JSON via **Jackson 2.19.4** (behind `JsonCodec`), Schema validation via **NetworkNT 1.5.9** (Draft 2020-12), logging via **SLF4J 2.0.17**.

## Next Steps

- Build your first agent: [Quickstart](/en/guide/quickstart)
- Dive into the 6-phase engine & events: [Runtime, Dual Loop & Events](/en/core/runtime-and-loop)
- Copy 3 production-ready workflows: [End-to-End Cookbook](/en/guide/cookbook)
- Explore the optional extension modules: [Extensions Overview & SPI](/en/integrations/overview)
