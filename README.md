# Movie Library

Joshua's owned-movie library and wishlist, published with GitHub Pages.

- `index.html` — the site (no build step)
- `data.json` — library + wishlist seed data; edit this file to update the site

Wishlist add/remove in the page persists in the browser (localStorage).
Use Export wishlist JSON in the Wishlist tab and commit the result into
`data.json`'s `wishlist` array to sync across devices.

Data audited 2026-12-24 against Fandango (both accounts), Movies Anywhere,
and the "Movies we own" Google Sheet. Posters via TMDB image URLs.
