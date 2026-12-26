---
name: nya-client-presentation
description: "Use when an interior designer wants to present a room, show a design or options to a client, share selections, get sign-off, or asks how to send work for approval. Prepares one room in NYA and creates a client link where the client can approve or decline each piece."
---

# Present a room for approval

Give the client a small set of clear decisions, not a folder of files.

## 1. Choose one round

- Present one room, or one group of related decisions. Several small rounds get answers faster than one large one.
- The layout should be agreed before furniture. If it is not, say so. The designer settles the layout with the client first, or sends the plan as an image for approval.
- Show one recommendation for each piece, and two choices at most.

## 2. Check it is ready

Read `get_project_design` for each piece: photo, size, finish, price, delivery time and note. A good note says in one sentence why the piece belongs, in terms of what the client asked for. **Clients can read this note.** Flag any note with a trade price, markup or private comment.

Then call `get_project_sharing`. If an active link can already approve selections, new pieces appear on it as soon as they are sent. Check what that link shows, including prices (`can_view_prices`), money and documents. If there is no such link, NYA makes one that shows selections and their prices, nothing else.

## 3. Ask once

Put everything in one message and ask for one yes:

- The pieces, each with its price and note as the client will see them
- What is missing. Offer to send anyway. Never fill a gap with a guess.
- What the link shows. To hide prices, the designer must change the link in NYA first.

> Ready to share the kitchen? Five pieces: … Two have no price. Your client will see the prices on the other three. Send as is, or add the two prices first?

If the user has already said exactly what to send and knows prices will show, do not ask again.

## 4. Send

1. Call `send_selections_for_approval` with the agreed IDs.
2. Read `link_shows` in the result and confirm it matches what you described. If it does not, say so before the link goes out.
3. Give the user the link and a short message to copy. NYA does not contact the client.

## Images

A client can approve or decline an image too: a render, a plan or a mood image. Use this early, to settle the direction before choosing products.

1. Images must be saved in the project's Files. Save the ones from this chat first.
2. Pick the few that need an answer, 10 at most. Give each a short caption that says what the client is deciding, such as "Kitchen, option A".
3. In the same message where you ask for the yes, say that anyone with a shared image's address can open it.
4. Call `send_images_for_approval`. It returns the same client link as the products.

Approving an image is not approval of the products in it. Send those separately.

To show an image without asking for an answer, use `publish_project_image`.

## The message to the client

Write it in the client's language and keep it short:

> Hi [name], the living room is ready for you. I kept it warm and low so the garden stays the focus, as you asked. Please approve or decline each piece by Thursday. If something isn't right, tell me why and I'll adjust it. [link]

## After sending

If there is a date the answer is needed by, offer one follow-up task. When the user returns, check for answers with `nya-client-feedback`.

Opening the link is not approval. Only the client's own answer in NYA counts.
