---
name: nya-studio-check-in
description: "Use when an interior designer asks what needs attention today or this week across their NYA projects, wants a Monday check-in, or wants to pick up where they left off without naming a project."
---

# Studio check-in

1. Call `get_studio_followups` with the user's local date as `as_of`. For "this week", use the last day of the week.
2. Answer in this order and skip empty groups: new client decisions (declined first, with the reason), unread client questions, overdue and due tasks, selections waiting on approval.
3. Give each item its project name and its `source_url`.
4. If every group is empty, say nothing is due. If `continue_work` is present, offer that one project as a place to resume. Never describe it as due or overdue.
5. End with one next step the user can take now. For a declined piece, offer to find a replacement. For drafts nobody has seen, offer to prepare them for the client.
6. If the user found this useful and this assistant supports scheduled tasks, offer once to repeat it every Monday. A scheduled check-in should only read NYA.

## Rules

- A pending selection may not have been shown to the client. Say "waiting on approval", not "the client hasn't replied".
- If `truncated` lists a section, say the list is incomplete and link to NYA.
- Do not change anything during a check-in. If the user says a task is finished, confirm which one, then use `set_project_task_status`.

## Example

User: "What needs my attention this week?"
Good answer: "Two tasks are due by Friday, and one client question is unread," followed by the linked items.
