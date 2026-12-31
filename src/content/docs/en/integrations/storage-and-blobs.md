---
title: Storage & Blob Stores
description: LocalStorageBundle vs self-contained 5-table ACID WAL v2 JDBC comparison, ToolOutputStore backend matrix, and custom AttachmentBlobStore SPI example.
---

<!-- @author kongweiguang -->

Ja `0.3.6` keeps storage lean with two orthogonal modules under `storage/`: **`ja-store-local`** (single-node restart-durable bundle) and **`ja-store-jdbc`** (self-contained **5-table ACID WAL v2** schema). The `ja-blob-s3` module (along with `JaS3BlobAutoConfiguration`, `JaBlobProperties`, `JaS3BlobProperties`, `ja.agent.blob.s3.*`, and the AWS SDK v2 dependency) has been removed; hosts integrating OSS, MinIO, or S3 can supply a custom `AttachmentBlobStore` SPI bean directly.

## 1. Local vs JDBC 5-Table ACID WAL v2

| Dimension | `ja-store-local` (`LocalStorageBundle`) | `ja-store-jdbc` (5-Table ACID WAL v2) |
| --- | --- | --- |
| Best for | Single-node, local dev, CLI/desktop tools | Multi-replica HA, cross-node resume, enterprise production |
| Sessions & runs | `sessions/` (JSONL) | `ja_session_index` + `ja_session_wal` (`schema_version = 2`) |
| Attachment binaries | `blobs/` (`LocalFileAttachmentBlobStore`, 64-char SHA-256 dir + sidecars) | ACID inline **`ja_session_attachment.payload_bytes`** by default (no hidden local `blobs/` dir; custom bean switches to `blob_ref`) |
| Offloaded tool outputs | `tool-outputs/` (`LocalFileToolOutputStore`) | `ja_tool_output` (`JdbcToolOutputStore`, standalone without FK; purged atomically in `delete/purge/purgeArchivedSessionsBefore`) |
| Starter auto-wiring | `LocalStorageBundle` owns all 3 stores (`ToolOutputStore` auto-wiring requires `ja.agent.tool-output.offload.enabled=true`, default `false`) | `JdbcAgentStore` (inline) + `JdbcToolOutputStore` when `ja.agent.tool-output.offload.enabled=true` (default `false`); no fallback `InMemoryAttachmentBlobStore` bean |

## 2. Unified Starter Storage Resolution (`ja.storage.*`)

Both `ja-spring-boot-starter` and `ja-solon-starter` configure storage via **`ja.storage.*`** with strict priority **`JDBC > LOCAL > EPHEMERAL`**:

```yaml
ja:
  storage:
    mode: auto # auto | jdbc | local | ephemeral
    local:
      dir: ./ja-data # hosts sessions/, blobs/, and tool-outputs/
    jdbc:
      auto-install-schema: false # verify schema at startup; install DDL explicitly in prod
```

- **`auto` (default)**: activates `JdbcAgentStore` (and `JdbcToolOutputStore` when `ja.agent.tool-output.offload.enabled=true`, default `false`) when `ja-store-jdbc` and a `DataSource` bean are present; otherwise opens a `LocalStorageBundle` at `ja.storage.local.dir` if `ja-store-local` is on the classpath; otherwise falls back to transient `InMemoryAgentStore` + `InMemoryAttachmentBlobStore` with an explicit startup warning.
- **`jdbc` / `local` / `ephemeral`**: enforces the chosen backend and fails fast if its module or `DataSource` is missing.

## 3. Single-Node Local Bundle (`ja-store-local`)

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-store-local</artifactId>
  <version>0.3.6</version>
</dependency>
```

`LocalStorageBundle.open(Path dataDir)` wires all three restart-durable local stores under one root directory:

```text
{dataDir}/
├── sessions/       # JSONL sessions, runs, checkpoints, and durable run commands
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
             .toolOutputStore(storage.toolOutputStore())
             .build()) {
    // LocalStorageBundle.agentStore() already owns local blobs internally;
    // AttachmentBlobStore is passed to JdbcAgentStore or BlobToolOutputStore, not Ja.agent().
    // Sessions, attachments, and offloaded tool outputs all survive restarts.
}
```

- `LocalFileAttachmentBlobStore` defaults to a **50 MiB** `maxObjectBytes` limit, publishes atomically via same-directory temporary files, and writes a sibling `.ja-meta/{attachmentId}` integrity sidecar verifying byte length and SHA-256 on read.
- `LocalFileToolOutputStore` writes `{outputId}.txt` files and derives reads/searches directly from disk with zero in-memory index.

## 4. Custom `AttachmentBlobStore` SPI (OSS / MinIO / S3)

`ja-core` keeps the minimal `AttachmentBlobStore` SPI (plus `InMemoryAttachmentBlobStore` and the stateless `BlobToolOutputStore` adapter). Registering a custom non-`InMemoryAttachmentBlobStore` bean switches `JdbcAgentStore` from inline `payload_bytes` to external `blob_ref` storage automatically:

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

## 5. `ToolOutputStore` Backends & `read_tool_output`

| Backend | Module | Behavior |
| --- | --- | --- |
| `InMemoryToolOutputStore` | `ja-core` | Ephemeral bounded LRU cache (auto-wired only when `ja.agent.tool-output.offload.enabled=true`, default `false`) |
| `LocalFileToolOutputStore` | `ja-store-local` | Restart-durable files under `{dataDir}/tool-outputs/` (auto-wired only when `ja.agent.tool-output.offload.enabled=true`, default `false`) |
| `JdbcToolOutputStore` | `ja-store-jdbc` | Persists in `ja_tool_output`; usable standalone (auto-wired only when `ja.agent.tool-output.offload.enabled=true`, default `false`) |
| `BlobToolOutputStore` | `ja-core` | Optional stateless adapter over any custom persistent `AttachmentBlobStore` (`resolveStorageKey` + `deleteByPrefix("out-")`) |

```yaml
ja:
  agent:
    tool-output:
      offload:
        enabled: true # default false; enables offloading and auto-wires InMemory / LocalFile / JdbcToolOutputStore
        max-bytes: 65536
        max-lines: 2000
        preview-lines: 20
        preview-bytes: 2048
        max-entries: 256
        max-total-bytes: 33554432
```

When enabled, oversized outputs persist to the active `ToolOutputStore` and expose the built-in read-only **`ReadToolOutputTool`** (`read_tool_output`, marked `prunable = false`) for paging (up to `500` lines/call, default `200`) and literal substring search (up to `200` matches/call, default `50`).
