# E9-T3 · Implement HTTP and UDP capability tests

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E9 · Networking and port mapping](../E9.md)

**Phase:** Local implementation and qualification · **Ownership:** `crates/network` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Exercise connection half-close, DNS, UDP only where supported, backpressure and port release.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T2 · Establish portable build and test tooling](../../E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md) — A fresh unprivileged checkout builds and tests without Docker or a GPU.
- [E24-T1 · Define distribution-free bundle manifest](../../E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md) — A static hello binary bundle contains one executable and a manifest; verify exact digest and no OS tree.
- [E25-T4 · Define capability requirement expression](../../E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md) — A workload requesting network isolation and read-only root matches only qualified backend.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E9-T2 · Implement isolated networking backend](../E9-Task-2-Implement-isolated-networking-backend/E9-Task-2.md) — A supported isolated pair resolves named services without exposing them globally.
- [E28-T1 · Implement atomic loopback port allocation](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-1-Implement-atomic-loopback-port-allocation/E28-Task-1.md) — Two simultaneous projects get unique reachable loopback ports.
- [E28-T2 · Implement service-name resolution by backend](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-2-Implement-service-name-resolution-by-backend/E28-Task-2.md) — API connects to database using declared service discovery contract.
- [E28-T3 · Implement TCP half-close and backpressure](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-3-Implement-TCP-half-close-and-backpressure/E28-Task-3.md) — Half-close fixture transfers complete response after request EOF.
- [E28-T4 · Implement IPv4 IPv6 and UDP support matrix](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-4-Implement-IPv4-IPv6-and-UDP-support-matrix/E28-Task-4.md) — Supported IPv4/IPv6 fixture receives expected data; UDP only if implemented.
- [E28-T5 · Implement egress policy qualification](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-5-Implement-egress-policy-qualification/E28-Task-5.md) — Isolated fixture cannot reach denied synthetic endpoint.
- [E9-T4 · Implement endpoint exposure review](../E9-Task-4-Implement-endpoint-exposure-review/E9-Task-4.md) — Local service listens only on loopback by default.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Exercise connection half-close, DNS, UDP only where supported, backpressure and port release. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** HTTP and database traffic pass with documented throughput.

**Boundary input and expected result:** Connection floods and stop operations do not leak sockets.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] HTTP and database traffic pass with documented throughput.
- [ ] Connection floods and stop operations do not leak sockets.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E28-T1 · Implement atomic loopback port allocation](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-1-Implement-atomic-loopback-port-allocation/E28-Task-1.md)
- [E28-T2 · Implement service-name resolution by backend](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-2-Implement-service-name-resolution-by-backend/E28-Task-2.md)
- [E28-T3 · Implement TCP half-close and backpressure](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-3-Implement-TCP-half-close-and-backpressure/E28-Task-3.md)
- [E28-T4 · Implement IPv4 IPv6 and UDP support matrix](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-4-Implement-IPv4-IPv6-and-UDP-support-matrix/E28-Task-4.md)
- [E28-T5 · Implement egress policy qualification](../../E28-Runtime-networking-and-orchestration-depth/E28-Task-5-Implement-egress-policy-qualification/E28-Task-5.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E11-T1 · Implement project up and down](../../E11-Multi-service-orchestration/E11-Task-1-Implement-project-up-and-down/E11-Task-1.md)
- [E22-T1 · Create adversarial runtime fixtures](../../E22-Security-qualification/E22-Task-1-Create-adversarial-runtime-fixtures/E22-Task-1.md)
- [E30-T1 · Qualify complete local journey](../../E30-Production-readiness-and-release-candidate/E30-Task-1-Qualify-complete-local-journey/E30-Task-1.md)
