---
title: Protocol Adapters (ja-protocol)
description: Adapt Ja agent runs and event streams to OpenAI Chat Completions, Anthropic Messages, Google Gemini, AG-UI 1.0, and Vercel AI SDK UI Message Stream v1 using zero-framework io.github.kongweiguang:ja-protocol.
---

<!-- @author kongweiguang -->

`io.github.kongweiguang:ja-protocol` (module path `capabilities/ja-protocol`, root package `io.github.kongweiguang.ja.protocol`) is a standalone, extensible wire protocol adapter layer that translates Ja's internal run streams and terminal results into external LLM client and AI frontend protocols.

The module depends only on `ja-core`, `ja-ai`, and `slf4j-api`—with **zero Spring, Solon, or Servlet dependencies**. It plugs directly into `ja-core`'s **`WireEventTranslator` / `WireTranslationSession` / `WireFrame.Kind`** SPI so every protocol inherits `EventDelivery`'s subscribe-before-replay engine, deduplication, bounded per-subscriber backpressure, heartbeats, and mid-stream gap detection without coupling to any web container.

## 1. Dependency

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-protocol</artifactId>
  <version>0.3.7</version>
</dependency>
```

(Omit `<version>` when importing `ja-bom`.)

## 2. Built-in Protocol Adapter Matrix

`ProtocolAdapters.defaults()` (or `defaults(JsonCodec)`) returns an immutable **`ProtocolAdapterRegistry`** pre-populated with all 5 built-in adapters:

| `protocolId` | Adapter & Inbound Converter | Streaming Headers | SSE Framing & Sentinel | Non-Streaming (`supportsNonStreaming()`) | Key Wire Semantics |
| --- | --- | --- | --- | --- | --- |
| `openai-chat` | `OpenAiChatProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8` | Unnamed `DATA` (no `event:`) + trailing `RAW_DATA` `data: [DONE]` | **Yes** (`chat.completion`) | `delta.role = "assistant"` on first chunk only; optional `delta.reasoning_content`; indexed `tool_calls` deltas omit repeated `id/type/name`; `include_usage` emits trailing empty `choices: []` chunk; round-trip verified against `ja-ai`'s `OpenAiCompletionsProvider` |
| `anthropic-messages` | `AnthropicMessagesProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8`<br/>`Cache-Control: no-cache`<br/>`X-Accel-Buffering: no` | Named `NAMED_EVENT` (`event:` line), **no `[DONE]`** | **Yes** (`type: "message"`) | Strict sequence: `message_start` → paired `content_block_start` / `content_block_delta` / `content_block_stop` with monotonic `index` (`thinking_delta`, `signature_delta`, `text_delta`, `input_json_delta`) → `message_delta` → `message_stop`; heartbeats emit `event: ping`; round-trip verified against `AnthropicMessagesProvider` |
| `google-gemini` | `GeminiProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8`<br/>`Cache-Control: no-cache`<br/>`X-Accel-Buffering: no` | Unnamed `DATA` (no `event:`), **no `[DONE]`** | **Yes** (`GenerateContentResponse`) | Thinking parts carry `{"text":"...","thought":true}`; tool calls emit `functionCall`; `finishReason` (`STOP` / `MAX_TOKENS` / `SAFETY`) and 5-field `usageMetadata` are emitted **exclusively on the terminal chunk**; round-trip verified against `GoogleGeminiProvider` |
| `ag-ui` | `AgUiProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8`<br/>`Cache-Control: no-cache` | Unnamed `DATA` (no `event:`), **no `[DONE]`**; heartbeat emits `COMMENT` (`: keep-alive`) | **No** (`false`; `encodeResponse` fails fast) | Full AG-UI 1.0 state machine: `RUN_STARTED`, `STEP_STARTED/FINISHED`, 5-part `REASONING_*`, `TEXT_MESSAGE_*`, `TOOL_CALL_*`, HITL `interrupt`, `CUSTOM` (`ja.usage`, `ja.guardrail`, `ja.subrun.*`); closes all open blocks before terminal event; `RUN_ERROR` and `RUN_FINISHED` are strictly mutually exclusive |
| `vercel-ai-sdk` | `AiSdkProtocolAdapter`<br/>`requestConverter()` | `Content-Type: text/event-stream; charset=utf-8`<br/>**`x-vercel-ai-ui-message-stream: v1`**<br/>`Cache-Control: no-cache` | Unnamed `DATA` (no `event:`) + trailing `RAW_DATA` `data: [DONE]` | **Yes** (synthesized UI Message summary) | Matches AI SDK v5+/v6 `useChat()`: `start` / `start-step` / `finish-step`, `reasoning-*`, `text-*`, `tool-input-start/delta/available` (`inputTextDelta`), `tool-output-available` (auto-backfills input sequence for orphan outputs), v6 `tool-approval-request`, kebab-case `finishReason` (`"stop"` / `"tool-calls"` / `"length"` / `"content-filter"` / `"error"` / `"other"`), `error(errorText)`, `abort(reason)` |

> All 5 adapters expose a unified `requestConverter()` returning a converter with `parse(String rawJson)` and `toRunRequest(Req parsed)` (plus `toRunRequest(String rawJson)`).

:::caution[Mandatory Vercel AI SDK Header]
When serving `vercel-ai-sdk` streams, your HTTP response **must** include **`x-vercel-ai-ui-message-stream: v1`** from `adapter.responseHeaders(true)`. Without it, AI SDK `useChat()` clients treat the payload as legacy text. Pass `protocolSseBridge.responseHeaders(adapter, true)` on Spring's `ResponseEntity` (or copy `adapter.responseHeaders(true)` onto Solon's `Context`) to emit every protocol header reliably.
:::

## 3. Security Boundaries: `ProtocolMediaPolicy` & Redacted Errors

### `ProtocolMediaPolicy` (Fail-Closed SSRF Defaults)

All inbound request converters enforce **`ProtocolMediaPolicy`**:

- **`allowRemoteMediaUrls`**: defaults to **`false`** (fail-closed), rejecting client-supplied `http://` / `https://` image or document URLs to prevent server-side SSRF;
- **`maxInlineBytes`**: defaults to **`20 MiB`** (`ProtocolMediaPolicy.DEFAULT_MAX_INLINE_BYTES`), checked before base64 decoding to prevent memory exhaustion;
- **`file://` URIs**: unconditionally rejected regardless of policy settings.

