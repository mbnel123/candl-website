# CandL website — deploy guide

Static site for App Store Connect URLs. Files live in this folder.

## What to fill in App Store Connect

| Field | URL (after deploy) |
|-------|-------------------|
| **Support URL** (required) | `https://YOUR-DOMAIN/support.html` |
| **Marketing URL** (optional) | `https://YOUR-DOMAIN/` |
| **Privacy Policy URL** | `https://YOUR-DOMAIN/privacy.html` |

Replace `YOUR-DOMAIN` with your real URL (see options below).

---

## Option A — GitHub Pages (recommended, free)

Your [mbnel123.github.io](https://github.com/mbnel123/mbnel123.github.io) repo is already used for **wrapz** (`wrapz.site`). Don’t mix CandL into that repo.

**Create a new repo instead**, e.g. `candl-website`:

1. On GitHub: **New repository** → name `candl-website` → Public → Create.
2. Upload everything from this folder (`index.html`, `support.html`, `privacy.html`, `styles.css`) to the root of that repo.
3. **Settings → Pages** → Source: **Deploy from branch** → Branch: `main` / folder: `/ (root)` → Save.
4. After ~1 minute your site is live at:

   **`https://mbnel123.github.io/candl-website/`**

Then use:

- Support URL: `https://mbnel123.github.io/candl-website/support.html`
- Marketing URL: `https://mbnel123.github.io/candl-website/`
- Privacy URL: `https://mbnel123.github.io/candl-website/privacy.html`

### Optional: custom domain (e.g. candl.app)

If you own `candl.app`, add a `CNAME` file containing `candl.app` and point DNS to GitHub Pages (same as you did for wrapz).

---

## Option B — Vercel (free, drag & drop feel)

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
2. **Add New Project** → import the `candl-website` repo, or drag this folder into the dashboard.
3. Deploy — you get a URL like `candl-website.vercel.app`.

---

## Option C — Netlify (free)

1. Go to [netlify.com](https://www.netlify.com) → **Add new site** → **Deploy manually**.
2. Drag this entire `website` folder onto the page.
3. You get a URL like `random-name.netlify.app` (renameable in site settings).

---

## Option D — Cloudflare Pages (free)

1. [pages.cloudflare.com](https://pages.cloudflare.com) → Create project → Connect Git or **Direct Upload**.
2. Upload this folder → deploy.

---

## Before you submit

1. **Email** — `candlappsupport@gmail.com` is used in the site. Make sure that inbox is monitored.
2. **App Store link** — Update the “Download on the App Store” button in `index.html` once your app is live (replace `https://apps.apple.com` with your real listing URL).
3. **Test URLs** — Apple checks that Support URL loads in a browser. Open it on your phone before submitting.

## Quick local preview

```bash
cd mobile/app-store/website
python3 -m http.server 8080
```

Open http://localhost:8080
