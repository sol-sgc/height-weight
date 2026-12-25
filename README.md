# Height & Weight

An installable web app (PWA) that converts body height (cm ↔ ft/in) and weight (kg ↔ lb or st/lb). It works offline once installed.

## Install on iPhone
1. Host this folder on any HTTPS address (for example GitHub Pages, Netlify or Cloudflare Pages).
2. Open that address in **Safari**.
3. Tap **Share** → **Add to Home Screen** → **Add**.
4. Open the app from its Home Screen icon. It runs full screen and keeps working without a connection.

## Run locally
    python3 -m http.server 8000
Then open http://localhost:8000.

## Updating
After changing files, bump `VERSION` in `sw.js` so installed copies pick up the new cache.
