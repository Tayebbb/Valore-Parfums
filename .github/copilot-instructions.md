# Valore Parfums — Copilot Project State

> **This file is loaded automatically by GitHub Copilot at the start of every session.**
> It must always reflect the current, working state of the codebase.
>
> **AGENT DIRECTIVE (mandatory, no user prompt required):**
> After completing any code change, feature, bug fix, refactor, migration, backfill, or
> configuration change in this repository, **update this file in the same turn** before
> ending your response. Bump `Last updated`, add / edit / prune sections to reflect the
> new state, and rewrite any invalidated rule. Keep it under ~600 lines. Do not ask the
> user for permission to update this file — it is part of the change.

- **Last updated:** 2026-12-08 (product page "Stock:" line shows real totalStockMl, not selected size)
- **Prev:** 2026-11-12 (manual full-bottle "Bought By" option + admin order delete)
- **Prev:** 2026-11-11 (personal-collection decant price now uses market price only)
- **Prev-2:** 2026-10-18 (upload dependency loading/fallbacks, native file tracing,
  and Vercel Toolbar CSP compatibility)
- **Default branch:** `main`
- **Repo:** `Tayebbb/Valore-Parfums`
- **Site:** https://www.valoreparfums.app

---

## 1. Repo Layout

Monorepo with two independent Next.js 16 apps plus docs.

| Path                          | Purpose                                                                                                           |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `backend/`                    | Next.js API-only server. Deployed to **Vercel** (`valore-parfums-backend`). Firebase Admin SDK.                   |
| `frontend/`                   | Next.js storefront + admin panel. Deployed to **Vercel** (`valore-parfums`). Proxies `/api/*` → backend.          |
| `README.md`                   | Full production reference (schemas, business logic, API map).                                                     |
| `MOBILE_AUDIT_REPORT.md`      | Mobile-specific audit notes.                                                                                      |
| `.github/workflows/`          | `ci.yml` (types/lint/engine-tests/builds on push+PR) + `reconcile.yml` (weekly ledger replay; needs FIREBASE_* secrets). |
| `valore-parfums/`             | **Ignore** — untracked local remnant, not in the repo.                                                            |

Local dev:

```
cd backend  && npm run dev   # http://localhost:3001
cd frontend && npm run dev   # http://localhost:3000
```

Frontend proxies every `/api/*` call to `NEXT_PUBLIC_API_BASE_URL` (see §5).

---

## 2. Tech Stack

| Layer         | Tech                                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Framework     | Next.js 16.1.6 App Router, React 19.2.3, TypeScript 5                                                                                                              |
| DB            | Cloud Firestore via `firebase-admin` 13.7.0 (server-only)                                                                                                          |
| Auth          | Custom PBKDF2 password + HMAC-signed session cookie (`vp-session`); Google OAuth via Firebase Auth                                                                 |
| Images        | Cloudinary (v2 SDK)                                                                                                                                                |
| Email         | Resend (preferred) with Nodemailer / Gmail SMTP fallback                                                                                                           |
| State         | Zustand v5 (cart, auth, theme). Cart + theme persisted to `localStorage`.                                                                                          |
| Styling       | Tailwind v4, CSS-variable theming                                                                                                                                  |
| Caching       | Shared invalidatable store `backend/src/lib/api-cache.ts` (globalThis-anchored) + Next.js `unstable_cache` (tags `perfumes`, `pricing-config`, 300 s TTL fallback) |
| Rate limiting | In-memory per-IP (`backend/src/lib/rate-limit.ts`)                                                                                                                 |
| CSRF          | Double-submit cookie (`backend/src/lib/csrf.ts`)                                                                                                                   |

---

## 3. Firestore

Collections (see `backend/src/lib/firebase-admin.ts::Collections`):

`perfumes`, `perfumeReviews`, `notesLibrary`, `decantSizes`, `bottles`, `settings`,
`bulkPricingRules`, `orders`, `orderItems`, `vouchers`, `stockRequests`, `users`,
`wishlists`, `notifications`, `withdrawals`, `pickupLocations`, `requests`,
`fullBottleLeads`, `blogPosts`, `ownerAccounts`, `profitTransactions`, `auditLogs`,
`investors`, `investments`, `investmentAllocations`, `investmentTransactions`,
`investmentWithdrawals`, `buybacks`, `packs`.

**`packs/{id}`** — `name, slug, description, isActive, sortOrder, decantSizeMl,
items:[{perfumeId}], discountType ("percentage"|"fixed"), discountValue,
createdAt, updatedAt`. A pack stores **no price** — it is always derived (§7.10).

**Subcollections:** `orders/{orderId}/items` — order line items. Queried via
`collectionGroup("items")` in `dashboard`, `owner-accounts`, `withdrawals`, and the
backfill scripts.

**Singleton docs:**

- `settings/default` — pricing, delivery fees, payment accounts, owner config
  (`owner1Name`/`owner2Name`/`owner1Share`, `ownerProfitPercent`, `packagingCost`,
  `bkash*`, `bank*`, `tierMargins`, `lowStockAlertMl`).
- `settings/globalOperationalSettings` — pickup config, cancellation preset reasons.

**Security model:** Firestore rules deny all client access. Everything goes through
Admin SDK server-side. Client Firebase SDK is only used for Google OAuth
(`frontend/src/lib/firebase-client.ts`). Full README schema in §4 of `README.md`.

---

## 4. Backend API Map (`backend/src/app/api/`)

Auth guards: `getSessionUser()` for any logged-in user, `requireAdmin()` for admin.
Emitted status codes: 401 (no session), 403 (not admin), 400 (bad input).

### Auth

| Route               | Methods | Guard        | Notes                                           |
| ------------------- | ------- | ------------ | ----------------------------------------------- |
| `/api/auth/login`   | POST    | rate-limited | PBKDF2, upgrades legacy SHA-256 hashes on login |
| `/api/auth/signup`  | POST    | rate-limited | Creates `users` doc with `role: "customer"`     |
| `/api/auth/google`  | POST    | none         | Verifies Firebase ID token, upserts user. Google-VERIFIED email matching a registered investor auto-grants role `investor` + links `investor.userId` (password login never does — unverified). |
| `/api/auth/me`      | GET     | session      | Returns session user or 401                     |
| `/api/auth/profile` | GET/PUT | session      | Update name / phone                             |
| `/api/auth/logout`  | POST    | none         | Clears `vp-session` cookie                      |

### Perfumes

| Route                  | Methods          | Guard           | Notes                                                                                   |
| ---------------------- | ---------------- | --------------- | --------------------------------------------------------------------------------------- |
| `/api/perfumes`        | GET, POST        | POST admin      | 20 s in-memory list cache. POST auto-sets `isPersonalCollection = (owner !== "Store")`. |
| `/api/perfumes/[id]`   | GET, PUT, DELETE | mutations admin | PUT auto-syncs `isPersonalCollection` when `owner` changes.                             |
| `/api/perfumes/search` | GET              | none            | `?q=` search over name / brand / notes                                                  |

### Orders

| Route                             | Methods   | Guard                          | Notes                                                                                                      |
| --------------------------------- | --------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| `/api/orders`                     | GET, POST | admin (list) / public (create) | Create computes pricing snapshot, deducts stock, sends email, fires admin webhook. `?user=me` returns own. |
| `/api/orders/my`                  | GET       | session                        | Own orders (matches userId, placedByEmail, customerEmail)                                                  |
| `/api/orders/[id]`                | GET, PUT  | session (GET) / admin (PUT)    | PUT sends status-specific email                                                                            |
| `/api/orders/[id]/cancel`         | POST      | admin                          | Requires `cancelReason`; sends cancellation email                                                          |
| `/api/orders/[id]/verify-payment` | POST      | admin                          | Marks manual bKash / bank payment received                                                                 |
| `/api/orders/[id]`                | DELETE    | admin                          | Permanent delete via `lib/order-delete.ts`: restores stock/voucher, reverses owner balances once (claim-guarded), reverses investor sales (immutable `rev_` ledger entries remain), then hard-deletes `profitTransactions`, items and the order. Irreversible. UI: "Delete Order" in the admin order modal. |

### Packs (`/api/packs*`)

| Route                  | Methods              | Guard  | Notes                                                                                                                                  |
| ---------------------- | -------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| `/api/packs`           | GET, POST            | POST admin | GET = active packs, priced + availability (public fields only; 20 s cache, `invalidatePackCaches`). POST validates + creates.     |
| `/api/packs/[id]`      | GET, PUT, DELETE     | mutations admin | GET by id **or slug**, active only. PUT merges the body onto the stored pack and re-validates. DELETE removes only the pack doc. |
| `/api/packs/admin`     | GET                  | admin  | All packs incl. inactive, with stock, cost, status per component and warnings. Never cached.                                          |
| `/api/packs/preview`   | POST                 | admin  | Live price preview for the admin form (per-component price, discount, warnings). Stores nothing.                                       |
| `/api/packs/quote`     | POST                 | none   | `{packs:[{id,quantity}]}` → fresh public pricing/availability for cart refresh. Uncached.                                              |
| `/api/packs/reorder`   | POST                 | admin  | `{ids[]}` → rewrites `sortOrder`.                                                                                                      |

`POST /api/orders` also accepts `packs:[{packId, quantity, expectedUnitPrice}]`.

### Pricing & Config

| Route                  | Methods                | Guard           | Notes                                                                |
| ---------------------- | ---------------------- | --------------- | -------------------------------------------------------------------- |
| `/api/pricing`         | GET, POST              | none            | Effective decant prices per perfume. **Source of truth** — see §7.4. |
| `/api/checkout-config` | GET                    | none            | Delivery fees, payment account info, pickup locations. 60 s cache.   |
| `/api/settings`        | GET, PUT               | admin           | Store settings doc                                                   |
| `/api/global-settings` | GET, PUT               | admin           | Pickup + cancellation config                                         |
| `/api/bulk-pricing`    | GET, POST, PUT, DELETE | mutations admin | Quantity-based discount rules                                        |
| `/api/brand-sections`  | GET, PUT               | mutations admin | UAE / niche / designer groupings                                     |

### Finance & Owners

