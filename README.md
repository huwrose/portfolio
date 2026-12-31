# Huw Rose — Portfolio

Personal portfolio site. Static, no build step. Serve the folder with any static host; locally, run `python3 -m http.server` and open http://localhost:8000.

## Structure
- `index.html` — the home page (what I do, case study, projects, work, contact)
- `case-study/index.html` — the case study, on its own page
- `styles.css` — styles shared by both pages
- `images/` — screenshots and link preview images
- `favicon.*` / `apple-touch-icon.png` — icons
- `Portfolio.dc.html` — design source for the first version (not used by the live site)

## Deploy
Any static host works (GitHub Pages, Netlify, Cloudflare Pages, Vercel). Point it at the repo root and serve `index.html`.
