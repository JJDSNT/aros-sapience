# Interoperability and standards

All integrations are proposals unless demonstrated by the component repositories. Pin protocol versions and supported subsets before implementation; test against independent peers.

| Interface | Owner | Reference |
|---|---|---|
| MCP | MCP | https://modelcontextprotocol.io/ |
| A2A client/server | Agency | https://a2a-protocol.org/ |
| AG-UI | Agency | https://docs.ag-ui.com/ |
| A2UI | Independent renderer and adapters | https://a2ui.org/ |
| Agent Skills | Agency | https://agentskills.io/ |
| Model APIs | Cognition | https://platform.openai.com/docs/ ; https://docs.ollama.com/ |
| Remote jobs | Cognition or Flow by semantics | https://docs.runpod.io/ |
| ComfyUI | Flow | https://docs.comfy.org/ |
| Graph state/control | Flow research | https://docs.langchain.com/oss/python/langgraph/overview |
| Durable execution | Flow research | https://docs.temporal.io/ |
| Declarative workflows | Flow research | https://open-workflow-specification.org/ |
| Trace correlation | All, optional adapters | https://www.w3.org/TR/trace-context/ |

A2A Agent Cards describe endpoints and capabilities; DNS-SD may locate services but does not replace Agent Cards or authentication. Start with a bounded HTTP/JSON binding and task lifecycle, then qualify streaming and other optional features. A2UI is transport-independent and may be carried by AG-UI, A2A or MCP; rendering must use an allowlisted component catalog.

ComfyUI integration should first submit supported remote graphs, discover node schemas, track jobs and retrieve artifacts. Import and native node mapping are separate milestones. AROS-side compatible server support is a bounded future adapter, not full Python/custom-node compatibility. LangGraph and Temporal are design references, not mandatory dependencies.

Remote model APIs must expose only supported operations. RunPod job IDs, polling, cancellation and artifact transfer must be mapped explicitly. Never assume retries are free or exactly-once.
