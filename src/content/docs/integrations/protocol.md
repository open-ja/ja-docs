---
title: 多协议转接器（ja-protocol）
description: 使用零 Web 框架依赖的 io.github.kongweiguang:ja-protocol 将 Ja Agent 运行流与结果适配为 OpenAI Chat Completions、Anthropic Messages、Google Gemini、AG-UI 1.0 与 Vercel AI SDK UI Message Stream v1 协议。
---

<!-- @author kongweiguang -->

`io.github.kongweiguang:ja-protocol`（模块路径 `capabilities/ja-protocol`，根包 `io.github.kongweiguang.ja.protocol`）是独立、可扩展的多协议转接层，将 Ja 内部运行事件流与最终结果实时翻译为外部大模型客户端或前端 SDK 所需的标准线协议。

该模块仅依赖 `ja-core`、`ja-ai` 与 `slf4j-api`，**零 Spring、零 Solon、零 Servlet 依赖**。它直接构建在 `ja-core` 的 **`WireEventTranslator` / `WireTranslationSession` / `WireFrame.Kind`** 协议底座之上，复用同一套 `EventDelivery`（先订阅后重放、去重、有界背压、心跳与断流检测）而不绑定任何 Web 容器。

## 1. 引入依赖

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-protocol</artifactId>
  <version>0.3.7</version>
</dependency>
```

（若已导入 `ja-bom`，可省略 `<version>`。）

## 2. 内置 5 套协议适配器对照表

通过 `ProtocolAdapters.defaults()`（或传入共享 `JsonCodec`）即可获取包含全部 5 套内置适配器的不可变 **`ProtocolAdapterRegistry`**：

| `protocolId` | 适配器类与入站转换器 | 必带流式响应头 | SSE 帧格式与终结符 | 非流式 JSON (`supportsNonStreaming()`) | 核心协议细节 |
| --- | --- | --- | --- | --- | --- |
| `openai-chat` | `OpenAiChatProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8` | 无名 `DATA`（无 `event:`）+ 尾哨兵 `RAW_DATA` `data: [DONE]` | **支持**（`chat.completion`） | 首包仅带 `delta.role = "assistant"`，后续包省略 `role`；支持 `delta.reasoning_content`；`tool_calls` 增量仅首包带 `id/type/name`；`include_usage` 输出独立空 `choices: []` 尾包；与 `ja-ai` `OpenAiCompletionsProvider` 双向闭环校验 |
| `anthropic-messages` | `AnthropicMessagesProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8`<br/>`Cache-Control: no-cache`<br/>`X-Accel-Buffering: no` | 具名 `NAMED_EVENT`（带 `event:` 行），**无 `[DONE]`** | **支持**（`type: "message"`） | 严格序列：`message_start` → 递增 `index` 配对的 `content_block_start` / `content_block_delta` / `content_block_stop`（支持 `thinking_delta`、`signature_delta`、`text_delta`、`input_json_delta`）→ `message_delta` → `message_stop`；心跳发 `event: ping`；与 `AnthropicMessagesProvider` 双向闭环校验 |
| `google-gemini` | `GeminiProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8`<br/>`Cache-Control: no-cache`<br/>`X-Accel-Buffering: no` | 无名 `DATA`（无 `event:`），**无 `[DONE]`** | **支持**（`GenerateContentResponse`） | 思考片段带 `{"text":"...","thought":true}`；工具调用带 `functionCall`；**仅终态帧**才输出 `finishReason`（`STOP` / `MAX_TOKENS` / `SAFETY`）与 5 字段 `usageMetadata`；与 `GoogleGeminiProvider` 双向闭环校验 |
| `ag-ui` | `AgUiProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8`<br/>`Cache-Control: no-cache` | 无名 `DATA`（无 `event:`），**无 `[DONE]`**；心跳发 `COMMENT`（`: keep-alive`） | **不支持**（`false`，调用 `encodeResponse` 快速失败） | AG-UI 1.0 完整状态机：`RUN_STARTED` → `STEP_STARTED/FINISHED`、5 段 `REASONING_*`、`TEXT_MESSAGE_*`、`TOOL_CALL_*`、HITL `interrupt`、`CUSTOM`（`ja.usage` / `ja.guardrail` / `ja.subrun.*`）；终态前强制闭合全部未关闭块，且 `RUN_ERROR` 与 `RUN_FINISHED` 严格互斥 |
| `vercel-ai-sdk` | `AiSdkProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8`<br/>**`x-vercel-ai-ui-message-stream: v1`**<br/>`Cache-Control: no-cache` | 无名 `DATA`（无 `event:`）+ 尾哨兵 `RAW_DATA` `data: [DONE]` | **支持**（合成 UI Message 摘要） | 对齐 AI SDK v5+/v6 `useChat()`：`start` / `start-step` / `finish-step`、`reasoning-*`、`text-*`、`tool-input-start/delta/available`（`inputTextDelta`）、`tool-output-available`（孤儿输出自动补齐 input 序列）、v6 `tool-approval-request`、kebab-case `finishReason`（`"stop"` / `"tool-calls"` / `"length"` / `"content-filter"` / `"error"` / `"other"`）、`error(errorText)` 与 `abort(reason)` |

> 全部 5 套适配器均统一暴露 `requestConverter()`，返回的转换器提供 `parse(String rawJson)` 与 `toRunRequest(Req parsed)`（及 `toRunRequest(String rawJson)`）两个标准入站方法。

:::caution[Vercel AI SDK 必带协议头]
使用 `vercel-ai-sdk` 时，HTTP 响应**必须**携带 `adapter.responseHeaders(true)` 返回的 **`x-vercel-ai-ui-message-stream: v1`**，否则前端 `useChat()` 会按旧版纯文本流解析导致消息丢弃。通过 Spring Starter 的 `protocolSseBridge.responseHeaders(adapter, true)`（或 Solon 中写入 `adapter.responseHeaders(true)`）即可零遗漏透传全部协议头。
:::

## 3. 安全边界：`ProtocolMediaPolicy` 与错误脱敏

### `ProtocolMediaPolicy`（默认关闭远端 URL，防御 SSRF）

入站请求转换器（`OpenAiChatRequestConverter`、`AnthropicMessagesRequestConverter`、`GeminiGenerateRequestConverter`、`AgUiRequestConverter`、`AiSdkRequestConverter`）统一受 **`ProtocolMediaPolicy`** 约束：

- **`allowRemoteMediaUrls`**：默认 **`false`**（Fail-Closed），拒绝客户端提交的 `http://` / `https://` 图片或文档 URL，防止服务端 SSRF；
- **`maxInlineBytes`**：默认 **`20 MiB`**（`ProtocolMediaPolicy.DEFAULT_MAX_INLINE_BYTES`），在 Base64 解码前先校界，防止大载荷耗尽内存；
- **`file://` URI**：无论策略如何配置，始终无条件拒绝。

