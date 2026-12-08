# Architecture

This document describes the actual architecture of the Equipment Rental Platform as
implemented in this monorepo.

## 1. Monorepo Architecture

The repository uses **npm workspaces** (no Turborepo, no pnpm). One root `package.json`
declares two workspaces and provides scripts that proxy into them.

```
Equipmet_Rental_Platform/
├── package.json                 # workspaces: apps/web, apps/server + root scripts
├── package-lock.json            # single lockfile for the whole repo
├── node_modules/                # single hoisted dependency tree
├── docs/                        # this documentation
└── apps/
    ├── web/                     # Next.js 16 frontend (workspace name: equipment-rental-platform)
    │   ├── src/
    │   │   ├── app/             # App Router pages + the Better Auth catch-all route
    │   │   ├── components/      # UI primitives (shadcn/ui) + domain components
    │   │   ├── lib/             # auth config, server actions, JWT helpers
    │   │   ├── config/          # typed env accessor (env-config.ts)
    │   │   └── typescript/      # shared TS types (main.ts)
    │   └── next.config.ts
    └── server/                  # Express 5 API (workspace name: equipment-rental-platform-server)
        ├── src/
        │   ├── server.js        # entry: connect Mongo → listen
        │   ├── app.js           # middleware + route mounts + error handler
        │   ├── config/          # env, db (collections + indexes), stripe
        │   ├── middleware/      # JWT verification + role guard
        │   ├── routes/          # routers grouped by domain
        │   └── utils/           # response, error, pagination helpers
        └── test/                # node:test suites
```

### Key monorepo facts

- **Single install:** `npm install` at the root; dependencies are hoisted to root `node_modules`.
- **No shared package:** there is no `packages/` directory. Shared *contract* lives in
  `apps/web/typescript/main.ts` (TypeScript types describing API payloads) and the JSON
  response envelope produced by the server.
- **Root scripts:** `dev`, `dev:web`, `dev:server`, `build`, `start:web`, `start:server`,
  `lint`, `test`.
- **Turbopack workspace root:** `apps/web/next.config.ts` sets `turbopack.root` to the
  repository root so Next.js can resolve the hoisted `next` package.

## 2. Overall System Diagram

```mermaid
flowchart TB
    subgraph Client["Browser"]
        UI["Next.js 16 App Router<br/>React 19 · Tailwind v4 · shadcn/ui"]
    end

    subgraph Web["apps/web — Next.js (port 3000)"]
        Pages["Pages & Server Components"]
        Actions["Server / Client Actions<br/>(src/lib/action/*)"]
        AuthRoute["/api/auth/[...all]<br/>Better Auth handler"]
        Session["Session cookie +<br/>JWT (better-auth jwt plugin)"]
    end

    subgraph Server["apps/server — Express 5 (port 5000)"]
        MW["helmet → CORS → morgan<br/>→ raw webhook → json body"]
        Routes["Routers: /equipments, /users,<br/>/payments, /favorites, /my-rentals,<br/>/all-rentals, /owner-*, /admin-action, /analytics"]
        AuthMW["checkAuthenticateUser (JWKS)<br/>verifyRole(...)"]
    end

    subgraph Data["MongoDB — equipment-rental-platform-db"]
        Collections[("equipments · user · bookings<br/>payments · favorites")]
    end

    subgraph External["External services"]
        JWKS["JWKS endpoint<br/>GET /api/auth/jwks (web app)"]
        Stripe["Stripe Checkout + Webhook"]
        ImgBB["ImageBB upload API"]
    end

    UI --> Pages
    Pages --> Actions
    Pages --> AuthRoute
    AuthRoute --> Session
    Actions -- "fetch + Bearer JWT" --> MW
    MW --> Routes
    Routes --> AuthMW
    AuthMW -- "jwtVerify via JWKS" --> JWKS
    Routes --> Collections
    Actions -- "redirect to Checkout" --> Stripe
    Stripe -- "signed webhook" --> MW
    Pages -- "image upload (client)" --> ImgBB
```

## 3. Frontend Architecture

- **Framework:** Next.js 16 App Router, React 19 (React Compiler enabled), Tailwind CSS v4,
  shadcn/ui (`base-nova` style on Base UI primitives). Design decisions are documented in
  `apps/web/AGENTS.md`.
