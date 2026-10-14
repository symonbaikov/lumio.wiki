# Data Model & Migrations

PostgreSQL 14 via TypeORM 0.3. Entities in `backend/src/entities/` (108 of them), migrations in `backend/src/migrations/` (223, timestamp-prefixed, from `1733000000000-InitBaseSchema` onwards).

## The hard rule

`synchronize` is **`false`** and stays false. Schema changes happen only through migration files. Migrations run automatically on backend startup (TypeORM `migrationsRun`) unless `RUN_MIGRATIONS=false`; `docker-compose.yml` sets it to `true`.

Always use the npm scripts, never raw `typeorm`: `npm run migration:run` builds the scripts and runs them under a Postgres advisory lock (`scripts/run-migrations-with-lock.js`), so concurrent deploy replicas cannot migrate at once. The automatic run on startup does **not** take that lock — with several replicas, migrate once with the script and start the replicas with `RUN_MIGRATIONS=false`.

```bash
# apply
make migrate                                   # Docker
npm --prefix backend run migration:run:dev     # dev, ts-node, no lock
npm run migration:run                          # prod path, builds + locks

# generate after editing an entity
make migrate-generate name=AddTransactionMerchantColumn
npm run migration:generate -- src/migrations/AddTransactionMerchantColumn

# revert the last one
make migrate-revert
```

## Changing an entity

1. Edit the entity in `backend/src/entities/`.
2. Generate the migration — do not hand-write it unless the generator gets it wrong. Never edit a migration that has already been merged; add a new one.
3. **Read the generated SQL.** The generator happily emits destructive DDL from a rename.
4. Run it locally, then run it again on a fresh database (`make clean` + startup) to prove it applies from zero.
5. Migrations that drop columns or rewrite data need peer review and a backup plan.
6. Commit entity + migration together. An entity change without its migration breaks everyone's next startup.

## Integrity conventions

- **Foreign keys** are declared on the entity, not enforced in application code only.
- **Soft delete** where the entity has it: statements use a plain `deleted_at` column (the trash), and `@DeleteDateColumn` is on invoices, credit notes, clients, payables, goals, ledger accounts, AI chats and users. Transactions, wallets and categories have no soft delete — a delete there is physical, so think about the audit log before adding one.
- **Multi-table writes** run in a DB transaction.
- **Audit**: changes to balances and critical settings land in the audit log. The audit trail is append-only; corrections are new events, not edits.
- **Corrections over edits** for confirmed financial records — reversal/adjustment entries, so history stays reconstructible.
- **Concurrency** on balance and counter updates: `SELECT … FOR UPDATE` (`lock: { mode: 'pessimistic_write' }`) inside the transaction — that is the pattern the codebase uses; there are no version columns. Read-modify-write without a lock loses updates under load. Queue-like tables are claimed with `FOR UPDATE SKIP LOCKED`.
- **Ledger balance is enforced by the database**: a journal entry whose debits and credits differ is refused by a database trigger (`ledger_assert_entry_balanced`), not only by the service.
- **Indexes** cover every query on a high-traffic endpoint. Tenant-scoped tables index `workspace_id` because every query filters on it.

## Tenancy in the schema

Tenant-scoped tables carry `workspace_id` with `ON DELETE CASCADE` to `workspaces`. The exceptions are `audit_events` and `users` (the user's home workspace), which are `SET NULL`. Rows a single member owns also carry `owner_member_id` (transactions, wallets). New tenant tables follow the same shape — that plus the query filter from [Multi-Tenancy & RBAC](Multi-Tenancy-and-RBAC) is what keeps tenants apart.

## Naming

Entity properties are `camelCase`, columns are `snake_case` via explicit `name:` — TypeORM's implicit naming is not relied on. Name new indexes explicitly (`IDX_<table>_<columns>`, `UQ_…` for unique ones) so migrations stay diffable — most existing ones are, a few older `@Index([...])` are not.

## Operational

```bash
make db-shell                    # psql
make db-backup                   # dump to .sql
make db-restore file=backup.sql  # restore
```

Take a backup before running a data-modifying migration in production. `make clean` destroys the Docker volumes — dev only.
