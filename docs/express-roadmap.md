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
