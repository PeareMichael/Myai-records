# MyAi 2.0 — Minimum Conversation Flow Specification

Status: T-008 specification complete; implementation prioritised under T-039 for inclusion in the next APK.
Date: 16 December 2026
Target baseline: Samsung Galaxy A14 4G, 4 GB RAM.

## Purpose and scope
Define the smallest genuine end-to-end text conversation path for the Brain integration required in the next APK. This remains a design/acceptance specification, not evidence that Brain or offline inference is implemented. The user's 16 December 2026 decision supersedes the earlier Foundation-only next-build scope: genuine Brain conversation is now required in the next APK candidate and must be delivered through T-039.

## Required request path
1. **Input and session** — accept user text, reject empty/oversized input, assign a request/correlation ID, and attach only the bounded current-session conversation context. The first prototype should use a conservative context limit; the UI must show sending, responding, cancellation and failure states.
2. **Conversation coordinator** — validate the request, enforce timeout/cancellation and payload limits, assemble approved context, then call the Brain interface. UI code must not call the model runtime directly.
3. **Controlled Memory context** — Brain requests relevant records through the Memory interface using a declared purpose and retrieval policy. Memory returns only the minimum relevant records with provenance and their Fact/Experience/Imagination classification. Brain never reads the database/preferences directly. No Memory result may silently change protected Identity.
4. **Brain inference** — the Brain adapter calls a local model runtime behind a provider-neutral interface. The initial hardware experiment targets a tiny quantised GGUF model (approximately 0.3B–0.6B), CPU inference and 1,024–2,048-token context on the Galaxy A14 4G. A 1B model is experimental only after measured memory and thermal checks. The runtime must report model readiness, loading, out-of-memory/runtime errors and cancellation truthfully.
5. **Response validation and display** — return generated text with request ID and timing/status metadata. Render it as an assistant response only when it came from the Brain. If the Brain is absent or fails, show a clearly labelled system status/error; never substitute a scripted placeholder and call it an AI answer.
6. **Optional Speech output** — after text is available, pass the same response to the Speech capability when enabled. Speech failure must not discard the text response. TTS is an output adapter, not the Brain and not speech recognition.
7. **Memory write path** — do not save every transcript automatically. Any candidate Memory write must go through Memory classification, provenance and the approved user-control/policy rules. Preserve Fact, Experience and Imagination as distinct categories; ambiguous classification remains explicit. A Memory write failure must not erase the response.
8. **Session continuity** — keep a bounded, ordered in-session turn history for multi-turn context. Session history and persistent Memory are separate stores with separate retention/clear controls. On app restart, do not imply continuity unless the approved persistence mechanism actually restored it.

## Module boundaries
- Presentation: input, response display and truthful status; no direct model/storage access.
- Conversation coordinator/Core: request lifecycle, bounded context, routing, timeout and cancellation.
- Brain: model/runtime adapter and response generation; Memory access only through the Memory contract.
- Memory: classification, retrieval, provenance and persistence; owns its data.
- Speech: Android TTS adapter, independent of inference.
- Identity: protected rules remain authoritative; Brain, Memory, Learning and Personality cannot silently rewrite them.
- Diagnostics: record bounded technical events only; never log prompts, response text, Memory contents or protected Identity data.

## Minimum acceptance tests
- Empty and oversized input is rejected safely.
- A request receives a unique correlation ID; cancellation and timeout terminate the correct request.
- Two or more turns use only the bounded current-session context and preserve turn order.
- Relevant Memory retrieval is policy-scoped, provenance-bearing and does not expose unrelated records.
- Fact/Experience/Imagination labels remain distinct; uncertain classification is not silently upgraded to Fact.
- Brain-unavailable, model-load failure and out-of-memory states are clearly reported; no fake AI reply is shown.
- A real local model response is distinguishable from system messages and is produced without network access after model provisioning.
- Optional TTS speaks the generated response; TTS failure leaves the text visible.
- Memory persistence follows explicit user controls/policy and survives restart only when verified.
- Diagnostics contain technical status only, not conversation or Memory content.
- On the Galaxy A14 4G, measure model load success, peak memory, generation speed, context stability, battery drain and thermal throttling. Do not infer these results from another handset.

## Implementation constraints and open verification
- Current source is a single Kotlin/Compose Android app module (minSdk 26) and currently has no NDK/CMake/JNI or inference-runtime dependency. Native llama.cpp integration would be a material source/build change requiring deliberate NDK/CMake/JNI and arm64-v8a packaging work.
- The current manifest has no Internet permission. Preserve the local-only boundary unless a separate user-approved connectivity design is made.
- No model has been loaded or benchmarked on the user's physical phone. No implementation or debug APK is authorised by this specification alone.
- The original Foundation Test Beta acceptance boundary required Orientation, Memory, Diagnostics and Speech TTS. The user's 16 December 2026 decision supersedes that exclusion for the next APK candidate: the next APK must also include a genuine Brain. Preserve all original foundation checks and use this specification as the Brain/conversation acceptance contract.


## Existing implementation reconciliation — 16 December 2026
This document is an acceptance contract, not a statement that the Brain implementation is absent. The preserved MYAI v0.2.2 Master already contains the `BrainEngine` contract, `ConversationCoordinator`, `LlamaCppBrainEngine`, private GGUF model store/import and validation, native llama.cpp JNI integration, streaming/cancellation and Home chat wiring. Reuse and audit these components. The remaining proof is exact development-branch parity/approved deltas, CI/source tests, successful loading of the intended supported GGUF model, genuine generated multi-turn responses, and physical Galaxy A14 4G stability/performance. Do not implement a second runtime or duplicate conversation coordinator without demonstrated need.
