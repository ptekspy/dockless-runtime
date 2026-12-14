# E12-T3 · Resolve build graph and stage artifacts

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E12 · Build recipe parsing and planning](../E12.md)

**Phase:** Local implementation and qualification · **Ownership:** `crates/build` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Model stage references, pinned bases, dependency edges and reproducible metadata.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T2 · Establish portable build and test tooling](../../E1-Reproducible-workspace-and-support-contract/E1-Task-2-Establish-portable-build-and-test-tooling/E1-Task-2.md) — A fresh unprivileged checkout builds and tests without Docker or a GPU.
- [E24-T1 · Define distribution-free bundle manifest](../../E24-Minimal-application-bundles-and-ABI/E24-Task-1-Define-distribution-free-bundle-manifest/E24-Task-1.md) — A static hello binary bundle contains one executable and a manifest; verify exact digest and no OS tree.
- [E25-T4 · Define capability requirement expression](../../E25-Restricted-VM-execution-modes/E25-Task-4-Define-capability-requirement-expression/E25-Task-4.md) — A workload requesting network isolation and read-only root matches only qualified backend.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E12-T2 · Implement build context filtering](../E12-Task-2-Implement-build-context-filtering/E12-Task-2.md) — Ignored secrets and dependencies are absent from the context hash and archive.
- [E27-T5 · Qualify Dockerfile parser directives and quoting](../../E27-OCI-and-build-conformance-expansion/E27-Task-5-Qualify-Dockerfile-parser-directives-and-quoting/E27-Task-5.md) — Golden parse tree for multistage Dockerfile matches expected stages.
- [E27-T6 · Implement COPY and ADD supported semantics](../../E27-OCI-and-build-conformance-expansion/E27-Task-6-Implement-COPY-and-ADD-supported-semantics/E27-Task-6.md) — COPY preserves intended relative tree and deterministic digest.
- [E27-T8 · Implement multi-stage copy and target selection](../../E27-OCI-and-build-conformance-expansion/E27-Task-8-Implement-multi-stage-copy-and-target-selection/E27-Task-8.md) — Final stage receives compiled artifact without build toolchain.
- [E27-T9 · Implement build context ignore rules](../../E27-OCI-and-build-conformance-expansion/E27-Task-9-Implement-build-context-ignore-rules/E27-Task-9.md) — Ignored secrets and node_modules do not enter context.
- [E12-T4 · Implement minimal-bundle recipe parser](../E12-Task-4-Implement-minimal-bundle-recipe-parser/E12-Task-4.md) — Application recipe emits manifest with no distribution base requirement.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Model stage references, pinned bases, dependency edges and reproducible metadata. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** A builder stage can copy an artifact into a distinct final image.

**Boundary input and expected result:** Cycles and missing stages fail before execution.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] A builder stage can copy an artifact into a distinct final image.
- [ ] Cycles and missing stages fail before execution.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E27-T5 · Qualify Dockerfile parser directives and quoting](../../E27-OCI-and-build-conformance-expansion/E27-Task-5-Qualify-Dockerfile-parser-directives-and-quoting/E27-Task-5.md)
- [E27-T6 · Implement COPY and ADD supported semantics](../../E27-OCI-and-build-conformance-expansion/E27-Task-6-Implement-COPY-and-ADD-supported-semantics/E27-Task-6.md)
- [E27-T8 · Implement multi-stage copy and target selection](../../E27-OCI-and-build-conformance-expansion/E27-Task-8-Implement-multi-stage-copy-and-target-selection/E27-Task-8.md)
- [E27-T9 · Implement build context ignore rules](../../E27-OCI-and-build-conformance-expansion/E27-Task-9-Implement-build-context-ignore-rules/E27-Task-9.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E13-T1 · Implement isolated build steps](../../E13-Build-execution-and-layer-caching/E13-Task-1-Implement-isolated-build-steps/E13-Task-1.md)
- [E30-T1 · Qualify complete local journey](../../E30-Production-readiness-and-release-candidate/E30-Task-1-Qualify-complete-local-journey/E30-Task-1.md)
