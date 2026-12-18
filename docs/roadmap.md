# Roadmap and evidence

This is a coordination document, not authorization to change existing delivery plans.

## Existing baseline

- [Inference roadmap](https://github.com/JJDSNT/aros-inference/blob/main/docs/roadmap.md) reports E1–E5 complete within documented hosted profiles; voice VO0–VO13 is a separate authorized track. E7 services remain optional. E7g/E7h already anticipate independent workflow execution and a bounded ComfyUI adapter.
- [Agents](https://github.com/JJDSNT/aros-agents) README reports D1–D3 accepted and D4 pending; the Inference roadmap reports D4 accepted at 4e9bdb9 in hosted loopback. Reconcile against acceptance evidence before publishing a definitive status.
- [MCP](https://github.com/JJDSNT/aros-mcp) documents native client/server, DNS-SD, providers and experimental TLS/token support. Public ABI and protocol conformance are not established; tested m68k lacks entropy for TLS.
- Flow is new; no implementation is claimed.

## Proposed sequence

1. Establish this reference architecture and resolve evidence discrepancies.
2. Specify Flow graph semantics, provider contracts, resource ownership and minimal native acceptance tests. Study ComfyUI, LangGraph, Temporal and Open Workflow before choosing serialization.
3. Preserve current component roadmaps. Evaluate optional integration through existing APIs and real consumers such as Pestinha.
4. Qualify local and remote providers, A2A client/server, AG-UI and Agent Skills incrementally; evaluate independent A2UI rendering.
5. Add durable job recovery, artifact transfer and optional service discovery based on measured needs.
6. Build Flow Studio after the graph engine and provider contracts are proven.
7. Consider repository/library renames only with explicit migration plans and compatibility review.

Open decisions: stable ABI, shared transport reuse, tensor interchange, graph serialization, persistent store, service identities, platform limits, protocol versions and conformance tests. No new common runtime dependency is mandated.

## Deferred application research — AI Preferences

Evaluate a native Zune/MUI preferences experience for shared AI capability profiles, wake words and vocal identity, using the [AI Preferences proposal](ai-preferences.md) and existing Inference Voice/training milestones. Investigate native Test/Use/Save/Cancel semantics, headless provider contracts, privacy and independent consumers before selecting persistence or packaging. This is not a new Express gate or implementation authorization.

## Suite release track (proposed)

After component acceptance evidence is available, specify pinned manifests and artifact contracts, qualify integration and compatibility gates, prototype nightly assembly, then qualify installation and stable release promotion. See [release engineering](release-engineering.md), [distribution](distribution.md), [compatibility](compatibility.md) and [integration testing](integration-testing.md). Flow and NodeGraph design foundations are published; implementation is not claimed. This track does not change component roadmaps.
