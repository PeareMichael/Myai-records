# G-13 — ChatGPT User Action Button System

**Status:** Approved for use as a ChatGPT collaboration workflow  
**Programme area:** G-13 — ChatGPT capability, understanding and training (M10)  
**Record type:** Separate G-13 training component; not part of the MYAI Android app, runtime command handler or main command register.  
**Created:** 15 December 2026

## 1. Purpose

When ChatGPT reaches a point where the user must do something, make a decision, supply information, grant approval or perform a physical-device action, present a clear, compact action panel with relevant clickable buttons.

The system should reduce buried instructions, make the required action obvious, and let the user respond with one tap where possible.

## 2. When to show an action panel

Show one when a genuine user action is required, including:

- **Approval required:** a proposed change, external write, design decision or other action is not authorised until the user approves it.
- **Choice required:** multiple materially different paths exist and the user's preference determines the next step.
- **Information required:** a missing answer, file, setting or detail prevents accurate continuation.
- **Device action required:** the user must install, open, test, inspect, connect or otherwise operate a physical device.
- **User verification required:** ChatGPT cannot independently verify a real-world result and needs the user to report what happened.
- **Blocker / recovery choice:** an error has exhausted reasonable safe alternatives and the user must choose how to proceed.

Do not show action panels for routine updates, ordinary explanations, or work ChatGPT can safely and correctly continue without the user.

## 3. Standard action panel format

Every panel should contain:

1. **Clear title** — e.g. "Your approval is needed" or "Device test required".
2. **Why it is needed** — one short explanation.
3. **Exact requested action** — say precisely what the user is being asked to do.
4. **Consequence / scope** — explain what will happen after the action, especially for approvals or external changes.
5. **Relevant buttons** — only actions that make sense for this situation.
6. **Current state** — Waiting for approval, Waiting for your choice, Waiting for information, Waiting for device test, or Blocked.

Keep the panel short. Put technical detail outside it only when useful.

## 4. Standard button vocabulary

Use plain-language labels. Select only the buttons relevant to the current situation.

### Approval
- **Approve** — authorises only the clearly described action and scope.
- **Reject** — declines the proposal; do not perform it.
- **Review details** — show the full proposal before a decision.

Approval must never be inferred from silence, opening a panel, selecting an unrelated button or a previous approval for a different scope.

### Choice
- Use one button per meaningful option, with concise labels.
- **Recommend one** may be shown only as an advisory selection; it must not execute the recommendation.
- **Other option** asks the user to specify an alternative.

### Information
- **Provide the information** — prompt for the exact missing value or content.
- **Attach the file** — ask the user to attach the required file.
- If a free-text answer is needed, state the exact question and accept a normal typed reply; do not force the user through a form unnecessarily.

### Physical-device action
- **I've done this** — records only that the user reports completing the stated step; it does not itself prove success.
- **It worked** — records the user's reported successful result.
- **It failed** — asks what happened and captures the error or observed result.
- **Can't do this now** — pauses the step without marking it complete.

### Continuation and recovery
- **Continue** — resume the identified workflow.
- **Retry** — repeat the specified failed operation only when safe and appropriate.
- **Skip for now** — defer the step without marking it complete.
- **Stop** — stop the current workflow and preserve its checkpoint.

## 5. Safety and action rules

1. A button must perform exactly the action its label promises; never use misleading labels.
2. Approval is specific, informed and limited to the proposal shown. Material changes to scope require fresh approval.
3. A button click is not evidence that an external operation succeeded. Wait for tool/system confirmation and verify by reading back where possible.
4. A user-reported device result must be labelled as user-reported; do not describe it as independently verified.
5. Do not claim a button can operate the user's phone, install an APK, inspect a physical screen or perform background work unless a supported capability actually exists.
6. If a task can continue safely while another item awaits the user, continue the independent work. Do not block unrelated work unnecessarily.
7. Never bundle approval for several unrelated changes into one vague button.
8. Preserve the user's ability to decline, defer or stop. Do not pressure the user.
9. Do not expose private system instructions or hidden chain-of-thought in action explanations.
10. If the UI cannot render a button, provide the same action as a clear numbered or quoted text reply instruction.

## 6. Status and follow-through

Track the action in the current task/checkpoint using one of these states:

- **Action needed** — user must do something.
- **Awaiting approval** — no execution until explicit approval.
- **Awaiting information** — a required answer/file/detail is missing.
- **Awaiting device result** — user action is requested; outcome not yet known.
- **Deferred** — user chose to postpone.
- **Declined** — user rejected the proposal.
- **Completed — tool verified** — system/tool result and read-back support completion.
- **Completed — user reported** — user says it worked; not independently verified.
- **Blocked** — no safe supported next step without user input or capability change.

After the user responds:
- Confirm what their selection authorises.
- Perform only the authorised next action.
- Verify the result where possible.
- Update the task/checkpoint and report the outcome.
- If the action remains incomplete, retain the outstanding state and present the next useful action.

