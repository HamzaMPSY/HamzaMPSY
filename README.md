# Hamza El Makrini

I’m a data engineer in Casablanca, Morocco. I build streaming pipelines with Python, SQL, Kafka, and Spark. Lately I’ve been spending more time on maps, especially on how to read just enough data to answer a question about one street or one city.

[![Map of Casablanca, الدار البيضاء, showing the street grid and port on Morocco’s Atlantic coast](assets/casablanca.png)](https://www.openstreetmap.org/#map=13/33.594/-7.619)

<sub>Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [OpenFreeMap](https://openfreemap.org/) · © [OpenMapTiles](https://openmaptiles.org/)</sub>

## Geospatial open source

**Overture Maps.** I added `--within` to the Python CLI so you can download features inside a city or region using its division ID. A road that crosses the boundary gets clipped at the edge. [Merged pull request](https://github.com/OvertureMaps/overturemaps-py/pull/202)

**GeoParquet and Apache Iceberg.** I tested how file layout affects a small spatial query on a million sorted points. Keeping adjacent rows together let DuckDB return the same 256 features while reading about 2 MB, down from 9–12 MB. The write took longer, so I proposed it as an option. [Benchmark and pull request](https://github.com/geoparquet/geoparquet-io/pull/1510)

## A few things I’ve built

- **A streaming pipeline you can break on purpose.** In OmniCare CDC, Debezium sends database changes through Kafka to a Python transformer and Cassandra. A test injects an invalid payment and checks that it ends up in quarantine before it reaches the dashboard. [OmniCare CDC](https://github.com/HamzaMPSY/OmniCare-CDC)
- **A warehouse for headphone rankings.** I used Airflow to load Crinacle’s rankings into BigQuery and dbt to compare brands by rating and value. Terraform provisions the dataset behind the Metabase dashboard. [Headphone data pipeline](https://github.com/HamzaMPSY/Crincale-pipeline-gcp)
- **A face generator with sliders.** I trained a GAN on CelebA with PyTorch and built a PyQt app to explore it. Moving the sliders changes the input vector and lets you see what the model learned. [Face Generator](https://github.com/HamzaMPSY/FaceGenerator)
