---
name: finding-hymnsforworship-songs
description: Use when planning worship song lists, a cappella singings, or devotionals using Hymns for Worship Revised (HFWR), Supplement (HFWS), eChoice, or the local Auxiliary Songs collection (z-numbers), or when verifying hymn numbers, titles, keys, time signatures, or scripture references on hymnsforworship.app.
---

# Finding Songs on hymnsforworship.app

## Overview

hymnsforworship.app is a Flutter web app with **no JSON API** — the hymn data is compiled into the `main.client.dart.js*` bundles (confirmed via browser network log; don't hunt for an endpoint). Real routes serve full HTML to plain fetches. Failures come from three places: guessed routes that don't exist (they return a "Page Not Found" shell that looks like a broken site), lossy extraction on hymn detail pages, and trusting memory for hymn numbers.

## URL map (all routes verified)

| Route | Contents |
|---|---|
| `/library/hymnals` | Hymnals list with their ids |
| `/library/hymnals/000000000000001` | **HFWR (Revised)** — 718 hymns, full A–Z table |
| `/library/hymnals/000000000000002` | **HFWS (Supplement)** — 151 hymns, #1001–1151 |
| `/library/hymnals/000000000000003` | eChoice — 2242 hymns |
| `/hymns/{opaque-id}` | Hymn detail: title, key, scripture refs, cross-book editions |
| `/library/indexes/scripture` | Scripture index: verse → hymn map |
| `/library/topics` | Topical directory |

Not real (404 shells): `/sitemap.xml`, `/llms.txt`, `/library/indexes/topics`. A "Page Not Found" page means the route is wrong, not that the site is down.

## Recipes

**Browse a hymnal (numbers + titles).** Fetch the `/library/hymnals/{id}` route — the whole table comes back (~240 KB source). Enough for A–Z scanning and title selection.

**Structured extraction (number, key, meter, copyright).** The full index renders in ONE browser snapshot — no lazy loading. REQUIRED: use the agent-browser skill.

```bash
agent-browser open https://hymnsforworship.app/library/hymnals/000000000000001
agent-browser snapshot -i -c > snap.txt
grep -oP '(?<=- cell ")[^"]+' snap.txt > cells.txt
```

Every song is 5 cells: number, title, key, meter, `Public Domain`/`Copyrighted`. The title cell duplicates itself ("Title Title") — halve it. Group cells in fives into a TSV:

```python
cells = [l.rstrip('\n') for l in open('cells.txt')]
rows = [tuple(cells[i:i+5]) for i in range(0, len(cells)-4, 5)]
```

**Per-hymn details (key, scripture refs, other books).** From the hymnal page: `agent-browser find text "Title" click`. Detail page shows heading `NNN. Title`, a SCRIPTURE REFERENCES section, TOPICAL CLASSIFICATIONS, and an "Other hymnals & arrangements" table. Do **not** webfetch `/hymns/{id}` for keys/refs — extraction drops them (observed: reported key "C" when the hymn is Ab, missed the Col 3:16 ref). Quote titles containing apostrophes carefully in the shell.

**By verse or theme.** `/library/indexes/scripture` fetches cleanly (verse → hymn number, title, book, key). `/library/topics` renders only headings via fetch — browse it with agent-browser if needed.

## Local Auxiliary Songs

When local auxiliary songs or z-numbers are in scope, read the [25-song auxiliary reference](references/auxiliary-songs.md). It preserves the user's local titles and identifiers alongside verified website catalog references.

Cite the local collection as **Auxiliary #zN** and a website edition separately as **eChoice #NNNNN**, **Revised #N**, or **Supplement #NNNN**. Local z-numbers are not printed Supplement numbers; a website title match does not establish that the local arrangement is identical. Unmatched local songs remain available for singing, but require the user's lyrics or score to verify musical details or ambiguous thematic connections.

## Gotchas

- Detail URLs use opaque ids, **not** hymn numbers: HFWR #452 → `/hymns/000000000000459`, Supplement #1044 → `/hymns/000000000000757`. Never construct them — click through from the hymnal page.
- Revised numbering is zero-padded `000`–`702` and includes variant entries (`008.15`, `578.16`, `701A`); the printed book uses plain numbers (app `#002` = page 2). Supplement runs `1001`–`1151`; cite as "Supplement #1044".
- The same song differs across books: "Higher Ground" is Revised #109 (Ab, 3/4) but Supplement #1002 (A, 4/4). Always cite book + number together.
- Sheet music and slides require sign-in; numbers, titles, keys, refs, and indexes are free.
- Never trust memory for hymn numbers — every hymnal renumbers. Verify every song against the app before publishing a list.

## Related

For pairing scripture readings with songs: `https://bible-api.com/{book}+{chapter}:{verse}?translation=kjv` returns clean KJV text (BibleHub page fetches yield nothing extractable).
