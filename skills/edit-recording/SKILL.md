---
name: edit-recording
description: Edit a screen recording in Sightline with zooms, blurs and cuts as a plan the user checks and applies in the editor - join parts, find where emails, passwords and keys show, zoom on a window, blur private text. Use when the user wants a recording edited, cleaned up or made ready to share.
---

# Edit a recording

1. **Join parts.** With several recordings, call `join_recordings` (2 to 10 paths) and edit the new recording. Zooms and blurs then work across all parts.
2. **Learn the content.** Open the recording in the Sightline editor, find its id with `list_editors`, and call `inspect_recording` with `editor`.
   - `overview` gives scenes with their text and contact sheets.
   - `windows` searches the window track. A web app in a browser is found by `title_contains`, not by `app`.
   - `find_text` with `kinds` (`email`, `password`, `key`) finds where they show in the whole video.
3. **Propose.** Call `propose_edits` with `editor`, a `title` and `steps`, each with a short `label` and an `edit`. Order the steps by start time.
   - Zoom on a window with `fit_window` (`app` or `title_contains`) in `zooms`, or on a box with `fit`.
   - Blur text with `annotations` of type `blur` and `text` (`kinds`, `contains` or `findings`), not a rectangle. Sightline places the blurs for as long as the text shows.
4. **Check.** Call `inspect_recording` with `preview` (`second`, `plan_id`) to see a frame of the result before anything changes.
5. **Wait for the user.** Tell them in a short sentence per step what it does. The plan also waits in the editor's plan panel, where they can untick steps. Call `apply_plan` with the `plan_id` only after their go; use `plan_status` when they decide in the editor. Each step is its own undo step.

Writing a file or searching the whole video runs in the background. When a result has `done: false`, call again with the same arguments. If a result says a step `stopped`, propose a corrected plan.

Files outside the Agent folder work after the user allows their folder once. Read the live tool schema or https://sightlinemac.com/docs/mcp/ for other parameters. Do not invent fields.
