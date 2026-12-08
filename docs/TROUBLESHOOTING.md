# Troubleshooting

Common problems and their solutions, restricted to issues that can actually occur in
this project. For a quick install-time reference, see also
[Getting Started §10](./GETTING_STARTED.md#10-common-installation-errors-and-solutions).

---

## 1. Installation & Workspace Issues

### `npm install` fails with `ERESOLVE unable to resolve dependency tree`

Peer dependency conflict in the workspace tree.

```bash
npm install --legacy-peer-deps
```

Then check whether the conflict comes from a real version mismatch worth fixing.

### `Cannot find module 'next'` (or other root dependency) during build

Dependencies were installed inside `apps/web` instead of the monorepo root, so the
hoisted tree is incomplete.

```bash
rm -rf apps/web/node_modules apps/server/node_modules
npm install          # from the repo root
```

There should be **one** `node_modules` at the repository root and none inside `apps/*`.

### Turbopack: `Could not find the Next.js package (next/package.json)`

Turbopack couldn't resolve the hoisted `next` package from the workspace. This is already
fixed by `turbopack.root` in `apps/web/next.config.ts` — if you moved directories,
verify that setting still points at the repository root:

```ts
turbopack: { root: path.join(__dirname, "../..") }   // adjust to actual layout
```

### `npm run dev` starts only one app / `wait: command not found`

The root `dev` script uses POSIX shell backgrounding (`&` + `wait`), which `cmd.exe`
doesn't support. Use two terminals instead:

```bash
npm run dev:web      # terminal 1 → :3000
npm run dev:server   # terminal 2 → :5000
```

Or run under WSL2 / Git Bash.

### Lockfile drift after adding a dependency

Always add dependencies from the **root** (or with `--workspace`):

```bash
npm install <pkg> --workspace apps/server
```

A single `package-lock.json` should exist at the root only. Nested lockfiles are legacy
and should not be recreated.

---

## 2. Environment Configuration Errors

### Server logs `Env not found`

`apps/server/.env` is missing or lacks `MONGODB_DATABASE_URL`. The server **warns and
keeps running** — requests will fail afterwards.

```bash
cp apps/server/.env.example apps/server/.env
# fill in values, then restart the server
```

The server loads `.env` relative to its own source file, so it works from any cwd.

### Env vars seem ignored in the browser (`NEXT_PUBLIC_*`)

`NEXT_PUBLIC_*` values are **inlined at build time**. Changing `.env.local` without
restarting (dev) or rebuilding (prod) has no effect:

```bash
npm run dev      # dev: restart is enough
npm run build    # prod: rebuild after changing env
```

### Auth works locally but breaks after deploying

- `BETTER_AUTH_URL` (web) and `CLIENT_SIDE_BASE_URL` (server) must both equal the
  canonical **HTTPS** web origin, no trailing slash.
- On Vercel the web app additionally pins `baseURL`/`trustedOrigins` to
  `https://equipment-rental-platform-sell.vercel.app` whenever `process.env.VERCEL` is
  set — so a stale `BETTER_AUTH_URL=http://localhost:3000` copied from dev can no longer
  cause `403 Invalid origin`. Set it correctly anyway (it is the documented value).
- `NEXT_PUBLIC_API_BASE_URL` must equal the API origin (no trailing slash).
- Mismatched pairs cause redirects to the wrong host or 401s everywhere.

---

## 3. Database Connection Failures

### `MongooseServerSelectionError` / `MongoServerSelectionError: connect ETIMEDOUT`

- Wrong host/user/password in `MONGODB_DATABASE_URL`.
- IP not allow-listed in Atlas (add `0.0.0.0/0` for dev or your current IP).
- Cluster asleep (Atlas M0 free tier pauses) — wake it in the Atlas dashboard.

### `Transaction numbers are only allowed on a replica set`

The Stripe webhook uses `client.startSession().withTransaction(...)`, which needs a
replica set. Standalone `mongod` fails here.

- Use **MongoDB Atlas** (any tier), or
- Run a single-node replica set locally (`replSetInitiate`).

Everything except webhook fulfillment works on a standalone server.

### Duplicate-key error on `user.email` at signup

The `user` collection has a **unique index on `email`**. The account already exists —
sign in instead, or use a different address.

### `Index creation notice:` warnings at startup

Non-fatal — index creation runs in the background and logs a warning on failure (e.g., on
a DB without index privileges). Check that the DB user has `createIndex` rights.

---

## 4. Authentication Problems

### `401 Invalid or expired token` on every authenticated call

Work through this list in order:

1. Is the header exactly `Authorization: Bearer <token>`? (middleware rejects anything else)
2. Can the **server** reach `${CLIENT_SIDE_BASE_URL}/api/auth/jwks`? Test from the server host:
   ```bash
   curl "$CLIENT_SIDE_BASE_URL/api/auth/jwks"
   ```
   If this fails, JWKS verification fails → 401. Fix `CLIENT_SIDE_BASE_URL`.
3. Is the token expired? Mint a fresh one (`GET /api/auth/token`) and retry.
4. Did you rotate `BETTER_AUTH_SECRET`? Existing tokens become invalid — sign in again.

### `401 Missing or invalid Authorization header`

The web action sent no token — `getJWTTokenServer()` returned `null` because there is no
session. Sign in first; check the browser is on the same origin as `BETTER_AUTH_URL`.

### `403 {"message":"Invalid origin"}` on sign-in / sign-up / any auth POST

Better Auth's origin/CSRF check rejected the browser's `Origin` header — the origin
isn't in `trustedOrigins` (configured in `src/lib/auth.ts`).

- **Production (Vercel):** `baseURL` and `trustedOrigins` are pinned to
  `https://equipment-rental-platform-sell.vercel.app` whenever `process.env.VERCEL` is
  set, so a stale dev value such as `BETTER_AUTH_URL=http://localhost:3000` copied into
  the Vercel project can no longer cause this. Redeploy after pulling this config.
- **Local:** only `http://localhost:3000` / `http://127.0.0.1:3000` are trusted.
  Browse from one of those origins.
- GET requests (e.g. `get-session`, `jwks`) skip the check — that's why only
  state-changing auth calls (sign-in/sign-up/sign-out) fail.
- Never "fix" this by disabling origin validation — add the exact origin instead.
- Note: better-auth's built-in rate limiter (active in production mode) returns
  `429` *before* the origin check when you retry too fast.

### `403 Forbidden: You do not have the required role…`

The token is valid but its `role` claim isn't in the route's allow-list. E.g., calling
`GET /users` (admin-only) with an owner token. Check your role in the dashboard profile;
an admin can change it via Users page → role selector.

### Google sign-in button does nothing / errors

- `BETTER_AUTH_GOOGLE_CLIENT_ID` / `SECRET` missing or empty (email/password still works).
- Redirect URI registered with Google must be exactly
  `https://<web-origin>/api/auth/callback/google`.
- Check browser console + server logs for the Better Auth error message.

### User promoted to admin but still sees the customer dashboard

Session cookie cache (7 days) may still hold the old role. Sign out and back in.

### Redirect loop between `/sign-in` and `/dashboard`

`BETTER_AUTH_URL` doesn't match the origin you're browsing (cookie set for another
origin). Make them identical.

---

## 5. CORS Errors

**Symptom:** browser console shows
`Access to fetch at 'http://localhost:5000/...' has been blocked by CORS policy`.

| Cause | Fix |
|---|---|
| Web origin not in `allowedOrigins` (`apps/server/src/app.js`) | Add it (it also comes from `CLIENT_SIDE_BASE_URL`) — redeploy the API |
| `CLIENT_SIDE_BASE_URL` unset → allow-list gets `undefined` | Set it in `apps/server/.env` |
| Calling the API from a different port/domain than expected | Align the origin or extend the allow-list |
| Preflight fails because of headers | The API declares `allowedHeaders: ["Content-Type", "Authorization"]` + explicit methods in `cors()` (`apps/server/src/app.js`); add new headers there |
| Preflight succeeds but the browser still blocks (cookie-auth symptoms) | Not applicable here — the API uses `Authorization: Bearer` (no `credentials`); don't enable `credentials` unless a cookie flow is actually added |

Fail-closed design: unknown origins get no CORS header at all (`callback(null, false)`),
so the fix is always **allow-listing**, never disabling CORS.

---

## 6. API Errors (by status)

| Status / message | Meaning | What to do |
|---|---|---|
| `400 Invalid equipment ID` / `Invalid user ID` | Path param isn't a valid ObjectId | Check the id string |
| `400 <field> is required` | Missing body field | Send all required fields (see API docs) |
| `400 Rental price must be a positive number` | `rentalPrice` not finite / ≤ 0 | Fix the value |
| `400 You cannot rent your own equipment` | Owner trying to book own listing | Business rule — use another account |
| `400 Not enough equipment available` | `quantity > availableQuantity` | Reduce quantity or wait for return |
| `400 Invalid rental dates` | Malformed, past, or inverted dates | `startDate ≤ endDate`, start ≥ today |
| `400 Equipment is not approved for rental` | Status ≠ `Approved` | Wait for admin approval |
| `404 Equipment not found or unauthorized` | Ownership filter didn't match | You're not the owner (or it doesn't exist) |
| `409 Equipment already added to favorites` | Duplicate favorite | Already saved |
| `401` / `403` | See [Authentication](#4-authentication-problems) | — |
| `500` with envelope | Unhandled error; details are in the **server logs** | Check API console; message is intentionally generic |

All API responses use the envelope `{ success, message, data, meta? }` — read `message`.

---

## 7. Build Failures

### `next build` fails on TypeScript errors

```bash
cd apps/web && npx tsc --noEmit
```

Fix reported type errors. Most common: a response shape changed but
`typescript/main.ts` wasn't updated.

### `next build` fails with "You are using a non-standard `NODE_ENV`"

Unset or correct `NODE_ENV` in the shell before building.

### `npm run lint` reports errors

```bash
npm run lint
```

Expected state: **0 errors**. There are 2 known pre-existing *warnings* (unused `router`
variables in `SignInForm.tsx` and `SignupForm.tsx`) — warnings don't fail the build.

### `npm test` fails

```bash
npm test
```

Runs `apps/server/test/*.test.js` with `node --test`. A failure usually means a behavior
change in `pagination.js`, `apiResponse.js`, `apiError.js`, or the auth middleware — the
tests encode those contracts.

### Vercel build fails: workspace/install errors

Set the project **root directory** to `apps/web` (or `apps/server`) and let the install
command run at the repo root so hoisting works. See [Deployment](./DEPLOYMENT.md#3-web-app-nextjs).

---

## 8. Deployment Failures

| Symptom | Likely cause | Fix |
|---|---|---|
| API deployed but all authenticated calls 401 | `CLIENT_SIDE_BASE_URL` not pointing at deployed web | Set exact web origin; confirm `/api/auth/jwks` returns keys |
| Webhook returns 400 in Stripe | Secret mismatch or body not raw | Verify `STRIPE_WEBHOOK_SECRET`; never move the webhook route after `express.json()` |
| Webhook 500s with "Transaction numbers…" | DB isn't a replica set | Use Atlas |
| Payment succeeded in Stripe but booking still `Pending` | Webhook not registered / failing | Check Stripe webhook deliveries log; fix and resend |
| Images 401/403 from ImageBB | Key missing or restricted | Set `NEXT_PUBLIC_IMAGEBB_API_KEY` before build |
| Page prerendered with wrong user | Layout missing `force-dynamic` | Add it to session-gated layouts (see `dashboard/layout.tsx`) |

---

## 9. Payments & Webhook Debugging

1. **Local:** `stripe listen --forward-to localhost:5000/payments/webhook` — the CLI
   prints the `whsec_...` to put in `STRIPE_WEBHOOK_SECRET`.
2. Watch API logs: the handler logs `🔥 WEBHOOK RECEIVED` and event type.
3. Verify in MongoDB after a test payment:
   - `bookings`: `paymentStatus: "Paid"`, `bookingStatus: "Confirmed"`, `paidAt` set
   - `equipments.availableQuantity` decremented by the booked quantity
   - `payments`: one document with the session id
4. Replaying an event is safe: the `paymentStatus === "Paid"` guard + `stripeSessionId`
   upsert make processing idempotent.

---

## 10. Getting Help

Collect this before asking for help (never paste secrets):

```bash
node -v && npm -v
npm ls --depth=0
git log --oneline -5
```

- Include the exact command run, full error output, and which app (web/server).
- Relevant in-repo docs: [Getting Started](./GETTING_STARTED.md),
  [API Documentation](./API_DOCUMENTATION.md),
  [Environment Variables](./ENVIRONMENT_VARIABLES.md),
  `apps/server/AGENTS.md`, `apps/web/AGENTS.md`.
