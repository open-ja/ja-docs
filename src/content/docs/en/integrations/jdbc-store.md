---
title: JDBC AgentStore (5-Table ACID WAL v2)
description: Use JdbcAgentStore with PostgreSQL 16, MySQL 8.4 (utf8mb4_0900_bin), and H2—self-contained 5-table ACID WAL v2 schema, inline attachments by default, and JdbcToolOutputStore.
---

<!-- @author kongweiguang -->

Switch to **`JdbcAgentStore`** when your agent requires **multi-replica HA deployment, cross-node approval resume, automated crash takeover, compliance auditing**, or **high-concurrency multi-tenant sessions**.

## 1. Dependencies & Quick Setup

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-store-jdbc</artifactId>
  <version>0.3.7</version>
</dependency>
```

```java
import io.github.kongweiguang.ja.store.jdbc.JdbcAgentSchema;
import io.github.kongweiguang.ja.store.jdbc.JdbcAgentStore;
import io.github.kongweiguang.ja.store.jdbc.JdbcDialect;
import io.github.kongweiguang.ja.store.jdbc.JdbcToolOutputStore;

// 1. Export Flyway/Liquibase DDL script
String ddl = JdbcAgentSchema.ddlScript(JdbcDialect.POSTGRESQL);

// 2. Idempotent install & verify (use verify(dataSource) in prod when app lacks DDL privileges)
JdbcAgentSchema.install(dataSource);

// 3. Inline attachment payloads by default; pass a custom AttachmentBlobStore to externalize
JdbcAgentStore store = new JdbcAgentStore(dataSource);
JdbcToolOutputStore toolOutputStore = new JdbcToolOutputStore(dataSource);
```

In Spring Boot or Solon, configure via unified `ja.storage.*`:

```yaml
ja:
  storage:
    mode: jdbc
    jdbc:
      auto-install-schema: false # verify only in prod; install DDL via migration tooling
```

## 2. 5-Table ACID WAL v2 Schema (`schema_version = 2`)

`ja-store-jdbc` uses a **fully self-contained 5-table ACID WAL v2 schema** (replacing the retired 12-table v1 layout). No hidden local `blobs/` directory is ever created in JDBC mode:

| # | Table | Responsibility |
| --- | --- | --- |
| 1 | `ja_schema_meta` | Schema version metadata (`schema_version = 2`, `updated_at`) |
| 2 | `ja_session_index` | Lightweight session index and row-lock serialization table (`PK (tenant_id, user_id, session_id)` storing title, active/waiting/unknown run counts, suspension flags, `cost_json`, and `next_seq`) |
| 3 | `ja_session_wal` | Append-only ordered WAL line table (`PK (tenant_id, user_id, session_id, seq)`, `line_json`; `ON DELETE CASCADE` FK to `ja_session_index`) |
| 4 | `ja_session_attachment` | Session-scoped attachment metadata and payload (`payload_bytes` inline by default for ACID durability; `blob_ref` when a custom `AttachmentBlobStore` is supplied; `CHECK (blob_ref IS NOT NULL OR payload_bytes IS NOT NULL)`, `ON DELETE CASCADE` FK) |
| 5 | `ja_tool_output` | Standalone session-partitioned offloaded tool output table (`JdbcToolOutputStore`; intentionally omits a FK to `ja_session_index` so it works standalone, and is atomically purged inside `JdbcAgentStore.delete/purge/purgeArchivedSessionsBefore`) |

## 3. Database Dialects & MySQL Collation Enforcement

| Database | CI-Tested Version | Large JSON / Binary Column | Key Requirement |
| --- | --- | --- | --- |
| PostgreSQL | **16** | `TEXT` / `BYTEA` | Recommended primary production DB; ACID transactions and row-level locking |
| MySQL | **8+ (CI: 8.4)** | `LONGTEXT` / `LONGBLOB` | **Targets MySQL 8+ only** (`ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin`, **no MariaDB support**) |
| H2 | **2.3** | `CLOB` / `BLOB` | Ideal for local dev and in-memory tests |

## 4. Storage, Externalization & Atomic Cleanup

- **Self-contained ACID persistence**: attachments default to inline `ja_session_attachment.payload_bytes`, and offloaded tool outputs persist in `ja_tool_output` via `JdbcToolOutputStore` (auto-wired in Spring Boot and Solon starters when `ja.agent.tool-output.offload.enabled=true`, default `false`).
- **Optional external blob storage**: supplying a custom non-`InMemoryAttachmentBlobStore` bean (for OSS/MinIO/S3) automatically switches `JdbcAgentStore` to external `blob_ref` storage. See [Storage & Blob Stores](/en/integrations/storage-and-blobs).
- **Atomic purge**: `JdbcAgentStore.delete(...)`, `purge(...)`, and `purgeArchivedSessionsBefore(...)` purge matching `ja_tool_output` rows inside the same ACID transaction.
- **Strict schema verification**: `install()` and `verify()` check all 5 tables, required columns, and `ja_schema_meta.schema_version = 2`, failing fast with `SessionStorageException` on mismatches or legacy layouts.
