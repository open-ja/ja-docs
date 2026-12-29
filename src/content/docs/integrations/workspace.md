---
title: 沙箱核心（ja-sandbox-core）
description: 纯 JDK 最小 3+1 Sandbox SPI、ManagedSandboxProvider 共享生命周期管理、SANDBOXED/ROOTED 本地沙箱与 5 个标准工具。
---

<!-- @author kongweiguang -->

`ja-sandbox-core` 是一个**纯 JDK、零额外外部依赖**的可选扩展模块（仅依赖 `ja-core`），提供统一的 **3+1 沙箱 SPI**（`SandboxProvider` / `Sandbox` / `SandboxFiles` + 可选 `CommandExecutor`）、可复用的 **`ManagedSandboxProvider`**（同时支撑 Docker 与 Kubernetes 后端）、受限本地实现 **`LocalSandboxProvider`** 以及开箱即用的 5 个标准工具。

## 1. 引入依赖与快速装配

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-sandbox-core</artifactId>
  <version>0.3.5</version>
</dependency>
```

```java
import io.github.kongweiguang.ja.sandbox.SandboxExtension;
import io.github.kongweiguang.ja.sandbox.SandboxPolicy;
import io.github.kongweiguang.ja.sandbox.local.LocalSandboxProvider;
import java.nio.file.Path;

// 单一策略源：SandboxExtension(provider) 直接读取 provider.policy()
var provider = LocalSandboxProvider.sandboxed(Path.of(".ja-sandboxes"), SandboxPolicy.defaults());
SandboxExtension sandboxExt = new SandboxExtension(provider);
```

## 2. 双模式与纵深安全防线

| 模式 | 工厂方法 | 目录隔离 |
| --- | --- | --- |
| **`SANDBOXED`**（推荐） | `LocalSandboxProvider.sandboxed(rootDir, policy)` | 按 `SessionKey` SHA-256 独立子目录隔离，禁止一切绝对路径/盘符/UNC |
| **`ROOTED`** | `LocalSandboxProvider.rooted(List.of(dirA), policy)` | 所有会话共享显式白名单根目录 |

强制防线：拒绝 NUL、`//?/`、`..`、NTFS ADS，逐段 `toRealPath()` 拦截 symlink/Junction 逃逸，原子临时文件写入。

## 3. `ManagedSandboxProvider` 共享生命周期

`DockerSandboxProvider` 与 `KubernetesSandboxProvider` 均复用 **`ManagedSandboxProvider`**，集中管理：
- **租户哈希 ID 与按会话加锁**：避免同一会话并发重复创建容器/Pod。
- **配额、TTL 与 LRU 驱逐**：控制并发沙箱上限（默认 `64`）与空闲回收（默认 `30m`）。
- **原子状态协调**：通过 `SandboxStateStore` 的 **`putIfAbsent`** 与 **`deleteIfMatches`** 保证多副本不互相覆盖或误删。
- **多副本安全关闭**：通过 **`destroyOnClose(boolean)`** 控制关闭 Provider 时是否销毁底层沙箱（多副本集群推荐设为 `false`）。
- **策略指纹防漂移**：`policyFingerprint()` 变更时自动识别并安全重建。

## 4. `SandboxPolicy` 配置参数

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `maxReadBytes` / `maxWriteBytes` | `1 MiB` | 单次读写字节上限 |
| `maxListEntries` | `500` | 单次 `list_files` 最大返回条目数 |
| **`maxScannedEntries`** | **`10_000`** | 目录扫描总预算，防巨型目录遍历 DoS |
| `allowCommands` | **`false`** | 默认关闭本地命令执行 |
| `commandTimeout` | `30s` | 命令执行超时（`LocalCommandExecutor` 自动钳制） |
| `maxCommandOutputBytes` | `256 KiB` | stdout/stderr 输出截断上限 |

## 5. 注册的标准工具

`list_files`（只读/并发/`SAFE`）、`read_file`（只读/并发/`SAFE`/`prunable=false`）、`write_file`（`requiresApproval=true`/`NEVER`）、`delete_file`（`requiresApproval=true`/`NEVER`）、以及仅在 `allowCommands=true` 时注册的 `execute_command`（`requiresApproval=true`/`NEVER`，超时抛 `ToolOutcomeUnknownException`）。全部工具将 `provider.policyFingerprint()` 纳入指纹防审批漂移。

:::caution[安全警示]
面向不可信用户输入或生产多租户代码执行，请勿开启 `LocalSandboxProvider` 的 `allowCommands=true`，务必改用 [Docker 容器沙箱](/integrations/docker-sandbox) 或 [Kubernetes 沙箱](/integrations/k8s-sandbox)。
:::
