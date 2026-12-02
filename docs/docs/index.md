# Real-Time Dataset Profiler (streaming interval profiler)

The **Real-Time Dataset Profiler** keeps distribution statistics of continuously
updated relational data streams up to date inside the DataGEMS data model. For a
streaming dataset it computes windowed, per-column statistics (ranges,
percentiles, missing-value rates, …) over a sliding window and refreshes them on
a schedule, so search, exploration and downstream analytics over live datasets
reflect recent data rather than a one-off profile.

- **Repository:** <https://github.com/datagems-eosc/streaming_interval_profiler>
- **Component type:** standalone FastAPI service on Kubernetes (namespace `upcite`)
- **Invoked by:** the platform's Airflow, as a scheduled (daily) step
- **Writes to the model:** no — it returns MoMa operations for Airflow to apply

## What it does

A run is driven by a single **dataset id**. Given that id, the service:

1. reads the dataset's column structure and source-DB connection from the model
   (DMM/MoMa, read-only) — registered by the structured profiler at onboarding;
2. reads a sliding window of the live stream from that database;
3. computes per-column statistics, choosing the statistics that fit each
   column's type;
4. returns the result as `momaUpdates` / `momaCreates` (`dg:ColumnStatistics`
   nodes linked from each column by a `statistics` edge) for Airflow to apply.
   Re-runs update the existing statistics nodes in place.

## Supported dataset shapes

| Shape | Example | How it is profiled |
|---|---|---|
| Single table with a station column | NOA weather stream (`ds_weather_stream`) | Interval statistics at **global** and **per-station** scope |
| One table per station (record sets) | EMY/HNMS weather stations (`ds_emy_stream`) | **Per-station**, type-aware statistics on each record set's columns |

The same `POST /profile` call works for both — the service routes by the
dataset's structure in the model.

## Type-aware statistics

| Column family | Statistics |
|---|---|
| numeric | mean, variance, standard deviation, median, range, p05/p95, min/max, missing rate |
| boolean | true/false counts, mean, unique count |
| datetime | min/max, unique count |
| text | unique count, top values, min/max length |

See [Architecture](architecture.md) for how the service fits into DataGEMS, and
[API / Interfaces](api.md) for the endpoints.
