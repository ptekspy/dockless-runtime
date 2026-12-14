# Decision register

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Accepted product direction

A distribution-free application runtime for constrained development machines, with native application bundles as the preferred path and OCI/Docker compatibility as an explicit alternative. No guest OS distribution, daemon, Docker dependency, GPU or elevated privileges; the host kernel and a compatible ABI are still required.

The term OS-free means no bundled OS distribution or base image, not kernel-free execution. A static binary may need only itself and assets; dynamic binaries need an approved loader/runtime library closure. A trusted process is not a sandbox. Never silently weaken a requested guarantee.

These constraints supersede the previous plan where it conflicts. Engineering implementation choices remain proposals until reviewed. The new early contract epic [E24 · Minimal application bundles and ABI](E24-Minimal-application-bundles-and-ABI/E24.md) owns feasibility and formal interfaces.

## D1 · Backend and kernel support

**Open for engineering verification.** Compare namespace and trusted-process backends on actual allowed hosts; document explicit refusals, security claims and kernel requirements.

Owner: [E6-T1 · Prove unprivileged namespace backend](E6-Isolation-backend-feasibility/E6-Task-1-Prove-unprivileged-namespace-backend/E6-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D2 · Systems implementation language

**Open for engineering verification.** Compare Rust and Go for safe process management, portability, binary distribution and maintainability.

Owner: [E1-T1 · Probe allowed host capabilities](E1-Reproducible-workspace-and-support-contract/E1-Task-1-Probe-allowed-host-capabilities/E1-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D3 · OCI compatibility scope

**Open for engineering verification.** Publish a versioned matrix of supported manifests, build directives and Compose keys; decide which unsupported keys are hard failures.

Owner: [E3-T1 · Parse OCI descriptors and indexes](E3-OCI-manifests-and-image-resolution/E3-Task-1-Parse-OCI-descriptors-and-indexes/E3-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D4 · Networking policy

**Open for engineering verification.** Choose permitted userspace networking and DNS behavior without requiring privileged interfaces.

Owner: [E9-T1 · Implement host-loopback service publishing](E9-Networking-and-port-mapping/E9-Task-1-Implement-host-loopback-service-publishing/E9-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D5 · Release support matrix

**Open for engineering verification.** Select actually tested OS/architecture combinations and benchmark reference VM limits.

Owner: [E18-T1 · Build representative image compatibility suite](E18-Cross-platform-and-compatibility/E18-Task-1-Build-representative-image-compatibility-suite/E18-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.

## Cross-cutting open decisions

- Reference VM capabilities and benchmark hardware; capture actual evidence before claiming support.
- Shared contract versioning, schema migrations and data retention/recovery targets; decide early with domain owners.
- Final production provider and hosting region; defer procurement and provisioning until the terminal deployment epic.
- For regulated projects, qualified independent approval of scope, interfaces, safety, privacy and operational responsibilities; never substitute agent judgement for required approval.
