# Move to Thorncliffe Park

A map-and-city-builder game for HSB4U (Patrick Wang). Static site: open `index.html`, or host the folder on GitHub Pages / Netlify.

## Editing the words
1. Open the game and click the pencil button (bottom right).
2. Click any text and type. Press Enter to finish a line. Edits save in your browser as you go.
3. Click **Copy all edits**, then paste the result into `edits.json` in this folder (replace the whole file). Commit and push. Now everyone sees your wording.

`edits.json` is a list of `"original text": "your text"` pairs, so you can also fix a typo there directly. **Undo all** clears edits in your browser only; to undo a permanent one, remove its line from `edits.json`.

## Folders
- `photos/` the pictures (see `photos/README.md` for sources and slots)
- `tiles/` OpenStreetMap tiles bundled for the map (© OpenStreetMap contributors)
- `vendor/leaflet.js` the map library (fallback if the CDN is unreachable)
- `REFERENCES.md` the APA list for the separate references doc
