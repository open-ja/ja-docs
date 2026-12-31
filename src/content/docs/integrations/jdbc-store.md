---
title: JDBC 持久化（5 表 ACID WAL v2）
description: 使用 JdbcAgentStore 接入 PostgreSQL 16、MySQL 8.4 (utf8mb4_0900_bin) 与 H2，采用数据库完全自包含的 5 表 ACID WAL v2 Schema、默认内联附件与 JdbcToolOutputStore。
---

<!-- @author kongweiguang -->

当你的 Agent 需要**多副本高可用部署、跨节点审批恢复、崩溃自动接管、全链路合规审计**或**海量多租户并发会话**时，应将存储后端切换为 **`JdbcAgentStore`**。

## 1. 引入依赖与快速装配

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
import io.github.kongweiguang.ja.store.jdbc.JdbcToolOutputStore;

// 1. 导出 Flyway/Liquibase DDL 脚本
String ddl = JdbcAgentSchema.ddlScript(JdbcDialect.POSTGRESQL);

// 2. 启动时幂等建表与校验（生产无 DDL 权限账号改用 verify(dataSource)）
JdbcAgentSchema.install(dataSource);

// 3. 默认将附件内联存入 ja_session_attachment.payload_bytes；如需外置可传入自定义 AttachmentBlobStore
JdbcAgentStore store = new JdbcAgentStore(dataSource);
JdbcToolOutputStore toolOutputStore = new JdbcToolOutputStore(dataSource);
```

## 2. 5 表 ACID WAL v2 Schema（`schema_version = 2`）

`ja-store-jdbc` 已精简为**完全自包含于数据库的 5 表 ACID WAL v2 结构**（替代已退场的 12 表 v1 Schema），不再在 JDBC 模式下创建任何隐藏的本地 `blobs/` 目录：

| # | 表名 | 核心职责 |
| --- | --- | --- |
| 1 | `ja_schema_meta` | Schema 版本元数据表（`schema_version = 2`、`updated_at`） |
| 2 | `ja_session_index` | 轻量会话索引与行锁串行化表（复合主键 `(tenant_id, user_id, session_id)`，维护标题、活跃/等待/未知运行计数、挂起标记、费用 JSON 与 `next_seq`） |
| 3 | `ja_session_wal` | 只追加有序 WAL 行存储表（`(tenant_id, user_id, session_id, seq)`，`line_json`；外键 `ON DELETE CASCADE` 关联 `ja_session_index`） |
| 4 | `ja_session_attachment` | 会话级附件元数据与二进制载荷表（默认 ACID 内联存入 `payload_bytes`；若宿主提供自定义 `AttachmentBlobStore` Bean 则写入 `blob_ref`，`CHECK (blob_ref IS NOT NULL OR payload_bytes IS NOT NULL)`，外键 `ON DELETE CASCADE`） |
| 5 | `ja_tool_output` | 独立的按会话分区超长工具输出表（`JdbcToolOutputStore`；**刻意不加指向 `ja_session_index` 的外键**以便独立使用，与 `JdbcAgentStore` 联用时由 `delete` / `purge` / `purgeArchivedSessionsBefore` 在同一事务中原子清理） |

## 3. 数据库方言与并发特性

| 数据库 | CI 实测版本 | 大 JSON / 二进制列 | 关键要求与特性 |
| --- | --- | --- | --- |
| PostgreSQL | **16** | `TEXT` / `BYTEA` | 生产首选；支持 ACID 事务与行级锁 |
| MySQL | **8+（CI 实测 8.4）** | `LONGTEXT` / `LONGBLOB` | **仅面向 MySQL 8+**（`ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin`，**不支持 MariaDB**） |
| H2 | **2.3** | `CLOB` / `BLOB` | 适合本地开发与内存测试 |

- **默认数据库自包含**：附件字节默认通过 ACID 事务直接写入 `ja_session_attachment.payload_bytes`，超长工具输出通过 `JdbcToolOutputStore` 写入 `ja_tool_output`，无需挂载共享本地目录或额外部署对象存储模块。
- **可选自定义 `AttachmentBlobStore` SPI**：如果宿主容器显式注册了非 `InMemoryAttachmentBlobStore` 的自定义 `AttachmentBlobStore` Bean（例如封装 OSS/MinIO/S3），`JaJdbcStoreAutoConfiguration` 会自动切换为外置存储模式（写入 `blob_ref`）。详见 [本地与可插拔存储](/integrations/storage-and-blobs)。
- **原子清理**：`JdbcAgentStore.delete(...)`、`purge(...)` 与 `purgeArchivedSessionsBefore(...)` 会在同一 ACID 事务内同步清理 `ja_tool_output` 中对应会话的输出记录。
- **严格 Schema 校验**：`install()` 与 `verify()` 会校验全部 5 张表、必填列及 `ja_schema_meta.schema_version = 2`；检测到旧版表或缺失列会显式抛出 `SessionStorageException` 拒绝启动。

## 4. Starter 配置示例

```yaml
ja:
  storage:
    mode: jdbc
    jdbc:
      auto-install-schema: false # 生产建议由 Flyway/Liquibase 执行 ddlScript(JdbcDialect)
```
