# Authorization

Role-based access control (RBAC) enforced at **three layers**: the database default, the
web app's route guards, and the API's middleware. This document describes what is
actually implemented in source.

---

## 1. Roles

| Role | Purpose | How it is granted |
|---|---|---|
| `customer` | Browse, book, pay, favorite, manage own profile/rentals | **Default** for every signup (`defaultValue`, `input: false`) |
| `owner` | Create/edit/delete own listings, view bookings for own equipment | Promoted by an admin |
| `admin` | Full oversight: users, approvals, all rentals, all equipment | Promoted by an admin |

Stored in `user.role` (see [Database](./DATABASE.md#2-collection-user)).

---

## 2. Where Authorization Is Enforced

```mermaid
flowchart LR
    A[Request] --> B{Layer 1<br/>Web app SSR guards}
    B -- "page load" --> C[requireRole in layout.tsx]
    C -- "no session → /sign-in" --> X[Redirect]
    C -- "wrong role → /unauthorized" --> X
    C --> D{Layer 2<br/>API middleware}
    A -- "fetch to API" --> D
    D --> E[checkAuthenticateUser<br/>JWKS verify]
    E -- 401 --> Y[401 JSON]
    E --> F[verifyRole ...roles]
    F -- 403 --> Z[403 JSON]
    F --> G{Layer 3<br/>Handler-level ownership}
    G -- "filter mismatch → 404" --> N[404 JSON]
    G --> H[Handler executes]
```

### Layer 1 — Web app page guards (`requireRole`)

`apps/web/src/lib/core/server.ts`:

```ts
export async function requireRole(...allowedRoles: string[]) {
  const session = await auth.api.getSession({ headers: await headers() });
  if (!session?.user) redirect("/sign-in");
  if (!allowedRoles.includes(session.user.role)) redirect("/unauthorized");
  return session;
}
```

Applied in layouts:

| Route group | Layout guard |
|---|---|
| `/dashboard` | `requireRole("admin", "owner", "customer")` + `force-dynamic` |
| `/dashboard/(admin)/*` | `requireRole("admin")` |
| `/dashboard/(owner)/*` | `requireRole("owner")` |
| `/dashboard/(customer)/*` | `requireRole("customer")` |

Additionally, the **equipment detail page**
(`/equipments/[equipmentId]`) requires a session with `role === "customer"` and
redirects everyone else (owners/admins see their dashboard variants instead).

> These are **redirects**, not HTTP errors — a UI convenience layer. Real enforcement
> happens on the API.

### Layer 2 — API middleware

Every protected route in `apps/server` chains:

```js
router.get("/", checkAuthenticateUser, verifyRole("admin"), handler)
```

- **`checkAuthenticateUser`** — verifies the Bearer JWT against the web app's JWKS
  ([Authentication](./AUTHENTICATION.md#6-token-verification-api-side)); sets
  `request.user` to the decoded payload; returns `401` on failure.
- **`verifyRole(...roles)`** — reads `request.user.role` (from the **token**, not a DB
  lookup) and passes only if it is in the allowed list; otherwise
  `403 Forbidden: You do not have the required role to access this resource`.

### Layer 3 — Ownership checks inside handlers (IDOR prevention)

Role alone is not enough for "own data" endpoints. Handlers add **owner filters**:

| Resource | Filter applied | Effect |
|---|---|---|
| Owner listings (`GET /my-equipments`, `/equipments/my-equipment/:id`) | `{_id, creatorEmail: jwt.email}` | Other owners' listings → `404` |
| Owner update/delete (`/owner-action/*`) | `{_id, creatorEmail: jwt.email}` | Cross-owner mutation → `404 Equipment not found or unauthorized` |
| Customer rentals (`GET /my-rentals`) | `{userEmail: jwt.email}` | Only own bookings |
| Customer favorites (GET/DELETE) | `{userId: jwt.sub}` | Only own favorites |
| Owner rentals (`GET /owner-rentals`) | bookings with `equipmentId ∈ owner's equipment ids` | Only bookings for own equipment |
| Profile (GET/PATCH `/users/profile`) | `{_id: new ObjectId(jwt.sub)}` | Only own profile |
| Booking creation | `creatorEmail !== jwt.email` check | Owners cannot rent their own equipment → `400` |

Admin endpoints (`/users`, `/all-rentals`, `/admin-action/*`, `/update-*`) intentionally
have **no ownership filter** — the `admin` role *is* the permission.

---

## 3. Permission Matrix

| Endpoint | customer | owner | admin |
|---|:---:|:---:|:---:|
| `GET /home-data`, `GET /equipments` | ✅ public | ✅ public | ✅ public |
| `GET /equipments/:id` | ✅ (Approved only) | ❌ 403 | ✅ (any status) |
| `GET /equipments/my-equipment/:id` | ❌ | ✅ own | ❌ |
| `GET /my-equipments` | ❌ | ✅ own | ❌ |
| `POST /add-equipment` | ❌ | ✅ | ❌ |
| `PATCH /owner-action/update/:id` | ❌ | ✅ own | ❌ |
| `DELETE /owner-action/delete/:id` | ❌ | ✅ own | ❌ |
| `PATCH /admin-action/update/:id` | ❌ | ❌ | ✅ |
| `DELETE /admin-action/delete/:id` | ❌ | ❌ | ✅ |
| `PATCH /update-equipment-status/:id` | ❌ | ❌ | ✅ |
| `GET /equipments/all-equipments` | ❌ | ❌ | ✅ |
| `GET /users` | ❌ | ❌ | ✅ |
| `PATCH /update-user-role/:id` | ❌ | ❌ | ✅ |
| `GET /all-rentals` | ❌ | ❌ | ✅ |
| `GET /my-rentals` | ✅ own | ❌ | ❌ |
| `POST /favorites` · `GET /favorites` · `DELETE /favorites/:id` | ✅ own | ❌ | ❌ |
| `POST /payments/stripe` | ✅ | ❌ | ❌ |
| `GET /owner-rentals` | ❌ | ✅ own | ❌ |
| `GET /analytics/dashboard-stats` | ✅ (own stats) | ✅ (own stats) | ✅ (global stats) |
| `GET /users/profile` · `PATCH /users/profile` | ✅ own | ✅ own | ✅ own |
| `POST /payments/webhook` | Stripe signature (not a user role) | — | — |

**Web app page equivalents:** `/dashboard/*` any role · admin pages `admin` only ·
owner pages `owner` only · customer pages (`my-rentals`, `favorites`) `customer` only ·
equipment detail page `customer` only.

---

## 4. Role Management

- **Signup cannot choose a role** — Better Auth `additionalFields.role` has
  `input: false`, `defaultValue: "customer"`.
- **Only admins change roles:** `PATCH /update-user-role/:id`
  (`verifyRole("admin")`) with body `{role: "admin"|"owner"|"customer"}` — the value is
  checked against an allow-list (`400 Invalid user role` otherwise).
- **UI path:** Admin dashboard → Users (`/dashboard/users`) → role selector →
  `updateUserRole()` action.
- **Bootstrap:** the first admin must be promoted outside the app (direct DB update or an
  existing admin), because no route can grant `admin` without one. See
  [Demo Accounts](./API_DOCUMENTATION.md#demo-accounts).

> ⚠️ There is currently **no protection against demoting your own admin account** and no
> audit log of role changes. See [Security — recommended improvements](./SECURITY.md#2-recommended-future-improvements-not-yet-implemented).

---

## 5. Data-Level Authorization Rules

- **Equipment visibility:** public catalog only ever queries `status: "Approved"`.
  Customers can only open Approved detail pages; owners see only their own (any status);
  admins see everything.
- **Approval workflow:** only admins flip `Pending → Approved|Rejected`
  (`PATCH /update-equipment-status/:id`); owner edits of Approved items reset to
  `Pending`.
- **Booking integrity:** price and duration are computed server-side from the equipment
  document — the client cannot influence `totalPay`.
- **Favorites uniqueness:** database unique index `{equipmentId, userId}` in addition to
  the app-level `409` check.

---

## 6. Error Reference

| Status | Message | Layer |
|---|---|---|
| `307` redirect → `/sign-in` | No session | Web (SSR) |
| `307` redirect → `/unauthorized` | Wrong role | Web (SSR) |
| `401` | `Missing or invalid Authorization header` | API middleware |
| `401` | `Invalid or expired token` | API middleware |
| `401` | `Unauthorized user` / `Unauthorized access` | Handler (missing claim) |
| `403` | `Forbidden: You do not have the required role to access this resource` | `verifyRole` |
| `404` | `Equipment not found or unauthorized` etc. | Handler ownership filter |
| `400` | `You cannot rent your own equipment` | Booking rule |

The client shows `/unauthorized` for UI-level denials; API denials surface as toast
errors using the envelope `message`.
