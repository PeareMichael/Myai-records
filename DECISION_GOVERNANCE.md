# MyAi 2.0 — Decision Capture and Record Governance

Status: Approved project-governance rule
Effective date: 14 December 2026
Authority: User instruction

## Purpose
Preserve the full decision history so project choices, requirements, constraints and plans are not lost between conversations or development stages.

## Mandatory rule
For every MyAi 2.0 decision made in conversation or during project work:
1. Identify whether it is a proposal, approved decision, rejected decision, superseded decision or deferred idea.
2. Never promote an assistant recommendation to approved status without the user's agreement.
3. When the user agrees, record the decision in the authoritative GitHub records repository, `PeareMichael/Myai-records`.
4. Update the relevant plan, checklist, architecture document or workstream record as well as the decision register when the decision affects them.
5. Add a dated timeline entry for material decisions and changes.
6. Include rationale, scope, affected components, dependencies, constraints and approval conditions when known.
7. Preserve superseded decisions as history and identify what replaced them; do not silently erase decision history.
8. Read every substantive write back from GitHub and verify the saved content before reporting success.
9. If a write or verification fails, say so clearly and retry or diagnose where practical.
10. Never store credentials, secrets or sensitive personal data in public project records.

## Decision status definitions
- **Proposed:** Suggested for consideration; not approved and not binding.
- **Approved:** Explicitly accepted by the user; becomes part of the project baseline within its stated scope.
- **Rejected:** Explicitly declined; retain the outcome so it is not repeatedly proposed as new.
- **Superseded:** Previously approved but replaced by a later approved decision; retain the historical entry and link the replacement.
- **Deferred / parked:** Intentionally postponed; not active implementation authority.
- **Open:** A question or choice remains unresolved and requires review or user input.

## Sources of truth
- `DECISIONS.md`: canonical decision register and decision status.
- `MASTER_RECORD.md`: current authoritative project baseline, constraints and goal sequence.
- `TIMELINE.md`: dated history of material decisions and changes.
- Relevant `CHECKPOINTS/` files: current task state, approved decisions, open questions and continuation point.
- Relevant architecture/plan documents: detailed approved design and requirements.

These records should agree. If a conflict is found, do not guess which version is authoritative: inspect the dated history and ask the user when the intended decision cannot be established.

## Existing decision reconciliation
Previously approved MyAi 2.0 decisions already recorded in the Master Record and architecture checkpoint remain approved within their stated scope. Architecture proposals presented for review but not explicitly accepted remain proposals. The active main-goal sequence is governed by the latest architecture-design checkpoint and the dated timeline, not older stale wording in an earlier record.

## Operating behaviour
Apply this rule to all future MyAi 2.0 work, including architecture, source design, implementation, testing, records, commands, release decisions and future planning. A conversational acknowledgement alone is not a durable save. Report the exact files updated and read-back verification result.