- **Route groups:**
  - `(public)` — marketing/catalog pages (`/`, `/equipments`, `/equipments/[id]`, `/success`, `/cancel`, `/privacy`, `/terms`)
  - `(authentication)` — `/sign-in`, `/sign-up`
  - `dashboard` — role-gated dashboards with nested groups `(admin)`, `(owner)`, `(customer)`
  - `api/auth/[...all]` — Better Auth handler (the only API route in the web app)
- **Data access:** pages call *actions* in `src/lib/action/**`. Each action fetches the
  Express API with `NEXT_PUBLIC_API_BASE_URL`, attaching `Authorization: Bearer <jwt>`
  via `getJWTTokenServer()` (server actions) or `getJWTTokenClient()` (browser actions).
  All fetches use `cache: "no-store"` — data is always fresh per request.
- **Shared types:** `apps/web/typescript/main.ts` defines `Equipment`, `UserType`,
  `PaginationMeta`, `AdminRental`, `HomeData`, request/response payloads, etc.
- **Env access:** everything goes through `src/config/env-config.ts` (no scattered
  `process.env` reads in components).

## 4. Backend Architecture

- **Framework:** Express 5 (ESM, `"type": "module"`), entry `src/server.js` → `src/app.js`.
- **Middleware order in `app.js` (significant):**
  1. `helmet()` — security headers
  2. `cors()` — allow-list origins, `credentials: true`
  3. `morgan("dev")` — request logging
  4. `POST /payments/webhook` with `express.raw()` — **must be mounted before `express.json()`**
     so Stripe signature verification receives the raw body
  5. `express.json()` — JSON body parsing for everything else
  6. Route mounts (flat mount paths, see below)
  7. Centralized error handler → JSON `{ success: false, message }`
- **Route mounts** (`src/app.js`):

  | Mount path | Router file |
  |---|---|
  | `/` | `routes/home.route.js` |
  | `/users` | `routes/user/user.route.js` |
  | `/add-equipment` | `routes/equipments/add-equipments.route.js` |
  | `/equipments` | `routes/equipments/get.equipment.route.js` |
  | `/update-user-role` | `routes/user/updateUserRole.route.js` |
  | `/update-equipment-status` | `routes/equipments/updateStatus.route.js` |
  | `/my-equipments` | `routes/equipments/my-equipment.route.js` |
  | `/payments` | `routes/booking/payment.route.js` |
  | `/payments/webhook` | `routes/booking/webhook.route.js` (raw body) |
  | `/my-rentals` | `routes/rentals/myRental.route.js` |
  | `/favorites` | `routes/favorite/favorite.route.js` |
  | `/all-rentals` | `routes/rentals/adminRental.route.js` |
  | `/admin-action` | `routes/equipments/action.admin.route.js` |
  | `/owner-action` | `routes/equipments/owner.action.route.js` |
  | `/owner-rentals` | `routes/rentals/ownerRental.route.js` |
  | `/analytics` | `routes/analytics/analytics.route.js` |

