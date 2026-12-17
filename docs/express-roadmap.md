# Agent environment — master roadmap

Status: agreed planning direction, not implementation evidence or authorization to start. From 2026-12-16 the joint Agents/Inference Express objective is robust native KITTY (below). SE1 is accepted within its documented scope; SE2–SE7 remain the master trajectory.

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

**Original SE2 interoperability gate (retained, no longer the joint Express gate):** Demonstrate an independent external UI interacting with a native AROS agent via AG-UI, including streaming, state, cancellation and bounded human interaction. OpenBot is a candidate, not a mandatory dependency. No complete workspace, A2UI, A2A or durable autonomous scheduling is required at this gate.

The complete architecture should ultimately demonstrate a user initiating a task, receiving a generated interface, authorizing a tool action, observing MCP use and A2A delegation, and recovering an authorized activity after UI disconnect. Preserve independent native APIs and optional adapters; Passarela and Flow are not mandatory runtime dependencies. Authentication, authorization and discovery remain distinct.

Implementation roadmap: [Agents Express](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md). Sapience owns cross-component architecture and integration, not the Agents runtime. Reassess existing capabilities before adding code or repositories.

## Owner direction — KITTY as the joint Express reference product (2026-12-16)

The Inference Express and Agents Express delivery objectives are now defined
by robust **native agent-backed KITTY**, the real Workbench application in
[aros-kitt](https://github.com/JJDSNT/aros-kitt), rather than completion of
isolated APIs or external UI protocols. This supersedes the earlier
Express acceptance criterion based solely on SE2. SE1 stays accepted
within its previous scope; E1–E5 and all other accepted evidence remain
valid in their original profiles. SE2 (AG-UI) retains its name, pin and
planned interoperability objective, but is no longer a prerequisite for
the native KITTY Express gate; prioritize gaps demonstrated by KITTY.
Review its delivery order separately; do not cancel AG-UI or renumber SE1–SE7.
No change to the scope of later SE3–SE7, unrelated port priorities or
authorization to start implementation is implied.

### Joint functional acceptance

Use the actual `k3-kitty` application and qualified voice/agent baselines,
not a new throwaway assistant. The delivery must demonstrate on a matched
AROS hosted x86_64 SDK/image:

- Single logical assistant, with a native Agents session and run lifecycle,
  one language-model owner and one bounded application conversation history;
  device/model/profile selection with explicit failure/fallback.
- Multi-turn contextual dialogue in Brazilian Portuguese via typed input
  and voice: wake activation/rearm and a manual path, VAD/STT → agent
  cognition → TTS/AHI, incremental response and synchronized own-voice
  KITT envelope. Exercise negative wake, silence, no-mic and recognition
  failure. Replayed audio and actual microphone/speaker tests are distinct;
  no physical-microphone or acoustic duplex claim from a monitor alone.
- Responsive Workbench while capturing/thinking/speaking; stop/reset/quit
  in every stage, interruption of speech with continuation, no stale text
  or audio, orderly cancellation, drain and resource reclamation.
  Qualify the full-duplex path only with a real render reference/AEC
  and acoustic evidence; keep reliable half-duplex/manual fallback.
- A minimal scoped native capability exercised from the real conversation:
  authorized action or refusal; no arbitrary generated shell execution;
  correct request/result correlation, approval if required, cancellation
  and unknown-effect handling without automatic retry.
- Repeat session/start/stop and open/close, test memory pressure, failed
  model/provider, queue saturation, prompt/UTF-8 boundaries, and recovery.
  Record measured limits and agreed budgets (first text/audio, turn
  latency, interruption-to-silence, UI progress, memory/stack, leaks,
  recognition/voice quality). Define quantitative gates from baselines
  before final acceptance; do not hide unresolved blockers or claim
  robust delivery from a single successful demo.

**Ownership:** Inference provides reusable model execution, generative
options and voice capabilities (VO0–VO13), loading/admission, lifetime
and reproducibility; Agents provides reusable native sessions, cognition
adapter, event streams, authority, tools and operation lifecycle; KITTY
owns product interaction, transcript/prompt policy, voice coordination
and native UI; KITT remains an independent visual class. Sapience
coordinates matched component versions, integration evidence, packaging
and delivery. Keep standalone Inference, deterministic/SNN Agents and
existing applications as independent regression controls. Cross-project
blockers belong to their source owner. Do not hardcode KITTY, one model,
or pt-BR into shared libraries.

Start by comparing existing native Agents D3 with current Inference and
the KITTY v0 control. Close evidenced compatibility, lifecycle, voice and
resource gaps, then native text → voice → authorized actions in KITTY
K3, wake/rearm and necessary desktop interaction (K4/K5). Use the
[Agents Express plan](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md),
[Inference plan](https://github.com/JJDSNT/aros-inference/blob/main/docs/roadmap.md#inference-express--kitty-reference-delivery),
and [KITTY integration audit](https://github.com/JJDSNT/aros-kitt/blob/main/docs/agents-integration.md).
AG-UI, A2UI, A2A, MCP, Flow, Matter, and managed Passarela stores are
optional for this native gate; use them when a concrete product need
warrants them, not as speculative blockers. Direct `MODELS:` remains
valid. Scope the native hosted target first; keep m68k, big-endian
runtime qualification, hardware diversity and broader interoperability
on the respective roadmaps.

## Next Sapience engineering objective — shared HTTP infrastructure (S26)

Historical owner decision (2026-12-13, before the KITTY redirection): after the then-planned SE2 delivery gate, pursue `http.library` in aros-sapience as its first directly owned shared software component, extending its integration, packaging and distribution responsibilities. This is a separate cross-cutting track, not SE3 or an additional SE2 acceptance requirement.

SE2 may qualify with a minimal, replaceable HTTP/SSE listener in aros-agents. Keep AG-UI semantics outside transport and capture practical requirements and reusable code. After SE2, audit existing AROS and MCP HTTP implementations and propose bounded native client/server and incremental HTTP/SSE contracts, TLS integration, cancellation, backpressure and qualification. Give the library its own build, tests, documentation and milestones within Sapience; keep it independent of AI components and usable by other AROS applications. Integrate Agents first, then evaluate Inference E7, MCP, Flow and other consumers. Preserve independent native APIs and optional dependencies. Detailed implementation scope, ABI and start require separate review; reconcile the transport choice and scheduling with the later owner decisions before acting. The KITTY gate is native and does not depend on S26. See [S26](backlog.md#shared-http-infrastructure-research).
