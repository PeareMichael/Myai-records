# MYAI 2.0 — 15 December 2026 /auto command handoff

## User instruction
“Add to 6 if u stop u must inform me and give me a button to press to continue”

Then: “Save all changes we have made to myai sonit doesnt get lost then we will continue wor”

## Saved changes
- Registered global `/auto` in `COMMANDS.md` on `PeareMichael/Myai-records`, branch `main`.
- Updated `RECOVERY.md` to preserve the command definition and handoff rule.
- `/auto` applies to whichever task/workflow is currently underway, not only the active MYAI programme goal; this distinguishes it from `/focus`.
- It continues safe approved work, makes routine low-impact choices using safe defaults, diagnoses and retries sensible fixes, verifies changes, and continues independent ready work when another task is blocked without bypassing dependencies or approvals.
- It asks only for essential decisions, approvals, permissions, credentials, missing information or physical-device actions.

## Mandatory stop-and-continue rule (point 6)
Whenever the assistant has to stop while approved work remains unfinished:
1. Clearly tell the user that work has stopped and explain why.
2. Save a complete recoverable checkpoint.
3. Show a prominent one-tap **CONTINUE** button submitting `/auto` as a new user message in the same conversation.
4. On re-entry, recover the checkpoint, inspect live state, avoid duplicate actions and continue remaining approved work.
5. Never let the button bypass essential user input or approval, or create a pointless loop. Explain exactly what is needed. An explicit user instruction to stop or talk first remains controlling; resume only after a new user direction.
6. Never claim background work. The button starts a new turn and cannot recover a hard app/platform termination that occurs before a response is rendered.

## Current state / next action
This save records the command and conversation behaviour only; it does not change Android source code, run builds, or alter the active programme goal/task. On the next work turn, recover the latest authoritative MYAI development checkpoint and inspect live repository/CI state before continuing. Older records may describe different task/CI states, so do not assume they are current.
