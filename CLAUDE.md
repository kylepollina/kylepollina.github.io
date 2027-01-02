# kylepollina.github.io

Before changing the site's look, pages or photos, read the specs:

- [docs/design.md](docs/design.md): how it should look and feel, and ideas already tried and rejected
- [docs/rendering.md](docs/rendering.md): how the dithering works, the scroll lag rule, and test pane quirks
- [docs/albums.md](docs/albums.md): adding photos and albums, including stripping location data

`index.html` and the `index.html` in `apps/`, `photography/` and `projects/` (and their subfolders, like `apps/flyers/`) are hand-written, so edit them directly. Pages live in folders so addresses have no `.html`, and links inside them are absolute (`/apps/flyers/`, `/journal.css`). The `.html` files left at the old addresses are redirects. The old-style sections live in `old-site/`, with their own `build_site.py` that runs from inside that folder.

Update the specs when a design decision changes. Open work goes in `TODO.md`.

GitHub Pages caches `journal.css` and `dither.js` for 4 hours, so pages link them as `journal.css?v=YYYY-MM-DD` and `dither.js?v=YYYY-MM-DD`. When you change either file, bump its date in every page that links it (`grep -rl "journal.css?v=\|dither.js?v="`), or visitors get new HTML with old styles or scripts.
