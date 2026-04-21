# Google Play Store Listing — Budget Tracker

Copy/paste these straight into the Play Console when you create the app.

---

## App name (30 char max)
**Budget Tracker — Spend Smart**

Alternates:
- Budget Tracker · Money & Bills
- Coin — Budget & Spending
- Pocket Budget — Track Money

## Short description (80 char max)
**Track spending, crush debt, and stop wondering where your money went.**

Alt:
- Beautiful budget tracker. Categories, debts, income — all in one tap.
- The fastest way to log a purchase and see where your money is really going.

---

## Full description (4000 char max — paste as-is)

**Stop guessing. Start knowing.**

Budget Tracker is the cleanest, fastest way to take control of your money. No bank logins. No spreadsheets. No nonsense — just tap, log, and see exactly where every dollar goes.

Built for real people who want a real budget without spending an hour setting one up.

━━━━━━━━━━━━━━━━━━━━
✨ WHY YOU'LL LOVE IT
━━━━━━━━━━━━━━━━━━━━

⚡ **2-second purchase entry** — Tap +, punch in the amount, pick a category. Done.
🎯 **Color-coded budgets** — Green = on track. Yellow = slow down. Red = stop. Know at a glance.
💼 **Work expenses, separated** — Reimbursable purchases tracked apart from your real budget.
💰 **Income & debt tracking** — See your true net position every month, not just spending.
🔁 **Recurring bills, automated** — Rent, Netflix, gym — set it once, forget about it.
📅 **Month-by-month view** — Swipe through any month to compare spending trends.
🎨 **Beautiful dark UI** — Designed to feel premium, not clinical.
🔒 **100% private** — All data stays on your device. No accounts, no cloud, no tracking.

━━━━━━━━━━━━━━━━━━━━
🏆 BUDGET PRO ($2.99 — one-time, no subscription)
━━━━━━━━━━━━━━━━━━━━

Unlock once, own it forever:
• 📊 Export to Excel — full multi-sheet reports
• 💾 Export full data backup (JSON)
• 🚫 Remove all ads
• ❤️ Support an indie developer building real tools

━━━━━━━━━━━━━━━━━━━━
🚀 PERFECT FOR
━━━━━━━━━━━━━━━━━━━━

✓ Anyone tired of bank apps that show you the past but not the plan
✓ Hourly workers, freelancers, and side-hustlers tracking variable income
✓ People paying off credit cards, loans, or student debt
✓ Couples who want to share a household budget without sharing bank accounts
✓ Anyone who tried YNAB or Mint and found them too complicated

━━━━━━━━━━━━━━━━━━━━
💬 WHAT MAKES IT DIFFERENT
━━━━━━━━━━━━━━━━━━━━

Most budget apps either drown you in features or hide everything behind a $14.99/month subscription. Budget Tracker is built around one belief: **a budget you actually use beats a perfect budget you don't.**

That's why entry takes seconds, the dashboard answers "how am I doing?" in one glance, and the Pro upgrade is a one-time $2.99 — the price of a coffee, forever.

━━━━━━━━━━━━━━━━━━━━
📩 SUPPORT
━━━━━━━━━━━━━━━━━━━━

Found a bug? Want a feature? Email us — we read everything.

Download Budget Tracker today and finally feel in control of your money.

---

## Keywords / search terms (used in ASO — sprinkle in description)
budget, budget app, expense tracker, money tracker, spending tracker, monthly budget, personal finance, debt tracker, bill tracker, no subscription budget, offline budget, simple budget, dark mode budget, free budget app

## Category
**Finance** (primary) — Productivity (secondary)

## Content rating
Everyone

## Tags (Play Console asks for 5)
Budgeting, Personal Finance, Money Management, Expense Tracker, Debt Payoff

## Contact info
- Email: acmturner2@gmail.com
- Privacy policy URL: https://YOUR_DOMAIN/privacy.html (REQUIRED — see template below)

---

## Required graphic assets (have these ready before submitting)

| Asset | Spec | Notes |
|---|---|---|
| App icon | 512×512 PNG | Use your existing `icon-512.png` — must look crisp at small sizes |
| Feature graphic | 1024×500 PNG/JPG | Banner shown at top of listing — make it bold |
| Phone screenshots | 1080×1920+ (min 2, max 8) | Dashboard, Add purchase, History, Settings, Paywall |
| Promo video (optional) | YouTube URL | 30s screen-recording dramatically lifts conversions |

**Screenshot tips that print money:**
- Add a one-line headline overlay on each screenshot ("Track every dollar in 2 seconds", "See where your money really goes")
- Use real-looking data, not "Test Category 1"
- Lead with the dashboard — it's the most visually compelling screen
- Show the Pro paywall as screenshot #4 or #5 — primes purchase intent

---

## Privacy policy (paste into a `privacy.html` on your hosted domain)

```
Budget Tracker Privacy Policy
Last updated: 2026-04-20

Budget Tracker stores all your financial data locally on your device using
your browser/app's local storage. We do not collect, transmit, or store
any of your personal or financial information on our servers.

We do not have user accounts. We do not sync data to the cloud.
We do not sell or share your data with third parties.

Advertising: The free version of Budget Tracker displays ads served by
Google AdSense. AdSense may use cookies and device identifiers to serve
relevant ads. See https://policies.google.com/technologies/ads.
The Pro version removes all ads.

Purchases: One-time Pro purchases are processed by Google Play Billing.
We never see your payment details.

Contact: acmturner2@gmail.com
```

---

## Pre-launch checklist

- [ ] App hosted at HTTPS domain (Netlify/Cloudflare Pages — free)
- [ ] `manifest.json` loads at `/manifest.json`
- [ ] AdSense approved → replace `ca-pub-XXXXXXXXXXXXXXXX` everywhere with real ID
- [ ] AdSense ad unit created → replace `data-ad-slot="XXXXXXXXXX"` with real slot ID
- [ ] Bubblewrap built `.aab` (see `ANDROID_BUILD.md`)
- [ ] SHA-256 fingerprint pasted into `.well-known/assetlinks.json` and re-deployed
- [ ] In-app product `budget_pro_unlock` created in Play Console at $2.99
- [ ] `privacy.html` published at hosted domain
- [ ] 5+ phone screenshots prepared with overlay headlines
- [ ] Feature graphic (1024×500) designed
- [ ] Internal testing track tested on a real Android device first
- [ ] Data Safety form completed (answer: "we collect no data" — except AdSense identifiers)

---

## Pricing strategy notes

- **Free + ads + $2.99 Pro** is the right model for a utility like this. Subscriptions get rejected by users for budget apps ("I'm trying to spend LESS, why would I pay $4/mo?").
- Expect AdSense to earn $0.50–$3 per 1,000 sessions on a finance app.
- Expect a 1–3% Pro conversion rate. At 1,000 weekly active users → ~$30–$90/wk in IAP + $5–$30/wk in ads.
- The fastest growth lever isn't ASO — it's **a 30-second TikTok demo** showing the 2-tap purchase logging. Finance content travels.
