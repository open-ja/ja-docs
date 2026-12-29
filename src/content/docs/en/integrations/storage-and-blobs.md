---
title: Storage & Blob Stores
description: Unified single-node local persistence (ja-store-local), S3-compatible object storage (ja-blob-s3), stateless BlobToolOutputStore, and starter storage resolution.
---

{/* @author kongweiguang */}

Ja `0.3.5` separates durable agent storage into pluggable, orthogonal modules under `storage/` and pairs them with a unified starter configuration (`ja.storage.*`). Zero database BLOBs are required: binary attachments and oversized tool outputs offload cleanly to local disk or S3-compatible object storage.

## 1. Storage Architecture & Module Matrix

| Module (`ArtifactId`) | Root Package | Primary Classes | Use Case |
| --- | --- | --- | --- |
| `ja-store-local` | `io.github.kongweiguang.ja.store.local` | `LocalStorageBundle`, `JsonlAgentStore`, `LocalFileAttachmentBlobStore`, `LocalFileToolOutputStore` | Single-node restart-durable persistence under one directory |
| `ja-store-jdbc` | `io.github.kongweiguang.ja.store.jdbc` | `JdbcAgentStore`, `JdbcAgentSchema`, `JdbcDialect` | Multi-replica HA transactional store (12 tables, zero BLOBs) — see [JDBC AgentStore](/en/integrations/jdbc-store) |
| `ja-blob-s3` | `io.github.kongweiguang.ja.blob.s3` | `S3AttachmentBlobStore`, `S3BlobStoreOptions` | Shared object storage for AWS S3, MinIO, OSS, COS, or R2 |

## 2. Unified Starter Storage Resolution (`ja.storage.*`)

Both `ja-spring-boot-starter` and `ja-solon-starter` replace legacy `ja.agent.store.*` settings with **`ja.storage.*`**. When no custom `AgentStore` bean is declared, resolution follows strict priority **`JDBC > LOCAL > EPHEMERAL`**:

```yaml
ja:
  storage:
    mode: auto # auto | jdbc | local | ephemeral
    local:
      dir: ./ja-data # hosts sessions/, blobs/, and tool-outputs/
    jdbc:
      auto-install-schema: false # verify schema at startup; install DDL explicitly in prod
```

- **`auto` (default)**: activates `JdbcAgentStore` when `ja-store-jdbc` and a `DataSource` bean are present; otherwise opens a `LocalStorageBundle` at `ja.storage.local.dir` if `ja-store-local` is on the classpath; otherwise falls back to transient `InMemoryAgentStore` with an explicit startup warning.
- **`jdbc` / `local` / `ephemeral`**: enforces the chosen backend and fails fast if its module or `DataSource` is missing.

## 3. Single-Node Local Bundle (`ja-store-local`)

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-store-local</artifactId>
  <version>0.3.5</version>
</dependency>
```

`LocalStorageBundle.open(Path dataDir)` wires all three restart-durable local stores under one root directory:

```text
{dataDir}/
├── sessions/       # JSONL sessions, runs, checkpoints, and run commands
├── blobs/          # Single 64-char SHA-256 hash dir per SessionKey + .ja-meta/ sidecars
└── tool-outputs/   # Offloaded UTF-8 tool outputs supporting paging and literal search
```

Both `LocalFileAttachmentBlobStore` and `LocalFileToolOutputStore` partition files by a single length-prefixed 64-character SHA-256 directory digest (`sha256(len:tenant|len:user|len:session)`) rather than deeply nested directories, avoiding Windows `MAX_PATH` limits while isolating tenants and preventing traversal attacks.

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
    // Sessions, attachments, and offloaded tool outputs all survive restarts.
}
```

- `LocalFileAttachmentBlobStore` defaults to a **50 MiB** `maxObjectBytes` limit, publishes atomically via same-directory temporary files, and writes a sibling `.ja-meta/{attachmentId}` integrity sidecar verifying byte length and SHA-256 on read.
- `LocalFileToolOutputStore` writes `{outputId}.txt` files and derives reads/searches directly from disk with zero in-memory index.

## 4. S3-Compatible Object Storage (`ja-blob-s3`)

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-blob-s3</artifactId>
  <version>0.3.5</version>
</dependency>
```

`S3AttachmentBlobStore` uses AWS SDK v2 with the lightweight JDK `UrlConnectionHttpClient`. Leaving `accessKeyId` and `secretAccessKey` blank delegates credential lookup to the AWS default provider chain (IAM role, IRSA, environment, or profile); static credentials must be supplied as a complete pair.

```yaml
ja:
  agent:
    blob:
      s3:
        enabled: true
        bucket: my-ja-attachments
        prefix: ja-attachments
        region: us-east-1
        # endpoint-override: https://minio.internal:9000 # OSS / COS / MinIO / R2
        # force-path-style: true
        # access-key-id: ${S3_ACCESS_KEY}
        # secret-access-key: ${S3_SECRET_KEY}
        request-timeout: 30s
        max-object-bytes: 52428800 # 50 MiB default
```

Key behaviors:

- **Ownership & integrity**: objects are partitioned under `S3AttachmentKeyLayout`, carry `x-amz-meta-ja-sha256`, and verify both `maxObjectBytes` and SHA-256 integrity on write/read.
- **Prefix operations**: implements `AttachmentBlobStore.resolveStorageKey(SessionKey, String)` and `deleteByPrefix(SessionKey, String)` (batched in chunks of up to 1,000 keys) so stateless stores can share one bucket safely.
- **Safe diagnostics**: all surfaced failures and logs pass through `SensitiveDataSanitizer.sanitize(...)` without chaining raw SDK exceptions containing signed headers or internal URLs.

```java
import io.github.kongweiguang.ja.blob.s3.S3AttachmentBlobStore;
import io.github.kongweiguang.ja.blob.s3.S3BlobStoreOptions;
import software.amazon.awssdk.regions.Region;

S3BlobStoreOptions options = S3BlobStoreOptions.builder("my-ja-attachments")
        .prefix("ja-attachments")
        .region(Region.US_EAST_1)
        .build();
try (S3AttachmentBlobStore blobStore = new S3AttachmentBlobStore(options)) {
    // Pass to AgentRuntime.Builder.attachmentBlobStore(blobStore)
}
```

## 5. Stateless Tool Output Offloading (`BlobToolOutputStore` + `read_tool_output`)

For multi-replica deployments, wrap any `AttachmentBlobStore` (such as `S3AttachmentBlobStore`) in `ja-core`'s stateless **`BlobToolOutputStore`**:

- Persists offloaded UTF-8 tool outputs under `out-{uuid}` identifiers within the owning `SessionKey` partition.
- Reads and searches resolve keys directly via `AttachmentBlobStore.resolveStorageKey(...)` with **zero node-local index**, making offloaded outputs immediately readable from any replica.
- `deleteBySession(SessionKey)` invokes `deleteByPrefix(sessionKey, "out-")` so sharing a bucket with user media attachments never removes user uploads.
- Pairs with the built-in read-only **`ReadToolOutputTool`** (`read_tool_output`, marked `prunable = false`), letting models page (up to `500` lines/call, default `200`) or search literal substrings (up to `200` matches/call, default `50`).

```yaml
ja:
  agent:
    tool-output:
      offload:
        enabled: true
        max-bytes: 65536
        max-lines: 2000
        preview-lines: 50
        preview-bytes: 8192
```
