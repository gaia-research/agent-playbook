# Marco's personal profile

Established operator defaults, dated 2026-11-08. Source: the explicit recovery
brief's memory bridge. Adopt only with consent; operator overrides take precedence.
These preferences are configurable, not universal model-ranking claims.
[PLAYBOOK.md](../../PLAYBOOK.md) owns portable policy and GitHub delivery/review.

## Routing and roles

Optimize expected cost per verified successful outcome. Prefer capable lightweight
agents for routine execution and stronger models for architecture, synthesis, and
difficult reviews. Avoid coordination ceremony that costs more than the work.
Use lead, planner, scout, worker, reviewer, and advisor roles with clear ownership.
Default maximum subagent concurrency is **four**, unless explicitly overridden.
Planners prefer **MAX when supported, otherwise HIGH**; other roles use workload-
appropriate effort. Unsupported settings are not permission to silently substitute.

Preferences: Gemini 4 Hydrogen for economical leadership/scouting/routine work;
Claude Haiku for narrow low-cost execution; authorized Claude Opus for difficult
planning, architecture, and synthesis; Sol for architecture-heavy reasoning;
Luna and Terra for verification/review; Gemini 4 Neon for designated escalation
or independent review; Gemini 4 Carbon for separately authorized frontier
architecture, research, coordination, and deep audit. DeepSeek API remains a
provider option. Verify access and capabilities at use time.

Operator checkpoint succession (2026-12-12): **GPT-6.3 Astra (`gpt-6.3-astra`) replaces GPT-6.2 Astra globally** wherever Astra is already selected. GPT-6.2 Sol remains the active Sol checkpoint following the 2026-11-18 decision. This changes identity within the authorized family, not provider, effort, role, billing, or authority. Preflight each actual route and fail closed; no automatic fallback to older Astra or other models. See [Astra 6.3 guidance](gpt-6-3-astra.md) and [Sol 6.2 / historical succession](gpt-6-2.md).

Operator Gemini roster update (2026-11-24): **Gemini 4 Carbon** (`gemini-4-carbon`) is an
additional **AGY/Antigravity** frontier reasoning route, not a global replacement.
Use Carbon Medium as the default within its authorized frontier role; raise to High
only for complex multi-repository architecture, subtle debugging, rigorous research,
or deep audit. Google supports **Low / Medium / High, not XHigh** for Carbon. AGY
CLI model slugs are `gemini-4-carbon-low`, `gemini-4-carbon-medium`, and
`gemini-4-carbon-high`. The operator reports access, but this repository has
not tested the live account or Pi dispatch. Read the
[Carbon prompting and integration guide](gemini-4-carbon.md). **Gemini 4 Neon**
remains the November 19 Argon successor for usual escalations (High default;
XHigh only when authorized and verified), while **Gemini 4 Hydrogen** stays the
separate fast execution route (see [Hydrogen prompting and API notes](gemini-4-hydrogen.md)). No provider setting, credential, runtime config,
or implicit fallback changes are authorized by this documentation update.

Operator AGY team roster decision (2026-11-30): **native `/swarm` is now an
available, opt-in team execution mechanism**, not a new default. An explicit
`/swarm` request or named coordinator plus multiple parallel workers authorizes
swarm dispatch (for example, Neon lead with Hydrogen, Neon, and Carbon workers).
**Hydrogen, Neon, and Carbon are preferences, not a closed roster.** Explicitly
authorized AGY-supported models, including Claude Sonnet and Opus, may serve as
coordinator or worker after model-picker, effort, and permission preflight.
Without that explicit authorization, use solo or the ordinary single-conversation
Neon + Hydrogen Orchestrator. The word "orchestrate" alone is insufficient.
Swarm workers have independent contexts and communicate on a shared board;
pin each authorized model/effort and scope, observe the four-child concurrency
preference where enforceable, and preserve independent review, quota, and release
gates. See [AGY swarm prompting and dispatch](agy-swarm.md). This does not
change Pi or Claude delegation policy or enable any runtime setting.

