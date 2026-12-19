# Hamza El Makrini

I’m a geospatial data engineer. I work mostly in Python and SQL, building tools for people who use satellite imagery and other spatial data. I’m especially interested in how places change over time and how to explore those changes without reading an entire archive.

## What I’ve helped build

- **Satellite imagery pipelines** that combine observations from different days into a clearer picture of an area, so it’s easier to compare one week with the next.
- **A spatial query engine** that reads just the part of a dataset needed for a particular place and time.
- **A query language for raster data** that lets people ask questions across layers, like finding places where both vegetation and soil conditions meet their criteria.

## Selected open-source contributions

- Added boundary clipping to a map download tool so roads and other features stop at the edge of the requested region. [Merged into Overture Maps](https://github.com/OvertureMaps/overturemaps-py/pull/202)
- Benchmarked how the order of features on disk affects the amount of data a spatial query has to read. [GeoParquet and Iceberg](https://github.com/geoparquet/geoparquet-io/pull/1510)
- Proposed a way to find repeat satellite observations from the same orbital track. [Copernicus Data Space](https://github.com/eu-cdse/utilities/pull/17)
- Worked on a fix for spatial searches that could miss matching items when a catalog’s recorded bounds were out of date. [PgSTAC](https://github.com/stac-utils/pgstac/pull/477)

## GitHub stats

![GitHub activity totals](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=HamzaMPSY&theme=github_dark)
![Most-used languages by repository count](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=HamzaMPSY&theme=github_dark)

![Weekly GitHub contribution streak](https://streak-stats.demolab.com/?user=HamzaMPSY&theme=github-dark-blue&mode=weekly)
