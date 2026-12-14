# Architecture and product contract

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Product promise

A distribution-free application runtime for constrained development machines, with native application bundles as the preferred path and OCI/Docker compatibility as an explicit alternative. No guest OS distribution, daemon, Docker dependency, GPU or elevated privileges; the host kernel and a compatible ABI are still required.

## Core system boundaries

Native bundle manifest / runtime ABI / CAS / capability predicates / backend launcher / supervisor / networking / Compose graph / compatibility API. Separate native and OCI import/build entry points; one explicit execution policy and lifecycle.

Keep cross-boundary messages versioned, with stable IDs, explicit authority and capability checks. Use the actual host constraints, avoid unsupported platform claims and publish an ADR with fixtures for every foundational choice. Contract examples below are proposals that the owner tasks must validate; they are not working API responses.

## Illustrative contract fixture

```text
native bundle manifest: {"version":1,"target":{"os":"linux","arch":"x86_64","abi":"static"},"entry":"bin/api","files":[{"path":"bin/api","digest":"sha256:fixture"}],"writable":["data"],"requires":["loopback-tcp"]}; illustrative digest, not a valid artifact.
```

## Reference journey

From a restricted VM, inspect capabilities, build a minimal native TypeScript API bundle and compatible database/Redis bundles, launch the stack, test it, measure payload size against equivalent OCI images, snapshot data, export offline and cleanly stop. Where a requested isolation guarantee is unavailable, refuse.

## Trust boundaries and limits

CPU-only Linux x86-64 first. Host kernel remains mandatory for native programs. Go or Rust after an early systems ADR. No Docker/Podman/containerd, sudo, privileged networking or restriction bypass. Native static/dynamic bundles and optional WASI are explicit backend types; OCI remains a supported subset, not the default payload.

The term OS-free means no bundled OS distribution or base image, not kernel-free execution. A static binary may need only itself and assets; dynamic binaries need an approved loader/runtime library closure. A trusted process is not a sandbox. Never silently weaken a requested guarantee.

No OS distribution, real host kernel; no automatic conversion claim for arbitrary Docker images. No unsupported isolation or privilege bypass.

## Implementation order

Start with the independent feasibility and security contracts in [E24 · Minimal application bundles and ABI](E24-Minimal-application-bundles-and-ABI/E24.md). They constrain the existing original feature epics and detailed work packages. Shared contract owners publish deterministic fixture revisions so independent contributors can develop simultaneously. Do not commit to a major model until its feasibility proof has passed. Where a proof fails, document the limitation, revisit scope and reject false claims. Operational design, data recovery and security are local engineering from the beginning; provisioning, hosted staging and production promotion are solely in the last epic.

## Provisional non-functional requirements

20 concurrent lightweight services; benchmark actual compressed and expanded unique bytes, cold/warm startup, CPU, RSS and recovery. Compare identical application versions and workloads for OCI vs native; propose 50% smaller runtime payload for suitable static/minimal fixtures, never a universal promise.

Record reference CPU, RAM, disk, kernel/browser/runtime versions, fixture seed, test commands and raw results. A target is not a demonstrated result. Revise thresholds via reviewed ADR with rationale, not by silently reducing benchmark size or dropping failures.

## Failure semantics

Prefer explicit unsupported, conflict, stale, denied, unknown and recoverable-error states over fabricated success. Persist evidence and preserve previously valid state. Use independent oracles and fault injection. No live regulated data or real payment/clinical action until independently authorized for precise scope.
