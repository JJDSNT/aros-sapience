# Windows ML architecture reference

Research only — 2026-12-12. No roadmap activation, ABI decision, dependency selection or implementation commitment.

## Evidence and scope
- [Public repository](https://github.com/microsoft/WindowsML): documentation, samples, apps and tools; not evidence that the complete runtime implementation is open source.
- [Runtime overview](https://learn.microsoft.com/windows/ai/new-windows-ml/runtime/overview) and [concepts](https://learn.microsoft.com/windows/ai/new-windows-ml/runtime/concepts): experimental native API. The repository's Runtime/backends.md explicitly documents GGUF llama.cpp pipeline stages as well as distinct Models-backed Task loading paths; Microsoft Learn descriptions may differ. Do not assume uniform backend capabilities.

## Comparison and opportunities
- Inference already has Model/Session/Request, typed tensors, capability discovery, explicit ownership, optional streaming, native asynchronous completion and backend-specific execution. Its architecture and M milestones already cover heterogeneous and distributed execution. Investigate execution-target identity separately from engine and location, explicit preferences, optional capabilities, and compatibility validation before execution. Do not require a generic compute subsystem or implicit remote fallback.
- Inference/Flow: investigate memory-domain identity, buffer ownership, mapping, synchronization, transfer boundaries and bounded shapes. Windows ML target-associated tensors and CPU access locks are useful contract references, not an AROS ABI proposal. Zero-copy requires evidence of compatible devices, layouts, lifetime and synchronization; retain copy fallback.
- Flow already defines typed graph/provider schemas, admission, cancellation and quiescence. Investigate preflight schema reflection, shape constraints, placement and reusable bindings. Keep neural operator graphs inside engines and application workflows in Flow; do not duplicate Flow in inference.
- Passarela already separates immutable artifacts, package manifests, remote endpoint identities and compatibility evidence. Consider derived/compiled artifact provenance, target and engine version, compilation options, invalidation and leases. Generation and validation remain backend responsibilities; storage/cataloging may be optional Passarela responsibilities. No automatic conversion.
- Sapience: investigate modular backend packaging and compatibility manifests (engine revision, ABI, architecture, dependencies and integrity), alongside existing release engineering. Windows ML shared runtime supports the rationale for native reusable libraries.
- E7 already covers optional HTTP serving; Windows ML Server is a comparative reference, not a new milestone. Keep HTTP outside inference.library.
- Task APIs and Task Studio are references for typed high-level operations and test applications, not grounds for a new library or a replacement for Flow Studio. Agents retain autonomy and policy responsibilities.

## Suggested research order
1. Compare execution-target and optional-capability contracts against heterogeneous-compute.md and existing SDK.
2. Audit actual AROS buffer/device mechanisms and backend interoperability; qualify bounded transfer and ownership examples before ABI changes.
3. Study public backend build tooling and version manifests; compare with pinned source and release recipes.
4. Compare Flow schema/preflight and Passarela derived-artifact contracts; use a concrete multimodal workload as evidence.
5. Revisit task and serving examples only against existing milestones.

## Limitations
This is a documentation-level comparison, not a runtime source audit or benchmark. Local inference commits reported on 2026-12-12 are not yet visible in the public branch. Preserve active voice delivery and existing priorities. Further research and owner review precede any roadmap or implementation changes.

## Follow-up: concrete public contracts (2026-12-12)

- [Execution target](https://github.com/microsoft/WindowsML/blob/main/docs/api-reference/IWinMLExecutionTarget.md) (blob 3787d2de098aa3c94bc4aa16e1a8fed8d81fbd3d): target creation and optional automatic placement, target-bound tensor factories and optional device interfaces. Our [heterogeneous coordination plan](https://github.com/JJDSNT/aros-inference/blob/main/docs/heterogeneous-compute.md) already covers target identity, strict/preferred policies, location, admission and effective placement. No new milestone needed; evaluate target-scoped capabilities under M3/M6/M10.
- [Backend tooling](https://github.com/microsoft/WindowsML/blob/main/Tools/llama/README.md) (blob 808f09cca1a65ca2a63a1b635b475b986737886b): exact core revision, backend API, runtime contract, architecture, imports, package signature and hashes are checked. AROS candidate manifest should additionally identify SDK/CRT/ABI, CPU ISA, dependencies and qualification profile. Static builds remain valid; dynamic modules require native loader, lifetime and expunge evidence. Map to M0/M5/M10 and Sapience release engineering; do not port the PowerShell tool or require plugins.
- [Compiler contract](https://github.com/microsoft/WindowsML/blob/main/docs/api-reference/IWinMLModelCompiler.md) (blob c8ee2694f925943f357831b51849b8e0e413fbce): distinguishes portable intermediate artifacts from device-targeted artifacts, optional compiler capability, shape specialization, output sink and external resources. For Passarela consider immutable derived manifests keyed by source identity, engine/compiler version, options, target and dependencies; compatibility is validated by inference, not inferred by catalog. Compile success does not prove execution success. Map to existing artifact lifecycle and compatibility work.
- [Tensor references](https://github.com/microsoft/WindowsML/blob/main/docs/Tensor/README.md) (blob db80ea868024a5089d01c6214589a878f91ca2c3): host binding and caller-bound storage are explicit contracts. Compare with AROS E1 caller-owned contiguous FP32 and E3 copied async buffers; retain those safe defaults. Research optional device-resident loans, explicit synchronization and copy fallback under ISSUE-0011/M8 and Flow provider contracts. No zero-copy claim before evidence.
- [Backend formats](https://github.com/microsoft/WindowsML/blob/main/docs/Runtime/backends.md): documents mixed ORT speech and llama.cpp language pipelines and split language topology. Keep application composition in Flow, backend/model-internal composition in inference/engines. Do not assume all graph stages or tensor representations are interchangeable.

Suggested acceptance experiments, not authorized implementation: reject incompatible module manifests before loading; compare copied vs borrowed buffers with cancellation and delayed quiescence; verify derived artifact invalidation after target/compiler changes; demonstrate typed STT/LLM/TTS composition without requiring HTTP or agents. Record actual memory, transfer bytes, latency and correctness against existing baselines.
