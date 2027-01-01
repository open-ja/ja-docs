---
title: Kubernetes Sandbox (ja-sandbox-k8s)
description: Isolate agent workspace files and command execution inside hardened, non-root Kubernetes Pods via the unified SandboxProvider SPI.
---

{/* @author kongweiguang */}

`ja-sandbox-k8s` implements the same `SandboxProvider` / `SandboxBackend` SPI as `ja-sandbox-core` and `ja-sandbox-docker`. Mount it into `SandboxExtension` to execute file operations and shell commands inside isolated, hardened Kubernetes Pods instead of host directories or a local Docker daemon.

## 1. Dependencies & Quick Setup

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-sandbox-k8s</artifactId>
  <version>0.3.7</version>
</dependency>
```

```java
import io.github.kongweiguang.ja.sandbox.SandboxExtension;
import io.github.kongweiguang.ja.sandbox.backend.ManagedSandboxProvider;
import io.github.kongweiguang.ja.sandbox.k8s.KubernetesSandboxOptions;
import io.github.kongweiguang.ja.sandbox.k8s.KubernetesSandboxProvider;

KubernetesSandboxOptions options = KubernetesSandboxOptions.builder("alpine:3.20")
        .namespace("ja-sandboxes")
        .jaNamespace("prod")
        .cpuLimit("1")
        .memoryLimit("512Mi")
        .build();

ManagedSandboxProvider provider = KubernetesSandboxProvider.create(options);
SandboxExtension sandboxExt = new SandboxExtension(provider);
```

You can also pass a caller-owned Fabric8 `KubernetesClient` or plug in a custom `SandboxStateStore` and `ManagedSandboxProvider.Options` for multi-replica cluster sharing:

```java
ManagedSandboxProvider provider = KubernetesSandboxProvider.create(
        kubernetesClient,
        options,
        sharedSandboxStateStore,
        ManagedSandboxProvider.Options.builder()
                .destroyOnClose(false) // preserve remote Pods across rolling restarts
                .build());
```

## 2. Hardened Pod Security Defaults (`KubernetesSandboxOptions`)

`KubernetesSandboxOptions` enforces strict container hardening at construction time and builds Pod specs via `KubernetesPodSpecBuilder`:

| Option | Default | Security / Operational Constraint |
| --- | --- | --- |
| `namespace` | `"default"` | Target Kubernetes namespace (validated DNS label) |
| `jaNamespace` | `"default"` | Ownership label namespace for orphan cleanup |
| `workspaceRoot` | `"/workspace"` | Writable workspace mount inside the Pod |
| `runAsUser` / `runAsGroup` | `1000` / `1000` | Must be `> 0`; enforces non-root execution |
| `allowPrivilegeEscalation` | `false` | Hardcoded and non-configurable |
| `readOnlyRootFilesystem` | `true` | Prevents arbitrary writes outside mounted workspace paths |
| `automountServiceAccountToken` | `false` | Disables in-Pod Kubernetes API token mounting by default |
| `activeDeadlineSeconds` | `3600` | Finite lifetime so abandoned Pods cannot run indefinitely |
| `cpuRequest` / `cpuLimit` | `100m` / `1` | Bounded compute quota |
| `memoryRequest` / `memoryLimit` | `128Mi` / `512Mi` | Bounded memory quota |
| `startupTimeout` | `60s` | Maximum wait for Pod readiness |
| `gracePeriodSeconds` | `5` | Termination grace period on Pod deletion |
| `imagePullPolicy` | `"IfNotPresent"` | `Always`, `IfNotPresent`, or `Never` |
| `podPrefix` | `"ja-sandbox"` | Prefix for generated sandbox Pod names |

## 3. Multi-Replica State & Lifecycle (`ManagedSandboxProvider`)

`KubernetesSandboxProvider` delegates locking, quotas, idle TTL eviction, and policy drift tracking to `ManagedSandboxProvider` backed by `KubernetesSandboxBackend` and `Fabric8ExecTransport`:

- **Atomic `SandboxStateStore`**: single-node deployments default to `InMemorySandboxStateStore`. Multi-replica clusters plug in a shared JDBC or Redis `SandboxStateStore` implementing atomic `putIfAbsent(SessionKey, SandboxState)` and `deleteIfMatches(SessionKey, String expectedSandboxId)` so concurrent replicas never overwrite or erase another replica's active Pod binding.
- **`destroyOnClose(boolean)`**: control whether closing `ManagedSandboxProvider` deletes backing Pods or leaves them alive for warm handoff across rolling restarts.
- **Policy drift fingerprinting**: every provider embeds a SHA-256 fingerprint of `KubernetesSandboxOptions.digest()` and `SandboxPolicy.fingerprint()` so configuration changes never silently reuse stale Pods.

:::caution[Isolation Boundary]
`ja-sandbox-k8s` isolates only file operations and commands routed through the `Sandbox` SPI. Host-JVM `@JaTool` methods continue executing inside your application process and must be guarded by application authorization and `ToolGuardrail`.
:::
