# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file HTML application that visualizes urban morphology metrics for 10 global cities. It combines interactive mapping, hex grid overlays, and data visualization to compare urban network patterns.

## Development

**Running the application:**
- Open `index.html` directly in a browser, or
- Use a local server: `python3 -m http.server 8000` then visit `http://localhost:8000`

No build process, dependencies installation, or compilation required.

## Architecture

**Single-file structure:** All HTML, CSS, and JavaScript are in `index.html`.

**Core data structures:**
- `CITIES` (line 147): Array of 10 city objects with morphology metrics and map coordinates
  - Each city has: `id`, `name`, `country`, `lat`, `lng`, `zoom`, `archetype`, `color`, metric values (`cnr`, `openRatio`, `blockSize`, `intDensity`), OSM `query`, and `desc`
- `METRICS` (line 160): Array of 4 metric definitions with rendering config
  - Each metric has: `key`, `label`, `short`, `fmt` (formatter), `max`, and color gradients (`lo`, `hi`)

**Key components:**
1. **Map (Leaflet)**: Base layer using CartoDB Voyager tiles, centered on global view
2. **Hex grid overlay**: Procedurally generated hexagons for each city with color-coded metric values (see `buildHex()`, line 191)
3. **City boundaries**: Fetched from OpenStreetMap Nominatim API with 1.2s rate limiting (see `fetchBoundary()`, line 243)
4. **Sidebar**: Metric selector, city list sorted by active metric, toggles, legend
5. **Detail panel**: Radar chart (D3.js) + metric grid for selected city

**Important globals:**
- `map`: Leaflet map instance
- `hexGroup`, `bdyGroup`: Layer groups for hex overlays and boundaries
- `activeMetric`: Index (0-3) of currently displayed metric
- `allHexLayers`: Array of {layer, feature} objects for hex cells
- `boundaryLayers`: Object mapping city IDs to boundary layer instances

**Metric value simulation:** Hex cells use city-average metrics with seeded randomization (±18%, see line 202) to create spatial variation within each city.

## External API

**Nominatim (OpenStreetMap):**
- Used to fetch real administrative boundaries on load
- Rate limit: 1 request/second enforced in code (line 390)
- Fallback: Generates circular approximations if API fails
- User-Agent header required: `UrbanMorphologyObservatory/1.0`

## Key Functions

- `buildHex(city)`: Generates hex grid features with procedural metric variation
- `hexStyle(feature, metricIndex)`: Computes fill color based on metric value
- `fetchBoundary(city)`: Async fetch from Nominatim with fallback
- `showDetail(city)`: Displays detail panel with radar chart and metrics
- `drawRadar(city)`: D3 spider chart normalizing all 4 metrics
- `normalize(val, key)`: Min-max normalization across all cities for a metric
- `getRank(city, key)`: Returns 1-10 ranking for a city on a metric

## Data Flow

1. **Init** (line 382): Build UI controls → render hex grids → place markers → fetch boundaries sequentially
2. **Metric switch**: Update `activeMetric` → refresh legend → re-sort city list → re-style all hex cells
3. **City selection**: Fly to city → show detail panel → highlight in sidebar
4. **Toggle hex/boundary**: Add/remove layer groups from map
