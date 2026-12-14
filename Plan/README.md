# Dockless Runtime · revised enterprise implementation plan

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md) · [Dependency graph](Dependencies.json) · [Release criteria](Release-criteria.md) · [Audit changes](Audit-changes.md)

**31 epics · 171 tasks.** Priority 1. Product ambition is enterprise-scale; the 15-engineer / 12-month baseline is a planning assumption, not a validated effort estimate. No code is implemented yet.

## Reference journey

From a restricted VM, inspect capabilities, build a minimal native TypeScript API bundle and compatible database/Redis bundles, launch the stack, test it, measure payload size against equivalent OCI images, snapshot data, export offline and cleanly stop. Where a requested isolation guarantee is unavailable, refuse.

## Start parallel work

The following 12 tasks have no hard start dependencies. Several are independent architectural specifications and proof-of-feasibility experiments. Shared schema owners should agree fixtures before locking contracts. All start-ready items below are real separate outcomes, not artificially duplicated setup work.

- [E1-T1 · Probe allowed host capabilities](E1-Reproducible-workspace-and-support-contract/E1-Task-1-Probe-allowed-host-capabilities/E1-Task-1.md)
- [E1-T2 · Establish portable build and test tooling](E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md)
- [E1-T3 · Define runtime threat model and backend contract](E1-Reproducible-workspace-and-support-contract/E1-Task-3-Define-runtime-threat-model-and-backend-contract/E1-Task-3.md)
- [E24-T1 · Define distribution-free bundle manifest](E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md)
- [E24-T13 · Define OS-kernel versus distribution support matrix](E24-Minimal-application-bundles-and-ABI/E24-Task-13-Define-OS-kernel-versus-distribution-support-matrix/E24-Task-13.md)
- [E24-T16 · Define local operational architecture and failure budgets](E24-Minimal-application-bundles-and-ABI/E24-Task-16-Define-local-operational-architecture-and-failure-budgets/E24-Task-16.md)
- [E25-T1 · Capture actual VM capability baseline](E25-Restricted-VM-execution-modes/E25-Task-1-Capture-actual-VM-capability-baseline/E25-Task-1.md)
- [E25-T2 · Prove trusted native launch independently](E25-Restricted-VM-execution-modes/E25-Task-2-Prove-trusted-native-launch-independently/E25-Task-2.md)
- [E25-T3 · Prove isolated native launch independently](E25-Restricted-VM-execution-modes/E25-Task-3-Prove-isolated-native-launch-independently/E25-Task-3.md)
- [E25-T4 · Define capability requirement expression](E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md)
- [E25-T7 · Define process identity and ownership proof](E25-Restricted-VM-execution-modes/E25-Task-7-Define-process-identity-and-ownership-proof/E25-Task-7.md)
- [E29-T1 · Formalize bundle and OCI trust threat model](E29-Operational-safety-and-qualification/E29-Task-1-Formalize-bundle-and-OCI-trust-threat-model/E29-Task-1.md)

Use the graph for start and completion readiness. Its hard start critical path is 12 task layers; full completion graph has 29 layers including integration and the terminal launch gate. Layers are not calendar estimates.

## Schedule and execution

[E24 · Minimal application bundles and ABI](E24-Minimal-application-bundles-and-ABI/E24.md) is an **early** architecture epic despite its later numeric identifier. Do not read epic IDs as schedule order. Early security, feasibility and operations design are required, while actual hosting/provisioning waits for the final epic.

| Month | Indicative checkpoint |
| --- | --- |
| 1 | Contracts, threat model, feasibility and independent fixtures |
| 2 | Foundational stores, identity, protocol and integration proofs |
| 3 | First end-to-end vertical slice; start domain work in parallel |
| 4 | Core semantics and error handling |
| 5 | Expanded domain and compatibility functionality |
| 6 | Local reference journey, persistence and recovery |
| 7 | Independent feature modules and interoperable interfaces |
| 8 | Collaboration/orchestration/operations and boundary coverage |
| 9 | Compatibility, migration and extension depth |
| 10 | Performance, security, failure and recovery verification |
| 11 | Complete local qualification, review, external approvals where applicable |
| 12 | Final approved staging, rollout and deployment only |

## Epic directory

