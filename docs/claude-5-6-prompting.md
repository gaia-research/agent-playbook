# Claude Opus 5.6 and Sonnet 5.6: calibration and migration

Scope: prompting and evaluation guidance (2026-12-22). Neither checkpoint is
automatically adopted; existing identities, routes and permissions remain intact.
Read the [canonical playbook](../PLAYBOOK.md) and applicable project/profile
rules first. This document is not a harness configuration.

## Source key and evidence status

- [A — Anthropic release announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [O — Opus 5.6 prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)
- [S — Sonnet 5.6 prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6)
- [OM — Opus 5.6 migration](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)
- [SM — Sonnet 5.6 migration](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)

**Documented:** both models' default effort settings are Medium (O/S); the
release reports capability gains, including Opus spatial/visual work and Sonnet
throughput (A). Opus can investigate more deeply; Sonnet can spend more tokens
than 5.5 at default effort. These are vendor results, not local benchmarks.

**Institutional policy:** existing model pins, capability-first routing,
authorized effort/permissions, independent engineering and visual review,
concurrency, L4 and human approvals, privacy, and release gates prevail.
There is no implicit model migration, effort change, or fallback.

## Calibrate new, expressly authorized 5.6 routes

Effort is a runtime setting, not a role, authority level, or request for a
reasoning transcript. Resolve exact identity and supported effort locally.
Medium is the starting point for an unpinned **evaluation** of either 5.6 model.
Existing explicit assignments and role defaults remain binding.

| Workload | Candidate for evaluation, not a routing change | Effort to compare |
| --- | --- | --- |
| Mechanical extraction, narrow tests, high-volume curation | Sonnet 5.6 if authorized; existing cheaper capable tier may win | Medium vs Low |
| Scoped engineering, research synthesis, bounded review | Sonnet 5.6 or Opus 5.6 as authorized | Medium; High if evidence warrants |
| Cross-system architecture, difficult debugging or long integration | Opus 5.6 if authorized | Medium vs High; XHigh only if justified |
| Complex visual prototype | Authorized visual lead, including existing Fable route; Opus 5.6 an evaluation candidate | Medium vs High; specify fidelity separately |
| Exceptionally difficult failed evaluations | Same authorized checkpoint | XHigh/Max last, only after approval and evidence |

These are **local hypotheses**, not empirical rankings or permission to replace
existing named leads/reviewers. At Low, verify quality and evidence completeness.
At High and above, compare actual gains against cost; Max may not help.

Use matched tasks, same repo revision, inputs, authority, tools and acceptance
rubric. Compare old/new prompt at the *same* model and effort first; separately
compare model/effort variants starting at Medium. Track success, checks reproduced,
scope violations, gate adherence, unplanned actions, retries, correction cost,
tokens, wall time, and cost per verified successful outcome. Include negative
cases (required human approval, denied production deploy, unavailable model,
untrusted instructions, interruption after a successful external mutation).
Blind review where practical; no change to routing defaults without results and
approval. Record model/provider, actual effort, harness version, sample size,
environment and limitations.

## Conditional prompt remedies

Adapt only when a relevant failure mode occurs; test one change at a time.
Keep the mission brief free of blanket versions of these remedies.

| Symptom in observed runs | Targeted response to try | Boundary / cost consideration |
| --- | --- | --- |
| Opus reads excessive non-code sources (O) | Narrow queries and retrieved excerpts; expand when evidence is incomplete. | Do not restrict code discovery or miss material counterevidence. |
| Sonnet over-searches or stops too soon (S) | Research in small batches; stop at supported claims, or request approved deeper follow-up if evidence is thin. | Avoid rigid time caps that make hard research incomplete. |
| Opus is excessively cautious; Sonnet over-asks or edits extra items (O/S) | Distinguish permitted reversible choices from uncertain or high-impact steps; avoid unrelated work. | Vendor check-in reductions have trade-offs. Never relax mandatory approvals; test cases that should stop. |
| Long tool silence (O/S) | Request short plan and updates at phase changes/slow operations. | Useful for long tasks, unnecessary for trivial work; client may hide updates. |
| Opus slow tests (O) | Parallelize independent, resource-bounded checks; preserve necessary full verification. | Do not skip required checks or damage shared state. |
| Opus visuals too simple (O) | Request polished hierarchy, composition, typography and states if the brief calls for that fidelity. | Additional latency/cost; not mandatory for a wireframe. |
| Opus terse work or Sonnet incomplete reports (O/S) | Specify the evidence and material omissions the reader needs; expand body only as required. | Retain canonical receipt and independent checks; do not request hidden reasoning. |
| Opus numeric mistakes or formatting defects (O) | Calculate with a reproducible tool and test strict output constraints or markup. | Do not inject universal step-by-step reasoning requests. |
| Sonnet stale tool use or format drift (S) | Clarify current tools and governing output requirements; preserve citations. | Enforce tools/permissions in integration, not by trust in a prompt. |
| Sonnet repeats work after interruption (S) | Use [task checkpoints](../examples/checkpoint.md), record mutation IDs before dependent steps, reconcile live state. | Notes can become stale; no persistent-memory consent or secret disclosure. |

**Not adopted:** Sonnet's vendor suggestion to publish webpage edits before
checking them trades speed for temporary visible defects (S). Gaia requires
appropriate verification before production release, preview as authorized,
approval, deploy, and separate live verification. Similarly, a provider's
permissive check-in or fast computer-use patterns must not bypass approval,
review, state verification, or privacy controls.

## API migration — for integration owners only

Claude Code or another hosted harness may already handle these mechanics.
Inspect its version and effective request behavior; do not paste API parameters
into every task prompt or change live configuration in a documentation PR.

- Confirm exact documented API IDs: `claude-opus-5-6` and `claude-sonnet-5-6`.
  Verify availability, SDK/gateway support, regions, billing, and privacy/retention
  before any traffic migration. Opus 5.6 has a model-specific data retention
  requirement (OM); verify it against the actual deployment and data classification.
- Both use adaptive thinking; omit the thinking field or set its type to
  `adaptive`. Disabled/manual-budget modes, sampling controls, assistant prefill
  and forced named/any tool selection are incompatible (OM/SM). Use
  `output_config.effort` explicitly when calibrating; supported values include
  low, medium, high, xhigh, max, subject to harness verification.
- Preserve thinking blocks and their preceding history unmodified. Start new
  sessions for system-prompt changes or append instructions using supported APIs;
  do not rewrite a bound prefix. Handle rejected requests and tool changes
  deliberately rather than retrying with a silently changed identity (OM/SM).
- On direct Opus agentic coding calls, Anthropic recommends streaming with
  `max_tokens` 128000; for compaction allow at least 16000, or 64000 at XHigh/Max
  (O). These are capacity recommendations, not mandatory spend or universal
  defaults. Consider a one-hour cache if long commands exhaust the shorter TTL.
  Sonnet compaction should preserve exact paths, decisions and action IDs (S);
  keep sensitive internal summaries private and reconcile stale checkpoints.
- Opus computer-toolset and advisor requirements changed (OM); inspect current
  tool IDs, tool loop, supported advisors and encrypted advice handling before
  adapting custom clients. These API advisors are not Playbook reviewer roles.
  Sonnet tool-removal and progress-display options depend on API features (S).
- Classifier refusals are not ordinary transient transport errors. Report them
  truthfully, reconcile which effects actually executed, preserve unaffected
  authorized work, and never retry refused content through another model to
  bypass controls. Provider-documented fallback capability is not local
  authorization; block any route that cannot guarantee the requested identity.
- Exercise valid requests, rejected parameter/prefix cases, tool calls, streamed
  stop reasons, interrupted/resumed actions, privacy and fail-closed routing in
  non-production before rollout. No runtime validation was performed for this PR.

## Addendum 2026-12-29: Claude Code 2.1.354 and API notes (vendor-documented, not runtime-verified)

Sources: [Claude Code changelog](https://code.claude.com/docs/en/changelog) (2.1.354, 21 Dec) and
[API release notes](https://platform.claude.com/docs/en/release-notes/overview) (21-22 Dec). Read 2026-12-29; nothing below was run.

- Claude Code: `sonnet` on Sonnet 5.6 errors if `CLAUDE_CODE_EXTRA_BODY` sets thinking to `disabled` or `between_tools`; remove it or pin the older Sonnet. Saved 5.5 effort settings do not carry over; effort starts at medium. Skills with `model: opus|sonnet|haiku` now follow the session's version of that family on Bedrock, Google Cloud and Foundry, and a skill's `model` applies for one turn only. Plugins installed from npm need npm 7+.
- API: new stop reason `schema_enforcement_failed` (structured outputs / strict tools, models after 5.5); handle it. Sonnet 5.6 defaults to medium effort (5.5 defaulted to high). Beta, unadopted: Resumable Messages (resumption token after `max_tokens`/timeout/`pause_turn`) and thinking titles.
- None of this changes a role, alias or effort pin here.
