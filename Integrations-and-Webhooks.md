# Integrations & Webhooks

## Dependency policy

**No new closed-SaaS SDKs.** New integration work uses open protocols or open networks that a self-hoster can point at their own account or server: SMTP, IMAP, WebDAV, S3-compatible object storage, OpenAI-compatible inference, SimpleFIN, Peppol.

The `gmail`, `google-drive` and `dropbox` modules predate that policy and exist for migration compatibility; they are going away. Do not extend them. (`google-sheets` has already been removed, its tables became plain custom tables.)

## Configuration model

Integrations are configured **in the UI**, stored per workspace (the AI endpoint also per user), and secrets are encrypted at rest in `encrypted_secrets` with `INTEGRATIONS_ENCRYPTION_KEY` — falling back to `JWT_SECRET` when that is unset, so set it explicitly in production. Environment variables (`AI_BASE_URL` / `AI_MODEL` / `AI_API_KEY`, `TELEGRAM_BOT_TOKEN`, `SMTP_*`) are **bootstrap fallbacks only** — the UI value wins.

That means: rotating a token is a UI action, not a redeploy, and a leaked env var is not the whole story when auditing access.

### Egress guard

Every URL a user can type — webhook targets, S3/WebDAV/IMAP/SMTP hosts, the AI endpoint, price sources — goes through `assertPublicEgressUrl` (`common/utils/egress-url.util.ts`). It rejects private, loopback, link-local, CGNAT and multicast ranges, both when the setting is saved and on every connection, and pins the resolved address so DNS rebinding cannot swap it afterwards.

Consequence for self-hosters: a MinIO, Nextcloud or Ollama reachable only on your LAN or Docker network **cannot** be saved in the UI. Put such endpoints in the server env instead (`AI_BASE_URL`, `SMTP_HOST`, …) — env values are trusted.

## Available integrations

| Integration | Configure at | Notes |
|---|---|---|
| S3-compatible storage | Integrations | MinIO or any S3 API — import/sync statement files; also a backup destination |
| WebDAV storage | Integrations | Nextcloud or any WebDAV server |
| IMAP receipts | Integrations | Sync on demand (`POST /integrations/imap/sync`), from chosen folders; parses merchant, amount, tax, line items and links receipts to transactions |
| SMTP email | Integrations → SMTP (`/settings/email/smtp`) | Invitations, password reset, email change, payment reminders. Unconfigured → invite links are still returned by the API, reset/email change cannot complete |
| OpenAI-compatible endpoint | Integrations → AI-compatible endpoint (`/settings/integrations/ai`, plus a personal one per user) | Ollama, LocalAI, vLLM or a cloud provider. Powers optional AI categorization (off by default), `GenericPdfParser`, insights, AI chat and semantic search |
| Telegram bot | Settings → Telegram (`/settings/notifications/telegram`) | Token from [@BotFather](https://t.me/botfather), stored encrypted. Scheduled reports; inbound expenses from chat lines like `coffee 4.50`, receipt photos and documents; `/report`, `/goals`, `/networth` commands |
| Bank sync (SimpleFIN) | Integrations → Bank sync (`/integrations/simplefin/*`) | The user's own SimpleFIN Bridge account. Pulls on demand or every six hours and feeds each account's new rows to statement import as OFX — same dedupe, rules and review path as an upload |
| Peppol | Integrations → Peppol (`/integrations/peppol/*`) | The workspace's own access point account (Recommand). Lumio writes and validates the XML (XRechnung CII or Peppol BIS 3.0 UBL) itself; the access point only carries it. Incoming documents become receipts |
| Workbook import | Integrations | XLSX / CSV / ODS into custom tables; spreadsheet import into transactions, budgets, invoices, bills, subscriptions and metal lots (`entity-imports`) |
| Crypto wallets | Crypto (`/crypto/wallets`) | Ethereum, Base, Arbitrum, Optimism, Polygon (via Blockscout), Tron, Bitcoin (incl. xpub), Solana. Balances from the chain, transfers mapped into transactions; exchange CSV import |
| Web push | Profile → notifications (`/push/*`) | VAPID keys from the env (`WEB_PUSH_VAPID_PUBLIC_KEY` / `WEB_PUSH_VAPID_PRIVATE_KEY`, generate with `npx web-push generate-vapid-keys`); without them the channel reports itself unavailable |
| Receipt maps | Server env `TILESERVER_URL`, `GEOCODER_URL` | Self-hosted tileserver-gl and Nominatim (`maps` / `geocoder` Compose profiles), proxied by the backend |

## Outbound webhooks

Workspaces subscribe endpoints to events. One `webhooks` module with three controllers — `webhook-subscriptions`, `webhook-endpoints` (inbound tokens) and `webhook-deliveries` — over the `WebhookSubscription`, `WebhookEndpoint` and `WebhookDelivery` entities.

Events (`WebhookEvent`, emitted from `webhook-events.listener.ts`):

| Event | Fires when |
|---|---|
| `transaction.created` | A transaction is persisted |
| `statement.processed` | An import session completes |
| `receipt.approved` | A receipt is approved |

A subscription has a `name`, `url`, `secret`, an `events` array and an `isActive` flag; it cascades away with its workspace.

**Delivery** (`webhooks/services/webhook-processor.service.ts`):

- Each delivery is a row, claimed with `FOR UPDATE SKIP LOCKED` so several workers never send the same one.
- Headers: `X-Lumio-Event`, `X-Lumio-Delivery` (the delivery id) and `X-Lumio-Signature: sha256=<HMAC-SHA256(secret, raw body)>`.
- Failures retry with backoff `30 s × 10^(attempt−1)` up to `maxAttempts`. Statuses: `pending` → `processing` → `success` | `failed` → `exhausted`.
- The last response code and the first 4 KB of the body are stored.
- `POST /webhook-subscriptions/:id/test` sends a test event, `GET /webhook-subscriptions/:id/deliveries` lists attempts, `POST /webhook-deliveries/:id/retry` re-queues one.

Consumer side: verify the signature against the raw body, treat a delivery as a **signal to refetch**, not as trusted state, and expect at-least-once delivery — dedupe on `X-Lumio-Delivery`.

Adding an event: extend the `WebhookEvent` enum, emit it where the state change is committed (after the DB transaction, not inside it), and document it here.

## Inbound webhooks

| Route | Auth |
|---|---|
| `POST /api/v1/webhooks/:token/statements` | `WebhookTokenGuard` — the token in the path is the whole authentication |
| `POST /api/v1/webhooks/:token/receipts` | same |
| `POST /api/v1/telegram/webhook` | `TelegramWebhookGuard` (Telegram's secret token header) |
| `POST /api/v1/webhook/gmail/pubsub` | `GmailWebhookGuard` (legacy) |

They are `@Public()` by necessity. Treat the inbound token as a secret and never log the full URL.

## Adding an integration

1. Prefer an existing open protocol handler in `modules/open-protocol-integrations/` over a new module.
2. Store config per workspace, encrypted. Never a global singleton — this is a multi-tenant system.
3. Run every user-supplied URL through `assertPublicEgressUrl`.
4. Outbound HTTP goes through `common/effect/http-json.ts` (`getJson` / `getWith`): one timeout around the whole exchange, retries only on 429/5xx/network and only where the provider's quota allows, responses decoded with an Effect Schema. See `.claude/rules/effect.md`.
5. Gate management routes behind `Permission.INTEGRATION_MANAGE`.
6. Never log credentials or full PII payloads — see [Operations & Observability](Operations-and-Observability).
7. Mock the external service in tests. No test hits a real provider.
