---
title: Docker Sandbox (ja-sandbox-docker)
description: Zero-heavy-dependency Docker CLI sandbox with network=none default, DockerSecurityPolicy hardening, ManagedSandboxProvider reuse, and OUTCOME_UNKNOWN mapping.
---

{/* @author kongweiguang */}

`ja-sandbox-docker` implements the exact same `SandboxProvider` SPI as `ja-sandbox-core`—swap `LocalSandboxProvider` for `DockerSandboxProvider` and isolate file I/O and command execution inside controlled Docker containers without changing a single line of agent or tool code.

## 1. Dependencies & Quick Setup

```xml
<dependency>
  <groupId>io.github.kongweiguang</groupId>
  <artifactId>ja-sandbox-docker</artifactId>
  <version>0.3.6</version>
</dependency>
```

```java
import io.github.kongweiguang.ja.sandbox.SandboxExtension;
import io.github.kongweiguang.ja.sandbox.docker.DockerSandboxOptions;
import io.github.kongweiguang.ja.sandbox.docker.DockerSandboxProvider;

var docker = new DockerSandboxProvider(
        DockerSandboxOptions.builder("alpine:3.20").build());
SandboxExtension dockerExt = new SandboxExtension(docker);
```

## 2. `DockerSecurityPolicy` Safe Defaults

Ja `0.3.6` ships hardened **`DockerSecurityPolicy`** defaults:
- **`networkMode = "none"`**: completely disables networking;
- **`--cap-drop=ALL`**: drops all Linux capabilities;
- **`--security-opt=no-new-privileges:true`**: blocks privilege escalation;
- **`--pids-limit=256`**: prevents fork bombs;
- **Bounded `tmpfs`**: mounts size-limited writable `/workspace` `tmpfs` when `readOnlyRootfs` is enabled;
- **Provenance labels**: attaches `ja.namespace` / `ja.owner` labels to simplify orphan container cleanup;
- **Resource limits**: defaults to `cpus = "1"` and `memory = "512m"`.

## 3. Container Reuse, Eviction & `OUTCOME_UNKNOWN`

- **Shared `ManagedSandboxProvider` lifecycle**: `DockerSandboxProvider` delegates session locking, reference-counted reuse, idle TTL reclamation, tainted-container eviction, and policy drift fingerprinting to `ManagedSandboxProvider` + `DockerSandboxBackend`.
- **Clamped timeouts & process kill**: tracks processes via `JA_EXECUTION_KEY` to issue `SIGTERM`/`SIGKILL`; `DockerCommandExecutor` clamps command timeouts.
- **Automatic `ToolOutcomeUnknownException`**: timeouts or Docker daemon disconnects after dispatch throw `ToolOutcomeUnknownException`, routing the run to `OUTCOME_UNKNOWN` operator reconciliation.

:::caution[Clear Security Boundary]
The Docker sandbox isolates only file and command operations submitted through the `Sandbox` SPI. Ordinary host-JVM `@JaTool` methods still run in the host process and must be protected by business authorization and `ToolGuardrail`. For multi-node cluster orchestration, see [Kubernetes Sandbox](/en/integrations/k8s-sandbox).
:::
