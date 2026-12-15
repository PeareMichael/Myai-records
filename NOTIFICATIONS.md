# MYAI Roadmap — Notifications Message Board

## Purpose and limits

Persistent in-project message board for messages related to the MYAI Development Roadmap. It is opened from the Notifications section of `/r`.

This is not push notification delivery, email, an external messaging service, a live alert system or background monitoring. A message recorded here is stored in the project records; it is not automatically delivered to another person.

## Message format

Each message must have:
- A unique ID in the form `N-001`, `N-002`, and so on. Never reuse IDs.
- Date recorded (use the actual date available at the time of saving).
- Author: User or Assistant (or another explicitly identified source).
- Exact message content supplied or approved by the user.
- Optional related Roadmap section, goal, task or suggestion ID.
- Status: Unread, Read or Archived.

## Actions in the /r Notifications section

- **View messages:** show unread and read messages, newest first, with ID, author, date, related reference and status. Archived messages are available separately.
- **Leave a message:** ask for the message text and optional Roadmap reference. Save only after the user supplies/approves the exact text.
- **Mark as read:** update the selected message's status and verify the saved change.
- **Archive:** set the selected message to Archived; preserve its content and history.
- Show the unread count. Do not count archived messages as unread.
- Assistant-authored messages may be added only when the user explicitly asks the assistant to leave a message.

## Current messages

No messages have been recorded yet.

## Operating rules

1. Append new messages; never overwrite an existing message or reuse an ID.
2. Preserve exact message wording. Do not paraphrase user messages when recording them.
3. Do not invent authors, dates, recipients, acknowledgements or delivery/seen status.
4. If a message's meaning or exact wording is unclear, ask before saving.
5. After every change, fetch this file again and verify the message/status.
6. Archive rather than delete. Keep a visible history.
7. This board is reviewed when the user opens it; no background monitoring is implied.
