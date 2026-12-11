# NYC on Film: A Network of Places in Movie Plots 🗽🎬

- Bipartite network of films (2000–2025) and the real New York City places where their stories happen, built from Wikidata (`P840` narrative location) and wikilinks in Wikipedia plot sections. Places are projected into a place–place network to find hubs and communities.

## Project Structure
```
config/
  nyc_geo_config.json
data/
  raw/            # films_raw.csv, film_plots.csv, places_raw.csv, film_places_raw.csv
  preprocessed/   # films.csv, places.csv, links.csv, places_all.csv
notebooks/
  01_data_collection.ipynb
  02_graph_prep.ipynb
  03_network_analysis.ipynb
  NOTES.md
  README.md
```

## Setup ⛭
Wikidata and Wikipedia are queried directly (no API key needed)

Set a User-Agent with your contact info in `config/nyc_geo_config.json` 

The same file holds the NYC and borough QIDs, the year range (`min_year`/`max_year` = 2000/2025) and the output directory

## How to Run 💻
Run notebooks in order:
1. `notebooks/01_data_collection.ipynb` collects films, places, film–place links and plot text and saves them to `/data/raw`
2. `notebooks/02_graph_prep.ipynb` fills missing labels, cleans and merges places, builds the network tables and saves them to `/data/preprocessed`
3. `notebooks/03_network_analysis.ipynb` builds the bipartite network and place projection, then runs centrality, Leiden communities and genre checks

**Counts:** 1,143 films / 244 places / 876 links collected → 290 films / 181 places / 417 links in the final network.

## Notes 📝
- See [NOTES.md](notebooks/NOTES.md) for data sources, cleaning rules, place merges
- TODO: use `wikibase:language "en,mul"` in `01` so film titles don't come back as QIDs (currently patched in `02`) + additional network analysis to explore genre and bicliques
- Developed with AI assistance (coding, debugging, visualization and refactoring)