# Backend Modules

One folder per feature under `backend/src/modules/` — 65 of them. Use this as a "which module owns this?" index; `ls backend/src/modules` is the live list.

## Ingestion

| Module | Owns |
|---|---|
| `statements` | Statement upload and lifecycle, file-hash and near-duplicate checks, trash, review stages, confirm-balance |
| `parsing` | Parser factory, bank and format parsers, OCR, the `statement-parsing` BullMQ queue and processor — see [Statement Parsing](Statement-Parsing) |
| `import` | Import sessions: preview, commit, cancel |
| `entity-imports` | Spreadsheet import into transactions, budgets, invoices, bills, subscriptions and metal lots, with suggested column mapping |
| `bank-sync` | Bank sync through the user's own aggregator account (SimpleFIN); new rows go through statement import as OFX |
| `receipts` | Receipt upload and scan, line items, matching to bank rows, splits, locations, approve |
| `data-entry` | Manual cash expense / income entries with custom fields and attachments |
| `review-inbox` | One queue of everything that needs a human decision: unconfirmed rows, suspected duplicates, pending receipts |
| `transactions` | Transaction CRUD, fingerprints, cross-statement dedupe, transfer pairing, tags, attachments |

## Categorization & intelligence

| Module | Owns |
|---|---|
| `classification` | Categorization: rules → payee history → optional AI (off by default) |
| `payees` | Payees, aliases, and the category learned for each from user confirmations |
| `categories` | Hierarchical categories |
| `ai-analysis` | AI chat, completions, model proxy, embeddings, semantic transaction search over an OpenAI-compatible endpoint |
| `insights` | Generated financial insights and advice surfaced on the dashboard |

## Money & reporting

| Module | Owns |
|---|---|
| `dashboard` | Aggregates (cash flow, trends, top categories) and the getting-started progress |
| `reports` | Report templates, cash-flow and spend-flow views, CSV/XLSX/PDF export, scheduled reports |
| `balance` | Balance-sheet accounts and historical snapshots |
| `net-worth` | Net-worth rollup across accounts, wallets, investments, metals and crypto |
| `budgets` | Budgets, rollover, alerts |
| `goals` | Savings goals, plans, contributions, cover images (Openverse) |
| `forecast` | Cash-flow forecast, safe-to-spend, runway |
| `subscriptions` | Recurring-charge detection and management |
| `investments` | Investment and retirement accounts, holdings, contributions, precious-metal lots |
| `crypto` | Wallets on EVM chains, Tron, Bitcoin (incl. xpub) and Solana; exchange CSV import; lots and prices |
| `exchange-rates` | FX rates and their sync |
| `custom-tables` | User-defined typed tables, formulas, comments, shares, scheduled exports, the recalc queue |
| `search` | Global cross-entity search and recents |

## Business & accounting

| Module | Owns |
|---|---|
| `invoices` | Clients, invoices, credit notes, recurrence, reminders, PDFs, public links |
| `e-invoices` | Library folder (no Nest module): XRechnung / Peppol UBL / ZUGFeRD / Factur-X readers and writers |
| `peppol` | Sending and receiving e-invoices through the workspace's Peppol access point (Recommand) |
| `payables` | Accounts payable: bills, payment linking, scheduler |
| `smb` | Statement rows matched against open bills and receivables, ageing, duplicate bills, dunning reminders |
| `ledger` | Double-entry chart of accounts, journal, posting worker (`ledger-sync` queue), revaluation, reports |
| `business-profile` | Seller details and logo printed on issued documents |
| `datev` | DATEV Buchungsstapel export for businesses in Germany and Austria |

## Tax

| Module | Owns |
|---|---|
| `tax` | VAT jurisdictions, rates, rules, thresholds, returns, tax assignment on transactions |
| `income-tax` | Income tax declaration drafts (Anlage EÜR, Modelo 100, PIT-36L / 28 / 36, generic), rule packs, FX sources |
| `tax-pack` | Year archive for the accountant: tax-relevant rows plus the receipts and invoices behind them |
| `tax-reminders` | Upcoming VAT and income tax deadlines and reminders |
| `reference-data` | Self-updating reference data: EU VAT rates (TEDB), VIES VAT-number checks, public holidays |

## Access & tenancy

| Module | Owns |
|---|---|
| `auth` | Register, login, HttpOnly cookie sessions, refresh rotation, per-device sessions, TOTP 2FA, password reset |
| `users` | Profile, avatars, preferences, per-user permission overrides, email change, data export, account deletion |
| `workspaces` | Workspaces, membership, roles, invitations, backgrounds, base currency |
| `api-keys` | `lum_`-prefixed, SHA-256 hashed programmatic keys with scopes |
| `audit` | Event log, description rendering, rollback |
| `view-preferences` | Per-user remembered page state (filters, columns, layout) |

## Platform

| Module | Owns |
|---|---|
| `storage` | Document store: folders, tags, versions, per-file permissions, expiring share links |
| `notes` | Notes on statements, receipts and other documents |
| `notifications` | In-app feed, per-category preferences, unread counts, the `/notifications` Socket.IO gateway |
| `push` | Web push subscriptions (VAPID) |
| `mailer` | Transactional email over SMTP |
| `webhooks` | Outbound subscriptions and deliveries, inbound token endpoints |
| `open-protocol-integrations` | S3, WebDAV, IMAP handlers; S3 as a backup destination |
| `telegram` | Bot, webhook, scheduled reports, inbound expenses and receipt photos |
| `application-settings` | Runtime settings: AI endpoint, SMTP, Telegram, local categorization model, app settings |
| `backups` | Encrypted backup archives, schedules, destinations, import and restore |
| `maps` | Proxy to the self-hosted tile server (receipt maps) |
| `geocoding` | Nominatim client for merchant addresses |
| `vendor-icons` | Merchant logos |
| `observability` | `/api/v1/metrics` (Prometheus), guarded by `METRICS_AUTH_TOKEN` |

## Legacy / migration compatibility

`gmail`, `google-drive`, `dropbox`. Kept for users migrating off closed SaaS and going away; `google-sheets` has already been removed. **Do not add new closed-SaaS SDKs** — new integration work goes through open protocols, see [Integrations & Webhooks](Integrations-and-Webhooks).

## Queues

BullMQ on Redis: `statement-parsing` (parsing), `ledger-sync` (ledger posting), `custom-table-recalc` (custom tables). Everything else that runs in the background is an `@nestjs/schedule` cron job.

## Adding a module

1. `backend/src/modules/<name>/` with `<name>.module.ts`, controller(s), service(s).
2. Entities go in `backend/src/entities/`, plus a migration — see [Data Model & Migrations](Data-Model-and-Migrations).
3. Tenant-scoped data: extend `WorkspaceCrudBaseService` or filter by `workspaceId` in every query.
4. Register it in `app.module.ts`.
5. Guard the controller with `@WorkspaceAuth(Permission.X)`; add a permission to `common/enums/permissions.enum.ts` and classify it in `common/authz/workspace-permissions.ts` if the vocabulary needs a new verb.
6. Request and response shapes the frontend reads go in `packages/contracts/src` as Effect Schemas, then `npm run contracts:sync`; read bodies with `@SchemaBody(Contract)`. Add the contract to `backend/@tests/e2e/contracts.e2e-spec.ts`.
7. Swagger decorators on every route.
8. Specs in `backend/@tests/`.
