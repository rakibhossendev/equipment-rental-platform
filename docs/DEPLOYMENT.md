# Deployment

This guide is based on the **actual project configuration**: both apps ship with Vercel
configuration (`apps/web/vercel.json` framework settings; `apps/server/.vercel/project.json`
from a previous Vercel deployment). The apps deploy **independently** — there is no
single-process deployment.

> Hosting assumption check: no Docker, PM2, Nginx, or CI workflow files exist in the
> repository. If you deploy elsewhere (Railway, Render, Fly.io, a VPS), the build steps
> below still apply; only the process/TLS handling differs.

---

## 1. Deployment Topology

```
                    ┌─────────────────────────────┐
 Browser ─────────► │  Web (Next.js)              │  Vercel project #1
   │                │  root directory: apps/web   │  :443 (HTTPS)
   │                └──────────────┬──────────────┘
   │                               │ fetch + Bearer JWT
   │                ┌──────────────▼──────────────┐
   │                │  API (Express)              │  Vercel project #2
   │                │  root directory: apps/server│
   │                └──────┬───────────────┬──────┘
   │                       │               │
   │              ┌────────▼──────┐  ┌─────▼──────┐
   │              │ MongoDB Atlas │  │ Stripe     │──► webhook → API /payments/webhook
   │              │ (replica set) │  │ Dashboard  │
   │              └───────────────┘  └────────────┘
   │
   └──► Better Auth session (cookie) + /api/auth/jwks served by the web app
```

**Ordering rule:** deploy the **web app first** (it serves `/api/auth/jwks`), then set
the API's `CLIENT_SIDE_BASE_URL` to the web app's final origin. If `CLIENT_SIDE_BASE_URL`
is wrong, every authenticated API call returns `401` because JWKS can't be fetched.

---

## 2. Prerequisites

- MongoDB **replica set** (Atlas M0+ qualifies) — required for the payment webhook's
  `withTransaction`.
- Stripe account with a webhook endpoint registered for `checkout.session.completed`.
- A domain (or two subdomains) for the web app; the API can be on any origin.
- ImageBB API key if you enable image uploads.

---

## 3. Web App (Next.js)

### Build settings

| Setting | Value |
|---|---|
| Framework preset | Next.js (see `apps/web/vercel.json`) |
| Root directory | `apps/web` (monorepo) |
| Build command | `npm run build` |
| Dev command | `npm run dev` |
| Install command | `npm install` (run at **repo root** so workspaces resolve) |
| Output | `.next` (default) |
| Node version | ≥ 20 |

`apps/web/vercel.json` also configures function limits (`app/api/**` maxDuration 30,
memory 1024) — keep it when deploying. It intentionally sets **no** `Access-Control-*`
headers: `/api/auth/*` is same-origin (the browser never needs CORS for it), and
Better Auth performs its own origin/CSRF validation server-side.

### Production environment variables (web)

Set all of these in the hosting dashboard (never commit values):

```bash
BETTER_AUTH_SECRET=<long random, different from dev>
BETTER_AUTH_URL=https://equipment-rental-platform-sell.vercel.app
MONGODB_DATABASE_URL=mongodb+srv://USER:PASS@cluster.mongodb.net/
NEXT_PUBLIC_API_BASE_URL=https://equipment-rental-platform-sell-back.vercel.app
BETTER_AUTH_GOOGLE_CLIENT_ID=<optional>
BETTER_AUTH_GOOGLE_CLIENT_SECRET=<optional>
NEXT_PUBLIC_IMAGEBB_API_KEY=<optional>
```

> Do **not** set `NEXT_PUBLIC_BETTER_AUTH_URL` (unused by this codebase — it would be a
> competing source of truth). `BETTER_AUTH_SECRET`, `MONGODB_DATABASE_URL`,
> `BETTER_AUTH_GOOGLE_*` and `STRIPE_SECRET_KEY` are server-side: never expose them via
> a `NEXT_PUBLIC_` prefix.

> `NEXT_PUBLIC_*` values are inlined **at build time** — they must be present when
> `npm run build` runs.

### Post-deploy (web)

