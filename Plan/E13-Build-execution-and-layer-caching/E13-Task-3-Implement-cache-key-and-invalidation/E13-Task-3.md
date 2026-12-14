# E13-T3 · Implement cache key and invalidation

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E13 · Build execution and layer caching](../E13.md)

**Phase:** Local implementation and qualification · **Ownership:** `crates/build-exec` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Hash base, instruction, context, args, platform and relevant policy; support bounded concurrent cache writes.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T2 · Establish portable build and test tooling](../../E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md) — A fresh unprivileged checkout builds and tests without Docker or a GPU.
- [E24-T1 · Define distribution-free bundle manifest](../../E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md) — A static hello binary bundle contains one executable and a manifest; verify exact digest and no OS tree.
- [E25-T4 · Define capability requirement expression](../../E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md) — A workload requesting network isolation and read-only root matches only qualified backend.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E13-T2 · Implement deterministic layer generation](../E13-Task-2-Implement-deterministic-layer-generation/E13-Task-2.md) — Repeated deterministic fixture builds yield identical layer digests.
- [E27-T7 · Implement RUN and build mount semantics](../../E27-OCI-and-build-conformance-expansion/E27-Task-7-Implement-RUN-and-build-mount-semantics/E27-Task-7.md) — Trusted build runs compiler and emits only declared outputs.
- [E27-T10 · Implement cache input canonicalization](../../E27-OCI-and-build-conformance-expansion/E27-Task-10-Implement-cache-input-canonicalization/E27-Task-10.md) — Identical inputs reuse result; changed file invalidates dependent stages only.
- [E27-T11 · Implement concurrent build lease management](../../E27-OCI-and-build-conformance-expansion/E27-Task-11-Implement-concurrent-build-lease-management/E27-Task-11.md) — Two builds share a verified cached artifact without blocking independent steps.
- [E27-T12 · Implement reproducible output normalization](../../E27-OCI-and-build-conformance-expansion/E27-Task-12-Implement-reproducible-output-normalization/E27-Task-12.md) — Two clean builds of deterministic fixture produce same bundle digest.
- [E27-T13 · Build OCI-to-minimal-bundle analyzer](../../E27-OCI-and-build-conformance-expansion/E27-Task-13-Build-OCI-to-minimal-bundle-analyzer/E27-Task-13.md) — A known fixture can be converted to a minimal bundle with explicit manifest and observed equivalence.
- [E13-T4 · Implement native bundle build pipeline](../E13-Task-4-Implement-native-bundle-build-pipeline/E13-Task-4.md) — Build static fixture and dynamic fixture into minimal native bundles.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Hash base, instruction, context, args, platform and relevant policy; support bounded concurrent cache writes. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Changing source invalidates only its dependent stages.

**Boundary input and expected result:** Secret material never appears in cache keys, logs or exported layers.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Changing source invalidates only its dependent stages.
- [ ] Secret material never appears in cache keys, logs or exported layers.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E27-T7 · Implement RUN and build mount semantics](../../E27-OCI-and-build-conformance-expansion/E27-Task-7-Implement-RUN-and-build-mount-semantics/E27-Task-7.md)
- [E27-T10 · Implement cache input canonicalization](../../E27-OCI-and-build-conformance-expansion/E27-Task-10-Implement-cache-input-canonicalization/E27-Task-10.md)
- [E27-T11 · Implement concurrent build lease management](../../E27-OCI-and-build-conformance-expansion/E27-Task-11-Implement-concurrent-build-lease-management/E27-Task-11.md)
- [E27-T12 · Implement reproducible output normalization](../../E27-OCI-and-build-conformance-expansion/E27-Task-12-Implement-reproducible-output-normalization/E27-Task-12.md)
- [E27-T13 · Build OCI-to-minimal-bundle analyzer](../../E27-OCI-and-build-conformance-expansion/E27-Task-13-Build-OCI-to-minimal-bundle-analyzer/E27-Task-13.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E17-T1 · Implement push and manifest publication](../../E17-Registry-publishing-and-supply-chain/E17-Task-1-Implement-push-and-manifest-publication/E17-Task-1.md)
- [E18-T1 · Build representative image compatibility suite](../../E18-Cross-platform-and-compatibility/E18-Task-1-Build-representative-image-compatibility-suite/E18-Task-1.md)
- [E19-T1 · Build repeatable baseline harness](../../E19-Performance-and-capacity/E19-Task-1-Build-repeatable-baseline-harness/E19-Task-1.md)
- [E22-T1 · Create adversarial runtime fixtures](../../E22-Security-qualification/E22-Task-1-Create-adversarial-runtime-fixtures/E22-Task-1.md)
- [E30-T1 · Qualify complete local journey](../../E30-Production-readiness-and-release-candidate/E30-Task-1-Qualify-complete-local-journey/E30-Task-1.md)
