# Environment Variables

Complete inventory of every environment variable referenced in the monorepo, collected
from source (`apps/web/src/config/env-config.ts`, `apps/server/src/config/env.js`, and
all `process.env` usages). **No real values are included** — only placeholders.

> Env files are gitignored (`.env`, `.env.local`, `.env.*` at root and in both apps).
> Only `.env.example` files are committed.

---

## 1. Summary Table

| Variable | App | Required? | Example placeholder | Purpose |
|---|---|---|---|---|
| `BETTER_AUTH_SECRET` | web | **Required** | `generate-a-long-random-string` | Secret Better Auth uses to sign/encrypt sessions & tokens |
| `BETTER_AUTH_URL` | web | **Required** (local) | `http://localhost:3000` | Public base URL of the web app. On Vercel the auth server pins `baseURL`/`trustedOrigins` to the production origin instead (see §2) |
| `MONGODB_DATABASE_URL` | web | **Required** | `mongodb+srv://USER:PASS@cluster.mongodb.net/` | MongoDB connection for the Better Auth adapter |
| `NEXT_PUBLIC_API_BASE_URL` | web | **Required** | `http://localhost:5000` | Base URL of the Express API used by every server/client action |
| `BETTER_AUTH_GOOGLE_CLIENT_ID` | web | Optional* | `xxxx.apps.googleusercontent.com` | Google OAuth client id (*required for Google login) |
| `BETTER_AUTH_GOOGLE_CLIENT_SECRET` | web | Optional* | `GOCSPX-...` | Google OAuth client secret |
| `NEXT_PUBLIC_IMAGEBB_API_KEY` | web | Optional | `your-imgbb_api_key` | ImageBB upload key for equipment images & avatars |
| `RESEND_API_KEY` | web | **Required** (email OTP) | `re_xxxx` | Resend API key for 6-digit signup OTP verification codes (server-side only) |
| `STRIPE_SECRET_KEY` | web | Declared, **unused** | `sk_test_...` | Present in `env-config.ts` but not referenced elsewhere in web code |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | web | Declared, **unused** | `pk_test_...` | Present in `env-config.ts`; no `loadStripe` call exists (checkout is redirect-based) |
| `MONGODB_DATABASE_URL` | server | **Required** | `mongodb+srv://USER:PASS@cluster.mongodb.net/` | API's MongoDB connection (same database as web) |
| `CLIENT_SIDE_BASE_URL` | server | **Required** | `http://localhost:3000` | CORS allow-list origin, JWKS endpoint base, Stripe success/cancel URLs |
| `STRIPE_SECRET_KEY` | server | **Required** (payments) | `sk_test_...` | Stripe SDK initialization (`config/stripe.js`) |
| `STRIPE_WEBHOOK_SECRET` | server | **Required** (webhook) | `whsec_...` | Verifies `stripe-signature` on `/payments/webhook` |
| `STRIPE_PUBLISHABLE_KEY` | server | Loaded, **unused** | `pk_test_...` | Read into `env` object in `config/env.js`; not referenced by any handler |
| `PORT` | server | Optional | `5000` | API listen port; **defaults to `5000`** when unset |

---

## 2. Web Application (`apps/web`)

Env file: **`.env.local`** (recommended) or `.env` — loaded automatically by Next.js.
All access goes through `src/config/env-config.ts`.

### `BETTER_AUTH_SECRET` — Required

