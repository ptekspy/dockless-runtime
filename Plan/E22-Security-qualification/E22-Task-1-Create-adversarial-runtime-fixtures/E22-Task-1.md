# E22-T1 · Create adversarial runtime fixtures

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E22 · Security qualification](../E22.md)

**Phase:** Local implementation and qualification · **Ownership:** `security,tests/adversarial` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Test extraction traversal, descriptor leakage, namespace boundaries, signal races and credential redaction.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T2 · Establish portable build and test tooling](../../E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md) — A fresh unprivileged checkout builds and tests without Docker or a GPU.
- [E24-T1 · Define distribution-free bundle manifest](../../E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md) — A static hello binary bundle contains one executable and a manifest; verify exact digest and no OS tree.
- [E25-T4 · Define capability requirement expression](../../E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md) — A workload requesting network isolation and read-only root matches only qualified backend.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E8-T3 · Audit inherited handles and environment](../../E8-Resource-limits-and-security-profiles/E8-Task-3-Audit-inherited-handles-and-environment/E8-Task-3.md) — A child inherits only documented descriptors and environment.
- [E9-T3 · Implement HTTP and UDP capability tests](../../E9-Networking-and-port-mapping/E9-Task-3-Implement-HTTP-and-UDP-capability-tests/E9-Task-3.md) — HTTP and database traffic pass with documented throughput.
- [E13-T3 · Implement cache key and invalidation](../../E13-Build-execution-and-layer-caching/E13-Task-3-Implement-cache-key-and-invalidation/E13-Task-3.md) — Changing source invalidates only its dependent stages.
- [E14-T3 · Implement redaction and secret scanning](../../E14-Secrets-and-credentials/E14-Task-3-Implement-redaction-and-secret-scanning/E14-Task-3.md) — Logs and exported debug bundles omit canaries.
- [E17-T3 · Implement signature verification policy](../../E17-Registry-publishing-and-supply-chain/E17-Task-3-Implement-signature-verification-policy/E17-Task-3.md) — A signed fixture passes a configured trust policy.
- [E20-T3 · Implement metadata migration and rollback](../../E20-Crash-recovery-and-storage-maintenance/E20-Task-3-Implement-metadata-migration-and-rollback/E20-Task-3.md) — An old fixture upgrades without losing projects or volumes.
- [E21-T3 · Implement API concurrency and permissions](../../E21-Local-control-API-and-optional-dashboard/E21-Task-3-Implement-API-concurrency-and-permissions/E21-Task-3.md) — Simultaneous CLI/UI requests yield consistent state.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Test extraction traversal, descriptor leakage, namespace boundaries, signal races and credential redaction. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** The suite proves advertised protections on each supported backend.

**Boundary input and expected result:** Any confirmed escape blocks the corresponding support claim and release.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] The suite proves advertised protections on each supported backend.
- [ ] Any confirmed escape blocks the corresponding support claim and release.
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

- [E22-T2 · Conduct independent security review](../E22-Task-2-Conduct-independent-security-review/E22-Task-2.md)
- [E22-T4 · Implement archive and parser fuzz harness](../E22-Task-4-Implement-archive-and-parser-fuzz-harness/E22-Task-4.md)
- [E30-T1 · Qualify complete local journey](../../E30-Production-readiness-and-release-candidate/E30-Task-1-Qualify-complete-local-journey/E30-Task-1.md)
