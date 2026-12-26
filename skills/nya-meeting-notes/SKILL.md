---
name: nya-meeting-notes
description: "Use when an interior designer pastes or dictates notes from a client meeting, call or site visit and wants them organized, saved to an NYA project or turned into tasks."
---

# Meeting notes to tasks

1. If there are no notes yet, ask for them. Rough notes are fine.
2. Draft three short lists in chat: **Decisions**, **Open questions** and **Tasks**. Use only what the notes say.
3. Find the project with `list_projects`. Ask if it is unclear. Offer to create it if it does not exist.
4. Ask for one approval that covers the draft, for example "Save this note and these four tasks to Oak Street?"
5. After approval, save the recap with `save_project_note`, then each task with `create_project_task`.
6. Confirm what was saved with links, and name anything that failed.

If the user already named the project and gave a complete instruction to save, do not ask again.

## Rules

- Write task titles as a short action: "Send two warmer countertop options".
- Keep private details such as budgets, addresses and opinions about the client out of task titles. Anyone with the project's subcontractor link can see task titles and due dates.
- Add a due date only when the user gives one. Turn "Friday" into a calendar date and show it before saving.
- Never record a client's comment as approval.
- Use a new `request_id` for each note and task. Reuse it only to retry that same save.
