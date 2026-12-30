---
title: 本地与对象存储（ja-store-local & ja-blob-s3）
description: 单机重启耐久 LocalStorageBundle（JSONL + 本地 Blob + 工具输出卸载）与兼容 S3/OSS/COS/MinIO 的 S3AttachmentBlobStore。
---

<!-- @author kongweiguang -->

Ja 0.3.6 将存储层拆分为三个正交模块：**`ja-store-local`**（单机零数据库重启耐久包）、**`ja-store-jdbc`**（多节点关系型 12 表存储，零 DB BLOB）与 **`ja-blob-s3`**（AWS S3 兼容对象存储）。Starter 通过统一的 **`ja.storage.*`** 配置自动按 **`JDBC > LOCAL > EPHEMERAL`** 优先级解析。

## 1. 单机重启耐久：`ja-store-local`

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
├── sessions/       # JsonlAgentStore：会话树、Run、Checkpoint、RunCommand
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
             .attachmentBlobStore(storage.attachmentBlobStore())
             .toolOutputStore(storage.toolOutputStore())
             .build()) {
    // 进程重启后会话、二进制附件与卸载工具输出全部自动保留
}
```

- **路径安全**：`LocalFileAttachmentBlobStore` 与 `LocalFileToolOutputStore` 统一使用单个 64 位 SHA-256 哈希目录分桶隔离租户与对象，杜绝路径穿越与跨租户碰撞。
- **原子写入**：通过临时文件 + 原子替换写入，降低进程崩溃时的半文件风险。

## 2. S3 兼容对象存储：`ja-blob-s3`

多副本集群部署时，推荐将多模态附件与超长工具输出卸载到对象存储，避免数据库膨胀（`ja_attachment` 仅保存轻量元数据与 `storage_key`，**零数据库 BLOB**）：

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-blob-s3</artifactId>
  <version>0.3.6</version>
</dependency>
```

```java
import io.github.kongweiguang.ja.agent.tool.BlobToolOutputStore;
import io.github.kongweiguang.ja.blob.s3.S3AttachmentBlobStore;
import io.github.kongweiguang.ja.blob.s3.S3BlobStoreOptions;
import java.net.URI;
import software.amazon.awssdk.regions.Region;

S3BlobStoreOptions options = S3BlobStoreOptions.builder("my-ja-bucket")
        .prefix("ja-attachments")
        .region(Region.US_EAST_1)
        .endpointOverride(URI.create("https://minio.internal:9000")) // 可选：OSS/COS/MinIO/R2
        .forcePathStyle(true)
        .build();

try (S3AttachmentBlobStore blobStore = new S3AttachmentBlobStore(options)) {
    // 无状态工具输出存储直接复用 AttachmentBlobStore
    BlobToolOutputStore toolOutputs = new BlobToolOutputStore(blobStore);
    // 传入 Ja.agent().attachmentBlobStore(blobStore).toolOutputStore(toolOutputs)
}
```

### 关键特性与安全设计

- **轻量 HTTP 客户端**：基于 AWS SDK v2 + JDK `UrlConnectionHttpClient`，无需 Netty 重依赖。
- **默认凭据链**：`accessKeyId` 与 `secretAccessKey` 留空时自动委托给 AWS SDK 默认凭据链（IAM Role / IRSA / 环境变量 / Profile）；静态凭据必须成对配置，否则启动快速失败。
- **完整性与边界校验**：上传写入 `x-amz-meta-ja-sha256` 元数据，下载校验 SHA-256 摘要与 `maxObjectBytes`（默认 `50 MiB`）。
- **扩展原语**：实现 `AttachmentBlobStore.resolveStorageKey(SessionKey, String)` 与 `deleteByPrefix(SessionKey, String)`，支撑无状态 **`BlobToolOutputStore`** 和按会话批量清理。
- **诊断脱敏**：`S3BlobStoreOptions.toString()` 与异常日志均经过 `SensitiveDataSanitizer` 脱敏。

## 3. Starter 统一存储配置

Spring Boot 与 Solon Starter 统一使用 **`ja.storage.*`**（已移除旧版 `ja.agent.store.*`）：

```yaml
ja:
  storage:
    mode: auto # auto | jdbc | local | ephemeral（优先级：JDBC > LOCAL > EPHEMERAL）
    local:
      dir: ./ja-data
    jdbc:
      auto-install-schema: false # 生产建议 false，仅做 Schema 校验

  agent:
    blob:
      s3:
        enabled: true
        bucket: my-ja-bucket
        prefix: ja-attachments
        region: us-east-1
        # endpoint-override: https://minio.internal:9000
        force-path-style: false
        # max-object-bytes: 52428800
    tool-output:
      offload:
        enabled: true
        max-bytes: 65536
        max-lines: 2000
        preview-lines: 20
        preview-bytes: 4096
```

:::tip[工具输出卸载与 `ReadToolOutputTool`]
开启 `ja.agent.tool-output.offload.enabled=true` 后，超出阈值的工具输出会自动写入 `ToolOutputStore`（如 `LocalFileToolOutputStore` 或基于 `S3AttachmentBlobStore` 的无状态 `BlobToolOutputStore`），上下文仅保留头尾预览与引用指针；模型可通过内置 `read_tool_output` 工具按页读取或字面检索完整内容。
:::
