# Schema definitions

## Bronze layer (raw — no transforms)

### bronze.openaq_raw
Partitioned by `country / year / month`. One file per API batch pull.

| Field | Type | Source field |
|---|---|---|
| location_id | string | `id` |
| location_name | string | `name` |
| city | string | `city` |
| country | string | `country` |
| latitude | double | `coordinates.latitude` |
| longitude | double | `coordinates.longitude` |
| parameter | string | `parameter` (pm25, no2, o3, co) |
| value | double | `value` |
| unit | string | `unit` |
| measurement_date | timestamp | `date.utc` |
| _ingested_at | timestamp | pipeline metadata |

### bronze.openmeteo_raw
Partitioned by `city / year`.

| Field | Type | Notes |
|---|---|---|
| city | string | Matched to cities_scope.csv |
| date | date | |
| temperature_2m_mean | double | °C |
| windspeed_10m_max | double | km/h |
| winddirection_10m_dominant | double | degrees |
| precipitation_sum | double | mm |
| relative_humidity_2m_mean | double | % |
| _ingested_at | timestamp | |

### bronze.who_reference
Static. One row per city per year.

| Field | Type | Notes |
|---|---|---|
| country | string | |
| city | string | |
| year | int | |
| pm25_annual_mean | double | µg/m³ |
| pm10_annual_mean | double | µg/m³ |
| no2_annual_mean | double | µg/m³ |
| who_pm25_guideline | double | 5 µg/m³ (2021 guideline) |

---

## Silver layer (cleaned, typed, joined)

### silver.measurements
One row per station × parameter × hour. Partitioned by `country / year`.

| Field | Type | Transform applied |
|---|---|---|
| location_id | string | |
| city | string | Standardised to cities_scope.csv |
| country | string | ISO-3166 alpha-2 |
| latitude | double | |
| longitude | double | |
| parameter | string | Normalised to: pm25, no2, o3, co |
| value_ugm3 | double | Converted from ppb/ppm where needed |
| measurement_date | timestamp | UTC enforced |
| temperature_c | double | Joined from openmeteo |
| windspeed_kmh | double | Joined from openmeteo |
| humidity_pct | double | Joined from openmeteo |
| dq_flag | string | NULL / OUT_OF_RANGE / SENSOR_GAP |

---

## Gold layer (aggregated, business-ready)

### gold.city_day_aqi
One row per city × date. Primary table for Power BI.

| Field | Type | Notes |
|---|---|---|
| city | string | |
| country | string | |
| continent | string | |
| date | date | |
| aqi_pm25 | double | US EPA AQI formula |
| aqi_overall | double | Max of all pollutant AQIs |
| aqi_category | string | Good / Moderate / USG / Unhealthy / VUnhealthy / Hazardous |
| pm25_mean | double | µg/m³ |
| no2_mean | double | µg/m³ |
| o3_mean | double | µg/m³ |
| co_mean | double | µg/m³ |
| who_pm25_breach | boolean | value > 5 µg/m³ (2021 guideline) |
| who_no2_breach | boolean | value > 10 µg/m³ |
| windspeed_kmh | double | Daily mean |
| humidity_pct | double | Daily mean |

### gold.city_month_aqi
Monthly rollup from city_day_aqi. For trend analysis page.

### gold.aqi_forecast *(Week 6)*
LightGBM model output. One row per city × future date.