1. Verify `https://equipment-rental-platform-sell.vercel.app/api/auth/jwks` returns a JSON key set.
2. Google OAuth redirect URI to register:
   `https://equipment-rental-platform-sell.vercel.app/api/auth/callback/google`.
3. Sign up / sign in works; dashboard redirects behave (`/sign-in`, `/unauthorized`).
4. **No `403 {"message":"Invalid origin"}`** on sign-in/sign-up: with `process.env.VERCEL`
   set, `apps/web/src/lib/auth.ts` pins `baseURL` + `trustedOrigins` to the production
   frontend origin (localhost is *not* trusted in a deployment).

---

## 4. API Server (Express)

### Build settings

| Setting | Value |
|---|---|
| Root directory | `apps/server` |
| Build command | *(none required — plain JavaScript)* |
| Start command | `npm start` → `node src/server.js` |
| Install command | `npm install` (repo root) |
| Node version | ≥ 20 |
| Port | from `PORT` env (default 5000); serverless hosts inject `PORT`/bind automatically |

The server is stateless apart from MongoDB — no build artifacts.

### Production environment variables (server)

```bash
MONGODB_DATABASE_URL=mongodb+srv://USER:PASS@cluster.mongodb.net/
CLIENT_SIDE_BASE_URL=https://equipment-rental-platform-sell.vercel.app  # exact web origin, no trailing slash
PORT=5000
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PUBLISHABLE_KEY=pk_live_...                # loaded but unused (optional)
```

### Stripe webhook setup (server)

1. In Stripe → Developers → Webhooks → add endpoint:
   `https://your-api-domain.com/payments/webhook`
2. Select event: **`checkout.session.completed`**.
3. Copy the signing secret into `STRIPE_WEBHOOK_SECRET`.
4. Local development: `stripe listen --forward-to localhost:5000/payments/webhook`.

> The webhook path must remain `/payments/webhook` and the route must stay mounted with
> `express.raw()` **before** `express.json()` in `src/app.js`.

---

## 5. CORS & Domain Configuration

CORS allow-list lives in `apps/server/src/app.js` (exact origins, no `*`):

```js
const normalizeOrigin = (value) => (typeof value === "string" ? value.trim().replace(/\/+$/, "") : undefined);

const allowedOrigins = [
    normalizeOrigin(env.CLIENT_SIDE_BASE_URL), // ← production web origin (trailing slash stripped)
    "http://localhost:3000",
    "http://127.0.0.1:3000",
];

app.use(cors({
    origin: (origin, callback) => {
        if (!origin || allowedOrigins.includes(normalizeOrigin(origin))) callback(null, true);
        else callback(null, false); // fail-closed: no CORS headers for unknown origins
    },
    allowedHeaders: [ "Content-Type", "Authorization" ],
    methods: [ "GET", "HEAD", "PUT", "PATCH", "POST", "DELETE", "OPTIONS" ],
    optionsSuccessStatus: 204,
    // credentials intentionally off — the API authenticates with Bearer JWTs, never cookies
}));
```

**For production:** set `CLIENT_SIDE_BASE_URL` to the exact web origin
(`https://equipment-rental-platform-sell.vercel.app`, no trailing slash). Requests from
unlisted origins are rejected fail-closed (`callback(null, false)`), which manifests in
the browser as a CORS error on every API call.

**Credentials stay disabled** — the API reads `Authorization: Bearer <JWT>` only, so
`credentials: true` is unnecessary; and credentials must never be combined with a
wildcard origin. Better Auth's own session cookies never cross origins (the auth API is
same-origin on the web app), so no cookie flow needs CORS credentials.

The CORS middleware runs before every route handler (top of `src/app.js`), so `OPTIONS`
preflights are answered without hitting the handlers; the Stripe webhook is mounted
after CORS but still before `express.json()` (raw-body requirement).

---

## 6. Database Configuration

- Single database: `equipment-rental-platform-db` (name hardcoded in both apps).
- Indexes create themselves at server startup (`createIndexes()`), backgrounded and
  idempotent — no manual index setup needed.
- Use a dedicated DB user with least privilege (`readWrite` on that database only).
- Enable TLS in the connection string (`?ssl=true` behavior is default on Atlas).
- **Replica set is mandatory** for payment webhooks (transactions).

