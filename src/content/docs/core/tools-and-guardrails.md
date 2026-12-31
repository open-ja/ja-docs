---
title: 工具、中间件与安全守卫
description: 从零掌握 @JaTool（标量/对象 Record/POJO/返回值/自动注入）、-parameters 与 @JsonProperty、Tools.define、ToolOrigin、ToolGuardrail、AgentMiddleware 与大输出保护。
---

<!-- @author kongweiguang -->

工具（Tool）是 Agent 与业务系统交互的手脚；守卫（`ToolGuardrail`）决定某次调用能不能放行、需不需要审批或改写参数；中间件（`AgentMiddleware`）则让你沿执行链路的 5 个关键点位介入上下文、工具与轮次控制。

本文从新手最容易困惑的**参数命名、对象参数、返回值、自动注入**讲起，一直覆盖到生产级的守卫、中间件与并发安全规则。

---

## 1. 定义工具（从新手到进阶）

### 1.1 基础标量参数、`@JaParam`、`-parameters` 与 `@JsonProperty`

用 `@JaTool` 标注一个 **`public`** 方法，用 `@JaParam` 给参数写说明、控制是否必填：

```java
import io.github.kongweiguang.ja.agent.tool.JaParam;
import io.github.kongweiguang.ja.agent.tool.JaTool;
import io.github.kongweiguang.ja.agent.tool.ReplayPolicy;
import java.util.Optional;

public class WeatherTools {
    @JaTool(
            name = "get_weather",
            description = "查询指定城市的实时天气",
            readOnly = true,
            concurrencySafe = true,
            replayPolicy = ReplayPolicy.SAFE)
    public String getWeather(
            @JaParam(description = "城市名称，例如 上海") String city,
            @JaParam(description = "温度单位：celsius 或 fahrenheit", required = false) String unit,
            Optional<String> language) {
        String effectiveUnit = unit == null || unit.isBlank() ? "celsius" : unit;
        String effectiveLang = language == null ? "zh-CN" : language.orElse("zh-CN");
        return city + " 当前晴，24°（单位=" + effectiveUnit + "，语言=" + effectiveLang + "）";
    }
}
```

必须搞清楚的三条参数规则：

