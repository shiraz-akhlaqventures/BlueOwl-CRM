# wacrm — Agent Guide

This document captures everything an LLM agent needs to work effectively in this repository.

<!-- ========================================================================= -->
## Table of Contents
<!-- ========================================================================= -->

- [Project Overview](#project-overview)
- [Essential Commands](#essential-commands)
- [Project Structure & Architecture](#project-structure--architecture)
- [Routing & Data Flow](#routing--data-flow)
- [Key Conventions & Patterns](#key-conventions--patterns)
- [Testing Approach](#testing-approach)
- [Gotchas & Non-Obvious Details](#gotchas--non-obvious-details)
- [Environment & Configuration](#environment--configuration)
- [Migrations & Database](#migrations--database)
- [WhatsApp Setup (2026 Meta Flow)](#whatsapp-setup-2026-meta-flow)

<!-- ========================================================================= -->
## Project Overview
<!-- ========================================================================= -->

**wacrm** is a self-hostable CRM template for WhatsApp built on Next.js 16 + Supabase. It provides a shared inbox, contact management, sales pipelines, template broadcasts, no-code automations, an AI assistant (BYO-key), and a public REST API (`/api/v1`). Also ships an MCP server (`mcp-server/`) for AI clients (Claude, Cursor).

- **Language:** TypeScript throughout (strict mode).
- **Framework:** Next.js 16 (App Router, React 19, Turbopack).
- **Database:** Supabase (Postgres with RLS).
- **Auth:** Supabase Auth (cookie-based for dashboard, API-key-based for public API).
- **Styling:** Tailwind CSS v4 (PostCSS), shadcn/ui (base-nova style), `tw-animate-css`.
- **Testing:** Vitest v4.
- **i18n:** next-intl (JSON message files in `messages/`).
- **WhatsApp:** Meta Cloud API (webhook, media handlers, template sync).
- **AI:** BYO-key (OpenAI or Anthropic), auto-reply bot, knowledge base with Postgres full-text + optional pgvector semantic search.

Important: this is a **self-hosted template** that others fork and deploy themselves. The repo is at [github.com/ArnasDon/wacrm](https://github.com/ArnasDon/wacrm).

<!-- ========================================================================= -->
## Essential Commands
<!-- ========================================================================= -->

All commands run from `wacrm/`.

| Command | Description |
|---|---|
| `npm run dev` | Start dev server (Turbopack) |
| `npm run build` | Production build |
| `npm start` | Start production server |
| `npm test` | Run all tests (vitest) |
| `npm run test:watch` | Watch mode tests |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run format` | Prettier (writes) |
| `npm run format:check` | Prettier (check only) |

**MCP server** (in `mcp-server/`):

| Command | Description |
|---|---|
| `npm run build` | Build MCP server |
| `npm run start` | Run MCP server (stdio) |
| `npm run typecheck` | Typecheck MCP server |

<!-- ========================================================================= -->
## Project Structure
<!-- ========================================================================= -->

```
wacrm/
  src/
    app/                      ← Next.js App Router
      (auth)/                 Login, signup, forgot-password pages
      (dashboard)/            Authenticated pages (inbox, contacts, etc.)
        dashboard-shell.tsx   Client wrapper with AuthProvider + sidebar
      api/                    Route handlers
        whatsapp/             WhatsApp Cloud API integration
        v1/                   Public REST API (key-authenticated)
        automations/          Automation/flow engine
        ai/                   AI config/playground/usage endpoints
        account/              Account settings, members, invitations, API keys
        flows/                Flow management
        quick-replies/        Quick reply templates
      layout.tsx              Root layout (i18n, theme boot, fonts)
      globals.css             Tailwind + CSS variable themes
      middleware.ts           Session refresh + route protection
    components/               React components (auth, agents, presence, settings, etc.)
    hooks/                    Shared hooks (use-auth, use-can, use-realtime, use-presence, etc.)
    lib/                      Core business logic
      ai/                     AI providers, auto-reply, knowledge base, generation
      auth/                   Roles, API-key auth, RBAC predicates
      whatsapp/               Meta API client, webhook, media, phone utils, templates
      supabase/               Client/server/admin Supabase clients
      api/                    Public API helpers (respond, pagination, serialization)
      automations/            Automation engine, triggers, actions
      webhooks/               Outbound webhook dispatch
    types/                    Type declarations + ambient module declarations
    i18n/                     next-intl request config
    middleware.test.ts        Auth middleware unit tests (mocked Supabase)

  mcp-server/                 Standalone MCP server (published as wacrm-mcp)
  supabase/migrations/        36 sequential SQL migrations (001-036)
  docs/                       Public API docs, MCP docs
  messages/                   i18n JSON locale files
```

<!-- ========================================================================= -->
## Routing & Data Flow
<!-- ========================================================================= -->

### Three auth contexts

1. **Dashboard (cookie-based):** `middleware.ts` refreshes Supabase session via `getUser()`, redirects unauthenticated users to `/login`. Cookie rotation fix (issue #288): every redirect/JSON response must copy refreshed cookies via `withRefreshedCookies()` to prevent session wedging.

2. **Public API v1 (key-based):** `src/lib/auth/api-context.ts` — `requireApiKey(request, scope?)` extracts `Authorization: Bearer`, SHA-256 hashes the key, looks up the active key in DB, enforces rate limits + scopes, returns `ApiKeyContext` with a service-role Supabase client.

3. **Webhook (HMAC-signed):** WhatsApp webhook (`/api/whatsapp/webhook`) verifies HMAC-SHA256 via `verifyMetaWebhookSignature`, then uses `after()` from Next.js to process inbound messages asynchronously after acknowledging Meta's request.

### API shapes

- **Dashboard API (`/api/*`):** Simple `{ error: "message" }` or `NextResponse.json(...)` — no envelope.
- **Public API v1 (`/api/v1/*`):** Strict envelope — `{ data: <payload> }` on success, `{ error: { code, message } }` on failure. Uses `ok()`, `okList()`, `fail()` from `src/lib/api/v1/respond.ts`. Custom `ApiError` class.
- **Pagination:** Keyset/cursor-based via `parseListParams()`, `keysetFilter()`, `buildPage()` in `src/lib/api/v1/pagination.ts`.

<!-- ========================================================================= -->
## Key Conventions & Patterns
<!-- ========================================================================= -->

### Code style

- **Imports:** No barrel re-exports. Import from the direct module path.
- **Formatting:** Prettier with `prettier-plugin-tailwindcss` — single quotes, semicolons, trailing commas, 80 print width.
- **TypeScript:** Strict mode, `@/*` path alias maps to `./src/*`.
- **JSDoc:** File-level JSDoc blocks explaining rationale (not docstrings on every function). The codebase is heavily documented — read surrounding comments before editing.

### React patterns

- **Server components by default** — `"use client"` only when needed (hooks, event handlers, browser APIs).
- **`AuthProvider`** wraps dashboard at `dashboard-shell.tsx`, not the root layout. Server layouts that need `metadata` export stay server components.
- **`useAuth()`** — single source of truth for user, profile, account context, roles. Call `useCan("action-key")` for boolean permission checks instead of open-coding role comparisons.
- **`useRealtime()`** — Supabase Realtime subscription hook. Callbacks stored in refs to avoid re-subscribing on re-render.
- **Theme boot script** — inline `<script>` runs before hydration to read `localStorage` and set `data-theme`/`data-mode` on `<html>` (avoids flash). `<html>` uses `suppressHydrationWarning` by design.

### Auth / RBAC

- **Role hierarchy** (ordinal): owner (4) > admin (3) > agent (2) > viewer (1).
- **Predicate functions in `roles.ts`** — `canManageMembers()`, `canSendMessages()`, etc. These are the single source of truth. Never inline role string comparisons in UI/API code.
- **Exhaustive type check:** `useCan` uses a `never` assertion on the default branch so adding a new `CanAction` without a corresponding case fails the typecheck.

### Error handling

- **Custom error classes** — `AiError` (AI module), `ApiError` (public API), `ContactError` (contacts). All carry a `status` for HTTP mapping.
- **Public API errors** use stable `code` strings (e.g. `"forbidden"`, `"rate_limited"`) — `message` is human-facing and may change.
- **Every `/api/v1/*` route** follows the try/catch pattern: wrap body in try, catch `ApiError` and pass to `toApiErrorResponse(err)`.

### File organization

- Library code lives in `src/lib/` with subdirectories per domain (`auth`, `ai`, `whatsapp`, `api-keys`, `contacts`, etc.).
- Each module has **colocated `.test.ts` files** next to the source.
- API routes follow Next.js App Router conventions with `route.ts` files.

<!-- ========================================================================= -->
## Testing Approach
<!-- ========================================================================= -->

- **Framework:** Vitest v4 (import from `"vitest"` — `describe`, `it`, `expect`, `vi`, `beforeEach`, `afterEach`).
- **File naming:** `*.test.ts` alongside source files.
- **Coverage focus:** Pure functions (formatting, validation, role checks). API route integration tests exist but are less common.
- **Mock pattern:** Tests use `vi.mock()` at top level, then dynamically import the module under test to pick up mocks. See `middleware.test.ts` for the canonical pattern.
- **Dummy env vars:** `vitest.config.ts` provides dummy `ENCRYPTION_KEY` and `META_APP_SECRET` so crypto/wwebhook modules load. CI provides corresponding placeholders.
- **Test-only helpers:** `__resetRateLimitForTests()` in `rate-limit.ts` clears in-memory state between test files.

<!-- ========================================================================= -->
## Gotchas & Non-Obvious Details
<!-- ========================================================================= -->

### Session & Auth

- **Cookie rotation bug (issue #288):** `middleware.ts` must copy refreshed cookies onto every redirect/JSON response via `withRefreshedCookies()`. Forgetting this causes the browser to replay a consumed refresh token, wedging the session until the user manually clears cookies.
- **Singleton Supabase client:** The browser client is a singleton to avoid "Lock was released because another request stole it" contention in the auth library.
- **Middleware matcher** excludes `_next/static`, `_next/image`, favicon, and static file extensions. But includes everything else including API routes.

### Rate Limiting

- **In-memory, per-process** — horizontal scale (multiple instances) silently defeats the limit. The `RATE_LIMITS` config is a single point of truth; add new limits there, not ad-hoc at call sites.
- **Rate limit headers** follow RFC 6585 + draft-ietf-httpapi-ratelimit-headers. The 429 response includes `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.
- **Opportunistic cleanup:** Expired entries are swept every 1000th call (no background timer), so it works in serverless runtimes.

### Database & Supabase

- **No RLS with service-role:** Both the public API and webhook use service-role clients. Every query MUST explicitly filter by `account_id` since RLS doesn't apply.
- **Account ID lookup vs FK join:** `AuthProvider` does a separate point lookup of `accounts` by ID rather than an embedded FK join — the embedding approach can fail with PGRST200 after a migration adds the FK (stale schema cache). See issue #294.
- **Deduplication:** `findExistingContact` in `src/lib/contacts/dedupe.ts` is the shared dedup function used by webhook, API, and send paths.

### WhatsApp & Webhooks

- **`after()` for async processing:** The webhook route uses `after()` (Next.js 15+) to guarantee async work completes after the response is sent. A floating promise could be terminated on serverless platforms.
- **HMAC verification:** Every inbound webhook POST has its raw body verified via `verifyMetaWebhookSignature` before any processing.
- **Interactive messages:** The `interactive_payload` column (migration 035) stores the structured button/list payload on outbound messages so the UI can re-render them.

### AI Module

- **BYO-key encryption:** API keys are AES-256-GCM encrypted at rest with `ENCRYPTION_KEY`. Legacy CBC format detected and auto-upgraded on decrypt.
- **No global provider key** — every account brings its own. The only env vars tune behavior (timeout, context window).
- **Dual search:** Knowledge base uses Postgres full-text by default; falls back gracefully if pgvector not available.
- **Per-conversation cap:** `auto_reply_max_per_conversation` bounds the bot in a single thread; account-level rate limit bounds across all threads.

### Security Headers

- **CSP is report-only** — `Content-Security-Policy-Report-Only` key. Flip to `Content-Security-Policy` to enforce once confident no legitimate traffic is blocked. The rationale is documented in `next.config.ts`.
- **`Permissions-Policy`** allows `microphone=(self)` for voice notes; everything else denied.

### Caching

- **Custom cache strategy in `next.config.ts`:** `/api/*` gets `no-store`. Everything else gets `public, max-age=0, s-maxage=300, stale-while-revalidate=86400` — belts-and-suspenders for the Hostinger CDN issue (Turbopack chunk hashes causing 404s on stale HTML). Dynamic dashboard routes override this via `private`/`no-store` from Next.js + Supabase auth.
- **`/_next/static/*`** is left to Next.js defaults (not overridden).

### i18n

- **Locale from env var:** `NEXT_PUBLIC_APP_LOCALE` (defaults to `'en'`).
- **Messages loaded dynamically at request time** from `messages/{locale}.json`. Falls back to `en.json` if the locale file doesn't exist.
- **No SSR mismatch** — locale is stable per deployment, not per-user.

### MCP Server

- **stdio transport only** — logs MUST go to stderr (stdout is the MCP protocol channel).
- **Read-only by default** — `WACRM_ENABLE_WRITES` and `WACRM_ENABLE_BROADCASTS` opt in to mutations.
- **Published on npm** as `wacrm-mcp` — the code lives in `mcp-server/`.

### Misc

- **Phone numbers** are E.164 format throughout. `sanitizePhoneForMeta` / `isValidE164` from `src/lib/whatsapp/phone-utils.ts`. Dedup uses fuzzy matching via `phone_normalized` column (digits-only, DB-generated, migration 022).
- **Currency:** Deal values are whole dollar amounts (no minor units). `formatCurrency()` never throws on malformed ISO codes — falls back to `"CODE 1,234"`.
- **Prettier plugin order matters:** `prettier-plugin-tailwindcss` is the only plugin. If adding another, it must be last per the plugin's docs.
- **`formatDetection`** is explicitly disabled for email, address, and telephone in metadata (Safari would otherwise auto-linkify every number as a tel: link).

<!-- ========================================================================= -->
## Environment & Configuration
<!-- ========================================================================= -->

Required env vars (see `.env.local.example`):

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Service-role key (bypasses RLS) |
| `ENCRYPTION_KEY` | 64 hex chars (AES-256-GCM for WhatsApp tokens + AI keys) |
| `META_APP_SECRET` | Meta App Secret (webhook HMAC verification) |

Recommended:

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | Canonical deployment URL (sitemap, OG) |
| `NEXT_PUBLIC_APP_LOCALE` | Default locale code |

Optional:

| Variable | Purpose |
|---|---|
| `ALLOWED_INVITE_HOSTS` | Belt-and-braces host allow-list for invite URLs |
| `AUTOMATION_CRON_SECRET` | Secret for automation cron (Wait steps) |
| `META_APP_ID` | Required for image-header message templates |
| `WHATSAPP_TEMPLATES_DRY_RUN` | `"true"` to skip Meta API in dev/CI |
| `AI_REQUEST_TIMEOUT_MS` | Provider request timeout (default 30000) |
| `AI_CONTEXT_MESSAGE_LIMIT` | Messages sent as context (default 20) |

<!-- ========================================================================= -->
## Migrations & Database
<!-- ========================================================================= -->

36 sequential migrations in `supabase/migrations/` (001–036). Named with descriptive suffixes (e.g., `017_account_sharing.sql`, `026_api_keys.sql`).

Key migrations:

| # | Topic | Notes |
|---|---|---|
| 001 | Initial schema | profiles, contacts, conversations, messages, deals, pipelines |
| 006 | Automations | Automation rules and execution logging |
| 010 | Flows | Visual flow builder engine |
| 017 | Account sharing | Multi-user accounts, roles, `account_id` tenancy |
| 022 | Contact dedup | `phone_normalized` column (digits-only) |
| 024 | Member presence | Online/away/offline tracking |
| 026 | API keys | Hashed API keys for public API |
| 029 | AI auto-reply | Auto-reply bot tables |
| 030 | AI knowledge | Knowledge base + pgvector |
| 035 | Interactive messages | Button/list payload column |
| 036 | Conversation dedup | Conversation contact deduplication |

<!-- ========================================================================= -->
## WhatsApp Setup (2026 Meta Flow)
<!-- ========================================================================= -->

> ⚠️ **Meta's console layout changes frequently.** Below are the critical patterns that ARE stable — the logic, not the UI labels. For the full step-by-step with troubleshooting, see **[docs/meta-whatsapp-setup.md](./docs/meta-whatsapp-setup.md)** and the cheat sheet at **[docs/SETUP-QUICKSTART.md](./docs/SETUP-QUICKSTART.md)**.

### Credentials the app expects

All entered through the dashboard (**Settings → WhatsApp**), NOT in `.env` files:

| Field | Type | Source |
|-------|------|--------|
| Phone Number ID | Numeric | Meta App → WhatsApp |
| WhatsApp Business Account ID (WABA) | Numeric | business.facebook.com → Settings → WhatsApp Accounts |
| Permanent Access Token | String (starts `EA...`) | Created via **System User** in Business Settings |
| Webhook Verify Token | You create it | Must match between CRM + Meta webhook config |
| Two-step PIN | 6 digits | Set in WhatsApp Manager → Phone Numbers (production only) |

### The #1 Gotcha: System User permissions

The **System User** (in `business.facebook.com` → Settings → Users → System Users) must have **BOTH**:

1. **Apps → [Your App]** → Full Control ✅
2. **WhatsApp Accounts → [Production WABA]** → Full Control ✅

Without #2, the API call fails with `"Object does not exist or cannot be loaded due to missing or expired permissions"`. Generate a **fresh token** after changing permissions.

### Multiple WABAs

It's normal to have several WABAs. Only one is production-ready (has a registered phone number). The Test WABA and any unverified ones should be ignored.

### The complete flow (30 min)

```
1. Set ENCRYPTION_KEY + META_APP_SECRET env vars → redeploy
2. Dashboard → Settings → WhatsApp → enter credentials → Save
3. Meta App → WhatsApp → Configuration → set webhook URL + verify token
4. Subscribe to "messages" webhook field
5. Send a test message → ✅ inbox
```
