---
title: Sandbox Extension (ja-sandbox-core)
description: Pure-JDK SandboxProvider SPI, SandboxExtension, LocalSandboxProvider (SANDBOXED/ROOTED), ManagedSandboxProvider, and 5 standard tools.
---

{/* @author kongweiguang */}

`ja-sandbox-core` is a **pure-JDK, zero-extra-dependency** module under `sandbox/` providing the unified **`SandboxProvider` / `Sandbox` / `SandboxFiles` + optional `CommandExecutor`** SPI, safe local directory containment (`LocalSandboxProvider`), reusable lifecycle management (`ManagedSandboxProvider`), and 5 ready-to-use standard tools.

## 1. Dependencies & Quick Setup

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

// Single policy source: SandboxExtension(provider) reads provider.policy() directly
var provider = LocalSandboxProvider.sandboxed(Path.of(".ja-sandboxes"), SandboxPolicy.defaults());
SandboxExtension sandboxExt = new SandboxExtension(provider);
```

## 2. Two Local Modes & Defense in Depth

| Mode | Factory | Directory Isolation |
| --- | --- | --- |
| **`SANDBOXED`** (recommended) | `LocalSandboxProvider.sandboxed(rootDir, policy)` | SHA-256 `SessionKey` isolated subdir; blocks all absolute paths, drive letters, and UNC paths |
| **`ROOTED`** | `LocalSandboxProvider.rooted(List.of(dirA), policy)` | All sessions share an explicit allowlisted root directory |

Mandatory defenses: rejects NUL, `//?/`, `..`, and NTFS ADS; walks segments with `toRealPath()` to block symlink/junction escapes; writes via atomic temp files.

## 3. `SandboxPolicy` Options

| Field | Default | Description |
| --- | --- | --- |
| `maxReadBytes` / `maxWriteBytes` | `1 MiB` | Max bytes per read/write |
| `maxListEntries` | `500` | Max entries returned by `list_files` |
| **`maxScannedEntries`** | **`10_000`** | Total scan budget preventing giant-directory DoS |
| `allowCommands` | **`false`** | Local command execution disabled by default |
| `commandTimeout` | `30s` | Command timeout (clamped by `LocalCommandExecutor`) |
| `maxCommandOutputBytes` | `256 KiB` | stdout/stderr truncation cap |

## 4. `ManagedSandboxProvider` & `SandboxStateStore`

Remote backends (`ja-sandbox-docker` and `ja-sandbox-k8s`) share **`ManagedSandboxProvider`** for session locking, reference-counted reuse, idle TTL eviction, quota enforcement, policy drift fingerprinting, and `destroyOnClose(boolean)` shutdown control.

Multi-replica clusters can replace `InMemorySandboxStateStore` with a shared JDBC or Redis `SandboxStateStore` implementing atomic conditional writes:
- `Optional<SandboxState> putIfAbsent(SessionKey sessionKey, SandboxState state)`
- `boolean deleteIfMatches(SessionKey sessionKey, String expectedSandboxId)`

## 5. Standard Registered Tools

`list_files` (read-only/parallel/`SAFE`), `read_file` (read-only/parallel/`SAFE`/`prunable=false`), `write_file` (`requiresApproval=true`/`NEVER`), `delete_file` (`requiresApproval=true`/`NEVER`), and `execute_command` (registered only when `allowCommands=true`; `requiresApproval=true`/`NEVER`, throws `ToolOutcomeUnknownException` on timeout). All tools include `provider.policyFingerprint()` in their fingerprint to detect approval drift.

:::caution[Security Warning]
For untrusted user input or multi-tenant production code execution, never enable `allowCommands=true` on `LocalSandboxProvider`—use [Docker Sandbox](/en/integrations/docker-sandbox) or [Kubernetes Sandbox](/en/integrations/k8s-sandbox) instead.
:::
