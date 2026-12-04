# RailAir Intelligence — Environmental Intelligence Platform

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6.svg)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20PostGIS-336791.svg)](https://postgis.net/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-38B2AC.svg)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-slate.svg)](./LICENSE)

> **Evidence-based environmental intelligence, out-of-sample statistical forecasting, and statutory air-quality health risk assessment along the Meerut – Ghaziabad – New Delhi railway corridor.**

---

## 1. Project Overview & Purpose

**RailAir Intelligence** links railway corridor operations with multi-source environmental datasets to analyze particulate air quality and passenger exposure proxies across the **Meerut – Ghaziabad – New Delhi Main Line (`CORR-MRT-DEL`)**.

Historically, environmental monitoring and rail transit planning operate in silos:

- Ground-level Continuous Ambient Air Quality Monitoring Stations (**CAAQMS**) operated by the Central Pollution Control Board (**CPCB**) provide regulatory snapshots, but monitoring coverage varies across suburban and peri-urban rail segments.
- Gridded atmospheric aerosol models (such as the 10 km monthly PM2.5 / PM10 series from Zenodo Collection 2) provide continuous spatial coverage over the corridor envelope, but at monthly intervals rather than real-time operational timescales.
- Railway timetables report travel duration and stops while ignoring cumulative particulate exposure along specific track segments.

RailAir Intelligence unifies these layers for the **Meerut City (`MRT`) – New Delhi (`NDLS`)** corridor (**7 canonical stations**, **6 corridor segments**, **83.0 km** cumulative segment route distance):

1. **Geospatial Corridor Analysis**: PostGIS spatial indexes (`GIST`, `EPSG:4326`) with automatic in-memory fallback over an **8×8 (64-cell)** 0.1° (~10 km) grid and corridor bounding envelope (`28.45°N–29.25°N, 77.05°E–77.95°E`).
2. **Climatological Anomaly Detection & Seasonal Analysis**: Descriptive statistics with strict `null` preservation, Indian meteorological seasonal breakdowns, and 12-month climatology z-scores.
3. **Out-of-Sample Statistical Forecasting**: Chronologically evaluated 1-to-12 month monthly PM2.5/PM10 forecasts trained on `2017–2021` (60 months) and tested on held-out `2022` (12 months).
4. **Deterministic Health-Risk Advisory Engine**: Aligned with **CPCB NAAQS (2009)** statutory standards with strict averaging-period compatibility safeguards.
5. **Timetable-Backed Journey Exposure Proxy**: Concentration-time exposure proxy (`µg·h/m³`) across **203 historical corridor trains** connecting the 7 canonical stations.

---

## 2. Corridor Stations & Geometry (`CORR-MRT-DEL`)

The baseline corridor connects **7 canonical stations** across **6 track segments** (`22 + 16 + 18 + 9 + 7 + 11 = 83.0 km` cumulative route distance; `71.8 km` straight corridor span in `CORR-MRT-DEL` metadata):

| Station ID | CRIS Code | Station Name | Type | Cumulative Distance (km) | Latitude | Longitude |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| `MRT` | `MTC` | Meerut City Junction | `major` | 0.0 | 28.9845 | 77.7064 |
| `MMU` | `MDNR` | Modinagar | `halt` | 22.0 | 28.8324 | 77.5803 |
| `MNR` | `MUD` | Muradnagar | `halt` | 38.0 | 28.7762 | 77.5096 |
| `GZB` | `GZB` | Ghaziabad Junction | `junction` | 56.0 | 28.6595 | 77.4246 |
| `SAH` | `SBB` | Sahibabad Junction | `junction` | 65.0 | 28.6838 | 77.3613 |
| `DSO` | `DSA` | Delhi Shahdara Junction | `halt` | 72.0 | 28.6730 | 77.2979 |
| `NDLS` | `NDLS` | New Delhi Railway Station | `terminal` | 83.0 | 28.6419 | 77.2194 |

*(Note: Corridor track polylines in the prototype are illustrative alignments for spatial visualization and are explicitly tagged with `dataKind: "simulated"` provenance.)*

---

## 3. Key Capabilities

- **Interactive Corridor & Environmental Explorer Maps**:
  - Corridor alignment view across the 7 canonical stations with diurnal hour scaling and Leaflet + MapLibre GL (`OpenFreeMap` vector tiles with CartoDB raster fallback).
  - Environmental Explorer rendering the **64-cell** 0.1° (~10 km) PM2.5 / PM10 grid across **72 monthly periods (`2017-01` to `2022-12`)**, location inspection, and CPCB ground monitoring stations.
- **Multi-Source Environmental Fusion (Strict Provenance Separation)**:
  - *Modelled Gridded Atmospheric Estimates*: `9,216` monthly records (`4,608` PM2.5 + `4,608` PM10 across 64 cells × 72 months) from `2017–2022`.
  - *Observed Ground Telemetry*: CPCB CAAQMS statutory snapshot (`cpcb_snapshot_2026`, `2026-10-24T21:30:00Z`) covering **530 unique stations nationally** (`3,710` rows parsed, `3,434` valid values, `276` missing readings preserved as `null`/`missing_na`), including **80 corridor stations (`560` readings)** within the Meerut–Ghaziabad–Delhi corridor envelope.
  - *Satellite Column & Meteorology Reanalysis*: `159,129` variables (`CO`, `NO2`, `SO2`, `O3`, `HCHO`, `Temperature`, `DewPoint`, `Wind_U`, `Wind_V`) across `2023–2025`.
- **Environmental Statistical Analysis Engine**:
  - Descriptive statistics (Mean, Median, Standard Deviation, IQR, 25th/75th percentiles) with strict `null` preservation.
  - Indian meteorological seasonal breakdown (Winter, Pre-Monsoon, Monsoon, Post-Monsoon).
  - 12-month climatology baseline and standardized z-score anomaly detection.
- **Out-of-Sample Statistical Forecasting**:
  - 1-to-12 month recursive monthly forecasts comparing Seasonal-Naive (`y_{t-12}`) vs. 5-year Monthly Climatology.
  - Leakage-free chronological evaluation: trained on `2017–2021` (60 months) and evaluated on held-out `2022` (12 months), with ~95% prediction intervals clipped at `0.0 µg/m³`.
- **Statutory Health Risk Advisory Engine (CPCB NAAQS 2009)**:
  - Deterministic evaluation against CPCB NAAQS (2009) breakpoints with averaging-period compatibility guards (`24_hour_mean`, `monthly_mean`, `1_hour_snapshot`) and `confidence_level="not_estimated"`.
- **Timetable-Backed Journey Exposure Calculator**:
  - Computes concentration-time exposure proxies (`Σ(segment concentration × scaled travel hours)`, in `µg·h/m³`) across **203 historical corridor trains** (`2017-12-22` and `2015-08-03` timetable snapshots). Clearly labelled as an exposure proxy rather than an inhaled dose.

---

## 4. System Architecture & Data Flow

```text
+-------------------------------------------------------------------------+
|                       Web Frontend (React 18 + Vite)                    |
|  Routes: / (Landing), /overview, /corridor, /journey, /hotspots,        |
|          /interventions, /explorer, /command-centre                     |
|  Clients: environmentalApiClient (REST + client-side 64-cell fallback)  |
|           mockRailairService + timetableService (203 corridor trains)   |
+------------------------------------+------------------------------------+
                                     |  HTTP / REST (/api/v1/*)
                                     |  Dev: Vite proxy -> 127.0.0.1:8000
                                     v
+-------------------------------------------------------------------------+
|                   FastAPI Backend Service (backend/app)                 |
|  - Core: /api/v1/health, /api/v1/stations, /api/v1/corridor             |
|  - Environmental: /api/v1/environmental/* (15 spatial & data endpoints) |
|  - Environmental AI: /api/v1/environmental/ai/{analysis,forecast,advisory}
+------------------+-----------------------------------+------------------+
                   |                                   |
                   v                                   v
+----------------------------------+  +-----------------------------------+
|   Domain & Environmental AI      |  |    Dual-Mode Persistence Layer    |
|  - station_service               |  |  session.py (psycopg3 pool with   |
|  - environmental_analysis        |  |  3s timeout & automatic fallback) |
|  - environmental_forecasting     |  +-----------------+-----------------+
|  - risk_advisory (CPCB 2009)     |                    |
+----------------------------------+         +----------+----------+
                                             |                     |
                                             v                     v
                                      +-------------+   +-----------------+
                                      | PostgreSQL  |   | In-Memory /     |
                                      | 16 + PostGIS|   | File Fallback   |
                                      | 3.4 (EPSG:  |   | (seed_data.py + |
                                      | 4326, GIST) |   | backend-resources)
                                      +-------------+   +-----------------+
```

---

## 5. Repository Structure

```text
railair-intelligence/
├── backend/
│   ├── app/
│   │   ├── api/v1/
│   │   │   ├── router.py                           # API v1 router (/api/v1)
│   │   │   └── endpoints/
│   │   │       ├── health.py                       # GET /api/v1/health
│   │   │       ├── stations.py                     # GET /api/v1/stations & /{id}
│   │   │       ├── corridor.py                     # GET /api/v1/corridor
│   │   │       ├── environmental.py                # 15 spatial, grid, timeseries & CPCB routes
│   │   │       └── environmental_ai.py             # /analysis, /forecast, /advisory
│   │   ├── db/
│   │   │   ├── migrations/
│   │   │   │   ├── 001_initial_schema.sql          # Stations, corridors, provenance & baseline seeds
│   │   │   │   └── 002_environmental_schema.sql    # Ground obs, gridded estimates, meteorology & runs
│   │   │   ├── session.py                          # psycopg3 ConnectionPool & graceful fallback
│   │   │   ├── migrator.py                         # Idempotent SQL migration runner
│   │   │   ├── seed_data.py                        # 7 canonical MRT–NDLS stations & 6 segments
│   │   │   ├── ingest_historical.py                # 9,216 gridded PM2.5/PM10 records loader
│   │   │   └── ingest_cpcb_ground.py               # CPCB CAAQMS ground telemetry loader
│   │   ├── models/
│   │   │   ├── schemas.py                          # Core spatial & environmental Pydantic schemas
│   │   │   └── ai_schemas.py                       # Analysis, forecast & advisory Pydantic schemas
│   │   ├── services/
│   │   │   ├── station_service.py                  # Canonical station & corridor domain service
│   │   │   ├── environmental_service.py            # PostGIS queries & file-backed fallback engine
│   │   │   ├── environmental_analysis.py           # Descriptive stats, seasons & z-score anomalies
│   │   │   ├── environmental_forecasting.py        # 2017–21 train / 2022 test forecasting engine
│   │   │   └── risk_advisory.py                    # CPCB NAAQS 2009 deterministic advisory engine
│   │   ├── config.py                               # Pydantic settings (.env)
│   │   └── main.py                                 # FastAPI app factory & CORS middleware
│   ├── tests/                                      # 15 pytest modules (120 tests)
│   ├── .env.example
│   ├── README.md
│   └── requirements.txt
├── backend-resources/                              # Corridor station registries, timetables & audit scripts
│   ├── claude-rail-timings/                        # Source timetable CSVs (203 corridor trains extracted)
│   ├── claude-station-data/                        # Station GeoJSON & CSV registries
│   ├── datameet-maps/isolated_data/                # DataMeet India & Uttar Pradesh station/census files
│   ├── environmental-audit-output/                 # Dataset audit scripts & report
│   ├── environmental-derived/                      # Extracted corridor_pm_monthly_2017_2022.json & metadata
│   ├── station-reference/                          # Reconciled 7 canonical stations & normalized registry
│   └── (gitignored local source data: data-gov-in/, mendeley-pollution-data/, zenodo-data/, zeonodo-data2/)
├── src/
│   ├── components/
│   │   ├── environmental/
│   │   │   ├── DatasetCatalogModal.tsx
│   │   │   ├── EnvironmentalAiModal.tsx            # AI Analysis, Forecast & Advisory modal
│   │   │   ├── EnvironmentalExplorerMap.tsx        # 64-cell gridded raster + CPCB station map
│   │   │   ├── HistoricalTimeline.tsx              # 72-month timeline playback controls
│   │   │   └── LocationInspectorPanel.tsx
│   │   ├── CorridorMap.tsx
│   │   ├── DataQualityTable.tsx
│   │   ├── HotspotTable.tsx
│   │   ├── KpiCards.tsx
│   │   ├── OpenFreeMapLayer.tsx
│   │   ├── ScenarioChart.tsx
│   │   ├── Shell.tsx
│   │   ├── SimBanner.tsx
│   │   └── TrendChart.tsx
│   ├── context/EnvironmentalContext.tsx
│   ├── data/mock/                                  # 7 stations, 6 segments, hotspots, trends, 203-train timetable
│   ├── lib/                                        # exposure.ts, diurnal.ts, formatters.ts, mapConfig.ts
│   ├── pages/                                      # 8 routed pages (Landing, Overview, Corridor, Journey, etc.)
│   ├── services/                                   # environmentalApiClient, mockRailairService, timetableService
│   ├── tests/                                      # 10 Vitest suites (113 tests)
│   └── types/
├── docker-compose.yml                              # PostgreSQL 16 + PostGIS 3.4 container definition
├── eslint.config.js
├── package.json
├── pytest.ini
├── tsconfig.json
└── vite.config.ts                                  # Vite dev server & /api reverse proxy
```

---

## 6. Technology Stack

### Frontend ([package.json](file:///c:/Users/pulak/Downloads/RailAirRepo/railair-intelligence/package.json))

- **Framework**: React `18.3.1`, React Router DOM `6.28.0`
- **Language**: TypeScript `5.6.3` (strict type checking)
- **Bundler & Tooling**: Vite `5.4.11`, ESLint `9.15.0`
- **Styling**: Tailwind CSS `3.4.16`, PostCSS `8.4.49`, Autoprefixer `10.4.20`
- **Mapping**: Leaflet `1.9.4`, React-Leaflet `4.2.1`, MapLibre GL `6.15.0`, `@maplibre/maplibre-gl-leaflet` `0.1.4`
- **Data Visualization & Icons**: Recharts `2.13.3`, Lucide React `0.469.0`
- **Testing**: Vitest `2.1.6`, `jsdom` `25.0.1`

### Backend ([requirements.txt](file:///c:/Users/pulak/Downloads/RailAirRepo/railair-intelligence/backend/requirements.txt))

- **Language & Framework**: Python `3.11`, FastAPI (`>=0.115.0,<0.163.0`)
- **ASGI Server**: Uvicorn (`[standard]`)
- **Validation & Settings**: Pydantic v2 (`>=2.8.0,<2.15.0`), `pydantic-settings`, `python-dotenv`
- **Database Driver**: `psycopg[binary,pool]` (`>=3.2.0,<3.4.0`, psycopg3 with `ConnectionPool` and automatic fallback)
- **Spatial Processing**: PostGIS `3.4` (`EPSG:4326`)
- **Testing**: Pytest (`>=8.0.0,<10.0.0`), Starlette `TestClient`, `httpx`

### Database & Infrastructure ([docker-compose.yml](file:///c:/Users/pulak/Downloads/RailAirRepo/railair-intelligence/docker-compose.yml))

- **Container**: Docker Compose (`postgis/postgis:16-3.4`)
- **Spatial Reference System**: WGS 84 (`EPSG:4326`)

---

## 7. Local Setup & Prerequisites

### Prerequisites

- **Node.js**: v18.0.0 or higher
- **Python**: v3.11.x (Recommended)
- **Docker & Docker Compose**: Optional — required only for persistent PostgreSQL + PostGIS mode
- **Git**: Installed and available in `PATH`

### Clone Repository

```powershell
git clone https://github.com/adyan10/railair-intelligence.git
cd railair-intelligence
```

### Backend Virtual Environment Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r backend/requirements.txt
```

### Frontend Dependencies Setup

```powershell
npm install
```

---

## 8. Environment Variables

Configuration is loaded by [config.py](file:///c:/Users/pulak/Downloads/RailAirRepo/railair-intelligence/backend/app/config.py) from `.env` in the working directory:

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | `postgresql://postgres:postgres@localhost:5432/railair_db` | PostgreSQL + PostGIS connection string |
| `HOST` | `127.0.0.1` | API server binding host |
| `PORT` | `8000` | API server port |
| `ENVIRONMENT` | `development` | Runtime environment (`development`, `production`, `test`) |
| `API_V1_STR` | `/api/v1` | Base prefix for API v1 routes |

*Note: If `DATABASE_URL` is set to `""` (empty) or PostgreSQL is unreachable, backend endpoints fall back automatically to the in-memory / file-backed engine. Setting `DATABASE_URL=""` when running without Docker skips the 3-second pool connection timeout.*

---

## 9. Database Setup, Migrations & Ingestion (Optional)

If you want PostgreSQL + PostGIS persistence (`data_provider: "postgres_postgis"`):

### Start PostGIS Container

```powershell
docker compose up -d
```

Verify the container is healthy:

```powershell
docker ps --filter "name=railair-postgis"
```

### Run SQL Migrations

Applies `001_initial_schema.sql` and `002_environmental_schema.sql` from `backend/app/db/migrations/`:

```powershell
.\.venv\Scripts\python.exe -m backend.app.db.migrator --apply
```

Check migration status:

```powershell
.\.venv\Scripts\python.exe -m backend.app.db.migrator --status
```

### Ingest Data

1. **Historical Monthly Gridded Data (`9,216` records, 2017–2022)**:

   ```powershell
   .\.venv\Scripts\python.exe -m backend.app.db.ingest_historical
   ```

2. **CPCB CAAQMS Ground Sensor Snapshot (`3,710` rows across `530` stations)**:

   ```powershell
   .\.venv\Scripts\python.exe -m backend.app.db.ingest_cpcb_ground
   ```

---

## 10. Running the Application & API Reference

Run **both** the backend and frontend in separate terminals from the repository root:

### Terminal 1 — Start FastAPI Backend

```powershell
.\.venv\Scripts\uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Interactive OpenAPI documentation is served at:

- **Swagger UI**: `http://127.0.0.1:8000/api/v1/docs`
- **ReDoc**: `http://127.0.0.1:8000/api/v1/redoc`

### Terminal 2 — Start Vite Frontend

```powershell
npm run dev
```

The UI launches at `http://localhost:5173/` and proxies `/api/*` requests to `http://localhost:8000` via [vite.config.ts](file:///c:/Users/pulak/Downloads/RailAirRepo/railair-intelligence/vite.config.ts).

### Verified API Endpoints

#### Core & Health

- `GET /` — Service metadata and simulation provenance notice
- `GET /api/v1/health` — Service health and PostgreSQL/PostGIS vs. standalone fallback status
- `GET /api/v1/stations` & `GET /api/v1/stations/{station_id}` — 7 canonical Meerut–Delhi stations (`MRT`–`NDLS`)
- `GET /api/v1/corridor` — `CORR-MRT-DEL` alignment, 6 segments, and baseline estimates

#### Environmental Spatial & Telemetry (`/api/v1/environmental/*`)

- `GET /api/v1/environmental/inventory` — Dataset registry & provenance metadata
- `GET /api/v1/environmental/periods?pollutant=PM2.5` — 72 monthly periods (`2017-01` to `2022-12`)
- `GET /api/v1/environmental/bounds` — Corridor bounding box & grid dimensions
- `GET /api/v1/environmental/grid?pollutant=PM2.5&year=2022&month=12` — 64-cell 10 km grid for map rendering
- `GET /api/v1/environmental/timeseries?grid_id=grid_28.67_77.24&pollutant=PM2.5` — 72-month time series for a grid cell or coordinates (`lat`, `lon`)
- `GET /api/v1/environmental/summary?pollutant=PM2.5&year=2022&month=12` — Regional descriptive summary
- `GET /api/v1/environmental/hotspots?pollutant=PM2.5&year=2022&month=12&limit=10` — Ranked regional hotspot grid cells
- `GET /api/v1/environmental/inspect?lat=28.6419&lon=77.2194&pollutant=PM2.5&year=2022&month=12` — Nearest grid cell inspection + time series
- `GET /api/v1/environmental/corridor-comparison?pollutant=PM2.5&year=2022&month=12` — Ambient grid comparison across the 7 canonical stations
- `GET /api/v1/environmental/ground-stations?corridor_only=true` — CPCB ground-sensor observations (`80` corridor stations / `530` national)
- `GET /api/v1/environmental/gridded/corridor`, `/meteorology`, `/observations`, `/variables`, `/coverage` — Additional gridded, Sentinel-5P/ERA5-Land meteorology, and unified query endpoints

#### Environmental AI Engine (`/api/v1/environmental/ai/*`)

- `GET /api/v1/environmental/ai/analysis?dataset_type=gridded_historical&pollutant=PM2.5` — Descriptive statistics, 4-season breakdown, 12-month climatology, and z-score anomalies
- `GET /api/v1/environmental/ai/forecast?pollutant=PM2.5&horizon_months=6` — 1-to-12 month forecasts, held-out 2022 MAE/RMSE evaluation, and ~95% prediction intervals
- `GET /api/v1/environmental/ai/advisory?pollutant=PM2.5&averaging_period=24_hour_mean` — Deterministic CPCB NAAQS (2009) health risk classification and averaging-period safeguards

---

## 11. Environmental Analysis Engine

The Environmental Analysis Engine ([environmental_analysis.py](file:///c:/Users/pulak/Downloads/RailAirRepo/railair-intelligence/backend/app/services/environmental_analysis.py)) computes deterministic statistics without arbitrary parameter fitting:

1. **Non-Parametric & Parametric Statistics**:
   - Sample Mean: $\bar{x} = \frac{1}{N}\sum_{i=1}^N x_i$
   - Sample Standard Deviation: $s = \sqrt{\frac{1}{N-1}\sum_{i=1}^N (x_i - \bar{x})^2}$
   - Median & Quartiles: Interquartile Range $\text{IQR} = Q_3 - Q_1$
   - **Strict Null Preservation**: Sensor dropouts and `NA` readings are preserved as `null` and excluded from denominators so missingness never biases means toward zero.

2. **Meteorological Season Categorization (India)**:
   - **Winter**: December, January, February
   - **Pre-Monsoon**: March, April, May
   - **Monsoon**: June, July, August, September
   - **Post-Monsoon**: October, November

3. **Climatological Anomaly Detection**:
   - Multi-year baseline mean $\mu_m$ and standard deviation $\sigma_m$ are computed for each calendar month $m \in [1, 12]$.
   - Standardized Anomaly: $Z_t = \frac{x_t - \mu_m}{\sigma_m}$.
   - Statistical anomalies are flagged without conflating climatological deviations with statutory air-quality emergencies.

---

## 12. Forecasting Methodology & Evaluation

To prevent data leakage, [environmental_forecasting.py](file:///c:/Users/pulak/Downloads/RailAirRepo/railair-intelligence/backend/app/services/environmental_forecasting.py) uses an out-of-sample chronological evaluation protocol:

1. **Chronological Train/Test Partition**:
   - **Training Set**: `2017-01` through `2021-12` (60 consecutive months).
   - **Held-Out Test Set**: `2022-01` through `2022-12` (12 consecutive months).
   - Random shuffling and k-fold cross-validation are avoided to prevent temporal leakage.

2. **Evaluated Models**:
   - **Seasonal-Naive Baseline (`s-naive`)**: $\hat{y}_{t+h} = y_{t+h-12}$.
   - **Climatological Multi-Year Monthly Mean**: $\hat{y}_{t+h} = \bar{y}_{m}$ computed over the training years.

3. **Held-Out Accuracy Metrics**:
   - **Mean Absolute Error (MAE)**: $\text{MAE} = \frac{1}{n}\sum_{i=1}^n |y_i - \hat{y}_i|$
   - **Root Mean Squared Error (RMSE)**: $\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^n (y_i - \hat{y}_i)^2}$
   - Selects the lower-RMSE model on the held-out 2022 test year.

4. **Prediction Intervals & Constraints**:
   - Prediction intervals use $\hat{y} \pm 1.96 \cdot \text{RMSE}_{\text{test}}$ (with physical lower clipping at $0.0\ \mu\text{g/m}^3$).
   - Single-timestamp CPCB ground snapshots are explicitly rejected for time-series forecasting.

---

## 13. Public Advisory Methodology & Averaging-Period Safeguards

### Regulatory Foundation

Advisories in [risk_advisory.py](file:///c:/Users/pulak/Downloads/RailAirRepo/railair-intelligence/backend/app/services/risk_advisory.py) are evaluated deterministically against **CPCB National Ambient Air Quality Standards (NAAQS 2009)** and National AQI concentration breakpoints:

| Pollutant | CPCB 24-Hour Standard | CPCB Annual Standard | CPCB 1-Hour Standard | Unit |
| :--- | :---: | :---: | :---: | :--- |
| **PM2.5** | 60 | 40 | *None* | $\mu\text{g/m}^3$ |
| **PM10** | 100 | 60 | *None* | $\mu\text{g/m}^3$ |
| **NO2** | 80 | 40 | *None* | $\mu\text{g/m}^3$ |
| **SO2** | 80 | 50 | *None* | $\mu\text{g/m}^3$ |
| **CO** | *None* | *None* | 4.0 *(8-hr: 2.0)* | $\text{mg/m}^3$ |
| **OZONE** | *None* | *None* | 180 *(8-hr: 100)* | $\mu\text{g/m}^3$ |
| **NH3** | 400 | 100 | *None* | $\mu\text{g/m}^3$ |

### Averaging-Period Compatibility Safeguards

1. **Dynamic Data Sourcing**:
   - `24_hour_mean` & `1_hour_snapshot`: Query the CPCB statutory ground snapshot (`2026-10-24T21:30:00Z`), automatically flagging `is_instantaneous_snapshot=True` when no explicit 24-hour average is supplied.
   - `monthly_mean`: Switches dynamically to the validated monthly gridded dataset (`2017–2022`).
2. **Compatibility Guards**:
   - Instantaneous snapshots are never misrepresented as verified 24-hour NAAQS exceedances (`exceedance_status="unverified_averaging_period"`, `risk_level="insufficient_data"`).
   - Monthly gridded means return `"Modelled Monthly Mean"` with `exceedance_status="unverified_averaging_period"`, since CPCB NAAQS defines no statutory monthly threshold.
   - CPCB 1-hour thresholds are applied only to pollutants that define them (`CO` and `OZONE`).
3. **Deterministic Confidence Representation**:
   - Rule-based threshold checks report `confidence_level="not_estimated"` rather than a hardcoded statistical confidence badge.

---

## 14. Data Sources, Provenance & Limitations

1. **Gridded Historical Dataset (`zenodo_gridded_pm_v2` / `zeonodo-data2`)**:
   - **Coverage**: `72` monthly periods (`2017-01` to `2022-12`) over an `8×8` (`64`-cell) `0.1°` (~10 km) corridor grid (`28.45°N–29.2°N, 77.1°E–77.9°E`; `9,216` records total).
   - **Classification**: `modelled` gridded surface estimates.
2. **CPCB Ground Monitoring Snapshot (`cpcb_snapshot_2026`)**:
   - **Coverage**: `530` unique CAAQMS stations across India (`3,710` rows, `276` preserved as `null`), including `80` stations (`560` readings) in the Meerut–Ghaziabad–Delhi corridor bounding box (`28.45°N–29.25°N, 77.05°E–77.95°E`).
   - **Timestamp**: Fixed snapshot at `2026-10-24T21:30:00Z`.
   - **Classification**: `measured` ground telemetry (not a live streaming feed).
3. **Historical Railway Timetable (`corridorTimetable.json`)**:
   - **Coverage**: `203` trains serving the 7 Meerut–Ghaziabad–Delhi stations from `2017-12-22` and `2015-08-03` timetable snapshots.
4. **Non-Clinical Disclaimer**:
   - Advisories provide population-level environmental awareness only and do not constitute clinical diagnoses or medical advice. Journey exposure outputs (`µg·h/m³`) are concentration-time proxies, not measured inhaled doses.

---

## 15. Test Commands & Validation Workflow

### Backend Tests (Pytest)

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

*Expected: `120` collected — all `120` pass when PostgreSQL/PostGIS is running (`96` non-DB tests pass in standalone mode without Docker).*

### Frontend Tests (Vitest)

```powershell
npm test
```

*Expected: `10` test files, `113` tests passed.*

### Static Analysis (ESLint)

```powershell
npm run lint
```

*Expected: `0` errors, `0` warnings.*

### Production Build Verification

```powershell
npm run build
```

*Expected: Clean TypeScript check (`tsc`) and Vite production bundle in `dist/`.*

### Git Whitespace Check

```powershell
git diff --check
```

---

## 16. Known Limitations & Future Work

1. **Continuous Telemetry Pipeline**: The CPCB ground dataset is a fixed timestamped snapshot (`2026-10-24T21:30:00Z`) rather than a live streaming feed.
2. **Spatial Resolution**: The historical gridded dataset operates at `0.1°` (~10 km) grid resolution rather than hyper-local track-side dispersion.
3. **Coach Infiltration & Dose Modeling**: Journey calculations currently model a segment concentration-time proxy (`µg·h/m³`) across historical timetable durations rather than coach-specific HVAC/open-window infiltration ratios or physiological breathing rates.
