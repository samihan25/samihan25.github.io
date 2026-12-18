# samihan25.github.io

Personal portfolio of Samihan Deshmukh: a static single-page site (plain HTML, CSS and JS, no build step).

## Structure

```
index.html              Page content
assets/css/style.css    Styles (dark/light themes)
assets/js/main.js       Theme toggle, mobile menu, scroll effects
assets/favicon.svg      Favicon
.nojekyll               Tells GitHub Pages to serve files as-is
```

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy to GitHub Pages

1. Create a public repo named exactly `samihan25.github.io` on GitHub.
2. Push this folder to its `main` branch.
3. In the repo: Settings → Pages → Source: "Deploy from a branch", Branch: `main` / `(root)`.
4. The site goes live at https://samihan25.github.io within a minute or two.

## Open TODOs

- Resume: add `assets/Samihan-Deshmukh-Resume.pdf`, then uncomment the two resume links in `index.html`.
- Optional: link Dell's public CSI driver repos on the "Dell CSI Drivers" card.
- Optional: add cards for personal GitHub projects in the Projects section.
