# Architecture

## How it fits in DataGEMS

The real-time profiler is one of the WP2 dataset-profiling services. It depends
on the **structured profiler** having onboarded the dataset first, and it feeds
the **model** that search, exploration and downstream analytics read.

```
                 (onboarding, once)
Structured Profiler ──► DMM/MoMa: Column nodes + dg:DatabaseConnection
                                   │
                 (daily, per dataset id)
Airflow ──POST /profile {dataset_id}──► Real-Time Profiler
                                   │   1. read structure + DB connection (DMM, read-only)
                                   │   2. read sliding window from the source DB
                                   │   3. compute per-column statistics
          ◄──{momaUpdates, momaCreates}──┘
Airflow applies the operations to DMM/MoMa (it holds write access; the profiler does not)
```

- **MoMa dataset graph (WP5):** the `dg:ColumnStatistics` nodes the service
  maintains on streaming datasets.
- **Search / exploration (WP3):** up-to-date distributions for live datasets.
- **Anomaly detection and other analytics (WP2):** read the current statistics
  instead of re-reading the raw stream.

## Pipeline

A single `run_profile(dataset_id)` function owns the logic; the HTTP service
(`app.py`) and the legacy Airflow DAG call it, so both behave identically.

1. **Retrieve structure (read-only).** The dataset subgraph is read from DMM:
   the dataset's column nodes and its `dg:DatabaseConnection`
   (`contentUrl = postgresql://host:port/db`).
2. **Resolve source and window.** The database connection is built from the
   connection node's `contentUrl`; **credentials come from the environment
   (Vault), never from the graph.** A sliding window (default 7 days) of the
   stream is read, anchored on the stream's own observation timestamps so the
   window is well-defined regardless of ingestion lag.
3. **Compute statistics.** Per column, the service picks the statistics that fit
   the column's type (numeric / boolean / datetime / text). Column types come
   from the model's declared types, with an optional per-request mapping
   override.
4. **Return model operations.** The service does **not** write to DMM. It
   returns `momaUpdates` / `momaCreates`; each record becomes a
   `dg:ColumnStatistics` node linked from its column by a `statistics` edge.
   `scopeType` / `scopeId` / `windowStart` distinguish the interval records and
   let a re-run update them in place.

## Dataset shapes and scopes

- **Single table with a station column** (e.g. NOA `ds_weather_stream`):
  statistics at **global** scope (whole stream) and **per-station** scope.
- **One table per station** (e.g. EMY/HNMS `ds_emy_stream`, 76 `station_<id>`
  tables): **per-station** statistics attached to each record set's own column
  nodes. No artificial global across geographically spread stations.

## Security and operations

- Deployed on dev and prod Kubernetes (namespace `upcite`) as a single
  containerized FastAPI service.
- Calls to `POST /profile` carry an AAI (Keycloak) token for the Airflow service
  client and are authorized by role (`dg_admin` / `dg_dataset-curator` /
  `dg_system`); the token is validated for signature, issuer, expiry and
  audience.
- Secrets (AAI client secret, source-DB credentials) come from Vault.
