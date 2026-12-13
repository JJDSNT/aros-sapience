# Windows ML architecture reference

Research only — 2026-12-12. No roadmap activation, ABI decision, dependency selection or implementation commitment.

## Evidence and scope
- [Public repository](https://github.com/microsoft/WindowsML): documentation, samples, apps and tools; not evidence that the complete runtime implementation is open source.
- [Runtime overview](https://learn.microsoft.com/windows/ai/new-windows-ml/runtime/overview) and [concepts](https://learn.microsoft.com/windows/ai/new-windows-ml/runtime/concepts): experimental native API. ONNX/ORT and CGC pipeline paths differ from GGUF/SafeTensors Task paths. Do not assume uniform backend capabilities.

## Comparison and opportunities
- Inference already has Model/Session/Request, typed tensors, capability discovery, explicit ownership, optional streaming, native asynchronous completion and backend-specific execution. Its architecture and M milestones already cover heterogeneous and distributed execution. Investigate execution-target identity separately from engine and location, explicit preferences, optional capabilities, and compatibility validation before execution. Do not require a generic compute subsystem or implicit remote fallback.
- Inference/Flow: investigate memory-domain identity, buffer ownership, mapping, synchronization, transfer boundaries and bounded shapes. Windows ML target-associated tensors and CPU access locks are useful contract references, not an AROS ABI proposal. Zero-copy requires evidence of compatible devices, layouts, lifetime and synchronization; retain copy fallback.
- Flow already defines typed graph/provider schemas, admission, cancellation and quiescence. Investigate preflight schema reflection, shape constraints, placement and reusable bindings. Keep neural operator graphs inside engines and application workflows in Flow; do not duplicate Flow in inference.
- ModelHub already separates immutable artifacts, package manifests, remote endpoint identities and compatibility evidence. Consider derived/compiled artifact provenance, target and engine version, compilation options, invalidation and leases. Generation and validation remain backend responsibilities; storage/cataloging may be optional ModelHub responsibilities. No automatic conversion.
- Sapience: investigate modular backend packaging and compatibility manifests (engine revision, ABI, architecture, dependencies and integrity), alongside existing release engineering. Windows ML shared runtime supports the rationale for native reusable libraries.
- E7 already covers optional HTTP serving; Windows ML Server is a comparative reference, not a new milestone. Keep HTTP outside inference.library.
- Task APIs and Task Studio are references for typed high-level operations and test applications, not grounds for a new library or a replacement for Flow Studio. Agents retain autonomy and policy responsibilities.

## Suggested research order
1. Compare execution-target and optional-capability contracts against heterogeneous-compute.md and existing SDK.
2. Audit actual AROS buffer/device mechanisms and backend interoperability; qualify bounded transfer and ownership examples before ABI changes.
3. Study public backend build tooling and version manifests; compare with pinned source and release recipes.
4. Compare Flow schema/preflight and ModelHub derived-artifact contracts; use a concrete multimodal workload as evidence.
5. Revisit task and serving examples only against existing milestones.

## Limitations
This is a documentation-level comparison, not a runtime source audit or benchmark. Local inference commits reported on 2026-12-12 are not yet visible in the public branch. Preserve active voice delivery and existing priorities. Further research and owner review precede any roadmap or implementation changes.