```java
import io.github.kongweiguang.ja.ai.json.JacksonJsonCodec;
import io.github.kongweiguang.ja.protocol.ProtocolMediaPolicy;
import io.github.kongweiguang.ja.protocol.openai.OpenAiChatProtocolAdapter;

// 仅在受控内网网关并配合外层出口防火墙时按需放开远程 URL
ProtocolMediaPolicy policy = new ProtocolMediaPolicy(false, 10L * 1024 * 1024);
OpenAiChatProtocolAdapter adapter = new OpenAiChatProtocolAdapter(new JacksonJsonCodec(), policy);
```

### `ProtocolErrorPayload`（统一 HTTP 状态与凭据脱敏）

每个适配器通过 `ProtocolAdapter.encodeError(Throwable)` 输出各自协议的标准错误 JSON，并共享 **`ProtocolErrorPayload.from(Throwable)`**：
- 自动把 `JaException` / `JaErrorCode` / `SessionNotFoundException`（404）/ `SessionConflictException`（409）/ `SessionBusyException`（409）映射到确定性 HTTP 状态码；
- 所有错误消息均先经 `SensitiveDataSanitizer.sanitize(...)` 脱敏，绝不泄露 API Key、Bearer Token 或内部敏感凭据。

## 4. 接线示例（纯 Java / Spring Boot / Solon）

### 4.1 纯 Java（直接驱动 `EventDelivery` 或非流式编码）