```java
import io.github.kongweiguang.ja.ai.json.JacksonJsonCodec;
import io.github.kongweiguang.ja.protocol.ProtocolMediaPolicy;
import io.github.kongweiguang.ja.protocol.openai.OpenAiChatProtocolAdapter;

// Keep allowRemoteMediaUrls = false unless protected by a dedicated egress proxy
ProtocolMediaPolicy policy = new ProtocolMediaPolicy(false, 10L * 1024 * 1024);
OpenAiChatProtocolAdapter adapter = new OpenAiChatProtocolAdapter(new JacksonJsonCodec(), policy);
```

### `ProtocolErrorPayload` (Consistent HTTP Statuses & Secret Redaction)

Every adapter encodes failures via `ProtocolAdapter.encodeError(Throwable)` backed by **`ProtocolErrorPayload.from(Throwable)`**:
- Maps `JaException` / `JaErrorCode` / `SessionNotFoundException` (`404`) / `SessionConflictException` (`409`) / `SessionBusyException` (`409`) to deterministic HTTP statuses;
- Runs every message through `SensitiveDataSanitizer.sanitize(...)` so API keys, bearer tokens, and secrets never leak to clients.

## 4. Wiring Examples (Pure Java / Spring Boot / Solon)

### 4.1 Pure Java (`EventDelivery` & Non-Streaming)

