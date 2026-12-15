# Mobile Network Coverage Analysis & Simulation – Düsseldorf

**Status: work in progress** – a personal learning project to apply Python to real mobile-network data.

## What it does

- Loads real cell-tower data for Germany and filters it to the Düsseldorf area
- Visualises tower locations per operator on interactive maps (Folium, heatmap layer)
- Simulates 1,000 randomly placed users and estimates coverage based on the distance to the nearest tower (Haversine distance)
- Evaluates coverage per city district (GeoPandas spatial join with district boundaries)

## Limitations (known)

- Users are simulated, not measured.
- "Coverage" is a simple distance threshold (800 m); no path-loss or radio propagation model yet.
- Tower data may be incomplete (crowdsourced data sets usually are).

## Planned next steps

- Path-loss model (log-distance)
- Relay placement optimisation (e.g. genetic algorithm)
- Faster nearest-tower search (BallTree)

## Data (not included in this repository)

- Cell towers: `262.csv` – **source: [https://opencellid.org/]**
- District boundaries: `Stadtbezirke.geojson` – **source: [opendata.duesseldorf.de]**
- ## Attribution
Cell tower data: © OpenCelliD (https://opencellid.org/), licensed under
CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/).
The raw data and derived data files are not included in this repository.

Please check the licence of each data set before use and credit the source.

## Run

```bash
pip install pandas numpy matplotlib folium geopandas jupyter
jupyter notebook Dusseldorf-Coverage-Visualisation.ipynb
```

Place the two data files next to the notebook first.

## Note

Developed with AI assistance; all code was reviewed and adapted by me.
