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