1. **`@JaParam` 没有 `name` 属性**：它只有 `description()`（默认 `""`）和 `required()`（默认 `true`）。参数名按以下优先级读取：
   - 若参数上标了 Jackson 的 `@JsonProperty("custom_name")`（且非空白），优先使用该别名；
   - 否则读取反射 API 的 `parameter.getName()`——这**要求编译时开启 `-parameters`**（详见 [快速开始](/guide/quickstart#前置要求)）。如果既没开 `-parameters` 也没写 `@JsonProperty`，Schema 字段名会退化成 `arg0`、`arg1`！
2. **如何声明可选参数？**
   - 标 `@JaParam(required = false)`；
   - 或直接把类型写成 `Optional<T>`（不标 `@JaParam` 时也会自动识别为非必填）。
3. **基本类型（`int` / `boolean` / `double` 等）注意**：如果大模型未传或传了 `null`，框架绑定参数时会抛出 `INVALID_ARGUMENT`（`Missing primitive parameter`）。可选数值参数请用包装类型（`Integer` / `Boolean` / `Double`）或 `Optional<T>`。

### 1.2 对象参数怎么写？（Java `Record` vs 普通 POJO）

工具参数可以直接传一个对象，支持**嵌套对象、`List<T>`、`Map<String, T>`、`Enum`、`Optional<T>`、`BigDecimal`、`UUID`、`URI`、`URL` 以及 `java.time.*`（`Instant` / `LocalDate` / `LocalDateTime` / `Duration` 等）**。

**最推荐用 Java `Record`**：字段名由语言规范强制写入字节码，且 Jackson 2 反序列化开箱即用。

```java
import com.fasterxml.jackson.annotation.JsonProperty;
import io.github.kongweiguang.ja.agent.tool.JaParam;
import io.github.kongweiguang.ja.agent.tool.JaTool;
import io.github.kongweiguang.ja.agent.tool.ReplayPolicy;
import io.github.kongweiguang.ja.agent.tool.ToolCallContext;
import io.github.kongweiguang.ja.ai.stream.CancellationToken;
import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

public enum RefundReason {
    DAMAGED,
    WRONG_ITEM,
    NO_LONGER_NEEDED
}

public record RefundItem(
        @JaParam(description = "商品 SKU 编码") String skuId,
        @JaParam(description = "退货数量") int quantity) {}

public record RefundRequest(
        @JaParam(description = "订单编号，例如 ORD-1024") String orderId,
        @JaParam(description = "退款金额（元）") BigDecimal amount,
        @JaParam(description = "退款原因枚举") RefundReason reason,
        @JaParam(description = "补充说明", required = false) String note,
        Optional<String> operatorRemark, // Optional<T> 自动视为非必填
        @JsonProperty("refund_items")
        @JaParam(description = "需要退款的商品明细") List<RefundItem> items) {}

public class OrderTools {
    @JaTool(
            name = "refund_order",
            description = "对指定已支付订单发起退款",
            requiresApproval = true,
            replayPolicy = ReplayPolicy.NEVER)
    public String refundOrder(
            @JaParam(description = "退款请求参数") RefundRequest request,
            ToolCallContext context,           // 自动注入，不进入 Schema
            CancellationToken cancellation) {  // 自动注入，不进入 Schema
        cancellation.throwIfCancelled();
        return "tenant=" + context.sessionKey().tenantId()
                + ", accepted refund for " + request.orderId()
                + ", amount=" + request.amount()
                + ", items=" + request.items().size();
    }
}
```

#### 生成的 Draft 2020-12 JSON Schema（非常重要！）

Ja **不会**把单对象参数“拍平”到顶层，而是会以**方法参数名**（这里是 `request`）包一层对象：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "request": {
      "type": "object",
      "description": "退款请求参数",
      "properties": {
        "orderId": { "type": "string", "description": "订单编号，例如 ORD-1024" },
        "amount": { "type": "number", "description": "退款金额（元）" },
        "reason": {
          "type": "string",
          "enum": ["DAMAGED", "WRONG_ITEM", "NO_LONGER_NEEDED"],
          "description": "退款原因枚举"
        },
        "note": { "type": "string", "description": "补充说明" },
        "operatorRemark": { "type": "string" },
        "refund_items": {
          "type": "array",
          "description": "需要退款的商品明细",
          "items": {
            "type": "object",
            "properties": {
              "skuId": { "type": "string", "description": "商品 SKU 编码" },
              "quantity": { "type": "integer", "description": "退货数量" }
            },
            "required": ["skuId", "quantity"],
            "additionalProperties": false
          }
        }
      },
      "required": ["orderId", "amount", "reason", "refund_items"],
      "additionalProperties": false
    }
  },
  "required": ["request"],
  "additionalProperties": false
}
```

大模型实际调用时会传入：

```json
{
  "request": {
    "orderId": "ORD-1024",
    "amount": 99.5,
    "reason": "DAMAGED",
    "refund_items": [{ "skuId": "SKU-001", "quantity": 1 }]
  }
}
```

#### 对象参数的 4 条必看规则

1. **外层参数名仍受 `-parameters` 影响**：`RefundRequest` 内部的 Record 字段名天然保留在字节码中，但方法签名上的 `request` 仍需开启 `-parameters`（或在参数前加 `@JsonProperty("request")`）。
2. **优先用 `Record`，普通 POJO 必须可被 Jackson 反序列化**：`JavaTypeSchemaGenerator` 生成 Schema 时会扫描 POJO 的 `private` 字段，但运行时 `ReflectiveToolRegistrar` 使用默认可见性的 Jackson 2 `ObjectMapper` 反序列化。若使用普通 `class`，务必提供 **无参构造 + getter/setter**（或 `@JsonCreator`）。
3. **不支持循环引用对象**：例如树节点 `class Node { List<Node> children; }`，生成 Schema 时会直接快速失败报错：`Cyclic schema type is not supported`。
4. **不想要外层 `"request": { ... }` 这一层嵌套？**
   - 参数不多（2～5 个）时，直接写成多个平铺的方法参数最清晰，模型调用准确率也最高；
   - 参数非常多且希望顶层 JSON 直接反序列化成对象时，改用下文 1.5 的 **`Tools.define(...)`** 编程式注册。

### 1.3 自动注入的运行时参数（不会出现在 JSON Schema）

以下 3 种类型只要出现在 `@JaTool` 方法签名任意位置，Ja 会自动注入，**模型完全看不到它们**：

| 参数类型 | 作用与常用方法 |
| --- | --- |
| `ToolCallContext` | 当前调用上下文：`sessionKey()`（含 `tenantId` / `userId` / `sessionId`）、`runKey()`、`toolCallId()`、`executionKey()`（跨安全重放稳定的业务幂等键）、`attempt()`（重试计数）、`cancellation()`、`updateSink()` |
| `CancellationToken` | 协作式取消令牌：`isCancelled()`、`throwIfCancelled()`、`onCancel(...)` |
| `ToolUpdateSink` | 渐进式过程更新回调：调用 **`updates.onUpdate(ToolResult.text("..."))`**（注意**没有** `emitText` 方法） |

```java
import io.github.kongweiguang.ja.agent.tool.JaParam;
import io.github.kongweiguang.ja.agent.tool.JaTool;
import io.github.kongweiguang.ja.agent.tool.ReplayPolicy;
import io.github.kongweiguang.ja.agent.tool.ToolCallContext;
import io.github.kongweiguang.ja.agent.tool.ToolResult;
import io.github.kongweiguang.ja.agent.tool.ToolUpdateSink;
import io.github.kongweiguang.ja.ai.stream.CancellationToken;

