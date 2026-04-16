# Global Air Quality Intelligence Dashboard
> An end-to-end data engineering project built on Microsoft Fabric, ingesting
> open-source air quality and weather data through a Medallion architecture
> and surfacing insights via Power BI.

## Problem statement
Air quality data is publicly available but scattered, inconsistently formatted,
and rarely joined with weather context. This project builds a production-grade
analytics platform that consolidates three open data sources, calculates AQI
scores per the US EPA standard, flags WHO threshold breaches, and forecasts
7-day AQI trends using LightGBM — all within a single Microsoft Fabric workspace.

## Architecture
![Architecture diagram](docs/architecture.png)

**Data flow:** OpenAQ API + WHO CSV + Open-Meteo API → Data Factory pipelines
→ OneLake Bronze (raw) → Silver (cleaned/joined) → Gold (AQI features)
→ Fabric Warehouse SQL endpoint → Power BI (DirectLake) + ML Forecast notebook

## Data sources
| Source | Type | Content | Refresh |
|---|---|---|---|
| [OpenAQ](https://api.openaq.org) | REST API | PM2.5, NO2, O3, CO — 10k+ stations | Daily incremental |
| [WHO Ambient AQI DB](https://www.who.int/data/gho/data/themes/air-pollution) | CSV download | Annual city averages + health thresholds | Static reference |
| [Open-Meteo](https://open-meteo.com) | REST API | Wind speed, humidity, temperature | Daily incremental |

## Tech stack
| Layer | Tool |
|---|---|
| Ingestion | Microsoft Fabric Data Factory |
| Storage | OneLake (Delta Lake / Parquet) |
| Transformation | Fabric Spark Notebooks (PySpark) |
| Warehousing | Fabric Warehouse (SQL endpoint) |
| Semantic layer | dbt (Week 6) |
| Visualisation | Power BI (DirectLake mode) |
| ML | LightGBM + Prophet (Week 6) |
| CI | GitHub Actions |

## Project scope
20 cities across 5 continents — spanning a range of AQI profiles from clean
(Reykjavik, Wellington) to severely polluted (Delhi, Lahore, Dhaka).

## Dashboard pages
1. **City comparison** — world map by AQI, top 10 polluted cities
2. **Trend analysis** — time series per pollutant with YoY overlay
3. **Health risk zones** — WHO breach heatmap and breach-days histogram
4. **Weather correlation** — PM2.5 vs wind speed, humidity vs O3 scatter
5. **Forecast** *(Week 6)* — actual vs predicted AQI per city

## Repository structure
See [`docs/folder-structure.md`](docs/folder-structure.md)

## Schema definitions
See [`docs/schema.md`](docs/schema.md)

## Setup
1. Create a Microsoft Fabric trial workspace at [fabric.microsoft.com](https://fabric.microsoft.com)
2. Clone this repo and follow [`docs/setup.md`](docs/setup.md)
3. Upload notebooks from `/notebooks` to your Fabric Lakehouse
4. Import pipeline templates from `/pipelines` into Data Factory

## Build log
| Week | Focus | Status |
|---|---|---|
| Week 1 | Setup, architecture, EDA | 🔄 In progress |
| Week 2 | Bronze ingestion pipelines | ⬜ Pending |
| Week 3 | Silver transformation | ⬜ Pending |
| Week 4 | Gold layer + Warehouse | ⬜ Pending |
| Week 5 | Power BI dashboard | ⬜ Pending |
| Week 6 | ML forecast + dbt + polish | ⬜ Pending |