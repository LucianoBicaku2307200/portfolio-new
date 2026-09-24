# Project Context — porfolio

## Last Updated
2026-09-24

## Stack
Static single-file site: `index.html` (inline CSS + vanilla JS), no build, no package.json. Google Fonts (Instrument Serif/Sans, JetBrains Mono).

## Codebase Conventions
- Everything in `index.html`; sections `<section id="...">` with `.sec-head` (`.num` "NN / name" + `h2.reveal`)
- CSS: tokens on `:root`, dark via `html[data-theme="dark"]`; kebab-case classes; 2-space indent; double quotes in HTML, single in JS; semicolons
- Data-driven lists in JS consts (e.g. `PROJECTS`, `CERTS`) rendered via DOM; `.reveal` scroll-in animation
- Assets: `assets/`, `uploads/certifications/` (PDF light + `-dark` variants, `previews/*.jpg` rendered with pdftoppm)

## Active Skills
none loaded (plain static site)

## Plan History
### Certifications slider — 2026-09-24
Goal: Add certifications section under experience with a slider of the certificates, theme-aware.
Deliverables:
- `#certifications` section (03), later sections renumbered 04/05
- scroll-snap slider with prev/next + counter, light/dark image swap by `data-theme`
- JPEG previews of each PDF, click opens the PDF
Decisions: PDFs rasterized to `uploads/certifications/previews/` since PDFs can't be `<img>`; 2 slides per view desktop, 1 mobile.
Files touched: index.html, uploads/certifications/previews/*.jpg, .claude/CLAUDE.md
