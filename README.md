# Arch4Health Authors Atlas

**Open the atlas: https://atlas-science.github.io/Arch4Health_atlas/**

A map of the people of **Arch4Health, the Workshop on Architecture for Health**: a workshop on computers built for medicine and biology, for example for reading DNA quickly and cheaply.

- Every circle is a person who wrote a paper or gave a talk at Arch4Health.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's Arch4Health papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

Arch4Health has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). It began in October 2025 with MICRO in Seoul and met in 2026 with HPCA in Sydney, with ICS in Belfast and with MICRO again in Athens.

| Host | Conference | Years |
|---|---|---|
| MICRO | IEEE/ACM International Symposium on Microarchitecture | 2025, 2026 |
| ICS | ACM International Conference on Supercomputing | 2026 |
| HPCA | IEEE International Symposium on High-Performance Computer Architecture | 2026 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the Arch4Health galaxy
lies partly inside the galaxies of its hosts, as much as its share of the editions held with each.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own: the workshop's
  part of a book shared with other workshops (found by the pages of the book's table of contents).
- **Talks** (keynotes, tutorials, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: the co-authors of the talks (most programmes name only the speaker).

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
