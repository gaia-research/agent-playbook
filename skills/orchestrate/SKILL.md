---
name: orchestrate
description: Route and coordinate bounded agent work with explicit ownership, cost, and verification.
---

# Orchestrate

Use for a task that benefits from coordination. Obtain mission, constraints,
authority, definition of done, and any adopted profile. Read the repository's
PLAYBOOK.md when available; this procedure also works as a standalone skill.

1. Separate coordination from execution. Keep small tasks with the lead. If
   delegation is permitted, define roles: planner decomposes; scout researches;
   worker implements; reviewer independently verifies; advisor recommends; lead
   integrates and owns acceptance.
2. Select the lowest verified capable tier, then concrete model and supported
   effort. Minimize expected cost per verified successful outcome, including latency,
   retries, and verification. Select provider, model, effort, permissions, and role
   explicitly; capability and effort are not operational authority. For explicitly selected Claude 5.6
   models, consult the [calibration note](../../docs/claude-5-6-prompting.md);
   a new Medium evaluation does not change pinned effort or planner defaults.
   Without a verified roster, ask for a mapping or use the authorized lead.
3. For substantial Pi fan-outs, use `@parke.dev/pi-subagent` with `action: "plan"`
   where the installed version supports it. Inspect the resolved plan before
   launching; if unavailable, perform equivalent read-only checks without guessing
   dispatch syntax. Before Pi subagent dispatch, inspect the installed integration/version, actual
   agent definitions, resolved provider/model/effort, access, tools, isolation,
   concurrency, budgets, and fallback behavior. Confirm requested identities are
   available. Do not treat a package name or template as runtime proof.
4. For an adopted AGY profile, read `profiles/marco/agy-swarm.md` before team
   dispatch. Native `/swarm` is available only for an explicitly authorized
   multi-worker roster or explicit `/swarm` direction; it is never the implicit
   meaning of "orchestrate". Otherwise use solo or the ordinary single-conversation
   Neon + Hydrogen Orchestrator, as authorized. For swarm work, pin coordinator
   and worker model/effort identities, use a shared board and bounded independent
   scopes, verify the installed CLI/App supports the command, and retain independent
   review and operator release gates. Never silently switch execution mechanisms.
5. For any harness, reject silent fallback or escalation. Honor operator overrides;
   explicit specialist requests fail closed. Never change credentials implicitly. A missing identity, unsupported effort,
   or changed billing route needs a visible diagnostic and an authorized choice.
6. Give each child a bounded objective, owned files or read-only scope, inputs,
   allowed actions, budget, stopping boundary, and evidence contract. Name agents
   according to the adopted profile. Bound parallelism to independent work and
   available capacity; isolate overlapping writes or serialize them. Parallel test
   shards must be independent and resource-bounded; never skip required checks.
   Track dependencies, ownership, and approvals; checkpoint handoffs and reconcile
   live state before restarting a child or repeating a side effect.
7. Inspect results and integrate deliberately. Escalate uncertainty with evidence
   and a concrete proposed change. Stop at the agreed boundary. Distinguish a
   completed child task from completion of the overall objective.

Return decisions, actual identities and efforts used, validation methods/results,
assumptions, skipped checks, unresolved work, and checkpoint location if applicable.
Never install integrations or widen merge/deployment authority merely to finish a task.

For adopted profiles, apply their concurrency and planner-effort defaults only
where supported. Without one, set an explicit bounded concurrency before launch.
For GitHub delivery or review, read the canonical PLAYBOOK.md section “GitHub
delivery and independent review.” If installed alone, obtain that public document
from the adopted playbook checkout or repository URL; do not invent its receipt.
This reference requires no Pi setup and grants no merge/deployment permission.
