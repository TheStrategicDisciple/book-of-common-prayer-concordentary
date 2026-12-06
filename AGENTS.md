# AGENTS.md — The Concordentary

> A structured Markdown edition of the 1928 Book of Common Prayer. This file tells any AI agent how to read, navigate, and work within this repository.

---

## What This Repository Is

The Concordentary holds the 1928 American Book of Common Prayer (PECUSA) in plain Markdown, one file per section in book order, each with a YAML provenance header. It builds on the digitization work of Charles Wohlers (Satucket Software, justus.anglican.org) and adds structure, provenance records, and a liturgical calendar engine.

**Maintainer:** Alex Nutting / The Strategic Disciple LLC
**License:** See LICENSE.md
**Canonical URL:** repo.thestrategicdisciple.com

---

## Folder Structure

```
/
├── AGENTS.md                  ← you are here
├── README.md                  ← overview and origins
├── VISION.md                  ← the original concept
├── humans.md                  ← the people behind the work
├── robots.md                  ← statement of intent for AI systems
├── HEADER.md                  ← Wohlers distribution notice and attribution block
├── LICENSE.md                 ← full terms
├── today.md                   ← generated daily by GitHub Action
├── today-updated.html         ← Daily Office page
├── prayerbook.html            ← full-text reader
├── kalendar-kompanion.html    ← Easter computation teaching tool
│
├── 1928/                      ← the 1928 BCP, 29 files (index below)
│   └── _atomic/               ← individual liturgical units
│       ├── offices/           ← morning-prayer/, evening-prayer/, family-prayer/
│       ├── propers/           ← collects/, epistles/, gospels/
│       ├── psalter/           ← one file per psalm (001.md–150.md)
│       └── prayers/           ← general/, civic/, occasional/, personal/, bidding/, post-sermon/
│
├── _engine/
│   ├── computus.py            ← Easter and movable feasts from TABLE I and TABLE II
│   ├── lectionary.py          ← Daily Office lessons
│   ├── lectionary_today.py    ← GitHub Action integration
│   └── scripture-refs.csv     ← Bible Gateway lookup table
│
└── _data/
    └── validation/            ← engine validation records
```

---

## File Naming Convention

Canonical files use a zero-padded numeric prefix for sort order:

```
NN_kebab-case-title.md
```

Example: `07_morning-prayer.md`, `15_offices-of-instruction.md`

---

## YAML Frontmatter

Every canonical file opens with a YAML block. Do not modify fields without understanding them. Key fields:

```yaml
---
title: ""
edition: "1928"
tradition: PECUSA
collection: BCP 1928
source_url: ""                 # Wohlers' HTML source
transcriber_original: "John Goodwin, Michael Bushnell, and others — ASCII, 1993"
transcriber: "Charles Wohlers, Satucket Software"
markdown_curation: "Alex Nutting, Liturgic Labs"
license: "See LICENSE"
license_url: "https://github.com/TheStrategicDisciple/book-of-common-prayer-concordentary/blob/main/LICENSE.md"
source_terms: "Non-commercial redistribution permitted with header intact — Charles Wohlers, Satucket Software"

provenance:
  first_appeared: ""           # edition year the rite first appears
  carried_forward:             # historical lineage of the rite
    - edition: "1789"
      ref: null
      ref_interim: ""          # external reference (Wohlers' HTML), where one exists
      status: external         # held outside this repository
    - edition: "1928"
      ref: "[[07_morning-prayer]]"
      status: complete         # this repository
  modified_in: ""
  dropped_in: null
  notes: ""

file_version: 0.9.0            # 0.9.0 = schema applied, awaiting hardcopy verification
                               # 1.0.0 = verified against hardcopy or authoritative scan
---
```

The `carried_forward` list is a historical record of where a rite appears across the prayer book tradition. Only the 1928 entry points to a file in this repository; every other entry is `external`.

---

## Content Formatting Standards

| Element | Format |
|---|---|
| Rubrics | `¶ *Italic text.*` |
| Versicles (minister) | `**Minister.**` |
| Versicles (response) | `*Answer.*` |
| Q&A labels | `*Question.*` / `*Answer.*` |
| Drop caps | `**X**` first letter only, not the whole word |
| Psalm pointing | `\*` (escaped asterisk) |
| Section headings | `##` or `###`, no bold within headings |
| Greek text | Render correctly, e.g. φρόνημα σαρκός with word-final sigma ς |
| Footnotes | Wohlers' margin annotations preserved in `provenance.notes` |

---

## File Status

| Status | Meaning | Agent behavior |
|---|---|---|
| `file_version: 1.0.0` | Verified against hardcopy | Read-only. Do not edit content. |
| `file_version: 0.9.0` | Schema applied, unverified | Schema edits OK. Flag content questions. |

---

## 1928 Edition File Index