```java
import io.github.kongweiguang.ja.agent.AgentRuntime;
import io.github.kongweiguang.ja.agent.delivery.DeliveryCursor;
import io.github.kongweiguang.ja.agent.delivery.EventDelivery;
import io.github.kongweiguang.ja.agent.delivery.WireEventTranslator;
import io.github.kongweiguang.ja.agent.run.AgentResult;
import io.github.kongweiguang.ja.agent.run.AgentRun;
import io.github.kongweiguang.ja.agent.run.RunRequest;
import io.github.kongweiguang.ja.agent.session.SessionKey;
import io.github.kongweiguang.ja.protocol.ProtocolAdapter;
import io.github.kongweiguang.ja.protocol.ProtocolAdapterRegistry;
import io.github.kongweiguang.ja.protocol.ProtocolAdapters;
import io.github.kongweiguang.ja.protocol.ProtocolResponseOptions;
import io.github.kongweiguang.ja.protocol.ProtocolStreamOptions;
import io.github.kongweiguang.ja.protocol.openai.OpenAiChatProtocolAdapter;
import java.time.Duration;

ProtocolAdapterRegistry registry = ProtocolAdapters.defaults();
OpenAiChatProtocolAdapter openAi =
        (OpenAiChatProtocolAdapter) registry.require(OpenAiChatProtocolAdapter.PROTOCOL_ID);

// 1. 解析入站 OpenAI 请求 -> RunRequest
RunRequest<String> request = openAi.requestConverter().toRunRequest(rawOpenAiJson);
SessionKey sessionKey = new SessionKey("tenant-acme", "user-42", "conv-001");
AgentRun<String> run = runtime.openSession(sessionKey).start(request);

// 2A. 流式：拿到 WireEventTranslator 直接接入 EventDelivery
ProtocolStreamOptions streamOptions = ProtocolStreamOptions.builder()
        .includeReasoning(true)
        .includeUsage(true)
        .emitToolResultsAsText(false) // 默认不将内部工具结果混入 assistant delta.content
        .build();
WireEventTranslator translator = openAi.streamTranslator(streamOptions);
EventDelivery delivery = runtime.eventDelivery();
var subscription = delivery.open(
        run.runKey(), DeliveryCursor.START, customEventSink, Duration.ofMinutes(5), translator);

// 2B. 非流式：等待终态后编码单份协议 JSON
AgentResult<String> result = run.result().toCompletableFuture().join();
String jsonResponse = openAi.encodeResponse(result, ProtocolResponseOptions.defaults());
```

### 4.2 Spring Boot（`ProtocolSseBridge`）

当 classpath 存在 `ja-protocol` 时，`ja-spring-boot-starter` 自动注册 `ProtocolAdapterRegistry` 与 `ProtocolSseBridge`，**默认不强制注册任何 HTTP 路由**，由业务 Controller 完全掌控鉴权、限流与 URL 路径：

