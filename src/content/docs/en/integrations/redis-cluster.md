---
title: Redis Cluster Extension (ja-redis)
description: Cross-node live SSE event fan-out (RedisLiveEventChannel) and clock-skew-safe distributed execution admission (RedisExecutionAdmission).
---

{/* @author kongweiguang */}

`ja-redis` enables **multi-replica horizontal scaling** on top of a shared `JdbcAgentStore` by supplying two pluggable distributed ports:

- **`RedisLiveEventChannel`**: cross-node Pub/Sub fan-out for transient live streaming events (so a client subscribed to Node B receives token deltas produced by a run executing on Node A).
- **`RedisExecutionAdmission`**: cluster-wide concurrency limits for tenant/global runs and per-run/global tool calls backed by atomic Lua scripts and Redis server `TIME`.

Durable run state, checkpoints, and run commands (including cancellation and pause/resume) continue flowing through `JdbcAgentStore` and the 5-table ACID WAL v2 schema (`ja_session_wal` / `ja_session_index`) — Redis carries only transient fan-out and lease-pruned admission permits.

## 1. Dependencies & Starter Configuration

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-redis</artifactId>
  <version>0.3.6</version>
</dependency>
```

Both `ja-spring-boot-starter` and `ja-solon-starter` auto-configure `RedisLiveEventChannel` and `RedisExecutionAdmission` when `ja-redis` is on the classpath and `ja.agent.redis.enabled=true`:

```yaml
ja:
  agent:
    redis:
      enabled: true
      # Either provide uri (redis:// or rediss://) or host/port/password/database/ssl:
      host: redis.internal
      port: 6379
      password: ${REDIS_PASSWORD:}
      database: 0
      ssl: true
      key-prefix: ja
      connect-timeout: 2s
      socket-timeout: 2s
      permit-ttl: 60s
      max-total-connections: 16
      live-events-enabled: true
      admission-enabled: true
```

:::note[Credential safety]
`RedisOptions.toString()` and `JaRedisProperties.toString()` always redact `password` and strip embedded userinfo from `uri`. You cannot supply both URI userinfo and a separate `password` field simultaneously.
:::

## 2. Programmatic Setup (`RedisOptions`)

```java
import io.github.kongweiguang.ja.agent.AgentRuntime;
import io.github.kongweiguang.ja.agent.Ja;
import io.github.kongweiguang.ja.agent.governance.ExecutionAdmissionPolicy;
import io.github.kongweiguang.ja.redis.RedisExecutionAdmission;
import io.github.kongweiguang.ja.redis.RedisLiveEventChannel;
import io.github.kongweiguang.ja.redis.RedisOptions;
import java.net.URI;
import java.time.Duration;

RedisOptions options = RedisOptions.builder()
        .uri(URI.create("rediss://redis.internal:6379/0"))
        .password(System.getenv("REDIS_PASSWORD"))
        .keyPrefix("ja-prod")
        .permitTtl(Duration.ofSeconds(60))
        .build();

try (RedisLiveEventChannel liveEvents = new RedisLiveEventChannel(options);
     RedisExecutionAdmission admission = new RedisExecutionAdmission(
             options, ExecutionAdmissionPolicy.defaults());
     AgentRuntime runtime = Ja.agent()
             .model(model)
             .store(jdbcStore)
             .liveEventChannel(liveEvents)
             .executionAdmission(admission)
             .build()) {
    // Cluster-ready runtime with cross-node live streaming and global admission caps.
}
```

Both classes accept either `RedisOptions` (owning an internal `JedisPool`) or a caller-owned `JedisPool` (never closed by `close()`).

## 3. Cross-Node Live Fan-Out (`RedisLiveEventChannel`)

- **Shared single listener socket**: `JedisPubSubBridge` runs one lazily started daemon thread using dynamic `SUBSCRIBE` / `UNSUBSCRIBE`, so dozens of active runs share a single blocking connection instead of opening one thread per run.
- **Half-open TCP detection & reconciliation**: a per-connection `PING` watchdog (`15s` interval, `5s` pong timeout) disconnects wedged sockets via `disconnect()` so the listener loop reconnects with exponential backoff (`100ms` to `5s`). `onUnsubscribe` reconciles active subscriptions so channels are never silently lost.
- **Failure isolation**: publish failures are logged and swallowed because live events are transient and durable WAL records (`ja_session_wal`) remain the authoritative source of truth.

## 4. Distributed Concurrency Admission (`RedisExecutionAdmission`)

- **Clock-skew-immune Lua scripts**: four TTL-pruned Redis ZSETs track active permits using Redis server `TIME` inside atomic Lua scripts, preventing JVM clock drift from prematurely evicting or leaking permits.
- **`EVALSHA` script caching**: scripts are dispatched via `EVALSHA` with automatic fallback to `EVAL` only on `JedisNoScriptException`.
- **Narrow-scope-first ordering**: acquires `tenant -> global` for runs and `per-run -> global` for tools, preventing a saturated tenant or noisy run from starving global capacity.
- **Automatic lease renewal & crash recovery**: a daemon scheduler renews held permits every `permitRenewInterval` (defaults to `max(100ms, permitTtl / 3)`). Permits from crashed nodes expire automatically after `permitTtl`.
- **Non-blocking local counters**: implements `activeLocalRuns()` and `activeLocalTools()` as `O(1)` node-local counts so `AgentRuntime.drain()` and health indicators never block on Redis latency or peer replicas.
