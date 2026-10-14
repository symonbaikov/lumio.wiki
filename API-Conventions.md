# API Conventions

Base URL: `/api/v1`. Interactive reference: `http://localhost:3001/api/docs` (Swagger, generated from decorators — if a route is undocumented there, it is missing its decorators). Swagger is not served when `NODE_ENV=production`.

## Auth

| Route | Purpose |
|---|---|
| `POST /auth/register` | Create an account |
| `POST /auth/login` | Start a session — or answer with a 2FA challenge when TOTP is on |
| `POST /auth/refresh` | Rotate the session (refresh cookie, or the refresh token as bearer) |
| `POST /auth/logout` | Revoke the current session |
| `POST /auth/logout-all` | Revoke every session |
| `GET /auth/sessions` | List active per-device sessions |
| `POST /auth/sessions/:sessionId/logout` | Revoke one device |
| `GET /auth/me` | Current user |
| `GET /auth/2fa`, `POST /auth/2fa/setup\|enable\|disable\|recovery-codes` | TOTP two-factor and recovery codes |
| `POST /auth/forgot-password`, `POST /auth/reset-password` | Password reset by email (token valid 1 h) |
| `PATCH /users/me/email`, `POST /users/me/email/confirm` | Email change, effective only after the new address confirms (24 h) |
| `PATCH /users/me/password` | Password change |
| `GET /users/me/export`, `DELETE /users/me` | Personal data export, account deletion |

### Browsers: cookies + CSRF

Login and refresh set **HttpOnly cookies** — `access_token` (30 min) and `refresh_token` (30 d), each expiring with its token. The response body carries `{ user }`, never a token.

Cookie-authenticated writes need the double-submit CSRF token: the server sets a JS-readable `csrf_token` cookie and the client echoes it in the `x-csrf-token` header on every unsafe method (`common/guards/csrf.guard.ts`). `@SkipCsrf()` exempts the routes that start a session (register, login, forgot/reset password).

Refresh **rotates** on every use and there is one `AuthSession` row per device. A stale refresh token is simply rejected (`Refresh token does not match session`); the session is deliberately not revoked, because two tabs refreshing at once would otherwise log the user out.

### Scripts and other non-browser clients

```
Authorization: Bearer <access_token>     # or
X-Api-Key: lum_…
x-workspace-id: <workspace uuid>
```

Header-authenticated requests are exempt from the CSRF check. The JWT strategies read the cookie first, then the bearer header.

## Guards

Global, in this order: **`CsrfGuard` → `JwtAuthGuard` → `ThrottlerGuard`** (`app.module.ts`). CSRF runs first so a forged cross-site request is rejected before authentication.

Per route: `WorkspaceContextGuard` → `PermissionsGuard`, usually through `@WorkspaceAuth(...)`. See [Multi-Tenancy & RBAC](Multi-Tenancy-and-RBAC).

```ts
@Public()                                    // opt out of JWT
@SkipCsrf()                                  // only for routes that start a session
@WorkspaceAuth(Permission.REPORT_EXPORT)     // JWT + workspace + permission in one
@Audit({ … })                                // record the mutation in the audit log
@CurrentUser() user: User
@WorkspaceId() workspaceId: string
```

## Rate limits

One global throttler: **500 requests per minute** per client, counted in Redis when `REDIS_URL` is set (so the limit holds across instances). Tighter per-route limits on top:

| Route | Per minute |
|---|---|
| `auth/register`, `auth/login`, `auth/reset-password` | 5 |
| `auth/forgot-password` | 3 |
| `auth/2fa/enable` | 10 |
| `users/me/email`, `users/me/password` | 5 |
| `users/me/email/confirm` | 10 |
| AI chat and insights | 20 |

Other expensive routes (AI search, crypto sync, workspace creation, storage shares) carry their own `@Throttle` — check the controller.

## Request rules

