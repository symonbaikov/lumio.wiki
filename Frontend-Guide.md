# Frontend Guide

Next.js 16 App Router, React 19 with the React Compiler, TypeScript strict, MUI v7 + Emotion, TanStack Query v5. Lives in `frontend/`. Requires Node.js 22.18+.

## Layout

```
frontend/app/
  (auth)/        login, register, forgot-password, reset-password, verify-email
  (onboarding)/  first-run flow (tax residence, profile, business)
  (main)/        protected app shell — dashboard, statements, review, reports, budgets, goals,
                 forecast, net-worth, roi, crypto, subscriptions, invoices, ledger,
                 tax-declaration, custom-tables, ai-analysis, advice, workspaces, supported-banks
  transactions/  categories/  integrations/  plugins/  storage/  settings/  audit/  admin/
  upload/  chat/  invite/  offline/
  components/    reusable components (ui/ holds the shared kit: select, drawer shell, buttons, cards, …)
  contexts/      AuthContext, WorkspaceContext, NotificationContext, CurrencyDisplayContext
  hooks/         useAuth, usePermissions, useWorkspaceId, useDashboard, useNotifications,
                 useInsights, useNotes, useAutoSave, useTour, use-keyboard-shortcuts, …
  lib/           api client, query keys, contracts, formatting and util modules
  tours/         driver.js guided tours
```

Route groups in parentheses do not appear in the URL — they exist to give each area its own layout and auth boundary. Receipts live under `storage/receipts`.

## The API client

`app/lib/api.ts` is a single Axios instance with `withCredentials: true`. Use it; for the few places that need `fetch` (streams, file downloads) build headers with `lib/workspace-headers.ts`.

**Authentication is by HttpOnly cookies** — the browser never sees a token. The request interceptor adds:

- `x-csrf-token` from the `csrf_token` cookie (`lib/csrf.ts`) on unsafe methods,
- `x-workspace-id` from `currentWorkspaceId` in `localStorage`, unless the caller set one.

**On a 401** it refreshes once and replays the request. The refresh is single-flight inside a tab and serialized across tabs with a Web Lock (`lumio-auth-refresh`), so two tabs never rotate the same refresh token at once. If the refresh fails it clears the workspace id, the CSRF cookie and the React Query cache and sends the user to `/login` (unless the page is public).

A 403 about workspace membership sends the user to `/workspaces`.

## Data fetching

Server state goes through **TanStack Query v5** (`lib/query-client.ts`).

- Keys come from `lib/query-keys.ts`, and **`workspaceId` is a required segment of every key**. The same URL returns different data in different workspaces, so it must be cached separately — that, not cache invalidation on switch, is what keeps one workspace's rows from showing under another.
- Prefixes are chosen so that `invalidateQueries({ queryKey: ['crypto'] })` sweeps a whole feature.
- Responses are decoded against the shared contracts (`lib/query-fn-schema.ts`).

## Contracts

`app/lib/contracts/` is a **generated copy** of `packages/contracts/src` (Effect Schema). Do not edit it — change the source and run `npm run contracts:sync` from the repo root; `contracts:check` runs in pre-commit and CI. See `.claude/rules/effect.md`.

## Permissions in the UI

`usePermissions()` mirrors the backend vocabulary. Hide or disable what the API would reject — but the UI is convenience, never enforcement. The server check in [Multi-Tenancy & RBAC](Multi-Tenancy-and-RBAC) is the real gate.

## i18n

Intlayer v7 + next-intlayer, **35 locales**, English default (`frontend/intlayer.config.ts`). Content sits in colocated `*.content.ts` files next to the component. In language pickers locales are shown in their own name, ordered English → Germanic → Romance → the rest.

`intlayer build` runs on `prebuild` and `postinstall`. Removing the Intlayer config breaks both `npm install` and `npm run build` — it is not an optional dependency. An error like `t.X is undefined` usually means the dictionary was not rebuilt: run `npx intlayer build`.

Every user-facing string goes through content files. A hardcoded string is a bug in 34 of 35 locales. Backend errors are translated by `error.code` (`lib/api-error.ts`), not by the server's English message.

## UI conventions

- MUI v7 + Emotion; theme in `theme.ts`, tokens in `lib/theme-tokens.ts`, styles in `globals.scss` and `styles/`. Light and dark themes.
- Icons: `@mui/icons-material`.
- Tables: TanStack Table **v9** + TanStack Virtual — virtualize anything that can grow past a screen; statement imports routinely produce thousands of rows.
- Charts: Recharts 3 (cash flow, net worth, categories, ROI) and ECharts 6 via `echarts-for-react` (Sankey, forecasts, statements).
- Dates: MUI X Date Pickers, not native `type=date` inputs.
- Maps: Leaflet. Drag & drop: `@dnd-kit`. Animation: framer-motion. PDF: react-pdf.
- Money formatting goes through `lib/format-money.ts` — never `toFixed(2)` inline. Dates go through `lib/format-datetime.ts`.
- Real-time notifications arrive over `socket.io-client` (namespace `/notifications`); treat them as "refetch this" signals.

## React Compiler

`reactCompiler: true` in `next.config`. Memoization is automatic, so do not hand-add `useMemo` / `useCallback` without a reason. When a component that holds a mutable external object (a table instance, a map) stops re-rendering, suspect the compiler first — `'use no memo'` at the top of the component opts it out.

## PWA and offline

`public/sw.js` caches the app shell, serves `/offline` when the network is gone and shows web push notifications; it is registered by `components/pwa/ServiceWorkerRegistrar.tsx`. Manual entries made offline wait in IndexedDB (`lib/offline/`) and are sent when the connection is back. The manifest is `app/manifest.ts`.

## Testing

```bash
npm --prefix frontend test       # Vitest
make test-frontend
npm --prefix frontend run audit:focus   # keyboard focus audit
```

## Lint

```bash
npm --prefix frontend run lint:fix     # runs Biome AND ESLint
npm --prefix frontend run lint:check   # what CI runs
npm --prefix frontend run type-check
```

Both linters run in CI. Passing one is not passing.

## Performance

`.claude/rules/frontend-perf.md` is the reference. In practice: virtualize long lists, keep Server Components server-side, lazy-load heavy widgets (charts, PDF viewer, maps), and avoid refetch storms when the workspace or filters change.