```java
import io.github.kongweiguang.ja.agent.AgentRuntime;
import io.github.kongweiguang.ja.agent.run.AgentRun;
import io.github.kongweiguang.ja.agent.session.SessionKey;
import io.github.kongweiguang.ja.protocol.ProtocolAdapterRegistry;
import io.github.kongweiguang.ja.protocol.ProtocolResponseOptions;
import io.github.kongweiguang.ja.protocol.ProtocolStreamOptions;
import io.github.kongweiguang.ja.protocol.aisdk.AiSdkProtocolAdapter;
import io.github.kongweiguang.ja.protocol.openai.OpenAiChatProtocolAdapter;
import io.github.kongweiguang.ja.protocol.openai.OpenAiChatRequest;
import io.github.kongweiguang.ja.spring.web.ProtocolSseBridge;
import java.time.Duration;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

@RestController
public class CompatProtocolController {

    private final AgentRuntime runtime;
    private final ProtocolAdapterRegistry registry;
    private final ProtocolSseBridge protocolSseBridge;

    public CompatProtocolController(
            AgentRuntime runtime,
            ProtocolAdapterRegistry registry,
            ProtocolSseBridge protocolSseBridge) {
        this.runtime = runtime;
        this.registry = registry;
        this.protocolSseBridge = protocolSseBridge;
    }

    @PostMapping("/v1/chat/completions")
    public ResponseEntity<?> chatCompletions(@RequestBody String rawBody) {
        OpenAiChatProtocolAdapter adapter =
                (OpenAiChatProtocolAdapter) registry.require(OpenAiChatProtocolAdapter.PROTOCOL_ID);
        OpenAiChatRequest parsed = adapter.requestConverter().parse(rawBody);
        SessionKey key = new SessionKey("tenant-acme", "user-42", "openai-session");
        AgentRun<String> run = runtime.openSession(key)
                .start(adapter.requestConverter().toRunRequest(parsed));

        if (parsed.stream()) {
            ProtocolStreamOptions opts = ProtocolStreamOptions.builder()
                    .modelId(parsed.model())
                    .includeUsage(parsed.includeUsage())
                    .build();
            SseEmitter emitter = protocolSseBridge.bridge(
                    run.runKey(), (String) null, Duration.ofMinutes(5), adapter, opts);
            return ResponseEntity.ok()
                    .headers(protocolSseBridge.responseHeaders(adapter, true))
                    .body(emitter);
        }
        String json = adapter.encodeResponse(
                run.result().toCompletableFuture().join(),
                ProtocolResponseOptions.builder().modelId(parsed.model()).build());
        return ResponseEntity.ok().contentType(MediaType.APPLICATION_JSON).body(json);
    }

    @PostMapping("/v1/aisdk/chat")
    public ResponseEntity<SseEmitter> aiSdkChat(@RequestBody String rawBody) {
        AiSdkProtocolAdapter adapter =
                (AiSdkProtocolAdapter) registry.require(AiSdkProtocolAdapter.PROTOCOL_ID);
        SessionKey key = new SessionKey("tenant-acme", "user-42", "aisdk-session");
        AgentRun<String> run = runtime.openSession(key)
                .start(adapter.requestConverter().toRunRequest(rawBody));
        SseEmitter emitter = protocolSseBridge.bridge(
                run.runKey(), (String) null, Duration.ofMinutes(5), AiSdkProtocolAdapter.PROTOCOL_ID);
        // responseHeaders 自动包含 x-vercel-ai-ui-message-stream: v1 与 Cache-Control: no-cache
        return ResponseEntity.ok()
                .headers(protocolSseBridge.responseHeaders(adapter, true))
                .body(emitter);
    }
}
```

### 4.3 Solon（`ProtocolSseBridge`）

`ja-solon-starter` 提供 1:1 镜像的 `io.github.kongweiguang.ja.solon.web.ProtocolSseBridge` 与 `ProtocolAdapterRegistry`：

```java
import io.github.kongweiguang.ja.agent.AgentRuntime;
import io.github.kongweiguang.ja.agent.run.AgentRun;
import io.github.kongweiguang.ja.agent.session.SessionKey;
import io.github.kongweiguang.ja.protocol.ProtocolAdapterRegistry;
import io.github.kongweiguang.ja.protocol.ProtocolStreamOptions;
import io.github.kongweiguang.ja.protocol.agui.AgUiProtocolAdapter;
import io.github.kongweiguang.ja.solon.web.ProtocolSseBridge;
import java.time.Duration;
import org.noear.solon.annotation.Body;
import org.noear.solon.annotation.Controller;
import org.noear.solon.annotation.Inject;
import org.noear.solon.annotation.Mapping;
import org.noear.solon.annotation.Post;
import org.noear.solon.core.handle.Context;
import org.noear.solon.web.sse.SseEmitter;

@Controller
public class CompatAgUiController {

    @Inject
    private AgentRuntime runtime;

    @Inject
    private ProtocolAdapterRegistry registry;

    @Inject
    private ProtocolSseBridge protocolSseBridge;

    @Post
    @Mapping("/v1/agui/run")
    public SseEmitter runAgUi(@Body String rawBody, Context ctx) {
        AgUiProtocolAdapter adapter =
                (AgUiProtocolAdapter) registry.require(AgUiProtocolAdapter.PROTOCOL_ID);
        SessionKey key = new SessionKey("tenant-acme", "user-42", "agui-session");
        AgentRun<String> run = runtime.openSession(key)
                .start(adapter.requestConverter().toRunRequest(rawBody));
        ctx.contentType(adapter.contentType(true));
        adapter.responseHeaders(true).forEach(ctx::headerSet);
        return protocolSseBridge.bridge(
                run.runKey(), (String) null, Duration.ofMinutes(5), adapter, ProtocolStreamOptions.defaults());
    }
}
```

