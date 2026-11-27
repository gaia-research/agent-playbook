# Handoff: reviewer jurisdiction and bounded review loops (2026-11-27)

## Scope
Documentation-only policy update explicitly authorized by operator. No runtime, reviewer binary, configuration, or permissions changed.

## Implementation
- PLAYBOOK.md: portable separation between engineering review and subjective design approval; lead risk triage, documented non-critical waivers, and hard release gates.
- MEMORY.md: concise conversational ingestion of review policy, with canonical source reference.
- profiles/marco/PROFILE.md: centralized Pi reviewer/Terra engineering lane, Claude dispatch lead as sole visual sign-off, and AFK bounded-loop discretion.

## Validation
- Compared edited content with canonical headings and existing precedence, authorization, GitHub delivery, and memory-write boundaries.
- Confirmed repository API accepted all three edits on feature branch.
- Docs-only: no runtime tests needed; PR diff and branch state require independent check.
- Platform memory update could not be completed: available memory write mechanism returned disabled after another incompatible tool had been used in this conversation. Repository MEMORY.md update does not synchronize platform memory.

## Risk and review guidance
- Review that visual design approval remains exclusive to Claude lead while Terra can still flag mechanical visual defects.
- Review that lead overrides apply only to evidenced non-critical findings and are documented; critical and mandatory gates remain non-waivable.
- Preserve the operator's explicit permission for this bounded PR and merge. No other rollout is authorized.

## Outstanding
- ChatGPT platform memory persistence not verified; user may request separately in a new conversation.
