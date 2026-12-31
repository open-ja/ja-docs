---
title: 本地与可插拔存储（ja-store-local & AttachmentBlobStore SPI）
description: 单机重启耐久 LocalStorageBundle 与 JDBC 5 表 ACID WAL v2 对比、ToolOutputStore 后端矩阵以及自定义 AttachmentBlobStore SPI 接入示例。
---

<!-- @author kongweiguang -->

Ja 0.3.6 的官方存储模块精简为两个正交模块：**`ja-store-local`**（单机零数据库重启耐久包）与 **`ja-store-jdbc`**（数据库自包含 **5 表 ACID WAL v2** 存储）。`ja-blob-s3` 模块（及 AWS SDK v2 依赖、`ja.agent.blob.s3.*` 配置）已移除；如需对接 OSS / MinIO / S3 等外部对象存储，宿主只需实现 `ja-core` 的最小 `AttachmentBlobStore` SPI 并注册为 Bean 即可。

Starter 通过统一的 **`ja.storage.*`** 配置自动按 **`JDBC > LOCAL > EPHEMERAL`** 优先级解析。

## 1. Local vs JDBC 5 表 ACID WAL v2 对比

| 维度 | `ja-store-local` (`LocalStorageBundle`) | `ja-store-jdbc` (5 表 ACID WAL v2) |
| --- | --- | --- |
| 适用场景 | 单机、本地开发、桌面/CLI 工具 | 多副本高可用、跨节点审批恢复、企业生产环境 |
| 会话与运行状态 | `sessions/`（JSONL） | `ja_session_index` + `ja_session_wal`（`schema_version = 2`） |
| 附件二进制载荷 | `blobs/`（`LocalFileAttachmentBlobStore`，64 位 SHA-256 目录 + sidecar） | 默认 ACID 内联 **`ja_session_attachment.payload_bytes`**（无隐藏本地 `blobs/` 目录；提供自定义 Bean 时改存 `blob_ref`） |
| 超长工具输出 | `tool-outputs/`（`LocalFileToolOutputStore`） | `ja_tool_output`（`JdbcToolOutputStore`，独立无外键，随会话删除同事务原子清理） |
| Starter 默认装配 | `LocalStorageBundle` 统一管理 3 个子存储（`ToolOutputStore` 自动装配受 `ja.agent.tool-output.offload.enabled=true` 控制，默认 `false`） | `JdbcAgentStore`（内联附件）+ 开启 `ja.agent.tool-output.offload.enabled=true`（默认 `false`）时自动装配 `JdbcToolOutputStore`；**不**注册兜底 `InMemoryAttachmentBlobStore` |

## 2. 单机重启耐久：`ja-store-local`

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-store-local</artifactId>
  <version>0.3.6</version>
</dependency>
```

**`LocalStorageBundle`** 在单个根目录（默认 `./ja-data`）下统一装配三个重启耐久子存储：

```text
./ja-data/
├── sessions/       # JsonlAgentStore：会话树、Run、Checkpoint、耐久控制命令
├── blobs/          # LocalFileAttachmentBlobStore：64 位 SHA-256 哈希目录 + 校验 sidecar
└── tool-outputs/   # LocalFileToolOutputStore：超长工具输出卸载，支持分页读取与字面检索
```

```java
import io.github.kongweiguang.ja.agent.AgentRuntime;
import io.github.kongweiguang.ja.agent.Ja;
import io.github.kongweiguang.ja.store.local.LocalStorageBundle;
import java.nio.file.Path;

