# nutshoo.github.io

The website for Nutshoo LLC at https://nutshoo.com. Plain HTML and CSS, no framework and no build step, hosted on GitHub Pages from `master`.

| Path | What it is |
|---|---|
| `index.html` | Home page |
| `privacy/index.html` | Privacy policy for this site (each app has its own) |
| `assets/site.css` | All styles; colors are custom properties from the brand foundation |
| `assets/site.js` | The Copy button next to the email address (same script as recorda.io) |
| `assets/fonts/` | Self-hosted Outfit 500 and Figtree 400/600, plus Montserrat Alternates Bold for the Recorda name only and Archivo Bold (subset to the letters of "Arkmila") for the Arkmila name only (`.woff2`, OFL licenses alongside) |
| `brand/` | Master logo and favicon files, used by the pages too |

Preview locally with `python3 -m http.server` from the repo root, then open http://localhost:8000.

Rules: use relative links (except in `404.html`, which GitHub Pages serves at any missing path, so it uses root links like `/assets/...`), and load nothing from other hosts except Cloudflare Web Analytics (the privacy policy names only GitHub, Cloudflare and Google Workspace). Everything in this repo is public. Don't edit or delete `CNAME`.