| Route                 | Methods   | Guard | Notes                                                                                                        |
| --------------------- | --------- | ----- | ------------------------------------------------------------------------------------------------------------ |
| `/api/dashboard`      | GET       | admin | All KPI aggregates. Uses `collectionGroup("items")`. Recomputes personal-collection earnings from item data. |
| `/api/owner-accounts` | GET       | admin | Per-owner balance from completed items; prefers item-based recompute over stored ledger fields.              |
| `/api/withdrawals`    | GET, POST | admin | Withdrawal ledger. `POST` supports Profit / Store Revenue with source (Bkash / Bank / COD).                  |

### Catalog Support

| Route                            | Methods          | Guard          | Notes                     |
| -------------------------------- | ---------------- | -------------- | ------------------------- |
| `/api/bottles`, `/[id]`          | GET / POST / PUT | admin (writes) | Atomiser inventory by ml  |
| `/api/decant-sizes`, `/[id]`     | GET / POST / PUT | admin (writes) | Enable / disable ml sizes |
| `/api/notes-library`             | GET              | none           | Canonical fragrance notes |
| `/api/reviews`                   | GET, POST        | POST session   | Product reviews           |
| `/api/pickup-locations`, `/[id]` | GET / POST / PUT | admin (writes) | Pickup points             |
| `/api/vouchers`, `/[id]`         | GET / POST / PUT | admin          | Discount codes            |
| `/api/vouchers/validate`         | POST             | none           | Applies at checkout       |
| `/api/merchant/feed`             | GET              | none           | Google Merchant XML feed  |

### Requests, Uploads, Misc

| Route                               | Methods          | Guard                        | Notes                          |
| ----------------------------------- | ---------------- | ---------------------------- | ------------------------------ |
| `/api/requests`, `/[id]`            | GET / POST / PUT | session (user) / admin (all) | Customer sourcing requests     |
| `/api/stock-requests`, `/[id]`      | GET / POST       | admin                        | Restock / stock-request orders |
| `/api/full-bottle-requests`         | GET, POST        | POST public / GET admin      | Full-bottle lead capture       |
| `/api/wishlist`, `/wishlist-status` | GET, POST        | session                      | Wishlist per user              |
| `/api/notifications`, `/[id]`       | GET, POST        | session                      | User notifications             |
| `/api/uploads/perfume-image`        | POST             | admin                        | Cloudinary upload              |
| `/api/uploads/payment-qr`           | POST             | admin                        | Payment QR upload              |
| `/api/export`                       | GET              | admin                        | CSV / JSON export              |
| `/api/test-email`                   | POST             | admin                        | Diagnostic                     |

### Investments (Phase 3 — integrated with orders + UI)

| Route                              | Methods   | Guard                  | Notes                                                                                                                                                                                                   |
| ---------------------------------- | --------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- | ------------------------- | --- | ---------------- | ----------------------------------------------------------------------------------- |
| `/api/investors`                   | GET, POST | admin                  | Investor registry; POST links to `users` doc by email when one exists                                                                                                                                   |
| `/api/investors/[id]`              | GET, PUT  | admin                  | PUT edits profile only — financial totals are ledger-controlled                                                                                                                                         |
| `/api/investors/[id]/capital`      | POST      | admin                  | Cash deposit into the investor's unallocated pool; NEGATIVE amount = ledgered correction (note required, never below 0); optional `idempotencyKey` → retries are `{ duplicate: true }` no-ops; domain errors 400, infra 500                                                          |
| `/api/investments`                 | GET, POST | admin                  | POST derives amount from allocations (`ml × costPerMl`); rejects personal-collection perfumes; one tx                                                                                                   |
| `/api/investments/[id]`            | GET, PUT  | admin                  | PUT accepts ONLY `{ adjustment }` (ledgered correction)                                                                                                                                                 |
| `/api/investments/[id]/ledger`     | GET       | admin                  | Immutable ledger; `?stream=` `?type=` filters, in-memory sort                                                                                                                                           |
| `/api/investments/[id]/buyback`    | GET, POST | admin                  | GET quote / POST execute (atomic close)                                                                                                                                                                 |
| `/api/investments/reports`         | GET       | admin                  | Aggregates recomputed on read + invariant health + `monthlyBreakdown`, `byPerfume`, withdrawal stats + `profitAttribution` (gross = investor + Valore retained, from persisted `investmentRecognition`) |
| `/api/investment-withdrawals`      | GET, POST | investor (own) / admin | Profit-only withdrawal requests                                                                                                                                                                         |
| `/api/investment-withdrawals/[id]` | PUT       | admin                  | `action: approve\|reject\|paid`; approve deducts profit inside tx                                                                                                                                       |
| `/api/investor/dashboard`          | GET       | investor               | Investor resolved from session (userId/email) — IDOR-proof                                                                                                                                              |
| `/api/investor/investments/[id]`   | GET       | investor               | Ownership-guarded (404 on foreign ids); allocations + ledger                                                                                                                                            |     | `/api/investor/statement` | GET | investor / admin | §17 account statement (MAJOR units); admin may pass `?investorId=` for any investor |

**Order integration:** `orders/[id]` PUT → Dispatched calls
`processInvestmentSalesForOrder()` FIRST (per-item FIFO consumption, `allowPartial`,
idempotent ledger keys), persists per-item `investmentRecognition` on order items,
then credits owners with `net profit − investor profit` per funded item
(`ownerRecognizedItemProfitMajor`). PUT → Cancelled (from Dispatched) and
`orders/[id]/cancel` (normalized completed-family status) reverse BOTH sides:
owner reversal reuses the persisted per-item deduction;
`reverseInvestmentSalesForOrder()` appends compensating `rev_` adjustment entries.
`/api/export` supports `type=investors|investments|investment-ledger` CSVs.

Never add a mutating admin endpoint without `requireAdmin()`.

---

## 5. Frontend (`frontend/src/`)

### Storefront routes (`app/(store)/`)

`/`, `/shop`, `/cart`, `/checkout`, `/login`, `/signup`, `/wishlist`, `/track`,
`/requests`, `/partials`, `/products/[slug]`, `/perfume/[id]` (legacy id fallback),
`/packs`, `/packs/[slug]` (server-rendered from the backend pack API; Product/Offer JSON-LD).

### SEO / content routes

`/blog`, `/blog/[postSlug]`, `/brand/[brand]`, `/brand/[brand]/[perfume]`,
`/category/decants`, `/category/full-bottles`,
`/buy-perfume-samples`, `/decants-bangladesh`, `/affordable-perfume-decants`,
`/niche-perfume-decants`, `/full-bottle-perfume-bd`, `/sterile-decant-process`,
`/guides/decant-vs-full-bottle`.

### Admin routes (`app/admin/`)

`/admin` (dashboard), `/admin/orders`, `/admin/inventory`, `/admin/settings`,
`/admin/vouchers`, `/admin/decant-sizes`, `/admin/bottles`, `/admin/requests`,
`/admin/notifications`, `/admin/brand-sections`, `/admin/export`, `/admin/reports`,
`/admin/pickup-locations`, `/admin/packs`, `/admin/investments` (overview + tabs: investments /
investors / withdrawals), `/admin/investments/[id]` (balances, allocations,
ledger, buyback, manual adjustments).
Two legacy paths are permanent redirects to consolidated pages:
`/admin/stock-requests` → `/admin/orders`, `/admin/notes-library` → `/admin/inventory`.
Server-side redirect in `admin/layout.tsx` checks session role before render.

### Investor portal (`app/investor/`)

`/investor` (dashboard: summary cards incl. remaining capital / available profit /
account value / ROI, investments table, profit-withdrawal request form, withdrawal
history, statement link), `/investor/investments/[id]` (balances, allocations,
ledger with stream filter), `/investor/statement` (print-friendly §17 account
statement; admins reach it via `?investorId=` links from `/admin/investments`).
`investor/layout.tsx` is a server
gate mirroring `admin/layout.tsx`: allows role `investor` OR `admin`,
redirects others. The API is the real security boundary (`requireInvestor()`

- session-resolved investor id).

### Special

`layout.tsx`, `error.tsx`, `not-found.tsx`, `robots.ts`, `sitemap.ts`.

### API proxy

`frontend/src/app/api/[...path]/route.ts` forwards every `/api/*` call to the
backend using env var fallback: `API_BASE_URL` → `NEXT_PUBLIC_API_BASE_URL` →
`BACKEND_URL`. Session cookies are forwarded.

**Exceptions (frontend-only handlers)** under `frontend/src/app/api/auth/*` handle
login / signup / google / logout to keep `Set-Cookie` domain correct in production.
Do **not** add new API handlers here unless they only touch frontend concerns.

### Zustand stores (`store/`)

| Store      | Hook       | State                                                                            |
| ---------- | ---------- | -------------------------------------------------------------------------------- |
| `auth.ts`  | `useAuth`  | `user`, `loading`. 30 s TTL cache on `/api/auth/me`, monotonic version tracking. |
| `cart.ts`  | `useCart`  | `items[]`, `addItem`, `removeItem`, `updateQuantity`, `subtotal`. Persisted.     |
| `theme.ts` | `useTheme` | `theme`, `toggle`, `setTheme`. Persisted.                                        |

### Components (`components/`)

- `admin/` — `CourierSlip.tsx`, `CourierSlipModal.tsx`.
- `checkout/` — `OrderSummaryPanel.tsx`, `PaymentMethodSelector.tsx`, `StickyPlaceOrderBar.tsx`.
- `store/` — `PerfumeDetailClient.tsx`.
- `seo/` — `SeoRichContentPage.tsx` (blogs / guides).
- `ui/` — `ConfirmDialog.tsx`, `DecisionDrawer.tsx`, `PaginationNav.tsx`, `Toaster.tsx`, `CopyOrderIdButton.tsx`.
- root — `ThemeInitializer.tsx`.

---

## 6. Shared Libraries

### `backend/src/lib/`

