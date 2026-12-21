# Prompt modernization: seven acceptance walkthroughs

These are static before/after comparisons against the current repository, not
model execution results. Three use the actual existing example text. Four use
representative reconstructed dispatches based on existing instructions because
the repository does not contain historical task transcripts for those categories.
No private prompts or production data were copied. All examples are illustrative,
not new grants of authority. Specific named identities and efforts remain pinned
in each comparison.

Word counts are whitespace-delimited lengths of the prompt bodies, excluding
headings and analysis. Shorter is not itself success: scope, acceptance,
permissions and necessary evidence must survive.

| Assignment | Before words | After words | Review of unchanged contract |
| --- | ---: | ---: | --- |
| Scoped engineering | 108 | 89 | Empty-input fix, behavior/API compatibility, no dependencies, scoped tests, conditional push/PR, no merge/deploy; review and evidence preserved. |
| Complex engineering | 114 | 75 | Same identity, effort, implementation scope, no live writes, preview/PR-only, required independent review, regression and receipt; replaces speculative reasoning and rigid trace sequence. |
| Design handoff | 115 | 69 | Same Fable identity/effort, three options, explicit polished fidelity, responsive/states/accessibility, synthetic assets, preview-only and two review lanes plus human stamp. |
| Research assignment | 77 | 60 | Same authority and selected effort; exact research topics preserved. Replaces exhaustive/repeated search with material-claim coverage and bounded follow-up. |
| Code review | 99 | 63 | Same independent read-only review, safe isolated reproduction, SHA and changed-head checks, recommendation, no writes/posting/merge/deploy; separates inspected and reported results. |
| Multi-agent orchestration | 104 | 85 | Identical illustrative roster and explicit native swarm, exact effort preflight, independent scopes, board, four-child cap, independent review and release authorization. Standalone role references inherit the AGY profile. |
| Long-running resumable task | 106 | 73 | Same owned files/batches, exact assignment, approvals, no production/merge, local-only notes, mutation reconciliation and receipt. More explicit testable resume protocol. |

## Scoped engineering

Actual baseline: [task brief](task.md) at the reviewed base (shown without heading).

**Before**

```text
Mission: fix the parser's handling of an empty input without changing other inputs.
Source: repository code, its tests, and applicable project instructions.
Constraints: no new dependencies; preserve existing public API.
Authority: inspect, edit the parser and relevant tests, run checks. No merge or
production deployment. Push and open a PR only if separately authorized.
Done: regression demonstrated, fix validated, evidence and limitations recorded.
Coordination: lead handles this small task; use an authorized reviewer if useful.
Output: concise changed behavior, checks run, and unresolved issues. If GitHub
handoff is authorized, follow PLAYBOOK.md for its exact delivery receipt.

No model, billing route, or parallel-agent availability is assumed by this brief.
```

**After**

```text
Mission: correct the parser's handling of empty input without changing other inputs.
Context: repository code, tests, and applicable project instructions.
Scope: parser and relevant tests; preserve the public API; no new dependencies.
Authority: inspect, edit and validate locally; no merge or production deployment.
Push/PR only with separate authorization. Lead executes; authorized review if useful.
Acceptance: reproduce the failure, then demonstrate regression and existing tests pass.
Deliverable: changes, check methods/results and limitations; if PR delivery is
authorized, use the [canonical receipt](../PLAYBOOK.md#github-delivery-and-independent-review).

No model, billing route, or delegation permission is implied.
```

## Complex engineering

Representative reconstruction from the existing Playbook intent, bounded convergence and delivery rules; not a verbatim historical dispatch.

**Before**

```text
Investigate a cross-service synchronization defect. Read the source, architecture and tests. Think hard and make a detailed plan; then trace every function, list each possible cause, choose the best fix, implement it, and run the tests. Think through edge cases again and repeat until you are confident. Do not add dependencies or change public contracts. Use the explicitly selected Opus High; no automatic escalation. You may edit the sync implementation and regression tests, run checks, push a feature branch and open a PR/preview. Do not change live data, merge or deploy. Independent engineering review is required before acceptance. Report the PR and handoff, actual checked evidence and unresolved risks; stop if approval is missing.
```

**After**

```text
Mission: fix the cross-service synchronization defect without changing public contracts.
Context: repository architecture, reproduction and tests; Opus High as explicitly authorized.
Scope: sync implementation and regression tests; no dependencies or live data changes.
Authority: edit, validate, push, PR and preview only; independent engineering review required. No merge, production deployment or model/effort change.
Acceptance: demonstrate the defect, verify the fix and existing contracts, report unresolved risks.
Deliverable: committed evidence, handoff and canonical receipt. Stop at gates.
```

## Design handoff

