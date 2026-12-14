# E6-T3 · Select backend using policy

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E6 · Isolation backend feasibility](../E6.md)

**Phase:** Local implementation and qualification · **Ownership:** `crates/isolation,tests/capabilities` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Implement explicit backend selection from capability report and security requirements; expose effective mode in inspect.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T2 · Establish portable build and test tooling](../../E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md) — A fresh unprivileged checkout builds and tests without Docker or a GPU.
- [E24-T1 · Define distribution-free bundle manifest](../../E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md) — A static hello binary bundle contains one executable and a manifest; verify exact digest and no OS tree.
- [E25-T4 · Define capability requirement expression](../../E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md) — A workload requesting network isolation and read-only root matches only qualified backend.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E6-T2 · Build trusted process backend](../E6-Task-2-Build-trusted-process-backend/E6-Task-2.md) — Trusted API runs on namespace-denying authorized VM and stops cleanly.
- [E25-T2 · Prove trusted native launch independently](../../E25-Restricted-VM-execution-modes/E25-Task-2-Prove-trusted-native-launch-independently/E25-Task-2.md) — A trusted HTTP fixture runs on a host denying user namespaces.
- [E25-T3 · Prove isolated native launch independently](../../E25-Restricted-VM-execution-modes/E25-Task-3-Prove-isolated-native-launch-independently/E25-Task-3.md) — On a supporting host, private PID and mount observations match the declared guarantees.
- [E25-T5 · Implement explicit backend selection](../../E25-Restricted-VM-execution-modes/E25-Task-5-Implement-explicit-backend-selection/E25-Task-5.md) — Inspect shows backend, guarantees, limitations and workload trust selection.
- [E25-T9 · Create capability denial regression suite](../../E25-Restricted-VM-execution-modes/E25-Task-9-Create-capability-denial-regression-suite/E25-Task-9.md) — Each unavailable capability reports stable error and safe cleanup.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Implement explicit backend selection from capability report and security requirements; expose effective mode in inspect. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** A supported isolated run and a trusted-only run show distinct capabilities.

**Boundary input and expected result:** An unavailable backend never silently downgrades an isolation requirement.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] A supported isolated run and a trusted-only run show distinct capabilities.
- [ ] An unavailable backend never silently downgrades an isolation requirement.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E25-T2 · Prove trusted native launch independently](../../E25-Restricted-VM-execution-modes/E25-Task-2-Prove-trusted-native-launch-independently/E25-Task-2.md)
- [E25-T3 · Prove isolated native launch independently](../../E25-Restricted-VM-execution-modes/E25-Task-3-Prove-isolated-native-launch-independently/E25-Task-3.md)
- [E25-T5 · Implement explicit backend selection](../../E25-Restricted-VM-execution-modes/E25-Task-5-Implement-explicit-backend-selection/E25-Task-5.md)
- [E25-T9 · Create capability denial regression suite](../../E25-Restricted-VM-execution-modes/E25-Task-9-Create-capability-denial-regression-suite/E25-Task-9.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E7-T1 · Implement process launch and reaping](../../E7-Process-supervisor-and-lifecycle/E7-Task-1-Implement-process-launch-and-reaping/E7-Task-1.md)
- [E8-T1 · Implement CPU and memory capabilities](../../E8-Resource-limits-and-security-profiles/E8-Task-1-Implement-CPU-and-memory-capabilities/E8-Task-1.md)
- [E9-T1 · Implement host-loopback service publishing](../../E9-Networking-and-port-mapping/E9-Task-1-Implement-host-loopback-service-publishing/E9-Task-1.md)
- [E30-T1 · Qualify complete local journey](../../E30-Production-readiness-and-release-candidate/E30-Task-1-Qualify-complete-local-journey/E30-Task-1.md)
