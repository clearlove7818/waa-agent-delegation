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

### Default private surface (`HARD_ISOLATED`)

- Never start, add to, or probe `swarm` autonomously. Default to task-level private `invoke_subagent`, which supports parallel private contexts and, where exposed, `Workspace: "inherit" | "share" | "branch"` to separate `READ_ONLY_SHARED` (`inherit`) from `ISOLATED_WORKSPACE_CLONE` (`share` or `branch`).
- Inspect diffs and integrate verified isolated workspace changes before teardown.
- **`K = 1` yield gate**: confirm primary-slot yield (emit at most one child call per turn and end the turn to wait for reactive wakeup) or fall back to `SOLO_FALLBACK` per [multi-subagent.md](multi-subagent.md).

### Active `/swarm` board surface (user-activated only, `SOFT_SHARED_BOARD`)

- **Activation & honest isolation grade**:
  - Use `swarm` ONLY when the user explicitly activated `/swarm` in the session.
  - Fresh board workers boot with only their own assignment brief, not prior board history, but the shared board remains accessible; always report board waves as `SOFT_SHARED_BOARD` and disclose any prior board posts.
  - Mark any post-submission wave non-blind; `PARTITIONED_SHARD` and `PRODUCE_THEN_FALSIFY` may cite completed `#seq` reports directly.
- **Universal `/swarm` worker packet fences (all topologies)**:
  - In every board-worker packet, forbid worker calls to `swarm` (`add` including `fork`, `status`, `models`, `model`, `kill`, `title`), `run_workflow`, `invoke_subagent`, `read_board(status=true)`, and `swarm_wait(mentions_only=false)`—preventing recursive helper spawning, roster probing, unassigned work hunting, and worker-side `swarm{action:"model"}` retries that violate [multi-subagent.md](multi-subagent.md)'s `429` zero-retry circuit-breaker.
  - Because `workspace: "inherit"` does not sandbox-disable write or command tools, enforce read-only bounds via explicit packet tool prohibitions plus coordinator diff/status verification.
- **Single-turn `R0` blind waves vs two-stage scoped continuation**:
  - *Single-turn blind waves (`ISOLATED_BLIND` and read-only shards)*: prefer private `invoke_subagent` (`HARD_ISOLATED`) when available; if dispatched to board workers, send one wave using compact `R0` single-turn packets **only when `R0`-eligible** (strictly read-only, zero-external-effect bounded `EXECUTION_SUBAGENT`), forbidding all `read_board` calls.
  - *Two-stage handshakes and delta continuations on `/swarm`*: Agy `swarm_wait` wakes workers with **only a `#seq` pointer and no message body**, so a blanket `read_board` ban deadlocks Stage 2 while unscoped `read_board` (`since` or default) leaks peer posts. Require Stage-1 parking via `swarm_wait(since=<last-seen-seq>, mentions_only=true)` and authorize **strictly scoped `read_board(seqs=[<coordinator-wakeup-seq>])`** solely to read the coordinator's release or continuation post (forbidding unscoped `read_board`, `since`, `status=true`, and any non-release `seqs`).
- **Board wakeup prefix, `[done]` suppression & mention-parser hygiene**:
  - Record the coordinator wakeup mention (for example, `@coordinator `) in `mandatory_reply_prefix` (plus `mandatory_reply_prefix_source` in full packets, or parenthetically in `R0`), place `ACCEPTED`, `ACCEPTED / <status>`, or the exact failure label immediately after that prefix on line 1 per [protocol.md](protocol.md), and explicitly suppress Agy's built-in `<swarm_worker>` `[done]` tag and any user-facing persona prefix.
  - Avoid bare `@` mention tokens (broadcast tags, peer names, group prefixes, or unquoted placeholders) inside packet or reply bodies—use plain prose (such as `"broadcast mentions"`) rather than literal `@` tokens, because backtick mention-parser suppression in `post_message` is unverified and unescaped tokens can error on placeholders or broadcast-wake parked or stopped workers.
- **`K = 1` scheduling, concurrent writers & destructive `kill` teardown**:
  - Under `K = 1`, dispatch at most one single-worker `swarm{action:"add"}` (`n=1`, omitting `tasks`) and immediately park the coordinator turn (`swarm_wait` or turn end) before the next dispatch.
  - Isolate concurrent board writers with `workspace: "share"` or `"branch"`.
  - Stop or tear down board workers via `swarm{action:"kill"}` (not `manage_subagents`); because `kill` permanently deletes `share`/`branch` workspaces, inspect, integrate, and verify workspace changes in the primary working copy before `kill` whenever safe (or disclose uninspected abort loss on emergency stop).
  - Because `kill` does not terminate worker-spawned helpers, confirm `swarm{action:"status"}` shows zero orphaned helpers after teardown.

## Runtime failures

- Missing task-level creation or continuation interface: `MISSING_CAPABILITY`.
- Sandbox or approval denial: `PLATFORM_PERMISSION_BLOCKED`.
- Available action outside Rules or current-task authorization: `CAPABILITY_OUT_OF_SCOPE`.