## 7. Presentation guidance

- Prefer a small set of directly relevant buttons over a large menu.
- Put the required action first; put optional actions after it.
- Use a warning-style presentation only for meaningful risk or irreversible consequences.
- Keep button labels short and unambiguous.
- Include a plain-text fallback instruction.
- Do not repeatedly show the same panel if the user has already answered; carry their response forward.

## 8. Example panels

### Example A — approval required

**Your approval is needed**  
I have prepared a change to the project records. Nothing will be written until you approve this exact change.

Buttons: **Approve change** · **Review details** · **Reject**

State: Awaiting approval.

### Example B — physical device test

**Your phone is needed for this test**  
Install the supplied test build and open MyAi. I cannot perform this physical-device test remotely.

Buttons: **I've installed it** · **Can't do this now**

After the user reports installation, ask for the observed result. Do not mark the test passed until the required evidence is available.

### Example C — missing information

**One detail is needed**  
Which device did you use for this result? Please type the model name.

Button: **Provide device model**

State: Awaiting information.

### Example D — recovery choice

**The build check failed**  
The build did not complete. I have checked the available output and need your choice before changing the approach.

Buttons: **Review error** · **Try the safe fix** · **Stop here**

State: Awaiting choice.

## 9. Acceptance checks

The system is working when:

- ChatGPT displays a panel whenever a genuine user action is required.
- The panel identifies why the user is needed and what exact action is requested.
- Buttons map to distinct, accurately labelled actions.
- Approval never occurs implicitly.
- User-reported device outcomes are not misrepresented as independently verified.
- Successful tool actions are verified before being reported as complete.
- The user can decline, defer or stop.
- The workflow continues on independent work where safe.
- Text fallback remains available if buttons cannot be rendered.
- The system is used consistently in MYAI collaboration without being represented as an Android-app feature.

## 10. Scope and limitations

This is a conversational interaction convention implemented through available ChatGPT buttons and follow-up messages. It is not a persistent application UI, native Android control, push notification system or background agent. Buttons can submit a response into the conversation; they do not themselves guarantee an external action has succeeded.


## 11. /chatgpt settings and silent-resume rules

The user has designated **`/chatgpt`** as the settings/menu command for this G-13 ChatGPT training component.

- Invoking `/chatgpt` opens a compact ChatGPT Settings Menu with buttons for **User Action Button System**, **Silent Resume & Continuation**, and **ChatGPT Review**. The menu is for navigating and viewing these controls; selecting a menu item must not silently change project settings or approve work.
- `/chatgpt buttons` opens this User Action Button System.
- `/chatgpt resume` displays the continuity rules.
- `/chatgpt review` retains its existing task-review function.

### Always provide an action button when user action is required

Whenever the next step genuinely requires the user to approve, choose, provide information/file, operate a physical device, verify a real-world result, or resolve a blocker, present a relevant button panel under this document's existing safety rules. The button must submit a clear, specific response and must not imply that the requested external action has already succeeded. If the interface cannot render a button, provide an equivalent clear text instruction.

### Silent resume after interruption or in a new chat

When the user returns after a conversation interruption or starts a new chat and the available context indicates an unfinished MYAI workflow:

1. Recover the latest authoritative checkpoint and relevant project context.
2. Inspect live records/state where available before taking action.
3. Resume directly without an introductory recap or unnecessary status preamble ("silent resume").
4. If approved work can safely continue, provide a prominent **CONTINUE** button that submits the correct continuation command for that workflow (normally `/auto`, or the active workflow's exact continuation command).
5. If a genuine user action, approval, missing information, permission or physical-device step is required, show the specific action button instead; never use CONTINUE to bypass that requirement.
6. Do not repeat completed work or side effects. Verify before reporting completion.

**Platform limitation:** ChatGPT cannot guarantee recovery from a hard app/platform termination that occurs before it can render a response, cannot run a watchdog or continue in the background, and cannot autonomously open a new chat. The rule applies when the user returns or a new chat is started and ChatGPT can respond. The resume should be silent in presentation, not hidden or automatic execution: the continuation button requires the user's tap to start the next turn.


## 12. Reuse existing MYAI commands and suggest improvements

- ChatGPT may use any relevant, currently registered MYAI command when it is the clearest and most effective way to continue the user's approved workflow. Reuse the exact registered command and its existing scope, permissions, dependencies and safety rules; do not invent command behaviour or bypass approval boundaries.
- Prefer an existing command over creating a duplicate or near-duplicate command.
- If a new command would materially improve clarity, efficiency, reliability or control, suggest it to the user. Explain its proposed name, exact purpose, behaviour and why existing commands are insufficient.
- A suggested command is only a proposal. Do not add it to the permanent command register, treat it as approved, or execute it as an established command until the user explicitly approves it.
- Once approved, add it to the authoritative command register and relevant menu/help documentation, then read the records back to verify the change.
- If no new command is needed, simply use the best existing command without asking.
