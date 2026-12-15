# /chatgpt — ChatGPT Settings Menu

**Programme area:** G-13 — ChatGPT capability, understanding and training  
**Status:** Approved conversational workflow  
**Purpose:** A simple menu for viewing and managing the MYAI-specific ChatGPT collaboration rules.

## Menu

When the user enters `/chatgpt`, show these navigation buttons:

1. **User Action Button System** — show when and how ChatGPT must provide a button for a user action.
2. **Silent Resume & Continuation** — show how ChatGPT recovers unfinished work after an interruption or in a new chat, then offers a continuation button.
3. **ChatGPT Review** — review the actual tools/actions used, information accessed, changes made, approval boundaries, verification and limitations.

## Commands

- `/chatgpt` — open this menu.
- `/chatgpt buttons` — open `CHATGPT_USER_ACTION_BUTTON_SYSTEM.md`.
- `/chatgpt resume` — show the silent-resume rules in `CHATGPT_USER_ACTION_BUTTON_SYSTEM.md`.
- `/chatgpt review` — run the existing ChatGPT task-review workflow.

## Menu behaviour

- Menu buttons are navigation/view actions only. They do not approve changes, alter settings or start development work.
- Keep the menu compact and show only the relevant description with each button.
- Return to the menu when the user asks.
- These are conversational conventions, not native ChatGPT settings, Android commands, persistent app controls or background processes.

## Continuity promise and limitation

When the user returns after an interruption or starts a new chat, recover the latest available MYAI checkpoint and resume directly without an introductory recap. If approved work can continue safely, offer a **CONTINUE** button for the correct workflow. If user input or approval is required, show the exact action button instead. ChatGPT cannot guarantee recovery before a response can be rendered after a hard app/platform termination and cannot execute in the background; the user must tap the continuation button to start the next turn.

## Existing command reuse and new-command suggestions

The ChatGPT workflow may use any relevant registered MYAI command when it is the best fit. It must preserve that command's documented scope and approval boundaries and must not invent command behaviour.

If a new command would do a materially better job, ChatGPT should suggest it with its proposed name, purpose, behaviour and reason. The suggestion is not an approval: do not register or use it as an established command until the user explicitly approves. Once approved, update the authoritative command register and relevant menu/help records, then verify by reading them back. Prefer reusing an existing command when it already does the job.
