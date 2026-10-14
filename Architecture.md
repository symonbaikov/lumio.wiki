# Architecture

## Shape

```
Browser ──REST /api/v1 + Socket.IO──▶ NestJS backend (3001) ──▶ PostgreSQL 14
   │      (HttpOnly cookies + CSRF)         │                └─▶ Redis 7 (cache, throttle, BullMQ queues)
   └── Next.js frontend (3000, PWA)         └──▶ External: SMTP/IMAP, S3, WebDAV, Telegram,
                                                  OpenAI-compatible endpoint, SimpleFIN, Peppol AP,
                                                  chain explorers, tileserver-gl + Nominatim (optional)
```

Two deployables (`backend/`, `frontend/`, published as `ghcr.io/symonbaikov/lumio-{backend,frontend}`) plus:

- `packages/contracts/` — the API contracts (Effect Schema), synced into both apps
- `mcp-server/` — MCP server for Claude
- `website/` — the Docusaurus documentation site
- `infra/` — tile server and Nominatim assets for the optional `maps` / `geocoder` Compose profiles

## Request lifecycle

Set up in `backend/src/main.ts` and `backend/src/app.module.ts`, in this order:

1. **helmet** security headers (CSP), static mounts, `cookieParser`, JSON / urlencoded body limit 1 MB.
2. **`requestContextMiddleware`** — takes an incoming `x-request-id` / `x-correlation-id` or mints one, plus a trace id, held in AsyncLocalStorage and returned as `x-request-id` / `x-trace-id`.
3. Global prefix **`api/v1`**.
4. **`ValidationPipe`** — `whitelist`, `forbidNonWhitelisted`, `transform`. Unknown body fields are a 400, not silently dropped. Effect-Schema bodies (`@SchemaBody`) behave the same way.
5. **CORS** with credentials, allowlist from `CORS_ORIGINS` (default `FRONTEND_URL`), exposing `x-request-id`, `x-trace-id`, `content-disposition`.
6. Global guards, in order: **`CsrfGuard`** (double-submit token for cookie-authenticated writes) → **`JwtAuthGuard`** (cookie, bearer or `X-Api-Key`; opt out with `@Public()`) → **`ThrottlerGuard`** (500 req/min, Redis-backed).
7. Per route, usually via `@WorkspaceAuth(...)`: **`WorkspaceContextGuard`** (resolves `x-workspace-id` into a verified membership) → **`PermissionsGuard`**. See [Multi-Tenancy & RBAC](Multi-Tenancy-and-RBAC).
8. **Controller** → **Service** → **TypeORM repository**.
9. Interceptors: `LoggingInterceptor` (structured JSON), `HttpMetricsInterceptor` (Prometheus), `AuditActorInterceptor` (who is acting, for the audit trail), `AuditInterceptor` (writes audit events for `@Audit()` mutations).
10. **`HttpExceptionFilter`** catches everything and returns the uniform error envelope — see [API Conventions](API-Conventions).

## Layer rules

`.claude/rules/clean-architecture.md` is the binding version; the practical summary:

- **Controllers are thin.** Route, validate, delegate. No business logic, no repository calls.
- **Services own the use case.** Cross-table writes go in a DB transaction.
- **Entities are persistence**, not API contracts — never return a TypeORM entity to the client; answer the shape declared in `packages/contracts`.
- **Cross-module talk** goes through exported services or the `EventEmitter`, not by importing another module's repositories.
- **External I/O** (provider APIs, bank sync, AI calls) is written as an Effect with a timeout, a retry policy and a Schema-decoded response (`common/effect/http-json.ts`). Plain TypeORM CRUD stays `async/await`. See `.claude/rules/effect.md`.

Shared machinery lives in `backend/src/common/`:

| Path | Contents |
|---|---|
| `common/guards/` | `csrf`, `jwt-auth`, `workspace-context`, `permissions` |
| `common/decorators/` | `@RequirePermission`, `@WorkspaceAuth`, `@WorkspaceId`, `@WorkspaceMemberId`, `@CurrentWorkspace`, `@SkipCsrf` |
| `common/authz/` | `workspace-permissions.ts` — the workspace role → permission table |
| `common/interceptors/` | request logging, audit actor |
| `common/filters/` | `HttpExceptionFilter` (error codes, request id, trace id) |
| `common/errors/` | `app-error.ts` — the `ERR` catalogue of domain error codes |
| `common/effect/` | `@SchemaBody`, the HTTP client (`http-json.ts`), retries, the Effect runtime |
| `common/observability/` | `AppLogger`, request context middleware |
| `common/services/` | `WorkspaceCrudBaseService` — the tenant-safe CRUD base; idempotency service |
| `common/workflow/` | `review-stage.rules.ts` — Submit → Approve → Pay stages |
| `common/utils/` | egress guard, encryption, counted-transactions, transaction privacy, … |
| `common/enums/permissions.enum.ts` | the permission vocabulary |
| `config/` | `database.config.ts`, `env.schema.ts` (boot-time env validation), `multer.config.ts` |

## Async work

- **Queues** — BullMQ on Redis: `statement-parsing`, `ledger-sync`, `custom-table-recalc`.
- **Scheduling** — `@nestjs/schedule` cron jobs: Telegram reports, bank sync (every six hours), crypto sync, backups, tax deadline reminders, recurring invoices, cleanup.
- **Events** — `@nestjs/event-emitter` for in-process fan-out (audit, notifications, webhooks, `import.committed`).
- **Real-time** — Socket.IO namespace `/notifications`, server event `notification:new`.
- **Web push** — VAPID push to subscribed browsers and installed PWAs.
- **Cache / throttle store** — Redis.

## Where things live

```
backend/src/
  modules/      one folder per feature — see Backend Modules
  entities/     TypeORM entities (schema of record)
  migrations/   timestamp-prefixed, append-only
  contracts/    generated copy of packages/contracts — do not edit
  common/       guards, decorators, authz, effect, filters, observability
  config/       database, env validation, upload limits
backend/@tests/ unit + e2e specs (*.spec.ts)
backend/golden/ anonymized parser golden fixtures
frontend/app/   App Router routes, components, hooks, contexts, lib
packages/contracts/src/  API contracts — the source
docs/plans/     per-feature design docs written before implementation
```
