# Budget Tracker PWA

A mobile-first Progressive Web App for tracking spending by category with monthly budgets.

## Files
- `index.html` — the entire app (open this in a browser to use it)
- `manifest.json` — PWA metadata for home screen install
- `sw.js` — service worker for offline support
- `icon-192.png` / `icon-512.png` — app icons (generate these if missing)

---

## Option 1: Host on Netlify (Easiest, Free)

1. Go to [netlify.com](https://netlify.com) and sign up for free
2. Drag and drop the entire **Budget App** folder onto the Netlify dashboard
3. Netlify gives you a URL like `https://your-app-name.netlify.app`
4. Open that URL in Safari on your iPhone (see "Add to Home Screen" below)

---

## Option 2: Host on GitHub Pages (Free)

1. Create a free account at [github.com](https://github.com)
2. Create a new repository (e.g. `budget-app`), make it **public**
3. Upload all the files in this folder to the repo
4. Go to Settings → Pages → Source: `main` branch → Save
5. Your app URL will be `https://yourusername.github.io/budget-app`

---

## Add to iPhone Home Screen

1. Open your app URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share** button (box with arrow pointing up)
3. Scroll down and tap **"Add to Home Screen"**
4. Name it "Budget" and tap **Add**

The app now appears on your home screen and opens full-screen like a native app.

---

## NFC Tag (Optional)

To tap-to-open with an NFC tag:
1. Buy a pack of NFC tags (search "NFC215 tags" on Amazon, ~$10 for 20)
2. Download a free app like **NFC Tools** on your iPhone
3. Write a "URL / URI" record pointing to your app URL
4. Stick the tag somewhere convenient (desk, wallet, dashboard)
5. Tap your iPhone to the tag → app opens instantly

---

## Features

- **Dashboard** — Color-coded spending progress per category (green/yellow/red)
- **Add Purchase** — Tap +, enter amount with numpad, pick category, save
- **Work bucket** — Reimbursable purchases tracked separately, excluded from budget
- **History** — All purchases grouped by date, tap to delete
- **Settings** — Edit monthly budgets, add/remove categories, export data

All data is stored locally on your device using localStorage.