| File                               | Purpose                                                                                                        |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `auth.ts`                          | PBKDF2 hash / verify, session cookie sign / verify, `getSessionUser`, `requireAdmin`                           |
| `finance.ts`                       | Minor-unit math, `computeItemBreakdown`, `buildOrderPricingSnapshot`, `splitProfitMinor`                       |
| `ownerEarnings.ts`                 | `calculatePersonalBottleEarnings` (85/15 split with liquid-cost recovery)                                      |
| `utils.ts`                         | `calculateSellingPrice`, `getBrandTier`, `getTierProfitMargin`, `splitProfit`, `DEFAULT_TIER_MARGINS`          |
| `pricing-engine.ts`                | PURE `computeDecantPrice` — canonical decant price (used by `/api/pricing` and packs). Output pinned by `test-packs.ts` |
| `pricing-config.ts`                | `getPricingConfig({fresh?})` — sizes, bottles, margins, packaging, `lowStockAlertMl` (cached 60 s)             |
| `packs/pricing.ts`                 | PURE pack math + validation: `computePackTotals`, `allocatePackPrice` (largest remainder), `evaluateComponent`  |
| `packs/service.ts`                 | `resolvePack(s)` (one batch perfume read + cached config), `toPublicPack` / `toAdminPack`, cached public list   |
| `packs/order.ts`                   | Order-time pack preparation: validate, price, allocate, expand into component items + `packs[]` snapshot       |
| `packs/admin.ts`                   | Admin write validation needing Firestore (perfumes exist/active, size enabled, slug unique)                    |
| `orderStatusConfig.ts`             | Status transitions + email triggers (duplicated in frontend)                                                   |
| `email.ts`                         | Resend / Nodemailer dispatch + all templates (incl. `generateInvestorWelcomeEmail`)                            |
| `cloudinary.ts`                    | Upload / delete / URL parsing                                                                                  |
| `image-utils.ts`                   | `parseImageList`, `sanitizeCloudinaryImagesField`, `sanitizeCloudinaryUrl`                                     |
| `fragrance-notes.ts`               | Canonical notes + `buildStructuredNotes`                                                                       |
| `seo-catalog.ts`                   | `getPerfumeOffers`, `getActivePerfumes`, slug / URL builders (duplicated in frontend)                          |
| `validation.ts`                    | Input validators                                                                                               |
| `audit-log.ts`                     | `logAuditAction` + `AUDIT_ACTIONS`                                                                             |
| `rate-limit.ts`                    | Per-IP limiter                                                                                                 |
| `csrf.ts`                          | Double-submit cookie CSRF (helpers only — not currently wired into routes)                                     |
| `session-token.ts`                 | HMAC sign/verify of `vp-session` (no `next/headers`; safe for middleware). See §7.8                            |
| `firebase-admin.ts`                | Admin SDK init + `Collections`, `serializeDoc`                                                                 |
| `prisma.ts`                        | Passthrough re-export of `db` + `Collections` (legacy name)                                                    |
| `investments/types.ts`             | Investment system interfaces (investor, investment, allocation, ledger, withdrawal, buyback)                   |
| `investments/finance.ts`           | PURE two-stream engine: FIFO allocation, sale split, invariant check, buyback math                             |
| `investments/accountingService.ts` | `InvestmentAccountingService` — createInvestment, processInvestmentSale, adjustments (all `db.runTransaction`) |
| `investments/buybackService.ts`    | Buyback quote + atomic execute                                                                                 |
| `investments/withdrawalService.ts` | Profit-only withdrawal workflow (pending→approved/rejected→paid)                                               |
| `investments/orderIntegration.ts`  | `processInvestmentSalesForOrder` / `reverseInvestmentSalesForOrder` — order-lifecycle glue; never throws       |

### `frontend/src/lib/`

Mirrors backend for: `auth`, `finance`, `email`, `seo-catalog`, `seo-content`,
`orderStatusConfig`, `validation`, `fragrance-notes`, `image-utils`, `utils`,
`products`, `firebase-admin` (legacy copy — client should use `firebase-client.ts`).
Frontend-only: `public-api.ts` (`toPublicApiUrl`), `fetch-with-timeout.ts`,
`fetch-hooks.ts`, `safe-storage.ts`, `packs-api.ts` (server fetch of the pack API,
`packs` cache tag), `packs-cart.ts`, `packs-order.ts` (group order items by
`packGroupId`), `usePackRefresh.ts` (re-quote pack lines in the cart/checkout).

**Duplication policy:** When editing any duplicated file, update **both** copies in
the same commit. Priority pairs: `seo-catalog.ts`, `orderStatusConfig.ts`,
`utils.ts` (tier margins), `finance.ts`, `validation.ts`.

---

## 7. Critical Business Rules (must not regress)

### 7.1 Personal-collection earnings split

When `ownerName !== "Store"` and `isPersonalCollection === true` on an order item:

- Bottle owner earnings = `productCost + 0.85 × profit`
- Other owner earnings = `0.15 × profit`
- **`productCost` is DERIVED, never read directly from `perfume.purchasePricePerMl`:**
  - On create (`orders/route.ts`): `productCost = unitCost − (packagingCost + bottleCost)` per unit.
  - On recompute (dashboard / owner-accounts / withdrawals / backfill):
    `productCost = item.costPrice − (packaging + bottle) × qty`; fallback to
    `snap.costPricePerMl × item.ml × qty` when derived value is 0.
- Source: `backend/src/lib/ownerEarnings.ts::calculatePersonalBottleEarnings`.
- Catalog-linked manual orders use the catalog owner. Custom bottles use Store. Owner payouts use the line’s revenue after its allocated invoice discount.

### 7.2 Store-owned items split

Store items split profit `owner1Share` / `100 − owner1Share` (default 60/40) between
`owner1Name` (Tayeb) and `owner2Name` (Enid).

### 7.3 Personal-collection auto-flag

`POST /api/perfumes` and `PUT /api/perfumes/[id]` auto-set
`isPersonalCollection = (owner !== "Store")`. Backfill existing docs / items with
`backend/scripts/set-personal-collection.ts --apply`.

### 7.4 Pricing source of truth

`backend/src/app/api/pricing/route.ts` defines:
`effectiveMarketPricePerMl = marketPricePerMl` for ALL perfumes, including personal
collection. The purchase price NEVER affects the selling price (it only drives cost/profit).

`getPerfumeOffers` in **both** `frontend/src/lib/seo-catalog.ts` and
`backend/src/lib/seo-catalog.ts` follow the same rule (used for storefront pages,
sitemap, merchant feed). Any new UI or export that shows a decant price **must**
either call `/api/pricing` or reuse `getPerfumeOffers` — do not re-implement the
formula. Deviation causes storefront ↔ admin / manual-order price mismatch.

### 7.5 Order status & email flow

`backend/src/lib/orderStatusConfig.ts` owns the state machine. Flows:

- Delivery: `order_placed → processing → out_for_delivery → completed`
- Pickup: `order_placed → processing → ready_for_pickup → completed`
- Manual payment: `order_placed → pending_bkash_verification | pending_bank_verification → processing | paid → …`
- Terminal states: `completed`, `cancelled`. Only `completed → cancelled` is allowed after terminal.
- Each transition triggers a specific email template in `email.ts`
  (`orderPlaced`, `orderConfirmed`, `orderPaid`, `readyForPickup`, `outForDelivery`,
  `completed`, `cancelled`). See also `/memories/repo/order-status-email-flow.md`.

### 7.6 Revenue / withdrawals

- Store revenue is one bucket; Bkash / Bank / COD are balance breakdown cards only.
- Revenue and profit **exclude delivery fees** for all payment methods.
- Withdrawable Store Revenue per source = completed revenue
  − personal-collection payouts − store-owned distributed profit
  − completed store-revenue withdrawals for that source.
- COD is a payment source inside Store Revenue, not a separate withdrawal bucket.
- **Manual full bottles have a `purchasedBy` (Store or an owner name).** The item stays
  `ownerName: "Store"` (profit split 60/40 unchanged). When an owner paid, the item gets
  `costRepaidManually: true` and its buying cost is also deducted from withdrawable Store
  revenue (`dashboard` + `withdrawals` deduction helpers) because the admin repays that owner
  by hand; no owner-account credit is created for the cost.

### 7.7 Auth / admin gating

Every mutating admin endpoint calls `requireAdmin()`. Admin panel pages additionally
check role in `admin/layout.tsx` server component. Never rely on client-side role flags.

### 7.8 Session cookie trust model (do not regress)

`vp-session` is `{json}.{hex-hmac}`. The **HMAC signature is the only thing that makes
it trustworthy**. `httpOnly` does NOT help — any client can send an arbitrary `Cookie`
header with curl. Rules:

- **Never** `JSON.parse` the cookie payload without calling `verifySessionToken()`.
  A prior unsigned-payload fallback in both `getSessionUser()` implementations and
  both middlewares was a full admin-authentication bypass (fixed 2026-07-31).
- Sign/verify lives in `backend/src/lib/session-token.ts` and
  `frontend/src/lib/session-token.ts` (duplicated pair — edit both). These files have
  no `next/headers` import so they are usable from middleware.
- Tokens carry an `exp` claim. Tokens without `exp`, or expired ones, are rejected.
- `SESSION_SIGNING_KEY` must be ≥ 32 chars; missing/short keys **throw** in production.
  It is resolved lazily so `next build` does not need the secret.

### 7.9 Inventory Investment System (two-stream model — do not regress)

- **INVARIANT (always, per investment):**
  `amountMinor === recoveredCapitalMinor + remainingInventoryCostMinor`.
  Validated inside every transaction; violation throws → rollback.
- **Stream A (capital recovery)** — the perfume cost of each funded sale returns
  investor capital at the lot's locked `costPerMlMinor`. It is NOT profit and is
  NEVER split or withdrawable.
- **Stream B (profit)** — `net = sellingPrice − sellingCosts − perfumeCost`, split
  by `profitSharePercentage` (per investment; default from
  `settings/default.defaultInvestorProfitSharePercent`, fallback 40). Investor
  share rounds; business takes the exact remainder. Losses reduce profit
  (can go negative) — capital is still recovered in full.
- **Only `availableProfitMinor` is withdrawable.** Deducted at APPROVAL inside a
  transaction that re-validates the balance.
- Sales consume allocations **FIFO** (oldest lot first). Multi-lot sales prorate
  revenue/costs by ml, remainder to the last lot.
