# Game Arena v31.0 — Liquid Glass (Full Repo Backup)

> **Download the ZIP:** [gamearena.zip](gamearena.zip)

## Folder Structure
- `index.html` — Main Website (v31.0 Liquid Glass Hub, exact saved file)
- `sw.js` — Website Service Worker (`arena-web-v31`, exact saved file)
- `version.json` — Website version file (`v: 31`, exact saved file)
- `manifest.json` — Root PWA Manifest *(recreated to match v31)*
- `icon-192.png` — 192x192 PWA Icon *(recreated from brand logo)*
- `icon-512.png` — 512x512 PWA Icon *(recreated from brand logo)*
- `.nojekyll` — GitHub Pages static marker
- `app/index.html` — Standalone App (v31.0, exact saved file)
- `app/manifest.json` — Standalone App PWA Manifest (exact saved file)
- `app/sw.js` — Standalone App Service Worker (`arena-app-v31`, exact saved file)
- `app/version.json` — Standalone App version file (`v: 31`, exact saved file)

> **Note:** `GameArena.apk` is NOT included because it was not stored here. Re-upload your APK to the root folder as `GameArena.apk` if you want the Store's APK download button to work.

## Deploy to GitHub Pages (pvtmikeren.github.io)
1. Create a new **Public** repository named `pvtmikeren.github.io` on GitHub.
2. Extract this ZIP and upload all files & the `app/` folder directly to the repo root (do NOT upload an extra wrapper folder).
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, Folder: `/ (root)` → Save**.
4. Wait 1–2 minutes and open:
   - Website: `https://pvtmikeren.github.io/`
   - Standalone App: `https://pvtmikeren.github.io/app/`

## Optional: Enable Firebase Cloud Auth & Global 1v1 Friends
- Open the site → **Settings → Cloud Sync (Firebase)** and paste your Firebase Web App config JSON (`apiKey`, `authDomain`, `projectId`, etc.).
- Or paste it directly into `FIREBASE_CONFIG` inside `index.html` and `app/index.html`.
- In Firebase Console, add `pvtmikeren.github.io` to **Authentication → Settings → Authorized domains** and enable **Google** sign-in + **Firestore**.

## How to Publish Future Updates
- Bump `v` in `version.json` / `app/version.json`, update `VER` / `APP_VER` in the HTML, and bump `CACHE_NAME` in `sw.js` / `app/sw.js` so cached users see the update banner automatically.