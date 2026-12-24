# Packet template — dispatch-time rendering

Fill the slots; do not retype the blocks. This file renders the protocol's packet skeleton and return forms so a dispatcher assembles a packet by filling slots instead of transcribing structure. `references/protocol.md` is authoritative: any change to the skeleton, a form, or the defect rule lands in both files in the same change, and reception diffs this file's fenced blocks against the protocol's before accepting either. If the two disagree, the protocol wins and this file is the defect.

Usage:

1. Choose one packet shape and fill every `<...>` slot:
   - **Full two-stage skeleton** — default for state-changing, process-spawning, ambiguous, `TASK_SPECIALIST_SUBAGENT`, and `NAMED_AGENT` tasks, or any `EXECUTION_SUBAGENT` requiring a handshake.
   - **Compact read-only packet (`R0`)** — only for strictly read-only, zero-external-effect, bounded `EXECUTION_SUBAGENT` tasks governed by supplied rules or rubrics where the packet explicitly omits the pre-execution handshake.
   Risk sizing may compress detail, but never removes the six identity fields or `assembly_type`.
2. Expand only the detail that changes scope, evidence, permissions, verification, or return behavior.
3. Pair the packet with its matching return forms and always carry `required_form_defect_rule`:
   - Full two-stage skeleton: carry the acceptance-record form when a handshake is required, and carry the completion-return form.
   - Compact read-only packet (`R0`): carry the combined single-turn return form below (no acceptance-record form).
   - Both packet shapes: carry the blocked form below whenever `references/protocol.md` is not listed among the executor's readable inputs (regardless of `LIST_ONLY` vs `LIST_IS_START_DISCLOSE_BEYOND`), and keep the inline `pre_execution_failure_labels` entry in the packet.

## Skeleton (byte-identical to the protocol's)

```text
task_packet_version: <version>
task_id: <id>
assembly_type: EXECUTION_SUBAGENT | TASK_SPECIALIST_SUBAGENT | NAMED_AGENT
artifact_id: <id>
artifact_version: <version>
owner: <sole owner>

Purpose and objective: <why delegation is useful and one outcome>
Task items and deliverables: <bounded work and concrete outputs>
Minimum context: <listed trusted task-local inputs and context>
  input_boundary: LIST_ONLY | LIST_IS_START_DISCLOSE_BEYOND
Authoritative material and evidence: <sources, standards, evidence requirements>
Scope and permissions: <allowed actions, prohibitions, external effects>
  forbidden_actions: <universal floor plus task-specific prohibitions>
  version_control_boundary: <permitted actions and exact repository, path, branch, or ref targets; or none>
  release_deploy_boundary: <permitted release/deploy actions and exact environments or targets; or none>
Capability constraints: <required, forbidden, compatibility, exceptions>
Acceptance and verification: <quality and checks>
Return and exception protocol: <output, failure, handoff, handshake>
  mandatory_reply_prefix: <none or exact text>
  mandatory_reply_prefix_source: <not applicable or governing source and executor applicability>
  pre_execution_failure_labels: BLOCKED (missing input or conflicting contract) | MISSING_CAPABILITY (required capability absent/unreliable) | CAPABILITY_OUT_OF_SCOPE (outside Rules or task authorization) | PLATFORM_PERMISSION_BLOCKED (policy/sandbox/approval block)
  completion_return_form: <carried verbatim in this packet, or this protocol listed among the executor's inputs>
  acceptance_record_form: <carried verbatim in this packet, or this protocol listed among the executor's inputs; not applicable only when this packet permits the handshake to be omitted>
  blocked_return_form: <carried verbatim in this packet, or this protocol listed among the executor's inputs>
  required_form_defect_rule: A form this packet requires but neither carries nor lists among your readable inputs is a packet defect. Discovered before execution: return `BLOCKED` naming it, and do not start. If `blocked_return_form` itself is missing on a pre-execution stop, do not recurse — emit the exact root-cause label on line 1 (after any applicable mandatory prefix) and state Reason, Impact, Needed, and Handoff in plain prose. Discovered only after execution has begun: do not claim `BLOCKED` retroactively; disclose the defect and return `PARTIAL`. If you compose anything in place of a form you were not given, label it as composed and name what it was derived from.
```

