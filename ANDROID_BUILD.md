# Publishing Budget Tracker to the Google Play Store

This app is a PWA. The cleanest path to the Play Store is a **Trusted Web Activity (TWA)** — a thin Android wrapper around the hosted PWA, built with Google's **Bubblewrap** CLI.

## What's already wired up
- `manifest.json` — PWA manifest with `id` + `scope` set for TWA compatibility
- `twa-manifest.json` — Bubblewrap config (edit the `REPLACE_WITH_*` values)
- `.well-known/assetlinks.json` — Digital Asset Links template (must be served from your domain)
- Paywall (`isPro()`/`gateExport()`) gates Excel + JSON export. `tryPlayBilling()` already calls the **TWA Digital Goods API** with SKU `budget_pro_unlock` — it falls back to instant-unlock during local testing.

## One-time setup
1. **Host the PWA** at a real HTTPS domain (Netlify, GitHub Pages, Cloudflare Pages). Note the URL.
2. **Pay the $25** Google Play Console developer fee: https://play.google.com/console/signup
3. Install Node 18+ and JDK 17, then:
   ```bash
   npm i -g @bubblewrap/cli
   bubblewrap doctor    # installs Android SDK if missing
   ```

## Build the Android app bundle (.aab)
1. Edit `twa-manifest.json` — replace every `REPLACE_WITH_YOUR_DOMAIN.com` with your hosted URL.
2. From this folder:
   ```bash
   bubblewrap init --manifest=https://YOUR_DOMAIN/manifest.json
   bubblewrap build
   ```
   This produces `app-release-bundle.aab` (upload this to Play Console) and `app-release-signed.apk` (for sideload testing).
3. Bubblewrap prints the SHA-256 fingerprint of your signing key. Paste it into `.well-known/assetlinks.json`, redeploy your site, and verify it loads at `https://YOUR_DOMAIN/.well-known/assetlinks.json`. **Without this, the app shows a URL bar instead of running fullscreen.**

## Add the Pro in-app purchase
In Play Console → your app → **Monetize → In-app products**, create a managed product:
- Product ID: `budget_pro_unlock` (must match the SKU in `index.html`)
- Price: $2.99
- Type: Managed product (one-time)

## Ad revenue
TWAs cannot directly use AdMob's Android SDK (no native code surface). Two options:

1. **Web-based AdSense** inside the PWA (simplest — works in TWA). Apply at https://adsense.google.com, paste the snippet into `index.html` above `</body>`. Pair it with the paywall: hide ads when `isPro()` returns true.
2. **Hybrid build with Capacitor** instead of TWA — gives full AdMob SDK access. Heavier lift; switch only if AdSense revenue is too low.

Recommended start: ship as TWA + AdSense + $2.99 Pro unlock. Migrate to Capacitor + AdMob later if needed.

## Submit
1. Play Console → Create app → upload the `.aab`
2. Fill out store listing, content rating, data safety form (you store data locally only — say so)
3. Internal testing track first, then production

## Local sanity check
Open `index.html` in a browser. Tap **Settings → Export to Excel** — paywall should appear. Tap **Unlock** (instant unlock in browser) → export runs. Tap again → no paywall (already unlocked). Use DevTools → Application → Local Storage → delete `proUnlocked` to reset.
