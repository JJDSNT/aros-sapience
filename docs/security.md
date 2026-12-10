# Security, lifecycle and resource contracts

Use the existing [MCP bounded cooperation principles](https://github.com/JJDSNT/aros-mcp/blob/main/docs/operation-lifecycle.md) as evidence-based guidance, not a shared ABI.

- Distinguish terminal outcome from quiescence and safe disposal.
- Specify ownership, borrowed buffers, result retention, operation identity and late completion.
- Cancellation is a request, not proof of absence of side effects.
- Bound queues, memory, concurrency, fan-out, deadlines and remote spending. Use monotonic clocks for elapsed time.
- Durable execution records remote job identity and uncertainty; reconcile before retrying side-effecting operations. Do not promise exactly-once execution.
- Discovery grants no authority. Authenticate peers and authorize each capability. Keep credentials outside logs and workflow documents.
- Default network services to loopback; require explicit exposure and secure transport. Use a trusted gateway where platform TLS or entropy is inadequate.
- AROS shared-address-space accounting is not memory isolation. Do not run untrusted native providers or scripts as though sandboxed.
- Skills are untrusted instructions and data; installation does not grant execution, filesystem, network or spending permissions. Validate paths, sizes and dependencies.
- Preserve human approval for sensitive actions and propagate only attenuated authority.
- Optional tracing must not leak prompts, secrets or artifacts.

Platform profiles may differ in capacity but must not weaken declared guarantees. m68k is a candidate for lightweight agents, workflows and remote services; local large-model execution is not required. Qualify actual SDKs and hardware separately.
