# Ente Rewind site

The marketing page for Ente Rewind, live at https://enterewind.pages.dev

A static site: open `index.html`, no build step. To run it locally:

```
python3 -m http.server 8957
```

then visit http://localhost:8957.

- `index.html` holds the page, its CSS and its scroll motion.
- `img/*.riv` are the Rive Duckies, played by `vendor/rive.js`.
- `lite-ducky.js` is the light SVG Ducky for weak devices, data saver and reduced motion (`?lite=1` forces it).
- `club.html` is the Rewind club page.
