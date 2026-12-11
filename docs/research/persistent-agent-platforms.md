# Persistent agent platforms — research (2026-12-10)

Status: research only; no implementation commitment or roadmap reprioritization. Existing native contracts remain authoritative. AG-UI already belongs to Agents in [interoperability](../interoperability.md).

## Primary references

- [OpenBot README](https://github.com/CopilotKit/OpenBot): MIT application template, separately licensed Intelligence services; external agents via AG-UI, tools via MCP, pluggable execution and vaults. Do not assume the entire stack is open source or free for production.
- [OpenDots](https://github.com/CopilotKit/OpenDots): workspace UX reference; verify current maintenance and migration status before adoption.
- [nanoMuse README](https://github.com/nano-muse/nanoMuse): GPL-3.0-or-later, device-local agents connected by relay, editable Markdown memory, scheduled goals and routines, approval and human takeover, API-first GUI control. [Device architecture](https://github.com/nano-muse/nanoMuse/blob/main/docs/every-device.md), [relay protocol](https://github.com/nano-muse/nanoMuse/blob/main/docs/hub.md), [privacy](https://github.com/nano-muse/nanoMuse/blob/main/docs/privacy.md), [paper](https://arxiv.org/abs/2610.08699) are candidates for deeper review.

## Candidate mappings (not implemented claims)

| Pattern | Owner | Qualification question |
|---|---|---|
| External AG-UI frontend | Agents adapter / Sapience integration | Can an independent frontend consume a bounded native run without changing native IPC? |
| Persistent identity and editable memory | Agents / application storage | Can users inspect, correct and delete memory without treating memory as authority? |
| Scheduled routine, goal and conditional monitoring | Agents policy / Flow durable execution | Can restart, cancellation, missed deadlines and duplicate side effects be handled explicitly? |
| Human approval and takeover | Agents authority / UI | Is approval scoped to principal, action, arguments, expiry and run generation? |
| Device-local execution | Agents delegation / MCP capabilities | Are remote identity, authentication and consent independent of DNS-SD discovery? |
| API-first application control | ARDA or other native providers / MCP | Can read-only observation be separated from authorized mutation? |
| Workspace and conversation | Sapience application layer | Can UI disconnect without implicitly cancelling or authorizing work? |

## First future interoperability experiment

Pin an AG-UI version and event subset. Map run start/end/error, text deltas, tool requests/results and state snapshots to native Agents events; keep HTTP/SSE in an optional adapter. Test an independent client, then assess OpenBot as a possible external workspace, including its backend and license requirements. Test disconnect/reconnect, bounded queues, cancellation, stale events, approval correlation and error propagation. Do not assume AG-UI itself supplies authentication, durable replay or authorization. Do not conflate tool requests with permission to execute.

## Boundaries

Prefer standards and independently implemented patterns over wholesale ports. No GPL code incorporation without compatibility review; no mandatory proprietary Intelligence dependency. No new library, ABI change, or inference/voice work is authorized by this note. Source-level audits, version pinning and independent interoperability tests remain outstanding. README descriptions are not runtime qualification.