Representative reconstruction from [visual-lead review jurisdiction](../profiles/marco/PROFILE.md#review-routing-and-convergence-operator-decision-2026-11-27) and the existing Fable note; not a historical dispatch.

**Before**

```text
Fable 5.2 High: design a polished onboarding prototype. Research the product's brand and existing components. Think through every layout, make three options, think more, decide which one is best, and make it look amazing. Build a polished clickable desktop and mobile prototype with loading, empty and error states and accessible controls. Use the existing brand tokens and real component conventions; synthetic data only. You may edit prototype files, add preview fixtures, and push a branch/preview PR. No merge or deploy to production. Terra reviews implementation and responsive mechanics; Fable is responsible for final visual quality inspection and the human stamps the selected direction. Provide options, recommended direction, a working preview, screenshots, key decisions and limitations.
```

**After**

```text
Mission: Fable 5.2 High, design onboarding; deliver three polished visual options and a recommended interactive direction.
Context: existing brand tokens, component conventions; synthetic data only.
Fidelity: clickable desktop/mobile prototype, accessible controls, loading/empty/error states.
Authority: prototype and fixture edits, branch/preview PR; no merge or production deployment.
Acceptance: inspect visuals and interactions; Terra reviews engineering mechanics; Fable owns aesthetic assessment; human stamps direction.
Deliverable: preview, screenshots, alternatives, decision rationale and limitations.
```

## Research assignment

Representative reconstruction from existing orchestrate scout responsibilities and source/evidence conventions; not a historical dispatch.

**Before**

```text
Research whether a proposed integration is supported. Read the official documentation first and search widely for every relevant resource, follow links until comprehensive, repeat the search and reason thoroughly about alternatives. Check provider-specific identity, model availability, API limitations and data handling, and label current evidence versus unsupported claims. Keep this read-only; do not contact anyone, write configuration, or change credentials. Use the authorized Sonnet Medium, no fallback. Give a recommendation, supporting source URLs, limitations and unresolved questions.
```

**After**

```text
Mission: assess integration feasibility using authorized Sonnet Medium.
Context: current official docs and relevant primary sources.
Scope: identity/availability, API limitations, data handling; read-only, no contact, config or credential changes; no fallback.
Acceptance: cite evidence for each material claim; distinguish documented support from unverified runtime facts. Expand research only to resolve significant gaps.
Deliverable: recommendation, source URLs, limitations and unresolved questions.
```

## Code review

Actual baseline: [review brief](review.md) at the reviewed base (shown without heading).

**Before**

```text
Input: PR <number-or-URL>, repository <owner/repo>, handoff <path>.
Mission: independently assess whether the pushed change meets its acceptance criteria.
Authority: read/fetch the PR and handoff; inspect source and run safe relevant
checks in an isolated checkout. Do not modify the PR, post comments, merge, or deploy.
Done: reviewed head SHA, evidence-backed findings, validation boundaries, and
approval/corrections recommendation. Follow the independent-review convention in PLAYBOOK.md.

A report that says “tests passed” is a claim. Reproduce relevant checks when
possible; otherwise label them as reported, and state what was independently
inspected. A changed remote head requires a new review or a scoped recommendation.
```

**After**

```text
Mission: independently assess PR <number-or-URL> in <owner/repo> using handoff <path>.
Authority: read/fetch and run safe checks in isolation; no edits, posting, merge or deploy.
Acceptance: resolve head/base, inspect full diff and evidence, reproduce relevant
checks where safe, and recheck head before concluding.
Deliverable: reviewed SHA, findings with severity and file/line evidence,
reproduced versus reported/untested results, and approval/corrections recommendation.
Follow the [canonical independent-review convention](../PLAYBOOK.md#github-delivery-and-independent-review).
```

## Multi-agent orchestration

Actual baseline: illustrative AGY swarm prompt in [agy-swarm.md](../profiles/marco/agy-swarm.md#example-prompt-for-an-explicitly-authorized-agy-swarm).

**Before**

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

**After**

```text
/swarm Implement [bounded mission] in [repository/branch].
Coordinator: Gemini 4 Neon [authorized effort]; integrate and own DoD.
Parallel assignments (each with exact authorized effort and scope):
- Gemini 4 Hydrogen: [mechanical implementation, owned paths].
- Gemini 4 Neon: [independent investigation/implementation, owned paths].
- Gemini 4 Carbon: [architecture, owned paths].
Authority: preflight each exact model/effort; no fallback; separate ownership, native board, four-child limit including controllable verifier capacity. Separate independent review and operator gates; no unauthorized merge/deploy.
Acceptance/deliverable: [tests, artifacts, review evidence, pushed PR + handoff if authorized].
```

## Long-running resumable task

Representative reconstruction from existing [GitHub handoff](../PLAYBOOK.md#github-delivery-and-independent-review), Fable persistence and orchestration guidance; not a historical dispatch.

**Before**

```text
Resolve a backlog migration on the approved branch. Plan the whole task, reason through each step before executing, then spend as much time as needed. Keep going after failures and resume if interrupted; do not duplicate completed work. Use only explicitly assigned model and effort. Work in ordered batches; do not mutate production or merge. You may update only the migration files, write tests, push the branch and open a PR. Use approved task-local notes, not persistent memory. Record completed checks and external mutations with returned IDs; when restarting, confirm state and outstanding approvals. Stop at L4/human review. Report evidence, final SHA, remaining items and PR/handoff.
```

**After**

```text
Mission: finish the approved backlog migration in bounded batches.
Scope: migration files and tests; assigned model/effort only.
Authority: branch edits, validation, push/PR; no production mutation or merge; stop at L4/human review.
Acceptance: each batch verified against the migration criteria; no duplicate effects.
Resumption: use the authorized [checkpoint template](checkpoint.md); record mutation IDs and reconcile live revision, state and pending approvals before retrying. No persistent memory.
Deliverable: evidence, final SHA, unfinished items and PR/handoff receipt.
```

## Static assessment and pending experiment

Existing short briefs already align well with the outcome-oriented standard.
Do not force additional sections for their own sake. In the reconstructed
cases, removing rote reasoning/search steps leaves more room for explicit
acceptance and evidence. The checkpoint example adds an actionable recovery
contract rather than just more instructions to persist. None of the walkthroughs
changes a model identity, grants autonomous escalation, or expands an approval.

The comparison cannot establish improved performance or lower token costs.
Use the [calibration protocol](../docs/claude-5-6-prompting.md#calibrate-new-expressly-authorized-56-routes)
for controlled runs. Do not treat any word-count saving as passing a runtime eval.