- **Buyback** = `remainingInventoryCost + max(0, availableProfit)`; allocations →
  `bought_back`, stock stays in `perfumes.totalStockMl` (now store-owned).
  Buyback writes **per-stream ledger entries** (never mixed): a capital `buyback`
  entry (`_buyback`), a profit payout entry (`_buyback_profit`) when profit > 0,
  or a profit write-off adjustment (`_buyback_writeoff`) when profit < 0.
  Negative profit is NEVER paid out or counted in `withdrawnProfitMinor` /
  `totalWithdrawnMinor` — only `max(0, availableProfit)` is.
- All money in minor units. **Recognition point = order status "Dispatched"**
  (the completed-family status key; db aliases Delivered/Completed/Fulfilled
  normalize to it). This is THE financial recognition event for BOTH the owner
  P&L and the investor ledger — orders recognise nothing before it, and
  cancellation FROM it is the reversal event for both, symmetrically.
  Duplicate sale events are blocked in-transaction by a ledger query on
  `referenceOrderItemId` (not a key guess) plus `tx.create` on every ledger
  doc. `processInvestmentSalesForOrder` runs per decant item with
  `allowPartial: true` — sells beyond funded ml only consume what lots have;
  revenue/costs prorated by funded ml. Selling price excludes delivery fee
  (built from `item.totalPrice`); selling costs = packaging + bottle from
  `pricingSnapshot`.
- **Investor capital pool (inventory-page funding, 2026-08-19):**
  `investors.unallocatedCapitalMinor` = deposited cash not yet deployed.
  `POST /api/investors/[id]/capital` credits it (immutable `capital_contribution`
  ledger entry, investmentId `""`). The admin inventory page's Owner dropdown
  offers active investors (`investor:<id>`) for NEW perfumes — this is a FUNDING
  source, not ownership: the perfume is forced to `owner: "Store"`,
  `isPersonalCollection: false`, and `POST /api/perfumes` auto-creates a
  pool-funded investment (`fundFromPool: true`, `metadata.fundedFromPool`),
  deducting `ml × purchasePricePerMl` from the pool inside the SAME transaction
  (insufficient pool → 400, perfume doc compensated/deleted, nothing partial).
  The perfume is created with stock 0 — `createInvestment` adds the funded ml
  (never double-count stock). Pool invariant (reconciled by
  `check-investments.ts`): pool = Σ contributions − Σ pool-funded amounts.
  Undeployed capital counts in investor account value + statement.
- **Owner P&L carve-out (final accounting decision, external review 2026-08-18,
  do not regress):** for every investor-funded sale,
  `actual net profit = investor profit + Valore (owner) profit`. At Dispatched
  the investment ledger is processed FIRST; the store-share crediting then
  recognises `ownerRecognizedItemProfitMajor(itemNet, investorProfitMinor)` =
  `net − max(0, investor profit)` per item — the owner P&L never recognises
  the full net profit while the investor ledger recognises the share on top.
  Canonical example: revenue 900, perfume 600, direct costs 100 → net 200 =
  investor 80 (40%) + Valore 120; owners are credited 120, never 200.
  The per-item deduction is persisted as `investmentRecognition` on the order
  item; the cancellation reversal reuses it, so credit and reversal are
  symmetric by construction. Negative investor profit (funded loss) clamps the
  deduction to 0 — the investor's loss share lives in the investment ledger
  (reducing withdrawable profit) and never inflates owner recognition.
  Non-funded items pass through with deduction 0 — behaviour unchanged.
  An item whose investment processing failed produces NO investor entries and
  NO deduction — totals stay consistent either way (no double count possible).
- **Reversals**: cancelling a Dispatched-family order calls
  `reverseSalesForOrder` — compensating adjustment entries with idempotency key
  `rev_${originalKey}` (double-reversal physically fails via `tx.create`);
  restores allocation ml, capital, and profit; refuses on `bought_back`
  investments (manual adjustment required). The owner-side reversal deducts the
  SAME persisted per-item investor profit that was deducted at credit time.
- **Investor statements** distinguish: capital invested (original + additional
  — each contribution is its own investment doc, aggregated per investor),
  capital recovered through sales vs returned through buyback
  (`splitCapitalBySource` over the capital stream), remaining inventory
  exposure, realized profit, withdrawable (available) profit, and profit
  already withdrawn.
- Partial refunds are handled via manual admin adjustments (`PUT /api/investments/[id]`
  with `{ adjustment }`), not automatically.
- Personal-collection perfumes can never be investor-funded.

---

### 7.10 Perfume Packs (do not regress)

- **A pack never stores a price.** Price = Σ current canonical decant prices of its
  components (`computeDecantPrice`, normal price, **no bulk discount**) minus the
  pack discount (`computePackTotals`: percentage `round(list×pct/100)` or fixed,
  clamped to `[0, list]`). The server recomputes it on every order; the client
  price and `expectedUnitPrice` are never trusted (a mismatch → `409 PRICE_CHANGED`
  carrying the fresh prices).
- **Packs are stored as ordinary component items.** Each purchased pack line expands
  into one decant item per component perfume (`quantity` = pack quantity,
  `itemType:"pack_component"`, shared `packGroupId`) whose `unitPrice` /
  `totalPrice` / `financialBreakdown` already hold the component's share of the
  pack price (`allocatePackPrice`, Σ === pack price exactly). Owner/investor
  profit, stock, cancel/restore and ledgers therefore work per perfume unchanged.
- **Never write a pack "header" doc into `orders/{id}/items`** — every
  `collectionGroup("items")` reader would double count it. The pack summary lives in
  `orders/{id}.packs[]` (`PackOrderSnapshot`: names, components, discount, prices; no
  cost/profit). History is read from this snapshot, never from the live pack.
- Item pack fields: `packId, packName, packGroupId, packQuantity, packDecantSizeMl,
  packOriginalSubtotal, packDiscountType/Value, packDiscountAmount, packFinalPrice`
  (**whole line, repeated on every component — aggregate by `packGroupId`, never
  sum across components**) and per component `packListUnitPrice`, `packDiscountShare`.
- **Atomicity**: an order containing packs defers all stock changes and writes the
  order, items, stock decrements and `totalOrders` in one `db.runTransaction` that
  also verifies perfume ml and atomiser counts (all items in the order, aggregated).
  Orders without packs keep the original code path.
- **Combinations**: voucher applies at order level after the pack discount (once);
  the owner (cost) voucher and manual admin orders are rejected with packs; bulk
  pricing is skipped for components only.
- Admin order edit: a pack can only be removed whole (`409` otherwise); the cart
  line (`type:"pack"`, `lineId`) is display-only and re-quoted via `/api/packs/quote`.
- Caching: `packs` tag in the frontend proxy (public GET only; `admin/preview/quote/
  reorder` never cached); purged by pack/perfume/settings/size/bottle mutations and
  successful `POST /api/orders`. Backend `apiCache.packsPublic` is cleared by
  `invalidatePackCaches/PerfumeCaches/PricingConfigCache`.

## 8. Environment Variables

### Backend (`backend/.env.local` + Vercel env in prod)

