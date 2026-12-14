# Dockless Runtime

A distribution-free application runtime for constrained development machines, with native application bundles as the preferred path and OCI/Docker compatibility as an explicit alternative. No guest OS distribution, daemon, Docker dependency, GPU or elevated privileges; the host kernel and a compatible ABI are still required.

**Status:** Planning only · **Priority:** 1 · **Licence:** Apache-2.0

## Product target

From a restricted VM, inspect capabilities, build a minimal native TypeScript API bundle and compatible database/Redis bundles, launch the stack, test it, measure payload size against equivalent OCI images, snapshot data, export offline and cleanly stop. Where a requested isolation guarantee is unavailable, refuse.

## Technical constraints

CPU-only Linux x86-64 first. Host kernel remains mandatory for native programs. Go or Rust after an early systems ADR. No Docker/Podman/containerd, sudo, privileged networking or restriction bypass. Native static/dynamic bundles and optional WASI are explicit backend types; OCI remains a supported subset, not the default payload.

The term OS-free means no bundled OS distribution or base image, not kernel-free execution. A static binary may need only itself and assets; dynamic binaries need an approved loader/runtime library closure. A trusted process is not a sandbox. Never silently weaken a requested guarantee.

## Start here

- [Plan and parallel starting tasks](Plan/README.md)
- [Architecture and product contract](Plan/Architecture.md)
- [All 171 tasks](Plan/Tasks.md)
- [Contributor/agent workflow](Plan/Working-on-a-task.md)
- [Decision register](Plan/Decisions.md)
- [Release gates](Plan/Release-criteria.md)
- [Audit changes](Plan/Audit-changes.md)
- [Dependency graph](Plan/Dependencies.json)

The 31-epic plan is locally verifiable first, with hosting and deployment last. No features are implemented or verified yet. All code and future contributions are subject to the [licence](LICENSE) and [security policy](SECURITY.md).
