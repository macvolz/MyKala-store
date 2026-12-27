# MyKala Store 🌱

An Allbirds-inspired clothing store — super soft, honestly priced essentials where **everything stays under ₹1000**.

Built with **Node.js + Express + SQLite** (Node's built-in `node:sqlite` — zero native dependencies, no build step, just run it). Needs **Node 22.13+**.

## ✨ What's inside

### Storefront (`/`)
- Allbirds-style clean, minimal design with product photography
- Home page with hero, featured products, category tiles
- Shop page with category filters (Men / Women / Unisex) + live search
- Product pages with size selection, quantity, stock status & related items
- Cart with free-shipping progress bar (free over ₹999, else flat ₹49)
- Customer **signup / login** (`/signup`, `/login`) and **My Account** with order history (`/account`)
- Guest-friendly **order tracking** by order number + phone (`/track`)

### Checkout with UPI payment screenshots
1. Customer fills delivery details (name, phone, address, city, state, pincode)
2. Pays your UPI ID (shown with a copy button)
3. **Uploads a payment screenshot** (JPG/PNG/WEBP, drag & drop supported) + optional txn reference
4. Order is placed as `pending` until you verify the payment in the admin panel

Prices and totals are always recomputed **server-side** — the client can't tamper with them.

### Admin panel (`/admin`)
- **Dashboard** — revenue, orders, pending verifications, customers, active products, recent orders
- **Orders** — full customer details (name, phone, email, address, pincode, notes), every item ordered, payment screenshot viewer, txn reference, and one-click status updates (pending → confirmed → shipped → delivered / cancelled)
- **Products** — add / edit / remove products with **photo upload**, and prices are hard-capped at **₹999**
- **Customers** — every registered account with order count and lifetime spend
- **Settings** — set your real UPI ID, payee name, and the payment instructions shown at checkout

## 🚀 Run it

```bash
npm install
npm start
# → http://localhost:3000
```

The database (`data/mykala.db`) is created and seeded automatically with 8 demo products.

## 🌐 Put it online

### GitHub Pages (static storefront demo) — private repo only

This repository is **private**, so GitHub Pages is not published from it (Pages needs a
public repo on GitHub Free). The static copy in **`docs/`** is kept for local use:
`npx serve docs` renders the full browse / cart / demo-checkout experience against
`docs/data/catalog.json`.

If you want that demo online again without exposing the server code, publish **only**
`docs/` from a separate, minimal public repo — it contains no backend, no database and
no credentials.

> When you change storefront files under `public/`, copy them into `docs/` (or re-run `cp -a public/. docs/ && cp docs/index.html docs/404.html`) to keep the two in sync.

### Render (full app with SQLite + uploads, ~$7/mo)

1. This repo already includes `render.yaml` — go to [render.com](https://render.com), sign in with GitHub
2. **New + → Blueprint** → pick `macvolz/MyKala-store` → **Apply**
3. In ~2 minutes you get a public URL like `https://mykala-store.onrender.com`, with your database and uploaded payment screenshots stored on a persistent disk
4. Attach a custom domain (e.g. `mykala.in`) from Render's dashboard → Settings → Custom Domains

**Other options:** Railway, Fly.io, or any small VPS (`npm install && npm start`, then put nginx/caddy in front).

> Note: free tiers (Render free etc.) have no persistent disk — orders/uploads reset on redeploy. Use a paid instance or a VPS for a real store.

## 🔑 Admin login

**No admin password is stored in this repository.** The admin account is created on the
first run, from the environment:

```bash
cp .env.example .env        # then edit it
# ADMIN_EMAIL=you@yourstore.com
# ADMIN_PASSWORD=a-long-passphrase-at-least-12-chars
npm start
```

- Set `ADMIN_PASSWORD` (12+ characters) and that is your password.
- Leave it unset and MyKala generates a strong random password, prints it **once** in the
  server log, and forces you to set your own at the first login.
- On Render, `ADMIN_PASSWORD` is a `sync: false` env var — set it in the dashboard.
- The env values are only read when **no** admin exists yet; later changes to `.env`
  never overwrite a password you already set in the panel.

### Change the admin password

Log in at `/admin` → **Settings → Admin password**. That's it — no SQL needed.
Changing it signs out every other device. Forgot it? Reset from the server:

```bash
node -e "const b=require('bcryptjs');const{DatabaseSync}=require('node:sqlite');new DatabaseSync('data/mykala.db').prepare(\"UPDATE users SET password_hash=?, must_change_password=1 WHERE is_admin=1\").run(b.hashSync('YOUR_NEW_PASSWORD',10))"
```

Customers can change their own password from **My Account**.

## 📁 Structure

```
server.js            Express app + REST API
db.js                SQLite schema + seed data
public/              Storefront (index.html, js/store.js, css/store.css)
public/admin.html    Admin panel (js/admin.js, css/admin.css)
public/images/       Product & hero photography
uploads/             Admin-uploaded product photos + payment screenshots (gitignored)
data/                SQLite database (gitignored)
.env                 Your secrets — admin email/password (gitignored, see .env.example)
```

## 🛡️ Security

- **No credentials in the source.** Admin comes from `ADMIN_EMAIL` / `ADMIN_PASSWORD`, or a
  random one-time password that must be changed at first login.
- Passwords hashed with bcrypt; customers need 8+ characters, admins 12+.
- Sessions: 32-byte random tokens, `HttpOnly` + `SameSite=Lax` cookies, `Secure` when
  served over HTTPS, expiring after `SESSION_DAYS` (default 30). Changing a password
  revokes every other session for that account.
- Login throttling: 8 failed attempts per IP per 15 minutes, then `429`.
- Admin APIs require `is_admin`; signup can never create an admin.
- **Payment screenshots are private**: `/uploads/payments/*` requires login and is limited
  to the order's owner or an admin. Product photos stay public.
- Security headers (`nosniff`, `Referrer-Policy`, `Permissions-Policy`, HSTS over HTTPS).
- Image-only uploads, 8 MB limit, randomized filenames.
- Order totals recalculated from the database on the server.

### Keep it private

- The repo is **private**. `.env`, `data/`, `uploads/` and `*.db` are gitignored — keep
  them that way; a committed `.env` or DB dump leaks real customer data.
- Rotate `ADMIN_PASSWORD` if it has ever been pushed, pasted into a chat, or logged.
- Add `X-Frame-Options: DENY` and a CSP at your proxy (nginx/caddy/Render) in production.
  It is intentionally not set in the app so the store can be previewed inside an iframe.