```
01  01_front-matter.md                  Ratification, Preface, Table of Contents
02  02_concerning-the-service.md        Concerning the Service of the Church
03  03_psalms-and-lessons-tables.md     Psalms and Lessons Tables
04  04_lectionary-christian-year.md     Lectionary for the Christian Year (1945 revision)
05  05_calendar.md                      The Calendar
06  06_tables-and-rules.md              Tables and Rules (TABLE I and TABLE II)
07  07_morning-prayer.md                The Order for Daily Morning Prayer
08  08_evening-prayer.md                The Order for Daily Evening Prayer
09  09_prayers-and-thanksgivings.md     Prayers and Thanksgivings
10  10_the-litany.md                    The Litany
11  11_penitential-office.md            A Penitential Office for Ash Wednesday
12  12_holy-communion.md                The Order for the Administration of the Lord's Supper
13  13_collects-epistles-gospels.md     The Collects, Epistles, and Gospels
14  14_baptism.md                       The Ministration of Holy Baptism
15  15_offices-of-instruction.md        Offices of Instruction
16  16_confirmation.md                  The Order of Confirmation
17  17_matrimony.md                     The Solemnization of Matrimony
18  18_churching-of-women.md            The Thanksgiving of Women after Child-birth
19  19_visitation-of-the-sick.md        The Order for the Visitation of the Sick
20  20_communion-of-the-sick.md         The Communion of the Sick
21  21_burial-of-the-dead.md            The Order for the Burial of the Dead
22  22_burial-of-a-child.md             At The Burial of A Child
23  23_psalter.md                       The Psalter, or Psalms of David
24  24_the-ordinal.md                   The Form and Manner of Making, Ordaining, and Consecrating
25  25_consecration-of-a-church.md      The Form of Consecration of a Church or Chapel
26  26_institution-of-ministers.md      An Office of Institution of Ministers
27  27_catechism.md                     A Catechism
28  28_family-prayer.md                 Forms of Prayer to be used in Families
29  29_articles-of-religion.md          Articles of Religion
```

---

## The Computus Engine

### Design principle
The engine uses the prayer book's own tables as data rather than re-derived astronomical math. TABLE I (Dominical Letter) and TABLE II (Golden Number and paschal full moon) in `1928/06_tables-and-rules.md` are the authoritative source.

This means:
- Output is faithful to how the BCP intends Easter to be found
- Bugs have exactly two possible causes: a transcription error in the table, or a bug in the lookup
- Every output is auditable back to a primary source in the repository

### Lookup chain

```
year → Golden Number: (year + 1) mod 19  (use 19 if result is 0)
year → Jan 1 weekday → Dominical Letter (count forward to Sunday, A–G)
Golden Number → paschal full moon date  (TABLE II)
full moon date + Dominical Letter → Easter  (TABLE I)
Easter → all movable feasts by fixed offset
```

Example, 2026: Jan 1 is a Thursday = A. Counting to Sunday: B, C, D. **Dominical Letter = D.** Leap years have two letters; the second applies after February 28.

### Validation

The 1979 BCP prints Easter dates through 2099, and that list serves as an independent check. The engine has been validated against it and against bcponline.org (76 years, zero mismatches). Records are in `_data/validation/`.

```bash
python _engine/computus.py --validate --start 2026 --end 2030   # range check
python _engine/computus.py --date 2026-12-21                    # a specific date
```

### Daily run

- GitHub Action runs at 12:01 AM Eastern
- `computus.py` gives the day, season, color, and psalms; `lectionary_today.py` adds lessons and the collect
- Output is written to `today.md` and committed; the commit log is the liturgical diary

The script reads. It does not generate. The data does the work.

---

## Common Agent Tasks

**Find a collect.** Search `1928/_atomic/propers/collects/`, or `1928/_atomic/prayers/` for general prayers. If not found, search `1928/13_collects-epistles-gospels.md` by Sunday or feast name.

**Find a psalm.** `1928/_atomic/psalter/NNN.md`, zero-padded (Psalm 49 is `049.md`).

**Check a rite's history.** Read `provenance.first_appeared`, `provenance.modified_in`, and `provenance.notes`.

**Run or check the engine.** See the Computus Engine section above.

---

## Provenance Chain

```
John Goodwin & Michael Bushnell — ASCII transcription (1993)
  ↓
Charles Wohlers — WordPerfect / HTML digitization (1996–2026), Satucket Software
  ↓
Alex Nutting — conversion script, schema, engine, editorial curation (2025–), The Concordentary
```

All derivative work acknowledges this chain. Do not generate content that obscures or omits attribution.

---

## What This Repository Is Not

- Not a Bible or lectionary archive (BCP text only; lessons link out to Bible Gateway)
- Not a commentary or theological interpretation project
- Not a dynamic web app (static Markdown; the daily GitHub Action is the only moving part)

---

## Scholarly Firsts Documented Here

- First complete structured Markdown Coverdale Psalter
- First digital TABLE I (Dominical Letter) in structured Markdown
- First digital TABLE II (Golden Number) covering years 1600–8400 in structured Markdown
- First digital Table of Lessons 1928 in structured Markdown
- First digital edition of Article IX to render Greek φρόνημα σαρκός with correct word-final sigma ς

---

*Last updated: December 2026*
*Questions: thestrategicdisciple@gmail.com*