| Key                                                                                          | Meaning                                                                                 |
| -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `FIREBASE_PROJECT_ID` (or `NEXT_PUBLIC_FIREBASE_PROJECT_ID`, `GOOGLE_CLOUD_PROJECT`)         | GCP / Firebase project                                                                  |
| `FIREBASE_CLIENT_EMAIL`                                                                      | Service account email                                                                   |
| `FIREBASE_PRIVATE_KEY`                                                                       | Service account key (`\\n` escaped)                                                     |
| `SESSION_SIGNING_KEY`                                                                        | HMAC key for session cookies. **Required in prod, ≥ 32 chars — app throws without it.** |
| `CLOUDINARY_URL` or `CLOUDINARY_CLOUD_NAME` + `CLOUDINARY_API_KEY` + `CLOUDINARY_API_SECRET` | Cloudinary creds                                                                        |
| `CLOUDINARY_FOLDER`                                                                          | Upload folder (default `valore-parfums`)                                                |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL`                                                        | Preferred email provider                                                                |
| `GMAIL_USER`, `GMAIL_PASS`                                                                   | Nodemailer / SMTP fallback                                                              |
| `OWNER1_EMAIL`, `OWNER2_EMAIL`                                                               | Admin alert recipients                                                                  |
| `ADMIN_ALERT_WEBHOOK_URL`                                                                    | Slack / Discord webhook on new manual-payment orders                                    |
| `ALLOWED_ORIGINS` (or `ALLOWED_ORIGIN`)                                                      | CORS whitelist (comma-separated)                                                        |
| `NODE_ENV`                                                                                   | Controls secure cookie flag + logs                                                      |

### Frontend (`frontend/.env.local` + Vercel env)

| Key                                                                                                                                  | Meaning                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| `NEXT_PUBLIC_API_BASE_URL`                                                                                                           | Backend URL for `/api/*` proxy                                                |
| `NEXT_PUBLIC_SITE_URL`                                                                                                               | Canonical site URL for SEO (falls back to Netlify `URL` / `DEPLOY_PRIME_URL`) |
| `NEXT_PUBLIC_FIREBASE_API_KEY`, `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`, `NEXT_PUBLIC_FIREBASE_PROJECT_ID`, `NEXT_PUBLIC_FIREBASE_APP_ID` | Firebase web SDK (Google OAuth)                                               |
| `NEXT_PUBLIC_ENV`                                                                                                                    | Optional environment flag                                                     |
| `SESSION_SIGNING_KEY`                                                                                                                | Must match backend exactly. **Required in prod, ≥ 32 chars.**                 |

---

## 9. Scripts (`backend/scripts/`)

Run with `cd backend && npx tsx scripts/<name>.ts [--apply]`. Everything is dry-run
until `--apply` is passed. Env comes from `backend/.env.local`.

| Script                                                                                   | Purpose                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `set-personal-collection.ts`                                                             | Flag non-Store perfumes as `isPersonalCollection` + patch existing order items.                                                                                                                                                                                                          |
| `backfill-personal-collection-earnings.ts`                                               | Recompute `ownerProfit` / `otherOwnerProfit` on personal-collection items with the corrected `productCost` derivation.                                                                                                                                                                   |
| `reset-order-financials.ts`                                                              | **Destructive.** Zero order + owner totals.                                                                                                                                                                                                                                              |
| `purge-orders.ts`                                                                        | **Destructive.** Full wipe of order data. Use with caution.                                                                                                                                                                                                                              |
| `check-finances.ts`                                                                      | Read-only reconciliation of stored vs recomputed totals.                                                                                                                                                                                                                                 |
| `check-perfumes.ts` / `check-stock.ts` / `check-settings.ts` / `check-store-perfumes.ts` | Read-only inspection helpers.                                                                                                                                                                                                                                                            |
| `clean-margins.ts` / `fix-bottles.ts` / `fix-decant-sizes.ts`                            | Historical one-shot data fixers (already run).                                                                                                                                                                                                                                           |
| `test-investments.ts`                                                                    | Investment engine test suite (117 assertions incl. partial-FIFO, reversal math, buyback stream separation, owner P&L carve-out, combined P&L; exits non-zero on failure).                                                                                                                |
| `e2e-investments.ts`                                                                     | Live E2E over HTTP (needs `npm run dev`): full investor lifecycle + security battery against real Firestore with namespaced fixtures and complete cleanup.                                                                                                                               |
| `test-packs.ts`                                                                          | Pack engine tests (pure; golden `computeDecantPrice`, discounts, exact allocation, availability, validation). Run in CI.                                                                                                                                                                 |
| `e2e-packs.ts`                                                                           | Live E2E over HTTP for packs (admin CRUD, public API, tampering, stock/bottle/totalOrders, snapshot immutability, cancel/restore, vouchers). Requires `E2E_CONFIRM_PROJECT=<FIREBASE_PROJECT_ID>`; briefly creates a fixture 7ml size; full cleanup.                                      |
| `check-investments.ts`                                                                   | Read-only reconciliation: invariant, lot capital, ml conservation, ledger replay, investor counters.                                                                                                                                                                                     |
| `e2e-price-propagation.ts`                                                               | Live E2E (needs BOTH dev servers; frontend with `API_BASE_URL=http://localhost:3001`, and `E2E_ALLOW_PROD=1` — it briefly exposes a live fixture perfume): admin price/margin/create/delete changes must reach the pricing APIs, batch pricing, perfume list, and product-page SSR instantly. Namespaced fixture + settings snapshot/restore + full cleanup. |

---

## 10. Conventions & Gotchas

- **Financial recognition/reversal is exactly-once by claim fields on the order doc:**
  `profitCreditedAt` (Dispatched credit), `profitReversedAt` (cancel reversal,
  shared by BOTH cancel paths), `stockRestoredAt` (cancel stock restore). Each is
  claimed inside the same Firestore transaction that performs ALL the money/stock
  writes — never split the claim from the writes, and never add a second code
  path that credits/reverses without checking the claim.
- **Never** compute personal-collection `productCost` from
  `perfume.purchasePricePerMl` alone — it is 0 for manual admin orders. Derive from
  `unitCost` / `costPrice` (see §7.1).
- **Every price-rendering path** must go through `/api/pricing` or `getPerfumeOffers`.
  Two independent formulas caused the storefront ↔ admin mismatch fixed on 2026-07-18.
- **`seo-catalog.ts` exists twice** (frontend + backend) — always edit both together.
- **`orderStatusConfig.ts` exists twice** — always edit both.
- **`unstable_cache` staleness is now actively invalidated (2026-08-21).** The
  storefront renders from the FRONTEND app's `unstable_cache`/ISR entries (tags
  `perfumes`, `pricing-config`), which the backend's `revalidateTag` can NEVER
  reach (separate app). The frontend proxy (`frontend/src/app/api/[...path]/route.ts`)
  is the cross-app invalidation point: after any successful POST/PUT/PATCH/DELETE
  to `perfumes*|settings|decant-sizes*|bottles*|bulk-pricing*` it calls
  `revalidateTag(tag, { expire: 0 })` for both tags. Admin mutations that affect
  customer-visible prices MUST flow through the proxy (relative `/api/...`) or
  replicate this purge.
- **`revalidateTag(tag, "max")` is stale-while-revalidate** in Next 16 — the next
  request still serves the OLD entry once. For read-your-write freshness always
  use `revalidateTag(tag, { expire: 0 })` (`updateTag` throws in route handlers).
- **Backend in-memory API caches live in `backend/src/lib/api-cache.ts`**
  (globalThis-anchored — per-route module instances would otherwise clear a
  different Map than the reader uses). Any new mutation route that changes pricing
  inputs (perfume prices, settings margins/packaging, decant sizes, bottles, bulk
  rules) MUST call the matching invalidator (`invalidatePerfumeCaches`,
  `invalidatePricingConfigCache`, `invalidateCheckoutConfigCache`).
- **Do not add API handlers under `frontend/src/app/api/`** except for the existing
  `auth/*` handlers that need cookie-domain control.
- **Withdrawable balance** = per-payment-source completed revenue − personal-collection
  payouts − store-owned distributed profit − completed store-revenue withdrawals.
- **`requireAdmin()` guards** must never be removed without an equivalent check
  elsewhere. Same for `requireValidCsrfToken()` on state-changing endpoints.
- **Emails**: adding a status must add a template in `email.ts` AND a trigger in
  `orderStatusConfig.ts` AND update `/memories/repo/order-status-email-flow.md`.
- **Firestore item shape**: order items in `orders/{id}/items` must always store
  `pricingSnapshot` (with `packagingCost`, `bottleCost`, `costPricePerMl`, `marketPricePerMl`)
  so recompute paths (dashboard / owner-accounts / backfill) work. Pack components
  carry the extra `pack*` fields of §7.10 and the same snapshot.
- **Session cookies** are signed with `SESSION_SIGNING_KEY`. Rotating the key logs
  every user out — coordinate. See §7.8 for the trust model.
- **Never trust an unverified `vp-session` payload.** Always go through
  `verifySessionToken()` / `getSessionUser()`.
- **Investment mutations MUST go through the services in `backend/src/lib/investments/`**
  (all use `db.runTransaction`). Never write investment/allocation/ledger docs
  directly from a route. Ledger entries are immutable — corrections are
  `adjustment` entries only. Ledger doc IDs = idempotency keys (`tx.create`
  makes replays fail).
- **The `investor` role NEVER satisfies `requireAdmin()`.** `requireInvestor()`
  passes for investor OR admin. Investor-facing routes resolve the investor
  from the session (userId/email) — never from query params.
- **`next.config.ts` `images.remotePatterns` must stay host-restricted.** A `"**"`
  wildcard turns `/_next/image` into an open image proxy (SSRF).
- **CORS is an explicit allowlist in both middlewares** — no `"*"`, and
  cross-origin non-GET requests are rejected with 403 (CSRF defence-in-depth).
  Same-origin requests are always allowed via `isSameOrigin()` (host comparison), so
  a narrow `ALLOWED_ORIGIN` can never break first-party logins/checkout.
- **When middleware answers a request itself, strip `x-middleware-*` headers.**
  `NextResponse.next()` carries internal markers; copying its `headers` into a
  terminal response makes Next discard that response and fall through to the route
  handler. Use `terminalHeaders()` in both `proxy.ts` files. This previously let
  every CORS preflight bypass the origin check.
- **The `/api/[...path]` proxy is a server-to-server client**, so it strips
  `origin`/`referer` before forwarding — the backend must not re-evaluate a browser
  origin against its own allowlist. It also must send a `null` body for 204/205/304.
- **`session-token.ts` exists twice** (frontend + backend) — always edit both.
- **`signSessionToken()` throws when `SESSION_SIGNING_KEY` is missing/short in prod.**
  Every caller must catch it and return JSON; an uncaught throw becomes an HTML 500
  that the client cannot parse, surfacing only a generic "failed" message.
- **The frontend CSP is built at module load in `frontend/src/proxy.ts`.** Adding any
  new third-party host (analytics, payment widget, CDN) requires updating
  `buildContentSecurityPolicy()` or the browser silently blocks it.
- **Upload dependencies must load inside the authenticated error boundary.** Sharp
  is loaded only during optimization; if it cannot load, uploads use the original
  image. Cloudinary is loaded/configured lazily and externalized in the backend
  config. Upload-specific file tracing includes Sharp and its `@img` runtime files.
  Do not catch storage errors as decoding errors or retry them as raw-image uploads.
- **Node >= 22 is required in production** (`engines` in both `package.json` files) —
  `firebase-admin` 14 refuses/breaks on older runtimes. Do not remove the pin when
  upgrading dependencies.
- **Never import `firebase-admin/auth` in backend code.** Its dependency chain is not
  traced into Vercel function bundles; any route (or shared lib) importing it crashes
  the whole function with an HTML 500. Google ID tokens are verified with `jose` in
  `backend/src/app/api/auth/google/route.ts` — extend that pattern if more Firebase
  Auth features are needed. `firebase-admin/app` and `firebase-admin/firestore` are fine.
- **Do not set `outputFileTracingRoot` in either `next.config.ts`** — it breaks
  Vercel output collection (`ENOENT .next/package.json`) and deployments fail while
  production silently keeps serving the previous build. The
  `outputFileTracingRoot`/`turbopack.root` mismatch warning in build logs is benign.

---

## 11. Recent Changes Log (most recent first)

- **2026-12-08** — Fixed product page "Stock: 5 ml in stock": it printed the selected
  decant size (default 5 ml), not stock. `PerfumeDetailClient.tsx` now shows
  `perfume.totalStockMl`.

- **2026-11-12 (b)** — Admin can permanently delete any order (`DELETE /api/orders/[id]`,
  `backend/src/lib/order-delete.ts`). Completed orders are fully unwound first (owner
  balances via the `profitReversedAt` claim, stock via `stockRestoredAt`, voucher use,
  investor sales), then order, items and profit rows are erased; revenue/dashboard figures
  recompute from orders so they drop automatically. Frontend proxy purges the `packs` tag.

- **2026-11-12** — Manual full-bottle orders gained a "Bought By" dropdown (Store / owner
  names from settings). Owner-paid bottles store `purchasedBy` + `costRepaidManually`; their
  buying cost is excluded from withdrawable Store revenue (dashboard + withdrawals). Profit
  split is unchanged (60/40 Store rule); the cost is repaid manually by the admin.

- **2026-11-11** — Fixed personal-collection price jumping when the buying price
  changed: pricing used `purchasePricePerMl` as the market price for personal-collection
  perfumes. Removed that override in `pricing-engine.ts`, `/api/pricing`, `orders/route.ts`,
  `export/route.ts`, both `seo-catalog.ts`; price now derives from market price only
  (`test-packs.ts` updated; §7.4 rewritten).

- **2026-10-18** — Fixed upload startup failure paths: defer Sharp and Cloudinary
  imports until authenticated requests, retain original images when optimization
  fails, externalize Cloudinary, explicitly trace Sharp runtime packages, and
  separate storage failures from image decoding fallback. Both upload routes are
  covered by `scripts/test-image-uploads.cjs` without external writes. Frontend CSP
  now allows the documented Vercel Toolbar resource origins, covered by
  `scripts/test-security-headers.ts`. Both regression checks run in CI. Production
  returned backend HTML 500s before auth; redeploy both apps and verify uploads.

- **2026-10-08** — **Perfume Packs.** New `packs` collection + `/api/packs*` (public
  list/detail, admin CRUD/preview/reorder, public quote). Pack price is derived
  from the canonical decant price (new pure `pricing-engine.ts`, extracted from
  `/api/pricing` with identical output) with a percentage/fixed discount applied
  once; bulk pricing never stacks. `POST /api/orders` accepts `packs[]`, reprices
  server-side (409 `PRICE_CHANGED` on stale prices), expands each pack into
  per-perfume component items (exact proportional discount allocation) +
  `orders/{id}.packs[]` snapshot, and writes order + items + stock atomically in a
  transaction. Cancel/restore, profit, investor and ledger code unchanged.
  Frontend: `/packs`, `/packs/[slug]`, nav + homepage strip, sitemap, cart store
  v2 (`type`, `lineId`, pack lines), checkout/summary grouping, `/track` + admin
  orders grouped by `packGroupId`, `/admin/packs` + pack form with live preview.
  Emails group pack components (+ "PACK ORDER" admin alert). Proxy gains the
  `packs` cache tag. Tests: `scripts/test-packs.ts` (CI), `scripts/e2e-packs.ts`.

- **2026-08-21 (6)** — **Hardening batch** (direct to `main`). (1) **CI**:
  `.github/workflows/ci.yml` — tsc/eslint/117-assertion engine suite/production
  builds for both apps on every push+PR (FIREBASE_PROJECT_ID falls back to a
  placeholder; catalog prerender degrades gracefully). `reconcile.yml` — weekly
  ledger replay (`check-investments.ts` fails the run on violation;
  `check-finances.ts` attached as report, now exits 1 on crash); skips until
  FIREBASE_* secrets are configured. (2) **Capital corrections**: `addCapital`
  accepts negative amounts (note required, in-tx `pool ≥ |amount|` guard),
  ledgered as negative `capital_contribution` — reconciliation replay unchanged;
  audit `INVESTMENT_CAPITAL_CORRECTED`. (3) **Deposit idempotency**: client
  `idempotencyKey` → ledger doc id; tx.create collision → `{ duplicate: true }`
  no-op; admin UI sends one uuid per form session (retries reuse it). Capital
  route maps domain errors 400 / infra 500. (4) **Investor welcome email**
  (`generateInvestorWelcomeEmail`, backend-only template) sent fire-and-safe on
  investor creation. (5) `e2e-price-propagation.ts` refuses to run without
  `E2E_ALLOW_PROD=1`. (6) pickup-locations mutations now invalidate the
  checkout-config cache. (7) Deleted dead files: `netlify.toml`, `render.yaml`,
  `frontend/netlify.toml`, `_orders_page_head.tsx`, both `lib/products.ts` +
  `types/product.ts` copies (unimported legacy with a rival pricing formula);
  README hosting labels swept to Vercel. (8) Deleted leftover probe user doc
  from `users`. e2e-investments now 89/89 (7 new correction/idempotency
  assertions); engine 117/117; reconciliation pass; tsc/eslint/builds green.

- **2026-08-21 (5)** — **Google investor auto-link** (direct to `main`). Backend
  `/api/auth/google`: after user upsert, a `email_verified` Google login whose
  normalized email matches a registered investor upgrades role customer→investor
  (never touches admin), persists it on the users doc, and back-links
  `investor.userId` when unset — so “register investor with email → they log in
  with that Gmail → portal unlocks” needs no manual Firestore edit. Password
  login deliberately never grants the role (signup email is unverified; role
  gained via Google persists for later password logins of the same account).
  Frontend google handler unchanged (thin proxy — signs whatever role the
  backend returns). Admin “always see investor profile” was already covered by
  the per-investor Statement link (`/investor/statement?investorId=`). Admin
  investor-form email placeholder now explains the unlock. tsc/eslint/build green.

- **2026-08-21 (4)** — **Funded perfumes visible in investment lists** (direct to
  `main`). Investor-funded bottles added from the inventory page now appear WITH
  their perfume automatically everywhere: `GET /api/investments` (admin) and
  `/api/investor/dashboard` join the denormalized `investmentAllocations`
  (perfumeName, fundedMl, remainingMl, soldMl) onto each investment — scoped by
  `investorId` where given; admin Investments tab gained a “Perfume(s)” column
  and the investor portal a “Perfume” column (“Name (remaining/funded ml left)”).
  Detail pages already showed allocations; only the LIST views were blind.
  e2e-investments extended with 3 allocation-join assertions — **82/82**.

- **2026-08-21 (3)** — **Inventory investor-funding UX pass** (direct to `main`).
  Admin inventory Owner dropdown now lists active investors inline as
  “Name (investor) — ৳balance” (optgroup removed); the helper text previews the
  EXACT pool deduction (`round(ml) × toMinorUnits(per-ml)` — mirrors
  `createInvestment`, closing the PR #23 review LOW about paisa mismatch) with
  before → after balance, and turns red when the pool can't cover it; `save()`
  blocks client-side with “Insufficient balance of investor: …” before hitting
  the API (backend 400 in `fundFromPool` remains the authority). Shared helper
  `computeInvestorFunding()` keeps preview and guard in lockstep. tsc + eslint +
  production build green.

- **2026-08-21 (2)** — **PR #23 merged to `main`** (capital pool + price
  propagation, 28 files, +902/−42). Pre-merge gate: full battery green (24/24 +
  117/117 + 79/79, tsc/eslint, both prod builds), adversarial code review
  (0 blocker/high; 3 medium follow-ups: pool deposit correction path, gating the
  prod-visible E2E fixture, product-page cache-bust load), Vercel preview deploys
  green. Hosting labels in §1/§8 corrected Render/Netlify → **Vercel** — proven
  live by the PR's deploy checks (`valore-parfums`, `valore-parfums-backend`).

- **2026-08-21** — **Instant price propagation (admin → customer).** Root cause:
  the storefront renders from the FRONTEND app's `unstable_cache`/ISR (tags
  `perfumes`/`pricing-config`) while admin mutations run in the BACKEND app,
  whose `revalidateTag` can't cross apps — and the `pricing-config` tag was never
  revalidated anywhere, so price/margin edits waited out layered 300 s TTLs
  (felt like “never”). Fixes: (1) frontend proxy now hard-purges both tags
  (`revalidateTag(tag, { expire: 0 })` — the previous `"max"` profile is SWR and
  serves stale once) after successful price-affecting mutations, and tags its
  catalog fetch cache; (2) new `backend/src/lib/api-cache.ts` — globalThis-anchored
  shared store for the pricing config / batch-price / perfumes-list /
  checkout-config caches with invalidators now called by perfumes (POST/PUT/DELETE
  — PUT/DELETE previously cleared nothing), settings, decant-sizes, bottles, and
  bulk-pricing mutations (globalThis anchoring was required: per-route module
  instances cleared a different Map than the pricing route read); (3) product
  page always background-refreshes prices cache-busted on mount (also fixes bulk
  rules never loading on `/products/*`), preserving the user's size selection;
  (4) `/api/pricing` Cache-Control tightened 30/120 → 15/30. New
  `backend/scripts/e2e-price-propagation.ts` (24 assertions over live HTTP:
  create→page live instantly, price PUT → pricing API + batch + list + SSR page
  update instantly, tier-margin PUT → instant reprice, delete→404, settings
  snapshot/restore + fixture cleanup). Verified independently: 24/24 E2E,
  117/117 engine, 79/79 investments E2E, tsc + eslint clean and production
  builds green in both apps.

- **2026-08-19 (3)** — **Investor capital pool + inventory-page funding**
  (branch `feature/investor-capital-pool`). New flow matching how the business
  actually works: investor hands over cash first, bottles are bought against it.
  (1) `investors.unallocatedCapitalMinor` + `POST /api/investors/[id]/capital`
  (admin deposit; immutable `capital_contribution` ledger entry; audit
  `INVESTMENT_CAPITAL_ADDED`). (2) Admin inventory page Owner dropdown gains an
  "Investor funded (store-owned)" optgroup listing active investors with their
  available capital; selecting one sends `investorId` — the perfume stays
  `owner: "Store"` / non-personal-collection, and the backend auto-creates a
  pool-funded investment (`fundFromPool` inside `createInvestment`'s
  transaction: pool checked + decremented atomically; insufficient → 400 and
  the perfume doc is removed — no orphans). Stock starts at 0 so
  `createInvestment`'s increment lands exactly once. (3) Admin investors tab:
  Capital column + Add Capital inline form; investor dashboard + statement show
  Undeployed Capital and include it in account value. (4) `check-investments.ts`
  reconciles the pool (Σ contributions − Σ pool-funded amounts). E2E suite
  extended with section 7b (deposit → funded bottle → pool cut ৳5,000→৳2,000 →
  over-funding rejected atomically → statement) — **79/79**, engine 117/117,
  reconciliation pass, tsc/eslint 0 errors, both builds green.

- **2026-08-19 (2)** — **Release hardening + live E2E (merge gate for PR #22).**
  Adversarial review of the recognition/reversal paths found and fixed three
  defects: (1) **double-credit race** — concurrent/duplicate Dispatched PUTs
  could credit owners twice (the loser with FULL profit, resurrecting the
  double count); owner crediting is now computed first and committed in ONE
  Firestore transaction guarded by a `profitCreditedAt` claim on the order
  (recognition persistence + profit rows + balance increments all-or-nothing).
  (2) **double-reversal race** — both cancel paths now share a
  `profitReversedAt` claim with the same atomic pattern; the standalone cancel
  route also stopped skipping `owner-revenue-base` when decrementing balances
  (pre-existing under-reversal bug) and now rejects re-cancelling a Cancelled
  order (`isValidTransition` treats same→same as valid — stock was restored
  again on every repeat call). (3) **stock double-restore race** — stock/bottle
  restoration in both cancel paths is now atomic behind a shared
  `stockRestoredAt` claim. `processInvestmentSalesForOrder` heals retries: items
  skipped as already-processed recover their amounts from the ledger so the
  deduction map is never empty on a retry. New `backend/scripts/e2e-investments.ts`
  (62 assertions, run against the live dev server + real Firestore with
  namespaced fixtures and full cleanup incl. compensating owner decrements):
  canonical recognition (owners +120 not +200), duplicate/alias dispatch,
  symmetric cancellation to baseline, withdrawal request→approve→paid with
  over-withdrawal rejection, buyback quote+execute, statement/report totals,
  and a 13-check security battery (401s, forged/unsigned cookies, role
  isolation, statement IDOR, foreign-id 404). Full battery green: 117/117 engine,
  62/62 E2E, reconciliation pass, tsc/eslint 0 errors, both builds. Branch
  merged to `main` (PR #22).

- **2026-08-19** — **Accounting integration audit (PR #22 hardening).** Full trace
  of every owner-profit consumer confirmed the 2026-08-18 carve-out covers all
  payout-bearing paths (Dispatched credit, both cancel reversals, dashboard
  ownership breakdown, owner-accounts recompute — which skips Store items by
  construction — and the withdrawable-revenue deductions, which correctly reserve
  the FULL gross store profit so the investor share can never be double-spent as
  store revenue). Closed the two audit gaps: (1) `/api/investments/reports` now
  returns `profitAttribution` — Gross Economic Profit / Investor Profit / Valore
  Retained Profit computed from the persisted per-item `investmentRecognition`
  over completed-family orders, with `invariantHolds` (gross = investor +
  retained, exact by construction) and `valoreBookedProfit` for loss-clamped
  items; rendered as an attribution panel on `/admin/investments`. (2) New test
  section 14 “Combined business P&L reconciliation” (117/117 total): mixed batch
  (funded + non-funded + funded-loss + partially-funded) proves per-item and
  batch-level no-double-count, the attribution invariant, and that books only
  diverge from economics by the deliberately-unbooked owner loss share.
  Reconciliation script: all checks pass; production has ZERO investment docs, so
  no historical funded sale ever booked under pre-carve-out behaviour — **no
  migration needed, provably**. Dashboard top-line profit KPIs remain GROSS
  economic profit by design (documented; ownership breakdown is carved).

- **2026-08-18** — **Investor account statement + ROI surfacing** (spec gap-closure
  on `feature/inventory-investment-system`). New `GET /api/investor/statement`
  (session-resolved investor; admin `?investorId=` override; MAJOR units): account
  position (original vs additional capital, recovered, remaining, realized /
  withdrawn / available profit, current account value, buyback-value-today =
  Σ remaining + max(0, available) over open investments, ROI), per-contribution
  rows, monthly breakdown + full transaction history from the immutable ledger.
  New print-friendly `/investor/statement` page (Print / Save PDF via
  `window.print`, `print:` classes). Investor dashboard gained Remaining Capital /
  Available Profit / Account Value / ROI cards + statement link. Admin investors
  tab gained Remaining / Available / ROI columns (recomputed live from investment
  docs, not denormalized fields) + per-investor Statement link. QA: 84/84 engine
  tests, tsc + eslint 0 errors, production builds green (both apps).

- **2026-08-02 (7)** — **Inventory Investment System — Phase 5 release.** Full QA
  battery green (84/84 tests, tsc + eslint 0 errors both apps, production builds
  pass). Fixed pre-existing `react-hooks/set-state-in-effect` lint error in
  `StoreClientShell.tsx` (recent-searches localStorage read deferred to a frame).
  README gained §6.12 (investment system reference) + collections list. All
  investment work committed as 5 logical commits on
  `feature/inventory-investment-system` and pushed; **draft PR #22** open against
  `main` — the investment system is NOT on `main` until that PR merges.

- **2026-08-02 (6)** — **Inventory Investment System — Phase 4 hardening.**
  Fixed two real bugs: (1) **buyback with negative profit** credited the raw
  (negative) `availableProfitMinor` to `withdrawnProfitMinor` / investor
  `totalWithdrawnMinor` and wrote one mixed-stream ledger entry — now
  `paidProfit = max(0, availableProfit)` and buyback writes separate per-stream
  entries (`_buyback` capital, `_buyback_profit` payout, `_buyback_writeoff`
  negative write-off), making every balance ledger-replayable (§7.9); (2)
  **sale idempotency** pre-check only guessed the first-allocation key — now an
  in-transaction ledger query on `referenceOrderItemId` blocks duplicates
  regardless of FIFO state. Also: `createInvestment` ledger writes upgraded
  `tx.set`→`tx.create`; `recordAdjustment` idempotency key gained a random
  suffix (same-ms collision); new `AUDIT_ACTIONS.INVESTMENT_WITHDRAWAL_PAID`
  used by `markPaid`; frontend middleware now gates `/investor` (investor OR
  admin) as defense-in-depth; `check-investments.ts` profit replay now runs
  for `bought_back` too. Tests 72→84, all green; both apps tsc + eslint clean.

- **2026-08-02 (5)** — **Inventory Investment System — Phase 3.** Order
  integration: `backend/src/lib/investments/orderIntegration.ts` wired into
  `orders/[id]` PUT (Dispatched → `processInvestmentSalesForOrder`; Cancelled
  from Dispatched → reverse) and `orders/[id]/cancel` (reverse). Engine gained
  `planPartialFifoSale` + `allowPartial` sale mode + `reverseSalesForOrder`
  (compensating `rev_` ledger entries, invariant-checked, `bought_back`
  refused). Fixed latent retry bug (tx-callback accumulators now reset on
  retry). Reports API extended (`monthlyBreakdown`, `byPerfume`, withdrawal
  stats); `/api/export` gained `investors` / `investments` /
  `investment-ledger` CSVs; audit action `INVESTMENT_SALE_REVERSED`. UI:
  `/admin/investments` (+`[id]` detail with buyback + adjustments; sidebar
  link) and investor portal `/investor` (+`investments/[id]`), server-gated
  layout (investor OR admin). Tests 72/72 green; both apps tsc + eslint clean.
  Store-side profit crediting still counts the full item profit (investor
  profit tracked in the parallel ledger) — business-books overlap flagged for
  Phase 4.

- **2026-08-02 (4)** — **Inventory Investment System — Phase 2 backend.** New
  collections `investors`, `investments`, `investmentAllocations`,
  `investmentTransactions` (single immutable ledger; `stream: capital|profit|none`,
  doc id = idempotency key, `tx.create` blocks replays), `investmentWithdrawals`,
  `buybacks`. New libs under `backend/src/lib/investments/` (pure engine +
  transactional services), 11 new API routes (see §4 Investments), new
  `requireInvestor()` guard (investor OR admin; never satisfies `requireAdmin`),
  investment `AUDIT_ACTIONS`, business rules in §7.9. Tests:
  `scripts/test-investments.ts` (56/56 green) + `scripts/check-investments.ts`
  reconciliation. Frontend untouched except `Collections` parity in the legacy
  `frontend/src/lib/firebase-admin.ts`. NOT yet integrated with order processing
  (Phase 3: call `processInvestmentSale()` at Dispatched, admin/investor UI,
  frontend `requireInvestor` copy). Backend `tsc --noEmit` + eslint clean.

- **2026-08-02 (3)** — **Google sign-in fixed end-to-end; `firebase-admin/auth` banned on Vercel.**
  Even after the Node 22 pin, `/api/auth/google` returned an HTML 500: any function
  whose bundle includes `firebase-admin/auth` fails to load on Vercel (untraced
  transitive deps; importing it from `lib/firebase-admin.ts` broke login too —
  proven empirically). The route now verifies Firebase ID tokens with **`jose`**
  (`createRemoteJWKSet` against `securetoken@system.gserviceaccount.com`, RS256,
  issuer/audience = project ID) — same checks the Admin SDK does. Verified in prod:
  google → JSON `Invalid Compact JWS` for garbage tokens, login → 401 JSON, signup → 200.
  Also: **do not set `outputFileTracingRoot`** — it made `vercel build` fail with
  `ENOENT lstat '/vercel/path0/.next/package.json'` (three deployments failed silently
  while production kept serving the old build; check the Deployments tab when “nothing
  changes”). A leftover probe user `probe-new-user-98765@example.com` exists in `users`.

- **2026-08-02 (2)** — **Production auth-route crashes root-caused to Node runtime.**
  `firebase-admin` 14 (upgraded 2026-07-31) declares `engines.node >= 22`; the Vercel
  backend project ran an older Node, so any route touching firebase-admin at request
  time (login user query, google `verifyIdToken`) crashed with an HTML 500, while
  early-return routes (`/api/auth/me`, `/api/orders` → 401) and build-time-cached ones
  (`/api/notes-library`) appeared healthy. Both `package.json` files now pin
  `"engines": { "node": ">=22" }`, which Vercel honours. Debugging notes:
  Vercel adds `Access-Control-Allow-Origin: *` to static assets (incl. the prerendered
  `/500` page) — it is not evidence of app CORS config; an HTML 500 with
  `X-Matched-Path: /500` means the function crashed outside the route try/catch.

- **2026-08-02** — Google sign-in fixes:
  - **CSP was blocking Firebase Auth.** `connect-src` lacked `https://apis.google.com`
    and the backend API origin, so the gapi popup callbacks and direct client fetches
    (e.g. `/api/notifications`) were refused. `frontend/src/proxy.ts` now builds the
    policy with `buildContentSecurityPolicy()`, which appends the origin derived from
    `NEXT_PUBLIC_API_BASE_URL` / `API_BASE_URL` and adds `apis.google.com`,
    `accounts.google.com`, `*.firebaseapp.com`, `*.google-analytics.com`,
    `*.googletagmanager.com` to `connect-src`; `www.gstatic.com` to `script-src`;
    `apis.google.com` to `frame-src` (gapi iframe).
  - **Opaque 500 on `/api/auth/google`.** `signSessionToken()` throws in production
    when `SESSION_SIGNING_KEY` is unset/short (§7.8). It was uncaught in the three
    frontend auth routes, so Next returned an HTML 500 and the UI fell back to the
    generic "Google sign-in failed". `login`, `signup`, and `google` routes now catch
    it, log server-side, and return JSON
    `{ error: "Session signing is not configured. Set SESSION_SIGNING_KEY (32+ chars)." }`.
  - **Deployment action required:** `SESSION_SIGNING_KEY` must be set to the same
    ≥ 32-char value on both the frontend and backend hosts. It is absent from every
    `.env*` file in the repo.

- **2026-07-31 (security audit)** — Deep security review + remediation:
  - **CRITICAL auth bypass fixed.** `getSessionUser()` in both `backend/src/lib/auth.ts`
    and `frontend/src/lib/auth.ts`, and the `/admin` gates in both `src/proxy.ts`
    middlewares, parsed the `vp-session` JSON payload **without verifying the HMAC**.
    Anyone could send `Cookie: vp-session={"id":"1","role":"admin",...}` and get full
    admin. All four paths now require a valid signature.
  - New duplicated pair `backend/src/lib/session-token.ts` +
    `frontend/src/lib/session-token.ts` owns sign/verify (middleware-safe, no
    `next/headers`). Both `auth.ts` files now delegate to it.
  - Session tokens carry an `exp` claim and are rejected when missing/expired.
    **All existing sessions are invalidated — users must log in again.**
  - `SESSION_SIGNING_KEY` insecure default removed; throws in production if unset or
    shorter than 32 chars (resolved lazily so builds still work).
  - `images.remotePatterns` narrowed from `"**"` to Cloudinary / Google hosts in both
    `next.config.ts` files (open image-proxy SSRF).
  - Frontend CORS `Access-Control-Allow-Origin: *` replaced with an explicit
    allowlist; backend dropped its wildcard dev branch and the broad Vercel-preview
    origin regex. Both middlewares now 403 cross-origin non-GET requests.
  - Added `Content-Security-Policy` (+ COOP) to the frontend middleware; locked the
    API-only backend to `default-src 'none'`.
  - `verifyPassword()` now returns false for empty/missing hashes (Google-only
    accounts) instead of throwing.
  - `/api/[...path]` proxy rejects `.`/`..`/backslash segments and absolute URLs.
  - Dependencies: `next` 16.1.6 → 16.2.12, `sharp` 0.34 → 0.35, `nodemailer` 8 → 9,
    `firebase-admin` 13 → 14, `uuid` → 13.0.2, plus `overrides` pinning `sharp` /
    `postcss` / `uuid` transitives. Both apps: 27–28 vulns (2 critical each) → 13,
    all dev-only tooling. Production trees have only `brace-expansion` reachable via
    `firebase-admin` → `rimraf` (no attacker-controlled glob input; not exploitable).
- **2026-07-31 (verification pass)** — Full smoke test of both apps against live dev
  servers (71 + 35 assertions, all green). Three additional bugs found and fixed:
  - **CORS preflight bypass.** Both middlewares built their 403 / 204 preflight
    responses with `headers: response.headers` copied from `NextResponse.next()`,
    which carries Next's internal `x-middleware-next` marker. Next therefore ignored
    the response and forwarded the request to the route handler, so the origin check
    never applied to `OPTIONS`. Added `terminalHeaders()` to both `proxy.ts` files.
  - **`/api/[...path]` 500 on null-body statuses.** It called `new NextResponse(buffer,
{ status })` unconditionally; 204/205/304 throw `Invalid response status code`.
    Now sends `null` for those statuses.
  - **Same-origin CORS regression.** `frontend/.env.production` sets `ALLOWED_ORIGIN`
    to the apex domain only while the site serves `www`, and `.env.local` points at an
    old Vercel host — the new cross-origin write block would have 403'd real logins and
    checkouts. Added `isSameOrigin()` to both middlewares. The proxy also now strips
    `origin`/`referer` before forwarding server-to-server.
  - Doc corrections proven by testing: `/api/catalog-summary` does not exist (removed
    from §4); `/admin/stock-requests` and `/admin/notes-library` are redirects.
- **2026-07-31** — Added `validFrom`, `hasMerchantReturnPolicy`, and `shippingDetails`
  to every `Offer` node in product JSON-LD (both `frontend/src/lib/seo-catalog.ts`
  and `backend/src/lib/seo-catalog.ts`) to resolve Google Search Console "Merchant
  listings structured data" warnings. New shared exports: `OFFER_VALID_FROM`
  (`"2024-01-01"`) and `buildOfferPolicyNodes()` (7-day BD return window, BDT 80
  shipping, 0–1d handling + 1–3d transit). Update both copies when policy changes.
- **2026-07-18** — Expanded this file to a full project state doc (routes, libs,
  env, scripts, conventions).
- **2026-07-18** — Auto-derive `isPersonalCollection` from `owner` on perfume
  create/update (`perfumes/route.ts`, `perfumes/[id]/route.ts`).
- **2026-07-18** — Added `backend/scripts/backfill-personal-collection-earnings.ts`.
  Ran on 2026-07-18; 1 item recomputed on order `d64ad3b2-…` (Tayeb 62.9 → 200.9).
- **2026-07-18** — Aligned `seo-catalog.ts` (frontend + backend) with `/api/pricing`
  so personal-collection perfumes price off `purchasePricePerMl` on storefront /
  sitemap / merchant feed. Added `isPersonalCollection` to the `PerfumeDocument`
  interface in both copies.
- **2026-07-18** — Fixed personal-collection earnings for manual admin orders:
  `orders/route.ts`, `orders/[id]/route.ts`, `dashboard/route.ts`,
  `owner-accounts/route.ts`, `withdrawals/route.ts` now derive `productCost` from
  the unit / stored cost minus packaging + bottle instead of `purchasePricePerMl × ml`.

---

## 12. Security Posture (as of 2026-07-31)

### Authentication

- `vp-session` = `{json}.{hmac-sha256}` with an `exp` claim. **The signature is the
  only thing that makes it trustworthy** — see §7.8. Verified in four places:
  both `getSessionUser()` implementations and both `/admin` middleware gates.
- `SESSION_SIGNING_KEY` must be identical on Render and Netlify, ≥ 32 chars.
  Missing/short key **throws in production** (no insecure default any more).
- Passwords: PBKDF2-SHA512, 100 000 iterations, 64-byte key, `salt:hash` hex.
  Legacy SHA-256 hashes are transparently upgraded on next successful login.
- Authorisation is server-side only (`requireAdmin()` + `admin/layout.tsx`).
  Client role flags are never trusted.

### Transport & browser hardening

| Control                  | Frontend                                  | Backend (API-only)               |
| ------------------------ | ----------------------------------------- | -------------------------------- |
| CSP                      | full policy, `frame-ancestors 'none'`     | `default-src 'none'`             |
| HSTS                     | 2 y, includeSubDomains, preload (prod)    | same                             |
| `X-Frame-Options`        | `DENY`                                    | `DENY`                           |
| `X-Content-Type-Options` | `nosniff`                                 | `nosniff`                        |
| `Referrer-Policy`        | `strict-origin-when-cross-origin`         | same                             |
| COOP                     | `same-origin-allow-popups` (Google OAuth) | n/a                              |
| CORS                     | explicit allowlist + same-origin          | explicit allowlist + same-origin |
| `images.remotePatterns`  | Cloudinary / Google hosts only            | same                             |

### CSRF

Defence is layered: `SameSite` cookies (`strict` backend, `lax` frontend) **plus**
the middleware 403 on cross-origin non-GET requests. `backend/src/lib/csrf.ts`
exports `requireValidCsrfToken()` but **no route currently calls it** — treat it as
available, not active. If you wire it in, do so for every state-changing route at once.

### Dependency status

- Both apps: **13 advisories, 0 critical, all dev-only** (eslint/build tooling).
- `npm audit --omit=dev` surfaces only `brace-expansion` (high, ReDoS) via
  `firebase-admin → @google-cloud/firestore → google-gax → rimraf → glob → minimatch`.
  **Accepted risk:** no attacker-controlled glob input reaches it, and force-resolving
  it risks breaking Firestore. Re-check when `firebase-admin` ships an update.

### Known accepted risks

- Rate limiters key on `x-forwarded-for`, which a client can spoof; limits are
  per-process and reset on redeploy. Adequate as speed-bumps, not as hard limits.
- Rate-limit and cache state is in-process, so it does not survive scale-out.

### Verification

Last verified 2026-07-31 by smoke-testing both dev servers: storefront + SEO pages,
admin pages, public and admin APIs, pricing single/batch, forged-cookie rejection
(5 forgery variants × 3 enforcement points), valid-session acceptance, role
separation, CORS/preflight, security headers, path traversal, and login failure
modes. 106 assertions, all passing. Both apps type-check and build clean.

---

## 13. When Working on This Repo

1. Read this file first. Consult `README.md` for schema depth or feature walkthroughs.
2. Check `/memories/repo/*.md` for narrow feature notes:
   `personal-collection-earnings.md`, `order-status-email-flow.md`,
   `revenue-buckets.md`, `checkout-auth-separation.md`,
   `product-page-implementation.md`, `backend-cors-configuration.md`,
   `order-financial-reset.md`.
3. Prefer editing existing files. Do not create new markdown docs unless the user asks.
4. Run `get_errors` on every file you edit; keep the tree green.
5. If you touch a duplicated file (§6), update both copies in the same change.
6. **After finishing your change, update §11 (Recent Changes Log) and any affected
   rule in §7 or §10, and bump `Last updated`.** This is not optional.
