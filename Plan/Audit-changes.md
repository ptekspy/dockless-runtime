# Revision 2 audit changes

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Changes accepted from the technical audit

- New product direction: A distribution-free application runtime for constrained development machines, with native application bundles as the preferred path and OCI/Docker compatibility as an explicit alternative. No guest OS distribution, daemon, Docker dependency, GPU or elevated privileges; the host kernel and a compatible ABI are still required.
- Early architecture, threat model and feasibility proofs; later epic IDs are not chronological.
- Concrete engineering slices with non-uniform task counts, feature-specific implementation, normal/failure scenarios and explicit handoff.
- Separate start and integration dependency graphs; actual release completion waits on all prior work.
- Operational design and rehearsals early; actual hosting, staging and production launch strictly final.
- Provisional measurable benchmark: 20 concurrent lightweight services; benchmark actual compressed and expanded unique bytes, cold/warm startup, CPU, RSS and recovery. Compare identical application versions and workloads for OCI vs native; propose 50% smaller runtime payload for suitable static/minimal fixtures, never a universal promise.

## Scope and remaining planning uncertainty

This revision retains the original functional requirements, except where superseded by the accepted product direction. Original broad tasks remain integration envelopes, not parallel duplicate implementations. The release epic numbers changed because the planning repositories were not published. No existing code or completion history was migrated.

The previous audit's indicative task-count target was a decomposition estimate, not a quota. This revision contains 171 tasks, not a claim that all remaining fine-grained work is exhausted. Domain and feasibility owners may split complex tasks further after concrete contracts and benchmarks exist. No implementation, external approval, hardware qualification or publication has been performed by this revision.

## Graph corrections

- [E4-T1 · Design blob and manifest storage](E4-Content-addressed-image-store/E4-Task-1-Design-blob-and-manifest-storage/E4-Task-1.md) now coordinates with [E3-T3 · Build resumable verified blob transfers](E3-OCI-manifests-and-image-resolution/E3-Task-3-Build-resumable-verified-blob-transfers/E3-Task-3.md) rather than imposing a circular completion dependency. Both remain mandatory at final qualification.
- [E7-T1 · Implement process launch and reaping](E7-Process-supervisor-and-lifecycle/E7-Task-1-Implement-process-launch-and-reaping/E7-Task-1.md) now coordinates with [E5-T3 · Implement mount policy and volumes](E5-Layer-extraction-and-root-filesystem/E5-Task-3-Implement-mount-policy-and-volumes/E5-Task-3.md) rather than imposing a circular completion dependency. Both remain mandatory at final qualification.
- [E12-T1 · Parse a defined Dockerfile subset](E12-Build-recipe-parsing-and-planning/E12-Task-1-Parse-a-defined-Dockerfile-subset/E12-Task-1.md) now coordinates with [E3-T3 · Build resumable verified blob transfers](E3-OCI-manifests-and-image-resolution/E3-Task-3-Build-resumable-verified-blob-transfers/E3-Task-3.md) rather than imposing a circular completion dependency. Both remain mandatory at final qualification.
- [E12-T1 · Parse a defined Dockerfile subset](E12-Build-recipe-parsing-and-planning/E12-Task-1-Parse-a-defined-Dockerfile-subset/E12-Task-1.md) now coordinates with [E5-T3 · Implement mount policy and volumes](E5-Layer-extraction-and-root-filesystem/E5-Task-3-Implement-mount-policy-and-volumes/E5-Task-3.md) rather than imposing a circular completion dependency. Both remain mandatory at final qualification.
