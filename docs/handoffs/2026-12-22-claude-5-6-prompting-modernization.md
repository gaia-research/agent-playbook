# Handoff: Claude 5.6 prompting modernization

Date: 2026-12-22 | Status: READY FOR REVIEW (documentation delivery only).
Base inspected: `bbe85f45fdaed98863e83c9a5122bd9d2441dc01`.

## Implementation

- [Playbook](../../PLAYBOOK.md), [memory ingestion](../../MEMORY.md) and the
  two existing skills now distinguish outcomes, context, authority, scope,
  observable acceptance and evidence; add proportionate research, authorized
  initiative and resumable checkpointing. No new skill/runtime.
- [Prompting skill](../../skills/prompting/SKILL.md) owns the brief template,
  including explicit design fidelity; [orchestrate](../../skills/orchestrate/SKILL.md)
  retains mode/ownership/identity and resource preflight.
- [Claude 5.6 note](../claude-5-6-prompting.md) records the five supplied
  Anthropic sources, candidate calibration, conditional behavior guidance,
  rejected publish-first behavior, and separate API integration considerations.
- [Profile](../../profiles/marco/PROFILE.md) and model registry annotation
  document Medium as a starting point for explicitly selected 5.6 evaluations,
  **without active alias, checkpoint, provider, role or existing effort changes**.
- [Examples](../../examples/prompt-modernization.md) compare seven assignments;
  [checkpoint](../../examples/checkpoint.md) defines live reconciliation after
  interruption. Updated task/review examples use existing canonical links.

## Validation and evidence

Read all tracked Markdown and YAML at the named base using GitHub file fetch;
reviewed the historical handoffs for governance decisions (no separate ADR
directory exists at this revision). Opened the release and both prompting and
migration guides on 2026-12-22. Read open PR #10's changed paths/patch: Astra 6.3
succession is an independent, pending change; model/effort pins and its target
succession paragraph are preserved rather than copying old or competing policy.

Static checks using JavaScript against fetched base and proposed file content:

- PASS: 49 relative path references in the initial changed files resolve;
  no missing targets. The new handoff links point to the listed repository paths.
- PASS: canonical review, boundaries, and GitHub delivery sections unchanged
  byte-for-byte; profile review/naming/delivery section unchanged; roster not
  edited; complete original model registry preserved byte-for-byte before appended
  comments; existing succession stanza unchanged. No deployment or memory writes.
- PASS: original two skills retained; no new installer, model aliases or runtime.
- PASS: no trailing whitespace or missing final newlines in proposed content.
- PASS: seven comparative static walkthroughs (three actual repository examples,
  four expressly labeled reconstructions). Whitespace-delimited word count
  723 → 514 (approximately 29% shorter);
  each preserves the stated model/effort, scope, permissions, review, deliverables
  and acceptance where applicable. Human/independent review of these judgments
  remains pending. This is a length measure, not a token-cost or outcome benchmark.

Git clone in the local executor failed certificate validation; no TLS bypass was
attempted. Used the connected GitHub API for repository reads and branch delivery.
No local git diff check or YAML parser executed; the active YAML content is
unchanged (only comments added). No live model dispatch, code evaluation, provider
certification, independent reviewer execution, or actual operational rollout.

## Unresolved decisions and limitations

1. Whether to adopt Opus/Sonnet 5.6 as active successors, and when/where. This
   PR deliberately does not change the observed Opus 5.5 mapping or add active
   Sonnet aliases. Model access, effort values, fallback guarantees and data
   retention must be preflighted for each route.
2. Whether Medium should eventually override the existing MAX/HIGH planner
   preference for eligible 5.6 assignments. For now it is the unpinned
   evaluation starting point; explicit pins and standing policies prevail.
   Run the controlled calibration plan before changing the defaults.
3. Existing prior owner decision (2026-12-06 handoff): whether a universal
   acceptance rule requires reviewer verdict on named SHA or operator waiver.
   Not changed; preserve all existing independent-review requirements.
4. Pending Astra succession PR #10 may require a straightforward rebase of the
   prompting/profile/README edits; do not undo its authorized GPT-6.3 Astra
   succession or alter Sol 6.2. Neither PR is merged by this task.
5. Checkpoint location, retention and automated safeguards are project/harness
   decisions; select approved task-local storage and enforce action idempotence
   where supported. No persistent memory or runtime changes are authorized.

Independent review remains pending. Scope ends with pushed documentation and PR;
do not merge or deploy.
