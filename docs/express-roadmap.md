# Agent environment — master roadmap

Status: agreed planning direction, not implementation evidence or authorization to start. Review after Passarela Express is complete. The first delivery is Agents Express (SE1–SE2); SE3–SE7 remain the master trajectory, not Express acceptance requirements.

References: [persistent agent platforms](research/persistent-agent-platforms.md), [interoperability](interoperability.md). OpenBot informs decoupled interaction, OpenDots workspace experience, nanoMuse persistence and proactive agents. Prefer independent implementations and standards, not wholesale ports.

| Milestone | Outcome | Implementation ownership |
|---|---|---|
| SE1 — Agent Environment Foundation | Reuse D1–D4; close only gaps in identity, sessions, context, tasks, events and lifecycle needed for independent interaction. | aros-agents |
| SE2 — Agent Interaction Layer | Optional AG-UI adapter, streaming, state synchronization, cancellation and bounded human interaction; independent client qualification. | aros-agents |
| SE3 — Generative UI | A2UI transport integration and independent reusable Zune/MUI renderer with allowlisted components and validated actions. | Agents adapters and independent renderer; placement TBD |
| SE4 — Distributed Agents | A2A client/server, Agent Cards, delegation, task lifecycle, messages and artifacts; independent peer qualification. | aros-agents |
| SE5 — Persistent and Proactive Agents | Inspectable memory, goals, scheduled routines, restart recovery, consent and human control. | Agents; selective Flow integration |
| SE6 — Native Agent Workspace | Reference application with conversations, agent selection, tasks, A2UI and activity monitoring; native and external UI options. | Sapience application layer; placement TBD |
| SE7 — Integrated Qualification | End-to-end distribution and qualification with Inference, MCP, Passarela, Flow where applicable, AG-UI, A2UI and A2A. | aros-sapience coordination |

**Express gate: SE2.** Demonstrate an independent external UI interacting with a native AROS agent via AG-UI, including streaming, state, cancellation and bounded human interaction. OpenBot is a candidate, not a mandatory dependency. No complete workspace, A2UI, A2A or durable autonomous scheduling is required at this gate.

The complete architecture should ultimately demonstrate a user initiating a task, receiving a generated interface, authorizing a tool action, observing MCP use and A2A delegation, and recovering an authorized activity after UI disconnect. Preserve independent native APIs and optional adapters; Passarela and Flow are not mandatory runtime dependencies. Authentication, authorization and discovery remain distinct.

Implementation roadmap: [Agents Express](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md). Sapience owns cross-component architecture and integration, not the Agents runtime. Reassess existing capabilities before adding code or repositories.

## Next Sapience engineering objective — shared HTTP infrastructure (S26)

Owner decision (2026-12-13): after Agents Express reaches its SE2 delivery gate, pursue `http.library` in aros-sapience as its first directly owned shared software component, extending its integration, packaging and distribution responsibilities. This is a separate cross-cutting track, not SE3 or an additional SE2 acceptance requirement.

SE2 may qualify with a minimal, replaceable HTTP/SSE listener in aros-agents. Keep AG-UI semantics outside transport and capture practical requirements and reusable code. After SE2, audit existing AROS and MCP HTTP implementations and propose bounded native client/server and incremental HTTP/SSE contracts, TLS integration, cancellation, backpressure and qualification. Give the library its own build, tests, documentation and milestones within Sapience; keep it independent of AI components and usable by other AROS applications. Integrate Agents first, then evaluate Inference E7, MCP, Flow and other consumers. Preserve independent native APIs and optional dependencies. Detailed implementation scope, ABI and start require separate review. See [S26](backlog.md#shared-http-infrastructure-research).
