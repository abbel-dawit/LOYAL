# Loyal · ታማኝ

**Loyalty in a tap — phone-number loyalty for Ethiopian small business.**

Customers earn and redeem points with just their phone number — no app, no card, no QR.
Automated SMS goes out in Amharic & English over Ethiopian gateways (AfroMessage, GeezSMS, Ethio Telecom).
Loyalty tiers follow the coffee ceremony: **Abol → Tona → Baraka**.

This is a static site — pure HTML/CSS/JS, no build step, no dependencies. It runs anywhere.

## Pages

| File | What it is |
|------|------------|
| `index.html` | Marketing landing page (features, tiers, pricing, FAQ) |
| `app.html` | The business tool — look up customers, earn/redeem points, send SMS |
| `balance.html` | Customer-facing page to check a points balance by phone number |

The theme (light/dark) is shared across all three pages and remembered between visits.

> **Note:** All customers, points and SMS are sample data held in the browser. To go live you add a small backend that holds your SMS gateway API key and stores customers — see *Going live* below.

---

## Deploy to GitHub Pages

1. **Create a repo** on GitHub (e.g. `loyal`).
2. **Upload these files** to the root of the repo: `index.html`, `app.html`, `balance.html`, `README.md`, and `.nojekyll`.
   - On github.com: *Add file → Upload files → drag them in → Commit.*
   - Or with git:
     ```bash
     git init
     git add .
     git commit -m "Loyal site"
     git branch -M main
     git remote add origin https://github.com/USERNAME/loyal.git
     git push -u origin main
     ```
3. **Turn on Pages:** repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save.**
4. Wait ~1 minute. Your site is live at:
   ```
   https://USERNAME.github.io/loyal/
   ```
   The landing page loads first; **Open the app** goes to `app.html`.

That's it. The `.nojekyll` file tells GitHub Pages to serve the files as-is.

### Custom domain (optional)
In **Settings → Pages → Custom domain**, add e.g. `loyal.et`, then point a `CNAME` DNS record at `USERNAME.github.io`.

---

## Customize

Open `app.html` and edit the values near the top of the `<script>` block:

- `RATE` — birr spent per point (default `10` → 1★ / 10 ETB)
- `TIERS` — tier names and thresholds (Abol / Tona / Baraka)
- `REWARDS` — reward names and point costs
- `customers` — seed customer list (replace with your own or wipe to start empty)
- SMS copy lives in the `smsBody()` function (Amharic + English per message type)
- Business name & location: search for `Buna Bet` and `Bole` in `app.html`, `index.html`, `balance.html`

Pricing on the landing page is in `index.html` (search `600`).

---

## Going live (real SMS + storage)

The app currently **simulates** sending SMS in the browser so it works as a static demo.
To send real messages you need a tiny backend (GitHub Pages can't keep secrets):

1. Stand up a small server (e.g. a serverless function on Cloudflare Workers, Vercel, or a VPS in-country).
2. Store your gateway credentials there — never in the front-end:
   - **AfroMessage** — `https://api.afromessage.com` (Bearer token)
   - **GeezSMS** — `https://api.geezsms.com`
   - **Ethio Telecom Bulk SMS** — your provisioned endpoint
3. Replace the body of `sendSMS()` in `app.html` with a `fetch()` to your server, which then calls the gateway with sender ID `LOYAL` (or your registered ID).
4. Persist `customers` to a real database (e.g. Postgres, Supabase, Firebase) instead of the in-memory array.

The front-end is intentionally structured so only `sendSMS()` and the `customers` source need to change.

---

Built for Ethiopia 🇪🇹