```java
import io.github.kongweiguang.ja.agent.AgentRuntime;
import io.github.kongweiguang.ja.agent.delivery.DeliveryCursor;
import io.github.kongweiguang.ja.agent.delivery.EventDelivery;
import io.github.kongweiguang.ja.agent.delivery.WireEventTranslator;
import io.github.kongweiguang.ja.agent.run.AgentResult;
import io.github.kongweiguang.ja.agent.run.AgentRun;
import io.github.kongweiguang.ja.agent.run.RunRequest;
import io.github.kongweiguang.ja.agent.session.SessionKey;
import io.github.kongweiguang.ja.protocol.ProtocolAdapterRegistry;
import io.github.kongweiguang.ja.protocol.ProtocolAdapters;
import io.github.kongweiguang.ja.protocol.ProtocolResponseOptions;
import io.github.kongweiguang.ja.protocol.ProtocolStreamOptions;
import io.github.kongweiguang.ja.protocol.openai.OpenAiChatProtocolAdapter;
import java.time.Duration;

ProtocolAdapterRegistry registry = ProtocolAdapters.defaults();
OpenAiChatProtocolAdapter openAi =
        (OpenAiChatProtocolAdapter) registry.require(OpenAiChatProtocolAdapter.PROTOCOL_ID);

// 1. Parse inbound OpenAI JSON -> RunRequest
RunRequest<String> request = openAi.requestConverter().toRunRequest(rawOpenAiJson);
SessionKey sessionKey = new SessionKey("tenant-acme", "user-42", "conv-001");
AgentRun<String> run = runtime.openSession(sessionKey).start(request);

// 2A. Streaming: plug WireEventTranslator directly into EventDelivery
ProtocolStreamOptions streamOptions = ProtocolStreamOptions.builder()
        .includeReasoning(true)
        .includeUsage(true)
        .emitToolResultsAsText(false) // keeps internal tool outputs out of delta.content by default
        .build();
WireEventTranslator translator = openAi.streamTranslator(streamOptions);
EventDelivery delivery = runtime.eventDelivery();
var subscription = delivery.open(
        run.runKey(), DeliveryCursor.START, customEventSink, Duration.ofMinutes(5), translator);

// 2B. Non-streaming: encode single protocol JSON body after completion
AgentResult<String> result = run.result().toCompletableFuture().join();
String jsonResponse = openAi.encodeResponse(result, ProtocolResponseOptions.defaults());
```

### 4.2 Spring Boot (`ProtocolSseBridge`)

When `ja-protocol` is on the classpath, `ja-spring-boot-starter` auto-configures `ProtocolAdapterRegistry` and `ProtocolSseBridge` **without forcing any default HTTP routes**, keeping authentication, rate-limiting, and URL layout completely under your controller's control:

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
        // responseHeaders includes x-vercel-ai-ui-message-stream: v1 and Cache-Control: no-cache
        return ResponseEntity.ok()
                .headers(protocolSseBridge.responseHeaders(adapter, true))
                .body(emitter);
    }
}
```

### 4.3 Solon (`ProtocolSseBridge`)

`ja-solon-starter` provides the 1:1 mirror `io.github.kongweiguang.ja.solon.web.ProtocolSseBridge` and `ProtocolAdapterRegistry`:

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

## 5. Custom `ProtocolAdapter` & `WireEventTranslator`

To serve a proprietary enterprise wire format, implement `ProtocolAdapter` with a per-connection `WireTranslationSession` and register it in `ProtocolAdapterRegistry` (or expose it as a Spring/Solon `@Bean` for automatic registration):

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

// Append or override in the default registry
ProtocolAdapterRegistry customRegistry = ProtocolAdapters.defaults()
        .toBuilder()
        .register(new CustomNdjsonProtocolAdapter())
        .build();
```

Every `WireTranslationSession` callback runs serially on the subscription's dedicated virtual-thread writer loop, so implementations can keep per-connection state (block indices, open blocks, accumulated usage) safely without locks.
