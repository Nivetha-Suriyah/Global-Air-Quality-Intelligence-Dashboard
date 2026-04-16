# Architecture decisions and tool choices

## Overview
This project uses the **Medallion architecture** (Bronze → Silver → Gold) on
Microsoft Fabric's OneLake, with Power BI consuming Gold data via DirectLake
for zero-copy, high-performance reporting.

---

## Data flow decisions

### Why Medallion over a single flat table?
Each layer serves a distinct contract. Bronze is an immutable audit log of
exactly what the API returned — no transforms, no losses. Silver is the
analytical truth: clean, typed, joined, and quality-flagged. Gold is
purpose-built for the dashboard and ML model. This separation means Silver
bugs never corrupt the raw record, and Gold reshaping never requires
re-ingesting from source.

### Why Delta Lake over plain Parquet?
Delta gives us ACID transactions, time travel (useful for debugging pipeline
runs), and schema enforcement — all critical when three sources with different
schemas converge in the same OneLake. It also unlocks Power BI's DirectLake
mode, which reads Delta files directly without an import copy.

### Incremental load strategy
OpenAQ and Open-Meteo use a **watermark table** stored in Fabric Warehouse.
Each pipeline reads `max(measurement_date)` from the watermark, fetches only
records newer than that, appends to Bronze, then updates the watermark on
success. This avoids full reloads while being simple to reason about and debug.
The WHO CSV is a static annual release — it is loaded once and versioned by
filename (`who_2024.csv`).

---

## Tool choices

### Microsoft Fabric Data Factory (ingestion)
Chosen over custom Python scripts because it provides a visual audit trail,
built-in retry/alerting, and native OneLake write support with no auth
configuration. The pipeline JSON is version-controlled in `/pipelines`.

### PySpark in Fabric Notebooks (transformation)
Spark is the natural choice for Delta Lake transformations at this data volume.
Fabric Notebooks share the same compute cluster as Data Factory, reducing
context switching. All notebooks are parameterised so they can be triggered
programmatically from pipelines.

### Fabric Warehouse SQL endpoint (serving)
The Warehouse sits on top of OneLake Delta tables and exposes a T-SQL
interface. Power BI connects to this endpoint in DirectLake mode, meaning
no data is copied into the Power BI dataset — queries hit Delta files directly.
Semantic views (`v_fact_aqi`, `v_dim_city`, `v_dim_date`) are defined here to
decouple the Power BI model from physical table names.

### Power BI with DirectLake
DirectLake mode was chosen over Import mode because the Gold tables will grow
continuously with daily appends. Import mode would require scheduled full
refreshes. DirectLake reads Delta files at query time, giving near-real-time
freshness without a refresh window.

### LightGBM for AQI forecasting (Week 6)
LightGBM was chosen over Prophet because it handles the multivariate feature
set naturally (weather lag features + day-of-week + city embedding). Prophet
is a univariate model and would require a separate model per city per pollutant.
LightGBM trains a single multi-city model with city as a categorical feature.

### dbt on Fabric Warehouse (Week 6)
dbt adds a documented, tested semantic layer on top of Gold. The `dbt test`
suite (not_null, accepted_values, unique keys) runs in GitHub Actions CI on
every push, catching data quality regressions before they reach Power BI.

---

## What was ruled out and why

| Option | Ruled out because |
|---|---|
| Azure Data Factory (standalone) | Fabric Data Factory is included in the trial and has native OneLake integration |
| Azure Synapse Analytics | Fabric Warehouse provides the same SQL endpoint with less setup overhead |
| Databricks | Out of scope for a single-platform Fabric showcase; would fragment the lineage story |
| Import mode in Power BI | Requires scheduled refresh; DirectLake gives live Delta reads for free |
| Prophet for forecasting | Univariate only; LightGBM handles multi-feature time series natively |