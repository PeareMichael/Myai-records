# MYAI Development Roadmap — Suggestions Register

## Purpose

This is the dedicated inbox and tracking register for suggestions that may improve the MYAI Development Roadmap. It is separate from the approved Goal Line and Task Line. A suggestion recorded here is not automatically approved, an active goal, a task, or permission to implement.

When the user says **“add to roadmap”**, assess the item and place it in the appropriate authoritative location. If it is a suggestion or proposal that still needs consideration, record it here as well, with a clear status and proposed destination. Do not silently discard it after routing it elsewhere.

When the user asks for **“roadmap suggestions”**, **“show roadmap suggestions”**, or equivalent, review this register and report all items that still need attention. Group the report into: **Needs your decision**, **Future attention**, **Ready to add to the active Roadmap**, and **Completed or closed**. Include each item's ID, rationale, destination, status and next action. Cross-check linked goals/tasks where needed so the response reflects current status. Do not present completed/closed items as outstanding.

## Status definitions

- **Needs review** — captured and awaiting discussion or a decision.
- **Deferred / future attention** — retained for a later stage; not a current blocker or implementation authorisation.
- **Ready for approval** — sufficiently developed to propose promotion to an active goal/task, but not approved until the user agrees.
- **Routed to Roadmap** — reflected in a goal, milestone, task or future-development register; may still need future design or approval.
- **Completed** — addressed and verified; retain the history.
- **Rejected / superseded** — no longer to be pursued; retain the reason/history where known.

## Current suggestions register

| ID | Suggestion | Status | Where it belongs / next attention |
|---|---|---|---|
| RS-001 | Establish explicit contracts and boundaries between protected Identity, evolving Personality and Memory, including ownership, permissions and provenance. | Routed to Roadmap; deferred / future attention | G-05 / M5 and G-12 / M6; deferred task T-032. Review and define contracts when those goals are scheduled. |
| RS-002 | Make lasting Personality adaptation gradual, explainable, visible and user-controlled, with review, correction and reversal. | Routed to Roadmap; deferred / future attention | G-05 / M5; deferred task T-045. Design controls and acceptance criteria before implementation. |
| RS-003 | Define evidence thresholds and provenance before experiences or feedback influence lasting Personality or Learning changes; distinguish facts, experiences, interpretations and imagination. | Routed to Roadmap; deferred / future attention | G-05 / M5 and G-11 / M4; deferred task T-033. Define evidence rules before enabling adaptation or learning. |
| RS-004 | Enforce hard boundaries so Personality and Learning cannot override user instructions, safety or protected Identity, and Memory retrieval cannot silently mutate other modules. | Routed to Roadmap; deferred / future attention | G-05 / M5 and G-12 / M6; T-048 and T-045. Include in architecture contracts and acceptance tests. |
| RS-005 | Build independent module tests plus integration and regression tests for Identity, Personality and Memory, including continuity, permissions, unwanted-change prevention and recovery. | Routed to Roadmap; deferred / future attention | G-05 / M5 and G-12 / M6; deferred task T-046. Define measurable test coverage when those goals are approached. |
| RS-006 | Develop a reusable in-app automated test engine, with Full Test, Individual Test and Test History capabilities, integrated with the existing Data Report. | Deferred / future attention | FUTURE_DEVELOPMENT_IDEAS.md. Review scope and approval when the temporary G-15 quick-test work is complete; do not duplicate the existing Data Report or confuse this with current G-15/T-027. |
| RS-007 | Explore a purpose-built MYAI Development Environment as a future development workspace, so the workflow could eventually move beyond ChatGPT-centred development without rebuilding MyAi. | Deferred / parked idea | G-09 / M9 and the existing timeline entry. Revisit only when the current ChatGPT/GitHub workflow is no longer sufficient and the user chooses to explore it. |
| RS-008 | Reconsider an optional, separate Mood subsystem in the future. | Deferred / future attention; explicit fresh approval required | Mood is excluded from current implementation and G-16. A fresh design review and explicit user approval are required before any Mood design or implementation is started. |
| RS-009 | Establish a proper MYAI Project Maintenance System for source-code health, safe unwanted-code cleanup, dependency/security review, Gradle/Android build health, repeatable checks, repository housekeeping and evidence-based maintenance reports; consider a dedicated maintenance command centre. | Routed to Roadmap — approved recurring supporting goal | G-20 and recurring task T-037. Assistant assesses triggers during active work and relevant checkpoints, then performs proportionate maintenance when warranted. No background monitoring or fixed schedule. Proposed `/maint*` commands remain inactive; destructive cleanup requires explicit approval. |

## Register operating rules

1. Give every new suggestion a unique RS identifier; never reuse an identifier.
2. Record a concise description, date, status, rationale/context and the proposed Roadmap destination or next attention needed.
3. Keep suggestions separate from approved goals and active tasks until the user explicitly approves promotion.
4. When a suggestion is accepted and routed into the Roadmap, retain its register entry and update its status and links rather than deleting it.
5. When the suggestion is implemented, rejected or superseded, update its status and retain a short outcome/history.
6. On a “roadmap suggestions” request, fetch this register and cross-check linked goals/tasks where needed so the response reflects current status rather than stale notes.
7. Do not let deferred suggestions interrupt the current active goal or change approved scope without explicit user direction.
8. Review the register when the user asks for suggestions, during a roadmap review, or when a relevant milestone/goal is reached. Do not claim to monitor or review it autonomously in the background.
