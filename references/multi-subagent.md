# Multi-Subagent Coordination

Load ONLY when coordinating `N >= 2` subagents or evaluating multi-subagent isolation, scheduling, or adversarial verification across Codex, Claude Code, Agy, and OpenCode. Single-subagent delegations (`N = 1`) skip this file.

All single-packet identity, permission, no-recursion, and primary-agent reception rules in [protocol.md](protocol.md) apply to every child. Each child still holds one `owner`, one `artifact_version`, and zero nested-dispatch authority. Use [platform-compatibility.md](platform-compatibility.md) and the active platform map to match these rules to exposed runtime surfaces.

## Three orthogonal axes — decouple isolation from concurrency

Select each axis independently instead of treating parallel execution as a prerequisite for isolation.

### 1. Context isolation

- `HARD_ISOLATED`: fresh private subagent conversation with zero peer visibility before initial submission.
- `SOFT_SHARED_BOARD`: shared message board where peer posts can become visible. Requires explicit packet fences prohibiting peer reads before submission and honest disclosure if prior peer posts already existed on the board.

### 2. Execution concurrency

- `PARALLEL_FANOUT`: multiple active children execute concurrently within host and quota ceilings.
- `SERIAL_ISOLATED_RELAY`: children execute sequentially in fresh private contexts (for example, foreground blocking calls or `K = 1` primary-slot yield). Preserves `HARD_ISOLATED` blind review, differing only in wall-clock latency.

### 3. Workspace write isolation

- `READ_ONLY_SHARED`: zero workspace writes; uses a compact `R0` single-turn packet when the child is a low-risk, bounded `EXECUTION_SUBAGENT`.
- `PARTITIONED_SINGLE_WRITER`: disjoint file or target write locks per packet, cross-module interfaces frozen before dispatch, and no concurrent shared builds, test runners, or bound ports.
- `ISOLATED_WORKSPACE_CLONE`: platform worktree, shared-repo working copy, or isolated branch clone that the primary agent inspects, integrates, and verifies before teardown.

## Unified N / K scheduling, K = 1 yield gate & elastic quota

- **`N` (subagent budget)**: cumulative distinct subagents dispatched across the task, excluding the primary agent. Same-target continuation costs `0` new `N`; failed or cancelled launches consume `1` `N` and never replenish.
- **`K` (request concurrency ceiling)**: maximum active upstream LLM requests in flight simultaneously, including the primary agent.
- **`K = 1` primary-slot yield gate**:
  - Allow serial child dispatch at `K = 1` ONLY when the active host yields or parks the primary agent's LLM request while the child runs (`0` active parent request in flight). Under `K = 1`, emit at most one child tool call per assistant turn and wait for its completion before issuing the next.
  - If primary-slot yield cannot be confirmed on the active surface, withhold dispatch and fall back to solo execution plus an adversarial self-check.
  - Disclose both the fallback reason and the fact that prompt-level scheduling is cooperative discipline rather than a physical upstream rate-limiter.
- **`429` circuit-breaker**: halt all remaining dispatches immediately on any `429` or upstream rate-limit response with zero concurrent retries. The primary agent covers remaining read-only items solo or pauses safely and discloses unexecuted scope.
- **Host-aware elastic fan-out**: when the user authorizes multi-subagent collaboration without pinning `N`:
  - Parallel hosts fan out the selected orthogonal roles in one wave within `K`.
  - Serial-only hosts (`1` active child at a time) default to the Top 2 highest-risk orthogonal roles—using compact `R0` single-turn packets only when `R0`-eligible (strictly read-only, zero-external-effect bounded `EXECUTION_SUBAGENT`), and full two-stage packets otherwise—unless the user explicitly asks for full coverage.

## Scout-once snapshot & three standard topologies

### Scout-once snapshot

Before fanning out, the primary agent captures shared repository facts, a bounded file index, or a canonical fingerprint once and passes that compact snapshot inline in each packet so `N` workers do not redundantly cold-scan the workspace.

### `ISOLATED_BLIND`

- Pass the verbatim user prompt, the shared snapshot, and one orthogonal lens or axis per worker (`R0` single-turn when read-only bounded `EXECUTION_SUBAGENT`).
- Enforce zero peer visibility before initial submission.
- Report the deliverable together with the achieved isolation grade: `HARD_ISOLATED | SOFT_SHARED_BOARD | SOLO_FALLBACK`.

### `PARTITIONED_SHARD`

- Partition non-overlapping targets across workers with explicit per-packet boundaries.
- Read-only shards use compact `R0` single-turn packets when eligible; write shards require full two-stage packets paired with `PARTITIONED_SINGLE_WRITER` or `ISOLATED_WORKSPACE_CLONE`.

### `PRODUCE_THEN_FALSIFY` (`(N - 1) + 1`)

- On high-stakes work with `N >= 3`, reserve 1 uninvolved clean subagent to attempt falsification of Phase-1 claims: check evidence and line accuracy, severity inflation, missed counterexamples, and unchallenged assumptions.
- Omit static peer-to-peer debates when no new facts exist (prevents sycophantic convergence).
- Continue an existing child ONLY when new factual evidence or an incremented post-fix `artifact_version` requires delta verification.
- This falsifier is an ordinary `EXECUTION_SUBAGENT` within the current authorized multi-subagent budget; it never auto-starts `INDEPENDENT_EVALUATION`, `EVALUATOR_OPTIMIZER_LOOP`, or a named evaluator (`references/evaluation.md` still requires separate explicit authorization).

## Integration and disclosure floor

- Every child return still goes through primary-agent reception in [protocol.md](protocol.md); matching identity, verifying cited evidence, and preserving `owner` remain mandatory for every wave.
- Do not silently upgrade an isolation grade: disclose any fallback to `SOFT_SHARED_BOARD`, `SOLO_FALLBACK`, serial relay, or rate-limit truncation alongside the integrated result.
- When `ISOLATED_WORKSPACE_CLONE` is used, inspect diffs and run required verification before integrating or tearing down any child workspace.
