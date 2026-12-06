# The Concordentary
## The Original Concept
*First drafted May 2026. Revised December 2026.*

---

> *"It is a most invaluable part of that blessed liberty wherewith Christ hath made us free..."*
> BCP Preface, 1789

---

## What This Document Is

This is a record of the idea behind the repository: the need I saw, and what I hoped a first version could do about it. The repository you are looking at is that first version. The thinking has moved on since, as it should. This page keeps the starting point on file.

---

## The Name

**Concordance** (the text, structured and searchable) + **Commentary** (the lineage and the editorial care around it) = **Concordentary**.

---

## The Need

In the 1990s, John Goodwin, Michael Bushnell, and others typed the Book of Common Prayer into ASCII and gave it freely to anyone who could find it. Charles Wohlers of Satucket Software took those files, converted them to WordPerfect and HTML, and hosted them through the Society of Archbishop Justus at justus.anglican.org for thirty years.

By 2026 that site was getting harder to use. No HTTPS, so many phones refuse to open it. PDFs split into fragments for connections that no longer exist. Links that return Not Found from a search engine. The work is still there, but it is much harder to get to.

Four needs came out of that:

- **Preservation.** Keep the text in a plain format that will still open in fifty years, whatever software exists then.
- **Access.** Make it reachable from a phone at six in the morning, with no special software.
- **Use.** Let the text do something: show today's office, find a prayer, follow the calendar.
- **Recall.** Make every file traceable back to where it came from, so anyone can check the work.

---

## The Approach

Start with one edition and do it properly. The 1928 American Book of Common Prayer became the anchor: 29 files in book order, each with a YAML header recording its source, its transcriber, and the editions in which the rite appears.

Then build only what the text itself supports:

- A **calendar engine** that finds Easter the way a parish priest in 1928 would have, by looking it up in the prayer book's own tables rather than re-deriving it from astronomy. If the engine is ever wrong, there are only two possible causes: a transcription error in the table, or a bug in the lookup.
- A **daily page** that shows the season, color, collect, psalms, and lessons for today, regenerated each morning, so the git history becomes a quiet liturgical diary.
- A **teaching tool** that shows the Easter calculation step by step, citing the tables.

The principle throughout: the script reads, it does not generate. The data does the work.

---

## The Attribution Chain

| Generation | Contributor | Medium | Era |
|---|---|---|---|
| 1 | John Goodwin, Michael Bushnell, and others | ASCII | 1993 |
| 2 | Charles Wohlers, Satucket Software | WordPerfect / HTML | 1996–2026 |
| 3 | Society of Archbishop Justus | Hosting / preservation | 1994–present |
| 4 | Alex Nutting, Liturgic Labs Studio | Markdown / schema / engine | 2025– |

Each generation carried the text forward in the medium of its moment.

---

## Evidence Artifacts

Three screenshots taken May 22–23, 2026, the night the repository build began. (The project itself reaches back to August 2025; see Origins in the README.)

**Exhibit A: The 404**
justus.anglican.org returning Not Found on mobile. The authoritative Anglican digital resource, marked Not Secure.

**Exhibit B: The Tribute**
A search engine summary describing Charles Wohlers as the compiler of one of the most comprehensive digital resources for the Book of Common Prayer. The legacy acknowledged, the infrastructure failing.

**Exhibit C: The Landscape**
Search results for "1928 BCP": an encyclopedia entry describing the wrong book, a site frozen since 2007, and forum threads of confused Episcopalians. A gap where something important should be.

---

## Licensing

**BCP source text:** Redistributed per Wohlers' original terms, no fee, header intact. The underlying text is public domain.

**All original works:** © 2026 Alex Nutting, The Strategic Disciple LLC. All Rights Reserved. This includes the structure, schema, editorial decisions, provenance apparatus, scripts, and pages.

See LICENSE.md for full terms. Licensing inquiries: thestrategicdisciple@gmail.com

---

*The Book of Common Prayer belongs to the Church.*
*This repository simply keeps one edition of it in a living, accessible form.*
