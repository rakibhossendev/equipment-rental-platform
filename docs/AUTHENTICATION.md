# Authentication

The platform uses **Better Auth** in the web application as the single identity provider.
The Express API never handles passwords — it only **verifies JWTs** issued by the web app.

> Design rule (see `apps/server/AGENTS.md`): **don't add login or token issuance to the
> API server.** Auth is owned by the client app.

---

## 1. Components

| Component | Location | Responsibility |
|---|---|---|
| Better Auth core | `apps/web/src/lib/auth.ts` | Session store (MongoDB adapter), email/password + Google providers, JWT plugin |
| Auth route handler | `apps/web/src/app/api/auth/[...all]/route.ts` | Exposes all `/api/auth/*` endpoints (GET + POST) |
| Browser client | `apps/web/src/lib/auth-client.ts` | `signIn`, `signUp`, `signOut`, `useSession`, `authClient.token()` |
| Session guard (SSR) | `apps/web/src/lib/core/server.ts` → `requireRole()` | Redirects unauthenticated/incorrect-role users |
| Token helpers | `apps/web/src/lib/jwt/getJwtTokenServer.ts`, `getTokenClient.ts` | Obtain the Bearer token for API calls |
| API verification | `apps/server/src/middleware/auth.js` | `checkAuthenticateUser` (JWKS) + `verifyRole()` |

**Configuration** (`apps/web/src/lib/auth.ts`):

- **Database:** `mongodbAdapter` on the shared `equipment-rental-platform-db`.
- **Providers:** email/password (`emailAndPassword.enabled: true`) and Google
  (`socialProviders.google`, needs `BETTER_AUTH_GOOGLE_CLIENT_ID`/`SECRET`).
- **JWT plugin:** `jwt()` — enables token minting and JWKS publishing.
- **Session:** cookie cache enabled, strategy `jwt`, `maxAge` = 7 days.
- **Role field:** `user.additionalFields.role` with
  `type: ["admin", "customer", "owner"]`, **`input: false`**, `defaultValue: "customer"`.

  Because `input: false`, the role **cannot be set during signup** — every new account is
  a `customer` until an admin promotes it (see [Authorization](./AUTHORIZATION.md)).

- **Origin / baseURL:** the auth server is hosted by this app (`/api/auth/[...all]`), so
  the auth origin is the **frontend** origin. When `process.env.VERCEL` is set,
  `baseURL` + `trustedOrigins` are pinned to
  `https://equipment-rental-platform-sell.vercel.app` (a stale
  `BETTER_AUTH_URL=http://localhost:3000` is ignored in production). Outside Vercel,
  `baseURL` comes from `BETTER_AUTH_URL` and the trusted origins are
  `http://localhost:3000` / `http://127.0.0.1:3000`. The browser client
  (`auth-client.ts`) calls same-origin `/api/auth/*` and sets no `baseURL`.

---

## 2. Registration

**Endpoint:** `POST /api/auth/sign-up/email` (web app)

Used by `apps/web/src/app/(authentication)/_components/SignupForm.tsx`:

```ts
await signUp.email({
  name, email, password,
  image: profileImageUrl,     // optional, ImageBB URL
  callbackURL: "/dashboard"
})
```

**Client-side password policy** (`src/lib/utils/verify-password.ts`) — enforced before
the request is sent:

- at least 6 characters
- at least one uppercase letter
- at least one lowercase letter
- confirmation must match

> The server-side minimum is Better Auth's own default; the rules above are the ones the
> UI actually applies.

**What happens:**