public class OrderQueryTools {
    @JaTool(
            name = "query_order",
            description = "按订单号查询当前状态",
            readOnly = true,
            concurrencySafe = true,
            replayPolicy = ReplayPolicy.SAFE)
    public String queryOrder(
            @JaParam(description = "订单编号，例如 ORD-1024") String orderId,
            ToolCallContext ctx,
            CancellationToken cancellation,
            ToolUpdateSink updates) {
        updates.onUpdate(ToolResult.text("正在查询订单 " + orderId + " ..."));
        cancellation.throwIfCancelled();
        return "tenant=" + ctx.sessionKey().tenantId()
                + ", execKey=" + ctx.executionKey()
                + ", order=" + orderId
                + ", status=PAID";
    }
}
```

### 1.4 `@JaTool` 支持的返回值类型

`ReflectiveToolRegistrar` 会自动把以下返回值统一转换成 `ToolResult`：

| 返回类型 | 转换行为 |
| --- | --- |
| `String` | 封装为成功的 `ToolResult.text(str)` |
| `ToolResult` | 原样透传（可精细控制 `isError`、`details`、`terminate`、多模态 `ContentBlock`） |
| `Map<String, Object>` | Jackson 2 序列化为 JSON 文本，并归一化解析写入 `details` |
| `ContentBlock` / `List<ContentBlock>` | 直接作为模型可见内容块（适合返回图片等非文本结果） |
| 任意 POJO / `Record` / 集合 / 数字 / 布尔 | Jackson 2 序列化为 JSON 文本，并尝试解析写入 `details` |
| `void` / 返回 `null` | 封装为 `ToolResult.text("")` |
| `CompletionStage<T>` / `CompletableFuture<T>` | 异步等待完成后，再按上述规则转换内部结果 `T` |

### 1.5 三种注册方式与 `ToolOrigin`

Ja 同时支持**注解反射式（`@JaTool`）**、**编程零反射式（`Tools.define`）**和**完整 SPI（实现 `AgentTool`）**：

1. **`@JaTool` + `toolsFromObject(bean)`**：在纯 Java 中传入 `Ja.agent().toolsFromObject(new OrderTools())`；在 Spring Boot / Solon 中直接加 `@Component` 即可自动扫描注册。
2. **编程式零反射 `Tools.define(...)`**（适合动态 Schema、平铺顶层 JSON 参数，或对启动耗时/反射敏感的场景）：

```java
import io.github.kongweiguang.ja.agent.tool.ReplayPolicy;
import io.github.kongweiguang.ja.agent.tool.ToolFlags;
import io.github.kongweiguang.ja.agent.tool.ToolResult;
import io.github.kongweiguang.ja.agent.tool.Tools;
import io.github.kongweiguang.ja.ai.json.JacksonJsonCodec;
import io.github.kongweiguang.ja.ai.json.JsonMaps;
import java.util.concurrent.CompletableFuture;

record FlatOrderFilter(String orderId, String status) {}

