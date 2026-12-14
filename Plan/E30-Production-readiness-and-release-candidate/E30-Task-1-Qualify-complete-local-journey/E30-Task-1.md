# E30-T1 · Qualify complete local journey

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E30 · Production readiness and release candidate](../E30.md)

**Phase:** Local production readiness · **Ownership:** `release,tests/e2e` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Run pinned image pull, build, service stack, exec, logs, restart, offline import and cleanup on clean supported VM.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

All implementation and qualification tasks in the preceding epics must be complete. The [dependency graph](../../Dependencies.json) enumerates every prerequisite.

- [E1 · Reproducible workspace and support contract](../../E1-Reproducible-workspace-and-support-contract/E1.md)
- [E2 · Runtime contracts and CLI](../../E2-Runtime-contracts-and-CLI/E2.md)
- [E3 · OCI manifests and image resolution](../../E3-OCI-manifests-and-image-resolution/E3.md)
- [E4 · Content-addressed image store](../../E4-Content-addressed-image-store/E4.md)
- [E5 · Layer extraction and root filesystem](../../E5-Layer-extraction-and-root-filesystem/E5.md)
- [E6 · Isolation backend feasibility](../../E6-Isolation-backend-feasibility/E6.md)
- [E7 · Process supervisor and lifecycle](../../E7-Process-supervisor-and-lifecycle/E7.md)
- [E8 · Resource limits and security profiles](../../E8-Resource-limits-and-security-profiles/E8.md)
- [E9 · Networking and port mapping](../../E9-Networking-and-port-mapping/E9.md)
- [E10 · Configuration and dependency graph](../../E10-Configuration-and-dependency-graph/E10.md)
- [E11 · Multi-service orchestration](../../E11-Multi-service-orchestration/E11.md)
- [E12 · Build recipe parsing and planning](../../E12-Build-recipe-parsing-and-planning/E12.md)
- [E13 · Build execution and layer caching](../../E13-Build-execution-and-layer-caching/E13.md)
- [E14 · Secrets and credentials](../../E14-Secrets-and-credentials/E14.md)
- [E15 · Logs events and observability](../../E15-Logs-events-and-observability/E15.md)
- [E16 · Developer experience and integration](../../E16-Developer-experience-and-integration/E16.md)
- [E17 · Registry publishing and supply chain](../../E17-Registry-publishing-and-supply-chain/E17.md)
- [E18 · Cross-platform and compatibility](../../E18-Cross-platform-and-compatibility/E18.md)
- [E19 · Performance and capacity](../../E19-Performance-and-capacity/E19.md)
- [E20 · Crash recovery and storage maintenance](../../E20-Crash-recovery-and-storage-maintenance/E20.md)
- [E21 · Local control API and optional dashboard](../../E21-Local-control-API-and-optional-dashboard/E21.md)
- [E22 · Security qualification](../../E22-Security-qualification/E22.md)
- [E23 · Packaging and local upgrade](../../E23-Packaging-and-local-upgrade/E23.md)
- [E24 · Minimal application bundles and ABI](../../E24-Minimal-application-bundles-and-ABI/E24.md)
- [E25 · Restricted VM execution modes](../../E25-Restricted-VM-execution-modes/E25.md)
- [E26 · Docker-compatible developer API](../../E26-Docker-compatible-developer-API/E26.md)
- [E27 · OCI and build conformance expansion](../../E27-OCI-and-build-conformance-expansion/E27.md)
- [E28 · Runtime networking and orchestration depth](../../E28-Runtime-networking-and-orchestration-depth/E28.md)
- [E29 · Operational safety and qualification](../../E29-Operational-safety-and-qualification/E29.md)

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- None.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Run pinned image pull, build, service stack, exec, logs, restart, offline import and cleanup on clean supported VM. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Every journey step has commands and real output evidence; no Docker or GPU is used.

**Boundary input and expected result:** A denied host path demonstrates honest refusal, not hidden fallback.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Every journey step has commands and real output evidence; no Docker or GPU is used.
- [ ] A denied host path demonstrates honest refusal, not hidden fallback.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- None.

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E30-T2 · Run reliability and security gate](../E30-Task-2-Run-reliability-and-security-gate/E30-Task-2.md)
