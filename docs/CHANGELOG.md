# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the
project uses [Semantic Versioning](https://semver.org/) for version numbering.

> **Note on versioning:** the repository contains no tagged releases yet, so there are
> no historical version entries below. The first release should be published as
> `v1.0.0` (or `v0.1.0` if you prefer to signal API instability) by tagging the root
> commit and populating the sections below from Git history at that point.

---

## [Unreleased]

### Added

#### Monorepo migration

- Repository restructured into an **npm workspaces** monorepo with `apps/web`
  (Next.js 16) and `apps/server` (Express 5).
- Root `package.json` with unified scripts: `dev`, `dev:web`, `dev:server`, `build`,
  `start:web`, `start:server`, `lint`, `test`; `engines.node >= 20`.
- Single root `package-lock.json` with a fully hoisted `node_modules`
  (nested lockfiles removed; still preserved in the inner repositories' git history).
- Root `.gitignore` and root `README.md`.
- `nodemon` added as a server devDependency (previously relied on a global install).
- `turbopack.root` set in `apps/web/next.config.ts` so Turbopack resolves the hoisted
  `next` package from the workspace.
- Documentation package under `docs/` (architecture, API, database, security, and more).

#### API pagination

- Reusable `parsePaginationParams` / `getMeta` utility
  (`apps/server/src/utils/pagination.js`) with default page `1`, default limit
  `10` (`12` for the public catalog), and `maxLimit` clamping at `100`.
- Server-side pagination (`page`, `limit`, `meta`) on: `GET /equipments`,
  `GET /equipments/all-equipments`, `GET /my-equipments`, `GET /users`,
  `GET /my-rentals`, `GET /all-rentals`, `GET /owner-rentals`, `GET /favorites`.
- `escapeRegex()` sanitization of all user-supplied search strings (regex/ReDoS
  injection prevention).
- Deterministic default sort (`createdAt` desc + `_id` tie-break) to prevent page drift.

#### Testing & quality

- Server test suite using Node's built-in test runner (`node --test`):
  - `test/pagination.test.js` — pagination parsing, clamping, regex escaping.
  - `test/security.test.js` — role guard (403 paths), `ApiError` normalization,
    response envelope, booking/ownership security constraints.
  - `test/integration.test.js` — filter/pagination semantics, sensitive-field
    exclusion projections.
- Root `npm test` script wiring the server suite.

### Changed

- `ApiError` constructor now normalizes **both** `(statusCode, message)` and legacy
  `(message, statusCode)` argument orders so `statusCode` is always numeric.
- Centralized JSON error handler registered in `apps/server/src/app.js` (unhandled
  errors return the `{ success, message, data }` envelope, never HTML).
- User listing (`GET /users`) and profile endpoints restricted to explicit field
  projections (credentials/tokens excluded).
- Admin rentals listing populates customer/owner info per page slice only
  (avoids full-collection population).
- `apps/server/AGENTS.md`, `apps/web/README.md` updated for the monorepo layout.

### Security

- Search input escaping (`escapeRegex`) across all searchable endpoints.
- Mass-assignment protection via field whitelists on equipment create/update and
  role/status changes.
- Ownership filters (`creatorEmail` / `userId` / `userEmail`) on all per-user
  resource routes (IDOR prevention).
- Stripe webhook: raw-body signature verification, transactional fulfillment,
  idempotency guards (`paymentStatus` check + `stripeSessionId` upsert).
- Server-enforced `status: "Pending"` on equipment creation; `role` not settable at
  signup (`input: false`).

### Known limitations (documented, not yet fixed)

- No rate limiting on the **Express API** (Better Auth's built-in limiter does cover
  `/api/auth/*` in production mode).
- No audit logging for role changes/approvals.
- Payment session creation is not transactionally bound to the initial booking insert
  (a Stripe failure can leave a `Pending` booking behind).

> Resolved after this list was first written: unique index on
> `payments.stripeSessionId` (`database/migrations/002_create_indexes.js`); last-admin
> demotion guard in `PATCH /update-user-role/:id`; lint warnings cleaned up
> (`npm run lint` → 0 warnings); production auth origin pinned via `trustedOrigins`
> (fixes `403 Invalid origin` on Vercel).

See [Security — recommended improvements](./SECURITY.md#2-recommended-future-improvements-not-yet-implemented)
for the full list.

---

## How to cut a release

1. Move `Unreleased` items into a new version section with today's date:
   `## [1.0.0] - 2026-11-22`.
2. Update `version` in the root `package.json` (and app manifests if you version them).
3. Commit, tag, and push:
   ```bash
   git tag -a v1.0.0 -m "Equipment Rental Platform v1.0.0"
   git push origin main --tags
   ```
4. Add a GitHub Release generated from the changelog section.
