# Portfolio website

Static HTML and CSS; no build step or external UI dependencies.

- `index.html`: two portfolios: four projects in Portfolio 1 and two in Portfolio 2.
- `about.html`: professional background and contact links, based on the supplied resume.
- `styles.css`: shared responsive styles.
- `projects.js`: discovers published demos using the public GitHub repository on `main`.

## Publishing projects

The existing Carnival build stays at `demo1/index.html`. Future builds can use:

- `portfolio1/demo1/index.html` through `portfolio1/demo4/index.html`
- `portfolio2/demo1/index.html` and `portfolio2/demo2/index.html`

Legacy root folders `demo1` through `demo6` are also recognized. Nested portfolio folders take priority. The script enables corresponding cards after discovery and a successful HTTP check. Edit card titles and descriptions in `index.html` when adding projects. Static markup remains available if GitHub is unavailable or JavaScript is disabled.

Navigation and project links are relative so the site can also run below a URL prefix such as `/portfolio1/`, once the hosting Worker maps that prefix to these files.

No phone number or downloadable copy of the resume is included.

Demos 5 and 6 have project pages at `demo5/` and `demo6/`. Demo 5 links to its hosted browser version. Video screenshots are stored in `images/`, with source URLs and timestamps in `images/README.md`. Demo 7 is the team project page at `demo7/`, linked from the home page. It presents Scratchup, the mixed-reality drawing battler by team VR Troopers, and its three team members. The video ad is a placeholder: a comment above it in `demo7/index.html` gives the markup to swap in. Team portraits use consistent square crops. Demo 8 is not part of the portfolio.