Operator model update (2026-11-10): **Claude Fable 5.2 supersedes Fable
5.1 whenever an authorized route already calls for Fable.** This is not
a default upgrade from Opus, Haiku, Flash, or any other tier. Follow the
[officially sourced Fable 5.2 prompting and migration note](fable-5-2.md)
for effort calibration, completion, approval, delegation, and harness
compatibility. Local model availability still requires preflight.
Codex and Claude are primary coding environments. Pi with `@parke.dev/pi-subagent`
is preferred delegation infrastructure; use Agy/Antigravity within Pi where verified.

Explicitly select provider, model, effort, role, tools, profile, and permissions.
Never silently escalate, substitute models, or change credentials. A named
specialist fails closed if unavailable. Parallelize independent tasks, reconcile
results, and verify actual outcomes. For substantial Pi fan-outs use `action:
"plan"` where supported before dispatch.

## Claude 5.6 calibration (2026-12-22)

When **explicitly authorized** to evaluate or use Opus 5.6 or Sonnet 5.6 without
a pinned effort, start calibration at Medium. Compare lower/higher effort on the
actual workload before recommending a standing default. This does not supersede
the MAX/HIGH planner preference for established routes or any explicit effort,
identity, reviewer, or provider pin. Higher effort requires an authorized choice;
there is no automatic checkpoint succession for either Claude family in this PR.
See [Claude 5.6 prompting and migration](../../docs/claude-5-6-prompting.md).

## Review routing and convergence (operator decision, 2026-11-27)

Use the centralized `pi-reviewer` path to democratize access to a consistent
independent reviewer across Claude, Antigravity/AGY, and Pi where preflighted.
**Terra is the default for engineering and code review**, including
mechanical/testable visual implementation problems. The dispatching **Claude
visual-design lead or orchestrator** (for example an authorized Opus or Fable
lead) must inspect and give the **sole final visual design quality stamp**.
Terra must not be treated as the aesthetic sign-off authority. A mixed visual
engineering PR needs Terra's engineering assessment and the Claude lead's
design acceptance within their separate jurisdictions.

The lead may reject a Terra-proposed block for a substantiated non-critical
finding and proceed at a satisficing quality threshold, even while the operator
is AFK. Avoid 20-round review loops. Preserve the finding and document why it
is non-blocking, what validation passed, residual risk, and any follow-up in
the handoff. This is **not** permission to waive serious safety/security or
correctness defects, mandatory tests, protected-main constraints, or an
explicit operator hold. Escalate critical disputes. All existing push, merge,
deploy, and independent-review authority boundaries still apply.

## Naming and delivery

When using the operator's Luna/Terra/Sol/Astra naming scheme, display names are
`Model Effort Task`: effort labels Light, Med, High, XHigh, Max, Ultra; tasks Planner,
Worker, Scout, Reviewer, or a fully specified custom task. These labels do not
establish API effort values. For other explicitly requested specialists, preserve
their requested identity and specify the role and actual effort rather than
mislabeling them as one of these four models.

Default GitHub delivery is pushed code, PR, and committed self-contained report.
Use the playbook's exact four-line receipt. Reviewers independently fetch the latest
pushed report from only the PR identifier and handoff path. Never merge without
explicit authorization. Preview, merge, production, and end-to-end authority remain
separate unless the operator explicitly grants a bounded end-to-end workflow.

## Use after local setup

Read [models.yaml](models.yaml), [roster.yaml](roster.yaml), and
[harnesses.md](harnesses.md). They provide preferences and source-observed candidates,
not a native config importer. An already configured agent can apply this profile
as instructions: resolve the desired route, preflight it, report mismatches, and
launch only an exact authorized match. Missing setup fails closed without installing
anything. Do not require pi-config to consume this profile.

Historical aliases and configured mappings have different evidence status. Exact
current capabilities, permissions, and credentials are local preflight facts;
never store them as permanent guarantees. Preserve stable rationale and reconcile
newer decisions without overwriting unrelated memory.

Operator clarification (2026-11-08): `worker-flash` aliases `worker` and
`scout-flash` aliases `scout`, making their intended Flash identity explicit.
Retain `scout-lite`: it exists in another environment and is kept for cheaper
Gemini Lite releases. Local absence does not invalidate an established alias.
Resolve its actual provider/model/version and suitability in the target environment;
never silently use a different model because the alias is missing locally.
