# E11-T3 · Implement scaling and health reconciliation

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E11 · Multi-service orchestration](../E11.md)

**Phase:** Local implementation and qualification · **Ownership:** `crates/compose` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Support multiple replicas where port and volume policy permits, restart backoff and status reporting.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T2 · Establish portable build and test tooling](../../E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md) — A fresh unprivileged checkout builds and tests without Docker or a GPU.
- [E24-T1 · Define distribution-free bundle manifest](../../E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md) — A static hello binary bundle contains one executable and a manifest; verify exact digest and no OS tree.
- [E25-T4 · Define capability requirement expression](../../E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md) — A workload requesting network isolation and read-only root matches only qualified backend.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E11-T2 · Implement recreate and selective restart](../E11-Task-2-Implement-recreate-and-selective-restart/E11-Task-2.md) — Updating the API recreates only affected services.
- [E28-T7 · Implement project reconcile and partial failure](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-7-Implement-project-reconcile-and-partial-failure/E28-Task-7.md) — Change one service configuration and preserve unaffected volume and service.
- [E28-T8 · Implement restart backoff and budget](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-8-Implement-restart-backoff-and-budget/E28-Task-8.md) — Crash loop respects bounded retry budget and status.
- [E28-T9 · Implement volume durability and concurrent ownership](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-9-Implement-volume-durability-and-concurrent-ownership/E28-Task-9.md) — Restart/recreate retains database data; export snapshots when safe.
- [E28-T10 · Implement graceful shutdown ordering](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-10-Implement-graceful-shutdown-ordering/E28-Task-10.md) — API exits before database, and data survives shutdown.
- [E11-T4 · Implement orchestration action journal](../E11-Task-4-Implement-orchestration-action-journal/E11-Task-4.md) — Interrupted up reconciles owned existing services without duplicates.
- [E11-T5 · Implement service dependency cycle diagnostic](../E11-Task-5-Implement-service-dependency-cycle-diagnostic/E11-Task-5.md) — Acyclic graph produces stable start and stop order.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Support multiple replicas where port and volume policy permits, restart backoff and status reporting. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Scale stateless worker replicas up and down and observe readiness.

**Boundary input and expected result:** A crash loop is bounded; shared writable volumes are not mounted unsafely.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Scale stateless worker replicas up and down and observe readiness.
- [ ] A crash loop is bounded; shared writable volumes are not mounted unsafely.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E28-T7 · Implement project reconcile and partial failure](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-7-Implement-project-reconcile-and-partial-failure/E28-Task-7.md)
- [E28-T8 · Implement restart backoff and budget](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-8-Implement-restart-backoff-and-budget/E28-Task-8.md)
- [E28-T9 · Implement volume durability and concurrent ownership](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-9-Implement-volume-durability-and-concurrent-ownership/E28-Task-9.md)
- [E28-T10 · Implement graceful shutdown ordering](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-10-Implement-graceful-shutdown-ordering/E28-Task-10.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E16-T1 · Build interactive setup and doctor UX](../../E16-Developer-experience-and-integration/E16-Task-1-Build-interactive-setup-and-doctor-UX/E16-Task-1.md)
- [E18-T1 · Build representative image compatibility suite](../../E18-Cross-platform-and-compatibility/E18-Task-1-Build-representative-image-compatibility-suite/E18-Task-1.md)
- [E19-T1 · Build repeatable baseline harness](../../E19-Performance-and-capacity/E19-Task-1-Build-repeatable-baseline-harness/E19-Task-1.md)
- [E20-T1 · Implement startup reconciliation](../../E20-Crash-recovery-and-storage-maintenance/E20-Task-1-Implement-startup-reconciliation/E20-Task-1.md)
- [E21-T1 · Design authenticated local API](../../E21-Local-control-API-and-optional-dashboard/E21-Task-1-Design-authenticated-local-API/E21-Task-1.md)
- [E30-T1 · Qualify complete local journey](../../E30-Production-readiness-and-release-candidate/E30-Task-1-Qualify-complete-local-journey/E30-Task-1.md)