## Compact read-only packet (R0 — handshake-free read-only EXECUTION_SUBAGENT only, byte-identical to the protocol's)

Use only for strictly read-only, zero-external-effect, bounded `EXECUTION_SUBAGENT` tasks governed by supplied rules or rubrics where the packet explicitly omits the pre-execution handshake. Never use for file or state writes, process or server execution, external requests, `TASK_SPECIALIST_SUBAGENT`, or `NAMED_AGENT`.

```text
task_packet_version: <version>
task_id: <id>
assembly_type: EXECUTION_SUBAGENT
artifact_id: <id>
artifact_version: <version>
owner: <sole owner>
objective_and_deliverables: <why delegated, bounded read-only analysis, concrete output shape>
inputs_and_standard: <trusted inputs and rubric/sources>; input_boundary: LIST_ONLY | LIST_IS_START_DISCLOSE_BEYOND
permissions_and_capabilities: read-only only (<required/forbidden tools or Skills, or none>); forbidden_actions: no writes, no process/server spawn, no external requests, no nested Agent/subagent/background/parallel dispatch, no ownership transfer, no credentials<, plus task-specific prohibitions or none>; version_control_boundary: none; release_deploy_boundary: none
verification_and_return: <verification checks and unknown handling>; mandatory_reply_prefix: <none or exact text> (<source/applicability>); handshake: omitted (low-risk read-only); pre_execution_failure_labels: BLOCKED (missing input/conflicting contract) | MISSING_CAPABILITY (absent/unreliable capability) | CAPABILITY_OUT_OF_SCOPE (outside Rules/task authorization) | PLATFORM_PERMISSION_BLOCKED (policy/sandbox/approval block); use combined_return_form (or blocked_return_form before execution) below or in listed protocol.md; required_form_defect_rule: A form this packet requires but neither carries nor lists among your readable inputs is a packet defect. Discovered before execution: return `BLOCKED` naming it, and do not start. If `blocked_return_form` itself is missing on a pre-execution stop, do not recurse — emit the exact root-cause label on line 1 (after any applicable mandatory prefix) and state Reason, Impact, Needed, and Handoff in plain prose. Discovered only after execution has begun: do not claim `BLOCKED` retroactively; disclose the defect and return `PARTIAL`. If you compose anything in place of a form you were not given, label it as composed and name what it was derived from.
```

## Acceptance-record form (byte-identical to the protocol's)

`ACCEPTED` must be the first status token on the message's first line, subject only to an applicable mandatory reply prefix, with no preamble, no separator, and no markup around it.

```text
ACCEPTED
Binding: task_packet_version=<...>; task_id=<...>; assembly_type=<...>; artifact_id=<...>; artifact_version=<...>; owner=<...>
Objective as understood: <restate the one outcome in your own words; do not copy the packet wording>
Excluded: <what you understand to be outside scope>
Contract as understood: inputs=<...>; input_boundary=<...>; evidence_and_standard=<...>; capability_and_permission_boundary=<...>; version_control_boundary=<...>; release_deploy_boundary=<...>; forbidden_boundary=<...>; return_contract=<...>
First actions: <the first two or three concrete actions you will take>
Taken on faith: <at most five packet-asserted facts you will act on without verifying>
Filled in: <non-material execution details you resolved and how; "none" only if genuinely none>
Authorization: <required for NAMED_AGENT; otherwise not applicable>
Pending platform approval: <none or specific approval>
```

## Blocked form (byte-identical to the protocol's)

Carry this form for both full and `R0` packets whenever `references/protocol.md` is not listed among the executor's readable inputs. Check packet consistency, required forms, capabilities, and permissions before reading task inputs or starting work; on a pre-execution stop, perform zero task reads or actions and place the exact root-cause label on line 1 immediately after any applicable mandatory reply prefix, with no preamble, no separator, and no markup around it (never collapse `MISSING_CAPABILITY`, `CAPABILITY_OUT_OF_SCOPE`, or `PLATFORM_PERMISSION_BLOCKED` into generic `BLOCKED`). If a defective packet triggers a pre-execution stop while omitting `Blocked form` itself, do not recurse — emit the exact root-cause label on line 1 (after any applicable mandatory reply prefix) and state Reason, Impact, Needed, and Handoff in plain prose without composing an unlabeled schema.

