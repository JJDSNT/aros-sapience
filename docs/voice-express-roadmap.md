# Sapience Voice Express

2026-12-16 — owner-approved planning direction. This is the cross-repository
voice workstream of [Sapience Express](express-roadmap.md), not a competing
master roadmap, new runtime or implementation start authorization. Its goal
is reusable native voice-enabled agent interaction; KITTY is the reference
product and acceptance consumer, not the owner of the generic conversation
engine. Sapience coordinates the work; source, issue tracking and evidence
remain with their respective repositories.

## Entry gate and scope

The [joint execution roadmap](kitty-express-joint-roadmap.md) owns the
sequencing and authorization gates. J0 closes prior Inference commitments;
its exit triggers **review** of Voice Express, not immediate consumer
implementation. J1 then stabilizes the required native provider contracts
in Inference Express. VE1 and VE2, and the Inference-side SDK handoff for
VE3, are that same J1 provider work, not an additional development cycle
or duplicate backlog. The [J1 contract-readiness checkpoint](kitty-express-joint-roadmap.md#j1--matched-native-foundation-and-reusable-stages)
governs the handoff to Agents. Only integrate the corresponding consumer
once its provider contract has been qualified and accepted; VE3 text
cognition need not wait for unrelated voice capabilities, but VE4 requires
both qualified voice and cognitive contracts. Completion of all Inference
Express features (e.g. OpenAI-compatible serving) is not required. Preserve
already qualified results and do not restart accepted milestones.

No new joint implementation before J0 and owner start approval. Reconcile
the actual branches and existing evidence at each handoff. A stable
provider contract here is a matched, tested, sufficiently settled native
interface for the approved profile, not an irrevocable public ABI.

Recover the original [VO12/VO13 cooperation proposal of 2026-12-09](https://github.com/JJDSNT/aros-inference/blob/cbd9c2f8d98a8d80214b1e704b2d15b534280267/docs/voice-agents-integration.md)
and [VO0–VO13 technical roadmap](https://github.com/JJDSNT/aros-inference/blob/main/docs/voice-roadmap.md).
The original proposal starts from application composition and optional
native provider adapters; the current direction promotes the generic
composition into the Agents infrastructure, informed by the existing
voice-worker and KITTY prototype. This is a refinement, not a claim that
VO12/VO13 already implement a full conversational API. SE1 remains accepted
within its hosted x86_64 scope (34 native regressions).

## Architecture and ownership

```text
KITTY / other native agent clients (UI, preferences, user consent)
  -> optional native conversational capability offered by Agents
       -> D1–D4 + SE1 / cognitive provider -> inference.library
       -> optional native voice provider -> reusable Voice module
                         -> AHI / conventional providers
                         -> inference.library (neural voice models)
Non-agent clients may use Voice or Inference independently.
```

* **Inference** owns generic model execution, Model/Session/Request,
  backend admission, scheduling and resource lifetime; it does not know
  application conversation history, Agents or device policy.
* **Voice** remains in aros-inference for this delivery: acoustic capture,
  DSP/KWS/VAD/STT, speech synthesis/segmentation, playback, voice
  profiles, buffering, cancellation and playback progress. It may use
  Inference or conventional providers; it must not require Agents or
  load an implicit language model. No second runtime.
* **Agents** owns optional reusable conversational semantics and
  agent-bound perception/actuation: bounded structured dialogue,
  context/template policy, turns, run/operation lifecycle, authority,
  tool mediation, audio-provider binding and correlated events. The
  voice provider exposes typed acoustic observations and speech actions;
  the generic runtime stays usable without voice, inference or MCP.
  Agent identity and voice profile are distinct; voice selection must
  be explicit. Build on existing D2/D3 and SE1 before extending the core.
* **KITTY** consumes the native Agents conversational capability for
  typed and spoken interaction. It supplies presentation, preferences,
  explicit capture/authorization choices and product-specific policy,
  not a duplicate transcript/history engine, direct GGUF generation,
  or its own STT-to-LLM-to-TTS coordinator. KITT remains independent,
  consuming only playback-envelope/presentation information.
* **Sapience** owns the integration roadmap, compatibility manifest,
  cross-project qualification, packaging review and acceptance.

A voice-enabled agent is not a different mandatory agent type. Support
both non-agent STT/TTS and non-voice agents. Keep speech generation and
explicit speech actions distinct from model tool proposals; voice
activity or wake detection is never authorization. Audio devices and PCM
data plane remain in specialized tasks; the Agents layer coordinates the
control plane, not every PCM block. Reuse native Exec messages/signals and
owner-task contracts. No new daemon, repository, mandatory network,
voice.library, public ABI or reimplementation is selected by this plan.
Evaluate linked C components versus a native service only if measurements
justify the deployment choice. No circular dependency.

The existing voice-worker is a reference implementation and regression
control, not the generic voice service or a required application-owned
conversation engine. Retain the standalone direct-Inference path, extract
only justified reusable seams, relocate semantic history/turn
coordination to Agents, and reuse audio/session/segmentation/playback
components. Preserve rightful ownership of library opens; no forced
expunge while independent consumers remain active.

## VE delivery checkpoints

VE identifiers are cross-project coordination checkpoints, not duplicate
technical milestones. All are planned, not implemented or accepted by this
record; reconcile actual evidence after J0. VE1–VE3 map to J1 (provider
qualification then matched consumer foundation); VE4–VE5 map to J3; VE6
spans J3 integration and J4 product hardening; VE7 is the voice component
of J5. Each is recorded once, with its owning evidence referenced from
other roadmaps. Existing J4 native authorized-action acceptance remains
in force. VO11 interoperability and optional VO12
consumers remain independent; no requirement to complete every optional
VO experiment to close this bounded Express.

| ID | Deliverable | Lead / dependency | Exit evidence |
|---|---|---|---|
| VE1 | Independent reusable voice stages | Inference / J0 accepted, J1 work authorized | Inventory existing voice-audio, voice-sessions, wake, segmenter and playback. Native replay STT-only and speak-only (supplied external text) without GGUF or Agents; retain complete-turn control and no duplicate implementation. |
| VE2 | Native voice contract and resource lifecycle | Inference / VE1 | Bounded typed UTF-8/PCM, explicit profiles and compatible model/provider selection, capture/wake/VAD, streaming speech, playback timeline/envelope, cancellation/drain, correct ownership, failure/restart; co-resident memory and contention evidence. Reuse qualified VO1–VO10 capabilities and resolve only required gaps. |
| VE3 | Matched native cognitive foundation | Inference then Agents / J1 cognitive contract-readiness checkpoint | Inference establishes and qualifies current generation SDK and required options (including ChatML parse-special); only after that handoff, adapt D3 from its v4 baseline where needed. Compare direct/D3 multi-turn fidelity and prefix reuse, UTF-8 pieces, HOLD/ack, sizing, reset, cancellation/quiescence, D1–D4/SE1 regressions. Independent provider foundation work may overlap when safe; no consumer implementation against an unsettled SDK. |
| VE4 | Voice as optional agent perception and actuation (VO12) | Agents + Inference / VE2 accepted and VE3; J1 voice and cognitive contract handoffs | Deterministic mock, native scoped speech action/stop, replay STT observations and cognitive binding; safe typed payloads and generation/sequence correlation, consent/revocation and authority; standalone voice and no-voice Agents controls. Test independent profiles and bounded contention with a second agent where supported. |
| VE5 | Reusable native conversational capability | Agents / VE3, VE4; text-only slice can precede VE4 | One bounded dialogue/history per session across text/voice, explicit roles/context, template adapter and resident cognitive session, typed input, run/turn distinction, streaming response and speech coordination, cancellation/rearm, consumption vs playback completion and interruption history. Prove in a minimal native Shell consumer, without duplicating SE1 or requiring voice. |
| VE6 | KITTY reference consumer | KITT / VE5 (text-only preparation can use its accepted text slice) | Reconcile main and k3-kitty, retain KITT and v0; J3 integrates typed/replayed voice and correlated states/transcript/envelope. J4 completes required live voice, wake/manual/rearm, stop/reset/quit, responsive UI, failure recovery and scoped native authorized action/denial. Close VE6 once with the J3/J4 evidence. No independent Voice/Inference conversational orchestration in KITTY. |
| VE7 | Joint qualification (VO13) | Sapience + all owners / VE6, J4 | Matched hosted x86_64 manifest and repeatable independent Shell/KITTY consumption; regress standalone voice/Inference and D1–D4/SE1 without voice. Multi-client resource admission, slow consumer, failure/restart, privacy, bounded memory and queues, correct interruption and effect reporting, performance and packaging review. Owner acceptance with actual unsupported profiles/limitations recorded. |

## Contract and qualification principles

The conversational API must minimally allow opening/selecting a session and
agent; submitting typed input or enabling approved voice input; selecting
supported voice/profile and modes; consuming correlated transcript, response,
state, tool/approval and playback-progress events; interrupting/muting/resetting
and closing with explicit quiescence. Names/ABI/packaging remain experimental.
Typed observations/actions currently have scalar D1/D2 fields; D3 already
accepts bounded text fragments and SE1 tracks output, so prove minimal
typed adapters before widening the public core. No pointer disguised as
a scalar, no implicit command execution, no unbounded queue, no automatic
durable history or raw-audio persistence.

Respect presentation versus cognition history: generated, synthesized,
submitted and played output are different. Voice supplies delivery progress
and known/estimated played extent; conversation policy commits the visible/
heard portion as appropriate to modality and preserves tool outcomes.
Do not claim an estimate proves the words physically heard. Stop voice
promptly without waiting for model generation; cancel a cognitive run or
tool according to its authority and effect semantics, not merely because
a microphone detected speech. Reject stale generations and drain all loans
before release. Never retry uncertain external effects automatically.

Measure on the accepted matched hosted x86_64 profile against the existing
standalone controls. Prior evidence includes 19.7 to 6.9 seconds and 25.1 to
8.9 seconds to first spoken audio in the controlled latency matrix; the
actual headset session remained poor (15–25 seconds to first audio). Streaming
TTS competed with generation through a shared backend lock (1.5–2.5 seconds
added generation time); immediate playback caused a 4.14-second underrun.
These are baselines, not new acceptance thresholds. Preserve residence,
prefix reuse, bounded buffering and independent audio deadlines; transfer
retained text into bounded ownership before acknowledgements and do not
block an owner pump on synthesis/playback. Measure end-to-end time,
first token/audio, interruption-to-silence, gaps, UI progress, CPU/memory/stack,
queue bounds and repeated resource reclamation; agree thresholds before
final acceptance. Test actual mic/speaker distinctly from replay and AHI
monitor; full acoustic duplex needs qualified render reference/AEC and
continuation. Retain half-duplex/manual fallback, with any scope deviation
explicitly approved. Measure shared backend contention rather than assume
parallel inference. Follow the priority endianness audit and explicit PCM/
tensor/ABI byte-order contracts; distinguish actual BE/m68k qualification
from cross-build or host evidence.

## Reporting and references

Use existing project issue/current-state trackers; report each VE gate once
in Sapience with links to the owning evidence. J checkpoints aggregate that
same evidence; VE7 and J5 use a single qualification manifest and final
owner acceptance. Reuse baseline and provider tests unless an integration
change invalidates them. Do not duplicate VO, SE or K
backlogs, reopen SE1 without an evidenced defect, or claim qualification
without executed tests. The independent AG-UI SE2 endpoint/experiment,
A2UI, A2A, OpenAI-compatible Inference E7 serving, managed Passarela and
unrelated modalities/ports remain outside this native voice delivery.
Keep their existing independent plans and priorities.

* [Joint Express prerequisites and product acceptance](kitty-express-joint-roadmap.md)
* [Inference voice architecture](https://github.com/JJDSNT/aros-inference/blob/main/docs/voice-architecture.md)
* [Voice/Agents cooperation (VO12/VO13)](https://github.com/JJDSNT/aros-inference/blob/main/docs/voice-agents-integration.md)
* [Agents Express / SE1](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md)
* [KITT/KITTY roadmap](https://github.com/JJDSNT/aros-kitt/blob/main/docs/roadmap.md)
* [Measured latency](https://github.com/JJDSNT/aros-inference/blob/main/AI_context/research/2026-12-13-conversation-latency.md) and [duplex findings](https://github.com/JJDSNT/aros-inference/blob/main/AI_context/research/2026-12-13-full-duplex-design.md)
* Research references, not dependencies: [LiveKit AgentSession](https://docs.livekit.io/agents/logic/sessions/), [turns/interruptions](https://docs.livekit.io/agents/logic/turns/), [OpenAI Agents VoicePipeline](https://openai.github.io/openai-agents-python/voice/pipeline/), [Pipecat pipeline](https://docs.pipecat.ai/pipecat/get-started/quickstart), [Home Assistant Assist pipeline](https://developers.home-assistant.io/docs/voice/pipelines/).
