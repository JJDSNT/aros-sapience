# Pipeline coordination, backpressure and deadline-aware scheduling — exploratory research

2026-12-13. Research only; no new milestone, dependency, ABI or implementation authorization. Origin: TB4 streaming speech in aros-inference (generation → phonemization → synthesis → playback) and the owner's survey of conversational AI systems. Voice-specific references and their verification are in aros-inference `AI_context/research/2026-12-13-streaming-speech-references.md`.

## Observation

A streaming pipeline has producers of different speeds feeding a real-time consumer (audio playback, later video or actuators). In aros-inference every backend call is serialized by one library lock. Generation and synthesis therefore compete for the same execution, and audio continuity depends on when each piece of work gets the lock, not only on throughput.

## Considerations for future evaluation

- **Backpressure in time units.** Queues between stages should expose occupancy as time remaining for the consumer (seconds of audio), not as an item count. Producers can then be paced by it, as in LiveKit's `SentenceStreamPacer` (`min_remaining_audio`).
- **Separate responsibilities.** Keep segmentation, feed pacing, execution, buffering/continuity and presentation (playback, visual sync) separable, even when one module implements several. Each should be replaceable without changing the others.
- **Distinct completion events.** Treat end of input, end of production and end of presentation as distinct events, with their own cancellation and release rules.
- **Deadline or urgency hints.** A work item may carry its consumer deadline, as in VoxServe v2: first chunks and chunks near their playback deadline run at high priority. Any such mechanism must be client-neutral: a library feature for every consumer, not specific to KITTY or speech. It must respect safe scheduling points (generation slices), switching cost and fairness between library clients, and extend to heterogeneous compute when more than one execution resource exists.
- **Measure before scheduling.** First quantify contention: the generation slowdown while synthesizing, and underruns that coincide with pending work of another kind. Only then decide whether priority or deadlines are worth their complexity.
- **Adaptive buffering.** Derive target buffer levels from observed producer timing and underruns, in the style of WebRTC NetEq's delay manager, rather than from constants tuned for one model or guest.

## Placement

aros-inference: TB4/TB5, VO2/VO3/VO10 and the heterogeneous-compute research. Agents and Flow may reuse the same principles for any pipeline with a real-time consumer. No roadmap change; no scheduling change to inference.library is proposed now.