```text
<BLOCKED | MISSING_CAPABILITY | CAPABILITY_OUT_OF_SCOPE | PLATFORM_PERMISSION_BLOCKED>
Handshake: <BLOCKED, or not applicable when handshake was omitted; never use retroactively after Stage-1 ACCEPTED — return ACCEPTED / FAILED via completion_return_form naming the exact root-cause label in Outcome>
Reason: <missing input, contract conflict, capability gap, scope limit, or platform barrier>
Impact: <reliability effect and safe completed portion>
Needed: <minimum information, evidence, authority, capability, or platform change>
Handoff: <primary agent or specified recipient>
```

## Combined single-turn return form (handshake-free EXECUTION_SUBAGENT only, byte-identical to the protocol's)

Pair only with a handshake-free `EXECUTION_SUBAGENT` packet (such as `R0`). The first status token on the first line is `ACCEPTED / <DONE | PARTIAL | FAILED>`, subject only to an applicable mandatory reply prefix, with no preamble, no separator, and no markup around it; `delivery_status` on `Binding:` repeats the value after the slash exactly.

```text
ACCEPTED / <DONE | PARTIAL | FAILED>
Binding: task_packet_version=<...>; task_id=<...>; assembly_type=EXECUTION_SUBAGENT; artifact_id=<...>; artifact_version=<...>; owner=<...>; delivery_status=<DONE | PARTIAL | FAILED>
Taken on faith: <none, or packet-asserted facts acted on -> verified | still unverified | found false>
Filled in: <none, or non-material details resolved>
Outside-list reads: <none, or every source read beyond listed inputs under LIST_IS_START_DISCLOSE_BEYOND and why>
Definition conflict: <none, or quote conflicting resident-definition text vs governing-protocol text with sources; do not resolve>
Handoff: <primary agent or next handoff>
Safest next action: <not applicable for DONE; non-compounding continuation for PARTIAL; recovery/diagnostic for FAILED>
Requested-form substitution: <none, or unproduced form, falsehood reason, and in-scope substitute>
Outcome, deliverables, evidence, verification, and unknowns:
<domain findings and verifiable evidence>
```

## Completion-return form (byte-identical to the protocol's)

The first status token on the completion message's first line is `ACCEPTED / <DONE | PARTIAL | FAILED>`, subject only to an applicable mandatory reply prefix, with no preamble, no separator, and no markup around it; `delivery_status` repeats the value after the slash exactly. Once Stage-1 `ACCEPTED` has bound the executor, do not claim `Handshake: BLOCKED` retroactively if a Stage-2 continuation or gate fails before Stage-2 work starts — return `ACCEPTED / FAILED` (or `ACCEPTED / PARTIAL` when earlier in-scope deliverables were already verified) naming the exact root-cause failure label in `Outcome`, reconciling Stage-1 `Taken on faith` items, and giving a non-compounding `Safest next action`.

```text
task_packet_version:
task_id:
assembly_type:
artifact_id:
artifact_version:
owner:
delivery_status: DONE | PARTIAL | FAILED
Outcome:
Deliverables or changes:
Evidence:
Verification performed:
Faith reconciled: <for every Taken on faith item, state verified, still unverified, or found false; use none if there were no items>
Outside-list reads: <none, or every source read beyond the packet's listed inputs under LIST_IS_START_DISCLOSE_BEYOND and why it was needed>
Definition conflict: <none, or quote the conflicting resident-definition text and governing-protocol text with their sources; do not resolve the conflict>
Concerns or unknowns:
Handoff to primary agent:
Safest next action: <for PARTIAL, the continuation that will not compound the partial state; for FAILED, a recovery or diagnostic action when residual state or blind retry could cause harm; otherwise not applicable>
Requested-form substitution: <none, or the requested form not produced; why producing it would have been false; the in-scope substitute actually delivered>
```
