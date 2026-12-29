---
title: Kubernetes 沙箱（ja-sandbox-k8s）
description: 使用 KubernetesSandboxProvider 与 KubernetesSandboxBackend 将不可信文件操作与命令执行隔离到硬化 Kubernetes Pod 中。
---

<!-- @author kongweiguang -->

`ja-sandbox-k8s` 基于 Fabric8 Kubernetes Client 与 `ja-sandbox-core` 的 **`ManagedSandboxProvider`** 实现，将每个会话的文件读写与命令执行完全隔离在独立、受控、最小权限的 **Kubernetes Pod** 内。无需在业务 Pod 中挂载 Docker Socket，天然适配云原生多副本集群。

## 1. 引入依赖与快速装配

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-sandbox-k8s</artifactId>
  <version>0.3.5</version>
</dependency>
```

```java
import io.github.kongweiguang.ja.sandbox.SandboxExtension;
import io.github.kongweiguang.ja.sandbox.backend.ManagedSandboxProvider;
import io.github.kongweiguang.ja.sandbox.backend.SandboxStateStore;
import io.github.kongweiguang.ja.sandbox.k8s.KubernetesSandboxOptions;
import io.github.kongweiguang.ja.sandbox.k8s.KubernetesSandboxProvider;
import java.time.Duration;

KubernetesSandboxOptions options = KubernetesSandboxOptions.builder("alpine:3.20")
        .namespace("ja-sandboxes")
        .cpuLimit("1")
        .memoryLimit("512Mi")
        .activeDeadlineSeconds(3600L)
        .startupTimeout(Duration.ofSeconds(60))
        .build();

// 单节点开发/测试
ManagedSandboxProvider provider = KubernetesSandboxProvider.create(options);

// 多副本集群：传入共享 SandboxStateStore，并设置 destroyOnClose(false)
// 避免单个业务 Pod 滚动重启时误删其他副本仍在使用的会话沙箱
ManagedSandboxProvider.Options lifecycle = ManagedSandboxProvider.Options.builder()
        .destroyOnClose(false)
        .build();
// ManagedSandboxProvider clusterProvider =
//         KubernetesSandboxProvider.create(options, sharedStateStore, lifecycle);

SandboxExtension k8sSandbox = new SandboxExtension(provider);
```

## 2. 默认硬化 Pod 安全基线

`KubernetesSandboxOptions` 与 `KubernetesPodSpecBuilder` 强制实施最小权限配置：

| 配置项 | 默认值 | 安全作用 |
| --- | --- | --- |
| `runAsUser` / `runAsGroup` | `1000` / `1000` | 强制非 root 执行（拒绝 `<= 0`） |
| `allowPrivilegeEscalation` | `false`（**不可配置关闭**） | 禁止容器内提权 |
| `readOnlyRootFilesystem` | `true` | 只读根文件系统，工作区挂载可写卷 |
| `automountServiceAccountToken` | `false` | 默认不挂载 K8s API Token |
| `cpuRequest` / `cpuLimit` | `100m` / `1` | 防止 CPU 抢占 |
| `memoryRequest` / `memoryLimit` | `128Mi` / `512Mi` | 防止内存耗尽 |
| `activeDeadlineSeconds` | `3600` | 强制最长存活上限，杜绝孤儿 Pod |
| `imagePullPolicy` | `IfNotPresent` | 可设为 `Always` / `IfNotPresent` / `Never` |
| `workspaceRoot` | `/workspace` | 隔离工作区根目录 |

## 3. 多副本原子状态协调与 `OUTCOME_UNKNOWN`

- **共享 `SandboxStateStore` 原子原语**：`ManagedSandboxProvider` 通过 **`putIfAbsent`** 与 **`deleteIfMatches`** 保证多副本同时为同一会话建 Pod 或回收时绝不互相覆盖。
- **`destroyOnClose(false)`**：在 K8s 滚动发版期间，业务 Pod 关闭时仅释放本地句柄，保留共享状态绑定供其他副本续接；TTL 到期或显式清理时才销毁 Pod。
- **确定性 exec 隔离**：通过 `Fabric8ExecTransport` 与 `KubernetesCommandExecutor` 在目标 Pod 内执行命令；派发后遭遇超时或连接中断时抛出 `ToolOutcomeUnknownException`，将运行送入 `OUTCOME_UNKNOWN` 核对流程。

:::caution[明确的安全边界]
Kubernetes 沙箱仅隔离通过 `Sandbox` SPI 提交的文件与命令工具。宿主 JVM 中的常规 `@JaTool` 方法仍在宿主业务 Pod 内运行；建议配合 K8s `NetworkPolicy` 默认封禁沙箱命名空间的出向流量。
:::
