# Handoff: model and harness watch, 2026-12-29

Status: docs only. Window 2026-12-19..29. Every claim is **vendor-documented** unless marked; no runtime verification here.

## What changed
- Claude Code 2.1.354 (21 Dec) and API notes (21-22 Dec): see the addendum in [claude-5-6-prompting.md](../claude-5-6-prompting.md). Releases 2.1.355-358 list only fixes.
- Codex CLI stable 0.180.0 (23 Dec): skill catalog dedupe and hidden redundant `skills.read` handles; later 0.181 builds are alphas only. No model change found in official notes.
- Hermes Agent v1.1.2 (27-28 Dec): no skills change on the release page (a canary note mentions skill-repair/discovery fixes; unconfirmed).
- No new official entries found for Antigravity/agy (December), Grok CLI (latest seen v1.0.70, Oct), Gemini CLI (latest seen 18 Dec), MCP spec (latest 2026-07-28), or the Agent Skills spec (latest commit seen 4 Nov). pi was not checked: no source reached.
- An unofficial report of a new OpenAI model could not be confirmed against official pages; ignored.

## Verified
Read the pages above on 2026-12-29. Existing playbook already covers the 5.6 launch; `models.yaml` entries stay `runtime_verified: false`. Matrix rows added in gaia-research PR #402 (unprobed).

## Risks
Changelog pages were truncated or snapshot-dated; some windows unread.

## Decision lines
- Decision: adopt Sonnet/Opus 5.6 as active routes? Recommend: not yet; run the existing medium-effort evaluation first. Unblocks: roster change. Roster untouched.
