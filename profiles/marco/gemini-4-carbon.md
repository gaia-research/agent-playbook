# Gemini 4 Carbon: AGY role, prompting, and integration

Effective operator roster decision: **2026-11-24**. This is a model-specific
profile note, not universal policy or a native harness configuration.

## Official identity, effort and routing

- Model: Gemini 4 Carbon (`gemini-4-carbon`), provider **Antigravity / AGY**.
  AGY CLI effort-specific slugs are `gemini-4-carbon-low`,
  `gemini-4-carbon-medium`, and `gemini-4-carbon-high`. The actual chosen
  model and effort must be confirmed with `agy models` / the local dispatcher.
- Supported effort: **LOW / MEDIUM / HIGH**; API default is **MEDIUM**.
  **XHIGH is not supported for Carbon**. Do not copy Neon/Hydrogen XHigh
  availability into Carbon or assume a Pi harness uses identical model IDs.
- Gaia default *within authorized Carbon tasks*: **Medium**. Escalate to
  **High** for demonstrably hard multi-repository architecture, deep debugging,
  complex scientific analysis, or security/verification work.
- Carbon is for difficult long-horizon reasoning, architecture, coordination,
  and synthesis. Use **Neon** for ordinary designated High/XHigh escalation;
  **Hydrogen** for fast routine execution; **Terra** for the established default
  independent reviewer unless another reviewer is expressly authorized.
  Carbon is additive, not a global substitution for existing models.
- Carbon in AGY was reported available by the operator; no live account,
  entitlement, usage limit, or Pi execution test was performed in this PR.

## Prompting pattern (Gaia operating guidance)

Give Carbon a challenging but bounded mission, authoritative project references,
explicit constraints, permitted tools and mutations, and a falsifiable done
condition. Prefer **outcome-first instructions** over elaborate step-by-step
reasoning scripts. State clearly what is known, what must be discovered, and
what evidence would justify a design decision. For multi-system work, delineate
component ownership, interfaces, safe parallelism, verification requirements,
and replan triggers. Require concise decisions and tested artifacts, not an
unrequested exposition of hidden thinking.

Suggested brief:

> Mission: [specific architecture, investigation, or other difficult outcome].
> Source of truth: [canonical docs and exact repo/ref].
> Authority: [read-only / branch + PR / explicit other permissions].
> Constraints: [provider and model fixed; no silent fallback, no unapproved
> installs, merges, deployments or credential changes; bounded cost].
> Verify: [tests, independent reviewer, failure modes, evidence].
> Done: [observable artifacts, PR, pushed commit, handoff and known blockers].

Use Carbon's deeper reasoning for **decision quality and verification**, not
indefinite unbounded tool loops. Delegate routine changes only when the operator
has explicitly authorized the specific AGY Orchestrator/subagent path. In AGY,
`Orchestrator (Carbon)` is a **distinct** planning/execution mode; its worker
is not an independent adversarial reviewer. Retain the established Terra reviewer
and founder gate unless separately changed.

## Google API-specific integration notes (not automatic AGY settings)

- The Google Gemini API uses `thinking_level` values LOW, MEDIUM, HIGH;
  `thinking_budget` and MINIMAL are rejected by Gemini 4. Temperature,
  top_p, and top_k do not change the output; prefer explicit output schema
  when structured output is needed.
- The API has a unified **1,048,576-token input + output** window. Output,
  thinking, and tool calls share this budget. Large outputs need supported
  long-decode continuation, not a request to repeat incomplete output; do not
  assume AGY/Pi exposes the same limits or continuation interfaces.
- Google documents implicit caching for repeated static prefixes of at least
  4,096 tokens; position stable context first. Explicit context caching is
  unsupported on Gemini 4. Preserve thought signatures correctly in custom
  multi-turn/parallel function calling instead of stripping them.
- Preserve existing provider identity, billing settings, keys, and tool
  permissions; no SDK upgrade or runtime modification is requested here.
  If exact routing, effort, or policy cannot be verified, report BLOCKED.

## Authoritative sources (checked 2026-11-24)

1. [Google Cloud: Developer's guide to Gemini 4 Carbon](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-carbon)
2. [Google Cloud: Get started with Gemini 4](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/get-started-with-gemini-4)
3. [Google Antigravity: Choose a model](https://antigravity.google/docs/models)
4. [Google Antigravity CLI: Headless mode / model slugs](https://antigravity.google/docs/cli/headless/)
5. [Google: Gemini 4 Carbon is now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)
