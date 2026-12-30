---
title: JDBC AgentStore (12 Tables)
description: Use JdbcAgentStore with PostgreSQL 16, MySQL 8.4 (utf8mb4_0900_bin), and H2—12-table zero-BLOB schema, ja_run_command, cost index, and FOR UPDATE SKIP LOCKED recovery.
---

{/* @author kongweiguang */}

Switch to **`JdbcAgentStore`** when your agent requires **multi-replica HA deployment, cross-node approval resume, automated crash takeover, durable run commands, compliance auditing**, or **high-concurrency multi-tenant sessions**.

## 1. Dependencies & Quick Setup

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-store-jdbc</artifactId>
  <version>0.3.6</version>
</dependency>
```

```java
import io.github.kongweiguang.ja.store.jdbc.JdbcAgentSchema;
import io.github.kongweiguang.ja.store.jdbc.JdbcAgentStore;
import io.github.kongweiguang.ja.store.jdbc.JdbcDialect;

// 1. Export Flyway/Liquibase DDL script (uses JdbcDialect)
String ddl = JdbcAgentSchema.ddlScript(JdbcDialect.POSTGRESQL);

// 2. Idempotent install & verify (use verify(dataSource) in prod when app lacks DDL privileges)
JdbcAgentSchema.install(dataSource);
JdbcAgentStore store = new JdbcAgentStore(dataSource);
```

In Spring Boot or Solon, configure via unified `ja.storage.*`:

```yaml
ja:
  storage:
    mode: jdbc
    jdbc:
      auto-install-schema: false # verify only in prod; install DDL via migration tooling
```

:::tip[Dialect enum distinction]
`JdbcAgentSchema.ddlScript(...)` takes **`JdbcDialect`**; `ja-skills-jdbc`'s `JdbcSkillSchema.ddlScript(...)` takes **`JdbcSkillSchema.Dialect`**.
:::

## 2. Schema Version Table + 11 `ja_*` Store Tables (12 Total)

Ja `0.3.6` defines **12 tables** (`ja_schema_version` + 11 store tables) partitioned by composite key prefix `(tenant_id, user_id, session_id)` with `ON DELETE CASCADE` and **zero database BLOB columns** (binary payloads live in `AttachmentBlobStore` — see [Storage & Blob Stores](/en/integrations/storage-and-blobs)):

| # | Table | Responsibility |
| --- | --- | --- |
| 0 | `ja_schema_version` | Component schema version tracking (`component = 'agent-store'`, `schema_version = 1`) |
| 1 | `ja_session` | Session header, CAS `version`, `tip_entry_id`, `active_run_id`, `archived_at_ms` |
| 2 | `ja_entry` | Append-only tree session entries (`parent_id`, `revision`, `entry_kind`) |
| 3 | `ja_attachment` | Multimodal attachment metadata (`sha256`, `size_bytes`, `storage_key` — zero DB BLOBs) |
| 4 | `ja_operation` | Idempotency keys and request fingerprint binding |
| 5 | `ja_run` | Run state machine, lease fence, sub-run lineage, Profile snapshot, accounting JSON, scalar `estimated_cost_currency` / `estimated_cost_amount` (`idx_ja_run_cost`) |
| 6 | `ja_checkpoint` | Latest single-row checkpoint per run: `(tenant_id, user_id, session_id, run_id, revision, payload_json, updated_at_ms)` |
| 7 | `ja_tool_intent` | Tool intent and outcome ledger (`execution_key` unique, with dedicated nullable `projected_result_json` and `NOT NULL tool_origin_json`) |
| 8 | `ja_suspension` | Unified suspension batch header (`suspension_state`, `ready_at_ms`) |
| 9 | `ja_suspension_item` | Suspension item request, decision, kind (`APPROVAL`, `USER_INPUT`, `CHILD_WAIT`, `EXTERNAL_CALL`), and expiry |
| 10 | `ja_run_event` | Persisted milestone journal (never stores high-frequency token deltas) |
| 11 | `ja_run_command` | Unified durable run commands (`CANCEL`, `PAUSE`, `RESUME`, etc.) with `operation_key` idempotency, pre-run drain, transactional rejection, and atomic `FinishRun` check |

## 3. Database Dialects & MySQL Collation Enforcement

| Database | CI-Tested Version | Large JSON / Text Column | Key Requirement |
| --- | --- | --- | --- |
| PostgreSQL | **16** | `TEXT` (compatible with `jsonb`) | Recommended primary production DB; supports `FOR UPDATE SKIP LOCKED` |
| MySQL | **8+ (CI: 8.4)** | `LONGTEXT` | **Targets MySQL 8+ only** (`ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin`, **no MariaDB support**); supports `FOR UPDATE SKIP LOCKED` |
| H2 | **2.3** | `CLOB` | Ideal for local dev and in-memory tests |

## 4. Concurrency, Cost Queries & Recovery Notes

- **Lock contention avoidance**: recovery and session/run claiming use **`FOR UPDATE SKIP LOCKED`** on `ja_session` and `ja_run` combined with jittered backoff and candidate shuffling, preventing multi-replica thundering herds.
- **SQL-queryable cost reporting**: `ja_run` extracts scalar `estimated_cost_currency` (`VARCHAR(16)`) and `estimated_cost_amount` (`DECIMAL(32, 12)`) indexed by `idx_ja_run_cost` for direct tenant/budget aggregation without scanning `accounting_json`.
- **Unified durable commands**: cancellation and pause/resume intents persist in `ja_run_command` (`uk_ja_run_command_opkey`, `idx_ja_run_command_pending`), are drained before run phases, rejected transactionally if already terminal, and checked atomically inside `FinishRun`.
- **Entryless accounting runs**: `ja_run.first_entry_id` is contractually nullable in the `1.0` schema to support entryless accounting-only runs (for example, billable non-applied manual compactions).
