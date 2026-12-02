# Error Codes

Every 4XX/5XX response is returned in the common DataGEMS error format
(datagems-eosc/dg-feature-tracking#9):

```json
{
  "source": "streaming_interval_profiler",
  "code": "DATASET_NOT_PROFILABLE",
  "visibility": "user",
  "message": "The dataset does not exist or cannot be profiled by this component.",
  "context": { },
  "causes": [ ],
  "correlationId": "7b0c…"
}
```

- **`source`** — this component (`streaming_interval_profiler`).
- **`code`** — stable, unique within the service (table below).
- **`visibility`** — `user` for messages meant to be shown to end users as-is;
  `system` for everything else.
- **`message`** — safe, human-readable; never contains internal detail.
- **`context`** — optional extra detail (e.g. `errors` for validation).
- **`causes`** — when an upstream service failed, its status is forwarded here so
  the initial cause reaches the top.
- **`correlationId`** — ties the response to the logs. Taken from the request's
  `X-Correlation-Id` / `correlationId` / `X-Request-Id` header if present, else
  generated, and echoed in the `X-Correlation-Id` response header.

Internal information (stack traces, raw exception text, hosts/URLs, credentials,
SQL, file paths) is **never** put in the body — it is logged under the
`correlationId`.

## Codes

| HTTP | code | visibility | Meaning | What the caller can do |
|---|---|---|---|---|
| 400 | `BAD_REQUEST` | system | The request could not be processed (e.g. missing `dataset_id`, or required config absent). | Check the request body and service configuration. |
| 401 | `UNAUTHENTICATED` | system | No valid access token. | Send a valid Bearer token. |
| 403 | `FORBIDDEN` | user | The token lacks a required role. | Use an identity with `dg_admin` / `dg_dataset-curator` / `dg_system`. |
| 404 | `NOT_FOUND` | system | Unknown route. | Check the URL. |
| 422 | `REQUEST_VALIDATION_ERROR` | system | The request body failed validation; `context.errors` lists the fields. | Fix the named fields. |
| 422 | `DATASET_NOT_PROFILABLE` | user | The dataset does not exist or cannot be profiled by this component. | Check the dataset id; ensure it is onboarded with the expected structure. |
| 502 | `UPSTREAM_DMM_ERROR` | system | The data model service (DMM) returned an error; its status is in `causes`. | Retry later; check DMM health. |
| 500 | `INTERNAL_ERROR` | system | An unexpected error. | Retry; report the `correlationId`. |
| 503 | `SERVICE_UNAVAILABLE` | system | Required configuration is missing (readiness). | Check `MOMA_API_URL` and other configuration. |
