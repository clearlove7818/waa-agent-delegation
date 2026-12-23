# Maintaining waa-agent-delegation

Use this document for human maintenance. Do not link it from `SKILL.md`; it is not runtime instruction.

## Invariants

Every change must preserve these rules:

1. The primary agent chooses an actual delegation before this Skill activates; complexity or discussion alone is not enough.
2. Use exactly one executor type. Named-agent availability never grants authorization.
3. Keep capability, compatibility, authorization, and platform permission separate; delegation cannot expand them.
4. Subagents cannot dispatch another Agent/subagent/background/parallel executor or transfer artifact ownership.
5. Packets keep the six identity fields and one exact `assembly_type`; specialists use the temporary eight-part contract.
6. Keep the four uppercase failure labels unchanged. `RECORD_CONTRACT_ANOMALY` is evaluator-only.
7. Completion returns start with `ACCEPTED / <DONE | PARTIAL | FAILED>` and expose evidence, unknowns, and safe continuation when needed.
8. The primary agent remains responsible for reception, verification, synthesis, communication, and final acceptance; packet ownership stays with the artifact-version owner.
9. Evaluation is optional and separately authorized. Root `SKILL.md` is the semantic source; installation is separate.

## Placement rule for protocol text

Keep packet and return forms in `references/protocol.md`; keep only the minimum routing or role guidance in resident definitions. The protocol's defect floor may be repeated where it must survive a defective packet, but do not copy the full forms elsewhere.

## Change the smallest responsible layer

| Change type | Primary file |
| --- | --- |
| Trigger or exclusion behavior | `SKILL.md` frontmatter description |
| Stable delegation sequence or responsibility | `SKILL.md` |
| Task packet, prompt, return, or failure contract | `references/protocol.md` |
| Multi-subagent scheduling, isolation axes, and topologies | `references/multi-subagent.md` |
| Cross-platform discovery or shared fact | `references/platform-compatibility.md` |
| Native platform behavior | Corresponding `references/platform-*.md` |
| Human workflow or repository explanation | `README.md` or this file |
| Regression evidence | `evals/cases.md` |
| Machine-readable regression fixture | `evals/trigger-cases.json` |
| Structural conformance of fixture records | `evals/fixture_conformance_runner.py` |
| Codex UI wording | `agents/openai.yaml` |
| Dispatch-time packet rendering | `references/packet-template.md` |

Do not duplicate rules across runtime files. `references/packet-template.md` is the one sanctioned rendering; update its fenced blocks with the protocol and compare them byte for byte.

## Iteration loop

1. Reproduce or capture a concrete defect before changing behavior.
2. Change the smallest responsible layer and keep one semantic source of truth.
3. Keep evidence separate from behavior: `missing evidence` means no forward run, not a pass.
4. Refresh platform facts from official sources or direct runtime evidence; retain unknowns instead of guessing.
5. Run the affected structural and syntax checks, then inspect the diff for permission expansion, named-agent activation, automatic evaluation, or responsibility transfer.

Do not add fixed scores, KPIs, automatic review loops, or checks that cannot fail against a known positive. For `missing evidence`, retain `no forward run of this fixture` in the evidence text.

## Refresh platform evidence

Refresh platform claims only when they affect creation, handshake, continuation, reception, stopping, or runtime permission outcomes. Use official documentation, official source, or direct runtime evidence, and separate documented behavior from local observation. Do not maintain alternate discovery-path tables or undocumented low-level schemas.

## Validation checklist

- `SKILL.md` frontmatter, name, trigger boundary, and direct reference links are valid.
- `agents/openai.yaml`, YAML, JSON, Python syntax, and local Markdown links validate.
- All corresponding fenced blocks between `references/protocol.md` and `references/packet-template.md` (including the compact `R0` packet and combined single-turn return form) remain byte-identical; the four failure labels and three executor types are unchanged.
- `README.md` satisfies `doc-vibe-map` single-mother-doc structure: one unique `<a id="baseline"></a>` anchor below `---`, the exact physical stop line, and zero code literals, file paths, URLs, commit SHAs, version numbers, or Markdown links above `---`.
- Named agents still require current-task authorization; capability is not authorization.
- Packets retain the identity fields, input boundary, permission boundaries, and credential floor.
- Completion forms, evaluator-only anomaly status, ownership, and primary-agent responsibility remain intact.
- Platform maps do not claim unverified behavior and all four active maps remain reachable.
- Fixtures remain structural records; no runner path judges model behavior.
- No installer, hook, persistent Agent definition, credential, or real platform configuration was added.

Regression evidence and its current status live only in `evals/cases.md` and `evals/trigger-cases.json`; do not mirror case numbers or evidence state here.