var jsonCodec = new JacksonJsonCodec();
var flatSearchTool = Tools.define(
        "search_orders",
        "按顶层条件检索订单（平铺参数，无外层 request 包装）",
        JsonMaps.builder()
                .put("type", "object")
                .put("properties", JsonMaps.builder()
                        .put("orderId", JsonMaps.builder().put("type", "string").build())
                        .put("status", JsonMaps.builder().put("type", "string").build())
                        .build())
                .put("additionalProperties", false)
                .build(),
        ToolFlags.builder()
                .readOnly(true)
                .concurrencySafe(true)
                .replayPolicy(ReplayPolicy.SAFE)
                .build(),
        (ctx, args, cancel, updates) -> {
            FlatOrderFilter filter = jsonCodec.fromJson(jsonCodec.toJson(args), FlatOrderFilter.class);
            return CompletableFuture.completedFuture(
                    ToolResult.text("matched tenant=" + ctx.sessionKey().tenantId() + " filter=" + filter));
        });
```

3. **自定义 `AgentTool` SPI**：当你需要定制 `origin()` 或把外部环境/策略摘要纳入 `environmentFingerprint()`（审批挂起后防环境漂移）时直接实现 `AgentTool` 接口即可。

:::tip[不要用工具名前缀猜来源：使用密封接口 `ToolOrigin`]
Ja 0.3.6 为每个工具提供强类型密封接口 **`ToolOrigin`**（通过 `AgentTool.origin()` 获取）：
- `ToolOrigin.Local`：宿主 JVM 内的 `@JaTool` 或 `Tools.define` 本地工具；
- `ToolOrigin.Extension`：由 `AgentExtension`（如 Skills、Workspace）注册的扩展工具；
- `ToolOrigin.Mcp`：由 `McpExtension` 桥接的远端 MCP 工具。
:::

### 1.6 `@JaTool` / `ToolFlags` 全属性与批执行并发规则

| 属性 | 默认值 | 运行时效果 |
| --- | --- | --- |
| `name` / `description` | 方法名 / `""` | 暴露给模型的名称与说明 |
| `readOnly` | `false` | 声明是否只读、无业务副作用 |
| `concurrencySafe` | `true` | 是否可与其他并发安全工具在虚拟线程并行执行 |
| `evictable` / `prunable` | `true` / `true` | 设为 `prunable = false` 可保护关键上下文不被 Tier-1 裁剪 |
| `requiresApproval` | `false` | 强制人工审批（不可被守卫 `AskInput` 或内置 `ask_user` 绕过） |
| `target`（`ToolFlags.executionTarget`） | `HOST` | `HOST` 在宿主 JVM 执行；`EXTERNAL` 挂起为 `SuspensionKind.EXTERNAL_CALL` 由客户端或远端 Worker 执行 |
| `returnDirect` | `false` | 整批成功且全部为 `returnDirect = true` 时直接作为最终回复结束本轮 |
| `replayPolicy` | `NEVER` | `SAFE`（崩溃可安全重放）或 `NEVER`（状态未明时转 `OUTCOME_UNKNOWN`） |
| `deferred` | `false` | 设为 `true` 时不随首轮全量发送，需由模型经内置 `tool_search` 按需发现后加载 |
| `tags` | `{}` | 可选发现标签，用于提升 `tool_search`（BM25）召回权重 |

**批执行并发规则**：在 `ToolBatchExecutor` 中，**仅当** `ToolExecutionPolicy.mode() == PARALLEL` 且**该批次内所有可执行工具均 `concurrencySafe = true`** 时，才会在虚拟线程上并行执行（并发度受 `maxConcurrent` 限制）；只要有一个可执行工具声明了 `concurrencySafe = false`，整批都会退化为串行执行。无论并行还是串行，**结果始终按模型原始调用顺序落盘提交**。

---

## 2. 三层安全守卫：`InputGuardrail`、`OutputGuardrail` 与 `ToolGuardrail`

Ja 提供输入、输出与工具三道独立守卫边界：
- **`InputGuardrail`**：位于 `io.github.kongweiguang.ja.agent.middleware`，在用户消息进入模型上下文前执行拦截、改写或拒收（内置 `PromptInjectionGuardrail`、`PiiRedactionGuardrail`、`ContentLengthGuardrail`）；
- **`OutputGuardrail`**：在助手消息落盘前执行校验、脱敏或有界重试（默认最多重试 `2` 次，可通过 `ja.agent.guardrail.max-output-guard-retries` 调整）；
- **`ToolGuardrail`**：在 `PREPARE_TOOLS` 阶段执行，返回 5 种密封 **`GuardrailDecision`**：

| 变体 | 构造签名 | 效果 |
| --- | --- | --- |
| `Allow` | `new GuardrailDecision.Allow()` | 放行 |
| `Deny` | `new GuardrailDecision.Deny(String reason)` | 拒绝并将原因回传给模型 |
| `Transform` | `new GuardrailDecision.Transform(Map<String, Object> arguments)` | 改写参数后**强制二次 Schema 校验** |
| `AskApproval` | `new GuardrailDecision.AskApproval(String reason, Map<String, Object> argumentSummary)` | 挂起等待人工审批 |
| `AskInput` | `new GuardrailDecision.AskInput(String title, String description, Map<String, Object> schema)` | 挂起弹出表单收集信息（不能绕过强制审批） |

**评估不变量（非常重要）**：
- **单趟不短路**：预检会对整批每个调用跑完所有守卫与 `beforeToolCall`，不会在遇到第一个 `AskApproval` 时提前停止——因此**后置的 `Deny` 永远压过前置的 `AskApproval`**。
- **改参必重检**：`Transform` 改写参数后，框架会立即用工具 Schema 重新校验，防止守卫产出非法参数。
- **不可绕过强制审批**：如果工具标记了 `requiresApproval = true`（或在 `ApprovalPolicy.requiredTools` 中），即使守卫返回 `AskInput`，也会被拒绝并报审批绕过错误。

```java
import io.github.kongweiguang.ja.agent.middleware.GuardrailDecision;
import io.github.kongweiguang.ja.agent.middleware.ToolGuardrail;
import io.github.kongweiguang.ja.ai.json.JsonMaps;
import java.math.BigDecimal;
import java.util.Map;

