# Agy Runtime Map

Use this map only when the active harness is Agy. Apply the shared dependency handoff and task contract from [protocol.md](protocol.md), plus [multi-subagent.md](multi-subagent.md) when coordinating `N >= 2` subagents; this file maps them to Agy's default private-context task-level subagent surface (`invoke_subagent` / `send_message` / `manage_subagents`), which provides `HARD_ISOLATED` child conversations isomorphic with Codex, Claude Code, and OpenCode.

Session Agent selection and task-level subagent invocation are different operations. Use the task-level interface for delegation and keep the packet self-contained.

## Native flow

| Delegation action | Agy behavior |
| --- | --- |
| `EXECUTION_SUBAGENT` | Create one bounded executor in a private conversation through `invoke_subagent` (the active task-level subagent interface). |
| `TASK_SPECIALIST_SUBAGENT` | Send the task-scoped specialist contract through `invoke_subagent` or an available transient specialist interface. |
| `NAMED_AGENT` | Invoke the exact authorized child Agent through the task-level interface; a session Agent selection alone is not delegation. |
| Required handshake | When the shared protocol requires a handshake, require a parent-visible `ACCEPTED` or blocked return and inspect it before execution. |
| Continue original executor | Continue the same conversation through `send_message` (the active continuation interface). If its identity cannot be preserved, return `MISSING_CAPABILITY`; a terminated target requires a new packet. |
| Receive results | Receive the task-level return in the primary session and preserve the packet identity. |
| Stop unsafe work | Use `manage_subagents` (the active task-management control). A terminated target is unavailable and requires a new packet. |

## Multi-subagent and active /swarm board surface

- **Default private surface (`HARD_ISOLATED`)**: never start, add to, or probe `swarm` autonomously. Default to task-level private `invoke_subagent`, which supports parallel private contexts and, where exposed, `Workspace: "inherit" | "share" | "branch"` to separate `READ_ONLY_SHARED` (`inherit`) from `ISOLATED_WORKSPACE_CLONE` (`share` or `branch`). Inspect and integrate isolated workspace changes before teardown.
- **Active `/swarm` board (user-activated only)**: use the `swarm` shared message board ONLY when the user explicitly activated `/swarm` in the session.
  - `PARTITIONED_SHARD` and `PRODUCE_THEN_FALSIFY`: may reference completed board `#seq` reports directly during coordination or falsification handoff.
  - `ISOLATED_BLIND`: prefer private `invoke_subagent` (`HARD_ISOLATED`) when available. If dispatched to board workers instead, send the blind roles in one wave using compact `R0` single-turn packets with explicit prohibitions against `read_board`, peer or broadcast mentions, and `swarm add`, and report `SOFT_SHARED_BOARD` (mark any post-submission wave non-blind and disclose any prior peer posts on the board).
  - Board wakeup prefix mapping: when dispatching board workers under an active `/swarm` session, record any required board wakeup prefix in `mandatory_reply_prefix` and `mandatory_reply_prefix_source`, and place `ACCEPTED / <status>` (or the exact failure label) immediately after that prefix on line 1 per [protocol.md](protocol.md).
  - Concurrent board writers: use `workspace: "share"` or `"branch"` for write isolation, and inspect, integrate, and verify worker output in the primary working copy before `kill` (which deletes isolated share or branch workspaces).

## Runtime failures

- Missing task-level creation or continuation interface: `MISSING_CAPABILITY`.
- Sandbox or approval denial: `PLATFORM_PERMISSION_BLOCKED`.
- Available action outside current-task authorization: `CAPABILITY_OUT_OF_SCOPE`.
