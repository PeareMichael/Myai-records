# MYAI 2.0 — RECOVERY GUIDE

## Start-up instructions
Treat this project as MyAi 2.0 by default. Read this guide, then read `MASTER_RECORD.md`, `GOALS.md`, `TASKS.md`, `DECISIONS.md`, `LIBRARY_RECONCILIATION.md`, `WORKSTREAMS.md`, `COMMANDS.md`, `TIMELINE.md`, `SOURCE_INVENTORY.md` and the latest checkpoint in `CHECKPOINTS/`.

## Authority
`PeareMichael/Myai-records` is the authoritative project-records repository. ChatGPT is the primary workspace. GitHub is the approved external exception for durable records, source hosting and approved release hosting.

## Current goal and sequence
1. Complete: MyAi 2.0 Records Foundation.
2. **Current primary goal: Build a working, installable and testable MyAi 2.0 beta app.**
3. After a working beta exists: continue necessary architecture refinement and source mapping, then broader development.

The user explicitly changed the immediate priority on 14 December 2026. Full architecture completion and the Source Code Map are no longer prerequisites to implementation. Preserve approved decisions and useful design work, but do only what is needed to deliver a practical beta. The older Goal Model is archived separately and must not be used. Pocket Dude remains paused unless the user explicitly says “carry on with Pocket Dude”.

## Current work boundary
Source inspection, application implementation, focused builds, automated checks and beta test preparation are now in scope. Prioritise the smallest coherent working app, preserve existing behaviour/data, avoid speculative features and verify every change. Target device: Samsung Galaxy A14 5G (4 GB RAM). A successful CI build is not proof of physical-device testing.

## Repository roles
- `Myai-records`: authoritative records.
- `MyAi-source-code`: Android source, architecture documentation and tests; source inspection and implementation are authorised within the current working-beta goal, subject to the current review and approval boundaries.
- `MyAi-2.0-beta`: tested beta releases and documentation; no APK published there.
- `myai-growing-mind`: preserved legacy repository; do not modify without explicit approval.

All three new repositories are public by user direction. Never store secrets or credentials.

## Recovery behaviour
Resume directly from the latest checkpoint, identify the current task and continue within its scope. Distinguish verified facts from plans and historical results. Verify every substantive GitHub write by fetching it back. If access fails, diagnose and ask only when user action or permission is genuinely required. ChatGPT cannot run background work between messages or after a chat closes.