---

## 7. Build Commands Summary

| Step | Command | Where |
|---|---|---|
| Install | `npm install` | repo root |
| Web build | `npm run build` | repo root (or `apps/web`) |
| Web serve | `npm run start:web` | repo root |
| API run | `npm run start:server` | repo root |
| Lint | `npm run lint` | repo root |
| Tests | `npm test` | repo root |

---

## 8. Deployment Verification Checklist

After deploying, verify in this order:

- [ ] `GET https://api-domain.com/` → HTML "Express server is running.."
- [ ] `GET https://api-domain.com/home-data` → `{ "success": true, ... }`
- [ ] `GET https://domain.com/api/auth/jwks` → JSON JWKS
- [ ] Sign up + sign in on the web app → `/dashboard` renders
- [ ] Sign-in POST from the web origin is **not** `403 INVALID_ORIGIN`
      (Better Auth origin check); an unknown origin still gets `403`
- [ ] `GET https://api-domain.com/equipments` → 200 with `meta` (public)
- [ ] Authenticated call (e.g. `/users/profile`) → 200, **not** 401
      (401 here ⇒ `CLIENT_SIDE_BASE_URL`/JWKS mismatch)
- [ ] CORS: browser call from the web origin succeeds; from an unknown origin fails
- [ ] Stripe test payment: checkout → success page → webhook logs → booking `Paid`,
      `availableQuantity` decremented, `payments` row inserted
- [ ] Webhook rejects a forged signature (400)
- [ ] Admin role change works; owner/customer dashboards show correct menus

---

## 9. Production Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Every API call `401 Invalid or expired token` | `CLIENT_SIDE_BASE_URL` wrong/unreachable → JWKS fetch fails | Set it to the exact web origin; confirm `/api/auth/jwks` is public |
| Auth POST (sign-in/sign-up) returns `403 {"message":"Invalid origin"}` | Better Auth origin/CSRF check: browser origin not in `trustedOrigins` (typically a stale `BETTER_AUTH_URL=http://localhost:3000` in the web project) | Redeploy the web app — `src/lib/auth.ts` pins `baseURL`/`trustedOrigins` to the production origin whenever `VERCEL` is set; also set `BETTER_AUTH_URL` to the production origin. Do not disable the check |
| CORS error in browser | Origin missing from `allowedOrigins` | Update `apps/server/src/app.js` allow-list + `CLIENT_SIDE_BASE_URL` |
| `400 Invalid webhook signature` | `STRIPE_WEBHOOK_SECRET` mismatch | Copy the secret from the Stripe dashboard endpoint |
| `Transaction numbers are only allowed on a replica set` | MongoDB standalone | Move to Atlas / replica set |
| `Env not found` in API logs | `MONGODB_DATABASE_URL` missing | Set it in the server env; restart |
| Images fail to upload | Missing/restricted `NEXT_PUBLIC_IMAGEBB_API_KEY` | Set at **build** time (inlined) |
| Google login fails | Wrong callback URI or missing secrets | `.../api/auth/callback/google`, set both Google env vars |
| Next.js can't resolve `next` package | Install ran inside `apps/web` | Install at repo root; keep `turbopack.root` in `next.config.ts` |
| Webhook processes but stock unchanged | Booking already `Paid` (idempotency guard) or stock &lt; quantity (transaction aborted) | Expected behavior; check logs |
| Page shows stale user role after promotion | 7-day cookie cache | Sign out/in; cookie cache maxAge is 7 days |

---

## 10. Rollback & Ops Notes

- **Web:** Vercel instant rollback to a previous deployment; env vars are per-deployment
  scope — verify them after rollback.
- **API:** redeploy previous commit; no migrations to reverse (MongoDB, additive only).
- **Data safety:** the webhook is the only writer of `Paid`/`Confirmed`/stock deduction —
  don't replay old events manually without checking `paymentStatus` first (the built-in
  idempotency guard protects you anyway).
- **Secrets rotation:** rotating `BETTER_AUTH_SECRET` invalidates all sessions (users
  must sign in again); rotating `STRIPE_WEBHOOK_SECRET` requires updating Stripe and the
  server env together.
