---
title: Redis 分布式扩展（ja-redis）
description: 使用 RedisLiveEventChannel 实现跨节点流式 SSE 扇出，使用 RedisExecutionAdmission 实现集群级并发准入与租约续期。
---

<!-- @author kongweiguang -->

在多副本集群部署中，`ja-redis` 提供两项轻量、低延迟的分布式协同原语（基于 Jedis `5.2.0`）：
1. **`RedisLiveEventChannel`**：基于 Redis Pub/Sub 的跨节点实时流事件扇出，让任意 Pod 接收客户端 SSE 连接并消费其他 Pod 上执行的 `AgentRun` 增量输出；
2. **`RedisExecutionAdmission`**：基于 4 个 TTL 裁剪的 Redis ZSET 与原子 Lua 脚本（使用 Redis 服务端 `TIME` + `EVALSHA`）的集群级并发准入控制。

> 跨节点状态权威源始终是 **`JdbcAgentStore`**；Redis 仅负责瞬态流式扇出与分布式准入许可，Redis 短暂抖动绝不会破坏运行状态机或持久化账本。

## 1. 引入依赖与编程式装配

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-redis</artifactId>
  <version>0.3.5</version>
</dependency>
```

```java
import io.github.kongweiguang.ja.agent.governance.ExecutionAdmissionPolicy;
import io.github.kongweiguang.ja.redis.RedisExecutionAdmission;
import io.github.kongweiguang.ja.redis.RedisLiveEventChannel;
import io.github.kongweiguang.ja.redis.RedisOptions;
import java.net.URI;
import java.time.Duration;

RedisOptions redisOptions = RedisOptions.builder()
        .uri(URI.create("rediss://redis.internal:6379/0"))
        .keyPrefix("ja")
        .permitTtl(Duration.ofSeconds(60))
        .maxTotalConnections(16)
        .build();

try (RedisLiveEventChannel liveEvents = new RedisLiveEventChannel(redisOptions);
     RedisExecutionAdmission admission = new RedisExecutionAdmission(
             redisOptions, ExecutionAdmissionPolicy.defaults())) {
    // 传入 Ja.agent().liveEventChannel(liveEvents).executionAdmission(admission)
}
```

也可以传入宿主已有的 `JedisPool`（`new RedisLiveEventChannel(jedisPool, options)` / `new RedisExecutionAdmission(jedisPool, options, policy)`），调用 `close()` 时不会关闭由外部托管的连接池。

## 2. `RedisLiveEventChannel` 连接韧性设计

- **单监听器多路复用（`JedisPubSubBridge`）**：同节点上所有活跃 Run 共享一条懒启动的后台监听连接，按需动态执行 `SUBSCRIBE` / `UNSUBSCRIBE`，避免“一 Run 一连接”。
- **断线重连与 `PING` 看门狗**：内置轻量 `PING` 看门狗（每 `15s` 探活，`5s` 超时）检测半开 TCP 断连并主动触发 `disconnect()` 重连；在 `onUnsubscribe` 中对本地订阅表做一致性对账，确保取消订阅与重连竞态下不丢订阅。
- **故障隔离**：瞬态发布异常只记脱敏告警日志，不中断当前 `AgentRun`；丢失的增量帧由客户端通过 `Last-Event-ID` + `JdbcAgentStore` 里程碑重放自动收敛。

## 3. `RedisExecutionAdmission` 分布式准入与防时钟漂移

- **窄作用域优先获取**：运行准入按 `tenant -> global` 顺序获取，工具准入按 `per-run -> global` 顺序获取，防止单个饱和租户或运行挤占全局配额。
- **免疫 JVM 时钟漂移**：所有 ZSET 裁剪、获取与续期 Lua 脚本统一读取 **Redis 服务端 `TIME`**。
- **`EVALSHA` 缓存执行**：脚本优先通过 `EVALSHA` 下发，仅在脚本缓存未命中时自动回退到 `EVAL`。
- **后台租约续期**：单个守护调度器按 `permitRenewInterval`（默认 `max(100ms, permitTtl / 3)`）续期活跃许可；节点宕机后许可随 TTL 自动过期，无泄漏风险。
- **本地实时观测**：实现 `ExecutionAdmission.activeLocalRuns()` 与 `activeLocalTools()`，供 `JaHealthIndicator` 与指标采集直接读取本机负载。

## 4. Starter 自动装配配置

引入 `ja-redis` 后，在 Spring Boot 或 Solon 的 `application.yml` / `app.yml` 中启用：

```yaml
ja:
  agent:
    redis:
      enabled: true
      uri: ${JA_REDIS_URI}        # 支持 redis:// 或 rediss://（亦可分开配 host/port/password/database/ssl）
      key-prefix: ja
      connect-timeout: 2s
      socket-timeout: 2s
      permit-ttl: 60s
      max-total-connections: 16
      live-events-enabled: true
      admission-enabled: true
```

`RedisOptions.toString()` 与 Starter 配置类的 `toString()` 会严格脱敏 `password` 及 URI 中的 `userinfo`，避免凭据出现在日志或异常栈中。
