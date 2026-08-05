# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A single client-facing deliverable: `index.html` is a complete SEO audit report for zurology.com,
authored by Click2 AI, deployed to Vercel as a zero-config static site. The repo root *is* the
document root — `index.html` is served at `/`.

There is no application here. No build step, no package.json, no dependencies, no framework, no
tests, no CI. The entire artifact is one 971-line HTML file containing its own `<style>` block.

## Commands

There is nothing to build, lint, or test. Useful operations are:

```bash
# Preview locally (any static server works; no build)
python3 -m http.server 8000     # then open http://localhost:8000

# Deploy: push to the branch Vercel watches — Vercel serves the repo root as-is
git push -u origin <branch>
```

If you add tooling, be deliberate about it: the value of this artifact is that it is one file a
client can open, email, or print with nothing installed.

## Architecture of `index.html`

Structure top to bottom: `<style>` block (lines ~8–548) → `header.header` → `.score-strip` →
`.layout` (a CSS grid of `aside.sidebar` + `main.main`) → eleven `<section>` elements → `footer`.

Three things carry the whole design and are worth understanding before editing:

**The palette is centralized.** All color lives in `:root` custom properties (`--navy`, `--blue`,
`--red`, `--yellow`, `--green`, `--muted`, …). Never hardcode a hex value in new markup; reference
the variable. Semantic colors are load-bearing: red = critical, yellow = important/warning,
green = pass/low-priority, blue = informational/keyword.

**Severity is expressed through a fixed class vocabulary.** Reuse these rather than inventing
new ones:

- Inline verdicts in tables and page cards: `.pass` / `.warn` / `.fail`
- Issue cards: `.issue-card.critical` with `.issue-badge.badge-critical`, `.issue-header`,
  `.issue-title`, `.issue-body`, and a `.fix-box` + `.fix-icon` for the remediation
- Action plan rows: `.action-item` > `.action-num.critical|.important|.low` + `.action-text` +
  `.action-page` (where in WordPress/Rank Math to make the change)
- Keyword rows: `.kw-high` / `.kw-medium`
- Every section opens with `.section-label` (small eyebrow) followed by `<h2>`

**Zero external dependencies, deliberately.** No `<script>` tags anywhere, no `<link>` tags, no web
fonts, no CDN, no images — a system font stack and inline SVG-free markup only. The single outbound
link is `https://click2-ai.com`. Preserve this: the file must render fully offline.

## Invariants to maintain when editing

Several numbers are duplicated across the document and currently agree. Changing the audit findings
means updating every mirror, or the report contradicts itself in front of a client:

| Figure | Appears in |
|---|---|
| 5 critical | `.score-strip`, TOC label "Critical Issues (5)", count of `.issue-card.critical`, count of `.action-num.critical` |
| 9 important | `.score-strip`, count of `.action-num.important` |
| 6 low | `.score-strip`, count of `.action-num.low` |
| 20 issues | header `.pill` "20 issues identified" = 5 + 9 + 6 |
| 10 keyword opps | `.score-strip`, count of `.kw-high` (5) + `.kw-medium` (5) |

Verify after any content change:

```bash
grep -c 'action-num critical' index.html   # subtract 1 for the CSS rule definition
grep -c 'issue-card critical' index.html
```

Also hold:

- **TOC anchors must resolve.** Every `href="#id"` in `.sidebar .toc` maps 1:1 to a
  `<section id="…">`. They currently match exactly — adding a section means adding its TOC entry.
- **One responsive breakpoint**, `@media (max-width: 820px)`, which collapses `.layout`,
  `.score-inner`, and `.page-cards` to single/two column. New multi-column grids need a rule there.

## Content conventions

This is a dated, named, client-facing document, not evergreen marketing copy. The header carries
"Prepared for: Z Urology", a June 2026 audit date, and the footer states the methodology ("live page
fetch and sitemap analysis") plus an explicit limitation (Core Web Vitals need PageSpeed Insights and
Search Console owner access). Keep claims traceable to that stated methodology — if a finding cannot
be supported by a live page fetch or the sitemap, either don't assert it or scope it the way the
footer scopes Core Web Vitals.

Remediation guidance is written for the client's actual stack — WordPress + Rank Math — and
`.action-page` tells them where in that admin UI to go. New recommendations should stay that
concrete.
