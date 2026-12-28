# lord-research-earth

The full research lifecycle plus the geospatial and Earth-system skills a climate, ocean, atmospheric or environmental project runs on.

For A project whose data are on the Earth's surface or in its atmosphere: a climate or ocean study, an environmental or geoscience paper, a land-use or remote-sensing analysis, a geochemistry dataset.

This repository is self-contained: 6 field skills plus 128 lifecycle skills, all in `skills/`. It carries the shared pipeline at core commit `d67fd6b` (d67fd6b866dce621627515ed32f5d143d8ca2208).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-earth
cd lord-research-earth
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Vector and raster geodata: `geopandas`, `geomaster`, `geospatial-data-qc` for CRS, grid alignment, nodata and spatial-join checks before any analysis.
- Earth-system data handling: `xarray`-style gridded work is not vendored here (see below); the core's `exploratory-data-analysis` and `scientific-visualization` carry the general load.
- Ocean and geochemistry: `marine-carbonate-chemistry`.
- Field and fluid measurement: `openpiv` for particle-image velocimetry, `simpy` for discrete-event models of sampling campaigns.

## Field skills in this repository (6)

| Skill | What it does |
|---|---|
| `geomaster` | Supports geospatial research workflows for remote sensing, vector and raster GIS, spatial statistics, terrain and network analysis, and machine... |
| `geopandas` | Guidance and local audit tools for Python workflows that directly use GeoPandas GeoSeries, GeoDataFrame, spatial operations, or vector-data I/O. |
| `geospatial-data-qc` | Quality-check raster, vector, point, terrain, remote-sensing, and other geospatial datasets and pipelines for CRS, datum, units, grid alignment,... |
| `marine-carbonate-chemistry` | Solves seawater carbonate chemistry with PyCO2SYS for chemical oceanography, ocean acidification, and marine carbon-cycle research. Use for paired... |
| `openpiv` | Performs Particle Image Velocimetry (PIV) analysis with OpenPIV. Use when extracting velocity fields from PIV image pairs, analyzing fluid dynamics... |
| `simpy` | Builds, inspects, tests, and analyzes bounded process-based discrete-event simulations with SimPy. Use for event scheduling, resource queues,... |

## What this repository does not cover

- No climate-model downscaling, reanalysis pipeline or CMIP workflow: nothing licensed was found for it, so it is not faked here.
- No atmospheric-chemistry or ocean-circulation model driver; `marine-carbonate-chemistry` is the only chemistry of the ocean in the repo.
- No GIS desktop workflow (QGIS, ArcGIS) guidance.

## How this pipeline changes for this field

Earth science changes the pipeline at the data stage more than anywhere else. Coordinates are part of the data model: a CRS mistake or a mis-aligned grid invalidates every later number, so `geospatial-data-qc` belongs before `exploratory-data-analysis` rather than after it. The unit of analysis is often a raster or a NetCDF cube, not a table, so the design stage has to fix the spatial and temporal support of each variable before any statistic is computed. Figures carry more weight than tables in this field, which makes `figure-check` and `scientific-visualization` load-bearing rather than cosmetic. The field layer here is thin: three vendored geoscience skills and one quality-control skill cover the common cases, and the rest of the field's tooling (reanalysis, model output, downscaling) is not represented.

## Licence

MIT for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: 6 MIT for the 6 field skills, and MIT or Apache-2.0 for the lifecycle skills, each recorded in `CREDITS.md` and `upstream.lock`, with `ORIGIN.md` and `LICENSE-UPSTREAM` in every vendored folder. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
