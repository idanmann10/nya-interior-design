---
name: nya-photos-and-files
description: "Use when an interior designer wants to save a room photo, floor plan, quote, spec sheet or other file to an NYA project, when an upload to NYA fails, or when they want to use saved photos for a private review or a concept render."
---

# Photos and files

## Save a file from the chat

1. Find the project with `list_projects`. Ask which one if it is unclear. If there is no project yet, offer to create one from a name.
2. If the upload tools are available, pass the user's actual attachment:
   - `upload_project_image` for a photo, plan or concept image.
   - `upload_project_file` for a PDF, spec sheet, quote or CSV.
3. Save one file per call. Use a new `request_id` for each file, and reuse it only to retry that same file.
4. Report each file as saved or not saved, using the returned record. Link to the project's Files.

Never type a download URL, a file ID or a path such as `/mnt/data/...` yourself. If no file is attached, ask the user to attach it.

## When an upload does not work

1. Retry once with the same attachment.
2. If it fails again, or this assistant has no upload tools, call `get_project_upload_link` and give the user the link. It opens the upload window for that project in NYA.
3. Say that nothing is saved yet. When the user comes back, check with `get_project_design` if it is available.

This link is also the quickest way to add many photos at once.

## Limits

- Photos: PNG, JPEG, WebP, HEIC from an iPhone, AVIF, GIF and TIFF. Large photos are reduced.
- Documents: PDF, text, CSV, Markdown and JSON up to 12 MB in chat, or 20 MB in NYA.

## After saving

Say the images are in the project's private Files, then offer one next step. For a concept or render, offer to list the pieces in it and find real ones with `nya-furnish-a-room`. If the user wants the client's view on the images first, use `nya-client-presentation`.

## Use saved photos

- **Private photo PDF:** when a result includes `photo_review`, offer its link. The user picks the photos in NYA. Nothing is sent to a client.
- **Concept render:** if `render_project_image` is available, confirm the source photo and say it is sent to OpenAI. Then start the render and check it with `get_project_render`.
- **Share with a client:** use `publish_project_image` only when the user clearly asks. Explain first that clients with selection access can see it and that anyone with the image URL can open it.
