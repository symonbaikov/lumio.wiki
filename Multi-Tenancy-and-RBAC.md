# Multi-Tenancy & RBAC

The single most dangerous area of the codebase. A missing `workspaceId` filter is a cross-tenant data leak, not a bug report.

## Workspace context

Clients send the active workspace in a header:

```
x-workspace-id: <uuid>
```

`WorkspaceContextGuard` (`common/guards/workspace-context.guard.ts`) resolves it:

1. No authenticated user → `403 User not authenticated`
2. Header missing → `403 Workspace context is required`
3. No `WorkspaceMember` row for `(workspaceId, userId)` → `403 You are not a member of this workspace`
4. Otherwise it attaches `request.workspace`, `request.workspaceRole`, `request.workspaceMemberId` and `request.workspaceMemberPermissions`

Controllers read it through parameter decorators — never off the raw request:

```ts
@Get()
@WorkspaceAuth(Permission.TRANSACTION_VIEW)
findAll(@WorkspaceId() workspaceId: string) { … }
```

`@CurrentWorkspace()` gives the full entity, `@WorkspaceMemberId()` the caller's membership id (needed for member-owned rows, below).

`WorkspaceContextGuard` and `PermissionsGuard` are **not global**. Apply them per controller or route — `@WorkspaceAuth(...permissions)` (`common/decorators/workspace-auth.decorator.ts`) is the one-line form of `@UseGuards(JwtAuthGuard, WorkspaceContextGuard, PermissionsGuard)` + `@RequirePermission(...)`.

**API keys are pinned to one workspace.** A request authenticated with `X-Api-Key` that names a different `x-workspace-id` is rejected with 403; otherwise the header is overwritten with the key's workspace (`common/guards/jwt-auth.guard.ts`).

## The isolation rule

> Every query touching tenant data filters by `workspaceId`.

Guard membership at the edge **and** filter in the query. The guard proves *you belong to workspace X*; it does not prove *this row belongs to workspace X*. Both checks are required — otherwise passing another tenant's row id through a valid workspace header reads their data.

```ts
// wrong — trusts the id
this.repo.findOne({ where: { id } });

// right
this.repo.findOne({ where: { id, workspaceId } });
```

`WorkspaceCrudBaseService` (`common/services/workspace-crud-base.service.ts`) already does this — prefer extending it over hand-rolling CRUD.

> TypeORM silently drops `null` / `undefined` keys from a `where` object. `{ id, workspaceId: undefined }` becomes `{ id }` — an unfiltered lookup. Make sure `workspaceId` is actually set before it reaches a query.

## Member-owned and private rows

Inside a workspace, some data belongs to one member:

- `transactions.owner_member_id`, `is_private`, `private_category_id` and `wallets.owner_member_id` record whose row it is.
- A **private** transaction is fully visible only to its owner. Everyone else still sees date, amount and category — the workspace totals stay right — but `redactPrivate()` (`common/utils/transaction-privacy.util.ts`) replaces payee and purpose with "—" and drops the payee link and the private category.
- Lists accept `owner=me|shared|<memberId>` (`common/utils/transaction-owner.util.ts`).
- The tax pack archive leaves other members' private rows out entirely.

Any new endpoint that returns transactions must go through the redaction, not around it.

## Two role systems

They are different and both apply.

**Platform role** — `UserRole` on the user: `admin`, `user`, `viewer`. `admin` bypasses `PermissionsGuard` (except for a scoped API key, see below).

**Workspace role** — `WorkspaceRole` on the membership: `owner`, `admin`, `member`, `viewer`, `accountant`. Scoped to one workspace; a user can be owner in one and viewer in another. An `accountant` (tax adviser, bookkeeper) reads what a viewer reads and may take exports away — tax pack, DATEV, returns — but changes nothing.

`WorkspaceMember.permissions` carries the per-member toggles for plain members: `canEditStatements`, `canEditCustomTables`, `canEditCategories`, `canEditDataEntry`, `canShareFiles`.

## Permissions

The vocabulary is `common/enums/permissions.enum.ts` — dotted strings grouped by domain:

`statement.view|upload|edit|delete` · `transaction.view|edit|delete|bulk_update` · `category.*` · `branch.*` · `wallet.*` · `payable.*` · `invoice.*` · `client.*` · `budget.*` · `goal.*` · `subscription.*` · `ledger.view|post|manage_accounts` · `report.view|export` · `telegram.view|connect|send` · `user.manage`, `user.view_all` · `audit_log.view` (alias `audit_view`) · `api_key.manage` · `workspace_settings.manage`, `integration.manage`

`ROLE_PERMISSIONS` maps platform roles to defaults: `admin` gets everything; `user` and `viewer` get read sets (`user` additionally `telegram.connect` / `telegram.send`). **`api_key.manage` is deliberately excluded from `user` and `viewer`** — do not "fix" that.

## How a check resolves

`PermissionsGuard` (`common/guards/permissions.guard.ts`), in order:

1. No `@RequirePermission()` on the route → allow.
2. A **scoped API key** that lacks a required permission → `403 API key scope missing: …` — even for a platform admin. A key is never wider than its scopes.
3. Platform `admin` → allow.
4. The user's explicit `user.permissions` array if set, otherwise `ROLE_PERMISSIONS[user.role]` → allow if it covers **all** required permissions.
5. Otherwise the workspace role, through one table — `workspaceRoleAllows()` in `common/authz/workspace-permissions.ts`:
   1. `user.manage`, `user.view_all`, `api_key.manage` are never granted by a workspace role — owning a workspace does not make you an instance admin.
   2. Every `*.view` permission belongs to every member, viewers included.
   3. Viewers never write. Accountants get `report.export` and nothing else.
   4. Owners and admins get everything else.
   5. A plain member gets `report.export`, plus writes gated by a toggle: statement and transaction writes need `canEditStatements`, category writes `canEditCategories`. Only `=== true` counts — a missing toggle is no right. Budgets, wallets, goals, payables, invoices, clients, branches, subscriptions and the ledger have no toggle and stay with owner/admin.
6. Otherwise `403 Insufficient permissions. Required: …`.

The table fails closed: a new `Permission` lands with owner/admin until it is put in a bucket deliberately, and `workspace-permissions.spec.ts` asserts every permission is classified.

Surfaces with a toggle but no guarded permission — custom tables, data entry, file sharing — check in the service with `workspaceMemberCanEdit()` from the same file, so "viewer" means the same thing everywhere.

## Adding a permission

1. Add the constant to `Permission`.
2. Add it to the right `ROLE_PERMISSIONS` entries — omission means deny, which is the correct default.
3. Classify it in `common/authz/workspace-permissions.ts` (read set, member gate, or owner/admin by default). The spec fails until you do.
4. Decorate the route: `@WorkspaceAuth(Permission.THING_EDIT)`.
5. Mirror it in the frontend `usePermissions()` hook so the UI hides what the API would reject.
6. Write a spec that asserts a `viewer` gets a 403.

## Invitations

Workspace invitations are token-based. The API always returns the invite link next to the invitation; with SMTP configured (UI settings or the env fallback) it also emails it, without SMTP it logs a warning and sends nothing — intended behaviour for self-hosted setups without mail.
