---
name: nya-product-selections
description: "Use when an interior designer pastes product links to save to a room, or wants to save or reuse something in their NYA product library."
---

# Product selections

## Save links to a room

1. Find the project with `list_projects`, then read `get_project_design` for its rooms.
2. If the room does not exist, ask before adding it with `create_selection_area`.
3. Call `get_project_sharing` and tell the user if a client can already see selections.
4. Save up to ten links in one `save_project_selection` call using `urls`. NYA reads the photo, name, vendor and price from each page.
5. Report every link as saved or not saved. For a page NYA could not read, ask for the name and price.

No project yet? Save with `save_library_product`. Later, find the item with `list_library_products` and copy it with `add_library_product_to_project`.

## Next

When a room has its main pieces, offer to prepare them for the client with `nya-client-presentation`. To find products from an image or idea, use `nya-furnish-a-room`.

## Rules

- New selections are private drafts. Nothing reaches the client until the user agrees to send it.
- Never invent a link, price or lead time. A saved price is what the page or the user said, not a quote.
- Clients can read a piece's note once it is shared. Never put a trade price, markup or private comment in it.
- Only the client's own response in NYA counts as approval.
