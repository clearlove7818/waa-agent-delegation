# OpenCode Runtime Map

Use this map only when the active harness is OpenCode. Apply the shared dependency handoff and task contract from [protocol.md](protocol.md), plus [multi-subagent.md](multi-subagent.md) when coordinating `N >= 2` subagents; this file maps them to the active native foreground subagent interface exposed by the installed OpenCode version (for example, `task` as directly observed on OpenCode `1.18.20`). Use only the tool name and continuation parameter actually exposed at runtime, and do not assume cross-version naming guarantees.

## Native flow

| Delegation action | OpenCode behavior |
| --- | --- |
| `EXECUTION_SUBAGENT` | Create one bounded executor through a foreground call on the active native subagent interface (e.g., `task` where exposed). |
| `TASK_SPECIALIST_SUBAGENT` | Select an available task-scoped Agent through the active native interface and include the specialist contract in the packet. |
| `NAMED_AGENT` | Create the exact authorized configured Agent through the active native interface. |
| Required handshake | When the shared protocol requires a handshake, make a foreground call for `ACCEPTED` or a blocked return and inspect it. If the active surface provides no resumable target identifier for the second turn, return `MISSING_CAPABILITY` rather than skipping the gate. |
| Continue original executor | Resume the same target using the exact resumable identifier returned by the active surface (e.g., `task_id` on `task`); a fresh call without it creates a separate context. If that identifier is unavailable or the original target is gone, return `MISSING_CAPABILITY` for required two-stage handshakes or issue a new packet rather than claim continuation. |
| Receive results | Treat the foreground subagent return as evidence for primary-agent inspection and preserve packet identity. |
| Multi-subagent & workspace isolation | Each fresh foreground call without a continuation identifier runs in a separate private context (`HARD_ISOLATED`). When blocking foreground execution confirms primary-slot yield (issuing at most one child tool call per assistant turn and waiting for its completion before the next), it supports `SERIAL_ISOLATED_RELAY` under `K = 1`; otherwise withhold `K = 1` dispatch per [multi-subagent.md](multi-subagent.md). Do not assume parallel fan-out or isolated worktrees unless exposed by the active version; use `READ_ONLY_SHARED` or `PARTITIONED_SINGLE_WRITER` otherwise. |
| Stop unsafe work | Withhold continuation before execution or use an active cancellation control and confirm that execution stopped. |

## Runtime failures

- Missing active native subagent interface, selected Agent, or required resumable target identifier: `MISSING_CAPABILITY`.
- Platform permission or approval denial: `PLATFORM_PERMISSION_BLOCKED`.
- Available action outside Rules or current-task authorization: `CAPABILITY_OUT_OF_SCOPE`.
