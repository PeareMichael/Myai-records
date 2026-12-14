# MYAI 2.0 — RECOVERY GUIDE

## Start-up instructions
Treat this project as MyAi 2.0 by default. Read this guide, then read `MASTER_RECORD.md`, `GOALS.md`, `TASKS.md`, `DECISIONS.md`, `LIBRARY_RECONCILIATION.md`, `WORKSTREAMS.md`, `COMMANDS.md`, `TIMELINE.md`, `SOURCE_INVENTORY.md` and the latest checkpoint in `CHECKPOINTS/`.

## Authority
`PeareMichael/Myai-records` is the authoritative project-records repository. ChatGPT is the primary workspace. GitHub is the approved external exception for durable records, source hosting and approved release hosting.

## Current goal and milestone sequence
The overall vision is to build MyAi into a complete, independent, evolving AI system, with the Android app as its first home. The Goal Line has three levels: overall vision, major milestones and individual goals. Read GOALS.md for the authoritative full register.

Major milestones:
1. M1 — Records and development foundation (records foundation complete; Source Code Map is deferred supporting work).
2. **M2 — Working, testable Android app (current active milestone; G-03).**
3. M3 — Core intelligence and conversation (G-10, within broad continuation goal G-04).
4. M4 — Memory and learning (G-11).
5. M5 — Human-like evolving Personality (G-05).
6. M6 — Integrated MyAi system (G-12).
7. M7 — Security, privacy and resilience (G-06, G-07).
8. M8 — Secure connected operation (G-08).
9. M9 — MyAi development ecosystem (G-09, parked).

G-02 Source Code Map is deferred supporting work, not a prerequisite gate. G-03 remains the current active goal. The exact beta acceptance boundary is still awaiting the user's decision in T-002.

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