1. Better Auth creates the user in the `user` collection with `role: "customer"`
   (the default — clients can't override it).
2. Credentials are stored by Better Auth (hashed) — never exposed to the API server.
3. A session cookie is set; the browser lands on `/dashboard`.

**Google signup/login:** `signIn.social({ provider: "google", callbackURL: "/dashboard" })`
— new Google users also receive the default `customer` role.

---

## 3. Login

**Endpoint:** `POST /api/auth/sign-in/email`

```ts
await signIn.email({ email, password, rememberMe: true })
```

On success:

- A session is created (`session` collection) and a session cookie is set.
- The client redirects to `/dashboard`, where `requireRole(...)` renders the correct
  role-specific dashboard.

**Logout:** `POST /api/auth/sign-out` (used via `authClient.signOut()`), which clears the
session/cookie client-side.

---

## 4. Session Management

- **Session check (SSR):** `auth.api.getSession({ headers })` — used by
  `requireRole()` in dashboard layouts and by the equipment detail page.
- **Cookie cache:** enabled with JWT strategy, 7 days — repeated `getSession` calls are
  served from the cached cookie instead of a database hit.
- **Layouts are dynamic:** `apps/web/src/app/dashboard/layout.tsx` sets
  `export const dynamic = "force-dynamic"` so sessions are evaluated **per request**,
  never baked in at build time.

---

## 5. JWT Handling

The Better Auth **JWT plugin** mints JSON Web Tokens that the Express API accepts.

**Obtaining a token:**

| Context | Helper | Underlying call |
|---|---|---|
| Server actions / RSC | `getJWTTokenServer()` | `auth.api.getToken({ headers })` |
| Browser code | `getJWTTokenClient()` | `authClient.token()` |

**Claims used by the API** (read in `apps/server/src/middleware/auth.js` and handlers):

| Claim | Use |
|---|---|
| `sub` | User `_id` (string) — profile lookups, `favorites.userId` |
| `email` | Identity join key — `creatorEmail`, `userEmail`, ownership filters |
| `role` | `admin` \| `owner` \| `customer` — consumed by `verifyRole()` |

**Transport:** every API call from the web app attaches
`Authorization: Bearer <token>`.

---

## 6. Token Verification (API side)

`checkAuthenticateUser` in `apps/server/src/middleware/auth.js`:

```
1. Require an Authorization header starting with "Bearer "   → else 401
2. Strip the prefix → token
3. jwtVerify(token, JWKS)  where JWKS = createRemoteJWKSet(
     new URL(`${CLIENT_SIDE_BASE_URL}/api/auth/jwks`)
   )
4. Success → request.user = decoded payload → next()
   Failure → 401 "Invalid or expired token"
```

Key properties:

- **Asymmetric verification** — the API holds only *public* keys fetched from the web
  app's JWKS endpoint (`GET /api/auth/jwks`). It never sees the signing secret.
- **Remote JWKS** is created once at module load and cached by `jose`
  (`createRemoteJWKSet` refreshes on unknown key ids).
- **`CLIENT_SIDE_BASE_URL` must be correct** on the server: if it points at the wrong
  origin, JWKS fetches fail and *every* authenticated request returns 401.

---

## 7. Auth Error Responses

| Status | `message` | When |
|---|---|---|
| `401` | `Missing or invalid Authorization header` | No header, or not `Bearer …` |
| `401` | `Invalid or expired token` | Signature/exp/JWKS failure |
| `401` | `Unauthorized user` / `Unauthorized access` | Valid token but missing `email`/`role` claim the handler needs |
| `403` | `Forbidden: You do not have the required role…` | Role check failed (see [Authorization](./AUTHORIZATION.md)) |
| `403` | `Invalid origin` (`INVALID_ORIGIN`) | Better Auth origin/CSRF check: the request's `Origin` isn't in `trustedOrigins` (see §1 “Origin / baseURL”) |

All are returned in the standard envelope:

```json
{ "success": false, "message": "Invalid or expired token", "data": null }
```

---

## 8. Security Properties (verified in source)

- ✅ Passwords never reach the API server — verification is entirely Better Auth's.
- ✅ Role is not client-settable at signup (`input: false`).
- ✅ API verifies signatures with public keys (JWKS), not a shared secret.
- ✅ Tokens expire (JWT `exp` enforced by `jwtVerify`).
- ✅ State-changing auth POSTs are origin-checked by Better Auth (CSRF/origin
  middleware) against an **explicit** allow-list — exact production origin on Vercel,
  localhost outside Vercel; never a `*` wildcard. GETs (`get-session`, `jwks`) skip it
  by design.
- ✅ Profile responses use explicit projections — credential/token fields are never returned.
- ⚠️ No refresh-token rotation flow beyond Better Auth's session handling.
- ⚠️ The **Express API** has no rate limiting yet — but Better Auth's built-in limiter
  **is** active on `/api/auth/*` in production mode (returns `429` + `X-Retry-After`;
  observed during regression testing). See [Security](./SECURITY.md).

---

## 9. Local Auth Flow Checklist

1. `apps/web/.env.local`: set `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL=http://localhost:3000`,
   `MONGODB_DATABASE_URL`.
2. `apps/server/.env`: set `CLIENT_SIDE_BASE_URL=http://localhost:3000` (must match).
3. Start both apps (`npm run dev`).
4. Sign up at `http://localhost:3000/sign-up`.
5. Call any protected endpoint with a token:
   ```bash
   # from browser console on localhost:3000:
   const { data } = await fetch("/api/auth/token").then(r => r.json());
   fetch("http://localhost:5000/users/profile", {
     headers: { Authorization: `Bearer ${data.token}` }
   }).then(r => r.json()).then(console.log);
   ```
