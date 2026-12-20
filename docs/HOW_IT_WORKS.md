# How this wiki works

Operating notes for the Personal Wiki. The README is the front door; this page holds the engineering detail.

## Repository map

```text
steven-lees-personal-wiki/
├── index.html          # live site — one self-contained file
├── preview.html        # approval preview, never live by accident
├── build.py            # tiny Python generator, standard library only
├── assets/             # README graphics
├── docs/
│   └── HOW_IT_WORKS.md # this page
└── notes/              # source of truth — one Markdown note per page
```

| Path | What it is | Edit it? |
| --- | --- | --- |
| `notes/*.md` | Page source, front matter and body text | Yes — edit these |
| `build.py` | Builds public notes, navigation, index and backlinks | When the generator changes |
| `preview.html` | Generated preview for exact approval | No — generated |
| `index.html` | Live GitHub Pages site | No — generated |
| `assets/` | README graphics | When the front door changes |

## Edit a page

Each note has front matter, then Markdown body text:

```markdown
---
slug: books
title: books
heading: Nothing before its time.
section: projects        # top | projects | research | none
order: 1
summary: One line.
tags: [projects, books]
created: 2026-12-13
modified: 2026-12-13
status: public           # draft notes never build
sources: []
---
Body text. Link to another page with [[slug|link text]].
Lines starting with "> " render as a plain list of lines.
```

A new page needs a note with a fresh slug and a section. It appears in the tree navigation and index automatically. Hero line art is per page in `build.py` (`HEROES`); a page without an entry gets a plain circle until art is added.

## Build, preview, publish

```sh
# 1. Build the approval preview
python3 build.py

# 2. Compare preview.html beside index.html.
#    The build fails loudly if a wikilink points at a missing
#    or non-public page.

# 3. Only after Steven approves that exact preview:
python3 build.py index.html
```

Then verify the live site serves the approved version: exact heading, working links, private material still out, dark default, footer reading simply **steven lees**.

## System loop

```mermaid
flowchart LR
    A[Markdown notes] --> B[Agent builds preview]
    B --> C{Steven checks exact version}
    C -->|Edits first| A
    C -->|Publish this exact preview| D[index.html goes live]
    D --> E[Live check]
```

## Status

```text
pages        18 public · drafts held out of the build
runtime      one HTML file · no dependencies · no web fonts
theme        dark by default · light toggle in footer
authority    Steven approves the exact preview
proof        live check after every publish
```
