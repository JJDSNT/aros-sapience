# KITTY — joint Express intervention: Inference, Agents and KITT

2026-12-16 — proposed coordinated work plan for owner review. **Planning only:
no implementation start, branch promotion, ABI change or new qualification
is authorized by this record.** KITTY is the reference product; the shared
libraries must remain independently reusable. This refines the 2026-12-16
joint product direction and supersedes its earlier assumption that AG-UI
could be left outside that product's gate. Keep SE1 accepted, all accepted
E/VO/K evidence within its actual scope, and the original milestone numbers.
J0–J5 below are coordination checkpoints, not replacement roadmaps.

## J0 — prerequisites: finish the existing Inference intervention first

**Hard start gate.** No new joint Express implementation until the owner
accepts a reconciled Inference baseline and authorizes the next intervention.
Do not mistake a prepared branch, a minimal experiment, or a successful test
on a different build for a qualified current baseline.

| Existing work / owner | Required closure or explicit owner-approved disposition |
|---|---|
| Inference ISSUE-0029 (resident CRT lifetime) | Resolve and qualify the second independent consumer failure with real llama.cpp scalar/AVX2 and ORT, same Shell/separate Run tasks, concurrent opens, backend workers, shared owner allocation, cancellation, cleanup, Expunge/reopen. The minimal AI-free CRT owner experiment qualifies only the small reproduction. Follow the recovered owner's TaskStorage/stdio/allocator/callback audit; no forced expunge or duplicate runtime. |
| Inference ISSUE-0028 / Passarela Express II E7 | Reconcile the model-query branch, recovered E7 integration and main; qualify conventional explicit/resolved MODELS: multiassign, direct operation without Passarela, shared lifetime/lease and engine-backed Passarela CLI/Zune compatibility. Finish the already committed conventional checkpoint; later managed/hybrid E8–E13 are not required here. |
| Passarela BUG-0002 / hosted harness | Resolve the regular overlay lower-layer file-open stall (or obtain an explicitly accepted reproducible safe deployment path); this is distinct from ISSUE-0029. Read-only bind control enabled preliminary E7 tests but is not regular deployment qualification. |
| Inference ISSUE-0022 / existing conversational voice increment | Reconcile the actual latest source, evidence and residual defects; qualify the already-committed standalone voice/wake/duplex scope or obtain an explicit bounded deviation. Preserve the typed/replayed KITTY v0 and Shell voice controls. Do not infer acoustic duplex from replay or AHI monitor runs. |
| Inference ISSUE-0026 (build evolution, previously queued after voice increment) | Complete the approved modular incremental/reproducible build work: distinguish source/profile/dependency keys, ORT operator/profile rebuilds, clean vs cached correctness, invalidation and measured rebuild cost. Keep evidence and bring forward only verified unresolved items. |
| Inference ISSUE-0030 (test storage) | Reconcile branch with E7 overlay defect and qualify core, language, spoken AHI and TAP checks versus full-copy mode; verify disk floors, immutable shared inputs, evidence and bounded retention. Host selftests alone are insufficient. |