## 5. 自定义 `ProtocolAdapter` 与 `WireEventTranslator`

如需对接企业内部私有流式协议，只需实现 `ProtocolAdapter`（和每连接有状态的 `WireTranslationSession`），再注册进 `ProtocolAdapterRegistry`（Spring Boot / Solon 中直接声明为 `@Bean` 即可自动并入注册表）：

```java
import io.github.kongweiguang.ja.agent.delivery.LiveRunEvent;
import io.github.kongweiguang.ja.agent.delivery.WireCompletionContext;
import io.github.kongweiguang.ja.agent.delivery.WireEventTranslator;
import io.github.kongweiguang.ja.agent.delivery.WireFrame;
import io.github.kongweiguang.ja.agent.delivery.WireTranslationSession;
import io.github.kongweiguang.ja.agent.event.AgentEvent;
import io.github.kongweiguang.ja.agent.run.AgentResult;
import io.github.kongweiguang.ja.agent.run.RunKey;
import io.github.kongweiguang.ja.agent.store.JournalEvent;
import io.github.kongweiguang.ja.ai.stream.AssistantMessageEvent;
import io.github.kongweiguang.ja.protocol.ProtocolAdapter;
import io.github.kongweiguang.ja.protocol.ProtocolAdapterRegistry;
import io.github.kongweiguang.ja.protocol.ProtocolAdapters;
import io.github.kongweiguang.ja.protocol.ProtocolErrorPayload;
import io.github.kongweiguang.ja.protocol.ProtocolResponseOptions;
import io.github.kongweiguang.ja.protocol.ProtocolStreamOptions;
import java.util.List;

public final class CustomNdjsonProtocolAdapter implements ProtocolAdapter {
    @Override
    public String protocolId() {
        return "custom-corp-v1";
    }

    @Override
    public String contentType(boolean streaming) {
        return streaming ? "text/event-stream; charset=utf-8" : "application/json";
    }

    @Override
    public WireEventTranslator streamTranslator(ProtocolStreamOptions options) {
        return sessionCtx -> new WireTranslationSession() {
            @Override
            public List<WireFrame> onLiveEvent(LiveRunEvent liveEvent, long journalCursor) {
                if (liveEvent.event() instanceof AgentEvent.MessageDelta md
                        && md.delta() instanceof AssistantMessageEvent.TextDelta td) {
                    return List.of(WireFrame.data("{\"delta\":" + quote(td.delta()) + "}"));
                }
                return List.of();
            }

            @Override
            public List<WireFrame> onReplayedJournal(JournalEvent journalEvent, long streamEpoch) {
                return List.of();
            }

            @Override
            public List<WireFrame> onGap(RunKey runKey, long expected, long high, String reason) {
                return List.of(WireFrame.comment("gap:" + reason));
            }

            @Override
            public List<WireFrame> onHeartbeat() {
                return List.of(WireFrame.comment("keep-alive"));
            }

            @Override
            public List<WireFrame> onComplete(WireCompletionContext context) {
                return List.of(WireFrame.rawData("[DONE]"));
            }
        };
    }

    @Override
    public String encodeResponse(AgentResult<?> result, ProtocolResponseOptions options) {
        String text = result.finalMessage() != null ? result.finalMessage().text() : "";
        return "{\"text\":" + quote(text) + "}";
    }

    @Override
    public String encodeError(Throwable error) {
        ProtocolErrorPayload payload = ProtocolErrorPayload.from(error);
        return "{\"code\":" + quote(payload.errorCode()) + ",\"message\":" + quote(payload.message()) + "}";
    }

    private static String quote(String s) {
        return "\"" + s.replace("\\", "\\\\").replace("\"", "\\\"") + "\"";
    }
}

// 追加或覆盖到默认注册表
ProtocolAdapterRegistry customRegistry = ProtocolAdapters.defaults()
        .toBuilder()
        .register(new CustomNdjsonProtocolAdapter())
        .build();
```

`WireTranslationSession` 的每次回调都在单订阅专属虚拟线程上严格串行执行，因此实现类可以安全维护每连接局部状态（如块索引、未闭合块集合、累计用量）而无需加锁。
