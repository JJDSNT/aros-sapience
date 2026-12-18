# Sapience RunPod Express — proposed joint delivery

2026-12-18. Owner proposed a concrete RunPod support workstream to validate
the distributed Inference–Passarela–FinOps architecture rather than keep
routing research hypothetical. This is a proposed coordinated plan, not
authorization to implement, contact an account, spend, create or alter
resources. Sapience owns coordination; implementations and evidence remain
in the corresponding component repositories. No new RunPod repository
or generic cloud broker is selected.

## Relationship to existing Express work

Passarela Express II E4–E7 is the conventional local checkpoint and E8–E13
is managed/hybrid **local** storage and integration; the existing joint
Inference interventions are recorded in [ISSUE-0002](https://github.com/JJDSNT/aros-modelhub/blob/main/AI_context/issues/ISSUE-0002.md).
It preserves remote extensibility but does not qualify remote execution.
RunPod Express is the separate **remote/hybrid execution** reference.
Preserve J0/J1/Voice/KITTY and SE/FE sequencing, ISSUE-0029 and accepted E7
and E13 obligations. RunPod must not become a gate for existing Express
deliveries; E13 completion is not necessary merely to register a remote-only
reference without local weights. Reuse only the ready contracts. Start
requires owner review of RX0 and the relevant stabilized native baseline;
no new joint implementation before existing owner start gates. Research
and offline design may proceed without consuming paid resources.

## Why RunPod is a useful reference

The provider exposes several distinct surfaces; implementing an
OpenAI-compatible client alone does not constitute RunPod support.

| Surface | Proposed use | Reference |
|---|---|---|
| Model APIs (public, pre-deployed models) | Direct consumption including text, image, video and audio; model-specific inputs/meters, documented cost in some outputs | [overview](https://docs.runpod.io/model-apis/overview), [requests](https://docs.runpod.io/model-apis/requests), [model reference](https://docs.runpod.io/model-apis/reference) |
| Serverless queue-based custom worker | Async /run, sync /runsync, job status, stream when supported, cancel, health; worker-specific schema | [endpoint types](https://docs.runpod.io/serverless/endpoints/overview), [operations](https://docs.runpod.io/serverless/endpoints/send-requests) |
| Serverless load balancing / vLLM | Custom HTTP and compatible language endpoints; /models may identify deployed model names, not immutable revision or readiness | [vLLM API](https://docs.runpod.io/serverless/vllm/openai-compatibility) |
| REST v2 control plane | Read-only endpoint inventory, worker/metrics and configuration when authorized; future privileged lifecycle operations separate | [API v2](https://docs.runpod.io/api-reference-v2/overview), [list endpoints](https://docs.runpod.io/api-reference-v2/serverless/list-serverless-endpoints), [get endpoint](https://docs.runpod.io/api-reference-v2/serverless/get-a-serverless-endpoint) |
| Billing | Time-bucketed endpoint billing vs individual usage, compute/disk/fees, independent of inference runtime's job duration | [Serverless billing](https://docs.runpod.io/api-reference-v2/billing/get-serverless-billing-history), [public endpoint billing](https://docs.runpod.io/api-reference-v2/billing/get-public-endpoint-billing-history), [worker pricing](https://docs.runpod.io/serverless/pricing) |
| Pods | Persistent service host and separate compute/resource lifecycle; qualify a configured service when useful, not mandatory first provisioning | [Pods overview](https://docs.runpod.io/pods/overview), [API v2](https://docs.runpod.io/api-reference-v2/overview) |

Source review 2026-12-18; no live account queries, price snapshot or
qualification. Pin selected endpoint profiles, worker configuration,
API spec versions, terms and exact tests before implementation. Public
Model API output-based pricing and private Serverless worker-time billing
are not interchangeable. Worker start/idle/shutdown, storage and failed
work may affect private endpoint charges; public model billing follows its
own documented policy. Do not generalize one job or historical Cine Toaster
billing to every configuration.

## Functional authority

- Passarela registers/discovers model references and execution offers:
  provider/account scope, endpoint ID, model ID/revision if evidenced,
  protocol/handler profile, modalities, endpoint URL reference and
  pricing reference. Distinguish manually configured, public catalog,
  private account discovery, live readiness and actual execution. No
  local weight path required. Read-only account inventory cannot by itself
  establish model compatibility, trust or spending permission. Offline
  saved records retain freshness/unknown state, not fake availability.
- Inference owns provider transport/adapter, live health/capability
  evidence, validated scheduling, request/job handle, streaming and
  runtime admission/dispatch/cancel. Queue jobs and OpenAI-compatible
  streams have distinct lifecycles; reuse generic protocol/backend code
  where demonstrated. Do not claim a remote service as a local hardware
  device. Direct explicit endpoint works independently when policy
  permits; catalog-backed routing may justify feature-specific
  OpenLibrary after ADR review, with explicit failure and no recursion.
- FinOps owns economic estimates and financial policy/reservation
  candidate, usage/charge reconciliation and project/activity allocation.
  Pricing originates from supplier evidence; Passarela may reference
  snapshots. FinOps accesses billing through an authorized read-only
  adapter, not by treating the final inference response as the invoice.
  No duplicate charges for intermediaries, estimates, rollups or replays.
- Agents/Flow and native apps consume these independent contracts.
  Agents/Flow may consult FinOps directly and propagate a scoped context;
  ComfyUI workflow execution belongs to Flow if applicable, not neural
  kernels or a generic workflow engine inside Inference. Cine Toaster
  supplies a production-like reference, not runtime dependency.
- Control plane provisioning (create/change/delete endpoint, worker
  scaling, Pod start/stop/terminate, storage) needs its own authorization
  and ownership rules. Do not conflate it with job cancellation, discovery
  or router admission. Ownership of future management adapter remains open;
  privileged operations must not be silently enabled through catalog access.

## Proposed gates (reuse existing evidence; no duplicate milestones)

| Gate | Functional result | Evidence and owner / existing anchors |
|---|---|---|
| RX0 | Pin provider contract and matched native baseline | Scope endpoint profiles, trust/egress, handler schema, billing modes, error/timeout/recovery, credential authority, native transport readiness and cost-risk plan; decide optional dependency and management boundaries for this slice. Sapience coordinates; Inference R1–R3/R7, Passarela MM9/MM12, FinOps FX0–FX2. |
| RX1 | Native authenticated transport and offline mock | Reuse qualified aros-websockets HTTPS client (W2 subset, W3 lifecycle as needed); request encoding, bounds, hostname/CA, status/429/backoff, no credential in logs or redirected requests, offline TLS mock plus native interoperability. W0 WS/WSS alone is not HTTP client qualification. |
| RX2 | Explicit remote invocation through inference.library | Authorized existing endpoint; native text streaming profile (e.g. vLLM compatible) and one non-LLM job profile (e.g. image or speech), mock first, then separately approved live small runs. Status/stream/cancel as supported, output/artifact bounds, actual provider identity, ambiguous dispatch/reconnect recovery. Inference ISSUE-0012, M5/M6/M8, R3/R6. |
| RX3 | Catalog-backed remote discovery | Passarela manual reference, then authorized read-only account endpoint enumeration and appropriate service/model probe; local and remote model offers coexist, stale/offline state visible, no weight download. Qualify independent explicit path and explicit feature failure when Passarela absent/old/open fails; no PasAssess recursion. MM9/MM12, R1/R2. |
| RX4 | Economic quote and scoped admission | FinOps actual reference rate/units, quote validity, explicit project/activity/optional deliverable/BUs, concurrent reserve, denied operation no egress, uncertain exposure retained; integrate minimum reviewed FX1–FX5 slice. Synthetic first; paid strict admission uses qualified recovery/authority, not mock. |
| RX5 | Metering and real billing reconciliation | Read-only billing credential after approval; correlate provider endpoint/job/attempt, queue/exec/cold/idle intervals and actual billed buckets, direct vs allocated charges and unassigned overhead; distinguish public output-based and private worker-time rates. FX4/FX5, F7, Inference R7. |
| RX6 | Native hybrid autorouting | Same compatible task and evidence-matched local and RunPod offers; prefer local when policy requires, choose authorized remote when local is unsuitable or user objective favors it; reject incompatible/no budget, report effective target and reason; no silent paid fallback. Compare decision latency and cost per accepted outcome. Inference R4–R6, MM12, FX5. |
| RX7 | End-to-end application/agent/workflow reference | Project/activity scope propagated from native reference consumer and independent cost query; real local and remote work, reconciliation, cancellation/recovery, concurrency and absent-component controls. Optional Agents/Flow consumer slices only when their matching contracts are qualified; mock is not actual integration. Minimal CLI native demo, no Cine Toaster port or server facade required. |
| RX8 | Controlled remote resource lifecycle (separate approval / follow-on) | Read-only inspection already at RX3; compare existing configured Pod/custom Serverless and separately authorized create/scale/stop/delete sandbox resource with cost guardrails, ownership, rollback, stop verification and residual billing. No auto-provisioning; owner may choose this second checkpoint after RX7. |

RX1–RX3 form the explicit remote/catalog checkpoint. RX4–RX7 form the
hybrid cost-aware reference delivery. RX8 is a distinct proposed
control-plane extension, not a first delivery condition. FX0 review
and economic capability may run in parallel with offline RX1–RX3;
avoid requiring completion of all FinOps Express before remote transport
research. For a separately authorized preliminary RX2 paid experiment
before FX3/FX4, use a documented external/manual isolated spending
envelope and stop criteria or defer the live step; this does not qualify
native financial admission or integrated Express. RX4–RX7 need the actual
applicable financial contract and recovery evidence; a manual budget or
mock is not enough for acceptance. Preserve local-independent execution.

## Minimum live qualification and fault cases

Reference delivery must eventually execute through a native AROS library
against an authorized live RunPod endpoint, not just curl on a host. Use
existing user-authorized endpoints first, pinned low-cost bounded tasks,
one streaming text and one non-language job profile (at least one actual
async lifecycle), and real provider billing readback. Prefer an existing
private Serverless worker for resource-time evidence plus a public Model
API if useful to contrast billing modes. If any endpoint type or billing
surface cannot be paid-tested within the approved envelope, mark it
pending; do not declare the full integration qualified. Native hosted
x86-64 first, independent m68k/big-endian qualification when available;
no need to execute large models locally on m68k.

Test sequence: local-only no network; explicit remote ok; catalog no
local weights; missing/old Passarela; no eligible candidate; rate expires;
budget unavailable or insufficient; concurrent competing jobs;
partial output, cancel queued/running, disconnect after submit, lost job
ID, process/authority restart; result expiry and bounded output download;
credential expired and 403/429; billing late, unknown and duplicate
records; safe recovery without unintended re-execution. RunPod queue docs
explicitly warn about duplicate submissions after timeout/5xx; do not
blindly repeat POST, and do not assume provider idempotency. Use stable
local intent/attempt ID and provider job ID where received, retain unknown
exposure otherwise. Do not assume disconnect, cancel acknowledgement
or job TTL means no billed cost. Avoid auto-scaling side effects during
read-only probe; no implicit paid fallback.

Benchmark baseline direct local and direct configured remote against
catalog-assisted and budget-aware routing at matched task constraints.
Separate native library/lookup/quote overhead, network, queue, cold start,
execution, streaming and actual completion; track evidence not benchmark
fiction. Analyze marginal vs fully allocated cost and accepted outcomes.
Cine Toaster's CT-0058/CT-0061 historical allocation experience is a useful
reference for endpoint/time-bucket allocation, not proof of current RunPod
prices or exact per-job charges. Billing API is scoped separately (e.g.
billing:read); use least privilege and explicit account scope, no
secrets, private production assets or invoices in repository artifacts.

## Sources of record and boundaries

- [Inference routing research](https://github.com/JJDSNT/aros-inference/blob/main/docs/inference-routing-research.md)
  and [ISSUE-0012](https://github.com/JJDSNT/aros-inference/blob/main/AI_context/issues/ISSUE-0012.md).
- [Passarela Express II](https://github.com/JJDSNT/aros-modelhub/blob/main/AI_context/issues/ISSUE-0002.md)
  and [joint contract](https://github.com/JJDSNT/aros-modelhub/blob/main/docs/inference-passarela-contract.md).
- [FinOps Express](https://github.com/JJDSNT/aros-finops/blob/main/docs/express-roadmap.md)
  and [Cine Toaster reference](https://github.com/JJDSNT/aros-finops/blob/main/docs/reference-cine-toaster.md).
- [AROS WebSockets Express](https://github.com/JJDSNT/aros-websockets/blob/main/docs/roadmap.md).

Open at RX0: endpoint selection and worker versions; exact credentials
storage/account scopes and read-only discovery/management ownership;
catalog query mechanism/ADR, persistence and budget authority; artifact
transfer, billing visibility/latency, pricing and authorized cost envelope;
matched quality evidence and test environments. No new public ABI,
RunPod-specific core workload type, mandatory central broker, HTTP server,
cloud resource or implementation commitment. Extend provider-neutral
semantic contracts only where the concrete adapter reveals a gap.