ToolGuardrail refundGuardrail = (ctx, tool, args) -> {
    if (!"refund_order".equals(tool.definition().name())) {
        return new GuardrailDecision.Allow();
    }
    // 若 refund_order 使用了嵌套 RefundRequest 对象参数，请从 JsonMaps.getObject(args, "request") 中取值
    Map<String, Object> nested = JsonMaps.getObject(args, "request");
    Map<String, Object> payload = nested != null ? nested : args;
    Object rawAmount = payload.get("amount");
    BigDecimal amount = rawAmount instanceof Number n ? JsonMaps.toBigDecimal(n) : BigDecimal.ZERO;
    if (amount.compareTo(new BigDecimal("10000")) > 0) {
        return new GuardrailDecision.Deny("单笔自动退款金额不能超过 10,000 元");
    }
    if (amount.compareTo(new BigDecimal("500")) > 0) {
        return new GuardrailDecision.AskApproval("退款超过 500 元需人工复核", payload);
    }
    return new GuardrailDecision.Allow();
};
```

---

## 3. 中间件（`AgentMiddleware`）与 `ContextContributor`

| 钩子方法 | 执行阶段 | 典型用途 |
| --- | --- | --- |
| `observeRun(RunKey)` | `RunStarted` 触发前 | 指标采集、追踪、审计 |
| `transformContext(TurnContext, List<Message>)` | `PREPARE_TURN` | 请求级脱敏/过滤（不改库） |
| `beforeToolCall(ToolCallContext, AgentTool, Map<String, Object>)` | `PREPARE_TOOLS`（守卫之后） | 工具拦截、参数规范化 |
| `afterToolCall(ToolCallContext, AgentTool, Map<String, Object>, ToolResult)` | `EXECUTE_TOOLS`（裁剪之前） | 结果清洗、审计元数据 |
| `afterTurn(TurnContext)` | `FINALIZE_TURN` | 返回 `Optional<TurnDecision>` 控制继续或收口 |

- `ContextContributor` 位于 **`io.github.kongweiguang.ja.agent.middleware`** 包，适合每轮按租户或业务上下文动态注入临时提示片段（如多租户 Skills 目录或外部长期记忆 Mem0 / ReMe / 自建表）。
- **`TurnContext` 查询输入与可配置超时**：`TurnContext` 提供不可变只读字段 **`turnInputMessages()`** 与便捷方法 **`latestUserText()`**（按声明顺序合并本轮最新 `UserMessage` 的非空文本块），使长期记忆或动态检索贡献者开箱拿到当前用户意图；单轮贡献超时可通过 **`Ja.agent().contributorTimeout(Duration)`**（或 Starter 的 **`ja.agent.context.contributor-timeout`**，默认 `5s`）灵活配置。
- 需要改模型、工具白名单或缓存策略时，使用 `TurnPlanner`。

```java
import io.github.kongweiguang.ja.agent.middleware.AgentMiddleware;
import io.github.kongweiguang.ja.agent.middleware.ContextContribution;
import io.github.kongweiguang.ja.agent.middleware.ContextContributor;
import io.github.kongweiguang.ja.agent.tool.AgentTool;
import io.github.kongweiguang.ja.agent.tool.ToolCallContext;
import io.github.kongweiguang.ja.agent.tool.ToolResult;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

