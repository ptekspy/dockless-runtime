# Contributor and coding-agent instructions

Read [Plan/README.md](Plan/README.md), [architecture](Plan/Architecture.md), [task index](Plan/Tasks.md), [working guide](Plan/Working-on-a-task.md), [decisions](Plan/Decisions.md) and [release criteria](Plan/Release-criteria.md).

- Claim one start-ready task and verify its hard prerequisites. Agree versioned fixtures and a shared interface owner. Integration prerequisites must be real before marking completion.
- Detailed engineering slices own feature implementation; broad original envelopes own integration and remaining scope. Do not implement overlapping modules twice.
- Implement actual behavior and independent tests; record commands, revision, observed output, limitations and downstream changes. Never invent completion, test evidence, support claims or regulatory approval.
- CPU-only Linux x86-64 first. Host kernel remains mandatory for native programs. Go or Rust after an early systems ADR. No Docker/Podman/containerd, sudo, privileged networking or restriction bypass. Native static/dynamic bundles and optional WASI are explicit backend types; OCI remains a supported subset, not the default payload.
- The term OS-free means no bundled OS distribution or base image, not kernel-free execution. A static binary may need only itself and assets; dynamic binaries need an approved loader/runtime library closure. A trusted process is not a sandbox. Never silently weaken a requested guarantee.
- No actual hosting, staging, production deployment, live financial/clinical data or unsupported privilege escalation before the relevant approved gates. Local synthetic fixtures, CI-ready checks and operational rehearsals are encouraged.
- Keep task IDs stable, update all links and graph edges when splitting a task, and preserve independent workstreams.
