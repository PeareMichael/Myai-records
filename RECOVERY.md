# MYAI 2.0 — RECOVERY GUIDE

## Start-up instructions
Treat this project as MyAi 2.0 by default. Read this guide, then read `MASTER_RECORD.md`, `DECISIONS.md`, `LIBRARY_RECONCILIATION.md`, `WORKSTREAMS.md`, `COMMANDS.md`, `TIMELINE.md`, `SOURCE_INVENTORY.md` and the latest checkpoint in `CHECKPOINTS/`.

## Authority
`PeareMichael/Myai-records` is the authoritative project-records repository. ChatGPT is the primary workspace. GitHub is the approved external exception for durable records, source hosting and approved release hosting.

## Current goal and sequence
1. Current: Complete the MyAi 2.0 Records Foundation.
2. Next: Develop the MyAi 2.0 Source Code Map.
3. Then: Get the MyAi 2.0 app testable.
4. Then: Resume MyAi 2.0 development.

All other retained goals and the seven product milestones remain in place unless the user changes them. The older Goal Model is archived separately and must not be used. Pocket Dude remains paused unless the user explicitly says “carry on with Pocket Dude”.

## Stop boundary
During Goal 1, work only on records consolidation, reconciliation and verification. Do not edit source code, change CI, build APKs or publish releases. When Goal 1 is complete, report and wait for the user's direction. Do not assume permission to start Goal 2. Continue respecting explicit sequencing and approval boundaries.

## Repository roles
- `Myai-records`: authoritative records.
- `MyAi-source-code`: Android source, architecture documentation and tests; source work paused.
- `MyAi-2.0-beta`: tested beta releases and documentation; no APK published there.
- `myai-growing-mind`: preserved legacy repository; do not modify without explicit approval.

All three new repositories are public by user direction. Never store secrets or credentials.

## Recovery behaviour
Resume directly from the latest checkpoint, identify the current task and continue within its scope. Distinguish verified facts from plans and historical results. Verify every substantive GitHub write by fetching it back. If access fails, diagnose and ask only when user action or permission is genuinely required. ChatGPT cannot run background work between messages or after a chat closes.
