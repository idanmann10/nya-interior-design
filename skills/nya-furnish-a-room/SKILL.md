---
name: nya-furnish-a-room
description: "Use when someone wants to turn a concept image, mood or room description into real products, has renders or concept images and asks what to do next, asks to find, compare or replace furniture, lighting or finishes, or wants a shopping list or FF&E schedule for an NYA project."
---

# From concept to real products

A picture cannot be ordered. This turns a look into real pieces that fit the room and can be shown to a client.

## Before searching

1. Read the room with `get_project_design`. Reuse what is already chosen.
2. If there is a concept image, look at it first: use the one in this chat, or open a saved one with `get_project_file`. List the pieces you see and let the user correct the list. That is more useful than a list of questions.
3. Then ask only for the limits that rule pieces out: room size, budget and date needed. Ask about children or pets when choosing fabric.
4. Put the pieces in order. Start with the ones that fix the layout: sofa, bed, table, rug. Then lighting, then accessories.

Work on one room at a time.

## Choose

- Size first, then function, then style.
- Give one recommendation and at most one alternative for each piece. Explain the choice in one sentence tied to the brief.
- Use only products with a live page you opened or the user supplied. If you cannot open web pages, ask for links. Never make up a product, price, size, stock level or lead time.
- Write "not confirmed" for anything the page does not say.

## Check the fit

Starting points for a living room. The real room and local rules come first:

- 30 to 36 in (76 to 91 cm) for a main walkway
- 14 to 18 in (36 to 46 cm) between sofa and coffee table
- 12 to 18 in (30 to 46 cm) of floor showing around the rug

Also check hearths, radiators, door swings, sockets, and the path through doors, stairs and lifts. For a sectional, confirm which side is long when facing it.

## Save the choices

1. Show the list: piece, size, finish, price, delivery time and why.
2. When the user agrees, save the links with `save_project_selection`, up to ten per call, in the right room. If the room is missing, ask, then use `create_selection_area`.
3. Compare the saved total with the budget. Say which prices are missing and that delivery and tax may be extra.

Saved pieces are private drafts. The client can read a piece's note once it is shared, so use the note for why the piece belongs. Never put a trade price, markup or private comment in it.

## Next

Once the main pieces in a room are chosen, offer to prepare it for the client with `nya-client-presentation`. If it is the user's own home, offer to share it with whoever decides with them.
