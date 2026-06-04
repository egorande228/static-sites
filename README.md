# KingLive static sites

This repository contains only the static site files needed for design/content edits.

## Folders

- `sites/main` - main KingLive match hub.
- `sites/player` - standalone stream player page.
- `sites/banners` - shared banner images used by both sites.

## Edit notes

- Main site HTML/CSS/JS: `sites/main/index.html`, `sites/main/styles.css`, `sites/main/app.js`, `sites/main/config.js`.
- Player HTML/CSS/JS: `sites/player/index.html`, `sites/player/styles.css`, `sites/player/app.js`, `sites/player/config.js`.
- Banner images are referenced from `../banners/...`.
- Do not add API tokens, Cloudflare credentials, `.env`, `.wrangler`, or build output folders.

## Local preview

Open the HTML files directly in a browser, or run a simple static server from this repository root:

```bash
python3 -m http.server 8080
```

Then open:

- `http://localhost:8080/sites/main/`
- `http://localhost:8080/sites/player/`
