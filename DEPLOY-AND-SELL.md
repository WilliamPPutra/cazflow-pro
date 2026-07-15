# CazFlow Pro — Web / PWA build: deploy & sell

This folder is the **hostable web app**. It runs 100% in the browser, works offline once
loaded, installs to a phone/desktop home screen (PWA), and is locked behind an **activation code**.

---

## What's in here

| Path | Ships to GitHub? | Purpose |
|------|:---:|---------|
| `index.html` | ✅ | The app (with trial + activation built in) |
| `manifest.webmanifest`, `sw.js` | ✅ | Makes it an installable, offline PWA |
| `icons/` | ✅ | App icons |
| `vendor/` | ✅ | Tailwind, Chart.js, ExcelJS bundled locally (offline) |
| `.gitignore` | ✅ | Keeps the secret key out of the repo |
| `_local/` | ⛔ **NEVER** | Your private key + code generator. **Do not upload.** |

`_local/` is already git-ignored. Double-check it never appears on GitHub.

---

## How activation works (plain English)

- The app runs in **trial mode** by default: everything works, but **nothing is saved** —
  data disappears when the tab/app is closed.
- Entering a valid **activation code** unlocks permanent saving on that device (stored in the
  browser's private database, still 100% offline).
- A valid code is a cryptographic **signature** made with *your* private key. The app only
  contains the matching **public key**, so:
  - You can **hand the same code to every buyer** (like other Etsy sellers do), **or** give a
    different code to each buyer — your choice, no app change needed.
  - Because the repo is public, this matters: the real code is **never in the source**, so
    people can't read your GitHub repo to unlock it for free.
- Honest limit: it's a client-side app, so a determined, technical person can still bypass it.
  This is a strong deterrent for normal buyers, not unbreakable DRM. True lock needs a paid
  server, which would kill the "offline" selling point.

### If a code leaks badly
Two options:
1. Add the leaked code string to the `BLOCKED` array near the top of the activation block in
   `index.html`, bump `CACHE` in `sw.js`, and redeploy. That one code stops working.
2. Emergency reset: change `LICENSE_MSG` (e.g. `...::v1` → `...::v2`) in **both** `index.html`
   and `_local/*.js/html`, regenerate codes, redeploy. **All old codes die** — so you'd re-issue
   to legit buyers. Use rarely.

---

## One-time setup (generate your keys)

1. Install Node (you already have it).
2. In this folder run:
   ```
   node _local/keygen.js
   ```
   This creates `_local/private-key.jwk.json` (**SECRET**) and `_local/public-key.jwk.json`.
3. The app already has a public key baked in from the key that produced the sample. **If you
   run keygen again you get a NEW keypair** — then you must copy the new `PUBLIC_JWK` printed by
   keygen into `index.html` (the `PUBLIC_JWK = {...}` line in the activation block). Codes and app
   must come from the *same* keypair.

> Back up `_local/private-key.jwk.json` somewhere safe (password manager / offline drive).
> Lose it and you can't make new codes; leak it and anyone can.

## Minting codes to sell

- One code:  `node _local/generate-codes.js`
- Fifty codes: `node _local/generate-codes.js 50`

Each code is ~86 characters (buyers copy-paste it, they don't type it). Codes are appended to
`_local/issued-codes.txt` for your records. There's also a click-based generator at
`_local/generate-codes.html` (open it via a local server, not file://).

---

## Deploy free on GitHub Pages

1. Create a GitHub repo, e.g. `cazflow-pro`.
2. Push **everything except `_local/`** (the `.gitignore` handles this):
   ```
   cd "CazFlow Web"
   git init
   git add .
   git commit -m "CazFlow Pro web/PWA"
   git branch -M main
   git remote add origin https://github.com/<you>/cazflow-pro.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / root → Save.**
4. After ~1 minute your app is live at `https://<you>.github.io/cazflow-pro/`.
   HTTPS is automatic (required for the PWA + activation crypto to work).

**Many apps, no domain cost:** make one repo per app (`.../app-a/`, `.../app-b/`), or put each
app in its own folder of a single repo. Free tier limits (~100 GB bandwidth/mo, 1 GB/repo) are far
above what these apps use.

Test after deploy: open the URL on your phone → browser menu → **Add to Home Screen** → it opens
full-screen like a native app and works in airplane mode.

---

## Selling on Etsy (delivery workflow)

Etsy's instant download gives the **same file to every buyer**, so it can't hand out unique
codes automatically. Recommended setup:

1. **Digital download** = a short PDF/readme containing:
   - The app link: `https://<you>.github.io/cazflow-pro/`
   - "Add to Home Screen" install steps (iPhone & Android)
   - "Your personal activation code will be sent in an Etsy message within X hours."
2. **After each sale**, send the buyer a code via **Etsy Messages**:
   - simplest: the same universal code to everyone, **or**
   - one line from your `issued-codes.txt` per order (a bit safer / trackable).
3. Offer all three tiers in one listing or as variations: **Desktop app** (the Electron `.exe`),
   **Mobile/Web PWA** (this build's link), **Excel version** (separate file).

Suggested buyer instructions (paste into your PDF/message):
> 1. Open the app link on your phone or computer.
> 2. Tap your browser menu → **Add to Home Screen / Install**.
> 3. Open CazFlow Pro, tap **Activate**, paste your code, done.
> 4. It now works offline and saves your data on your device. Back up regularly via
>    Settings → Export (JSON) — see the in-app guide.

---

## Testing locally
- Trial/activation logic: open `index.html` through a local server (not file://, so the service
  worker + crypto behave like production). Enter a generated code to confirm it unlocks.
- Reset your own activation while testing: open the browser console and run `CazLicense.reset()`.
