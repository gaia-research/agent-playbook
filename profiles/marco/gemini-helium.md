# Gemini Helium: AGY executor candidate

Status: **evaluation candidate, documentation only.** Not an active alias, not a
roster change, not a routing default. Nothing here is runtime-verified; no live
AGY dispatch or account entitlement check was made. Claims are labelled
**[vendor]** (official Google page, read 2026-12-22) or **[third-party]**.

## Route and effort

- **[vendor]** Launched 2026-12-18 for the Gemini API, AI Studio and Antigravity.
  Described as built for focused execution, high-frequency coding and parallel
  subagent work; it is said to replace Hydrogen as the Gemini app default (which of the sources below says so was not recorded).
- **[vendor]** Antigravity thinking levels: Low, Medium, High (default), Extra.
  AGY CLI maps them to `low`, `medium`, `high`, `xhigh`; the documented slug
  pattern is effort-suffixed (see `models.yaml`).
- **[vendor]** In AGY Orchestrator, Helium is the default **executor** when
  available, paired with a larger planner (Neon, Carbon, Argon, Opus 5.5).
  Without it, the executor falls back to Hydrogen. Enterprise/Business PAYG
  needs app v2.41.1+ or CLI v1.5.32+ and admin enablement; `global` and `us`
  regions only.
- **[vendor]** Google's blog says a Gemini API minimal thinking level is being
  reintroduced for latency-sensitive routing. **[third-party]** the API model id
  is the unsuffixed name; the Google blog page itself lists no API id.
- Context: blog says 1M tokens; the Antigravity models page says up to 512K in
  AGY. Treat the harness number as the planning limit.

## Prompting pattern (Gaia guidance, inferred from the vendor positioning)

Treat Helium as a fast executor, not a planner: give it a bounded work item from
a planner or from you (files in scope, interfaces, acceptance test, authority),
and keep planning, architecture and independent review on the existing routes.
Google reports fewer unrequested actions and repeat file reads **[vendor,
internal tests]**; still state scope and mutation limits explicitly and verify
with tests rather than trusting that claim. Reuse the Carbon brief shape.

## Gaia handling

- Roster roles unchanged. Proposed routing is a decision line in the handoff.
- Pricing **[vendor]**: $1.50 / $7.50 per million input/output tokens. No file in this repository records Hydrogen's price, so no comparison is made.
- Hydrogen remains available in the API per third-party reports; confirm before
  assuming any retirement.

## References checked 2026-12-22

1. [Google: Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
2. [Google Antigravity: Choose a model](https://antigravity.google/docs/models)
3. [Google Antigravity changelog](https://antigravity.google/docs/changelog)
4. Not reachable from this session (host not allowed): the AI Studio changelog
   and model card linked from the blog. Unread.
