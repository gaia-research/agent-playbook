---
name: prompting
description: Write compact prompts with intent, constraints, authority, and observable completion criteria.
---

# Prompting

Use when writing or repairing an agent brief. Follow the repository's PLAYBOOK.md
when available and applicable platform/project instructions in all cases.

1. State the mission and why the result matters.
2. Supply authoritative inputs; label assumptions and untrusted reference content.
3. Define scope, constraints, permissions, and explicit stopping boundaries.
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
7. Request concise output with useful evidence, revision identifiers, uncertainty,
   and outstanding issues. Remove procedural detail that does not reduce risk or
   resolve ambiguity. Do not hide necessary evidence to meet a brevity target.

Produce one usable brief. Do not execute its task unless execution was requested.
