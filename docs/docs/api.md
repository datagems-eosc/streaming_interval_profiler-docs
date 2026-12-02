# API / Interfaces

The service exposes an HTTP API (FastAPI). OpenAPI/Swagger UI is available at
`/docs` and the schema at `/openapi.json`.

## Endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/health/live` | none | Liveness — the process is up. |
| GET | `/health/ready` | none | Readiness — required configuration is present. |
| POST | `/profile` | Bearer token (role) | Run a profiling job for one dataset id. |

## `POST /profile`

Triggers a synchronous profiling run and returns the computed statistics as
model operations for the caller (Airflow) to apply. The service does **not**
write to DMM.

Requires a Bearer token carrying one of the configured
`PROFILE_REQUIRED_ROLES` (`dg_admin`, `dg_dataset-curator`, `dg_system`).

### Request

```json
POST /profile
Authorization: Bearer <AAI token>
Content-Type: application/json

{
  "dataset_id": "<DMM dataset id>"
}
```

Optional per-dataset override (for multi-record-set datasets whose column types
are not declared in the model):

```json
{
  "dataset_id": "<DMM dataset id>",
  "mapping": {
    "timeColumn": "time",
    "columns": { "temp_dry": "sc:Float", "wind_dir": "sc:Integer" }
  }
}
```

`mapping.columns` may also be a plain list of column names. When `mapping` is
omitted, the measure columns and their types are taken from the model profile.

### Response (abridged)

```json
{
  "datasetId": "…",
  "recordsComputed": 84,
  "momaUpdates": [
    { "nodeId": "…", "properties": { "scopeType": "global", "mean": 16.78,
      "min": -0.9, "max": 28.2, "standardDeviation": 5.10, "percentile05": 5.4,
      "percentile95": 22.8, "rowCount": 12002, "windowStart": "…", "windowEnd": "…" } }
  ],
  "momaCreates": [
    { "nodes": [ { "labels": ["Statistics", "dg:ColumnStatistics"],
        "properties": { "type": "dg:ColumnStatistics", "scopeType": "station",
          "scopeId": "<station>", "columnName": "temp_out", "mean": 0.0 } } ],
      "edges": [ { "from": "<columnNodeId>", "to": "<statsNodeId>",
        "labels": ["statistics"] } ] }
  ]
}
```

For a multi-record-set (per-station) dataset the response also carries
`stationsProfiled` and `stationsFailed`.

### Statistics per column type

| Family | Fields |
|---|---|
| numeric | `mean`, `variance`, `standardDeviation`, `median`, `range`, `percentile05`, `percentile95`, `min`, `max`, `missingCount`, `missingPercentage`, `rowCount`, `uniqueCount` |
| boolean | `trueCount`, `falseCount`, `mean`, `uniqueCount` |
| datetime | `min`, `max`, `uniqueCount` |
| text | `uniqueCount`, `topValues`, `minLength`, `maxLength` |

Every record also carries `windowStart`, `windowEnd`, `scopeType`, `scopeId`,
`generatedAt`, `dataType` and `columnName`.

### Errors

All error responses use the common DataGEMS error format — see
[Error Codes](error-codes.md).
