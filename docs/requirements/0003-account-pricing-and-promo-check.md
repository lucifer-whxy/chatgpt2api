# 0003: Upstream Account pricing and promotion inspection

Status: pending-verification

- Owner: AccountService and the Accounts page
- Created: 2026-11-27
- Updated: 2026-11-27
- Related ADRs: 0001, 0004

## Problem and user outcome

Administrators need to inspect regional ChatGPT Plus and Business monthly
pricing together with account-specific promotional eligibility (such as
`team-1-month-free` and Plus introductory offers) for individual or selected
Upstream Accounts on the Accounts page, and filter accounts by promotion status.

## Current behavior and evidence

`OpenAIBackendAPI.get_user_info` in [`../../services/openai_backend_api.py`](../../services/openai_backend_api.py)
queries `/backend-api/me`, `/backend-api/conversation/init`, and
`/backend-api/accounts/check/v4-2023-04-27` to synchronize current plan type and
image quota. It does not query `/backend-api/checkout_pricing_config/configs/{country}`
or `/backend-api/promo_campaign/check_coupon`. `account_view` in
[`../../services/account_view.py`](../../services/account_view.py) projects
current plan and memory state, and `api/accounts.py` owns scoped selection,
filtering, and background operation progress.

## Scope

- Query regional Plus and Business monthly pricing and account promotional
  eligibility on demand for one account or a scoped selection (`explicit`,
  `filter`, or `all`).
- Route upstream queries through each Upstream Account's existing credentials,
  fingerprint, and configured Proxy Reference.
- Persist the last confirmed pricing and promotion snapshot and latest operation
  outcome in the existing Account Repository record without overwriting prior
  confirmed snapshots when a later refresh fails.
- Project ready-to-render status labels, tones, regional currency labels, Plus
  and Business monthly pricing strings, promotional eligibility labels, and
  sanitized diagnostics in `account_view`.
- Filter accounts by `pricing_state` (`all | promo | standard | unknown`) across
  list pagination, selection preview, batch operations, and filtered export.
- Render compact status pills with HoverCard details in both table and card
  views on the Accounts page, plus single and bulk query triggers reusing the
  existing operation progress drawer.

## Non-goals

- Do not automatically query upstream pricing or coupons during account list
  rendering or ordinary quota synchronization.
- Do not create Stripe checkout sessions, initiate payments, redeem coupons, or
  mutate upstream billing state.
- Do not add account registration automation or anti-bot bypass components.
- Do not introduce a new database table or separate persistence repository.

## Domain language

Uses [`../../CONTEXT.md`](../../CONTEXT.md) terms (`Upstream Account`,
`Upstream Credentials`, `Account Processing Concurrency`, `Proxy Reference`,
`Application Database`, `Account Repository`) and introduces:

- **Upstream Account Pricing Snapshot**: The last confirmed regional Plus and
  Business monthly pricing configuration and promotional coupon/offer
  eligibility observed for an Upstream Account through its configured egress,
  together with its confirmation time. Independent of the latest pricing query
  error state.

## Unique owners

| Concern | Authoritative owner | Interface consumed by others | Forbidden mirror or fallback |
| --- | --- | --- | --- |
| Upstream pricing and coupon protocol | `OpenAIBackendAPI` | `get_account_pricing_snapshot` | Router-side or frontend HTTP calls |
| Bounded concurrency, token renewal, CAS persistence | `AccountService` | `refresh_account_pricing` | Separate worker pool or unguarded writes |
| Stored snapshot | Account Repository | Existing `accounts.data` JSON record | New SQL table or separate repository |
| Business state, labels, tones, formatted prices, allowed action | `services/account_view.py` | `account_row`, `account_detail`, `account_pricing_state` | Frontend currency/promo classification |
| Filtered membership and admission | `api/accounts.py` | `GET /api/accounts`, `POST /api/accounts/selection-preview`, `POST /api/accounts/pricing` | Page-only filtering |
| Operation progress and events | `AccountService` and `account_operation_events` | `GET /api/accounts/operations/{progress_id}` | Synthetic frontend completion |
| Filter state, selection, polling, and responsive rendering | Accounts runtimes and `AccountPricingStatus.vue` | `accountsApi`, `nanocat-ui` `HoverCard` and `StatusPill` | Competing overlay or scroll owners |

## Backend Modules and Interfaces

- `OpenAIBackendAPI.get_account_pricing_snapshot(account_id, *, timeout_secs)`:
  1. Reads `/backend-api/me` (falling back to `cf-ipcountry` / `US`) to resolve
     the 2-letter billing country code.
  2. Reads `/backend-api/accounts/check/v4-2023-04-27` to obtain account
     feature gates (such as `pricing_rollout_gate` and `plus_intro_offer` flags).
  3. Reads `/backend-api/checkout_pricing_config/configs/{country}` (falling
     back to `/backend-anon/checkout_pricing_config/configs/{country}` when
     needed, and falling back to `US` when a regional `pricing_rollout_gate` is
     present and absent from non-empty account features) to extract currency,
     Plus monthly price, Business standard/premium monthly seat prices, and
     regional promo definitions.
  4. Reads `/backend-api/promo_campaign/check_coupon?coupon=team-1-month-free&is_coupon_from_query_param=false`
     (and best-effort `plus-1-month-free`) to determine account-level coupon
     eligibility (`eligible`, `redeemed`, `ineligible`).
