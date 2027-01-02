# Handoff: Model and harness watch, 2026-12-22

Window: 2026-12-12 to 2026-12-22. Docs only. No provider config, roster roles or
runtime changed. Labels: **[vendor]** official page read this run;
**[verified]** run here (none were); **[unread]** not reachable.

## What changed

- **Gemini Helium [vendor]** launched 2026-12-18 (Google blog, Antigravity docs
  and changelog). New profile `profiles/marco/gemini-helium.md` and a
  `models.yaml` entry with `runtime_verified: false`.
- **Claude Code 2.1.347 to 2.1.354 [vendor]** (official changelog; its URL was not recorded): Claude 5.6
  models became the Opus/Sonnet defaults in 2.1.354; Enterprise keeps them off
  until an admin enables; the new Opus default requires data retention unless
  the org has ZDR; breaking: Sonnet 5.6 errors if extra-body thinking is
  `disabled`/`between_tools`. Skills from MCP servers GA (2.1.353). Plugin
  and marketplace rule changes (`pluginRedirects`, npm 7+, stricter
  `plugin validate --strict`). The existing Claude 5.6 note already covers the
  prompting side; this adds only the harness facts above.
- **Antigravity app v2.42.0 [vendor]**: no skills or CLI change; plugin hook
  confirmation on enable; Helium is the default Orchestrator executor.

## Sources read (nothing verified at runtime)

Read the sources listed in the profile and the Claude Code changelog
(2.1.347-2.1.354 only; the page is very long and older parts were not read).
Nothing was executed against any harness.

## No change / unread

- Codex CLI: releases page showed only 0.180.0 alpha tags (no notes). Stable
  notes were on a host not reachable from this session. **[unread]**
- xAI Grok CLI: search found no December entry (latest seen was October,
  third-party-surfaced). pi and Hermes: repos not reachable from this session.
- MCP spec: latest dated revision is 2026-07-28; nothing new in window found.

## Risks

- Helium API id came from a third-party snippet; Google's blog lists none.
  AGY slug pattern is from the Antigravity docs. Confirm with `agy models`.
- Context figures differ (1M API vs 512K AGY).

## Decision lines for the founder

- Routing: consider Helium as the Orchestrator executor in place of Hydrogen for
  authorized AGY work, Medium by default; recommend trying it on one bounded
  task first. Unblocks cheaper, faster executor runs. Needs a roster.yaml
  change, which this PR does not make.
- Public naming: model identifiers appear in repo files by playbook pattern;
  confirm that is acceptable for this release.

## Founder decision, 2027-01-02

Saved choice on the Gaia weekly brief of 2026-12-27 (card P1): "Option A: Merge #10 and #12; run the one-task trial". The trial has
**not** been run: it needs an Antigravity session. Roster roles stay unchanged until its result is recorded.
