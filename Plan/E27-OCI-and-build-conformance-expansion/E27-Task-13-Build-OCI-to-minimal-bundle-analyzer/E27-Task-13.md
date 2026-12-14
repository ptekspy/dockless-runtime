# E27-T13 · Build OCI-to-minimal-bundle analyzer

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E27 · OCI and build conformance expansion](../E27.md)

**Phase:** Local implementation and qualification · **Ownership:** `crates/image,crates/build,tests/conformance` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Identify executable entrypoints and runtime file closure with static inspection plus explicitly trusted trace fixtures; report uncertain paths.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E27-T3 · Verify tar whiteout and opaque directory semantics](../E27-Task-3-Verify-tar-whiteout-and-opaque-directory-semantics/E27-Task-3.md) — Deleted lower files and opaque children disappear exactly as specified.
- [E27-T4 · Verify filesystem ownership and UID/GID mapping](../E27-Task-4-Verify-filesystem-ownership-and-UID-GID-mapping/E27-Task-4.md) — A mapped non-root app observes expected permissions.
- [E27-T6 · Implement COPY and ADD supported semantics](../E27-Task-6-Implement-COPY-and-ADD-supported-semantics/E27-Task-6.md) — COPY preserves intended relative tree and deterministic digest.
- [E27-T8 · Implement multi-stage copy and target selection](../E27-Task-8-Implement-multi-stage-copy-and-target-selection/E27-Task-8.md) — Final stage receives compiled artifact without build toolchain.
- [E1-T2 · Establish portable build and test tooling](../../E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md) — A fresh unprivileged checkout builds and tests without Docker or a GPU.
- [E24-T1 · Define distribution-free bundle manifest](../../E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md) — A static hello binary bundle contains one executable and a manifest; verify exact digest and no OS tree.
- [E25-T4 · Define capability requirement expression](../../E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md) — A workload requesting network isolation and read-only root matches only qualified backend.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E3-T1 · Parse OCI descriptors and indexes](../../E3-OCI-manifests-and-image-resolution/E3-Task-1-Parse-OCI-descriptors-and-indexes/E3-Task-1.md) — A multi-platform fixture selects the exact requested Linux architecture and digest.
- [E5-T1 · Implement safe tar extraction](../../E5-Layer-extraction-and-root-filesystem/E5-Task-1-Implement-safe-tar-extraction/E5-Task-1.md) — A layered fixture recreates expected tree and deletion semantics.
- [E12-T1 · Parse a defined Dockerfile subset](../../E12-Build-recipe-parsing-and-planning/E12-Task-1-Parse-a-defined-Dockerfile-subset/E12-Task-1.md) — Supported Dockerfile and independent native recipe each compile to explicit graph.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Identify executable entrypoints and runtime file closure with static inspection plus explicitly trusted trace fixtures; report uncertain paths. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** A known fixture can be converted to a minimal bundle with explicit manifest and observed equivalence.

**Boundary input and expected result:** Opaque entrypoint or dynamic unbounded file access cannot be advertised as automatically portable.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] A known fixture can be converted to a minimal bundle with explicit manifest and observed equivalence.
- [ ] Opaque entrypoint or dynamic unbounded file access cannot be advertised as automatically portable.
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

- [E13-T3 · Implement cache key and invalidation](../../E13-Build-execution-and-layer-caching/E13-Task-3-Implement-cache-key-and-invalidation/E13-Task-3.md)
- [E27-T14 · Qualify full application compatibility corpus](../E27-Task-14-Qualify-full-application-compatibility-corpus/E27-Task-14.md)
- [E30-T1 · Qualify complete local journey](../../E30-Production-readiness-and-release-candidate/E30-Task-1-Qualify-complete-local-journey/E30-Task-1.md)
