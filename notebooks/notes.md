# Notebook notes

## Workflow

- `01_data_collection` 
Collects films, places, links, plot text and saves them to `data/raw/`

- `02_graph_prep`
Fills labels, cleans places, builds network tables and saves them to `data/preprocessed/`

***The v1 folder contains the cleaning code to get to initial paper figures/counts***

- `03_network_analysis` 
Builds the Bipartite network, place projection, communities, genre checks

- Config: `config/nyc_geo_config.json` (NYC and borough QIDs, `min_year`/`max_year` = 2000/2025, output dir, User-Agent)

**Counts:** 1,143 films / 244 places / 876 links collected → **290 films / 181 places / 417 links** in the network after the latest updates to the notebook 02 section 3d (was 190 / 424).

---

## 01 Data collection

**Films (Wikidata)**
- Step 1: all (film, place) pairs where `P840` (narrative location) is a place `P131*` in NYC (two steps to avoid timeouts)
- Step 2, in batches: must be a film (`P31/P279*` Q11424); no documentaries or subclasses (`P31` or `P136`, catches mockumentaries); **earliest** release date (`P577`) in 2000–2025, no date = dropped
- Metadata: year, genres, enwiki title, budget and box office (USD only)

**Places from plots (Wikipedia)**
- Fetch wikitext
- Keep only plot-like sections (Plot, Plot summary/synopsis, Synopsis, Premise, Story, Storyline) and their subsections. Other sections (e.g. Production) are skipped for simplicity
- Collect wikilinks, resolve redirects and normalization
- Match resolved titles to Wikidata sitelinks
- Plot text also saved as plain text (refs, templates, link markup removed)

**Merge.** P840 and wikilink links combined, one row per (film, place)

**Place attributes.** Boroughs via `P131*` (all kept if several)

**Outputs (`data/raw/`):** `films_raw.csv`, `film_plots.csv`, `places_raw.csv`, `film_places_raw.csv`.

**TODO**
- Use `wikibase:language "en,mul"` instead of `"en"` (Sections 2, 5, 7)

---

## 02 Graph prep

**Labels.** QID placeholders replaced with the English label, else the `mul` label, from the Wikidata API

**Place rule.** A place is a real, physical location in NYC

**Cleaning steps (244 → 181 places):**
1. **No borough on Wikidata:** dropped, except five sites set to Manhattan by hand (`MANUAL_BOROUGHS`) + NYPL
2. **Fictional places:** dropped
3. **Non-places (manual list `NON_PLACES`):** some organizations and media, Queens College (no site use), an event (AA Flight 11), a list article, objects (Rockefeller Christmas Tree, Times Square Ball)
4. **Affiliations (3c, revisited after first few passes on the network analysis in 03):** Columbia, NYU and Wall Street were big hubs, but plots mostly name them as a character's school or job, or an industry. All 9 schools and Wall Street dropped: 59 links, 37 films leave the network, and ~6 school links that are real scenes are lost, including *Tár* (Juilliard was its P840)
5. **Duplicate places merged (3d, after 03 review):** place count dropped by 9 (190 → 181), and links go from 424 to 417


**Place level.** `neighborhood` (types match `neighbo|gay village`) or `site`

**Genres.** Trailing "film" removed from labels to merge duplicates (113 → 109 genres)

**Outputs (`data/preprocessed/`):**

| File | Holds |
|---|---|
| `films.csv` | ID, title, earliest year, enwiki title, budget, box office, genres (list) |
| `places.csv` | ID, label, boroughs (list), item types, `n_boroughs`, `level` |
| `links.csv` | film ID, place ID, `method`, `in_p840` |
| `places_all.csv` | all 244 collected places, for counts and limitations |

---

## 03 Network

**Duplicate names:** Penn Station, World Trade Center and Yankee Stadium each match two items. They are kept separate, with the QID added to the label.

**Place projection:** Places are linked when they share a film. 
- Raw weights (only 1 or 2 shared films)
- Hyperbolic weights (each film adds 1/(k−1) per pair)

**Centrality:** Degree and hyperbolic strength are the main hub measures. Path centralities (harmonic, betweenness) are exploratory

**Communities:** Leiden on the projection