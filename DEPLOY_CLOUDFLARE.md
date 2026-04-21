# Deploy Budget Tracker to Cloudflare Pages

End-to-end: from this folder → live HTTPS URL → AdSense-ready → TWA-ready. ~15 minutes.

---

## Step 1 — Push to GitHub (5 min)

1. Create a free account at https://github.com if you don't have one.
2. Create a new **public** repo named `budget-tracker` (public is required for Cloudflare's free tier auto-deploys; can be private if you connect via Cloudflare's GitHub App).
3. From this folder, in a terminal:
   ```bash
   cd "C:/Users/aaron/Desktop/Budget App"
   git init
   git add .
   git commit -m "Initial commit — Budget Tracker PWA"
   git branch -M main
   git remote add origin https://github.com/<your-username>/budget-tracker.git
   git push -u origin main
   ```

> **Don't have git installed?** Download Git for Windows: https://git-scm.com/download/win — accept all defaults.

---

## Step 2 — Connect Cloudflare Pages (3 min)

1. Sign up at https://dash.cloudflare.com/sign-up (free, no credit card).
2. Left sidebar → **Workers & Pages** → **Create** → **Pages** tab → **Connect to Git**.
3. Authorize Cloudflare's GitHub app, pick your `budget-tracker` repo.
4. Build settings:
   - **Project name:** `budget-tracker` (this becomes your URL: `budget-tracker.pages.dev`)
   - **Production branch:** `main`
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` *(or leave empty)*
5. Click **Save and Deploy**. ~30 seconds later your app is live at `https://budget-tracker.pages.dev`.

Every `git push` to `main` from now on auto-redeploys.

---

## Step 3 — Verify the PWA loads correctly (1 min)

Open `https://budget-tracker.pages.dev` on your phone:
- App should load fullscreen-capable
- Visit `https://budget-tracker.pages.dev/manifest.json` — should return JSON
- Visit `https://budget-tracker.pages.dev/.well-known/assetlinks.json` — should return the JSON template
- Visit `https://budget-tracker.pages.dev/privacy.html` — should render the policy

If any 404, check Cloudflare Pages → Deployments → look at the file list.

---

## Step 4 — Apply for AdSense (10 min to apply, 1–14 days to approve)

1. Go to https://www.google.com/adsense/start/
2. Site URL: `https://budget-tracker.pages.dev`
3. Country: United States · Email: acmturner2@gmail.com
4. Once approved, you get a publisher ID like `ca-pub-1234567890123456`.
5. In Cloudflare Pages → your project → **Edit Code** (or push a commit), open `index.html` and **replace both** `ca-pub-XXXXXXXXXXXXXXXX` placeholders with your real ID.
6. Create an ad unit in AdSense → "Display ads" → copy the `data-ad-slot` value → replace `data-ad-slot="XXXXXXXXXX"` in `index.html`.
7. Push the change. Ads start serving within a few hours.

> AdSense usually approves a clean, content-rich finance app within a few days. Make sure your privacy policy URL is live and linked before applying.

---

## Step 5 — Update TWA config for Play Store (2 min)

In [twa-manifest.json](twa-manifest.json), replace every `REPLACE_WITH_YOUR_DOMAIN.com` with `budget-tracker.pages.dev`. Then follow [ANDROID_BUILD.md](ANDROID_BUILD.md) to build the `.aab` and upload to Play Console.

---

## Step 6 (Optional) — Custom domain ($12/yr)

When you're ready to look more professional:
1. Buy a domain at Cloudflare Registrar (cheapest, no markup): https://dash.cloudflare.com → **Domain Registration**. Try `budgettracker.app` (~$12/yr) or `gobudget.app` (~$12/yr).
2. Cloudflare Pages → your project → **Custom domains** → **Set up a custom domain** → enter the domain. Cloudflare auto-configures DNS in seconds since the registrar is the same provider.
3. Update `host` in [twa-manifest.json](twa-manifest.json) to the new domain and rebuild your `.aab`.

You can do this before OR after launching — switching the TWA's host later just requires a new app version upload.

---

## What you have when this is done

- ✅ Live HTTPS URL: `https://budget-tracker.pages.dev`
- ✅ Auto-deploy on every `git push`
- ✅ Free unlimited bandwidth + Cloudflare's global CDN
- ✅ AdSense-eligible domain
- ✅ All paths Bubblewrap needs (`/manifest.json`, `/.well-known/assetlinks.json`, `/privacy.html`) serving correctly

**Next:** [ANDROID_BUILD.md](ANDROID_BUILD.md) for the Play Store wrap.
