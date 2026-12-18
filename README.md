# Sapience for AROS

**Native distributed intelligence and automation infrastructure.**

Think. Decide. Execute. Connect.

Sapience is a proposed modular suite of native AROS libraries and optional services. It brings inference, agent computing, workflow execution and protocol interoperability together without requiring a monolithic runtime or a particular model, cloud or accelerator.

| Pillar | Existing project | Responsibility |
|---|---|---|
| Inference | [aros-inference](https://github.com/JJDSNT/aros-inference) | Model execution, local and remote inference |
| Agents | [aros-agents](https://github.com/JJDSNT/aros-agents) | Agent lifecycle, autonomy, skills and delegation |
| Flow | [aros-flow](https://github.com/JJDSNT/aros-flow) | Typed graphs, workflows and durable execution |
| MCP | [aros-mcp](https://github.com/JJDSNT/aros-mcp) | Tool and resource interoperability |

Inference and Agents are the adopted pillar names, aligned with aros-inference and aros-agents; existing inference.library and agents.library names and experimental ABIs remain unchanged. Flow is a new project, not an implemented runtime. This repository is an architectural reference, not a required runtime dependency.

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

## Model management (planned)

[AROS ModelHub](https://github.com/JJDSNT/aros-modelhub) is the independent native model catalog, acquisition, storage and lifecycle component. Its candidate modelhub.library, CLI and Zune/MUI application are planned suite deliverables, subject to qualification. Integration is optional; existing release pipelines and priorities are unchanged.

## Open Standards First

Prioritize open standards, publicly documented specifications, interoperable interfaces and reusable open-source implementations. Evaluate specification and implementation licenses separately, alongside portability, resource costs, security, maturity and conformance evidence. Isolate proprietary protocols behind adapters where practical. Introduce custom protocols or interfaces only when existing standards cannot adequately satisfy requirements, and document the rationale. This principle does not select a protocol, dependency or architecture, nor change existing implementation priorities.

## External physical-world integration (research)

[AROS Robotics](https://github.com/JJDSNT/aros-robotics) explores bidirectional integration with external robots, including raw, processed and semantic sensor data (camera, LiDAR, audio, pose and maps), telemetry and task requests. [AROS Home Automation](https://github.com/JJDSNT/aros-homeautomation) explores residential equipment and semantic spatial context. These are complementary independent domains, not mandatory runtime dependencies. Investigate optional integration with Inference, Agents, Flow and MCP, including temporal and spatial metadata, provenance, authorization and external safety boundaries. No new roadmap commitment or architecture is implied.
