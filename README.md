# Know Your Right — Website

The marketing site for **[Know Your Right](https://github.com/micheal-creator/know-your-right)** —
a clean legal-reference app for Nigerians (the Constitution, traffic fines, and
federal/state powers, with a clear path to hire a real lawyer).

This repo is **just the landing website**. It is intentionally a plain,
dependency-free static site — no build step, no framework — so it loads fast and
deploys anywhere.

---

## What's here

```
index.html      # single-page landing site
404.html        # not-found page (GitHub Pages friendly)
styles.css      # brand styling (mirrors the app: deep-green on off-white paper)
main.js         # small vanilla-JS interactions (mobile nav, scroll reveal, year)
favicon.svg     # site icon (scale of justice)
assets/
  logo.svg      # light logo mark
  og-image.svg  # social share preview
robots.txt
.github/workflows/deploy.yml   # auto-deploy to GitHub Pages on push to main
```

## Run it locally

No install needed — it's static. Open `index.html` directly, or serve it:

```bash
# any static server works; e.g. with Node installed:
npx serve .
# or with Python:
python -m http.server 5173
```

Then visit the printed URL.

## Brand

Mirrors the app for a consistent feel:

- **Accent:** deep green `#0F5132` on warm off-white paper `#FBFBF9`, black ink `#141414`
- **Type:** Lora (headings) + Inter (body)
- **Feel:** document-like, generous white space, visible focus rings, reduced-motion aware

## Configure the app link

Every "Open the app" button points to:

```
https://micheal-creator.github.io/know-your-right/
```

If the app is hosted elsewhere (custom domain, Vercel, etc.), update that URL —
search and replace it in `index.html`.

## Deploy (GitHub Pages)

1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. Every push to `main` publishes the site via `.github/workflows/deploy.yml`.

It can also be dropped onto Netlify, Vercel, Cloudflare Pages, or any static host —
just serve the repo root.

---

> This site links to general legal information, not legal advice.