- REST nouns, not verbs: `/transactions`, never `/getTransactions`. `GET` read, `POST` create/trigger, `PATCH` partial, `PUT` replace, `DELETE` remove.
- **Bodies are validated, and unknown fields are a 400.** Two ways, same behaviour:
  - New code: `@SchemaBody(Contract)` (`common/effect/schema-body.ts`) with an Effect Schema from `packages/contracts`. It rejects unknown properties and answers 400 in the class-validator shape, so clients see no difference.
  - Older code: `class-validator` DTOs through the global `ValidationPipe` (`whitelist` + `forbidNonWhitelisted` + `transform`).
- Never accept a `workspaceId` from the body. It comes from the guard.
- Never return a TypeORM entity — map it to the response contract so the API does not shift when the schema does.
- Do not write `@Body() dto = {}` with a default: the whole body is dropped through the whitelist and only an e2e test catches it.

## Responses

Success responses are the resource itself (there is no global `{ success, data }` envelope). Some lists are `{ data, total }`. A mutation answers in the same shape as the read it changes.

**Response contracts** live in `packages/contracts/src` (Effect Schema). `backend/src/contracts` and `frontend/app/lib/contracts` are generated copies — edit the source, run `npm run contracts:sync`; the pre-commit hook and CI run `contracts:check`. Every contract a page reads is exercised with real data in `backend/@tests/e2e/contracts.e2e-spec.ts`. A contract names what the client reads — never a server file path, a credential or another member's bookkeeping columns. Details in `.claude/rules/effect.md`.

Errors are uniform, emitted by `HttpExceptionFilter`:

```json
{
  "error": { "code": "STATEMENT_DUPLICATE_FILE", "message": "…", "params": { … }, "details": { … } },
  "requestId": "…",
  "traceId": "…",
  "timestamp": "2026-10-14T10:00:00.000Z",
  "path": "/api/v1/statements"
}
```

Messages are **English by construction**; the frontend translates by `error.code` and falls back to the message. Domain errors come from the `ERR` catalogue in `common/errors/app-error.ts`; anything else gets a code from its HTTP status (`BAD_REQUEST`, `FORBIDDEN`, `TOO_MANY_REQUESTS`, …). `details` carries the extra fields a domain error has (e.g. `duplicateStatementId`).

`requestId` / `traceId` are also returned as the `x-request-id` / `x-trace-id` headers (CORS-exposed) — quote them in bug reports, they tie a user's failure to the exact server log line.

## Idempotency

Mandatory for financial writes (`.claude/rules/idempotency.md`):

- An `Idempotency-Key` header is accepted on `POST /statements`, `/statements/upload`, `/statements/manual-expense`, data-entry create and ledger draft entries. Keys are scoped by (key, user, workspace), stored in the `IdempotencyKey` entity and expire; a repeated key returns the first result instead of creating a duplicate.
- Statements deduplicate on the SHA-256 `fileHash`.
- Transactions deduplicate on a fingerprint across statements (`transaction-fingerprint.service.ts`).
- Multi-table writes run inside a DB transaction; "check-then-act" must be atomic or it races.
- A `DELETE` of a row that is not there is a **404** (`WorkspaceCrudBaseService.remove()`), not a silent success — clients retrying a delete should treat 404 as done.

## Versioning

URI versioned. No breaking changes inside `v1` — new optional fields are fine, changed semantics are not. A breaking change means `v2`.

## Programmatic access

API keys are `lum_`-prefixed and stored SHA-256 hashed; the plaintext is shown once at creation. A key belongs to one workspace and may carry **scopes** (`GET /api-keys/scopes`) that narrow it below its owner's rights. Managing keys requires `api_key.manage`, which platform `user` and `viewer` roles intentionally lack.

## Webhooks

Outbound events: `transaction.created`, `statement.processed`, `receipt.approved`. Signing, retries and inbound routes are in [Integrations & Webhooks](Integrations-and-Webhooks).

## Real-time

One Socket.IO gateway, namespace `/notifications`. It authenticates with the `access_token` cookie (or `handshake.auth.token`), checks the session is still live, and the client joins rooms with `join-workspace` / `leave-workspace`. The only server event is `notification:new`. Treat it as a signal to refetch, not as an authorization source.
