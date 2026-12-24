# Portfolio site (GitHub Pages)

Static site for Fillipe's freelance portfolio — plain HTML/CSS, no frameworks, no JavaScript.
Styling is a slim, hand-written Milligram-inspired stylesheet (`css/site.css`).

## Structure

- `index.html` — the single page (hero, services, case studies, projects, publications, contact)
- `css/site.css` — palette taken from Milligram: primary `#9b4dca`, text `#606c76`,
  alt background `#f4f5f6`, borders `#d1d1d1`
- Content includes HTML comments marked `TODO(fillipe)` where numbers/links need your input

## Preview locally

Open `index.html` in a browser, or serve it (nicer for fonts/caching):

```bash
python3 -m http.server 8000 --directory .
# then open http://localhost:8000
```

## Deploy to GitHub Pages

Two options:

**Option A — user site (recommended: URL becomes `fillipe-gsm.github.io`)**
1. Create a repo named `fillipe-gsm.github.io`.
2. Copy `index.html` and `css/` into the repo root and push.
3. Enable Pages: Settings → Pages → Source: "Deploy from a branch" → `main` / root.

**Option B — project site**
1. Create any repo (e.g. `portfolio`), push the files, enable Pages on `main`/root.
2. URL becomes `fillipe-gsm.github.io/portfolio/`.

After the first deploy, updating the site is just `git push`.

### Custom domain (optional)

You own `paper2audio.dev`; if you prefer a personal-brand domain (e.g. `fillipegoulart.dev`,
`fillipe.dev` if available), buy it and add:
- repo Settings → Pages → Custom domain → enter it
- a `CNAME` record at your registrar pointing the domain to `fillipe-gsm.github.io`
- a `CNAME` file (containing just the domain) in the repo root

## Before publishing — checklist

- [ ] Fix the first EPSR paper link in the third case study (TODO comment in `index.html`)
- [ ] Add one shareable number per case study where NDA-safe (TODO comments)
- [ ] Check what Optibus lets you say publicly about the crew engine; adjust wording
- [ ] Decide whether to keep the "Let's talk" CTA email-only or add a scheduling link
- [ ] Link the deployed URL from the GitHub profile README
