---
name: nya-client-feedback
description: "Use when an interior designer asks what the client said, whether a client approved, what is still waiting, how to chase a client who has not replied, or how to handle a declined piece or a list of changes."
---

# Handle client answers

## Read the answers

- If the user names a client, find the project with `list_projects` and `client_name`.
- Across projects, call `get_studio_followups`. For one project, call `get_project_brief`.
- Lead with `client_decisions`: declined first with the client's reason, then approved. Then unread questions, then pieces still waiting.
- An answer with `image_id` is about a shared image, not a product. A declined image means the direction changes: read the reason before choosing more pieces. An approved image can carry a note. If the note asks for a change, treat it as open work.
- `client_decisions` covers recent answers only. For the full status of a piece, use its recorded approval status.

## When something is declined

1. Find out why before replacing it: size, price, color, comfort or style. If there is no reason, draft a question for the client.
2. Say what else changes. A new sofa can affect the rug, the table and the budget.
3. Offer one replacement that fixes the reason given, using `nya-furnish-a-room`.
4. Save it as a new draft. Ask the designer to mark the old piece as replaced in NYA, because chat cannot do that.
5. Send the replacement as the next round with `nya-client-presentation`. Do not send approved pieces again.

## When the client sends a list of changes

Sort it in chat into **approved**, **change**, **question** and **new request**. Point out anything that conflicts. A new request may need a new price or date, so ask the designer how to treat it. Ask if this is all the feedback before starting the next round. Two rounds is a common limit, but follow the designer's agreement.

## When the client is silent

Read `get_project_design`. `sent_at` is when a piece was put on the client page, not when the client saw it or got the message, so ask if the link was sent. A `draft` was never shown. Do not chase it.

Common starting points, unless the designer's agreement says otherwise:

- Small swaps: 3 to 5 working days
- Furniture and finishes: about 7
- Layout or large costs: about 10

Draft a friendly reminder first. Name the one or two decisions that hold up the most work and the real effect of waiting. If there is still no reply, draft a firmer note. Never invent urgency.

## Rules

- Silence, an opened link or a kind comment is not approval.
- If the client approved by phone or email, ask the designer to record it in NYA.
- Draft messages in chat. The designer sends them.

## Next

When a piece is approved, offer `nya-pre-order-check` before it is ordered.
