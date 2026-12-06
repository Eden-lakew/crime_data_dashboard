# Vancouver Crime & Transit Data Explorer 🗺️

An interactive, in-browser dashboard that maps **six years of Vancouver Police Department crime data (2020–2025)** around **20 SkyTrain stations**. It shows *when* and *where* crime clusters, and normalizes it by **ambient population** (the people actually present at a place and time, not just residents).

> **Eden Lakew** · Student Research Assistant, Trinity Western University
> Collaborative research project supervised by Dr. Andrew Park.

<!-- Add a screenshot or GIF here; it's the most important thing on this page. -->
<!-- ![Dashboard screenshot](docs/screenshot.png) -->

**Stack:** JavaScript · Leaflet · Vite · Python · H3 (hexagonal spatial indexing) · geopy

## 👤 My contributions

- **Temporal analysis drawer** (`temporal.js`): Click a station to see its crime patterns by month, weekday, season or hour, filtered by crime type.
- **Station ranking table:** A sortable comparison of all 20 stations by crime count, peak hour/day and dominant crime type.
- **Ambient Crime Rate (ACR) pipeline** (`src/compute_crime_exposure_rate_fast.py`, `src/stream_filter_ambient.py`): Streams a 700 MB+ ambient-population dataset, corrects UTC→Pacific timestamps, and computes crimes per 10,000 people present for five buffer radii **in a single pass**.
- **Multi-year crime data:** Cleaned and converted the 2021–2025 VPD datasets into per-year JSON layers with a year selector.
- **Transit layer:** SkyTrain station rendering, popups and station deduplication fixes.

---

## Overview

An interactive, high-performance web dashboard for exploring spatial blocks, real estate properties, crime patterns, and ambient population data near transit stations in Vancouver.

This dashboard statically serves large pre-computed spatial datasets (from `public/data/`) and performs lightning-fast client-side filtering, aggregation, and statistical outlier rendering entirely in the browser using Leaflet.js and spatial indexing.

## Architecture

The application is completely static (no backend database or Python server is required to run the dashboard). It consists of:
- `index.html`: The layout and CSS custom properties.
- `main.js`: Core logic (data fetching, map rendering, grid indexing, statistical filtering, buffer zone analysis).
- `temporal.js`: Temporal analysis drawer (per-station crime patterns, station ranking table, Ambient Crime Rate views).
- `style.css`: UI styling and custom range slider aesthetics.
- `public/data/`: Pre-computed JSON data files (Blocks, Properties, Crimes, Street Lights, Transit, Ambient Population, Ambient Crime Rate).
- `src/`: Python scripts used to generate the ambient population and Ambient Crime Rate datasets from raw source data (see "Regenerating Ambient Data" below).

## Running the Dashboard

You need Node.js installed to run the local development server.

```bash
cd dashboard/web_dashboard
npm install
npm run dev
```

The terminal will provide a local URL (usually `http://localhost:5173/` or `http://localhost:5174/`). Open this URL in your web browser.

## Key Features

1. **Spatial Blocks Coloring**: Color blocks by Average Property Value or Average Building Age, with dynamic color gradients based on the visible data range.
2. **SD Outlier Filter**: A client-side filter that hides extreme property outliers (e.g., properties > 1.5 standard deviations from their block's mean). The map and block statistics recompute instantly when adjusted.
3. **Block Grouping**: Dynamically merge adjacent blocks whose average values are within a user-defined percentage threshold, rendering them as a unified region with a shared color.
4. **Street Crime Network**: Overlay historic crime data onto the street network, styling street segments by local crime density.
5. **Interactive Popups**: Click any property dot to see its value, its block's average, and a dynamically computed Z-score.
6. **Buffer Zone Analysis**: Select a buffer radius (50m–250m) around transit stations to see aggregated crime counts, a crime-type breakdown, and station rankings within that radius.
7. **Temporal Crime Patterns**: Click any station to open the temporal drawer, showing crime patterns by month, day of week, season, or hour, filterable by crime type. When no station is selected, a sortable ranking table shows all stations by crime count, peak hour/day, and dominant type.
8. **Ambient Crime Rate (ACR)**: Within the temporal drawer, toggle between **Population** and **Rate** views to see either the raw ambient population near a station, or crime normalized against that population (crimes per 10,000 ambient population), broken out by crime type. A sparsity warning appears when a filtered crime count is too low (<10 incidents) for the rate to be statistically meaningful.

## Available Data Layers
- Spatial Blocks (Street Intersections)
- Real Estate Properties
- Street Network (optionally colored by Crime Density)
- Crime Incidents (2020–2025, selectable by year)
- Transit Stations (20 unique SkyTrain stations)
- Ambient Population (H3 hex-level, monthly/hourly, 2025)
- Street Lights
- Parks & Businesses

## Regenerating Ambient Data

The filtered ambient population files for buffer radii 100m–250m, and the raw source CSV, are **excluded from this repository** due to GitHub's file size limits (some exceed 700MB). Only the 50m file and the final `cer_by_station.json` output are included, since both are small enough to track normally.

To regenerate the full set of ambient/Ambient Crime Rate data:

1. Obtain the raw ambient population CSV (`monthy_hour_of_day_202501_202606.csv`) and place it wherever `src/compute_crime_exposure_rate_fast.py`'s `MAX_RADIUS_FILE` path expects it (see the script's config section — by default it expects a pre-filtered 250m JSON, produced from the raw CSV via `stream_filter_ambient.py`).
2. Run `src/stream_filter_ambient.py` to produce the 250m-filtered ambient JSON from the raw source.
3. Run `src/compute_crime_exposure_rate_fast.py` to produce `cer_by_station.json`, containing per-station, per-radius ambient population and crime-type-disaggregated Ambient Crime Rate data for all five buffer radii (50m–250m) in a single pass.

Both scripts include inline documentation of the corrections applied during processing:
- **Year filtering**: raw ambient data spans January 2025–June 2026; only 2025 records are retained to match the crime dataset's coverage.
- **Timezone correction**: ambient `hour_of_day` is inferred to be UTC (undocumented by the data source) and is shifted to Pacific local time (−7/−8 hours by month).
- **Station deduplication**: two stations (Commercial–Broadway, Waterfront) have duplicate coordinate entries in `transit.json` corresponding to separate platform entrances; only the first-listed coordinate per station is used.

Required Python packages: `geopy`, `h3`. Install with:
```bash
pip install geopy h3 --break-system-packages
```

## Performance Notes
- Renders ~50,000 property geometries and intricate street networks directly in the browser.
- Uses **custom spatial grids** (defined in `main.js`) for $O(1)$ fast lookups between street layers and crimes/intersections, entirely avoiding expensive spatial joins on the main thread during rendering.
- Dynamically rescales all color gradients based on 2nd to 98th percentile distributions to ensure high visual contrast regardless of active filters.
- The ambient/Ambient Crime Rate pipeline (`compute_crime_exposure_rate_fast.py`) uses a single-pass design: rather than reprocessing each buffer radius from its own file, it loads only the 250m ambient file (a superset of all smaller radii) and computes each unique hex's distance to every station once, then buckets the result into all five radii simultaneously — avoiding redundant geodesic distance calculations.