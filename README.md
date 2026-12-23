<div align="center">

# ⚽ FC 26 Live Match Analytics

**End-to-End Real-Time Football Telemetry & Spatial Match Intelligence Built on a Dockerized Lambda Architecture**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-7.5-231F20?style=flat-square&logo=apachekafka&logoColor=white)](https://kafka.apache.org/)
[![PySpark](https://img.shields.io/badge/PySpark-3.5.0-E25A1C?style=flat-square&logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Apache Cassandra](https://img.shields.io/badge/Apache%20Cassandra-4.1-1287B1?style=flat-square&logo=apachecassandra&logoColor=white)](https://cassandra.apache.org/)
[![ClickHouse](https://img.shields.io/badge/ClickHouse-23.8-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)](https://clickhouse.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Live%20UI-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)

<br />

<img src="docs/assets/fc26-analytics-showcase-16x9.png" alt="FC26 Analytics — Real-Time Football Telemetry & Spatial Analytics Showcase" width="100%" />

</div>

---

## 📌 Overview

**FC 26 Live Match Analytics** is a distributed Big Data engineering project developed under the **NTI — Huawei Egyptian Talents Academy (HCIP-Big Data Developer V2.0)** track. It combines a real-time **Speed Layer** with a columnar **Batch Layer** in a cohesive **Lambda Architecture** to ingest, process, join, and visualize live 11v11 football match telemetry alongside historical Wyscout benchmarks.

Every live match session runs real player rosters queried from ClickHouse, streams X/Y pitch events through **Apache Kafka**, computes continuous stateful sliding-window possession aggregations in **PySpark Structured Streaming**, persists high-frequency telemetry to **Apache Cassandra**, and joins speed-layer streams with batch-layer dimensions inside an interactive **Streamlit + `mplsoccer`** dashboard.

### Key Capabilities & Verified Dataset Scale

- **Real-Time 11v11 Spatial Telemetry (`simulator.py`):** Possession-phase state machine simulating mirrored 4-3-3 formations across **142 real clubs** and **3,603 players** using a 3-tier roster lookup (`players.currentTeamId` → `wyscout_events` fact fallback → global roster fallback), streaming `pass`, `shot`, and `interception` payloads to Kafka (`fc26_live_events`) every 0.5s with live hot-reload support.
- **Dual-Stream Stateful Processing (`streaming_pipeline.py`):** PySpark Structured Streaming consumes Kafka concurrently into two sinks — raw spatial event persistence (`fc26.live_events`) and **60-second sliding windows (10-second slide, 10-second watermark)** computing real-time team possession counts (`fc26.live_team_stats`).
- **Columnar Historical Batch Warehouse (`batch_ingestion.py`, `ingest_dimensions.py`):** ClickHouse `MergeTree` tables storing **3,250,915 real Wyscout events** across **1,941 historical matches** and **7 competitions** (Premier League, La Liga, Serie A, Bundesliga, Ligue 1, FIFA World Cup, UEFA Euro), establishing an exact global historical benchmark of **1,674 events/match** (plus **2,462,726** SPADL actions in `wyscout_data/actions.csv` tracked via Git LFS).
- **Interactive Lambda Serving Dashboard (`app.py`):** Dark-glassmorphism Streamlit UI executing a live **Lambda Join** (Cassandra speed-layer IDs enriched with ClickHouse team/player dimensions), rendering a **22-Player Live Radar**, **Last-100-Events Action Pitch Map**, dynamic possession bar, one-click match hot-swapping with session ID isolation, and live-vs-historical KPIs.

---

## 📸 Screenshots & Visual Analytics Gallery

### 1. Live Match Analytics Dashboard Overview
Real-time view featuring the sidebar Match Configuration panel, active matchup banner (`Manchester City FC vs Liverpool FC`), sliding-window possession bar, 11v11 **22-Player Live Radar**, and striped-pitch **Action Pitch Map**.

![FC 26 Live Match Analytics Dashboard Overview](docs/screenshots/dashboard-overview.png)

### 2. Interactive Matchup Hot-Reload & Session Isolation
Selecting any two of the 142 Wyscout clubs and clicking **Deploy Match Setup** generates a fresh `match_session_id`, truncates stale Cassandra speed-layer state, and hot-reloads the Kafka simulator seamlessly (`FC Barcelona vs Real Madrid Club de Fútbol`).

![Interactive Matchup Hot-Reload](docs/screenshots/dashboard-matchup-hot-reload.png)

### 3. Widescreen Tactical Pitch Arena
Full-width view of the synchronized `mplsoccer` Wyscout pitch visualizations: last-known positions for all 22 active players on the dark radar (left) paired with the last 100 categorized events (`Pass`, `Shot`, `Interception`) on the action pitch map (right).

![Widescreen Live Match Arena](docs/screenshots/dashboard-widescreen-arena.png)

### 4. Lambda Serving Layer — Speed Stream vs. Batch OLAP Baselines
Side-by-side comparison of the live Kafka → PySpark → Cassandra telemetry stream (with Lambda-joined team and player names) against ClickHouse historical OLAP baselines (**1,674** average events per match across 1,941 matches).

![Lambda Speed Layer vs Batch Layer Comparison](docs/screenshots/dashboard-lambda-layers.png)

### 5. ClickHouse Batch Layer — Competition Benchmarks & Event Taxonomy
Aggregated directly from the 7 ingested `wyscout_data/events_*.csv` competition datasets (`3,250,915` events, `1,941` matches), comparing per-match telemetry intensity across leagues against the **1,674 ev/match** warehouse baseline alongside full event-type composition (`51.2%` Passes, `27.0%` Duels, `1.3%` Shots).

![ClickHouse Batch Layer OLAP Historical Baselines](docs/screenshots/batch-layer-olap-benchmarks.png)

### 6. Wyscout Spatial Pitch Telemetry (Historical Heatmaps)
Authoritative pitch coordinate distributions (`0–100` Wyscout coordinate system) computed across all **1,665,338 historical passes** and **43,071 shots**, revealing midfield/flank buildup corridors and **60.5%** penalty-box shot concentration (`26,062` inside-box attempts).

![Wyscout Spatial Pitch Analytics Heatmaps](docs/screenshots/wyscout-spatial-pitch-analytics.png)

---

## 🏗️ Architecture & Data Pipeline

```mermaid
flowchart LR
    subgraph Batch["Batch Layer (Historical Wyscout OLAP)"]
        CSV["Wyscout CSV Datasets\n(3.25M Events · 1,941 Matches\n142 Teams · 3,603 Players)"]
        ETL["batch_ingestion.py\ningest_dimensions.py"]
        CH[("ClickHouse 23.8\nfc26_analytics\nMergeTree Tables\nPort 8123 / 9000")]
        CSV --> ETL --> CH
    end

    subgraph Speed["Speed Layer (Real-Time Streaming)"]
        SIM["simulator.py\n11v11 4-3-3 State Machine\n0.5s Event Cadence"]
        KAFKA["Apache Kafka 7.5\nTopic: fc26_live_events\nPort 9092 / 29092"]
        SPARK["PySpark 3.5 Structured Streaming\nstreaming_pipeline.py\nRaw Stream + 60s/10s Window"]
        CASS[("Apache Cassandra 4.1\nKeyspace: fc26\nlive_events & live_team_stats\nPort 9042")]
        SIM --> KAFKA --> SPARK --> CASS
    end

    subgraph Serving["Serving & Visualization Layer"]
        UI["Streamlit Dashboard\napp.py + mplsoccer\nLive Lambda Join"]
        CFG["match_config.json\nHot-Reload Session Config"]
        UI -->|Deploy Match Setup| CFG
        CFG -.->|Hot-Reload Trigger| SIM
    end

    CH -->|Roster Lookup| SIM
    CH -->|Dimensions & OLAP Baselines| UI
    CASS -->|Live Events & Possession| UI
```

### Distributed Stack & Service Matrix

| Layer | Component | Image / Library | Endpoint / Resource | Primary File(s) |
| :--- | :--- | :--- | :--- | :--- |
| **Coordination** | Apache Zookeeper | `confluentinc/cp-zookeeper:7.5.0` | `localhost:2181` | `docker-compose.yml` |
| **Message Broker** | Apache Kafka | `confluentinc/cp-kafka:7.5.0` | `localhost:29092` (`fc26_live_events`) | `docker-compose.yml`, `simulator.py` |
| **Stream Engine** | Apache Spark (PySpark) | `bitnamilegacy/spark:3.5.0` | Kafka + Cassandra Connectors | `streaming_pipeline.py` |
| **Speed Storage** | Apache Cassandra | `cassandra:4.1` | `127.0.0.1:9042` (`fc26` keyspace) | `setup_cassandra.py`, `streaming_pipeline.py` |
| **Batch OLAP** | ClickHouse Server | `clickhouse/clickhouse-server:23.8` | `localhost:8123` (`fc26_analytics`) | `batch_ingestion.py`, `ingest_dimensions.py` |
| **Serving UI** | Streamlit + `mplsoccer` | `streamlit`, `mplsoccer`, `pandas` | `http://localhost:8501` | `app.py` |

### Data Schemas

- **ClickHouse (`fc26_analytics` — Batch Layer):**
  - `wyscout_events` (`MergeTree`, `ORDER BY (match_id, event_name, player_id)`): Historical event log across 7 competitions.
  - `players` (`MergeTree`, `ORDER BY player_id`): Player metadata and `currentTeamId` club links.
  - `teams` (`MergeTree`, `ORDER BY team_id`): Club/national team official names, cities, and types.
  - `matches` (`MergeTree`, `ORDER BY match_id`): Match fixtures, competition/season IDs, and gameweeks.
- **Cassandra (`fc26` — Speed Layer):**
  - `live_events` (`PRIMARY KEY (match_id, timestamp)`): High-velocity event stream (`team`, `player_id`, `event_type`, `x_coord`, `y_coord`).
  - `live_team_stats` (`PRIMARY KEY (match_id, team)`): Sliding-window (`60s` window / `10s` slide) event aggregates powering the live possession bar.

---

## 🚀 Getting Started (Local Setup)

### Prerequisites

- **Docker Desktop** installed and running (with at least 4 GB RAM allocated for Kafka, Spark, Cassandra, and ClickHouse).
- **Python 3.9+** (`pip` / virtual environment recommended).
- **Git LFS** (optional, required only if pulling the 281 MB `wyscout_data/actions.csv` file).

### Step 1: Clone the Repository & Install Python Dependencies

```bash
git clone https://github.com/KareemMas3ud/fc26-analytics.git
cd fc26-analytics

python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

### Step 2: Start the Distributed Docker Infrastructure

Launch Zookeeper, Kafka, Cassandra, ClickHouse, and Spark containers:

```bash
docker-compose up -d
```

Wait ~30–60 seconds for Cassandra (`9042`) and ClickHouse (`8123`) to finish initialization before running the schema setup scripts.

### Step 3: Initialize the Speed Layer Schema (Cassandra)

Create the `fc26` keyspace and the `live_events` and `live_team_stats` tables:

```bash
python setup_cassandra.py
```

### Step 4: Populate the Batch Layer Warehouse (ClickHouse)

> **Note:** Update `DATA_DIR` in `ingest_dimensions.py` and `batch_ingestion.py` if you cloned the repository to a path other than `C:\Users\Administrator\fc26-analytics`.

Load the dimension tables (`players`, `teams`, `matches`) and chunk-ingest the 7 Wyscout historical event files (`events_*.csv`, 100,000 rows per chunk):

```bash
python ingest_dimensions.py
python batch_ingestion.py
```

### Step 5: Start the PySpark Structured Streaming Job

Restart the Spark container so it attaches cleanly to the live Kafka topic and initialized Cassandra keyspace:

```bash
docker restart fc26_spark
```

### Step 6: Launch the Telemetry Simulator

In a terminal with your virtual environment activated, start the live match event producer:

```bash
python simulator.py
```

### Step 7: Launch the Streamlit Analytics Dashboard

In a second terminal, launch the interactive UI:

```bash
python -m streamlit run app.py
```

Open **`http://localhost:8501`**, choose any **Home Team** and **Away Team** in the sidebar, and click **Deploy Match Setup** to trigger a live simulation session.

---

## 📁 Project Structure

```text
fc26-analytics/
├── app.py                     # Streamlit Lambda-join dashboard & mplsoccer pitch maps
├── simulator.py               # 11v11 4-3-3 match telemetry state machine -> Kafka producer
├── streaming_pipeline.py      # PySpark Structured Streaming (raw events + 60s sliding windows)
├── setup_cassandra.py         # Cassandra keyspace (fc26) & speed-layer table DDL
├── ingest_dimensions.py       # ClickHouse dimension ETL (players, teams, matches)
├── batch_ingestion.py         # ClickHouse chunked batch ETL (3.25M Wyscout events)
├── docker-compose.yml         # 5-service cluster (Zookeeper, Kafka, Spark, Cassandra, ClickHouse)
├── requirements.txt           # Python runtime dependencies
├── .gitattributes             # Git LFS tracking for wyscout_data/actions.csv
├── .gitignore                 # Excludes runtime config, caches, venvs, and 2.2GB features.csv
├── wyscout_data/              # Wyscout historical football datasets (events, matches, players, teams)
└── docs/
    ├── assets/
    │   └── fc26-analytics-showcase-16x9.png     # 1920×1080 portfolio & social showcase cover
    └── screenshots/
        ├── dashboard-overview.png               # Live dashboard overview (1440×900 @2x)
        ├── dashboard-matchup-hot-reload.png     # Interactive team swap & session reload
        ├── dashboard-widescreen-arena.png       # Full-width 22-player radar & action pitch map
        ├── dashboard-lambda-layers.png          # Speed layer feed vs. Batch OLAP KPIs
        ├── batch-layer-olap-benchmarks.png      # 300 DPI ClickHouse competition benchmarks
        └── wyscout-spatial-pitch-analytics.png  # 300 DPI Wyscout pass & shot pitch heatmaps
```

---

## 👥 Credits & Acknowledgements

- **Academy:** NTI — Huawei Egyptian Talents Academy
- **Track:** Huawei Big Data Associate (`HCIP-Big Data Developer V2.0`)
- **Instructor:** Eng. Ahmed Saeed Farg

**Development Team:**
- **Kareem Mas3ud** — Team Leader
- **Omar Hisham** — Team Member
- **Mohamed Gamal** — Team Member