Logger log = LoggerFactory.getLogger("ja.audit");

AgentMiddleware auditMiddleware = new AgentMiddleware() {
    @Override
    public int order() {
        return 10; // 数值越小越先执行；同值按注册顺序
    }

    @Override
    public ToolResult afterToolCall(
            ToolCallContext context, AgentTool tool, Map<String, Object> arguments, ToolResult result) {
        log.info("tool={} tenant={} error={} duration={}",
                tool.definition().name(),
                context.sessionKey().tenantId(),
                result.isError(),
                result.duration());
        return result;
    }
};

ContextContributor memoryFacts = (turnContext, cancellation) -> {
    String query = turnContext.latestUserText().orElse("");
    String note = "当前租户: " + turnContext.sessionKey().tenantId()
            + (query.isEmpty() ? "" : "；本轮查询意图: " + query);
    return CompletableFuture.completedFuture(List.of(
            new ContextContribution("tenant-facts", note, 50, 256, turnContext.sessionKey().tenantId())));
};
```

---

## 4. 大输出头尾裁剪、卸载与 `ReadToolOutputTool`

`DefaultToolOutputProjector` 默认将单工具输出限制在 **64 KiB / 2,000 行**，超限时执行 UTF-8 安全的 `head + tail` 保留，防止单次大查询直接撑爆上下文窗口。开启 **`OffloadingToolOutputProjector`**（Starter 中配置 `ja.agent.tool-output.offload.enabled: true`）后，完整输出会被卸载至 `ToolOutputStore`（可选后端：`InMemoryToolOutputStore`、`LocalFileToolOutputStore`、`JdbcToolOutputStore` 写入 `ja_tool_output` 表，或基于自定义持久化 `AttachmentBlobStore` 的无状态 **`BlobToolOutputStore`**），模型可通过内置 **`ReadToolOutputTool`**（`read_tool_output`）按页读取或字面检索。

如果某个工具的输出是用户明确请求的完整文档（例如 `read_skill`、`read_file`），请标记 **`prunable = false`** 以豁免 Tier-1 裁剪。

此外，工具可通过 **`ToolExecutionTarget.EXTERNAL`**（默认 `HOST`）声明在客户端或远端 Worker 执行，此时引擎不会在宿主 JVM 调用它，而是挂起为 `SuspensionKind.EXTERNAL_CALL` 等待外部提交结果。

---

## 5. 延迟工具搜索（Deferred Tool Search）与 Prompt Cache 前缀保护

当 Agent 挂载数十甚至上百个本地或 MCP 工具时，将全部工具 Schema 一次性塞入首轮请求会显著膨胀输入 Token 并稀释模型选择准确率。Ja 提供零外部依赖的**延迟工具搜索（Deferred Tool Search）**机制：

### 5.1 标记延迟工具与开启 `ToolSearchOptions`

- **本地 `@JaTool`**：标注 `deferred = true` 与可选检索标签 `tags = {...}`；
- **MCP 扩展**：通过 `McpServerConfig.withDeferTools(true)`（或 `McpServerConfig.builder(...).deferTools(true)`）整批延迟挂载远端 MCP 工具；
- **开启搜索**：在 `AgentRuntime.Builder` 调用 `.toolSearch(ToolSearchOptions.defaults())`（或自定义 `defaultLimit`、`maxLimit`、`strategy`），或在 Starter 中配置 `ja.agent.tool-search.enabled: true`。

```java
import io.github.kongweiguang.ja.agent.AgentRuntime;
import io.github.kongweiguang.ja.agent.Ja;
import io.github.kongweiguang.ja.agent.tool.JaParam;
import io.github.kongweiguang.ja.agent.tool.JaTool;
import io.github.kongweiguang.ja.agent.tool.search.Bm25ToolSearchStrategy;
import io.github.kongweiguang.ja.agent.tool.search.ToolSearchOptions;
import io.github.kongweiguang.ja.mcp.McpExtension;
import io.github.kongweiguang.ja.mcp.McpServerConfig;
import java.net.URI;