- `AccountService.refresh_account_pricing(account_ids, progress_id=..., finalize_progress=...)`:
  Uses `account_processing_slot()`, `ensure_access_token`, per-account active
  guard, and credential/operation CAS checks before persisting `pricing_snapshot`,
  `pricing_checked_at`, and `pricing_operation_*`.
- `POST /api/accounts/pricing`:
  Accepts `AccountOperationRequest`, resolves fixed target IDs once at
  admission, rejects empty targets with HTTP 400, requires administrator
  authorization, and returns `{progress_id, target_ids, errors}`.
- `GET /api/accounts`, `AccountSelectionScope`:
  Accept `pricing_state: all | promo | standard | unknown`.

## Frontend interaction and responsive behavior

- Toolbar adds a `GroupedSelectMenu` for `pricingFilter` (`优惠：全部`,
  `优惠：有优惠`, `优惠：标准价`, `优惠：未查询`).
- Table view adds a `报价 / 优惠` column rendering `AccountPricingStatus.vue`;
  card view adds a `报价 / 优惠` row below `记忆`.
- `HoverCard` displays billing region/currency, Plus monthly quote and promo
  status, Business monthly quote and `team-1-month-free` eligibility, last
  checked timestamp, and sanitized latest operation diagnostics when failed.
- Single-row `更多` menu and toolbar `批量处理` menu add `查询套餐与优惠` /
  `批量查询套餐与优惠`, reusing confirmation and `AccountOperationDrawer`.
- `TableShell` retains horizontal scroll containment within the table region
  without document-level horizontal overflow on desktop or mobile viewports.

## Persistence impact

- Authoritative store: existing `Account Repository` (`accounts.data` JSON).
- No SQL schema migration is required. Imported or unqueried accounts default to
  `pricing_state = "unknown"` without backfill writes.
- Account export (`export_accounts`) continues exporting only portable
  credential fields and strips internal pricing snapshot metadata.

## Concurrency, security, and failure behavior

- Reuses `Account Processing Concurrency`; storage locks are never held across
  network requests.
- Each upstream response is size-bounded (<= 1 MiB) and time-bounded within a
  per-account 60s deadline; `allow_redirects=False` prevents unexpected
  cross-origin redirects.
- HTTP 401 raises `InvalidAccessTokenError`; failed queries record sanitized
  diagnostics in `pricing_operation_*` while preserving any previously confirmed
  `pricing_snapshot` and `pricing_checked_at`.
- Access Tokens, Refresh Tokens, proxy credentials, and raw account payloads are
  never emitted in operation events or error messages.

## Acceptance criteria

- [x] `OpenAIBackendAPI.get_account_pricing_snapshot` parses regional Plus and Business monthly prices, rollout gates, and `team-1-month-free` / Plus promo states with bounded read-only requests.
- [x] `AccountService.refresh_account_pricing` enforces shared concurrency, CAS guards, safe error sanitization, and preserves prior confirmed snapshots on failure.
- [x] `GET /api/accounts`, selection preview, batch operations, and filtered export share `pricing_state` filtering (`all | promo | standard | unknown`).
- [x] Accounts table, cards, HoverCard, single menu, and bulk menu render backend-projected pricing/promotion states and execute progress-tracked queries without frontend business re-derivation.
- [ ] Desktop (`1280x720`) and mobile (`390x844`) layouts render without console errors or document-level horizontal overflow.

## Verification matrix

| Acceptance criterion | Verification level | Evidence required | Status |
| --- | --- | --- | --- |
| Protocol parsing, rollout fallback, coupon states, size/401 bounds | Unit/protocol tests | Mocked `OpenAIBackendAPI` pytest suite (`5 passed`) | passed |
| Concurrency, CAS guards, failure retention, sanitized events | Service/API contract tests | Isolated SQLite pytest suite (`5 passed`) | passed |
| `pricing_state` filter across list, preview, selection, and export | API + frontend runtime tests | Pytest + `node tests/account-pricing-runtime.mjs` | passed |
| Vue types, build, and responsive table/card/HoverCard UI | Build + browser check | `npm run build` passed; browser check skipped at user request for server verification | pending |
| User accepts visible Accounts page behavior | User acceptance | Explicit user confirmation on remote server | pending |

## Documentation and CHANGELOG impact

- Update [`../../CONTEXT.md`](../../CONTEXT.md), [`../maps/backend-map.md`](../maps/backend-map.md),
  [`../maps/frontend-map.md`](../maps/frontend-map.md),
  [`../control-panel-data-contract.md`](../control-panel-data-contract.md), and
  [`../../CHANGELOG.md`](../../CHANGELOG.md).

## ADR requirement

`not required` — retains ADR 0001 (backend owns control-panel semantics) and
ADR 0004 (Account Repository owns Upstream Account metadata in Application Database).

## Rollback

Remove the `/api/accounts/pricing` route, `pricing_*` projection fields, and
Accounts UI controls; existing `accounts.data` records remain valid JSON and
require no rollback migration.

## Unresolved questions

- None; user acceptance remains pending until verified by the user.
