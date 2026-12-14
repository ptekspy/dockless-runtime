# Security policy

This is a planning-stage open-source project. Do not publish credentials, private data or exploitable sensitive evidence in public issues. Use the repository's private vulnerability reporting facility if enabled; otherwise contact the maintainer privately before disclosure. Enable and document a supported security contact before release.

Full OCI compatibility is a tested support matrix, not a promise to run every image. Where namespaces are blocked, offer a separately labelled trusted-only process mode or refuse; never bypass host policy or claim isolation without evidence.

Only tested capabilities may be advertised. Critical/high security findings and material data-loss risks block release. Use synthetic fixtures and authorized systems only.

## Revised architecture constraints

The term OS-free means no bundled OS distribution or base image, not kernel-free execution. A static binary may need only itself and assets; dynamic binaries need an approved loader/runtime library closure. A trusted process is not a sandbox. Never silently weaken a requested guarantee.
