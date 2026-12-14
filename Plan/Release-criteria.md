# Release criteria and evidence gates

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Local qualification (before hosting)

- [ ] Reference journey works from fresh CPU-only checkout without Docker, AI/ML or paid external infrastructure.
- [ ] All feature tasks completed with actual positive, failure and integration evidence; unresolved unsupported combinations excluded from support claims.
- [ ] Early threat model and architecture decisions reviewed, high/critical security findings fixed and independently rechecked; permissions and recovery exercised.
- [ ] Reproducible artifacts, pinned dependencies, license/SBOM inventory, versioned migration and rollback; backup restored and verified locally. No credentials or private records committed.
- [ ] Operational topology, monitoring, capacity, failure drills, upgrade, incident response, operator/user docs and support matrix rehearsed with local fixtures.
- [ ] Performance: 20 concurrent lightweight services; benchmark actual compressed and expanded unique bytes, cold/warm startup, CPU, RSS and recovery. Compare identical application versions and workloads for OCI vs native; propose 50% smaller runtime payload for suitable static/minimal fixtures, never a universal promise. Actual observed numbers and limitations must be recorded.

## Product-specific gate

The term OS-free means no bundled OS distribution or base image, not kernel-free execution. A static binary may need only itself and assets; dynamic binaries need an approved loader/runtime library closure. A trusted process is not a sandbox. Never silently weaken a requested guarantee.

No OS distribution, real host kernel; no automatic conversion claim for arbitrary Docker images. No unsupported isolation or privilege bypass.

The local candidate and regulated/live approval are separate evidence: synthetic development is possible without access to live systems. Actual external authorizations, approved specialist reviews and security/operational evidence must exist before any affected production scope can launch. No unchecked approval can be inferred from a software test.

## Final hosting and deployment only

Follow [E31 · Hosting distribution and final launch](E31-Hosting-distribution-and-final-launch/E31.md) only after [E30 · Production readiness and release candidate](E30-Production-readiness-and-release-candidate/E30.md) is complete. Select approved infrastructure, configure production secrets and network policies, provision hosted staging, rehearse rollback and restore, perform smoke checks, then launch approved scope. No production resources are created by this planning repository.
