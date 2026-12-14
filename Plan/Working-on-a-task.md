# Working on a task

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

1. Use the [task index](Tasks.md) or `Dependencies.json` to select a task whose `prerequisites` are satisfied. Confirm the real checkout, claim a branch/worktree and state exactly which interface, fixture and files you own. Do not run a second implementation of a feature covered by another task.
2. Check `integrationPrerequisites` separately. If not yet implemented, agree a versioned contract fixture with its owner and implement your side. Keep integration acceptance unchecked. Do not treat a fixture as permission to invent a shared API or a substitute for running actual producer and consumer.
3. Read the task's boundary, positive and negative oracle, architecture and decisions. Implement real code and regression tests. Record commands, actual environment, observed results, unresolved decisions and any changed interface. Use synthetic data and explicit trust boundaries.
4. Run the real integration and affected downstream tests. Only then check completion. If blocked, record the precise missing contract, capability, review or authorization; never report fake success.
5. Coordinate via one owner per shared schema, lockfile, migration sequence and public protocol. Independent branches use distinct scratch data and ports; stop only owned processes. Prefer small reviewed merges and semantic conflict resolution.

Original broad tasks are retained as **integration envelopes**, while additional engineering slices own granular implementation. If scope overlaps, reuse the same module and tests; do not duplicate it to satisfy two tasks. Related links are coordination, not readiness dependencies. The last deployment epic is terminal. Operational topology and recovery are designed and rehearsed locally well before it.

CPU-only Linux x86-64 first. Host kernel remains mandatory for native programs. Go or Rust after an early systems ADR. No Docker/Podman/containerd, sudo, privileged networking or restriction bypass. Native static/dynamic bundles and optional WASI are explicit backend types; OCI remains a supported subset, not the default payload.

The term OS-free means no bundled OS distribution or base image, not kernel-free execution. A static binary may need only itself and assets; dynamic binaries need an approved loader/runtime library closure. A trusted process is not a sandbox. Never silently weaken a requested guarantee.
