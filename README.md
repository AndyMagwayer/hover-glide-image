# Hover Glide Gallery

A gallery layout organized around image tiles and a separate source-link area.

**Open the demo.** Open [`index.html`](index.html) in a browser. Keep the sibling styles, scripts and assets with the page.

**What to try.** Move the pointer across the tile grid and compare its appearance with the resting state.

**Project files.** [`main.css`](main.css) · [`three.js`](three.js).

## Serving the gallery assets

The tile image URLs in [`index.html`](index.html) are rooted at `/src/assets/`. Serve this repository from the HTTP root rather than opening the page via `file://` or under an unrelated URL subdirectory. If tiles fail but the page opens, inspect the image requests before editing the hover behavior.
