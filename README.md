# Chess Performance Reports

Static GitHub Pages site hosting two chess reports (built with Stockfish 19):

- [`jumborookie/`](./jumborookie/) — 602 rated games (Feb 2024 – Dec 2026), full deep-dive report
- [`tinycheeny/`](./tinycheeny/) — **Chess Wrapped**: 17 swipeable story cards (2,084 rated games)
  - [`tinycheeny/full/`](./tinycheeny/full/) — the full deep-dive version (charts, opening lab, training plan)

Each page is a single standalone HTML file (inline CSS, JS, SVG pieces, data — no external assets). Only the published HTML lives in this repo. `robots.txt` asks search engines not to index the site; it is public to anyone with the link.

**Important:** GitHub Pages on the free plan requires the repository to stay **public**. If the repo is switched to private, Pages is disabled and the links return 404 until the repo is public again and Pages is re-enabled (Settings → Pages → Deploy from branch `main` / root, or `POST /repos/{owner}/{repo}/pages`).
