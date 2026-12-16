# MYAI 2.0 — Priority Continue Checkpoint
Date: 16 December 2026

## Active programme state

- Active goal: G-03 / M2 — deliver the Foundation Test Beta.
- G-16 remains the approved next goal after G-03.
- Full-speed continuation remains authorised within recorded approval boundaries.
- No emulator testing.
- No debug APK has been built or uploaded in this continuation.
- The current source workflow runs Android unit tests and `compileDebugKotlin`; it does not package an APK.

## Live repositories

- Records: `PeareMichael/Myai-records` (authoritative).
- Source: `PeareMichael/MyAi-source-code`, branch `main`.
- Current source branch HEAD at checkpoint: `c5249611f4250b06ad94dcdcfe9cdba828577301`.
- Legacy `PeareMichael/myai-growing-mind` remains read-only. Do not confuse its run #191 APK artifact with current-source evidence.

## Verified source changes

1. Commit `9d2d7741458a1e835fc5a672fcc9332cc7b41d60`: added missing Compose `horizontalScroll` and `java.util.Locale` imports to MainActivity. Read-back verified.
2. Commit `72f620472dc48fae701ad2464e13fda824a799db`: added local-only chat composer and explicit non-AI status notice.
3. Commit `5b41250ba735cadb154d9a75182eae5228a69267`: restored slate/blue palette in MainActivity.
4. Commit `e21fcb329fa6d11fed230cec9d44f98e3ba5eecb`: applied slate/blue palette to MemoryPage.
5. Commit `f39c1353638741d6ce7788dc25473d47f33efef2`: aligned Home chat layout with the read-only old reference; right/left bubbles, composer and clear non-AI notice.
6. Commit `e81d111e644eacbdeb6ae5d4202575c85a96c69e`: matched muted/primary text and divider tones in MainActivity.
7. Commit `e33dc98d7a28d24ef651e9168fdd6e7012e7b771`: matched muted/primary text and panel tones in MemoryPage.
8. Commit `353952059403e41eaf177755f61b1ee2792dbdde`: added `docs/MYAI_ORIGINAL_SKIN.md`.
9. Commit `c5249611f4250b06ad94dcdcfe9cdba828577301`: added `docs/MYAI_VISUAL_ACCEPTANCE.md`.

Every source/document write was fetched back and checked.

## Visual reference and implementation

- Read-only reference source: legacy commit `9bd28676dd02f900049c1e5bb67e533e2bfaab7d` in `myai-growing-mind`.
- Current user-approved direction: grey/dark slate with blue accents and animated blue speech wave; historical teal and yellow/gold accents are not to be restored.
- Palette in active UI: background `#101923`; panel `#1B2936`; raised panel `#243443`; blue accent/wave `#2589D8`; muted text `#B0BEC8`; primary text `#F1F5F9`; divider `#344653`.
- MainActivity Home now uses the reference-style chat-first arrangement, blue waveform, message composer and bubbles. Chat is explicitly local-only; no message is sent to an AI model or saved as Memory. The system notice is not an AI response. In-session history is bounded to 20 items and displays the latest 8.
- MemoryPage uses the same slate/blue palette.
- Visual acceptance checklist and skin specification are in the source repo. Pixel-equivalence and physical-device visual checks are not complete.

## CI evidence

Current source GitHub Actions workflow runs:

- #63, ID `49930870732`, commit `9d2d774...`: unit tests and Kotlin compilation passed.
- #64, ID `49931230883`, commit `72f6204...`: passed.
- #65, ID `49931288989`, commit `5b41250...`: passed.
- #66, ID `49931350814`, commit `e21fcb3...`: passed.
- #67, ID `49931481200`, commit `f39c135...`: passed.
- #68, ID `49931532092`, commit `e81d111...`: passed.
- #69, ID `49931537853`, commit `e33dc98...`: passed.
- #70, ID `49931577275`, commit `3539520...`: passed.
- #71, ID `49931661617`, commit `c524961...`: passed.

The verified workflow steps are Android unit tests and `compileDebugKotlin`. No debug APK packaging/upload and no emulator/device tests occurred in these runs.

## Task-line status

- T-025: slate/blue palette applied to Home and Memory; source CI passes through current code; screenshot/device visual verification remains.
- T-026: acceptance criteria documented in `docs/MYAI_VISUAL_ACCEPTANCE.md`; matched screenshots and physical-device verification remain.
- T-032: persistent TEST history and separate DATA REPORT retained; Home chat-first local preview implemented; unit tests and source compilation pass; physical-device checks remain.
- T-005: current-source unit tests and source compilation verified; direct Android lifecycle and physical-device tests remain.
- T-004: physical test awaits user device action and resolution of the model identity discrepancy below.
- T-007: offline Brain feasibility evaluation requires the exact target phone model before a hardware-specific recommendation.
- T-008: minimum end-to-end conversation flow remains pending.

## Important device identity discrepancy — user confirmation required

The runtime device identifier available to the assistant is `SM-A145P`. Public model references identify SM-A145P as Galaxy A14 4G with MediaTek Helio G80 and 4 GB RAM; A14 5G variants use different identifiers (for example SM-A146P / SM-A146B). The programme records previously specified Galaxy A14 5G.

Do not change the approved Goal Line target or make hardware-specific Brain recommendations until the user confirms the exact model shown in Settings > About phone. Ask the user to confirm the model number.

## Next action

Ask the user to confirm the exact model shown in Settings > About phone. After confirmation, reconcile the target-device references and complete T-007's hardware-specific feasibility assessment. Continue remaining source/CI work within approved scope. Ask whether the user wants a debug APK after the major UI increment; do not build or upload one unless the user explicitly says yes.
