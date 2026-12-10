# Release engineering (proposed)

Sapience is the integration and distribution authority, not a monorepo or mandatory runtime. Each component owns its source, CI, version and release artifacts. Use current repository names until approved migrations: aros-inference, aros-agents, aros-flow, aros-mcp; aros-nodegraph is optional.

A suite release manifest pins component repository, version/tag, commit, artifact identifier, SHA-256, target architecture/ABI, dependencies and profile. Never resolve latest in stable builds. Prefer independently published artifacts; where unavailable, build from pinned source and toolchain with recorded provenance. Do not claim reproducibility until independently tested.

Proposed GitHub Actions workflows: integration.yml (cross-component tests), compatibility.yml (matrix validation), nightly.yml (candidate snapshots), package.yml (assemble per target/profile), release.yml (approved publication). Component releases may trigger candidate integration via authenticated dispatch or scheduled polling; neither automatically promotes stable. Use least privilege, pinned action revisions, isolated untrusted builds and explicit release approval. Keep secrets out of artifacts and logs.

Sequence: resolve manifest; verify artifacts and provenance; validate dependencies and ABI; run integration gates; assemble packages; generate checksums, SBOM and release notes; publish immutable versioned artifacts. Investigate signing/attestation and reproducible builds before production. Stable is approved and pinned; nightly is clearly labeled experimental and records exact inputs. Retain previous manifests and packages for rollback. Fail closed on missing or incompatible required artifacts. No workflows implemented yet.
