# E29-T7 · Verify local release support and distribution claims

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E29 · Operational safety and qualification](../E29.md)

**Phase:** Local implementation and qualification · **Ownership:** `tests/security,tests/scale,docs/operations` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Create feature and host matrix with actual evidence and bundle size report; distinguish native, isolated, trusted and WASI.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E29-T1 · Formalize bundle and OCI trust threat model](../E29-Task-1-Formalize-bundle-and-OCI-trust-threat-model/E29-Task-1.md) — Threat matrix specifies which backend supports each threat class.
- [E29-T3 · Implement interrupted pull and build recovery matrix](../E29-Task-3-Implement-interrupted-pull-and-build-recovery-matrix/E29-Task-3.md) — Recovery leaves reachable objects and cleans owned orphans.
- [E29-T4 · Implement reproducibility and offline kit qualification](../E29-Task-4-Implement-reproducibility-and-offline-kit-qualification/E29-Task-4.md) — Reference stack builds, launches and shuts down offline with recorded digests.
- [E29-T5 · Benchmark 20 concurrent services](../E29-Task-5-Benchmark-20-concurrent-services/E29-Task-5.md) — Twenty lightweight supported services start, answer and clean up within agreed budget.
- [E29-T6 · Implement local operator install and upgrade model](../E29-Task-6-Implement-local-operator-install-and-upgrade-model/E29-Task-6.md) — Upgrade from previous schema preserves bundles and workload metadata.
- [E1-T2 · Establish portable build and test tooling](../../E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md) — A fresh unprivileged checkout builds and tests without Docker or a GPU.
- [E24-T1 · Define distribution-free bundle manifest](../../E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md) — A static hello binary bundle contains one executable and a manifest; verify exact digest and no OS tree.
- [E25-T4 · Define capability requirement expression](../../E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md) — A workload requesting network isolation and read-only root matches only qualified backend.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E1-T3 · Define runtime threat model and backend contract](../../E1-Reproducible-workspace-and-support-contract/E1-Task-3-Define-runtime-threat-model-and-backend-contract/E1-Task-3.md) — A capability matrix distinguishes namespace isolation, trusted process execution and unsupported combinations.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Create feature and host matrix with actual evidence and bundle size report; distinguish native, isolated, trusted and WASI. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Every advertised combination has a reproducible test result.

**Boundary input and expected result:** Unsupported host is absent from claims and isolated mode cannot be waived.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Every advertised combination has a reproducible test result.
- [ ] Unsupported host is absent from claims and isolated mode cannot be waived.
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

- [E23-T3 · Create offline documentation and kit](../../E23-Packaging-and-local-upgrade/E23-Task-3-Create-offline-documentation-and-kit/E23-Task-3.md)
- [E30-T1 · Qualify complete local journey](../../E30-Production-readiness-and-release-candidate/E30-Task-1-Qualify-complete-local-journey/E30-Task-1.md)
