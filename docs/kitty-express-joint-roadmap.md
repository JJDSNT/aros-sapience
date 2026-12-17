# KITTY — joint Express intervention: Inference, Agents and KITT

2026-12-16 — proposed coordinated work plan for owner review. **Planning only:
no implementation start, branch promotion, ABI change or new qualification
is authorized by this record.** KITTY is the reference product; the shared
libraries must remain independently reusable. Owner direction (2026-12-16): deliver KITTY through direct native Agents
and Inference integration only. **SE2 (AG-UI), including any KITTY AG-UI
experiment, is deferred outside this Express cycle.** Preserve its approved
protocol pin and future research; do not implement or qualify it as part of
this intervention. Keep SE1 accepted, earlier E/VO/K evidence within its
actual scope, and original milestone numbers. J0, J1, J3, J4 and J5 are
active planning checkpoints; J2 remains reserved/deferred. Reconcile actual
development state before work; do not restart accepted work or infer progress
from this roadmap. The owner-approved [Sapience Voice Express](voice-express-roadmap.md)
now governs the voice/conversation composition and VE1–VE7 gates. This
joint plan retains J0, non-voice product obligations, and J5 overall acceptance;
its previous application-owned composition is superseded, not the evidence.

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

**Transition reminder at J0 exit:** before starting new work, consult
[Sapience Voice Express](voice-express-roadmap.md) and reconcile VE1–VE7
against the accepted baseline. Use its consumer requirements to prioritize
Inference Express work at J1; this review does not authorize starting the
Agents/KITTY integration while the required provider contracts are unsettled.

## Architecture and protocol responsibilities

[Voice Express architecture and ownership](voice-express-roadmap.md#architecture-and-ownership)
is the single reference for native Voice/Agents/Inference/KITTY composition.
The earlier application-owned orchestration stays a standalone regression
control; the product consumes optional reusable Agents conversation.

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

## Deferred interoperability and transport

The SE2 AG-UI provider and a potential experimental KITTY consumer remain
future work, with the [approved pin](https://github.com/JJDSNT/aros-agents/blob/main/docs/se2-protocol-pin.md) and
[Agents roadmap](https://github.com/JJDSNT/aros-agents/blob/main/docs/express-roadmap.md).
Revisit independent protocol conformance and native-vs-AG-UI comparison
after the native delivery, with owner review. The qualified libwebsockets
HTTP/SSE port is relevant to that later work but is not a dependency or
acceptance requirement for this Express. Preserve earlier analysis and
transport requirements in prior revisions and SE2 documentation. No
change to the port's separate roadmap or priorities.

## J1 — matched native foundation and reusable stages

The [VE1–VE3 delivery checkpoints](voice-express-roadmap.md#ve-delivery-checkpoints)
define the technical work and evidence for J1. After J0 and owner start
approval, **Inference Express first** closes the concrete provider gaps:
VE1–VE2 independent Voice capabilities and the Inference-side cognitive SDK
handoff required by VE3. These are the same deliveries, not successive
Inference and Voice implementation cycles.

**Contract-readiness checkpoint (second transition reminder).** Before
starting each dependent Agents increment, Inference publishes the relevant
matched SDK/library/image, supported profile, documented request/result,
buffer/lifetime and error semantics and executed native provider evidence:

- Cognitive handoff: compare current direct generation against the pinned
  D3/v4 contract; settle necessary generation options (e.g. parse-special),
  model/session/request lifetime, bounded streamed UTF-8, cancellation,
  completion, prefix reuse and admission. Retain backward/default behavior
  or document negotiated incompatibility.
- Voice handoff: VE1–VE2 qualify the required independent capture/STT and
  speak-only/TTS/playback contracts, profiles, bounded payloads, progress,
  cancellation/drain and resource ownership without Agents or a GGUF turn.

Review the specific readiness evidence with the owner. Only after the
cognitive handoff is accepted, adapt and qualify D3/SE1 (VE3); only after
both handoffs and VE3, begin native voice integration (VE4). The provider
work can be prepared independently; no premature consumer development
against moving contracts or requirement for an irreversible public ABI.

Reuse the established J0 lifetime and MODELS: / optional Passarela controls.
Qualify scoped typed native authorization/unknown-effect contracts when
needed for J4; no network dependency. J1 closes with VE1–VE3 evidence once,
not a second execution of the same tests. Record accepted revisions,
capability limits and remaining gaps; stop if the provider handoff fails.

## J2 — SE2 reserved, deferred

Not active in this Express. No AG-UI endpoint, client experiment, independent
protocol test or port qualification work is requested by this delivery.
Revisit only in a separate future intervention.

## J3 — reusable native conversation and direct KITTY product

After J1, use VE4 and VE5 and their minimal native Shell consumer proof;
then integrate KITTY under VE6 (an accepted text-only slice can guide
text-only integration). The [VE checkpoints](voice-express-roadmap.md#ve-delivery-checkpoints)
own implementation details and evidence; J3 records the same proof of
typed/replayed multi-turn, responsive UI, correct envelope and independent
reusable consumption. Preserve KITT and standalone v0. J4 completes VE6
product hardening and the scoped authorized action. No SE2 dependency.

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
required → authorization → native invocation/result → native run events →
user feedback (including voice), and refusal, expiry, cancellation
or unknown-effect controls. No arbitrary shell or automatic retry of
uncertain effects. Record multirun concurrency/low-memory behavior and
model/provider recovery. Future rich MCP, A2UI and A2A unchanged.

Exit: actual product proves authorized action and denial/no unintended
effect; repeatable voice/wake/cancel and failure recovery on agreed target.

## J5 — joint qualification and owner acceptance

[VE7/VO13 and the voice qualification principles](voice-express-roadmap.md#contract-and-qualification-principles)
are the voice component of this gate, not a second acceptance cycle. Use
one pinned Sapience manifest, one set of matched native regressions and
agreed resource/latency/quality budgets; include the J4 scoped native
authorization and independent KITT product evidence. Owner acceptance
covers the [joint functional criteria](express-roadmap.md#joint-functional-acceptance)
with exact revisions, reproducible artifacts and explicit unsupported
profiles/limitations (including actual endianness/platform qualification).
Reference accepted prior evidence rather than repeat unchanged checks;
repeat impacted tests as needed. SE2 is deferred.

## Execution and ownership

J0 triggers planning review; J1 provider contract readiness precedes the
corresponding consumer work, then J3, J4 and one J5 acceptance. J2 is reserved/deferred. Before implementation, the
development agent reconciles each checkpoint against actual branches,
accepted evidence and open issues: reuse completed work and implement only
remaining gaps. After J0, parallelize only independent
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
