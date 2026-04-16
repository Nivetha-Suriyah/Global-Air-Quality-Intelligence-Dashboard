# Repository folder structure

```
air-quality-fabric/
│
├── README.md
├── .github/
│   └── workflows/
│       └── ci.yml                  # Lint + dbt test on push (Week 6)
│
├── docs/
│   ├── architecture.md             # Tool choices and design decisions
│   ├── architecture.png            # Exported architecture diagram
│   ├── folder-structure.md         # This file
│   ├── schema.md                   # Bronze / Silver / Gold table schemas
│   ├── pipelines.md                # Pipeline documentation (Week 2)
│   └── setup.md                    # Workspace setup guide
│
├── notebooks/
│   ├── eda/
│   │   ├── 01_openaq_eda.ipynb
│   │   ├── 02_who_eda.ipynb
│   │   └── 03_openmeteo_eda.ipynb
│   ├── bronze/
│   │   └── (pipeline configs exported from Data Factory)
│   ├── silver/
│   │   ├── 01_silver_openaq.ipynb
│   │   ├── 02_silver_weather.ipynb
│   │   └── 03_silver_join.ipynb
│   ├── gold/
│   │   ├── 01_gold_aqi_calc.ipynb
│   │   ├── 02_gold_aggregations.ipynb
│   │   └── 03_gold_who_flags.ipynb
│   └── ml/
│       └── 01_aqi_forecast_lgbm.ipynb  # Week 6
│
├── pipelines/
│   ├── pl_ingest_openaq.json
│   ├── pl_ingest_openmeteo.json
│   └── pl_ingest_who_static.json
│
├── dbt/                            # Week 6
│   ├── models/
│   │   ├── staging/
│   │   └── marts/
│   └── tests/
│
├── powerbi/
│   └── screenshots/                # Dashboard page screenshots for README
│
└── data/
    └── reference/
        └── cities_scope.csv        # 20 cities, lat/lon, continent, country
```