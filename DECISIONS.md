# MYAI 2.0 — APPROVED DECISIONS REGISTER

## Project and workspace
- Project identity: MyAi 2.0.
- ChatGPT is the primary workspace for planning, coordination, records and development.
- GitHub is the approved external exception for durable records, source hosting and approved release hosting.
- Do not move development to other external platforms without user approval.

## Main-goal sequence
1. Complete the MyAi 2.0 Records Foundation — current goal.
2. Develop the MyAi 2.0 Source Code Map.
3. Get the MyAi 2.0 app testable.
4. Resume MyAi 2.0 development.

All other existing goals remain retained unless the user explicitly changes them. The seven product milestones are retained in `MASTER_RECORD.md`.

## Sequencing and approval
- No source-code work, CI changes, builds or APK publication during the Records Foundation goal.
- After records completion, report and wait for user direction before starting the Source Code Map.
- Goal 3 follows Goal 2; Goal 4 follows Goal 3.
- `/continue` never overrides an explicit stop boundary or required user approval.

## Repository roles
- `PeareMichael/Myai-records`: authoritative project records.
- `PeareMichael/MyAi-source-code`: Android source, architecture documentation and tests.
- `PeareMichael/MyAi-2.0-beta`: tested beta releases, APKs, release notes and beta documentation.
- All three new repositories are public by user direction.
- Preserve `PeareMichael/myai-growing-mind` and its history; no further changes without explicit approval.

## Other retained constraints
- The older Goal Model is archived separately and must not be used.
- Pocket Dude remains paused unless the user explicitly says “carry on with Pocket Dude”.
- Preserve Fact, Experience and Imagination as distinct memory classes; never silently convert Imagination into Fact.
- Never store credentials or secrets in project records.


## Decision capture and record governance — approved 14 December 2026
- User instructed that **all MyAi 2.0 decisions, including decisions already made and all future decisions, must be saved and reflected in the plan so nothing is lost**.
- Approved governance: distinguish proposed, approved, rejected, superseded, deferred/parked and open decisions. Assistant recommendations remain proposals until the user explicitly agrees.
- When a decision is approved, update this register and every relevant plan/checklist/architecture record, add a dated timeline entry for material changes, preserve superseded history, and fetch the writes back to verify them.
- Reconcile existing approved decisions into the authoritative records; do not silently change their status.
- Detailed procedure: `DECISION_GOVERNANCE.md`.


## Approved: Android source-code modularity strategy — 14 December 2026
- **Status:** Approved by explicit user agreement ("Yes") following the source-code architecture proposal.
- **Decision:** Keep one native Android application initially, with one central Core, six independent functional module packages, shared contracts and gradual package-level separation first. Consider separate Gradle modules later when there is a concrete benefit; do not introduce that build complexity prematurely.
- **Rationale:** Fastest practical route; preserves the existing application and behaviour; reduces initial build complexity; establishes clear boundaries and contracts now; retains a path to split modules into independent Gradle projects later.
- **Scope:** Architecture and source-code design only. This approval does not authorise implementation or source edits before the active architecture-design goal is completed and the user approves the next stage.
- **Existing-source constraint:** Inspect and reuse suitable existing code. Do not force an unneeded database migration; the live source inspection found current Orientation/Memory persistence uses SharedPreferences and JSON. Any future storage change needs a separate design decision, data migration and recovery plan.
- **Proposed package blueprint:** application entry point; presentation; seven Core manager packages; six functional module packages (Brain, Memory, Identity, Personality, Learning, Mindmap); data/repository/migration layer; model and transport integrations; common contracts/errors/utilities. Exact package/class mapping remains subject to the complete blueprint review.
- **Open design items:** final component interfaces, detailed package/class responsibilities, storage/security design, and complete architecture approval remain open. The earlier SQLite/Room recommendation is still a proposal, not an approved technology choice.
- **Authority:** This decision is part of the Goal 2 architecture baseline and must be reflected in the Master Record, decision register, timeline, architecture plan and checkpoint.
