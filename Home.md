# Lumio Wiki

Lumio turns unstructured financial documents (bank statement PDFs, CSV / XLSX / OFX / QIF / MT940 / CAMT.053 exports, scanned images, email receipts, e-invoices) into clean, reviewed, multi-tenant data — and builds budgets, forecasts, invoices, tax drafts and double-entry books on top of it.

> 📢 **Wanted: real bank statements.** Parsers are built from real samples. If you can share a statement from your bank (redacted as you like), write to **peterbaikov12@proton.me** — details in the [README](https://github.com/symonbaikov/lumio#-wanted-real-bank-statements-for-parser-development).

The [README](https://github.com/symonbaikov/lumio/blob/main/README.md) answers *what Lumio does* and *how to run it*.
This wiki answers *how it works inside* and *how to extend it*.

## Start here

| Page | Read it when |
|---|---|
| [Getting Started](Getting-Started) | You just cloned the repo and want it running |
| [Architecture](Architecture) | You want the request lifecycle and layer boundaries |
| [Backend Modules](Backend-Modules) | You need to find which module owns a feature |
| [Statement Parsing](Statement-Parsing) | You are adding a bank parser or debugging a bad import |
| [Multi-Tenancy & RBAC](Multi-Tenancy-and-RBAC) | You touch any query, guard, or permission |
| [API Conventions](API-Conventions) | You are adding or changing an endpoint |
| [Data Model & Migrations](Data-Model-and-Migrations) | You are changing an entity |
| [Integrations & Webhooks](Integrations-and-Webhooks) | You are wiring an external system |
| [Frontend Guide](Frontend-Guide) | You are working in `frontend/` |
| [Operations & Observability](Operations-and-Observability) | You are deploying, monitoring, or debugging prod |

## Non-negotiables

Four rules break production, leak data or corrupt the numbers when ignored. The pages below repeat them in context:

1. **Every query filters by `workspaceId`.** Tenant isolation is not optional — see [Multi-Tenancy & RBAC](Multi-Tenancy-and-RBAC).
2. **Schema changes only via TypeORM migrations.** `synchronize` is `false` — see [Data Model & Migrations](Data-Model-and-Migrations).
3. **Uploads and financial writes are idempotent.** SHA-256 file hashes and `Idempotency-Key` — see [API Conventions](API-Conventions).
4. **Only confirmed rows count.** Every figure reads transactions that a person approved in Review and that are not duplicates — see [Statement Parsing](Statement-Parsing). A new report that sums raw rows is a bug.

## Conventions this wiki assumes

- Backend: NestJS 11 + TypeORM + PostgreSQL + Redis (BullMQ), TypeScript 6, `backend/`
- Frontend: Next.js 16 App Router + React 19 (React Compiler) + MUI 7 + TanStack Query, `frontend/`
- API contracts: Effect Schema in `packages/contracts/src`, synced into both apps with `npm run contracts:sync`
- Auth: HttpOnly cookie sessions + double-submit CSRF; bearer tokens and `lum_` API keys for scripts
- Node.js 22.18+
- Lint/format: Biome (backend), Biome **and** ESLint (frontend — both run in CI)
- Commits: [Conventional Commits](https://www.conventionalcommits.org/), English only

Deeper machine-readable policy lives in `.claude/rules/*.md` in the repo. Those files are the source of truth when this wiki and they disagree.
