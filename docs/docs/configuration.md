# Configuration & Deployment

## Deployment

The service is built as a container image
`ghcr.io/datagems-eosc/streaming_interval_profiler` when a `v*` tag is pushed,
and runs on the DataGEMS dev and prod Kubernetes clusters (namespace `upcite`)
as a single FastAPI deployment. The platform's Airflow calls `POST /profile` on
a schedule. Secrets come from Vault; calls carry a Keycloak (AAI) token for the
Airflow service client.

## Configuration

All configuration is through environment variables. The source-DB host, port,
database and table are **not** configured here — they are read from the dataset's
`dg:DatabaseConnection` in the model at runtime. Only credentials are supplied
by the environment.

| Variable | Required | Purpose |
|---|---|---|
| `MOMA_API_URL` | yes | Base URL of the Data Model Management (DMM) API. |
| `AAI_TOKEN_URL` | for AAI | Keycloak token endpoint (client-credentials grant). |
| `AAI_ISSUER_URL` | for AAI | AAI realm issuer, used to validate inbound tokens. |
| `AAI_CLIENT_ID` | for AAI | Client id; also the expected audience of inbound tokens. |
| `AAI_CLIENT_SECRET` | for AAI | Client secret (from Vault). |
| `AAI_SCOPE` | no | Scope requested for the service token (default `datagems`). |
| `MOMA_TOKEN` | fallback | Static bearer token, used only when AAI is not configured. |
| `PROFILE_REQUIRED_ROLES` | no | Roles accepted on `POST /profile` (default `dg_admin,dg_dataset-curator,dg_system`). |
| `POSTGRES_USER` | yes | Source-DB user (from Vault). |
| `POSTGRES_PASSWORD` | yes | Source-DB password (from Vault). |

## Authentication & authorization

- **Inbound:** `POST /profile` requires a Bearer token. The token is validated
  for signature (RS256/JWKS), issuer, expiry and audience (`AAI_CLIENT_ID`), and
  the caller must carry one of `PROFILE_REQUIRED_ROLES` in `realm_access.roles`.
- **Outbound:** the service authenticates to DMM with its own client-credentials
  token (requesting the `datagems` scope so the token carries the DMM audience).

## Health

- `GET /health/live` — process liveness, no dependencies.
- `GET /health/ready` — returns 503 until required configuration (e.g.
  `MOMA_API_URL`) is present.

## Scheduling

The service itself is stateless and synchronous. Scheduling (a daily run over a
sliding 7-day window) is owned by Airflow, which passes the dataset id.
