# Operations & Observability

## Deploy

**Docker Compose** (`docker-compose.yml`) runs four services: `postgres` (14-alpine), `redis` (7-alpine), `backend`, `frontend`. Volumes: `postgres_data`, `redis_data`, `backend_uploads`.

Two optional profiles add the self-hosted receipt maps:

| Profile | Services | Volume |
|---|---|---|
| `maps` | `map-assets`, `map-tiles-init` (Planetiler builds vector tiles from `MAP_PBF_URL`), `tileserver` (tileserver-gl) | `map_data` |
| `geocoder` | `nominatim` | `nominatim_data` |

The backend proxies both (`TILESERVER_URL`, `GEOCODER_URL`), so neither needs a public port.

**Prebuilt images.** CD publishes `ghcr.io/symonbaikov/lumio-backend` and `ghcr.io/symonbaikov/lumio-frontend` for every release; `LUMIO_IMAGE_TAG` in `.env` pins one (default `latest`).

```bash
npm run setup:env            # env files with generated secrets
docker compose pull
docker compose up -d
docker compose --profile maps --profile geocoder up -d   # with receipt maps
docker compose ps
docker compose logs -f
docker compose down
```

| File | Purpose |
|---|---|
| `docker-compose.yml` | Production |
| `docker-compose.dev.yml` | Dev overrides — source bind mounts, hot reload, named `node_modules` / `.next` volumes |

CD builds, scans, signs and publishes the images and stops there — where an instance runs is up to its operator. There is no bundled hosting target.

## Required production env

Validated at boot by `backend/src/config/env.schema.ts` — the backend **refuses to start** without them when `NODE_ENV=production`:

`DATABASE_URL`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `INTEGRATIONS_ENCRYPTION_KEY`

`main.ts` additionally refuses to start in production without `FRONTEND_URL` or `CORS_ORIGINS` (the CORS allowlist). The frontend needs `NEXT_PUBLIC_API_URL`.

`INTEGRATIONS_ENCRYPTION_KEY` decrypts stored integration secrets: losing it or rotating it carelessly makes every saved integration credential unreadable. Back it up with the same care as the database.

Worth knowing:

| Variable | Default | Notes |
|---|---|---|
| `CORS_ORIGINS` | `FRONTEND_URL` | Comma-separated credentialed origins |
| `AUTH_COOKIE_SAMESITE` | `lax` | `none` when frontend and API are on different registrable domains (forces `Secure`, HTTPS only) |
| `AUTH_COOKIE_DOMAIN` | unset | Share cookies across subdomains |
| `METRICS_AUTH_TOKEN` | unset | Required to read `/api/v1/metrics` in production |
| `RUN_MIGRATIONS` | `true` in Compose | Run migrations on startup |
| `STATEMENT_PARSING_CONCURRENCY` | `5` | Parsing jobs per backend worker |
| `PDF_PARSE_TIMEOUT_MS` | `60000` | pdfplumber timeout |
| `WEB_PUSH_VAPID_PUBLIC_KEY` / `WEB_PUSH_VAPID_PRIVATE_KEY` | unset | Web push (`npx web-push generate-vapid-keys`); without them push is reported unavailable |

Swagger (`/api/docs`) is not served when `NODE_ENV=production`.

## Health

| Endpoint | Use |
|---|---|
| `GET /api/v1/health` | Liveness |
| `GET /api/v1/health/ready` | Readiness — includes the DB check; 503 when it fails |
| `GET /api/v1/metrics` | Prometheus scrape target |

`health/ready` returns `{"status":"ok","checks":{"db":"ok"}}`. Point the orchestrator's readiness probe at it, not at `/health` — a live process with a dead database should not receive traffic.

## Metrics

`/api/v1/metrics` serves Prometheus text format (`prom-client`): HTTP metrics from `HttpMetricsInterceptor`, cache and DB pool collectors. It answers only to `Authorization: Bearer $METRICS_AUTH_TOKEN` once that is set, and **refuses every request in production while it is not**.

Lumio ships no Prometheus / Grafana stack — which collector, dashboards and alerting you run is a self-hosting decision. Worth alerting on: 5xx rate above 1%, p99 latency, DB pool saturation, event-loop lag, heap size, a growing `statement-parsing` queue.

## Logging & tracing

Structured JSON via `AppLogger`. `requestContextMiddleware` reuses an incoming `x-request-id` / `x-correlation-id` or mints one, plus a trace id, holds them in AsyncLocalStorage and stamps them on every log line, every error response body, and the `x-request-id` / `x-trace-id` response headers.

Debugging a user report: take the `requestId` from their error payload and grep the logs — it ties the failure to the exact request.

**Not everything is in the HTTP log.** Requests rejected by a guard (401/403) never reach the logging interceptor, so the absence of a request in the logs proves nothing.

**Never log** passwords, tokens, API keys, integration credentials, or full PII. `HttpExceptionFilter` logs unhandled exceptions with URL and method, not bodies — keep it that way.

Levels: `error`, `warn`, `info`, `debug`, `verbose`. `error` means someone should look; anything routine is `info`. TypeORM SQL logging is off unless `DB_QUERY_LOGGING=true`.

## Backups

Two layers:

- **In-app backups** (`backups` module): per workspace, a daily time and time zone; archives are AES-256-GCM encrypted with a password-wrapped data key, kept locally or on an S3-compatible destination, and can be downloaded, previewed before import, and restored. Configured in the UI.
- **Database dumps** for the operator:

```bash
make db-backup                    # dump to .sql
make db-restore file=backup.sql
```

Back up before any data-modifying migration. `backend_uploads` holds statement and receipt files — a database-only backup restores the rows and loses the source documents.

## Maintenance scripts

```bash
npm --prefix backend run storage:verify          # find orphaned files
npm --prefix backend run storage:repair          # remove them
npm --prefix backend run cleanup:gmail-receipts  # prune old Gmail receipt jobs
npm --prefix backend run cleanup:misdated-rates  # drop exchange rates saved under a past date (--dry-run first; restart after)
```

Run `storage:verify` before `storage:repair` and read the output — repair deletes.

## CI/CD

GitHub Actions workflows: `ci`, `cd`, `codeql`, `dependency-review`, `scorecard`, `release-please`, `changelog`, `makefile`, `docs` (deploys the Docusaurus site).

`ci.yml` jobs: sensitive-changes, policy-as-code (Conftest), shellcheck, hadolint, trivy-config, lint, typecheck, tests, sonarcloud, build, dependency-scan, secrets-scan, docker.

`cd.yml` on version tags: build and push to GHCR, SLSA provenance attestation, Trivy image scan, SPDX SBOM (anchore) with an SBOM attestation, cosign signature.

Pipeline docs in `docs/CI/`; CVE allowlists, dependency follow-ups and the secret rotation checklist in `docs/security/`.

Release notes come from Conventional Commits via release-please — a sloppy commit subject becomes a sloppy public changelog entry.

## Security posture

Full policy in `SECURITY.md`. Report vulnerabilities through [GitHub Security Advisories](https://github.com/symonbaikov/lumio/security/advisories/new), never a public issue.

Browsers authenticate with HttpOnly cookies plus double-submit CSRF; the only auth-adjacent value in `localStorage` is the current workspace id. User-supplied URLs go through the egress guard ([Integrations & Webhooks](Integrations-and-Webhooks)).
