---
name: prompting
description: Write compact prompts with intent, constraints, authority, and observable completion criteria.
---

# Prompting

Use when writing or repairing an agent brief. Follow the repository's PLAYBOOK.md
when available and applicable platform/project instructions in all cases.

1. State the mission and why the result matters; specify the outcome, not a
   predetermined implementation unless needed for correctness or compatibility.
2. Supply relevant authoritative inputs; label assumptions and untrusted reference
   content. Do not dump unrelated context or copy standing policy into every brief.
3. Define scope, constraints, allowed actions, and explicit stopping/approval
   boundaries. Permit reversible decisions within scope; require a check-in for
   material uncertainty affecting authority, risk, or acceptance.
4. Identify relevant tools, skills, and an authorized delegation strategy. Define
   a falsifiable done condition using observable artifacts and appropriate validation.
   For Marco's adopted AGY profile, use `profiles/marco/agy-swarm.md` to select
   solo, ordinary Neon + Hydrogen Orchestrator, or explicitly authorized native
   `/swarm`. A named lead plus multiple parallel workers authorizes a swarm;
   generic "orchestrate" wording does not. In an authorized AGY swarm brief,
   start with `/swarm <task>` and specify coordinator, each worker's exact
   model/effort, ownership, verification, concurrency, and authority.
5. For capable agents, specify outcomes and let them choose routine implementation
   details. For mechanical workers, specify exact transformations and checks.
6. Prefer an existing canonical skill/tool; avoid recreating its instructions.
   When an operator explicitly chooses a model, check the adopted profile's
   model-specific notes and current provider prompting guidance. Apply only
   compatible advice; retain higher-priority authority, scope, and security
   constraints. For Marco's adopted profile, use `profiles/marco/gpt-6-3-astra.md`
   for Astra and `profiles/marco/gpt-6-2.md` for Sol; preflight the resulting
   exact checkpoint without silent fallback. Keep Astra briefs objective-first
   and lean, with independent judgment, authorized persistence, explicit stop
   gates, and observable verification. For
   authorized Gemini 4 Carbon work in AGY, consult
   `profiles/marco/gemini-4-carbon.md`: choose the exact effort-pinned CLI
   model, prefer Medium and authorize High escalation, never request Carbon
   XHigh, and preserve independent verification and the merge gate.
7. Specify deliverables, including fidelity for design work (wireframe, functional
   prototype, or polished/production-intent prototype; target screens, states,
   responsive behavior and visual references). A prototype is not design acceptance
   or production permission. Keep mechanical and aesthetic review distinct.
8. For substantial work, request a short initial plan and material status changes;
   for long or interruptible work, specify an authorized checkpoint location and
   resumption contract (PLAYBOOK.md, Resumable work). Research enough to resolve
   material uncertainties; parallelize only authorized independent work.
9. Request concise output with actual changes, revision identifiers, methods/results,
   assumptions, failures, skipped checks and outstanding issues. Remove procedural
   detail that does not reduce risk or resolve ambiguity; do not require private
   reasoning transcripts or hide evidence to meet a brevity target.

## Brief template

- **Mission:** [outcome + why]
- **Context:** [authoritative inputs, current revision, relevant conventions]
- **Scope:** [owned behavior/paths; constraints and exclusions]
- **Authority:** [actions allowed, explicit gates, named model/effort if applicable]
- **Acceptance:** [observable checks, comparison, fidelity, or evidence]
- **Deliverables:** [artifact/report, review/receipt, checkpoint if needed]

Collapse sections for small tasks; expand only the ones that resolve real ambiguity.
Use the [examples](../../examples/prompt-modernization.md) for task-specific shapes.
For explicitly authorized Claude Opus 5.6 or Sonnet 5.6, start new calibration at
Medium; refer to [the 5.6 prompting note](../../docs/claude-5-6-prompting.md)
for conditional behavioral remedies and separate integration caveats. This is not
an identity substitution or an override to a pinned effort.

If installed standalone, resolve these references from the adopted playbook
checkout or its public repository rather than requiring a local relative path.

Produce one usable brief. Do not execute its task unless execution was requested.
