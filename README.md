# 2027 — The Year I Become More

An interactive personal vision board for 2027, built as a responsive, standalone website.

## Experience

The opening hero now uses the included `assets/cover.png` artwork. The board brings six areas of intention into one editable space: career growth, financial freedom, entrepreneurship, health and discipline, personal brand, and life experiences.

## Features

- Cinematic cover image integrated into the live page and social preview metadata.
- Six editable vision areas with personal mantras, next actions and optional target dates.
- Rearrange cards with desktop drag-and-drop or on-card up/down controls (including touch devices).
- Mark milestones and see the live completion indicator.
- Add or delete custom visions.
- Save changes in browser local storage.
- Export a JSON backup and import a previously exported board.
- Responsive desktop and mobile layouts, keyboard-accessible controls, and reduced-motion support.
- No backend, framework, or build step required.

## Run locally

Keep `index.html` and the `assets/` folder together, then open `index.html` in a modern browser. The cover image is loaded from the relative path `assets/cover.png`.

## Publish with GitHub Pages

1. Keep `index.html` at the repository root.
2. Keep the cover image at `assets/cover.png`.
3. In repository Settings → Pages, publish from branch `main` and folder `/(root)`.
4. Wait for the Pages deployment, then open the public Pages URL.

## Privacy note

Vision edits and milestone status are stored in local storage in the current browser only. They are not uploaded to a server. Use **Export my board** to create a portable JSON backup. Social preview image metadata points to `assets/cover.png`.
