---
title: JDBC 持久化（ja_schema_version + 11 张业务表，共 12 表）
description: 使用 JdbcAgentStore 接入 PostgreSQL 16、MySQL 8.4 (utf8mb4_0900_bin) 与 H2，包含 12 表结构、零 DB BLOB、ja_run_command 与 SKIP LOCKED 并发抢占。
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

// 1. 导出 Flyway/Liquibase DDL 脚本（注意使用 JdbcDialect！）
String ddl = JdbcAgentSchema.ddlScript(JdbcDialect.POSTGRESQL);

// 2. 启动时幂等建表与校验（生产无 DDL 权限账号改用 verify(dataSource)）
JdbcAgentSchema.install(dataSource);
JdbcAgentStore store = new JdbcAgentStore(dataSource);
```

:::tip[方言枚举区别（防错提醒）]
`JdbcAgentSchema.ddlScript(...)` 接收 **`JdbcDialect`**；而 `ja-skills-jdbc` 中的 `JdbcSkillSchema.ddlScript(...)` 接收 **`JdbcSkillSchema.Dialect`**。
:::

## 2. 共 12 张表：`ja_schema_version` + 11 张业务表

Ja 0.3.6 采用统一的 **`ja_schema_version`**（`component = 'agent-store'`，`schema_version = 1`）加 **11 张**全部以 `(tenant_id, user_id, session_id)` 为复合主键/外键前缀的存储表（级联 `ON DELETE CASCADE`）：

| # | 表名 | 核心职责 |
| --- | --- | --- |
| 0 | `ja_schema_version` | 组件 Schema 版本跟踪（`component='agent-store'`, `schema_version=1`） |
| 1 | `ja_session` | 会话头信息、`version` CAS、`tip_entry_id`、`active_run_id` |
| 2 | `ja_entry` | 只追加树形会话节点（`parent_id`, `revision`, `entry_kind`） |
| 3 | `ja_attachment` | 多模态附件**元数据与外部 `storage_key`**（`VARCHAR(512) NOT NULL`，**零数据库 BLOB**，载荷交由 `AttachmentBlobStore`） |
| 4 | `ja_operation` | 请求幂等键与指纹绑定 |
| 5 | `ja_run` | 运行状态机、租约围栏、子运行血缘、Profile 快照、费用标量列（`estimated_cost_currency` / `estimated_cost_amount` + `idx_ja_run_cost`） |
| 6 | `ja_checkpoint` | 每运行最新单行检查点：`(tenant_id, user_id, session_id, run_id, revision, payload_json, updated_at_ms)` |
| 7 | `ja_tool_intent` | 工具意图与结果账本（`execution_key` 唯一，含独立可空 `projected_result_json` 与 `NOT NULL tool_origin_json`） |
| 8 | `ja_suspension` | 统一挂起批主表 |
| 9 | `ja_suspension_item` | 挂起子项请求、决策与超时 |
| 10 | `ja_run_event` | 里程碑事件持久化日志（绝不存高频 Token 增量） |
| 11 | `ja_run_command` | 统一耐久控制命令队列（`STEER` / `FOLLOW_UP` / `PAUSE` / `RESUME`） |

## 3. 数据库方言与并发特性

| 数据库 | CI 实测版本 | 大 JSON 列 | 关键要求与特性 |
| --- | --- | --- | --- |
| PostgreSQL | **16** | `TEXT`（兼容 `jsonb`） | 生产首选；支持 `FOR UPDATE SKIP LOCKED` 无阻塞恢复抢占 |
| MySQL | **8+（CI 实测 8.4）** | `LONGTEXT` | **仅面向 MySQL 8+**（`ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin`，**不支持 MariaDB**）；支持 `FOR UPDATE SKIP LOCKED` |
| H2 | **2.3** | `CLOB` | 适合本地开发与内存测试 |

- **零 DB BLOB 设计**：附件二进制载荷全部卸载到 `LocalFileAttachmentBlobStore`（`ja-store-local`）或 `S3AttachmentBlobStore`（`ja-blob-s3`），数据库表仅存索引与 `storage_key`，大幅降低主库备份与 IO 压力。
- **高效费用汇总索引**：`ja_run` 将估算费用拆为标量列 `estimated_cost_currency` + `estimated_cost_amount` 并建立 `idx_ja_run_cost`，避免全表解析 JSON。
- **`FOR UPDATE SKIP LOCKED` 并发抢占**：多节点并发恢复与续跑时，对 `ja_session` 与 `ja_run` 启用 `SKIP LOCKED` 跳过已被其他节点锁定的行，彻底减少锁等待与无效冲突。
- **事务化控制命令队列（`ja_run_command`）**：`STEER` / `FOLLOW_UP` / `PAUSE` / `RESUME` 全部耐久入队，支持执行前排空、事务化拒收与 `FinishRun` 原子校验。
- **严格 Schema 校验**：`install()` 与 `verify()` 会校验全部 12 张表结构、主键、唯一约束、外键级联、二级索引及 MySQL `utf8mb4_0900_bin` 排序规则，若检测到旧版或结构不匹配表会显式拒绝启动。

## 4. Starter 配置示例

```yaml
ja:
  storage:
    mode: jdbc
    jdbc:
      auto-install-schema: false # 生产建议由 Flyway/Liquibase 执行 ddlScript(JdbcDialect)
```
