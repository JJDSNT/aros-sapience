# Scope backlog

All IDs are coordination records, not GitHub issues or implementation authorization. Status: proposed/pending unless existing component evidence establishes a narrower implemented subset. Existing roadmaps take precedence.

| ID | Owner | Scope |
|---|---|---|
| S01 | Foundation | Audit current APIs, ABI, SDK and acceptance evidence; reconcile D4/E5; preserve existing roadmaps. |
| S02 | Foundation | Retain Inference/Agents repository and library names; naming decision settled, no migration required. |
| S03 | Inference | Qualify independent ncnn, GGML, ONNX Runtime and other backends; CPU/GPU/NPU and virtual accelerators; tensor ownership and optional DLPack. |
| S04 | Inference | Preserve voice VO0–VO13 and E6 modalities: text, vision, speech, audio, music, video and multimodal; no new authorization. |
| S05 | Inference | Optional local/remote model services: OpenAI, Ollama, Anthropic, Gemini, vLLM and RunPod; client/server subsets, streaming and catalog. |
| S06 | Agents | Native agent lifecycle, context, memory, learning, composition, supervision and policy; preserve existing research. |
| S07 | Agents | Agent Skills SKILL.md discovery, progressive loading, compatibility, permissions and optional SKILLS: assign. |
| S08 | Agents | A2A client/server, Agent Cards, tasks, artifacts, polling, streaming, push and delegation; distinguish advertised skills. |
| S09 | Agents | AG-UI adapter and native event mapping; independent A2UI renderer with allowlisted components and transport adapters. |
| S10 | Flow | Specify typed data/control graphs, conditions, loops, parallelism, events, subgraphs, cancellation and bounded native executor. |
| S11 | Flow | Durable checkpoints, recovery, timers, retries, idempotency, human approval and remote job reconciliation. |
| S12 | Flow | Evaluate Open Workflow serialization, LangGraph state/control and Temporal durability; remote LangGraph adapter where justified. |
| S13 | Flow | ComfyUI remote execution, node discovery, import/mapping, progress, artifacts, RunPod and bounded AROS-side compatible server; reconcile E7g/h. |
| S14 | Flow | Flow Studio native editor in studio/ initially, public API only; remote graph editing and hybrid execution; evaluate later split. |
| S15 | MCP | Preserve native client/server, providers, resources, prompts, discovery and existing backlog; evaluate native OpenCode integration after contract evidence. |
| S16 | Integration | ARDA, CAMD, ARexx, Pestinha and Cine Toaster as concrete consumers/providers; native integration without mandatory MCP. |
| S17 | Cross-cutting | Local/remote/hybrid client/server services, capability negotiation, DNS-SD, optional daemons and no central broker. |
| S18 | Cross-cutting | Security profiles, TLS/entropy, gateway, authentication, authorization, credentials, trust boundaries and skill/script permissions. |
| S19 | Cross-cutting | Async ownership, cancellation, quiescence, quotas, backpressure, monotonic deadlines, artifacts and bulk media/tensor transfer. |
| S20 | Cross-cutting | W3C Trace Context and optional OpenTelemetry export; privacy and resource accounting. |
| S21 | Cross-cutting | Qualify m68k, i386, x86-64 and ARM profiles; bounded memory and optional dependencies; no equal capability promise. |
| S22 | Ecosystem | Future aros-skills catalog: AROS development/system, ARexx, CAMD, ARDA, ComfyUI, RunPod and Cine Toaster; independent packages. |

Before implementation, define acceptance tests, dependencies, platform profile and explicit exclusions. Preserve deferred items rather than silently deleting them.

## Suite distribution extension

| ID | Owner | Scope |
|---|---|---|
| S23 | Integration | Independent component releases, pinned manifest, artifact provenance, nightly/stable CI/CD, SBOM and approval. |
| S24 | Distribution | Profile packages, SDK aggregation, installation, upgrades and rollback; optional NodeGraph. |
| S25 | Qualification | Version/API/ABI/architecture matrix, integrated acceptance tests and evidence-based release gates. |

See release-engineering.md, distribution.md, compatibility.md and integration-testing.md. All proposed, not implementation authorization.

## Shared HTTP infrastructure research

| ID | Owner | Scope |
|---|---|---|
| S26 | Sapience (cross-cutting) | Evaluate an optional native http.library for reusable HTTP client/server and incremental HTTP/SSE transport across Inference, Agents, Flow and MCP. Audit existing AROS HTTP implementations and MCP transport first; evaluate reuse, TLS integration, bounded buffering, backpressure, cancellation, connection lifecycle and platform costs. Keep protocol semantics outside the transport library. |

The owner selected http.library on 2026-12-13 as the next Sapience engineering objective after Agents Express (SE2), hosted initially in aros-sapience. This establishes ownership and sequencing, not approval of a specific ABI or implementation start. Audit and reuse findings must inform the implementation proposal; no separate repository is planned initially. Prefer existing maintained infrastructure where adequate. Native APIs must remain independent of HTTP. Coordinate with existing WebSocket and shared TLS research; do not make HTTP a mandatory Sapience dependency.
