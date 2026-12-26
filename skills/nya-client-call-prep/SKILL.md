---
name: nya-client-call-prep
description: "Use when an interior designer is about to call or meet a client about one of their NYA projects, or asks where a project left off, what was decided last time, or what is still open."
---

# Prepare for a client call

1. Find the project with `list_projects`. If several match, ask which one. If none match, check `list_archived_projects`.
2. Call `get_project_brief`.
3. Only if the user asks about them, add `get_project_schedule` for dates, `get_project_procurement` for orders or `get_project_financials` for money.
4. Write a brief the user can read in a minute:
   - **Last decided:** from the latest dated studio note. Link it.
   - **Still open:** choices and client questions without an answer.
   - **Due:** tasks with dates.
   - **Coming up:** the next events.
   - **Ask on the call:** at most three questions based on the open items.
5. Leave out any section with nothing recorded. If the project has no history yet, say so and offer to draft a first agenda.

## Rules

- Studio notes are private. Never copy their wording into a message for the client without asking.
- Notes do not prove client approval. Use the recorded approval status.
- For a client update, draft it in chat. NYA does not send messages.

## After the call

Offer to turn the user's notes into tasks. Show the draft before saving.
