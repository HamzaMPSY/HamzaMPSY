# Hamza El Makrini

I build software for geospatial data, mostly in Python and SQL. I work with satellite imagery, raster data cubes, and the query engines that read them. One question I keep coming back to is how to pull a week of observations for one small area out of a collection that spans years.

## Systems I’ve helped build

**Nimbus** turns Sentinel-2 scenes into weekly mosaics. When several scenes cover the same ground, it favors clearer observations and keeps a record of the scenes behind the mosaic. That matters when you see a change between two weeks and want to check the imagery behind it.

**STAY** is a Python query engine for data that varies across space and time. It uses catalogs and indexes to find the Zarr chunks that cover a requested area and date range. An application can use the results as values for analysis or as a map.

**JJAM** is the query language we built for STAY. It lets you express a spatial question in terms of pixels and datasets. For example, you can select pixels with a vegetation index above a threshold and filter them further using values from a second raster. The engine handles aligning the two grids.

## Selected open-source contributions

- **Overture Maps** merged my change to clip downloads to a city or region using its division ID. Roads that cross the boundary are cut at the edge. [Overture Maps Python CLI #202](https://github.com/OvertureMaps/overturemaps-py/pull/202)
- **GeoParquet and Iceberg.** I benchmarked a spatial query on a million sorted points. Preserving input order when writing Iceberg files let DuckDB find the same 256 features while reading about 2 MB instead of 9–12 MB. [geoparquet-io #1510](https://github.com/geoparquet/geoparquet-io/pull/1510)
- **Copernicus Data Space.** I proposed a relative-orbit filter for Sentinel-1 burst searches so repeat observations can be selected from the same orbital track. [CDSE utilities #17](https://github.com/eu-cdse/utilities/pull/17)
- **PgSTAC.** I worked on a bug where a search could skip a partition containing a matching STAC item because its recorded bounds were stale. [PgSTAC #477](https://github.com/stac-utils/pgstac/pull/477)