try (LocalStorageBundle storage = LocalStorageBundle.open(Path.of("./ja-data"));
     AgentRuntime runtime = Ja.agent()
             .model(model)
             .store(storage.agentStore())
             .toolOutputStore(storage.toolOutputStore())
             .build()) {
    // LocalStorageBundle.agentStore() 已内置管理本地 blobs/，无需在 Ja.agent() 上重复传入 AttachmentBlobStore
    // （AttachmentBlobStore 仅用于传入 JdbcAgentStore 或 BlobToolOutputStore）。
    // 进程重启后会话、二进制附件与卸载工具输出全部自动保留
}
```

- **路径安全**：`LocalFileAttachmentBlobStore` 与 `LocalFileToolOutputStore` 统一使用单个 64 位 SHA-256 哈希目录分桶隔离租户与对象，杜绝路径穿越与跨租户碰撞。
- **原子写入**：通过临时文件 + 原子替换写入，降低进程崩溃时的半文件风险。

## 3. 自定义 `AttachmentBlobStore` SPI（按需对接 OSS / MinIO / S3）

`ja-core` 保留极简 `AttachmentBlobStore` 接口（以及 `InMemoryAttachmentBlobStore` 与无状态适配器 `BlobToolOutputStore`）。当宿主显式注册非 `InMemoryAttachmentBlobStore` 的 Bean 时，`JdbcAgentStore` 会自动将附件载荷外置并写入 `ja_session_attachment.blob_ref`：

```java
import io.github.kongweiguang.ja.agent.session.SessionKey;
import io.github.kongweiguang.ja.agent.session.attachment.AttachmentBlobStore;
import io.github.kongweiguang.ja.agent.session.attachment.AttachmentRef;
import java.util.Optional;

public final class OssAttachmentBlobStore implements AttachmentBlobStore {
    private final OssClient client;

    public OssAttachmentBlobStore(OssClient client) { this.client = client; }

    private String prefix(SessionKey key) {
        return key.tenantId() + "/" + key.userId() + "/" + key.sessionId() + "/";
    }

    @Override
    public String put(SessionKey key, AttachmentRef ref, byte[] content) {
        String storageKey = prefix(key) + ref.attachmentId();
        client.putObject(storageKey, content, ref.mimeType());
        return storageKey;
    }

    @Override
    public Optional<byte[]> get(SessionKey key, String storageKey) {
        return storageKey.startsWith(prefix(key)) ? client.getObject(storageKey) : Optional.empty();
    }

    @Override
    public Optional<String> resolveStorageKey(SessionKey key, String objectId) {
        return (objectId == null || objectId.isBlank() || objectId.contains("/"))
                ? Optional.empty() : Optional.of(prefix(key) + objectId);
    }

    @Override public void delete(SessionKey key, String storageKey) { client.deleteObject(storageKey); }
    @Override public void deleteByPrefix(SessionKey key, String p) { client.deleteByPrefix(prefix(key) + p); }
    @Override public void deleteSession(SessionKey key) { client.deleteByPrefix(prefix(key)); }
}
```

## 4. `ToolOutputStore` 后端矩阵与 Starter 配置

| 实现类 | 所在模块 | 说明 |
| --- | --- | --- |
| `InMemoryToolOutputStore` | `ja-core` | 进程内有界 LRU（临时/测试；Starter 自动装配需 `ja.agent.tool-output.offload.enabled=true`） |
| `LocalFileToolOutputStore` | `ja-store-local` | 本地 `tool-outputs/` 目录持久化（Starter 自动装配需 `ja.agent.tool-output.offload.enabled=true`） |
| `JdbcToolOutputStore` | `ja-store-jdbc` | 写入 `ja_tool_output` 表，可独立使用（Starter 自动装配需 `ja.agent.tool-output.offload.enabled=true`） |
| `BlobToolOutputStore` | `ja-core` | 可选无状态适配器，直接复用自定义持久化 `AttachmentBlobStore` |

Spring Boot 与 Solon Starter 统一使用 **`ja.storage.*`**：

```yaml
ja:
  storage:
    mode: auto # auto | jdbc | local | ephemeral（优先级：JDBC > LOCAL > EPHEMERAL）
    local:
      dir: ./ja-data
    jdbc:
      auto-install-schema: false # 生产建议 false，仅做 Schema 校验

  agent:
    tool-output:
      offload:
        enabled: true # 默认 false；开启后才会自动装配 InMemory / LocalFile / JdbcToolOutputStore 并启用卸载
        max-bytes: 65536
        max-lines: 2000
        preview-lines: 20
        preview-bytes: 2048
        max-entries: 256
        max-total-bytes: 33554432
```

:::tip[工具输出卸载与 `ReadToolOutputTool`]
开启 `ja.agent.tool-output.offload.enabled=true` 后，超出阈值的工具输出会自动写入当前激活的 `ToolOutputStore`，上下文仅保留头尾预览与引用指针；模型可通过内置 `read_tool_output` 工具按页读取或字面检索完整内容。
:::