- **Purpose:** Cryptographic secret for Better Auth (session/JWT signing material).
- **Example:** `BETTER_AUTH_SECRET=` ← put a long random value here (`openssl rand -base64 32`).
- **Used by:** `src/lib/auth.ts` (via Better Auth's internal env read).
- **Notes:** Rotating it invalidates existing sessions. Never commit a real value.

### `BETTER_AUTH_URL` — Required

- **Purpose:** Public base URL of the web app (no trailing slash).
- **Example:** `BETTER_AUTH_URL=http://localhost:3000`
  (production: `https://equipment-rental-platform-sell.vercel.app`).
- **Used by:** `src/lib/auth.ts` — the Better Auth **server** `baseURL` when the app is
  **not** deployed to Vercel. The browser auth client (`src/lib/auth-client.ts`) calls
  **same-origin** `/api/auth/*` and does not read this variable.
- **On Vercel:** `process.env.VERCEL` is set by the platform, and `src/lib/auth.ts`
  pins `baseURL` + `trustedOrigins` to
  `https://equipment-rental-platform-sell.vercel.app`. A stale localhost value here
  is therefore ignored in production (it used to cause `403 Invalid origin`), but you
  should still set it to the production origin.
- **Conflicts to avoid:** do **not** set `NEXT_PUBLIC_BETTER_AUTH_URL` — it is unused
  by this codebase and would only add a second, competing source of truth. Never point
  this at the Express API origin; auth lives on the web app (`/api/auth/[...all]`).

### `MONGODB_DATABASE_URL` — Required

- **Purpose:** MongoDB connection string; the app connects to database
  `equipment-rental-platform-db` (name hardcoded in `src/lib/auth.ts`).
- **Example:** `MONGODB_DATABASE_URL=mongodb+srv://USER:PASS@cluster.mongodb.net/`
- **Used by:** `src/lib/auth.ts` (Better Auth MongoDB adapter).

### `NEXT_PUBLIC_API_BASE_URL` — Required

- **Purpose:** Base URL of the Express API — every action in `src/lib/action/**` fetches
  from here.
- **Example:** `NEXT_PUBLIC_API_BASE_URL=http://localhost:5000`
- **Used by:** all server/client actions (`get-home-data.ts`, `getEquipment.ts`, `stripePayment.ts`, …).
- **Notes:** `NEXT_PUBLIC_*` vars are inlined at build time — set them for production builds.

### `BETTER_AUTH_GOOGLE_CLIENT_ID` / `BETTER_AUTH_GOOGLE_CLIENT_SECRET` — Optional

- **Purpose:** Google OAuth credentials for `signIn.social({ provider: "google" })`.
- **Example:** `BETTER_AUTH_GOOGLE_CLIENT_ID=xxxx.apps.googleusercontent.com`
- **Used by:** `src/lib/auth.ts` → `socialProviders.google`.
- **Notes:** Google sign-in buttons fail silently without them; email/password still works.
  Redirect URI to register with Google: `${BETTER_AUTH_URL}/api/auth/callback/google`.

### `NEXT_PUBLIC_IMAGEBB_API_KEY` — Optional

- **Purpose:** Client-side ImageBB uploads (equipment images, avatars, signup photo).
- **Example:** `NEXT_PUBLIC_IMAGEBB_API_KEY=your-imgbb_api_key`
- **Used by:** `add-equipment/page.tsx`, `profile/ProfileForm.tsx`, `SignupForm.tsx`
  (`https://api.imgbb.com/1/upload?key=...`).
- **Notes:** Exposed to the browser by design (`NEXT_PUBLIC_`). Restrict the key's usage
  in the ImageBB dashboard before production.

### `STRIPE_SECRET_KEY`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` — Declared, unused

- Present in `src/config/env-config.ts` but **no web code reads them** (payments redirect
  to Stripe Checkout created by the API). Safe to omit; documented for completeness.

### `RESEND_API_KEY` — Implemented (Web, Server-Side Only)

- **Status:** Integrated with Better Auth's `emailOTP` plugin and `resend` SDK in `apps/web/src/lib/email/send-verification-email.ts`.
- **Purpose:** Sends a 6-digit verification code with a 5-minute lifespan and 60-second resend cooldown when a user signs up.
- **Security:** Read strictly in server-side Next.js code (`apps/web/src/config/env-config.ts` and Better Auth). Never exposed via `NEXT_PUBLIC_*` or sent to the browser.
- **Testing Sender:** Uses `onboarding@resend.dev` (Resend's official test sender, requiring no custom DNS setup). In free testing mode, Resend delivers exclusively to the account holder's registered email. Production requires a verified custom domain.

### Example file — `apps/web/.env.example`

```bash
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=
MONGODB_DATABASE_URL=
NEXT_PUBLIC_IMAGEBB_API_KEY=
BETTER_AUTH_GOOGLE_CLIENT_ID=
BETTER_AUTH_GOOGLE_CLIENT_SECRET=
NEXT_PUBLIC_API_BASE_URL=
```

---

## 3. API Server (`apps/server`)

Env file: **`.env`** at the workspace root of the server (`apps/server/.env`), loaded by
`src/config/env.js` **relative to its own file location** — cwd doesn't matter. All access
goes through the exported `env` object.

### `MONGODB_DATABASE_URL` — Required

- **Purpose:** API's MongoDB connection (database `equipment-rental-platform-db`,
  hardcoded in `src/config/db.js`).
- **Example:** `MONGODB_DATABASE_URL=mongodb+srv://USER:PASS@cluster.mongodb.net/`
- **Behavior if missing:** the server logs `Env not found` and **continues without
  fail-fast** — requests will then fail on query. Always set it.

### `CLIENT_SIDE_BASE_URL` — Required

- **Purpose:** three things at once:
  1. **CORS allow-list origin** (`src/app.js` — requests from this origin are accepted).
  2. **JWKS endpoint base** for token verification
     (`${CLIENT_SIDE_BASE_URL}/api/auth/jwks`, `src/middleware/auth.js`).
  3. **Stripe Checkout return URLs** (`/success`, `/cancel`, `src/routes/booking/payment.route.js`).
- **Example:** `CLIENT_SIDE_BASE_URL=http://localhost:3000`
- **Notes:** If wrong, *every* authenticated request fails with `401 Invalid or expired
  token` (JWKS unreachable) and Checkout redirects break.

### `PORT` — Optional (default `5000`)

- **Example:** `PORT=5000`
- **Used by:** `src/config/env.js` → `app.listen(env.PORT)`.

### `STRIPE_SECRET_KEY` — Required for payments

- **Purpose:** Initializes the Stripe SDK (`src/config/stripe.js`).
- **Example:** `STRIPE_SECRET_KEY=sk_test_...`
- **Behavior if missing:** Stripe SDK construction fails when a payment is attempted.

### `STRIPE_WEBHOOK_SECRET` — Required for webhook

- **Purpose:** Verifies the `stripe-signature` header in `POST /payments/webhook`.
- **Example:** `STRIPE_WEBHOOK_SECRET=whsec_...`
- **Notes:** Get it from `stripe listen` (local) or the Stripe dashboard (production).

### `STRIPE_PUBLISHABLE_KEY` — Loaded, unused

- Read into `env` in `src/config/env.js` but never referenced by handlers (publishable
  keys belong to the browser, and the web app doesn't use Stripe.js). Kept for
  compatibility with the existing `.env.example`.

### Example file — `apps/server/.env.example`

```bash
# Server Environment Variables Configuration
PORT=5000
MONGODB_DATABASE_URL=mongodb+srv://<username>:<password>@cluster.mongodb.net/equipment-rental-platform-db
CLIENT_SIDE_BASE_URL=http://localhost:3000

# Stripe Payment Gateway
STRIPE_SECRET_KEY=sk_test_placeholder
STRIPE_PUBLISHABLE_KEY=pk_test_placeholder
STRIPE_WEBHOOK_SECRET=whsec_placeholder
```

> `apps/server/env.example` (no leading dot) is a duplicate legacy file with the same
> keys — prefer `.env.example`.

---

## 4. Variable Flow Diagram

```mermaid
flowchart LR
    subgraph WebEnv["apps/web/.env.local"]
        W1[BETTER_AUTH_SECRET]
        W2[BETTER_AUTH_URL]
        W3[MONGODB_DATABASE_URL]
        W4[NEXT_PUBLIC_API_BASE_URL]
        W5[GOOGLE_ID/SECRET]
        W6[IMAGEBB_KEY]
    end
    subgraph ServerEnv["apps/server/.env"]
        S1[MONGODB_DATABASE_URL]
        S2[CLIENT_SIDE_BASE_URL]
        S3[STRIPE_SECRET_KEY]
        S4[STRIPE_WEBHOOK_SECRET]
        S5[PORT]
    end
    W1 --> Auth[Better Auth]
    W2 --> Auth
    W3 --> Auth
    W5 --> Auth
    W4 -->|fetch Bearer| API[Express API]
    W6 --> Upload[ImageBB upload]
    S1 --> API
    S2 -->|CORS + JWKS + Stripe return URLs| API
    S3 --> Stripe[Stripe SDK]
    S4 --> Webhook[/payments/webhook/]
    S5 --> Listen[app.listen]
```

---

## 5. Rules

1. **Never commit real values.** `.env*` is gitignored in both apps and at the root;
   only examples are tracked.
2. **Both apps must share the same `MONGODB_DATABASE_URL`** (same database).
3. **Pair these exactly:**
   - web `BETTER_AUTH_URL` ↔ server `CLIENT_SIDE_BASE_URL` (same origin, no trailing slash)
   - server `NEXT_PUBLIC_API_BASE_URL` (web) ↔ server's own origin (`http://localhost:5000`)
4. **`NEXT_PUBLIC_*` values are baked into the client bundle at build time** — set them
   before `npm run build` for production.
5. Production needs HTTPS origins in both `BETTER_AUTH_URL`/`CLIENT_SIDE_BASE_URL` and the
   CORS allow-list in `apps/server/src/app.js`.
6. **Origin trust is explicit, never a wildcard:**
   - Better Auth `baseURL` + `trustedOrigins` → `apps/web/src/lib/auth.ts`
     (production origin pinned on Vercel; localhost only outside Vercel).
   - Express CORS `allowedOrigins` → `apps/server/src/app.js`
     (from `CLIENT_SIDE_BASE_URL` + localhost; trailing slashes are stripped).
   - Never add `*` to either list, and never combine a wildcard with credentials.
