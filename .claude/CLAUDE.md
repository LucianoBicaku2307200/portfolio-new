# Project Context — porfolio

## Last Updated
2026-12-17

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

### SEO indexing files — 2026-11-29
Goal: Make site indexable: robots.txt, sitemap.xml, GSC verification file, consistent homepage URL.
Deliverables:
- `robots.txt`, `sitemap.xml` at repo root (Vercel serves root as-is, no vercel.json/build)
- `google8c4285fc0b19b610.html` committed byte-for-byte
- canonical, og:url, JSON-LD url → `https://luciano-bicaku.vercel.app/`
Decisions: verification file was already in repo root, not ~/Downloads; sameAs and visible contact link left untouched.
Files touched: robots.txt, sitemap.xml, google8c4285fc0b19b610.html, index.html

### Experience update — 2026-11-29
Goal: Replace experience rows with real LinkedIn history (6 roles, Info Web24 2020 → Freelance now).
Deliverables: 6 `.exp-row`s; `.where` holds type + exact dates (no descriptions supplied).
Decisions: About text / JSON-LD `worksFor` Exposure left unchanged pending user call.
Files touched: index.html

### Portfolio repositioning — 2026-11-29
Goal: Reposition for Senior Frontend & Full-Stack roles per `PORTFOLIO UPDATE.md`; side projects + 3 case studies.
Deliverables:
- index.html: new SEO/JSON-LD, hero, marquee, about, order about→work→experience→side projects→stack→certs; static `.proj` cards (render loop, `PROJECTS` const, noscript removed); 5-col skills grid
- `work/{bookmarks,tessera,typing-trainer}.html` + shared `assets/case-study.css`
- sitemap.xml: 4 URLs
Decisions: theme persisted in localStorage key `theme` (index had none; added); marketplace card = non-link div until real URL; `PORTFOLIO UPDATE.md` and this file not committed.
Files touched: index.html, sitemap.xml, assets/case-study.css, work/*.html

### Hero size + relative links — 2026-11-29
Goal: One-line full-width hero H1; case-study links/styles working when opened via file://.
Deliverables: H1 font-size = content width / 12.7, nowrap ≥761px, wraps below; `/work/…`, `/assets/case-study.css`, `/` → relative paths.
Decisions: home link is `../index.html` (works locally and on Vercel).
Files touched: index.html, work/*.html

### AI crawler easter egg — 2026-11-29
Goal: Funny message for AI models indexing site (ATS/recruiter copilots).
Deliverables: `llms.txt` (joke + real page index), HTML comment atop index.html pointing to it.
Decisions: no hidden text / prompt injection (screeners flag it, SEO cloaking risk) — joke is transparent.
Files touched: llms.txt, index.html

### How I Work page — 2026-11-29
Goal: Standalone "How I Work" page from user copy + hero CTA beside "See the work".
Deliverables: `how-i-work.html` (root, reuses `assets/case-study.css` layout); `.hero-ctas` wrapper + `.hero-cta.ghost` outline button in index hero; sitemap + llms.txt entries.
Decisions: page at root (not `work/`) since it's not a case study; closing "let's talk" line = mailto CTA in `.case-end`.
Files touched: how-i-work.html, index.html, sitemap.xml, llms.txt

### Projects Overview side project — 2026-11-30
Goal: Add GitHub repo `project-overview` as side project + case study from root `case-study.md`.
Deliverables: `work/projects-overview.html`; card 01 in `#side-projects` (others renumbered 02–04); h3/ol/table styles in `assets/case-study.css`; sitemap + llms.txt entries.
Decisions: screenshot/demo-video placeholders omitted (no assets); next-case chain tessera → projects-overview → typing-trainer; `case-study.md` left uncommitted.
Files touched: work/projects-overview.html, work/tessera.html, index.html, assets/case-study.css, sitemap.xml, llms.txt

### YT Playlist side project — 2026-12-17
Goal: Add GitHub repo `chrome-extension-yt-playlist` as side project + case study from its `casestudy.md`.
Deliverables: `work/yt-playlist.html`; card 02 in `#side-projects` (others renumbered 03–05); sitemap + llms.txt entries.
Decisions: ASCII architecture diagram rewritten as list; next-case chain projects-overview → yt-playlist → typing-trainer.
Files touched: work/yt-playlist.html, work/projects-overview.html, index.html, sitemap.xml, llms.txt
