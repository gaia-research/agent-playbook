# AGY native /swarm: opt-in roster and prompting

Effective operator decision: **2026-11-30**. Scope: Google Antigravity (AGY) App
and AGY CLI only. This is profile guidance for crafting and executing AGY
prompts, not native CLI configuration, a Pi integration, or automatic permission
to spend quota, merge, deploy, or change credentials.

## Choose the right AGY dispatch mode

| Operator request | Default mechanism |
| --- | --- |
| One agent or no delegation requested | Solo |
| Standard Neon + Hydrogen Orchestrator | Existing single-conversation planner/executor path; **not** `/swarm` |
| Explicit `/swarm`, or named coordinator **plus multiple parallel workers** | Authorized native `/swarm`, subject to preflight |

The word "orchestrate", a difficult task, or a request for a single assistant and
executor is **not** swarm authorization. Do not silently upgrade either default
mode into a swarm. Conversely, when the operator explicitly specifies parallel
workers (for example, "Neon lead with Hydrogen, Neon, and Carbon workers"), draft
an AGY `/swarm` prompt and retain the specified roster. **Hydrogen, Neon, and
Carbon are preferred examples, not an exclusive allowlist**. Any AGY model-picker
agent may serve as coordinator or worker when expressly selected and available,
including Claude Sonnet and Claude Opus. Explicit overrides win.

## AGY swarm dispatch contract

1. Begin the AGY App/CLI prompt with **`/swarm <task>`** when that mode is
   authorized. On supported builds, insert the slash command via the documented
   command picker; a literal prompt does not establish that a native swarm ran.
2. Name the coordinator and **each** worker, with its intended job, exact
   provider/model/effort where specified, files or read-only scope, acceptance
   evidence, and allowed actions. Prefer Hydrogen, Neon, and Carbon where they
   fit, but **do not constrain an authorized swarm to these three models**:
   Claude Sonnet, Claude Opus, and any other model exposed in the AGY picker
   can be coordinator or worker when explicitly authorized and preflighted.
   Assigning the same model to coordinator and a distinct worker is permissible.
3. Before dispatch, verify local `/swarm` availability, exact model and effort
   mapping in the current AGY runtime, credentials/permissions, quota, and
   allowed worker count. Do not assume the written brief or an inherited picker
   setting pins worker models automatically. Preserve Carbon's Low/Medium/High
   (no XHigh) and the operator's Neon/Hydrogen effort decisions. If identity or
   effort cannot be enforced, **stop the affected dispatch**; no silent fallback
   to a different model, solo, Orchestrator, or another agent mechanism.
4. Decompose into independent, non-overlapping work; use separate worktrees or
   scopes for conflicting writes. Coordinate through the native shared board;
   the AGY CLI can open it with `/swarm board`. The coordinator integrates and
   verifies all contributions; named workers and an in-swarm verifier are **not**
   a substitute for the separate independent reviewer required by the
   playbook/profile.
5. Limit parallel children to the operator's default of **four** unless explicitly
   overridden; account for verifier/monitor overhead and actual runtime
   capacity. Bound quota and iteration, preserve stop conditions, and keep PR,
   merge, preview, and production authority separate.
6. Report actual coordinator/worker model + effort used, board/verification
   evidence, tests, limits, remaining risk, and the canonical GitHub receipt
   when PR delivery is authorized. Do not claim a swarm ran based on a prompt.

## Example prompt for an explicitly authorized AGY swarm

Adapt effort values to the operator's **current explicit request** and local
preflight. This **illustrative preferred roster** is not mandatory: replace any
coordinator or worker with an explicitly authorized available AGY model, such as
Claude Sonnet or Opus. The example does not configure models or grant permissions.

```text
/swarm Implement [bounded mission] in [repository/branch].

Coordinator: Gemini 4 Neon [authorized effort]; integrate results and own DoD.
Workers (parallel, distinct assignments):
- Gemini 4 Hydrogen [authorized effort]: [mechanical implementation, owned paths].
- Gemini 4 Neon [authorized effort]: [separate investigation/implementation, owned paths].
- Gemini 4 Carbon [authorized effort]: [hard reasoning/architecture, owned paths].

Each worker: exact model/effort preflight; no silent substitution; separate
ownership; communicate decisions and verification on the native swarm board.
Respect four-child default concurrency, including verifier capacity where
controllable. Keep independent engineering review and all operator authorization
gates. Do not merge/deploy without permission.

Done: [tests, artifacts, review evidence, pushed PR + handoff when authorized].
```

## Sources and evidence boundary

- [Google Antigravity: Swarm (/swarm)](https://antigravity.google/docs/swarm/)
- [Google Antigravity: Teamwork mechanisms](https://antigravity.google/docs/teamwork/)
- [Google Antigravity: Choose a model](https://antigravity.google/docs/models)
- [Google Antigravity changelog](https://antigravity.google/docs/changelog)

Google documents `/swarm` as preview and quota-heavy, with named parallel workers
and a shared board. Worker models may be selected from the AGY model picker,
including supported partner models. Documentation was checked on 2026-11-30;
**no live AGY
swarm invocation or model pinning was tested** by this documentation change.
