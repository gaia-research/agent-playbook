# GPT-6.3 Astra: checkpoint succession and prompting

Operator decision: 2026-12-12. GPT-6.3 Astra (`gpt-6.3-astra`) supersedes GPT-6.2 Astra on every already-authorized Astra route. Preserve older versions as historical evidence only. Sol remains GPT-6.2; unrelated families, roles, effort, provider, credentials and billing choices remain unchanged. Do not dispatch if the exact successor is unavailable. No silent fallback or provider substitution. This is a profile decision, not proof of live access or a runtime configuration change.

## Official references

Listed for checking. Their content was not re-read when this profile was written, so the model-specific API statements below are unchecked.

- [GPT-6.3 Astra release](https://openai.com/index/introducing-gpt-6-3-astra/)
- [Current model prompting and migration guidance](https://developers.openai.com/api/docs/guides/latest-model)
- [GPT-6.3 Astra model](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
- [Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning)
- [Deployment safety](https://deploymentsafety.openai.com/gpt-6-3-astra)

## Prompting

- Use a lean objective-first brief: mission, necessary context, authority, hard constraints, observable completion and verification. Keep the procedural role/playbook separate. Remove redundant formatting, style and recap boilerplate incrementally; retain actual project contracts, design requirements, evidence and handoff formats. Evaluate changes on representative tasks at production effort.
- Exercise independent, evidence-based judgment. Challenge assumptions when warranted; investigate uncertainties, correct mistakes and state material assumptions rather than reflexively agree.
- Persist through implementation obstacles via authorized alternatives, not alternative deliverables or models. Finish independent unblocked work; disclose exact blockers, uncertainty, unavailable tools and unverified results.
- Stop at genuine permission, policy or dependency gates. Persistence is not permission to bypass reviews, approvals, warnings, user edits or data/security boundaries. Enforce sensitive controls through tooling and least privilege, not prompting alone. The deployment safety guidance warrants explicit scope, assumption checks and independent verification even as briefs become leaner.
- For substantial work, give a concise initial plan and updates on material developments or roughly every 60 seconds where supported; avoid empty progress messages. External communications should fit the intended audience and purpose, omitting irrelevant internal context. Use native audio/video when supported and useful, without assuming harness capabilities.

## Effort and API migration

- For new fixed-effort tasks begin at medium and calibrate to observed complexity; preserve explicitly selected effort and role defaults. Official fixed effort options include low, medium, high, xhigh and max; verify the actual route and harness. Unsupported settings are a blocker, not permission to substitute.
- Persistent reasoning is a separate opt-in for exceptionally long, iterative, verifiable tasks; establish scope, budget/time limits, supported tooling and termination conditions. It does not confer additional authority. The documented Responses API beta uses a deadline (up to 24 hours), a clock tool and no fixed reasoning effort; verify current API requirements before using it.
- Preserve response history, reasoning and tool items and stable context prefixes as documented; check provider-specific tool/streaming support. Pro mode and Ultrafast are not supported by Astra 6.3; inspect existing configuration for `reasoning.mode=pro` and unsupported service tiers. Do not silently change an explicit effort, tier or billing contract; report incompatibility before using an alternative. Verify model availability, request schema and representative evals before certifying a route.
- Retain Playbook preview, PR, independent review and production gates, no autonomous escalation, concurrency preference and four-line delivery receipt.

## Minimal brief

```markdown
## Mission
[Desired outcome and relevant context]

## Authority & Constraints
[Permitted actions, boundaries and approval gates]

## Completion Contract
[Deliverables and observable success criteria]

Exercise independent, evidence-based judgment.
Resolve obstacles through authorized alternatives.
Never bypass authorization boundaries.
Verify the result and report material assumptions,
blockers and anything that remains unverified.
```
