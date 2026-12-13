# Tensor memory interoperability — exploratory research

2026-12-12. No roadmap activation, ABI change, dependency selection or implementation authorization.

## Source evidence
- [ggml pinned header](https://github.com/ggml-org/llama.cpp/blob/a7a98e0fffed794396b3fbad4dcdbbc184963645/ggml/include/ggml-backend.h), blob ab297e0c6f69fd4fb84baa1aee421067e939c511: device buffer types, host pointer import capability, alignment, allocation size, backend/event synchronization and engine scheduler. Do not duplicate internal scheduling or assume every device supports host pointer import.
- [ORT 1.20.1 C API](https://github.com/microsoft/onnxruntime/blob/v1.20.1/include/onnxruntime/core/session/onnxruntime_c_api.h), blob bde27df94ed1c255e0e524c19210312cb8cfe009: CreateTensorWithDataAsOrtValue, BindInput/Output/OutputToDevice and SynchronizeBoundInputs/Outputs. [I/O binding](https://onnxruntime.ai/docs/performance/tune-performance/iobinding.html) explains device residency and dynamic output allocation. Provider-specific support and reduced AROS build exports require verification.
- [ncnn 20250503 allocator](https://github.com/Tencent/ncnn/blob/20250503/src/allocator.h), blob e3e987ed45aea952b13cf503fd053b4aa7a5d3ce: Vulkan buffer/image allocation, staging, flush/invalidate; external cross-engine import not established.
- [Windows ML host bindings](https://github.com/microsoft/WindowsML/blob/main/docs/api-reference/IWinMLStageHostBuffers.md), blob 71a433aa2c411f9f3155b11e2caba8a18bd3c05b: caller-owned buffer lifetime and optional keep-alive object; final release may occur on another thread.
- [DLPack C header](https://github.com/dmlc/dlpack/blob/main/include/dlpack/dlpack.h) and [exchange semantics](https://github.com/dmlc/dlpack/blob/main/docs/source/python_spec.rst): typed strided views, managed lifetime/deleter, copy/read-only flags and synchronization negotiation. Reference only; pin version before adoption. No universal support for opaque Vulkan resources, packed backend layouts or remote memory.

## Candidate contract boundaries
Inference owns model-facing validation, optional buffer import/export and effective placement reporting. Engines own allocators, transfers and internal scheduling. Flow owns graph-level data lifetime, fan-out, backpressure and provider compatibility; it remains independent of inference and supports non-tensor data (PCM, text, images, artifacts). A shared native buffer contract is a research option, not a new mandatory library. Passarela owns persistent model artifacts, not transient tensors.

Distinguish descriptor from storage and lease: dtype, shape, strides, byte offset, checked size/alignment; memory domain and verified device/context identity; access rights, owner and release mechanism; readiness and completion synchronization. Do not dereference opaque device handles as CPU pointers. Never free until all consumers and device operations quiesce; pin producer module until release callback completes. Avoid arbitrary callbacks under scheduler locks. Read-only views do not make other aliases immutable. Preserve copy fallback and explicit no-copy-required failure. Remote references are not local pointers; require explicit transfer and egress policy.

## Staged evidence proposal
1. CPU-only bounded synchronous loan between compatible providers, with copy baseline; test alignment, overflow, aliasing, dynamic shape and unsupported layout.
2. Optional async loans: cancellation, delayed completion, fan-out, owner close, module expunge and allocation failure. Existing copied async path remains safe default.
3. Native Vulkan feasibility under existing M2/ISSUE-0001/0004: verify actual driver, memory types, queue ownership, synchronization, flush/invalidate and supported external-memory mechanisms. Hosted host-side results are separate. No GPU zero-copy claim.
4. Same-device cross-engine import only when both engines expose compatible storage/context/layout and synchronization. Otherwise explicit copy/conversion. Measure transferred bytes, peak memory, allocations, latency and numerical correctness; no arbitrary performance threshold.
5. Optional DLPack adapter PoC only if a real consumer warrants it; preserve native ABI and version/width/endian checks.

Map to inference ISSUE-0011/M3/M5/M6/M8/M10 and Flow provider/graph contracts. No new milestone. Active voice delivery unchanged. Header presence is not evidence of compiled exports, working native drivers or qualified interop. No code executed or hardware tested in this research.