Source checkpoints (not assertions about later local work): [Inference main
roadmap](https://github.com/JJDSNT/aros-inference/blob/main/docs/roadmap.md),
[ISSUE-0029](https://github.com/JJDSNT/aros-inference/blob/e2-model-query/AI_context/issues/ISSUE-0029.md),
[ISSUE-0028](https://github.com/JJDSNT/aros-inference/blob/e2-model-query/AI_context/issues/ISSUE-0028.md),
[recovered E7 state](https://github.com/JJDSNT/aros-inference/blob/codex/passarela-express-ii/AI_context/current_state.md),
[Passarela BUG-0002](https://github.com/JJDSNT/aros-modelhub/blob/main/AI_context/bugs.md),
[ISSUE-0026](https://github.com/JJDSNT/aros-inference/blob/main/AI_context/issues/ISSUE-0026.md),
[ISSUE-0030](https://github.com/JJDSNT/aros-inference/blob/issue-0030-test-storage/AI_context/issues/ISSUE-0030.md).
Reconcile the recorded branch states with actual worktrees before claiming
closure; never overwrite or discard experimental evidence. Review current
Passarela E3/E7 status in its tracker.

J0 exit: record exact commits, branch disposition, SDK/image, backends,
profiles, fixture hashes, checks, documented unresolved limits and an
explicit owner decision. Repeat affected existing native regressions; keep
historical acceptance intact. Complete mandatory priority endianness audit
planning/triage and regress implicated format/ABI boundaries throughout the
work; actual big-endian runtime qualification is separately reported, not
inferred from cross-builds. No unrelated E6 modalities or future managed
store milestones are activated. If baseline stability is inadequate, stop.

## Architecture and protocol responsibilities

```text
KITTY native Zune UI + independent KITT visual component
   |       ^  text, state, approval, run events via AG-UI client
   | local voice controller (capture, KWS/VAD, STT, TTS/AHI, envelope)
   |       |  reusable independent Inference voice stages (native)
   v       |
Agents SE2 AG-UI HTTP/SSE endpoint (optional adapter for general Agents use)
   -> SE1/D2 asynchronous session/run, native action mediation/authority
   -> D3 cognition -> inference.library (native ABI, one language model)
                        + independent model/voice backends
```

KITTY is the real native reference **consumer of AG-UI**. Native D3/SE1
probes establish correctness beneath that boundary; they do not substitute
for the final AG-UI product path. The server owns native session/operation
handles and pumps them on their owner task; UI and local voice stages use
bounded messages and application state. Synchronize one authoritative
logical conversation/history (client-supplied bounded messages validated
against session ownership and continuity; no duplicate generation or
independent unsynchronized history). KITTY owns user interaction and
transcript/prompt presentation; Agents owns run, authority, tool mediation
and cognitive binding; Inference owns execution and reusable speech
capabilities. KITT knows only levels/reset of the represented audio stream.

Inference E7a/E7b is a **separate provider-side service roadmap**: expose
OpenAI-compatible inference APIs above the native library, not a client
dependency of Agents/AG-UI/KITTY. Keep it planned and independently
reviewable; do not mistake Passarela Express II E7 for this E7. Agents
SE2 offers AG-UI agent/run interaction, not a model API. The services
can coexist, share qualified transport, and serve independent consumers;
neither requires the other. A2UI is a later UI-generation layer, not
necessary to render KITTY's native Zune UI. A2A, general MCP/Flow,
proactive persistence, Matter and managed Passarela extensions remain
outside the joint gate unless a demonstrated blocker requires review.

## Transport dependency: use the shared port, not a duplicate HTTP engine

[AROS libwebsockets roadmap](https://github.com/JJDSNT/aros-websockets/blob/main/docs/roadmap.md):
W0 accepted for hosted x86_64; W1 authorized/in progress in the repository
record; W2 qualifies HTTP client/server and SSE, W3 qualifies distribution
and independent consumers. The port's owner-approved comprehensive
upstream-based direction replaces the earlier speculative http.library
direction for this plan. Confirm the actual scheduling with the owner;
do not preempt the Matter/port work or claim W0 proves HTTP/SSE. Before
implementing the production SE2 transport, require a pinned W2-capable
stage with HTTP POST request bodies, incremental SSE reading/writing,
disconnect/error/backpressure, bounded buffers, owner-task integration,
and both hosted AROS client and server evidence. Prefer the W3-qualified
shared library for distribution; if static staging is needed, record it
and its independent-consumer regression, with no hidden second runtime.
If the required transport fails qualification, file it in the port
tracker and stop that path for review. No new http.library or private
general-purpose HTTP engine is in the proposed scope. Keep codec/session
mapping transport-independent. HTTP/SSE is the pinned AG-UI binding;
WebSockets support alone does not qualify it. Loopback/isolated network
first; remote exposure/TLS needs separate qualified server/client policy.

## J1 — matched native foundation and reusable stages

Inference + Agents (KITT v0 as regression). After J0, pin a matched native
SDK/library/image and representative direct chat fixture with measured
resource limits. Audit D3's v4 pin and current generation SDK: D3 uses
plain InfGeneration while the v6 voice worker requests
INF_GENERATION_PARSE_SPECIAL for ChatML. Compare native direct vs D3;
provide opt-in size/version-negotiated generation options where necessary,
preserve older defaults and standalone deterministic Agents. Verify
bounded prompt/history, multiple turns, role/prompt fidelity, streamed
UTF-8 across fragments, AgentCogSize, HOLD/ack, ownership, lifecycle,
cancel/quiescence, reset and cleanup. Reuse SE1 (34 native regressions
accepted); no reopening absent a demonstrated integration defect.

Inference exposes reusable capture/KWS/VAD, STT transcript, independent
speech generation/segmentation and AHI playback/levels with stop/drain
contracts. Current voice worker's complete-turn commands own the GGUF
history and generation; sending agent output to them would generate
again. Select minimal evidence-backed native seams (not a new universal
voice ABI by decree). Preserve the standalone complete-turn client,
avoid mandatory Agents dependency, test one GGUF owner plus needed STT/TTS
co-residency, model admission and repeated resource reclamation. Use
MODELS: directly and optional resolved/leased paths with correct lifetime.
KITT v0 stays as regression, not the implementation to discard.

Exit: direct/D3 matched text and cognitive/session regressions; independent
voice stages demonstrate replay transcription and speak-only playback
without loading a second GGUF model; compare against the standalone
voice baseline. Pin the versions and measure limits before proceeding.

## J2 — Agents SE2: agent interaction provider

Implement SE2 using the [approved AG-UI 1.0 protocol pin](https://github.com/JJDSNT/aros-agents/blob/main/docs/se2-protocol-pin.md):
schema/SDK/event subset and conformance files as recorded. Pin changes
require review. Qualify transport as above before relying on it. Native
SE1/D2/D3 remain usable without transport. Use bounded JSON parsing,
SSE framing, UTF-8 assembly, queue backpressure/HOLD/ack, run/thread
mapping, snapshots and ordered text/tool/lifecycle events; resolve
interleaving against pinned conformance. Authenticate sessions/runs
and cancellation/observe requests; authorize each action separately.
Use the existing approved separate cancel extension (protocol defines
no cancel request); a connection drop detaches, never means cancelled.
Define bounded observe/snapshot extension if reconnecting mid-run is
offered; otherwise recover by explicit query/new run, never claim
standard stream resumption/durable replay. Test malformed/oversized
requests, busy/overflow, disconnect and provider errors/unknown effect.
Complete scoped, typed tool proposal and deterministic authorization,
interrupt/resume idempotency, denial/expiry and result mapping; raw LLM
text and client-supplied tools have no privilege. Reuse D2/D4 only within
verified capabilities; do not assume generic tool parsing exists.

Exit: pinned independent @ag-ui/client 1.0.5 conformance/negative tests
against actual native AROS endpoint, plus native no-adapter regression.
This is SE2 infrastructure acceptance, **not** joint Express acceptance.

## J3 — KITT repository: KITTY as an actual AG-UI client

Reconcile main planning and the actual k3-kitty implementation (v0 evidence
at 8c9941f); preserve KITT visual component, existing messages and baseline.
Integrate a native bounded AG-UI client through qualified transport. First
typed multi-turn: map thread/run IDs, incremental UTF-8, state, error,
cancel extension, disconnect/explicit recovery to Zune owner task; test
responsiveness and one conversation/model. Then integrate local reusable
voice stages from J1: STT transcript submits one agent run; speak only
the agent reply with bounded segmentation/PCM queues, correlation of UI,
run/operation and audio generations, correct playback-synchronized
envelope. Start with replay/half-duplex, then actual capture/playback;
manual mode remains usable when acoustic duplex is unavailable. Test
reset/quit/cancel during listening, model generation, TTS and playback,
late event rejection, provider quiescence and shutdown. No UI blocking,
transport in KITT class, second GGUF owner, or recursive full turn.

Exit: real native KITTY typed and replay spoken multi-turn through AG-UI,
actual agent run and correct envelope; standalone v0 and KITT regression
retained. Independent peer remains required, not replaced by KITTY.

## J4 — robust reference product: voice and authorized action

Qualify wake/rearm with positive/negative evidence, silence, manual path,
mic permission/state, no device, failures, actual microphone/speaker,
interruption-to-silence and continuation. Separate actual acoustic duplex
(AEC/render reference and acoustic tests) from replay/monitor; preserve
qualified fallback and record actual supported profiles. Require any
deviation from approved full-duplex product scope to be reviewed.
Extend K3 with necessary K4/K5 desktop interaction, not full K6.
Exercise one meaningful scoped local read-only/reversible capability
from KITTY: typed proposal → validated intention → bounded approval if
required → authorization → native invocation/result → AG-UI events →
user feedback (including voice), and refusal, expiry, cancellation
or unknown-effect controls. No arbitrary shell or automatic retry of
uncertain effects. Record multirun concurrency/low-memory behavior and
model/provider recovery. Future rich MCP, A2UI and A2A unchanged.

Exit: actual product proves authorized action and denial/no unintended
effect; repeatable voice/wake/cancel and failure recovery on agreed target.

## J5 — joint qualification and owner acceptance

Sapience coordinates a single pinned manifest (repo SHAs, native SDK/image,
port, model checksums/profiles/voices, configuration; package and reproducible
instructions). On matched hosted x86_64, regress standalone Inference/voice,
D1–D4/SE1 deterministic and cognitive paths, independent SE2 conformance,
actual KITTY end-to-end text/voice/action and independent KITT. Include
negative input/cancel/disconnect, memory pressure, failed load/provider,
bounded queues, repeated open/run/close/restart and resource release.
Before final run agree measured pass/fail budgets from J0/J1 and KITTY v0:
time to first text/audio, total turn, interrupt-to-silence, UI progress,
resident memory/stack/leak trends, bounded payloads/queues and voice
recognition/quality. Do not invent numerical targets or waive defects to
meet a schedule. Document actual mic/speaker and duplex evidence, host
versus native versus architecture-specific results, BE/m68k and other
unqualified limits. Relevant endianness fixes/byte vectors are required;
not universal hardware claims. Owner accepts only with successful joint
product and independent interoperability gates, measured results, explicit
disposition of limitations and installable matched artifacts.

## Execution and ownership

J0 precedes start; J1 native foundation and independently scheduled,
qualified port inputs precede J2; J3 depends on J1 voice and J2 endpoint;
J4 and J5 depend on actual product. After J0, parallelize only independent
bounded work with pinned interfaces and real ownership. Use one work item
per implementation increment and existing issue/state trackers, with
cross-links instead of three competing master trackers. Use shared
aros-sdk workspace registration, isolated resources and raw evidence.
Review/approve each checkpoint, especially public ABI, transport,
authorization and measurable gate changes. If a dependency blocks a
stage, record source owner, reproduction and exit criterion rather than
implementing speculative workarounds or silently widening scope.

- [Inference roadmap](https://github.com/JJDSNT/aros-inference/blob/main/docs/roadmap.md#inference-express--kitty-reference-delivery)
- [Agents Express](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md)
- [KITTY roadmap](https://github.com/JJDSNT/aros-kitt/blob/main/docs/roadmap.md)
- [KITTY source audit](https://github.com/JJDSNT/aros-kitt/blob/main/docs/agents-integration.md)
- [Sapience master roadmap](express-roadmap.md)
