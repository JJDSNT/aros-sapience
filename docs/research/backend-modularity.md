# Backend modularity — exploratory research

2026-12-12. Research only; no new milestone, dependency, ABI or implementation authorization.

## Separate layers
Inference engine adapters (ncnn, SNN, llama.cpp, ORT) differ from engine-internal device backends (ggml Vulkan/RPC, ORT execution providers). Preserve engine scheduling, provider registration and allocation. Static profiles remain valid; optional native engine modules and upstream accelerator plugins are independent research choices.

## Pinned evidence
- [ggml registry API](https://github.com/ggml-org/llama.cpp/blob/a7a98e0fffed794396b3fbad4dcdbbc184963645/ggml/include/ggml-backend.h) and [registry implementation](https://github.com/ggml-org/llama.cpp/blob/a7a98e0fffed794396b3fbad4dcdbbc184963645/ggml/src/ggml-backend-reg.cpp), blob 7002cb07e001526d76e9e9f1b2a191cfffd0b87b: load/unload, discovery, score and init symbols, backend API version validation; Windows LoadLibrary and POSIX dlopen paths. Version check follows loading and initialization; not a security boundary.
- [ORT 1.20.1 provider bridge](https://github.com/microsoft/onnxruntime/blob/v1.20.1/onnxruntime/core/session/provider_bridge_ort.cc), blob 2c4bffa4fb79fb8cd39e20c58d063b361d23713a: shared provider host bridge, runtime-path lookup, GetProvider, initialization and shutdown. This is not a universal third-party plugin ABI; custom operators are distinct. Minimal build flags constrain availability.
- [AROS ORT port](https://github.com/JJDSNT/aros-inference/blob/main/ports/onnxruntime/README.md), blob a73ba4acc9ef1ac0d23f609ab51ba4c9c487cf02: static CPU, Basic minimal, POSIX shared-object loading unsupported. Current [build profiles](https://github.com/JJDSNT/aros-inference/blob/main/docs/build.md) remain valid.
- [AROS OpenLibrary](https://github.com/aros-development-team/AROS/blob/master/rom/exec/openlibrary.c) and [CloseLibrary](https://github.com/aros-development-team/AROS/blob/master/rom/exec/closelibrary.c): native library vectors and minimum version checks, DOS-assisted disk loading; not equivalent to arbitrary ELF symbol lookup. Source inspected on default branch, not pinned SDK. [E3 contract](https://github.com/JJDSNT/aros-inference/blob/main/docs/e3-experimental.md) already pins module references through worker quiescence.
- [Windows ML backend packaging](https://github.com/microsoft/WindowsML/tree/main/Tools/llama): exact core and backend version matching, dependency and integrity verification.

## Candidate approaches
A: retain static engines and enable engine-native static accelerators first. B: optional native disk-loadable engine adapter using versioned C vectors/function table and explicit ownership, keeping C++ runtime objects internal. C: adapt upstream plugin loader only if native loader and symbol/relocation/CRT behavior can be qualified; no mandatory POSIX emulation or generic loader. Compare B and C separately; no selection yet. Native OpenLibrary minimum version is not sufficient to establish exact ABI compatibility.

Manifest candidates: engine revision, patch set, adapter ABI, upstream backend API, SDK/CRT/toolchain, architecture/endian/pointer width/ISA, build flags/operator profile, dependency versions, hashes, license and qualification evidence. Verify trusted provenance and manifest before executing module code; hash alone is not authenticity. Explicit trusted paths; no automatic discovery from arbitrary working directories. No implicit remote fallback.

Lifecycle: validate, open, register, admit, stop admission, drain/cancel, quiesce, release buffers/models/sessions/requests and callbacks, unregister, close. Keep module resident when safe quiescence cannot be proved. No waits in Exec close/expunge hooks. Do not assume C++ exceptions, RTTI, allocators or TLS can cross module boundaries. Test mismatched ABI, duplicate registration, missing dependencies, partial initialization, repeated opens, live handles, delayed cancellation, device loss and safe expunge. Compare footprint and latency against static baseline.

## Placement
Inference M0/M5/M6/M8/M10 and Sapience release engineering. Passarela catalogs model artifacts, not executable backend installation by default. No new library or roadmap changes. Active voice delivery unchanged. No native plugin build, loader audit at pinned SDK, or hardware qualification performed.
