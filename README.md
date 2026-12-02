# nutshoo.github.io

The website for Nutshoo LLC at https://nutshoo.com. Plain HTML and CSS, no framework and no build step, hosted on GitHub Pages from `master`.

| Path | What it is |
|---|---|
| `index.html` | Home page |
| `privacy/index.html` | Privacy policy for this site (each app has its own) |
| `assets/site.css` | All styles; colors are custom properties from the brand foundation |
| `assets/fonts/` | Self-hosted Outfit 500 and Figtree 400/600 (`.woff2`, OFL licenses alongside) |
| `brand/` | Master logo and favicon files, used by the pages too |

Preview locally with `python3 -m http.server` from the repo root, then open http://localhost:8000.

Rules: use relative links, and load nothing from other hosts (the privacy policy promises that). Everything in this repo is public. Don't edit or delete `CNAME`.
