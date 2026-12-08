# Getting Started

This guide takes you from a fresh clone to a fully running local development environment.

## 1. System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| Node.js | 20.x | 22.x (LTS) |
| npm | 9.x (workspaces support) | 10.x+ |
| MongoDB | 6.x (standalone) | MongoDB Atlas (replica set required for payment webhook) |
| Stripe account | Test mode | Test mode with CLI for webhook forwarding |
| OS | Linux / macOS / Windows (WSL2 recommended on Windows) | — |

> **Important:** the Stripe payment webhook uses MongoDB **transactions**
> (`client.startSession().withTransaction`), which require a **replica set**. A standalone
> local `mongod` will fail at the webhook step — use MongoDB Atlas or run a single-node
> replica set locally. Everything else works on a standalone server.

## 2. Required Software

- **Git**
- **Node.js ≥ 20** (bundles npm) — verify with `node -v` and `npm -v`
- A **MongoDB** connection string (Atlas or local)
- A **Stripe** account (test keys) — optional for development if you skip payment flows

## 3. Clone the Repository

```bash
git clone <repository-url>
cd Equipmet_Rental_Platform
```

## 4. Install Dependencies (Monorepo Workspace)

This is an **npm workspaces** monorepo — a single install at the root provisions both apps:

```bash
npm install
```

This creates a hoisted `node_modules/` at the repository root and links both workspaces:

```
Equipmet_Rental_Platform/
├── apps/
│   ├── web/      ← Next.js frontend (workspace: equipment-rental-platform)
│   └── server/   ← Express API (workspace: equipment-rental-platform-server)
├── package.json  ← workspaces: ["apps/web", "apps/server"]
└── node_modules/ ← single, shared dependency tree
```

You do **not** need to run `npm install` inside `apps/web` or `apps/server`.

## 5. Configure Environment Variables

Each app reads its own environment file. Copy the examples and fill in real values:

```bash
# Frontend
cp apps/web/.env.example apps/web/.env.local

# Backend
cp apps/server/.env.example apps/server/.env
```

Then edit both files. Full reference: **[Environment Variables](./ENVIRONMENT_VARIABLES.md)**.

### Minimum configuration to boot

**`apps/web/.env.local`**

```bash
BETTER_AUTH_SECRET=generate-a-long-random-string
BETTER_AUTH_URL=http://localhost:3000
MONGODB_DATABASE_URL=mongodb+srv://USER:PASS@cluster.mongodb.net/
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000
NEXT_PUBLIC_IMAGEBB_API_KEY=your-imgbb-key        # optional until you upload images
BETTER_AUTH_GOOGLE_CLIENT_ID=                      # optional until you enable Google login
BETTER_AUTH_GOOGLE_CLIENT_SECRET=
```

**`apps/server/.env`**

```bash
PORT=5000
MONGODB_DATABASE_URL=mongodb+srv://USER:PASS@cluster.mongodb.net/
CLIENT_SIDE_BASE_URL=http://localhost:3000
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

> Both apps connect to the **same MongoDB database** (`equipment-rental-platform-db`).
> The server loads `apps/server/.env` by a path relative to its own source file, so it
> works regardless of your current working directory.

## 6. Database Setup

No manual schema creation is required — MongoDB is schemaless and the server creates its
indexes automatically on startup (`src/config/db.js → createIndexes()`):

- `equipments`: `{status, createdAt}`, `{creatorEmail, createdAt}`
- `bookings`: `{userEmail, createdAt}`, `{equipmentId, createdAt}`
- `favorites`: `{userId, createdAt}`, `{equipmentId, userId}` (**unique**, sparse)

**Create your first users** by signing up through the UI at `http://localhost:3000/sign-up`.
New accounts are created with the `customer` role by default (the role field is not
client-input). See [Demo Accounts](./API_DOCUMENTATION.md#demo-accounts) for how to
provision an admin or owner account.

## 7. Start the Development Servers

From the repository root, run both apps at once:

```bash
npm run dev
```

Or run them separately in two terminals:

```bash
npm run dev:web     # Next.js → http://localhost:3000
npm run dev:server  # Express  → http://localhost:5000
```

### Verify the backend

```bash
curl http://localhost:5000/
# → <h1>Express server is running..</h1>

curl http://localhost:5000/home-data
# → { "success": true, "message": "Homepage data fetched successfully", "data": { ... } }
```

### Verify the frontend

Open [http://localhost:3000](http://localhost:3000) — the homepage renders with data from
`GET /home-data`.

## 8. Production Build

```bash
npm run build       # Next.js production build (apps/web)
npm run start:web   # serve the production build
npm run start:server # run the API with plain node
```

## 9. Run Tests

```bash
npm test            # runs the server test suite (node:test)
```

The suite covers pagination utilities, regex sanitization, role-based access control,
`ApiError` normalization, response formatting, and booking-security constraints
(31 tests).

## 10. Common Installation Errors and Solutions

| Error | Cause | Solution |
|---|---|---|
| `ERESOLVE unable to resolve dependency tree` | Conflicting peer dependencies | Use `npm install --legacy-peer-deps`, then report the conflict |
| `Cannot find module 'next'` when building | Dependencies installed inside `apps/web` instead of the root | Delete `apps/web/node_modules` and run `npm install` at the repo root |
| Turbopack: `Could not find the Next.js package (next/package.json)` | Workspace root not configured | Ensure `turbopack.root` in `apps/web/next.config.ts` points to the repository root (already configured) |
| `Env not found` printed by the server | `apps/server/.env` missing or empty | Create it from `apps/server/.env.example` (the server only warns; it does not crash) |
| `MongoServerError: Transaction numbers are only allowed on a replica set` | Standalone MongoDB + webhook | Use Atlas or a replica set (see §1) |
| `401 Invalid or expired token` from API calls | JWKS fetch failing or stale token | Confirm `CLIENT_SIDE_BASE_URL` (server) and `BETTER_AUTH_URL` (web) both point at the running frontend, then sign in again |
| Port already in use (`3000` / `5000`) | A previous dev server is still running | `lsof -i :3000` (or `:5000`) and stop the process, or change `PORT` |
| `npm run dev` starts only one app | Shell backgrounding issue | Run `npm run dev:web` and `npm run dev:server` in separate terminals |
| Windows: `&` / `wait` not recognized in `npm run dev` | `cmd.exe` instead of a POSIX shell | Use the two-terminal approach above, or run under WSL2/Git Bash |

## Next Steps

- Read [Architecture](./ARCHITECTURE.md) to understand how requests flow through the system.
- Read [Authentication](./AUTHENTICATION.md) before touching anything related to users or tokens.
- Look up endpoints in [API Documentation](./API_DOCUMENTATION.md).
