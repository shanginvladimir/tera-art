# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static single-page portfolio site for an art teacher/artist (German-language content), served at `tera-art.de` (see `CNAME`; looks like GitHub Pages). There is no build step, package manager, linter, or test suite. To preview, serve the repo root over HTTP (e.g. `python -m http.server`) — opening `index.html` via `file://` won't work because galleries fetch `/images/<folder>/index.json` with absolute paths, so the site must be served from the root.

## Architecture

- **Everything lives in `index.html`**: inline CSS in `<style>`, all markup, and one inline IIFE `<script>` at the end (mobile menu, always-visible sticky header, scroll-spy, lightbox, gallery loader, footer year). Page copy is German; code comments are English.
- **Sections and anchors**: `#home` (hero), `#works` (Builderserie), `#about`, `#teaching` (intro + four sub-galleries), `#exhibitions`, `#contact`. The header nav uses `Werke / Über mich / Unterricht / Ausstellungen / Kontakt`; the scroll-spy sets `aria-current="true"` on the matching link.
- **Typography**: display serif is Cormorant Garamond, body sans is Inter, loaded from Google Fonts via `<link>`; system serif/sans fallbacks are defined in `--serif` / `--sans`. There are no other external dependencies or libraries.
- **Data-driven galleries**: any `<div class="gallery" folder="NAME">` is populated at load by `loadGalleries()`. It fetches `/images/NAME/index.json` (array of filenames), renders `.gallery-item` buttons from `/images/NAME/<file>` in index order (no shuffling), shows the first 6 and, if there are more, appends a `Weitere Bilder anzeigen (N)` button after the gallery. Galleries are a CSS grid of uniform 4:3 frames (3 columns, 2 below 1100px and on phones; images use `object-fit: contain`, so nothing is cropped and rows stay aligned regardless of source size). `data-count="1"` shows one large artwork at its natural ratio; `data-count="2"` uses two centred columns. Captions are clamped to two lines so uneven titles/descriptions cannot shift the grid, and descriptions are hidden on phones.
- **Caption convention**: add the `show-caption` attribute to display captions under images. Caption/description come from the filename — `"Title - Description.jpg"`, `"Title – Description.jpg"` or `"Title -Description.jpg"` is split on the separator and the extension is stripped. Generic names (`IMG_…`, `WhatsApp…`, `DSC_…`, etc.) are treated as having no caption. Without `show-caption`, a gallery's `data-alt` attribute supplies the image alt text.
- **Privacy note**: `student-works` intentionally does **not** use `show-caption`, because its filenames contain children's names and ages. Keep that behaviour unless the site owner explicitly confirms consent to publish them.
- **Lightbox**: `wireLightbox()` runs after each gallery is built and attaches a click handler to every `.gallery-item`; it uses each item's `data-caption` (only set when `show-caption` is present), supports arrow keys, Escape, swipe, focus trapping and restores focus to the trigger on close.
- **`images/index.json` files are generated** — don't hand-edit them. The GitHub Action `.github/workflows/generate-gallery.yml` runs on any push touching `images/**`, regenerates `index.json` in every image folder (jpg/jpeg/png/gif/webp only), and commits "Update gallery index.json" back to the branch. Consequently: after pushing new images, `git pull` before further local work to avoid diverging from the bot commit. The exception is a deliberate image rename: update the generated `index.json` in the same commit so the site doesn't briefly reference a missing file.

## Adding content

- New photo in an existing gallery: drop it into the matching `images/<folder>/` and push; the workflow updates `index.json`. Order in the gallery is the order in `index.json` (alphabetical-ish, as the workflow writes it).
- New gallery: create `images/<new-folder>/`, add images, and add `<div class="gallery" folder="<new-folder>"></div>` in `index.html` (add `show-caption` and/or `data-alt` as appropriate).
- Folders in use: `my-works`, `projects`, `students`, `student-works`, `online-lessons`. `images/toys/` is currently not referenced in `index.html`.
- Top-level images: `images/main2.jpeg` is the hero portrait, `images/main3.jpeg` is the About photo. The other `images/main*.jpg(eg)` files are currently unused.
- There is no Impressum or Datenschutz page. German commercial sites generally need both; add them only with the owner's real legal details — do not invent an address or VAT information.
- Splitting into multiple pages only makes sense once the work galleries are substantial (e.g. several series); the current one-page structure keeps the thin sections (one painting, two exhibitions) from feeling empty. Absolute `/images/...` paths mean galleries would keep working from subpages.