| Epic | Tasks | Phase |
| --- | ---: | --- |
| [E1 · Reproducible workspace and support contract](E1-Reproducible-workspace-and-support-contract/E1.md) | 3 | Architecture and feasibility |
| [E2 · Runtime contracts and CLI](E2-Runtime-contracts-and-CLI/E2.md) | 5 | Local implementation and qualification |
| [E3 · OCI manifests and image resolution](E3-OCI-manifests-and-image-resolution/E3.md) | 5 | Local implementation and qualification |
| [E4 · Content-addressed image store](E4-Content-addressed-image-store/E4.md) | 5 | Local implementation and qualification |
| [E5 · Layer extraction and root filesystem](E5-Layer-extraction-and-root-filesystem/E5.md) | 5 | Local implementation and qualification |
| [E6 · Isolation backend feasibility](E6-Isolation-backend-feasibility/E6.md) | 3 | Local implementation and qualification |
| [E7 · Process supervisor and lifecycle](E7-Process-supervisor-and-lifecycle/E7.md) | 5 | Local implementation and qualification |
| [E8 · Resource limits and security profiles](E8-Resource-limits-and-security-profiles/E8.md) | 5 | Local implementation and qualification |
| [E9 · Networking and port mapping](E9-Networking-and-port-mapping/E9.md) | 4 | Local implementation and qualification |
| [E10 · Configuration and dependency graph](E10-Configuration-and-dependency-graph/E10.md) | 5 | Local implementation and qualification |
| [E11 · Multi-service orchestration](E11-Multi-service-orchestration/E11.md) | 5 | Local implementation and qualification |
| [E12 · Build recipe parsing and planning](E12-Build-recipe-parsing-and-planning/E12.md) | 4 | Local implementation and qualification |
| [E13 · Build execution and layer caching](E13-Build-execution-and-layer-caching/E13.md) | 4 | Local implementation and qualification |
| [E14 · Secrets and credentials](E14-Secrets-and-credentials/E14.md) | 5 | Local implementation and qualification |
| [E15 · Logs events and observability](E15-Logs-events-and-observability/E15.md) | 4 | Local implementation and qualification |
| [E16 · Developer experience and integration](E16-Developer-experience-and-integration/E16.md) | 4 | Local implementation and qualification |
| [E17 · Registry publishing and supply chain](E17-Registry-publishing-and-supply-chain/E17.md) | 4 | Local implementation and qualification |
| [E18 · Cross-platform and compatibility](E18-Cross-platform-and-compatibility/E18.md) | 4 | Local implementation and qualification |
| [E19 · Performance and capacity](E19-Performance-and-capacity/E19.md) | 4 | Local implementation and qualification |
| [E20 · Crash recovery and storage maintenance](E20-Crash-recovery-and-storage-maintenance/E20.md) | 4 | Local implementation and qualification |
| [E21 · Local control API and optional dashboard](E21-Local-control-API-and-optional-dashboard/E21.md) | 4 | Local implementation and qualification |
| [E22 · Security qualification](E22-Security-qualification/E22.md) | 4 | Local implementation and qualification |
| [E23 · Packaging and local upgrade](E23-Packaging-and-local-upgrade/E23.md) | 4 | Local implementation and qualification |
| [E24 · Minimal application bundles and ABI](E24-Minimal-application-bundles-and-ABI/E24.md) | 16 | Architecture and feasibility |
| [E25 · Restricted VM execution modes](E25-Restricted-VM-execution-modes/E25.md) | 9 | Local implementation and qualification |
| [E26 · Docker-compatible developer API](E26-Docker-compatible-developer-API/E26.md) | 10 | Local implementation and qualification |
| [E27 · OCI and build conformance expansion](E27-OCI-and-build-conformance-expansion/E27.md) | 14 | Local implementation and qualification |
| [E28 · Runtime networking and orchestration depth](E28-Runtime-networking-and-orchestration-depth/E28.md) | 10 | Local implementation and qualification |
| [E29 · Operational safety and qualification](E29-Operational-safety-and-qualification/E29.md) | 7 | Local implementation and qualification |
| [E30 · Production readiness and release candidate](E30-Production-readiness-and-release-candidate/E30.md) | 3 | Local production readiness |
| [E31 · Hosting distribution and final launch](E31-Hosting-distribution-and-final-launch/E31.md) | 3 | Final hosting and deployment |

## Product constraints

CPU-only Linux x86-64 first. Host kernel remains mandatory for native programs. Go or Rust after an early systems ADR. No Docker/Podman/containerd, sudo, privileged networking or restriction bypass. Native static/dynamic bundles and optional WASI are explicit backend types; OCI remains a supported subset, not the default payload.

The term OS-free means no bundled OS distribution or base image, not kernel-free execution. A static binary may need only itself and assets; dynamic binaries need an approved loader/runtime library closure. A trusted process is not a sandbox. Never silently weaken a requested guarantee.

Local qualification is [E30 · Production readiness and release candidate](E30-Production-readiness-and-release-candidate/E30.md); final hosting is [E31 · Hosting distribution and final launch](E31-Hosting-distribution-and-final-launch/E31.md). Read [release criteria](Release-criteria.md) before making support claims.
