# 🏗️ Equipment Rental Platform

A production-grade **equipment rental marketplace** where customers browse, book, and pay
for equipment online while owners manage listings and admins oversee the whole platform.

Full-stack monorepo: **Next.js 16** web application + **Express 5** REST API +
**MongoDB** + **Stripe Checkout**, unified with **npm workspaces**.

---

## 📑 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Screenshots](#screenshots)
- [Technology Stack](#technology-stack)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Core Modules](#core-modules)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Development Commands](#development-commands)
- [Build Commands](#build-commands)
- [Testing](#testing)
- [Demo Accounts](#demo-accounts)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Security](#security)
- [License & Support](#license--support)

---

## Overview

The Equipment Rental Platform is a three-role marketplace:

| Role | Can do |
|---|---|
| **Customer** | Browse the approved catalog, search/filter equipment, book & pay via Stripe, favorite items, track their rentals |
| **Owner** | Create/edit/delete their own listings, view bookings for their equipment, track earnings |
| **Admin** | Approve/reject listings, manage users & roles, view all rentals and platform analytics |

**How the pieces fit together:** the web app owns authentication (Better Auth issues
JWTs and publishes a JWKS endpoint); the API server only *verifies* those tokens —
it never sees passwords. Payments are created server-side through Stripe Checkout and
confirmed by a signature-verified webhook that atomically deducts stock and settles the
booking.

---

## Key Features

- 🔐 **Role-based access control** — `admin` / `owner` / `customer`, enforced at three layers (DB default, page guards, API middleware)
- 🔍 **Server-side pagination, search, filtering & sorting** across all list endpoints
- 💳 **Stripe Checkout payments** with a signed webhook, MongoDB transactions, and idempotent fulfillment
- 📋 **Equipment lifecycle** — owner submits → `Pending` → admin `Approved`/`Rejected` → public catalog
- ⭐ **Favorites** with a database-level unique constraint
- 📊 **Role-aware analytics dashboards** (revenue, bookings, category/status distributions, 6-month trends)
- 🖼️ **Image uploads** via ImageBB (equipment photos, avatars)
- 🌐 **Google OAuth** + email/password sign-in
- 🛡️ **Security hardening** — helmet, CORS allow-list, JWKS token verification, input whitelists, regex escaping, IDOR prevention
- 📱 **Responsive UI** — shadcn/ui design system, dark mode, motion design
- 🧪 **56 automated tests** (pagination, security, email verification, change password, integration)

---

## Screenshots

> **Screenshot placeholders** — images are not bundled with the repository. Capture them
> after `npm run dev`, save as PNG in `docs/assets/screenshots/`, then replace each
> cell below with a Markdown image tag pointing at that file.

| # | Screen | Route | What to capture |
|---|---|---|---|
| 1 | **Homepage** | `/` | Featured & recent equipment, platform stats |
| 2 | **Catalog** | `/equipments` | Search, filters, pagination controls |
| 3 | **Equipment detail** | `/equipments/[id]` | Booking widget (customer role) |
| 4 | **Customer dashboard** | `/dashboard/my-rentals` | Rentals list with status badges |
| 5 | **Owner dashboard** | `/dashboard/my-equipments` | Listings, approval states, earnings |
| 6 | **Admin dashboard** | `/dashboard` | Approvals, user management, analytics charts |
| 7 | **Sign-in / Sign-up** | `/sign-in` | Auth forms, Google login button |
| 8 | **Stripe Checkout** | *(external)* | Redirect flow (test mode) |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4 |
| UI | shadcn/ui (`base-nova` on Base UI), Lucide icons, Framer Motion, Sonner toasts |
| Backend | Express 5 (ESM), Node.js ≥ 20 |
| Database | MongoDB (native driver) — `equipment-rental-platform-db` |
| Auth | Better Auth (email/password + Google, JWT plugin, MongoDB adapter) |
| Payments | Stripe Checkout (redirect flow) + signed webhooks |
| Validation | Manual, explicit server-side validation with field whitelists |
| Testing | Node.js built-in test runner (`node:test`) |
| Tooling | npm workspaces, ESLint, nodemon, Turbopack |
| Hosting (as configured) | Vercel for both apps, MongoDB Atlas, Stripe |

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Browser["Browser"]
        UI["Next.js 16 App Router<br/>React 19 · Tailwind v4 · shadcn/ui"]
    end

    subgraph Web["apps/web — port 3000"]
        Pages["Pages & Server Components"]
        Actions["Server / Client Actions"]
        Auth["/api/auth/[...all]<br/>Better Auth + JWKS"]
    end

    subgraph Server["apps/server — port 5000"]
        API["Express API<br/>helmet · CORS · JWT verify · RBAC"]
    end

    subgraph DB[("MongoDB")]
        C[("equipments · user · bookings<br/>payments · favorites")]
    end

    subgraph External["External"]
        Stripe["Stripe Checkout + Webhook"]
        ImgBB["ImageBB"]
        Google["Google OAuth"]
    end

    UI --> Pages --> Actions
    Pages --> Auth
    Auth --> Google
    Actions -- "fetch + Bearer JWT" --> API
    API -- "JWKS verification" --> Auth
    API --> C
    Actions -- "redirect" --> Stripe
    Stripe -- "signed webhook" --> API
    Pages --> ImgBB
```

**Request lifecycle (authenticated API call):**
`action → fetch + Bearer JWT → helmet/CORS → checkAuthenticateUser (JWKS) → verifyRole → validation → MongoDB → { success, message, data, meta? }`

Full details, Mermaid diagrams (auth flow, rental workflow, request lifecycle):
**[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**

---

## Project Structure

```
Equipmet_Rental_Platform/
├── package.json                # npm workspaces root + all scripts
├── package-lock.json           # single lockfile
├── README.md                   # ← you are here
├── docs/                       # complete documentation (see Documentation below)
│   ├── README.md · GETTING_STARTED.md · ARCHITECTURE.md
│   ├── DATABASE.md · API_DOCUMENTATION.md · openapi.yaml
│   ├── AUTHENTICATION.md · AUTHORIZATION.md · SECURITY.md
│   ├── PAGINATION.md · ENVIRONMENT_VARIABLES.md
│   ├── DEVELOPMENT_GUIDE.md · DEPLOYMENT.md · TROUBLESHOOTING.md
│   ├── CONTRIBUTING.md · CHANGELOG.md · LICENSE.md
│   └── assets/database-erd.md
└── apps/
    ├── web/                    # Next.js frontend
    │   ├── src/app/            # routes: (public), (authentication), dashboard, api/auth
    │   ├── src/components/     # UI primitives + domain components
    │   ├── src/lib/action/     # API actions grouped by domain
    │   ├── src/lib/auth.ts     # Better Auth config
    │   ├── typescript/main.ts  # shared TypeScript types
    │   └── AGENTS.md           # UI/design-system rules
    └── server/                 # Express API
        ├── src/server.js       # entry point
        ├── src/app.js          # middleware + route mounts + error handler
        ├── src/routes/         # routers grouped by domain
        ├── src/middleware/     # JWT verification + role guard
        ├── src/config/         # env, database, stripe
        ├── src/utils/          # response, error, pagination helpers
        ├── test/               # node:test suites (56 tests)
        └── AGENTS.md           # API conventions
```

---

## Core Modules

| Module | Server routes | Web pages |
|---|---|---|
| **Auth** | *(verified only — JWKS)* | `/sign-in`, `/sign-up`, `/api/auth/[...all]` |
| **Catalog** | `GET /equipments`, `GET /equipments/:id` | `/`, `/equipments`, `/equipments/[id]` |
| **Owner listings** | `/add-equipment`, `/my-equipments`, `/owner-action/*`, `/equipments/my-equipment/:id` | `/dashboard/my-equipments`, `/dashboard/add-equipment` |
| **Admin moderation** | `/update-equipment-status`, `/admin-action/*`, `/equipments/all-equipments`, `/users`, `/update-user-role` | `/dashboard/equipments`, `/dashboard/users` |
| **Bookings & payments** | `POST /payments/stripe`, `POST /payments/webhook` | checkout redirect, `/success`, `/cancel` |
| **Rentals** | `GET /my-rentals`, `GET /owner-rentals`, `GET /all-rentals` | `/dashboard/my-rentals`, `/dashboard/my-equipment-rental`, `/dashboard/rentals` |
| **Favorites** | `POST/GET/DELETE /favorites` | `/dashboard/favorites` |
| **Analytics** | `GET /analytics/dashboard-stats` | dashboard home (per role) |
| **Profile** | `GET/PATCH /users/profile` | `/dashboard/profile` |
| **Home** | `GET /home-data` | `/` |

---

## Installation

**Prerequisites:** Node.js ≥ 20 · npm ≥ 9 · MongoDB connection string (replica set /
Atlas for payments) · Stripe test keys (optional for dev)

```bash
# 1. Clone
git clone <repository-url>
cd Equipmet_Rental_Platform

# 2. Install all workspace dependencies (one root node_modules)
npm install

# 3. Configure environment (never committed)
cp apps/web/.env.example apps/web/.env.local
cp apps/server/.env.example apps/server/.env
#    → edit both files, see docs/ENVIRONMENT_VARIABLES.md

# 4. Start both apps
npm run dev
```

- Web → <http://localhost:3000>
- API → <http://localhost:5000> (`GET /` returns a health message)

Detailed walkthrough, database setup, and troubleshooting:
**[docs/GETTING_STARTED.md](docs/GETTING_STARTED.md)**

---

## Environment Configuration

Each app reads its own env file — all values are placeholders in the examples; real
values are gitignored.

**`apps/web/.env.local`**

```bash
BETTER_AUTH_SECRET=<long-random-string>
BETTER_AUTH_URL=http://localhost:3000
MONGODB_DATABASE_URL=mongodb+srv://USER:PASS@cluster.mongodb.net/
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000
NEXT_PUBLIC_IMAGEBB_API_KEY=<your-imgbb-key>          # optional
BETTER_AUTH_GOOGLE_CLIENT_ID=<...>                    # optional (Google login)
BETTER_AUTH_GOOGLE_CLIENT_SECRET=<...>
```

**`apps/server/.env`**

```bash
PORT=5000
MONGODB_DATABASE_URL=mongodb+srv://USER:PASS@cluster.mongodb.net/
CLIENT_SIDE_BASE_URL=http://localhost:3000
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...                    # loaded, unused
STRIPE_WEBHOOK_SECRET=whsec_...
```

> ⚠️ `BETTER_AUTH_URL` (web) and `CLIENT_SIDE_BASE_URL` (server) must match exactly —
> the API fetches `/api/auth/jwks` from that origin to verify every token.

Full reference (purpose, required/optional, flow diagram):
**[docs/ENVIRONMENT_VARIABLES.md](docs/ENVIRONMENT_VARIABLES.md)**

---

## Development Commands

Run from the **repository root**:

| Command | Description |
|---|---|
| `npm run dev` | Start web (`:3000`) and server (`:5000`) together |
| `npm run dev:web` | Start only the Next.js dev server |
| `npm run dev:server` | Start only the Express server (nodemon watch) |
| `npm run lint` | ESLint for the web app (expected: 0 errors) |
| `npm test` | Server test suite (`node --test`, 56 tests) |

You can also `cd apps/<app>` and run that app's own scripts directly.

---

## Build Commands

| Command | Description |
|---|---|
| `npm run build` | Production build of the Next.js app |
| `npm run start:web` | Serve the production web build |
| `npm run start:server` | Run the API with plain `node` |

---

## Testing

```bash
npm test
```

Runs `apps/server/test/*.test.js` with Node's built-in test runner:

| Suite | Covers |
|---|---|
| `pagination.test.js` | Pagination parsing/defaults/clamping, `escapeRegex` sanitization |
| `security.test.js` | Role guard 403 paths, `ApiError` normalization, response envelope, booking & ownership constraints |
| `integration.test.js` | Filter-before-pagination semantics, sensitive-field exclusion projections |

Current status: **56 passing, 0 failing**. The web app has ESLint only
(`npm run lint` — 0 errors, 2 known pre-existing warnings).

---

## Demo Accounts

> **⚠️ Not pre-seeded.** The repository contains **no seed script**, and the database was
> inspected during documentation: the accounts below **do not currently exist**. Provision
> them first — see the full instructions in
> [docs/API_DOCUMENTATION.md § Demo Accounts](docs/API_DOCUMENTATION.md#demo-accounts).

**Dedicated demo credentials** (create via normal sign-up, then promote the role):

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@amin.com` | `Admin@1234` |
| Equipment Owner | `owner@owner.com` | `Owner@1234` |

**Provisioning (summary):**

1. Sign up at `/sign-up` with the credentials above — accounts are created as `customer`
   (the role field is **not** settable at signup).
2. Promote to `admin` / `owner` either from an existing admin's **Users** dashboard or
   directly in MongoDB:
   ```js
   db.user.updateOne({ email: "admin@amin.com" }, { $set: { role: "admin" } })
   ```

**Security requirements:**

- These are **demo-only** accounts — never real production administrators.
- The passwords are intentionally **not** hardcoded anywhere in source; accounts go
  through the normal signup flow.
- **Change both passwords before public/marketplace distribution.**
- Never reuse these addresses as real admin accounts.

---

## Deployment

Both apps deploy independently (configured for **Vercel**; see `apps/web/vercel.json`
and `apps/server/.vercel/`):

- **Live web:** <https://equipment-rental-platform-ochre.vercel.app/>
- **Live API:** <https://equipment-rental-platform-server-seven.vercel.app/>

```bash
# Per-app settings (monorepo)
#   root directory: apps/web   |  apps/server
#   install command: npm install   (runs at repo root)
#   web build: npm run build    ·    api start: npm start
```

**Deployment order:** web app first (it serves `/api/auth/jwks`), then set the API's
`CLIENT_SIDE_BASE_URL` to the web origin. Register the Stripe webhook at
`https://<api-domain>/payments/webhook` (`checkout.session.completed`) and put its
signing secret in `STRIPE_WEBHOOK_SECRET`. MongoDB must be a **replica set** (webhook
transactions).

Full guide + verification checklist + production troubleshooting:
**[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)**

---

## Documentation

Complete documentation lives in [`docs/`](docs/README.md):

| | |
|---|---|
| [Getting Started](docs/GETTING_STARTED.md) | Requirements, install, env, first run, common errors |
| [Architecture](docs/ARCHITECTURE.md) | Monorepo, frontend/backend design, Mermaid diagrams |
| [Database](docs/DATABASE.md) · [ER Diagram](docs/assets/database-erd.md) | Collections, fields, relationships, indexes |
| [API Documentation](docs/API_DOCUMENTATION.md) · [OpenAPI spec](docs/openapi.yaml) | Every endpoint with examples |
| [Authentication](docs/AUTHENTICATION.md) · [Authorization](docs/AUTHORIZATION.md) | Sessions, JWT/JWKS, RBAC, ownership rules |
| [Security](docs/SECURITY.md) | Implemented protections vs. recommended improvements |
| [Pagination](docs/PAGINATION.md) | Query params, metadata, filtering/search/sorting |
| [Environment Variables](docs/ENVIRONMENT_VARIABLES.md) | Every variable, purpose, required status |
| [Development Guide](docs/DEVELOPMENT_GUIDE.md) | Conventions, workflows, adding features |
| [Deployment](docs/DEPLOYMENT.md) | Production setup, verification, rollback |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Install, auth, CORS, API, build, deploy issues |
| [Contributing](docs/CONTRIBUTING.md) | Workflow, standards, PR checklist |
| [Changelog](docs/CHANGELOG.md) · [License](docs/LICENSE.md) | Release history · licensing status |

In-repo engineering notes: [`apps/server/AGENTS.md`](apps/server/AGENTS.md) (API) ·
[`apps/web/AGENTS.md`](apps/web/AGENTS.md) (UI design system).

---

## Security

**Implemented** (verified in source): JWT verification via JWKS (asymmetric — the API
never holds the signing secret) · role gates on every protected route · ownership filters
preventing IDOR · field whitelists preventing mass assignment · regex escaping preventing
ReDoS/injection · Stripe webhook signature verification with transactional, idempotent
fulfillment · helmet security headers · CORS allow-list (fail-closed, exact origins, no
wildcards) · explicit field projections keeping credentials out of responses · `.env`
files gitignored · central JSON error handler that never leaks stack traces · last-admin
demotion guard · `payments.stripeSessionId` unique index · Better Auth origin/CSRF
allow-list (`trustedOrigins`) pinning the production origin on Vercel.

**Not yet implemented:** rate limiting on the Express API (Better Auth's built-in limiter
covers `/api/auth/*` in production), audit logging, webhook-failure booking cleanup.
Full, honest breakdown:
**[docs/SECURITY.md](docs/SECURITY.md)** — read it before production launch, and work
through the [production checklist](docs/SECURITY.md#3-security-configuration-checklist-production).

---

## License & Support

**License:** no repository-wide license has been selected yet. `apps/server/package.json`
declares `ISC` (npm default, unconfirmed); the root and web manifests declare none. The
copyright holder must confirm a license before commercial distribution — see
**[docs/LICENSE.md](docs/LICENSE.md)**.

**Support:**

- 🐛 Bugs & feature requests → open a GitHub issue (reproduction steps + environment)
- 🔒 Security vulnerabilities → contact the maintainers privately, **not** a public issue
- 📖 Start with [docs/README.md](docs/README.md) or [Troubleshooting](docs/TROUBLESHOOTING.md)

---

<div align="center">

**Equipment Rental Platform** · Built with Next.js, Express, MongoDB & Stripe

[Documentation](docs/README.md) · [Getting Started](docs/GETTING_STARTED.md) · [API](docs/API_DOCUMENTATION.md)

</div>
