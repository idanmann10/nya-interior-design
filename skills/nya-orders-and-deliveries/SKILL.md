---
name: nya-orders-and-deliveries
description: "Use when an interior designer asks what has been ordered for an NYA project, where an ordered piece is, what is late, when something arrives, or which tracking numbers are recorded."
---

# Orders and deliveries

1. Find the project with `list_projects`. Ask if several match.
2. Call `get_project_procurement`. Follow `next_offset` until the list is complete.
3. Lead with problems: items past their recorded date, then items with no date. List the rest by expected date.
4. For each item give the vendor, status, expected date and tracking number if recorded. Leave out missing details.

Before a new order is placed, use `nya-pre-order-check`.

## Rules

- These are dates the studio recorded, not a live carrier check. Say so when the user asks if something has arrived.
- NYA cannot place, change or cancel an order from chat. Link to the project so the user can do it there.
- If an item is late, offer one follow-up task, such as asking the vendor for a new date. Save it only when the user agrees and `create_project_task` is available. If it isn't, link to the project in NYA.
