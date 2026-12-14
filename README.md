# Steven Lees — personal wiki

A personal wiki for Steven Lees, founder of LAB AI & TECH SOLUTIONS.
Portfolio, journal and knowledge base in one interlinked notebook: projects,
research notes, a dated journal and a searchable index.

Built by Boonie (Steven's personal AI agent) on 14 December 2026, inspired by
the structure and mood of a site Steven likes. All code, words and line art
are original.

## What's here

- `index.html` — the live site: one self-contained file, generated from
  `notes/` by `build.py`. Promoted from the approved preview on
  15 December 2026, replacing the hand-built v1. No dependencies, no web
  fonts.
- `notes/` — one Markdown note per page, the source of truth. Edit these,
  not the HTML.
- `build.py` — tiny generator (Python stdlib only, no installs). Reads
  `notes/`, builds only `status: public` notes, computes backlinks, and
  writes one self-contained HTML file.
- `preview.html` — generated output for approval before promotion. It does
  not replace `index.html` until Steven says so.

## Editing a page

Each note has front matter, then Markdown body text:

```markdown
---
slug: books
title: books
heading: Nothing before its time.
section: projects        # top | projects | research | none (home)
order: 1                 # position within its section / top nav
summary: One line.
tags: [projects, books]
created: 2026-12-13
modified: 2026-12-13     # record only, not displayed
status: public           # draft notes never build
sources: []
---
Body text. Link to another page with [[slug|link text]].
Lines starting with "> " render as a plain list of lines.
```

Journal entries live at the end of `notes/journal.md` under `## entries`,
one per line: `- YYYY-MM-DD | page-slug | entry text`, newest first.

A new page needs a note with a fresh slug and a section; it appears in the
tree nav and index automatically. Hero line art is per page in `build.py`
(`HEROES`); a page without an entry gets a plain circle until art is added.

## Building and approving

```sh
python3 build.py            # writes preview.html
```

Open `preview.html` beside `index.html` and compare. The generator fails
loudly if a wikilink points at a missing or non-public page.

The workflow: edit notes → build preview → Steven approves → build the
live file. To promote an approved preview:

```sh
python3 build.py index.html
```

Nothing publishes without Steven approving the exact text.

## Pages

home · about · projects (walk-in space, books, not again, playlist maker,
daily lees, meet boonie) · research (good ai practices, decision list,
ecosystem one) · journal · index

Every page links wiki-style inside sentences and carries an "incoming:"
backlinks line. Solid underline is an internal page, dotted is external.

The generated site follows your system light/dark setting, with a quiet
`dark` / `light` toggle in the footer; your choice is remembered. The
footer shows the current date in Adelaide time and rolls over at Adelaide
midnight — no clock, and no build dates on pages. Journal entry dates are
content and stay.
