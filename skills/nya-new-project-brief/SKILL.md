---
name: nya-new-project-brief
description: "Use when someone starts an interior design project, pastes notes from a first call about a project that is not in NYA yet, asks whether a budget is enough, or wants to turn the rooms, images and ideas already in this chat into an NYA project. Works for a designer's client or the user's own home."
---

# Start a project from a brief

Turn what the user already has into a one-page brief, then into an NYA project with rooms and first tasks.

## Ask only what is missing

Read the chat first and skip anything already said. If the user mentions a floor plan, photos or notes, ask for those before anything else. Then ask at most three short questions in one message, starting with the rooms, the budget and the date.

Write the rest as **Unknown** in the brief and pick it up later:

- Client project or their own home, and where it is
- What must stay, and what does not work today
- Who uses the space: children, pets, access needs
- Whether the budget includes labor, delivery and tax
- Who makes the final decision. Include a partner early, so they do not see the design for the first time at approval.

If the user does not know the budget, offer a low, middle and high approach. Take ranges from their past projects or prices they give you. Label anything else as a rough guess.

## Write the brief in chat

- **Goal:** one sentence in the client's words.
- **Rooms:** in the order they should be designed.
- **Must keep / must avoid**
- **Budget:** what it covers, by room if known. Keep some aside for surprises.
- **Decisions needed first:** layout before furniture, large pieces before accessories.
- **Unknown:** measurements, dates or costs nobody has confirmed.

If the budget does not fit, suggest doing the project in phases or fewer rooms. Do not quietly lower quality.

## Save it

1. Check `list_projects` for the same project. If it is new, ask one question that covers everything: "Create Oak Street with these three rooms, this brief and these four tasks?"
2. After a yes: `create_project`, then `create_selection_area` for each room, `save_project_note` for the brief and `create_project_task` for each task.
3. Save images from the chat with the `nya-photos-and-files` steps.
4. Say what was saved and link to the project.

Keep budgets and private details in the note, never in task titles. Anyone with the subcontractor link can see tasks.

## Their own home

Leave out clients, markup and contracts. Help them settle the layout before buying anything, measure doors and stairs, and do floors and paint before furniture arrives. A partner can use a client link to approve pieces.

## Next

Offer one step: choose the first room and find its largest piece.
