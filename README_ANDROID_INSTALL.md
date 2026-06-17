# Daily Win Checklist — Android PWA Install Package

This package turns the Daily Win Checklist app into a Progressive Web App (PWA) that can be installed to an Android home screen.

## Files
- `index.html` — the app
- `manifest.json` — PWA app metadata
- `service-worker.js` — offline caching
- `icons/` — Android app icons

## Install on Android
1. Upload this folder to an HTTPS host such as Netlify, Cloudflare Pages, GitHub Pages, or your own website.
2. Open the HTTPS link in Chrome on Android.
3. Tap the three-dot menu `⋮`.
4. Tap **Install app** or **Add to Home screen**.
5. Name it **Daily Win** and tap **Add**.

## Data note
Your checklist data is stored locally in the browser/app storage on that phone. Use the app's **Data → Export JSON** function regularly for backups.
