# lord-research-earth

Six agent skills for geospatial and Earth-system work, on top of the 128-skill research pipeline: coordinate and grid checks, vector and raster handling, seawater carbonate chemistry, particle-image velocimetry, and discrete-event models of a sampling campaign.

It is for data that sit on the Earth's surface or in its atmosphere: a climate or ocean study, a remote-sensing analysis, a land-use or geochemistry paper. The field layer is thin and this README says so below; what is missing is named rather than padded.

The six field skills are vendored from public repositories, unchanged, with their upstream commits in `CREDITS.md`. The 128 lifecycle skills are the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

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

- Vector and raster geodata: `geopandas` for vector work, `geomaster` for remote sensing and spatial statistics, `geospatial-data-qc` for CRS, datum, units, grid alignment, nodata and spatial-join checks before any analysis.
- Ocean chemistry: `marine-carbonate-chemistry` solves seawater carbonate chemistry with PyCO2SYS.
- Fluid measurement: `openpiv` extracts velocity fields from particle-image velocimetry image pairs.
- Sampling campaigns: `simpy` models a sampling or measurement process as a discrete-event simulation, so the schedule can be tested before it is run.
- Everything general: the core's `exploratory-data-analysis`, `scientific-visualization` and `figure-check` carry tabular work, gridded arrays and figures.

## Field skills in this repository (6)

| Skill | What it does |
|---|---|
| `geomaster` | Supports geospatial research workflows for remote sensing, vector and raster GIS, spatial statistics, terrain and network analysis, and machine learning for Earth observation. |
| `geopandas` | Guidance and local audit tools for Python workflows that directly use GeoPandas GeoSeries, GeoDataFrame, spatial operations, or vector-data I/O. |
| `geospatial-data-qc` | Quality-check raster, vector, point, terrain, remote-sensing, and other geospatial datasets and pipelines for CRS, datum, units, grid alignment, resolution, temporal consistency, geometry validity, coverage, nodata, spatial ... |
| `marine-carbonate-chemistry` | Solves seawater carbonate chemistry with PyCO2SYS for chemical oceanography, ocean acidification, and marine carbon-cycle research. |
| `openpiv` | Performs Particle Image Velocimetry (PIV) analysis with OpenPIV. |
| `simpy` | Builds, inspects, tests, and analyzes bounded process-based discrete-event simulations with SimPy. |

## What this repository does not cover

- No climate-model downscaling, reanalysis pipeline or CMIP workflow: nothing permissively licensed was found for it, so it is not faked here.
- No atmospheric-chemistry or ocean-circulation model driver; `marine-carbonate-chemistry` is the only ocean chemistry in the repo.
- No GIS desktop workflow (QGIS, ArcGIS) guidance.
- No NetCDF or xarray-specific skill: gridded arrays are handled by the core's `exploratory-data-analysis` and `scientific-visualization`, which are general rather than Earth-system specific.

## How this pipeline changes for this field

Earth science changes the pipeline at the data stage more than anywhere else. Coordinates are part of the data model: a CRS mistake or a misaligned grid invalidates every later number, so `geospatial-data-qc` belongs before `exploratory-data-analysis` rather than after it. The unit of analysis is often a raster or a NetCDF cube, not a table, so the design stage has to fix the spatial and temporal support of each variable before any statistic is computed. Figures carry more weight than tables in this field, which makes `figure-check` and `scientific-visualization` load-bearing rather than cosmetic.

The field layer is the thinnest of the eleven areas: six skills, four of them geospatial, one ocean chemistry and one general discrete-event simulator. Reanalysis, model output, downscaling and atmospheric chemistry are not represented at all, so a project that needs them should expect to bring its own tooling and use the lifecycle skills around it.

## Licence and credits

MIT for the 21 skills written for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for all six field skills here, and MIT or Apache-2.0 across the lifecycle layer. Each is recorded with its upstream commit in `CREDITS.md` and `upstream.lock`, and every vendored folder carries `ORIGIN.md` and `LICENSE-UPSTREAM`. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
