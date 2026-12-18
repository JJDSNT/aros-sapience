# Architecture and component boundaries

Status: proposed reference architecture, not a stable ABI.

Inference owns model/session/request lifecycle and backend selection. Reuse ncnn, ONNX Runtime, GGML and other runtimes where qualified; do not duplicate their device scheduling. Remote model providers are optional. General compute infrastructure remains research, not a production commitment.

Agents owns agent identity, state, policy, context, memory, skills, delegation and agent lifecycle. Simple agents need no graph engine. A2A and AG-UI are optional adapters; local applications use native APIs. Agent Skills use SKILL.md with progressive loading, explicit compatibility and separate authorization. A2A Agent Card skills describe advertised capabilities, not installed instruction packages.

Flow owns explicit graph execution, typed data ports, control transitions, scheduling and optional durable checkpoints. Dataflow and control flow must have defined semantics; cycles require explicit bounds or cancellation. Agent nodes delegate to Agents, model nodes to Inference and tool nodes to MCP or native providers. Flow remains useful without AI. Flow Studio is a separate application initially in aros-flow, consuming public APIs only.

MCP owns protocol endpoints, transports and capability providers. It does not own model execution or agent policy. Native tools need not traverse MCP.

## Native AI Preferences (candidate)

A future native preferences editor may configure reusable voice and other AI capability profiles, guide explicitly consented enrollment and preview, and select existing providers/models without duplicating their runtimes or catalogs. See [AI Preferences proposal](ai-preferences.md). It is an optional application, not an additional core pillar or mandatory service; preserve native independent providers, KITTY preferences, and open persistence/packaging decisions. No change to Express priorities.

## Distributed execution

Each component may expose optional services and consume remote equivalents. AROS is both consumer and provider. RunPod is infrastructure: model endpoints belong to Inference adapters, ComfyUI jobs to Flow adapters. Remote agents use Agents; remote tools use MCP. No mandatory central broker or sapience.library.

Use native Exec tasks, ports and signals where appropriate. Network adapters must not block owner-task progress. Bulk media and tensors travel through explicit artifact or buffer contracts, not indiscriminately through control messages. Evaluate DLPack for compatible tensor interchange without mandating it in the ABI.

DNS-SD is optional discovery, not trust. Capability negotiation must describe supported modalities, limits, versions and cancellation semantics. Local, remote and hybrid execution are explicit policies, not transparent guarantees of equivalence.
