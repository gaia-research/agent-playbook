# Handoff: five-rule audit clarifications (PLAYBOOK.md)

Date: 2026-12-06 | Scope: PLAYBOOK.md only.
Refs gaia-research/agent-playbook#8 and umbrella gaia-research/gaia-skill-tree#2668.

## Findings addressed

- **F1** (rule 3): "Independent review" was undefined. Added a definition to
  "Review jurisdiction and bounded convergence": independent means not the
  authoring agent session, worker or in-swarm verifier, and not the author's
  self-check; operator review or merge counts. Per the campaign lead's
  decision, no rule was added that acceptance requires a reviewer verdict (the
  owner's open decision).
- **F2** (rule 1): One sentence in "Completion": each validation claim names
  its command or inspection method; otherwise it is reported as inspected or
  unverified.
- **F3** (rule 5): One sentence in "Completion": a fix lands with the smallest
  durable guard (test/validator, else a written rule at one canonical home,
  referenced not copied), cited in the handoff.

## Implementation

Nine added lines in PLAYBOOK.md (including one blank separator), no new
section. README.md, roster.yaml and MEMORY.md are untouched (open PR #3
conflicts).

## Validation evidence

- `git diff --numstat` before the handoff commit: `9 0 PLAYBOOK.md`, so only
  PLAYBOOK.md changed, with no deleted or modified lines.
- Because nothing was deleted or modified, the delivery receipt block and the
  non-critical waiver paragraph are unchanged (inferred from the numstat).
- Docs-only change: no scripts or tests exist for it and none were run.

## Real-usage exercise

Read the edited sections in place with `sed -n` to confirm the sentences fit
their surrounding paragraphs. There is nothing executable to run.

## Not addressed

- F1 second half (acceptance requires reviewer verdict or operator waiver, and
  the MEMORY.md pointer): excluded by campaign decision.
- F3 optional stale-fact fixes (README feature-branch sentence, roster.yaml
  as_of): excluded by campaign decision to avoid conflicts with PR #3.

## Limitations

Wording-only change; nothing enforces the new sentences. Before/after failing
check is not applicable (no validator exists).

## Owner decisions

- Whether acceptance should require an independent reviewer verdict on a named
  SHA or an operator waiver.
- Whether to fix the stale README/roster facts after PR #3 lands.

Independent review: pending (separate reviewer, recorded by campaign lead).
