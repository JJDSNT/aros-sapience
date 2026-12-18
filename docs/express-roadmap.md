# Agent environment — master roadmap

Status: agreed planning direction, not implementation evidence or authorization to start. From 2026-12-16 the joint Agents/Inference Express objective is robust native KITTY (below). SE1 is accepted within its documented scope; SE2–SE7 remain the master trajectory. See the [proposed joint KITTY Express execution roadmap](kitty-express-joint-roadmap.md) for prerequisites, dependencies, native product integration and active gates J0, J1, J3, J4, J5 (J2 deferred); owner start approval remains required.

**Cross-repository Voice Express:** [Sapience Voice Express (VE1–VE7)](voice-express-roadmap.md) is the authoritative voice workstream under this master roadmap. It recovers VO12/VO13 and promotes reusable conversational composition into Agents, with native KITTY as the product consumer. J0 and owner start approval remain unchanged. J0 exit triggers Voice Express review; J1 qualifies Inference provider contracts before corresponding Agents implementation, not completion of unrelated Inference features. See the [J1 handoff checklist](kitty-express-joint-roadmap.md#j1--matched-native-foundation-and-reusable-stages). J1/J3/J4/J5 reference the same VE evidence, not separate delivery or acceptance cycles.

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

**SE2 independent interoperability gate (deferred outside the native KITTY Express):** Demonstrate an independent external UI interacting with a native AROS agent via AG-UI, including streaming, state, cancellation and bounded human interaction. OpenBot is a candidate, not a mandatory dependency. No complete workspace, A2UI, A2A or durable autonomous scheduling is required at this gate.

The complete architecture should ultimately demonstrate a user initiating a task, receiving a generated interface, authorizing a tool action, observing MCP use and A2A delegation, and recovering an authorized activity after UI disconnect. Preserve independent native APIs and optional adapters; Passarela and Flow are not mandatory runtime dependencies. Authentication, authorization and discovery remain distinct.

Implementation roadmap: [Agents Express](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md). Sapience owns cross-component architecture and integration, not the Agents runtime. Reassess existing capabilities before adding code or repositories.

## Owner direction — KITTY as the joint Express reference product (2026-12-16)

The Inference Express and Agents Express delivery objectives are now defined
by robust **native agent-backed KITTY**, the real Workbench application in
[aros-kitt](https://github.com/JJDSNT/aros-kitt), rather than completion of
isolated APIs or external UI protocols. This supersedes the earlier
Express acceptance criterion based solely on SE2. SE1 stays accepted
within its previous scope; E1–E5 and all other accepted evidence remain
valid in their original profiles. SE2 (AG-UI) retains its name, approved pin and independent interoperability
objective. Owner clarification: this Express delivers KITTY through direct
native Agents APIs only. SE2 and any experimental KITTY AG-UI client are
explicitly deferred beyond this cycle; preserve the protocol research. See the [joint execution roadmap](kitty-express-joint-roadmap.md).
J0 closes existing Inference commitments before starting J1–J5.
No change to the scope of later SE3–SE7, unrelated port priorities or
authorization to start implementation is implied.

The [formal native voice module boundary](https://github.com/JJDSNT/aros-inference/blob/main/docs/voice-architecture.md#formalized-native-voice-module) is an explicit architectural direction: KITTY consumes the optional native conversational capability of Agents, including voice. Agents coordinates the independent Voice module and cognitive provider, both of which can use inference.library. Voice stays independently consumable; no duplicate models or history, mandatory separate library or network dependency. See [Voice Express](voice-express-roadmap.md).

### Joint functional acceptance

Use the actual `k3-kitty` application and qualified voice/agent baselines,
not a new throwaway assistant. The delivery must demonstrate on a matched
AROS hosted x86_64 SDK/image:

- Native KITTY uses direct Agents APIs, with a single logical assistant and a native Agents session and run lifecycle,
  one language-model owner and one bounded conversation history in the reusable Agents conversational capability;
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
adapter, event streams, authority, tools, operation lifecycle and optional
conversational/voice-provider coordination; KITTY owns product interaction,
preferences, consent and native UI; KITT remains an independent visual class. Sapience
coordinates matched component versions, integration evidence, packaging
and delivery. Keep standalone Inference, deterministic/SNN Agents and
existing applications as independent regression controls. Cross-project
blockers belong to their source owner. Do not hardcode KITTY, one model,
or pt-BR into shared libraries.

After J0 review, establish the required Inference provider contracts in J1;
then compare D3 with the accepted native SDK and KITTY v0 control. Close
only evidenced compatibility, lifecycle, voice and resource gaps in VE1–VE5,
then native text → voice → authorized actions in KITTY
K3, wake/rearm and necessary desktop interaction (K4/K5). Use the
[Agents Express plan](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md),
[Inference plan](https://github.com/JJDSNT/aros-inference/blob/main/docs/roadmap.md#inference-express--kitty-reference-delivery),
and [KITTY integration audit](https://github.com/JJDSNT/aros-kitt/blob/main/docs/agents-integration.md).
AG-UI is deferred to a later SE2 intervention; no endpoint implementation, experimental consumer or interoperability qualification in this Express. No libwebsockets dependency for native KITTY. A2UI, A2A, MCP, Flow, Matter and managed Passarela stores remain optional for the native gate. Inference E7 OpenAI-compatible serving is an independent, provider-side API, not an AG-UI or KITTY dependency. Complete the existing Passarela conventional E7 work in J0; direct `MODELS:` remains valid. Scope the native hosted target first; keep m68k, big-endian
runtime qualification, hardware diversity and broader interoperability
on the respective roadmaps.

## Historical S26 — shared HTTP infrastructure

Historical owner decision (2026-12-13, before the KITTY redirection): after the then-planned SE2 delivery gate, pursue `http.library` in aros-sapience as its first directly owned shared software component, extending its integration, packaging and distribution responsibilities. This is a separate cross-cutting track, not SE3 or an additional SE2 acceptance requirement.

The later owner-approved [libwebsockets port](https://github.com/JJDSNT/aros-websockets/blob/main/docs/roadmap.md) supplies the comprehensive shared networking direction instead of building another HTTP engine. The deferred SE2 experimental/interoperability track requires actually qualified HTTP/SSE client and server capabilities, not merely W0 WS/WSS evidence; the native KITTY path does not depend on transport qualification. Preserve the AG-UI codec/session/transport separation and S26 historical requirements; reconcile sequencing and qualification with the owner. No separate http.library implementation is part of the joint plan. See [joint roadmap](kitty-express-joint-roadmap.md) and [S26](backlog.md#shared-http-infrastructure-research).

## Independent Flow Express workstream (2026-12-17)

The [joint Flow Express roadmap](https://github.com/JJDSNT/aros-flow/blob/main/docs/express-roadmap.md) is the authoritative FE0–FE5 workstream for Flow and NodeGraph, targeting a native Flow Studio with a headless workflow core and an optional native Inference provider. It maps existing F/NG gates and shares their evidence; no separate Sapience execution cycle. This is not a prerequisite for KITTY/Voice/Agents/Inference Express, does not change J0 or SE sequencing, and remains subject to owner implementation approval.


## Proposed RunPod Express — distributed execution reference (2026-12-18)

See [RX0–RX8 joint roadmap](runpod-express-roadmap.md). This separate proposed
workstream coordinates Inference, Passarela and FinOps with qualified native
HTTPS and optional Agents/Flow consumers, using real RunPod endpoints and
billing as an eventual reference. It extends the existing remote research,
not the conventional or managed local E7/E13 acceptance. No new gate for
KITTY/Voice/J0/J1/SE or FE, no implementation or paid testing authorization.
RX8 privileged control-plane lifecycle is a separate follow-on approval.
