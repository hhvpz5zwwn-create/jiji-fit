# JIJI FIT — Web App

A small installable Progressive Web App for personal fitness tracking.

## Files
- `index.html` — app
- `manifest.webmanifest` — install metadata
- `sw.js` — offline cache
- `icon-192.png`, `icon-512.png` — app icons

## Publish it so iPhone can add it to Home Screen
iPhone requires the app to be served from an HTTPS website to install it as a web app. This ZIP is a ready-to-deploy static website; it is not yet hosted.

1. Extract this ZIP.
2. Upload the contents (not the ZIP itself) to a static HTTPS host such as Netlify Drop or GitHub Pages.
3. Open the resulting HTTPS website in Safari on your iPhone.
4. Tap Share → Add to Home Screen → Add.

## Data and privacy
Entries are stored in browser local storage on that device. They are not synced to a server or other devices. Use Profile → Export my data to save a JSON backup. Clearing browser website data may erase entries.

## Fitness note
The 2,000 kcal figure is a provisional starting estimate, not a medically prescribed intake. A more precise estimate requires sex used in the standard energy equation and activity details. Adjust based on weight trends, recovery and professional advice when appropriate.
