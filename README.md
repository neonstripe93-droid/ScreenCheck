# ScreenCheck — iPhone research web app

## What it does
- One movie search field creates links to Reddit movie-quality discussions, Reddit CAM-quality discussion, official-release web search, and JustWatch legal availability.
- Site scorecards let you record Reddit mention counts, reported pop-ups, reported video quality, security reputation, reliability, and evidence URLs.
- Evidence finder opens Reddit searches and domain reputation tools.
- Research notes and scorecards are saved in this browser using local storage.
- Export/import research as JSON.

## Important limitations
This is a research dashboard, not a streaming player or automated crawler. It does not fetch Reddit data, verify site safety, or host/play movie files. Scores are manually entered observations. Do not visit suspicious pages, install extensions, download players, or enter payment details.

## Add it to your iPhone Home Screen
iOS requires the app to be served from an HTTPS website for the normal Add to Home Screen / standalone PWA experience. A ZIP or local HTML file alone cannot be installed as a full PWA.

1. Extract this ZIP.
2. Upload the five files (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) to a static HTTPS host such as GitHub Pages.
3. Open the resulting HTTPS page in Safari on your iPhone.
4. Tap Share → Add to Home Screen → Add.

Your notes are stored locally in that browser/device. Use Export Research JSON for backups or moving data.
