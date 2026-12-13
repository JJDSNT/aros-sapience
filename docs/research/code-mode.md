# Code Mode and programmable agent execution

Date: 2026-12-12

**Status: research reference only — outside the roadmap.** This note is not an ADR, backlog item, implementation commitment, new pillar, ABI proposal or release dependency. Existing priorities remain unchanged.

## Reference architecture

Cloudflare Code Mode lets models generate JavaScript that composes authorized tools rather than requesting every intermediate operation through inference. Tool definitions can be discovered progressively; schemas can be represented as TypeScript declarations. The executor runs composition logic while a trusted host dispatches capabilities and retains credentials. Client-side MCP composition, server-side MCP code tools and OpenAPI gateways are possible deployment patterns. MCP remains an interoperability protocol, not a scripting runtime.

Potential benefits are reduced catalog context, fewer inference round trips, local filtering and aggregation, and reusable programs. Cloudflare's reported catalog reduction from approximately 1.17 million to 1,000 tokens is a catalog-specific example, not an end-to-end benchmark or an AROS performance claim. Small models may struggle to generate reliable code.

A conceptual executor contract accepts source, authorized providers and execution limits, returning structured results, errors and logs. Discovery, policy, approval, persistence and replay can be managed outside the disposable interpreter. Replay requires deterministic inputs, versioned contracts, effect tracking and idempotency; it does not guarantee exactly-once external effects.

## Potential relevance to Sapience

- Inference generates code; Agents (agents.library, per the current suite naming) owns agent decisions and lifecycle.
- MCP supplies interoperable tool discovery and invocation; Flow supplies explicit typed workflows and durable orchestration.
- A programmable executor could be consumed by Agents and Flow without embedding a language engine into either or modifying MCP semantics.
- Native providers could expose selected Exec message-port services, ARexx commands, DNS-SD discovery, ARDA diagnostics, Passarela queries and registered workflows. These are illustrative integrations, not existing APIs.
- A Flow node could execute a program, and a program could invoke an authorized workflow. Avoid duplicating Flow's durable execution or Agents' policy/lifecycle responsibilities.
- Local, hosted and remote execution could share a contract. A remote isolated executor may be valuable for security as well as performance.
- ARexx is a historical analogue and potential provider, not something to replace. Discovery and typed contracts would require adapters.

A separate execution.library was discussed as a possible name only; no new library or repository is proposed for adoption here.

## Engine candidates

QuickJS and QuickJS-NG are preliminary candidates because of modern JavaScript, promises/async-await, C embedding, custom allocation, memory and stack limits, interrupt handlers and pending-job processing. Relevant QuickJS APIs include JS_NewRuntime2, JS_SetMemoryLimit, JS_SetMaxStackSize, JS_SetInterruptHandler, JS_NewCFunction and JS_ExecutePendingJob. An asynchronous bridge must integrate pending jobs, cancellation and provider completion with native IPC.

Duktape, MuJS, JerryScript, Lua, WAMR and V8 are alternatives or complementary engines with different language, footprint and portability trade-offs. No AROS port, build, ABI, footprint or license compatibility has been qualified in this research.

## Security and recovery

Expose only explicitly authorized capabilities; omit unrestricted filesystem, network, FFI and native pointers. Validate arguments and results at the trusted dispatcher, enforce per-run memory, stack, time, call-count and output limits, and propagate cancellation. Tool results are untrusted data. Credentials stay outside the interpreter. Approval must bind to the actual operation and arguments.

Logical isolation and resource limits are not equivalent to memory isolation. Separate Exec tasks do not by themselves establish a security boundary on AROS. Hosted or remote execution would need independent isolation qualification. A compromised interpreter must not be assumed contained.

For durable execution, record calls, results, approvals and effects; account for nondeterminism, crashes between external effects and journal writes, and replay divergence. Never blindly repeat a mutating operation.

## Questions for future research (not milestones)

1. Inventory existing AROS/Amiga interpreters and qualify candidate ports, licenses and resource footprints.
2. Inspect upstream Code Mode executor/provider contracts and reusable components at pinned revisions.
3. Compare existing Agents, Flow and MCP contracts before introducing abstractions.
4. Evaluate isolation and asynchronous native IPC, local and remote.
5. If ever authorized, use read-only ARDA or DNS-SD/MCP discovery as a bounded proof of concept.
6. Compare ordinary tool calling, progressive discovery and programmatic execution using real token, latency, memory and correctness measurements.

No implementation, tests or repository integration beyond this research note have been performed.

## References

- [Cloudflare Code Mode](https://developers.cloudflare.com/agents/tools/codemode/)
- [Cloudflare Code Mode architecture](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/)
- [Cloudflare Agents SDK / Code Mode source](https://github.com/cloudflare/agents/tree/main/packages/codemode)
- [Cloudflare API catalog example](https://blog.cloudflare.com/code-mode-mcp/)
- [QuickJS](https://bellard.org/quickjs/)
- [QuickJS-NG](https://github.com/quickjs-ng/quickjs)
- [CodeAct research](https://arxiv.org/abs/2402.01030)
- [MCP](https://modelcontextprotocol.io/)

References are research leads; upstream versions, exact API contracts and claims require revalidation before adoption.