- **Response envelope:** every JSON response is produced by
  `sendAPIResponse(response, data, success, statusCode, message, meta?)` →
  `{ success, message, data, meta? }`. See [API Documentation](./API_DOCUMENTATION.md#response-envelope).
- **Database layer:** `src/config/db.js` exports the `client`, the database handle, and
  five collection handles (`equipment`, `user`, `bookings`, `payments`, `favorites`),
  plus `connectToDb()` which also creates indexes in the background. There is no ORM —
  queries use the MongoDB native driver directly.

## 5. API Communication

```
Web action (src/lib/action/*)
  → fetch(`${NEXT_PUBLIC_API_BASE_URL}${path}`, { headers: { Authorization: `Bearer ${jwt}` } })
    → Express router
      → checkAuthenticateUser  (verifies JWT against the web app's JWKS)
      → verifyRole("admin" | "owner" | "customer", ...)
      → handler (validation → MongoDB query → sendAPIResponse)
```

- The **web app owns authentication**; the **server only verifies tokens**. The server
  never sees passwords.
- Tokens are fetched per request: server actions use `auth.api.getToken()`; browser
  actions use `authClient.token()` (Better Auth JWT client plugin).

## 6. Authentication Flow

```mermaid
sequenceDiagram
    actor U as User
    participant W as Web app (Next.js)
    participant A as Better Auth (/api/auth/*)
    participant DB as MongoDB (user collection)
    participant S as API server (Express)
    participant J as JWKS (web app)

    U->>W: POST /sign-up or /sign-in (email + password)
    W->>A: better-auth handler
    A->>DB: create/verify user (role defaults to "customer")
    A-->>U: session cookie (JWT strategy, 7-day cookie cache)
    U->>W: visit /dashboard
    W->>A: auth.api.getSession()
    A-->>W: session user (role checked by requireRole)
    W->>S: fetch API with Authorization: Bearer &lt;jwt&gt;
    S->>J: GET /api/auth/jwks (remote JWKS, cached)
    J-->>S: public keys
    S->>S: jwtVerify(token) → request.user = payload
    S->>S: verifyRole(...allowedRoles)
    S-->>W: { success, message, data }
```

Details: [Authentication](./AUTHENTICATION.md) · [Authorization](./AUTHORIZATION.md)

## 7. Rental Workflow

```mermaid
sequenceDiagram
    actor C as Customer
    participant W as Web app
    participant S as API server
    participant DB as MongoDB
    participant ST as Stripe

    C->>W: open equipment detail (customer role required)
    C->>W: choose dates + quantity → "Book now"
    W->>S: POST /payments/stripe (equipmentId, startDate, endDate, quantity)
    S->>S: validate IDs, dates, Approved status,<br/>stock, not-owner, compute price server-side
    S->>DB: insert booking { bookingStatus: "Pending", paymentStatus: "Pending" }
    S->>ST: create Checkout Session (currency bdt, metadata.bookingId)
    S->>DB: save stripeSessionId on booking
    S-->>W: { checkoutUrl, bookingId }
    W->>ST: redirect customer to Checkout
    C->>ST: complete payment
    ST->>S: POST /payments/webhook (checkout.session.completed, signed)
    S->>S: verify stripe-signature (raw body)
    S->>DB: transaction: guard paymentStatus≠Paid →<br/>$inc availableQuantity → set Paid/Confirmed → upsert payment
    C->>W: /success?session_id=...
    Note over S,DB: requires a MongoDB replica set (transactions)
```

## 8. API Request Lifecycle

```mermaid
flowchart LR
    A[HTTP request] --> B[helmet]
    B --> C[CORS allow-list]
    C --> D[morgan log]
    D --> E{path is<br/>/payments/webhook?}
    E -- yes --> F[express.raw<br/>verify Stripe signature]
    E -- no --> G[express.json]
    F --> H[Router]
    G --> H
    H --> I{auth middleware<br/>on this route?}
    I -- yes --> J[checkAuthenticateUser<br/>Bearer + JWKS verify]
    J -->|401| X[401 JSON]
    J --> K[verifyRole]
    K -->|403| X
    I -- no --> L[Handler]
    K --> L
    L --> M[Validate input<br/>ObjectId.isValid, whitelist, types]
    M -->|400/404/409| X
    M --> N[MongoDB query]
    N --> O[sendAPIResponse<br/>200/201 + meta?]
    N -->|error| P[catch → 500 JSON]
    L --> Q[Unhandled throw]
    Q --> R[Central error handler<br/>app.js → JSON 500]
```

## 9. Error Handling

- **Handler convention:** every route wraps its logic in `try/catch` and returns an
  explicit numeric status through `sendAPIResponse` (e.g. `400`, `404`, `500`).
- **Central error handler:** `src/app.js` registers a final Express error middleware that
  converts any thrown error to `{ success: false, message }` with `error.statusCode`
  (number) or `500`. This guarantees JSON — never an HTML error page — for unhandled errors.
- **`ApiError`:** `src/utils/apiError.js` normalizes **both** argument orders
  (`(statusCode, message)` and the legacy `(message, statusCode)`), so `error.statusCode`
  is always a number and `error.message` always a string. Covered by
  `test/security.test.js`.
- **Webhook errors:** signature failure → `400`; processing failure → `500` JSON; other
  event types → `200 { received: true }` (Stripe retry semantics).

## 10. Configuration Management

| Concern | Web app | API server |
|---|---|---|
| Env file | `apps/web/.env.local` (Next.js auto-loads) | `apps/server/.env` (loaded by `src/config/env.js` relative to its own file) |
| Accessor | `src/config/env-config.ts` (`env.*`) | `src/config/env.js` (`env.*`) |
| Validation | none (values read lazily) | warns `Env not found` if `MONGODB_DATABASE_URL` missing; no fail-fast |
| Example | `apps/web/.env.example` | `apps/server/.env.example` |

Full list: [Environment Variables](./ENVIRONMENT_VARIABLES.md).
