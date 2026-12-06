# The Concordentary

*A structured Markdown edition of the 1928 Book of Common Prayer, with a daily office and a calendar engine that reads the prayer book's own tables.*

---

The Concordentary began as an answer to a simple need: the most complete digital copies of the prayer book were getting harder to reach, and I wanted a copy that would last, that I could pray from on a phone, and that I could actually use. This repository is that first attempt. It holds the 1928 American Book of Common Prayer in plain Markdown, every file carrying its provenance, along with a few small tools built on top of it.

This is not a replacement for the pew edition. The best version of the BCP is still found in a pew.

---

## What's Here

```
1928/          The 1928 Book of Common Prayer, 29 files in book order
1928/_atomic/  Individual prayers, psalms, propers, and office sections
_engine/       Calendar engine (computus.py) and daily office scripts
_data/         Validation records for the engine
today.md       Regenerated each morning by a GitHub Action
```

Three pages sit on top of the text:

- **today-updated.html**: the Daily Office for today, with Morning and Evening Prayer, Family Prayer, the day's readings, and a prayer lookup
- **prayerbook.html**: a full-text reader for the 1928 book
- **kalendar-kompanion.html**: a teaching tool that walks through how Easter is found, step by step, from the prayer book's own tables

Files use zero-padded numeric prefixes for book order (`01_front-matter.md`, `02_concerning-the-service.md`).

---

## The Preservation Story

In the 1990s, volunteers transcribed these texts into ASCII, and later into WordPerfect, Word, RTF, HTML, and PDF. Their work, shared through [justus.anglican.org](http://justus.anglican.org/resources/bcp/), was extraordinary. At a time when few people imagined digital liturgy, they preserved the Book of Common Prayer for anyone with a dial-up connection.

Three decades later, those files are harder to use. WordPerfect is obsolete. Many links have decayed. Some PDFs were split into fragments for slow downloads. The original editors themselves encouraged others to adapt the texts.

The Concordentary picks up that thread, carrying the 1928 text into structured Markdown with a provenance record on every file and a calendar engine checked against printed sources. The aim is simple: make the prayers readable and usable today, and keep them for tomorrow.

---

## Origins

The name came first. "Concordentary," a blend of concordance and commentary, dates to August 9, 2025, the day concordentary.org was registered.

The text work began on September 26, 2025, and it began as a rescue. Charles Wohlers' digitized prayer books were the most complete collection available anywhere, but his site had no secure connection, and my phone wouldn't open it. If I couldn't reach it, others probably couldn't either, and work that fragile seemed worth preserving. I didn't know at the time who else might already have copies. I only knew I wanted one that would last.

Preservation was half of it. The other half was wanting to do something with the text: make it usable, searchable, accessible in ways a static web page couldn't. I started with the 1786 Book of Common Prayer and twelve WordPerfect 6 files, converting pages into Markdown by hand in Obsidian, one at a time. It soon became clear that hand conversion would never get the project where it needed to go.

In May 2026 the work moved into a scripted pipeline. A conversion script took over the page-by-page labor, and a computus engine followed, reading Easter and the movable feasts straight from the prayer book's own tables. The repository's first commit is dated May 27, 2026.

This was a first attempt, and it has shifted since. In the time it took to build, other tools have come online around the same hopes: preserving these books, making them usable day to day, and carrying the tradition forward. Names have changed here, the scope has grown, and the direction keeps getting refined. This was my first try at lending a hand to that larger effort. Stand by to see how it turns out.

---

## License

**BCP text.** Transcription and digitization by Charles Wohlers, Satucket Software. The underlying text is public domain. Redistributed under his original terms, preserved in `HEADER.md`.

**Everything else.** Markdown conversion, YAML schema, provenance apparatus, scripts, pages, and editorial work are © 2026 Alex Nutting, The Strategic Disciple LLC. All Rights Reserved. See `LICENSE.md` for full terms.

---

## Acknowledgments

**Charles Wohlers**, Satucket Software, for thirty years of digitization work this project rests on.

**John Goodwin and Michael Bushnell**, for the ASCII transcription of 1993, the earliest digital layer.

---

## Status

This repository is a completed first version, kept as it stands. Corrections to the text are always welcome: thestrategicdisciple@gmail.com

---

*"It is a most invaluable part of that blessed liberty wherewith Christ hath made us free, that in his worship, different forms and usages may without offence be allowed, provided the substance of the Faith be kept entire."*

Preface, Book of Common Prayer, 1789
