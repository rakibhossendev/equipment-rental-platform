# Security

This document describes security measures **verified in the source code** of this
repository. Implemented protections are separated from recommended improvements — no
feature is claimed unless it exists in code.

---

## 1. Implemented Protections

### 1.1 Authentication security

| Measure | Where | Detail |
|---|---|---|
| Credential isolation | `apps/web/src/lib/auth.ts` | Passwords are handled entirely by Better Auth in the web app; the API server never receives or stores them |
| Asymmetric token verification | `apps/server/src/middleware/auth.js` | API verifies JWTs against the web app's **public** JWKS (`GET {CLIENT_SIDE_BASE_URL}/api/auth/jwks`) — the signing secret never leaves the web app |
| Bearer-only transport | `middleware/auth.js` | Tokens must arrive as `Authorization: Bearer <jwt>`; anything else → `401` |
| Expiry enforcement | `jose jwtVerify` | Signature **and** `exp` are checked; failures return `401 Invalid or expired token` |
| Non-settable role at signup | `auth.ts` `additionalFields.role.input: false` | Clients cannot self-assign `admin`/`owner`; default is `customer` |
| Password policy (client) | `verify-password.ts` | ≥ 6 chars, ≥ 1 uppercase, ≥ 1 lowercase, confirmation match — enforced in the signup/login UI before submission |
| Session dynamics | `dashboard/layout.tsx` `force-dynamic` | Role-gated pages are rendered per request, never prerendered with stale/no session |

### 1.2 Authorization security

| Measure | Where | Detail |
|---|---|---|
| Role gate on every protected route | `middleware/auth.js` `verifyRole(...)` | Role read from the **verified token**, not the request body or DB writes |
| Three-layer guards | web layouts + API middleware + handler filters | See [Authorization](./AUTHORIZATION.md) |
| IDOR prevention (owner) | `owner.action.route.js`, `my-equipment.route.js`, `get.equipment.route.js` | All owner mutations/reads filter `{_id, creatorEmail: jwt.email}` → cross-tenant access returns `404`, not `403` (no existence leak to non-owners) |
| IDOR prevention (customer) | `favorite.route.js`, `myRental.route.js` | Deletes filter `{_id, userId: jwt.sub}`; listings filter `{userEmail: jwt.email}` |
| Self-booking prevention | `payment.route.js` | `creatorEmail === jwt.email` → `400 You cannot rent your own equipment` |
| Admin-only destructive actions | `action.admin.route.js`, `updateUserRole.route.js`, `updateStatus.route.js` | `verifyRole("admin")` on delete/role-change/approve |
| Server-side status enforcement | `add-equipments.route.js` | `status` forced to `"Pending"` regardless of client input; re-review reset on owner edit of Approved listings |

### 1.3 Input validation & mass-assignment protection

| Measure | Where | Detail |
|---|---|---|
| Field whitelists | `add-equipments.route.js`, `action.admin.route.js`, `owner.action.route.js`, `updateUserRole.route.js` | Only explicitly allowed keys are copied into updates; unknown fields (including `status`, `role`, `creatorEmail`) are ignored |
| Type/range checks | handlers | `ObjectId.isValid()` for all id params; `rentalPrice` finite & ≥ 0; `availableQuantity` integer ≥ 0; `quantity` integer ≥ 1; role/status values checked against allow-lists |
| Profile field validation | `user.route.js` | Each updatable field type-checked; empty update → `400` |
| Price computed server-side | `payment.route.js` | `totalPay = rentalPrice × duration × quantity` from the **database** document — the client cannot submit a price |
| Date validation | `payment.route.js` | Parseable dates, `endDate ≥ startDate`, start not in the past |

### 1.4 Database query safety / NoSQL & ReDoS protection

