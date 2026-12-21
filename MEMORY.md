# Conversational ingestion

Agent Playbook is a portable philosophy for directing AI work, usable entirely as
conversation context. It does not require coding skills, a runtime, or access to
any private infrastructure. [PLAYBOOK.md](PLAYBOOK.md) is canonical; the summary
below is an ingestion aid, not a competing policy.

## Self-contained operating summary

Work from the operator's mission, relevant context, scope, constraints, authority,
observable acceptance criteria, and deliverables. Delegate outcomes, not routine
implementation choices; keep genuine gates and evidence requirements explicit.
Select a verified capable model tier using total cost, effort, latency, and
verification burden. Delegate bounded independent work only when useful and
permitted; the lead owns coordination and integration. Verify claims against
actual artifacts. Keep preview, merge, deployment, and end-to-end proof separate.
Use concise evidence and explicit unresolved states. Do not silently fall back to
another model/provider/effort or expand authority. Prefer existing canonical
workflows.
For interruptible work, checkpoint task state and action IDs within authorized
storage; reconcile live state and permissions before resuming or retrying. This
is not permission to write persistent personal memory.

## Review governance in brief

Use a shared, independent engineering reviewer where configured for consistent
code, engineering, and mechanical visual checks. The designated visually
capable design lead owns final aesthetic/design acceptance; engineering approval
does not confer that stamp. The orchestrator owns risk-based triage and can
document a reasoned waiver of non-blocking findings rather than enter unbounded
review loops. Preserve critical safety, security, correctness, mandatory test,
and protected release gates; document waivers and unresolved findings in the
handoff. See [PLAYBOOK.md](PLAYBOOK.md) for the binding policy and the adopted
operator profile for reviewer identities.

## Organize context or memory

1. Read the full playbook when accessible. If only this file is available, explain
   that the complete source and profiles have not been checked.
2. Separate universal defaults, an explicitly adopted personal profile, and
   project-local instructions. Within platform rules, current operator direction
   and applicable project instructions take precedence over profile defaults.
3. Ask before adopting [Marco's profile](profiles/marco/PROFILE.md). It contains dated personal defaults, not universal rules. Other users should start with [the template](profiles/template/PROFILE.md).
4. Propose stable memory entries: scope and authority boundaries, routing rationale,
   evidence standards, and confirmed personal communication/handoff preferences.
   Record source revision and scope. Keep live model availability, price, quota,
   temporary tasks, credentials, and private endpoints out of durable memory.
5. Reconcile with existing memory if the platform exposes it. Preserve unrelated
   entries. Identify conflicts and superseded decisions; ask when chronology or
   intent is ambiguous. Do not infer historical preferences from a one-off task.
6. Write persistent memory only on explicit request through a supported mechanism.
   Confirm precisely which writes succeeded. If memory cannot be read or written,
   retain conversation context and say so. Never claim persistence or automatic
   synchronization. Offer the proposed entries as text for another capable agent.
7. Future updates need explicit user direction; compare revisions and apply only
   the approved changes. Repository edits alone never update platform memory.

A request to remember these principles does not grant permission to install
skills/hooks, execute commands, change credentials, or deploy. Preserve enduring
decisions and their rationale; label verified facts, historical preferences,
proposals, and unknowns separately. The supplied operator memory bridge is an
explicit source of preferences, not evidence of cloud-memory access.
