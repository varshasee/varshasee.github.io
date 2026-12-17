# CLAUDE.md: varshasee.github.io (personal site + SEO lab)

## What this is
Varsha's personal site, served free by GitHub Pages at https://varshasee.github.io from the `main` branch root. It's both a portfolio (audits, studies, tools) and a test site for honest SEO/AEO experiments, so it must be technically clean.

## Rules
- **Plain static HTML + one CSS file.** No framework, no build step, unless I ask. Pages must work with JavaScript off (AI agents and crawlers read static HTML best).
- Every page: unique `<title>`, meta description, one `<h1>`, canonical tag, Open Graph tags, readable URLs (`/work/`, `/lab/`, `/tools/`, `/now/`, `/contact/` as folders with `index.html`).
- Site-wide: `robots.txt`, `sitemap.xml` (update when pages change), Person schema (JSON-LD) with `sameAs` links to github.com/varshasee and x.com/spotdynamics, a 404.html page.
- Design: simple, fast, readable, mobile-first, good contrast. No stock photos.
- Content comes from me or from real work in the seo-lab repo. Never invent results, clients or testimonials.
- I'm relearning HTML. Explain each change in plain words.
- Search Console verification tag and GA4 ID: add only when I give them to you.
- Open a pull request; never merge it yourself. Suggest a one-line X post at the end.

## Pages
Home (one line on what I do + 3 proof links) · Work (audits, studies) · Lab (experiments with dates) · Tools (links to seo-lab) · Now · Contact.
