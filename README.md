# UCLA Academic Senate Committee Network

An interactive visualization of **co-membership ties** on the standing committees
of the UCLA (Los Angeles Division) Academic Senate, 1996–97 to 2026–27. It mirrors
the [UCSD committee network](https://hart-hornor-jones.github.io/ucsd-committee-network/):
a force-directed graph where each **node is a person** (sized by how many committees
they sit on that year) and each **edge is a shared committee**.

## Features

- **Year slider** — step through academic years; the network re-forms for each year.
  Opens on the densest recent year.
- **Tie classes** (toggle on/off, color-coded):
  - **current** (green) — the two people serve together *this* year;
  - **repeated** (gold) — they have served together in **≥2** different years;
  - **former** (red) — they served together in an earlier year but *not* this year.
- **Search** by last name — highlights matching people, dims the rest.
- **Node labels / committee labels** toggles.
- **Exclude councils** (on by default) — hides the large governing/plenary bodies
  (the Legislative Assembly has up to ~330 members and would otherwise swamp the
  graph as a single clique) so the standing-committee structure is legible. Turn it
  off to fold the Councils, Assembly, Executive Board, and Faculty Executive
  Committees back in.
- **Spacing** slider, **reset layout** button, drag-to-pan, scroll-to-zoom, and a
  hover tooltip listing each person's committees and roles that year.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app — self-contained (no build step, no dependencies). |
| `data.csv`   | The data the app reads. Schema below. |
| `build_data.py` | Rebuilds `data.csv` from the project roster sources. |
| `.nojekyll`  | Tells GitHub Pages to serve the files as-is. |

### `data.csv` schema

```
Year,Committee,Capacity,Quarters,Name (Original),Last Name,First Name,Department,Email,Council
```

`Council` = `1` flags large governing/plenary bodies (for the "exclude councils"
toggle). `Quarters`/`Email` are present for schema parity with the UCSD file and are
mostly blank for UCLA.

## Deploy to GitHub Pages

1. Put these files at the root of a GitHub repo.
2. **Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save.**
3. Live at `https://<user>.github.io/<repo>/` in ~1 minute.

To preview locally (a plain double-click won't work — browsers block `fetch` on
`file://`), run a tiny server in this folder:

```bash
python -m http.server 8000   # then open http://localhost:8000
```

## Updating the data

`data.csv` is built by unioning the four UCLA roster sources collected in this
project and de-duplicating on (year, canonical committee, person):

- `01_sources/committee rosters/campus_rosters/ucla_rosters.csv` — annual
  "Officers and Committees" roster PDFs + report sig-lists, 1996–2019;
- `01_sources/committee rosters/Hart Additions/processed/ucla_dms_rosters.csv` —
  Senate DMS per-committee membership pages, 2013–2027;
- `.../ucla_fullslate_rosters.csv` — DMS full-slate wayback captures (2018/19,
  2024/25, 2025/26), adding Exec Board / FECs / Legislative Assembly;
- `01_sources/committee rosters/other_divisions/UCLA_Committee_Rosters.csv`.

`build_data.py` also normalizes committee names (collapsing "Committee on …"
prefixes, acronym suffixes, and "meets …" tails into canonical names) and scrubs
scraper-placeholder rows. To refresh after adding sources:

```bash
python build_data.py     # writes data.csv next to it
```

## Data coverage & known gaps

Built from this project's roster corpus (~12,200 person-committee-year rows; 2,545
distinct people; 96 canonical committees across 30 years). Dense from 2006 onward.
Known thin spots, carried over from source availability:

- **1997/98** — no source found (entirely absent).
- **2008/09** — thin (only officers + a few committees survive in the corpus).
- **Late 1990s–early 2000s** — sparse; built from annual-report signature lists, so
  may under-count students and mid-year changes.
- **Department** labels are free-text from the sources and uneven (some rows carry
  electoral-group or multi-appointment strings rather than a single department).

These are data-input gaps, not viz limitations — drop a richer `data.csv` (same
schema) in place and the visualization updates with no code changes.
