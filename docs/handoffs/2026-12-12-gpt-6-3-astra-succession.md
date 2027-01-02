# Handoff: GPT-6.3 Astra checkpoint succession (2026-12-12)

## Implementation
- Advance active Astra identity to gpt-6.3-astra wherever Astra was already selected. Keep Sol 6.2, unrelated model identities, roles, efforts, provider choices and permissions intact.
- Add source-linked guidance in profiles/marco/gpt-6-3-astra.md; connect README, profile, declarative model registry, and prompting skill. Mark the older Astra section of gpt-6-2.md historical without removing Sol guidance.
- Persistent reasoning remains opt-in; enforce fail-closed route preflight and existing independent review/release gates.

## Validation
- Inspected current default-branch PLAYBOOK.md, MEMORY.md, README.md, profile, model registry, prior succession note, prompting skill, and PR #4; code search for Astra identified active references and a historical handoff.
- Re-fetched all six changed/new documentation/profile files from the feature branch via GitHub contents API. String assertions passed for README link, profile succession, active Astra model ID, unchanged Sol ID, absence of old active Astra ID, historical note, prompting skill link, and new guide fallback/persistent-mode policy.
- The official reference links in the new profile are not in the preceding guidance and were not re-read for this handoff; no provider or API compatibility test was run. Treat the model-specific API statements as unchecked.
- No executable tests, YAML parser, local Pi model probes, or independent review performed at handoff creation. No runtime configuration changed. This is documentation-only.

## Findings / remaining
- Every provider/account/harness needs its exact supported Astra 6.3 identity checked before runtime use; unsupported routes must fail closed rather than retain a silent Astra 6.2 fallback.
- Independent review and applicable GitHub checks remain release gates; founder has authorized merge within those gates.
- Separate local Pi and pi-config migration is not implemented by this PR.