| Measure | Where | Detail |
|---|---|---|
| Regex escaping | `utils/pagination.js` `escapeRegex()` | All user-supplied search strings are escaped (`.*+?^${}()\|[]\` → literal) before being used in `$regex`, preventing **regex injection / ReDoS** |
| Type-guarded query params | all list handlers | Filters only applied when `typeof value === "string" && value.trim()` — objects/arrays injected via `?search[$ne]=x` style params are ignored (never reach the driver as operators) |
| Numeric coercion guards | `get.equipment.route.js` | `minPrice`/`maxPrice` applied only when `!isNaN(Number(v))` |
| Parameterized identifiers | all handlers | `_id` values converted with `new ObjectId()` after `isValid()` — no operator injection through ids |
| Unique index | `db.js` | `{equipmentId, userId}` unique (sparse) on `favorites` — DB-level duplicate defense |

### 1.5 Payment & webhook security

| Measure | Where | Detail |
|---|---|---|
| Stripe signature verification | `webhook.route.js` | `stripe.webhooks.constructEvent(rawBody, signature, STRIPE_WEBHOOK_SECRET)` → `400` on failure |
| Raw body preservation | `app.js` | Webhook mounted with `express.raw()` **before** `express.json()` — required for signature verification |
| Transactional fulfillment | `webhook.route.js` | Stock deduction + booking confirmation + payment insert run in one `withTransaction` — partial states roll back (requires a replica set) |
| Idempotency | `webhook.route.js` | `paymentStatus === "Paid"` guard skips replays; `payments` upsert keyed on `stripeSessionId` (`$setOnInsert`) prevents duplicate records |
| Conditional stock deduction | `webhook.route.js` | `$inc` guarded by `availableQuantity: {$gte: quantity}`; `modifiedCount !== 1` aborts the transaction |
| Pending-before-pay | `payment.route.js` | Booking exists with `Pending` status before Checkout; only the signed webhook can mark it `Paid` |

### 1.6 Transport & headers

| Measure | Where | Detail |
|---|---|---|
| Security headers | `app.js` `helmet()` | Default Helmet header set (CSP, X-Frame-Options, etc.) on all API responses |
| CORS allow-list | `app.js` | `origin` callback allows **only** `CLIENT_SIDE_BASE_URL`, `http://localhost:3000`, `http://127.0.0.1:3000` (others rejected); `credentials: true` |
| CORS fail-closed | `app.js` | Unknown origins get `callback(null, false)` — no header, browser blocks |
| Request logging | `app.js` `morgan("dev")` | Method/status/latency logging (no bodies, no tokens) |

### 1.7 Sensitive data protection

| Measure | Where | Detail |
|---|---|---|
| User listing projection | `user.route.js` `safeProjection` | `GET /users` returns only `name, email, emailVerified, image, role, phoneNumber, address, createdAt, updatedAt` — **never** password hashes, session or verification tokens |
| Profile projection | `user.route.js` | `GET/PATCH /users/profile` use explicit field lists |
| Rental projection | `myRental.route.js` | Customer rentals projected to non-sensitive fields only |
| Secrets in env files | `.gitignore` (root + both apps) | `.env`, `.env.local`, `.env.*` ignored; only `.env.example` placeholders are committed |
| No secrets in docs | this docs package | All examples use placeholders (`sk_test_...`, `your-imgbb-key`) |

### 1.8 Error handling

| Measure | Where | Detail |
|---|---|---|
| Central error handler | `app.js` | Converts unhandled errors to JSON `{success:false, message}` with numeric status — no stack traces or HTML error pages leak to clients |
| Normalized `ApiError` | `utils/apiError.js` | Accepts **both** `(statusCode, message)` and legacy `(message, statusCode)` orders so `statusCode` is always numeric (regression-tested in `test/security.test.js`) |
| Handler try/catch convention | all routes | Explicit numeric statuses; internal details logged server-side (`console.error`), generic message returned |
| Webhook error responses | `webhook.route.js` | Signature errors → `400` plain text; processing errors → `500` JSON without internals |

### 1.9 Testing (security-related)

`npm test` (Node's built-in test runner, `apps/server/test/`):

- `security.test.js` — `verifyRole` allow/deny (403 paths), `ApiError` normalization,
  `sendAPIResponse` envelope (incl. `meta`), plus behavioral assertions for booking
  constraints (Approved-only, self-booking, stock, dates) and ownership rules.
- `pagination.test.js` — defaults, clamping, `maxLimit`, empty/out-of-range pages,
  `escapeRegex` escaping of metacharacters and non-string input.
- `integration.test.js` — filter-before-pagination semantics, sensitive-field exclusion
  projections, and end-to-end security constraint simulations.

---

## 2. Recommended Future Improvements (NOT yet implemented)

These are **gaps**, verified against the code — do not claim them as features:

1. **No rate limiting on the API** — no `express-rate-limit` (or similar) on the
   Express routes; expensive queries are unthrottled. (Better Auth's built-in limiter
   *does* cover `/api/auth/*` in production mode — it returns `429` + `X-Retry-After`.)
   → Add rate limiting per IP/route for the API and lockout/backoff for failed logins.
2. **No CSRF tokens** — cookie-based auth on the web app relies on Better Auth's
   same-site cookie handling **plus Better Auth's origin/CSRF check** (explicit
   `trustedOrigins` in `apps/web/src/lib/auth.ts`); API uses Bearer tokens (immune to
   CSRF). Documented for completeness; verify cookie `SameSite`/`Secure` settings in
   production.
3. **No request body size limits beyond Express defaults** — consider explicit
   `express.json({ limit })` tuning and multipart limits if file uploads move server-side.
4. **No server-side password policy on the API** — passwords are validated by Better Auth
   defaults + client checks; ensure Better Auth's min-length is acceptable for production.
5. **Webhook error path can strand a Pending booking** — if Stripe session creation fails
   after `bookings.insertOne` in `POST /payments/stripe`, the Pending booking is not
   rolled back (no transaction around insert+session). → Wrap in a transaction or add
   cleanup/TTL for stale Pending bookings.
6. ~~`payments.stripeSessionId` is not indexed~~ — **resolved:** the unique index
   `stripeSessionId_1` now exists (created by `database/migrations/002_create_indexes.js`,
   verified on the database).
7. **No audit logging** — role changes, approvals, and deletions are not recorded.
8. ~~No self-demotion / last-admin protection~~ — **resolved:**
   `PATCH /update-user-role/:id` rejects demoting the last remaining active admin.
9. **CORS allow-list is env-driven and exact** — the production origin comes from
   `CLIENT_SIDE_BASE_URL` (trailing slashes normalized out), plus localhost for
   development; `Authorization`/`Content-Type` are the allowed headers and `credentials`
   stays off (Bearer-token API). Adding another frontend origin still requires a code
   change in `app.js` — never a wildcard.
10. **`STRIPE_PUBLISHABLE_KEY` is loaded by the server but unused**; the web app declares
    `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` in `env-config.ts` but no code calls
    `loadStripe` (checkout is redirect-based). → Remove or wire up.
11. **No CSP nonce/`img-src` policy tuning for ImageBB** — Helmet's default CSP may need
    adjustment if the API ever serves images; the web app's CSP is Next.js's default.
12. **Secrets rotation & `.env` hygiene** — no `.env` is committed (verified), but a
    `git-secrets`/trips pre-commit scan is not configured.
13. **Dependency audit** — `npm audit` currently reports 5 moderate vulnerabilities at the
    workspace root; review and upgrade before release.
14. **No HTTPS enforcement in-app** — rely on the hosting platform (Vercel serves TLS);
    the Express server should sit behind TLS termination in any non-Vercel deployment.

---

## 3. Security Configuration Checklist (production)

- [ ] `BETTER_AUTH_SECRET` is a long, unique, rotated value (not the dev value)
- [ ] `CLIENT_SIDE_BASE_URL` and `BETTER_AUTH_URL` point at the canonical HTTPS origin
- [ ] CORS allow-list in `apps/server/src/app.js` contains only production origins
- [ ] Stripe keys are **live** keys; `STRIPE_WEBHOOK_SECRET` matches the production webhook
- [ ] Stripe webhook endpoint registered for `checkout.session.completed`
- [ ] MongoDB user has least-privilege grants; connection string uses TLS
- [ ] MongoDB is a **replica set/Atlas** (webhook transactions)
- [ ] Demo accounts removed or passwords changed before public distribution
      (see [Demo Accounts](./API_DOCUMENTATION.md#demo-accounts))
- [ ] `npm audit` reviewed; dependencies updated
- [ ] Rate limiting added in front of the API (recommended, see above)
