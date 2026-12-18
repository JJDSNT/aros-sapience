# Sapience for AROS

**Native distributed intelligence and automation infrastructure.**

Think. Decide. Execute. Connect.

Sapience is a proposed modular suite of native AROS libraries and optional services. It brings inference, agent computing, workflow execution, protocol interoperability, model management and research into workload economics together without requiring a monolithic runtime or a particular model, cloud or accelerator.

| Pillar or complementary component | Project | Responsibility |
|---|---|---|
| Inference | [aros-inference](https://github.com/JJDSNT/aros-inference) | Model execution, local and remote inference |
| Agents | [aros-agents](https://github.com/JJDSNT/aros-agents) | Agent lifecycle, autonomy, skills and delegation |
| Flow | [aros-flow](https://github.com/JJDSNT/aros-flow) | Typed graphs, workflows and durable execution |
| MCP | [aros-mcp](https://github.com/JJDSNT/aros-mcp) | Tool and resource interoperability |
| Passarela | [aros-modelhub](https://github.com/JJDSNT/aros-modelhub) | Model catalog, acquisition, artifact lifecycle and planned execution offer discovery |
| FinOps (research) | [aros-finops](https://github.com/JJDSNT/aros-finops) | Proposed economic metering, pricing, budget governance and workload cost optimization |

Inference and Agents are the adopted pillar names, aligned with aros-inference and aros-agents; existing inference.library and agents.library names and experimental ABIs remain unchanged. Flow is a new project, not an implemented runtime. This repository is an architectural reference, not a required runtime dependency.

## Intelligent automatic routing (proposed)

Sapience is exploring a **native, heterogeneous, cost- and policy-aware
inference routing architecture**, not merely an OpenAI-compatible proxy
to one model. Applications, agents and workflows may describe a requested
model or capability and the desired execution constraints. Inference
would discover compatible candidates and select an eligible execution target
across local CPU/GPU backends, another AROS or hosted inference service, and
authorized commercial or self-hosted remote providers (e.g. RunPod or
Ollama). Multiple models and multiple offers for the same model can coexist.
Remote inference is optional; discoverability does not imply availability,
quality equivalence or permission to transmit data or incur charges.

```mermaid
flowchart TD
    A["Native applications / Agents / Flow"] -->|"Task + requirements + authorized scope"| I["Inference: scheduler and autorouting"]
    I <-->|"Model identity, placements, execution offers and leases"| P["Passarela: model catalog"]
    I <-->|"Quotes, budget reservations, usage and settlement"| F["FinOps: economic governance"]
    I -->|"Select eligible target"| L["Local CPU / GPU"]
    I -->|"Authorized remote execution"| R["Remote providers / self-hosted services"]
    A <-->|"Direct project/activity budget, delegation, outcome attribution"| F
    P <-->|"Offer references and lifecycle recommendations"| F
```

Agents and Flow can consult the economic authority directly, independently
of Inference, for goal/workflow budget availability, scoped reservations,
delegation and reporting. Financial context follows authorized downstream
operations without double-reserving the same exposure. Projects and
activities are the primary work-cost objects; optional BU/cost center and
application-defined deliverables are orthogonal attribution dimensions.

1. **Discover:** Passarela resolves models, local artifacts and available
   execution-offer references, or the caller supplies explicit candidates.
2. **Evaluate:** Inference qualifies modality, model/backend compatibility,
   live readiness, memory, load, queue, quality evidence, latency/SLO and
   explicit locality/egress policies. Presence in a catalog is not runtime
   admission.
3. **Optimize and authorize:** FinOps is the proposed economic capability
   providing price references, cost estimates, scoped budget controls and
   reservations where applicable. Inference compares eligible targets using
   user objectives, including cost per useful outcome, not simply cheapest
   token price. Runtime and financial admission are distinct.
4. **Schedule and execute:** Inference dispatches work to an eligible local
   or authorized remote service. Backend-specific kernel/graph execution
   remains backend-owned. Remote provisioning is separate and requires its
   own permission; streaming is supported only where the selected contract
   is qualified.
5. **Observe and improve:** record effective execution, usage, retries,
   cancellation, quality/outcome and charge evidence. FinOps reconciles
   costs and can recommend local acquisition, retention or alternative
   offers to Passarela, without authorizing artifact deletion or purchases.

**Native independence and failure boundaries.** Direct local model loading
via `MODELS:` or explicit paths remains independent of Passarela and FinOps.
An explicitly configured remote endpoint can also bypass catalog discovery
subject to authorization and applicable budget policy. Catalog-backed
selection may justify a feature-scoped optional `OpenLibrary()` of
`passarela.library`; this remains a candidate subject to Inference ADR
review and native tests. If opening fails, the dependent feature must return
a clear error without breaking independent Inference operations, hanging
or silently switching to paid execution. Avoid circular startup, reference
and call dependencies: catalog-only queries do not invoke Inference, and
Passarela's separate compatibility assessment must not reenter catalog-driven
routing. No mandatory central broker or new HTTP dependency is implied by
the diagram. If a required budget authority is unavailable, strict paid
admission fails safely.

This is a **research direction, not a delivered feature**, frozen ABI or
change to existing delivery sequencing. FinOps packaging and persistence,
optional dependency mechanics, routing policy and provider integration still
require design and qualification. The Inference Server may expose authorized
routing functionality, but native applications can use equivalent native
contracts without HTTP; vendor API compatibility does not define the
underlying multi-modal architecture.

Technical context: [Inference routing research](https://github.com/JJDSNT/aros-inference/blob/main/docs/inference-routing-research.md),
[Passarela economic catalog](https://github.com/JJDSNT/aros-modelhub/blob/main/docs/research/finops-model-catalog.md),
and [AROS FinOps research roadmap](https://github.com/JJDSNT/aros-finops/blob/main/docs/research-roadmap.md).
See the [proposed FinOps Express](https://github.com/JJDSNT/aros-finops/blob/main/docs/express-roadmap.md)
and [Cine Toaster reference case](https://github.com/JJDSNT/aros-finops/blob/main/docs/reference-cine-toaster.md).
The [proposed RunPod Express](docs/runpod-express-roadmap.md) provides a concrete
cross-repository remote/hybrid reference: native invocation, catalog discovery,
financial admission, billing reconciliation and local/remote autorouting.
None of these proposals changes current Sapience Express priorities or requires Cine Toaster.

## Architecture

Native applications may use any library independently. Optional adapters translate native contracts to external protocols. AROS may consume and provide services; execution may be local, remote or hybrid. Native IPC does not require HTTP or JSON.

- [Architecture and boundaries](docs/architecture.md)
- [Native AI Preferences (research proposal)](docs/ai-preferences.md)
- [Interoperability and standards](docs/interoperability.md)
- [Security and lifecycle](docs/security.md)
- [Roadmap and evidence](docs/roadmap.md)
- [Sapience Express](docs/express-roadmap.md) · [Voice Express](docs/voice-express-roadmap.md)

All proposed features require implementation and qualification. No protocol conformance, stable ABI or equal hardware coverage is implied.

## Scope tracking

- [Backlog (S01–S25)](docs/backlog.md)
- [Traceability](docs/traceability.md)
- [Research references](docs/references.md)
- [Architecture decision records](docs/adr/README.md)
- [Agent continuity context](AI_context/current_state.md)

## Integration and distribution (proposed)

Sapience will coordinate independently versioned component releases without becoming a required runtime. See [release engineering](docs/release-engineering.md), [distribution](docs/distribution.md), [compatibility](docs/compatibility.md) and [integration testing](docs/integration-testing.md). Optional [NodeGraph](https://github.com/JJDSNT/aros-nodegraph) remains independent. No pipeline is implemented yet.

## Model management and economic governance

[AROS Passarela](https://github.com/JJDSNT/aros-modelhub) (formerly ModelHub) is the independent native model catalog, acquisition, storage and lifecycle component. Its native `passarela.library`, CLI and Zune/MUI work are tracked in its own repository; see its current qualification status there. Model artifact management and planned remote offer discovery are distinct from inference execution. Integration remains optional.

[AROS FinOps](https://github.com/JJDSNT/aros-finops) is a research project exploring consumption attribution, prices, budget authority, economic scheduling inputs, forecasts and reconciliation across Inference, Passarela, Agents, Flow and potentially billable MCP tools. It is not a mandatory runtime, a billing processor or an implemented service. Existing release pipelines, Express and Voice/KITTY priorities are unchanged.

## Open Standards First

Prioritize open standards, publicly documented specifications, interoperable interfaces and reusable open-source implementations. Evaluate specification and implementation licenses separately, alongside portability, resource costs, security, maturity and conformance evidence. Isolate proprietary protocols behind adapters where practical. Introduce custom protocols or interfaces only when existing standards cannot adequately satisfy requirements, and document the rationale. This principle does not select a protocol, dependency or architecture, nor change existing implementation priorities.

## External physical-world integration (research)

[AROS Robotics](https://github.com/JJDSNT/aros-robotics) explores bidirectional integration with external robots, including raw, processed and semantic sensor data (camera, LiDAR, audio, pose and maps), telemetry and task requests. [AROS Home Automation](https://github.com/JJDSNT/aros-homeautomation) explores residential equipment and semantic spatial context. These are complementary independent domains, not mandatory runtime dependencies. Investigate optional integration with Inference, Agents, Flow and MCP, including temporal and spatial metadata, provenance, authorization and external safety boundaries. No new roadmap commitment or architecture is implied.