public class CrmTools {
    @JaTool(
            name = "create_support_ticket",
            description = "为客户创建售后工单并分派处理组",
            deferred = true,
            tags = {"crm", "ticket", "售后"})
    public String createTicket(@JaParam(description = "工单标题") String title) {
        return "created:" + title;
    }
}

McpServerConfig crmMcp = McpServerConfig.http("crm", URI.create("https://mcp.example.com/crm"))
        .withDeferTools(true);

AgentRuntime runtime = Ja.agent()
        .model(model)
        .toolsFromObject(new CrmTools())
        .extension(new McpExtension(crmMcp))
        .toolSearch(ToolSearchOptions.builder()
                .enabled(true)
                .defaultLimit(8)     // 默认 8，上限由 maxLimit 约束
                .maxLimit(20)        // 默认 20
                .strategy(Bm25ToolSearchStrategy.defaults())
                .build())
        .build();
```

### 5.2 纯 JDK BM25 引擎与自定义 `ToolSearchStrategy`

默认 **`Bm25ToolSearchStrategy`** 为纯 JDK 21 零依赖实现：
- **多语种与标识符分词**：支持驼峰/蛇形/命名空间拆分（`getOrderById` / `mcp__crm__get_order`）、轻量英文停用词与单复数归一化，以及 **CJK 单字 + 2-gram 切分**（原生支持中文查询与工具说明）；
- **Schema 索引**：递归索引工具 `name`、`origin`、`tags`、`description` 与 `parametersSchema` 属性（带深度上限与防环保护）；
- **确定性排序**：① 精确名称/后缀匹配 DESC → ② 命中查询词覆盖数 DESC → ③ 字段加权 Okapi BM25（`name × 3.0`、`tags × 2.0`、`origin × 0.5`、`k1=1.2, b=0.75`）DESC → ④ 工具名字典序 ASC；
- 可按需实现函数式接口 **`ToolSearchStrategy`** 替换排序策略；内置 **`ToolSearchTool`**（`tool_search`）会对策略返回值做**预授权候选池白名单二次过滤**，自定义策略绝无可能越权暴露工具。

### 5.3 核心不变量：Prompt Cache 稳定前缀、权限交集与断点恢复

1. **Prompt Cache 稳定前缀保护**：
   - 当当前授权池存在至少 1 个延迟工具时，可见工具严格按 **`[常驻非延迟工具（含静态描述的 tool_search），按名称字母序]` + `[已发现延迟工具，严格按首次发现顺序追加在末尾]`** 分区排序，新发现工具绝不插入常驻工具中间；
   - 若当前授权池中**没有任何延迟工具**，`tool_search` 自动隐藏，做到零额外 Token 消耗；
   - Anthropic 协议（`AnthropicMessagesProvider`）在开启 `cacheTools` 且存在动态追加工具时，通过 `stableToolPrefixCount` 将 `cache_control` 锚定在最后一个常驻工具上，避免动态加载工具击穿整段工具缓存。
2. **Fail-Closed `AccessScope` 交集与防探测**：
   - 每轮仅暴露 `RunCheckpoint.discoveredTools ∩ 当前 AccessScope 授权池`；若策略收窄，已发现但不再授权的工具会自动剥离；
   - 模型盲猜调用一个**授权范围内但尚未通过 `tool_search` 加载的延迟工具**时，`ToolBatchPreflight` 返回模型可自纠错的提示引导其先调用 `tool_search`；若工具不在 `AccessScope` 内，则保持标准越权拒绝，绝不泄露未授权工具存在性。
3. **零 DDL 断点持久化（`RunCheckpoint.discoveredTools`）**：
   - `tool_search` 结算时将新发现的工具名写入 `ToolResult.details()` 并随 `RunCheckpoint.discoveredTools` 在同一事务提交落盘（JSON 兼容演进，**无需 JDBC DDL 变更**）；
   - 无论运行经历 HITL 审批挂起、进程重启还是上下文压缩（Compaction），已发现工具均完整保留不丢失。
