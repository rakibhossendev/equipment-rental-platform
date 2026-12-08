# Database Documentation

The platform uses a single MongoDB database: **`equipment-rental-platform-db`**
(hardcoded in `apps/server/src/config/db.js` and `apps/web/src/lib/auth.ts`).

There is no ORM. The API server uses the **MongoDB native driver** directly through the
collection handles exported from `src/config/db.js`:

| Export | Collection | Purpose |
|---|---|---|
| `equipment` | `equipments` | Equipment listings |
| `user` | `user` *(singular)* | User accounts (shared with Better Auth) |
| `bookings` | `bookings` | Rental bookings |
| `payments` | `payments` | Confirmed Stripe payments |
| `favorites` | `favorites` | Customer favorites |

> **Naming quirk:** the user collection is `user`, not `users`. This is a Better Auth
> default — do not "fix" it without migrating data.

The database also contains **Better Auth internal collections** managed by the web app
(`session`, `account`, `verification`, `jwks`). They are not queried by the API server
and are documented only for operational awareness.

---

## 1. Collection: `equipments`

Created by `POST /add-equipment` (server-enforced field whitelist). One document = one
rental listing.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `_id` | ObjectId | auto | — | Primary key |
| `id` | string | optional | — | Legacy/alternate id present on some documents (not used by the API) |
| `creatorEmail` | string | **yes** | JWT `email` | Owner's email — the ownership key for all owner operations |
| `equipmentName` | string | **yes** | — | Trimmed listing title |
| `description` | string | no | `""` | Free-text description |
| `category` | string | **yes** | — | e.g. `Construction`, `Electronics`, `Photography`, `Vehicles`, `Agriculture`, `Event`, `Tools`, `Other` (union type in `typescript/main.ts`; stored as free string) |
| `location` | string | **yes** | — | Rental location (searchable) |
| `rentalPrice` | number | **yes** | — | Price per rental unit; must be finite and > 0 |
| `rentalType` | string | **yes** | — | `Daily` \| `Weekly` \| `Monthly` |
| `availableQuantity` | integer | **yes** | — | Non-negative integer; decremented by webhook on payment |
| `equipmentCondition` | string | no | `"Good"` | `New` \| `Like New` \| `Good` \| `Fair` \| `Used` |
| `brand` | string | no | `""` | Brand name |
| `model` | string | no | `""` | Model name |
| `equipmentImage` | string | no | `""` | Image URL (ImageBB) |
| `rentalTermsAndConditions` | string | no | `""` | Terms text |
| `ownerInformation` | object | no | `{name:"", email, phone:"", address:""}` | Embedded owner contact card; `email` is always set from the JWT |
| `ownerInformation.name` | string | no | `""` | |
| `ownerInformation.email` | string | yes | JWT `email` | **Server-set**, never taken from the request body |
| `ownerInformation.phone` | string | no | `""` | |
| `ownerInformation.address` | string | no | `""` | |
| `status` | string | server-set | `"Pending"` | `Pending` \| `Approved` \| `Rejected` — **always** created as `Pending`; only admins change it |
| `createdAt` | Date | auto | `new Date()` | Sort key |
| `updatedAt` | Date | auto | `new Date()` | Updated on every edit |

**Business rules enforced in code:**

- Only `status: "Approved"` equipment appears in the public catalog (`GET /equipments`).
- Editing an **Approved** listing as an owner resets `status` to `"Pending"` (re-review).
- The request body can never set `status`, `creatorEmail`, or `ownerInformation.email`
  directly (whitelist in `add-equipments.route.js`).

**Indexes** (created at startup, `createIndexes()`):

| Index | Type | Purpose |
|---|---|---|
| `{status: 1, createdAt: -1}` | compound | Public catalog listing |
| `{creatorEmail: 1, createdAt: -1}` | compound | "My equipment" listing |
| `{_id: 1}` | default | Primary key |

---

## 2. Collection: `user`

Shared between **Better Auth** (web app, owns credentials) and the **API server**
(reads/updates profile + role). One document = one account.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `_id` | ObjectId | auto | — | Primary key; becomes JWT `sub` |
| `name` | string | yes (signup) | — | Display name |
| `email` | string | yes | — | **Unique** (unique index) — login identity and the join key used by owner/customer queries |
| `emailVerified` | boolean | auto | Better Auth default | Set by Better Auth |
| `image` | string | no | — | Avatar URL |
| `role` | string | server-set | `"customer"` | `admin` \| `owner` \| `customer`. Declared as an additional Better Auth field with `input: false` — **clients cannot set it at signup**; only `PATCH /update-user-role/:id` (admin) changes it |
| `phoneNumber` | string | no | — | Profile field, updated via `PATCH /users/profile` |
| `address` | string | no | — | Profile field, updated via `PATCH /users/profile` |
| `createdAt` | Date | auto | Better Auth | |
| `updatedAt` | Date | auto | Better Auth / profile update | |

**Better Auth internal fields** (credentials, session tokens, verification tokens) are
managed by Better Auth in this and the `session`/`account`/`verification` collections.
The API **never returns them**: `GET /users` and `GET /users/profile` use explicit
projections that include only the fields listed above.

**Indexes:**

| Index | Type | Purpose |
|---|---|---|
| `{email: 1}` | **unique** | Login identity / duplicate prevention |
| `{_id: 1}` | default | Primary key |

---

## 3. Collection: `bookings`

Created by `POST /payments/stripe` **before** the Stripe Checkout session exists, then
confirmed by the webhook. One document = one rental booking.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `_id` | ObjectId | auto | — | Primary key; passed to Stripe as `metadata.bookingId` |
| `equipmentId` | ObjectId | yes | equipment `_id` | Reference → `equipments._id` |
| `equipmentName` | string | yes | equipment name | Denormalized snapshot for list views |
| `userEmail` | string | yes | JWT `email` | Customer identity — join key to `user.email` |
| `startDate` | string (`YYYY-MM-DD`) | yes | — | Rental start (inclusive) |
| `endDate` | string (`YYYY-MM-DD`) | yes | — | Rental end (inclusive); must be ≥ start and not in the past |
| `quantity` | integer ≥ 1 | yes | — | Units booked; must be ≤ `availableQuantity` |
| `rentalDuration` | integer | server | computed | Duration in rental units: days (`Daily`), weeks (`Weekly`), months (`Monthly`) |
| `rentalType` | string | yes | equipment's type | `Daily` \| `Weekly` \| `Monthly` |
| `totalPay` | number | server | computed | `rentalPrice × rentalDuration × quantity` — **always calculated server-side** |
| `bookingStatus` | string | server | `"Pending"` | `Pending` → `Confirmed` (webhook) → `Completed`/`Cancelled` (by convention in analytics) |
| `paymentStatus` | string | server | `"Pending"` | `Pending` → `Paid` (webhook) |
| `stripeSessionId` | string | set later | — | Stripe Checkout session id, saved right after session creation |
| `paidAt` | Date | set by webhook | — | Payment confirmation time |
| `createdAt` | Date | auto | `new Date()` | Sort key |

**Note on status values:** the TypeScript unions in `typescript/main.ts` also list
`Failed` (payment) and `Cancelled`/`Completed` (booking) for UI display; the server code
itself writes `Pending`, `Confirmed`, `Paid` — the webhook is the only writer of `Paid`/
`Confirmed`.

**Indexes:**

| Index | Type | Purpose |
|---|---|---|
| `{userEmail: 1, createdAt: -1}` | compound | "My rentals" (customer) |
| `{equipmentId: 1, createdAt: -1}` | compound | Owner/admin rentals by equipment |
| `{_id: 1}` | default | Primary key |

---

## 4. Collection: `payments`

Upserted by the Stripe webhook inside a MongoDB transaction. One document = one settled
payment, keyed by Stripe session id (idempotency anchor).

| Field | Type | Required | Description |
|---|---|---|---|
| `_id` | ObjectId | auto | Primary key |
| `bookingId` | ObjectId | yes | Reference → `bookings._id` |
| `userEmail` | string | yes | Customer email (copied from booking) |
| `stripeSessionId` | string | yes | Stripe Checkout session id — **upsert filter** (`$setOnInsert` only, so replays never overwrite) |
| `transactionId` | string | yes | Stripe PaymentIntent id (`session.payment_intent`) |
| `amount` | number | yes | `session.amount_total / 100` (major currency units) |
| `currency` | string | yes | Stripe currency code (e.g. `bdt`) |
| `paymentStatus` | string | yes | Always `"Paid"` when written |
| `createdAt` | Date | auto | Insertion time |

**Indexes:** `{_id: 1}` only (the webhook's upsert filter on `stripeSessionId` is not
indexed — see [Security](./SECURITY.md) recommended improvements).

---

## 5. Collection: `favorites`

Written by `POST /favorites` / `DELETE /favorites/:id` (customers only).

| Field | Type | Required | Description |
|---|---|---|---|
| `_id` | ObjectId | auto | Primary key |
| `equipmentId` | ObjectId | yes | Reference → `equipments._id` |
| `userId` | string | yes | JWT `sub` (user `_id` as string) — ownership key |
| `userEmail` | string | yes | Denormalized customer email |
| `equipmentName` | string | yes | Denormalized snapshot |
| `category` | string | yes | Denormalized snapshot |
| `equipmentImage` | string | yes | Denormalized snapshot |
| `createdAt` | Date | auto | Sort key |

**Indexes:**

| Index | Type | Purpose |
|---|---|---|
| `{userId: 1, createdAt: -1}` | compound | Paginated favorites list |
| `{equipmentId: 1, userId: 1}` | **unique** (sparse) | Enforces one favorite per user per equipment at the database level |

---

## 6. Better Auth collections (web app only)

Managed automatically by Better Auth's MongoDB adapter. **Do not modify manually.**

| Collection | Purpose |
|---|---|
| `session` | Login sessions |
| `account` | Linked credentials/providers (password, Google) |
| `verification` | Verification/reset tokens |
| `jwks` | Published JSON Web Key Set consumed by the API server |

---

## 7. Relationships & Ownership Map

```
user.email  ──────────< equipments.creatorEmail      (owner owns listings)
user._id    ──────────< favorites.userId             (customer owns favorites)
user.email  ──────────< bookings.userEmail           (customer owns bookings)

equipments._id ───────< bookings.equipmentId        (booking references listing)
equipments._id ───────< favorites.equipmentId        (favorite references listing)

bookings._id  ────────1:1── payments.bookingId       (payment settles booking)
bookings.stripeSessionId ── payments.stripeSessionId (same event, idempotency key)
```

- MongoDB has no foreign keys — integrity is enforced in application code:
  - Owner mutations always filter `{_id, creatorEmail: jwt.email}` (IDOR prevention).
  - Favorite deletion always filters `{_id, userId: jwt.sub}`.
  - Booking queries always filter `{userEmail: jwt.email}` or `{equipmentId: {$in: ownerIds}}`.
  - The webhook runs quantity deduction + booking confirmation + payment insert in a
    **single transaction** to keep the three consistent.

## 8. Data Lifecycle Summary

| Event | Writes |
|---|---|
| Signup (Better Auth) | `user` insert with `role: "customer"` |
| Owner creates listing | `equipments` insert, `status: "Pending"` |
| Admin approves/rejects | `equipments.status` update |
| Owner edits approved listing | `equipments` update + `status → "Pending"` |
| Customer starts checkout | `bookings` insert (`Pending`/`Pending`) + `stripeSessionId` |
| Stripe webhook succeeds | transaction: `equipments.availableQuantity -= q`, `bookings → Paid/Confirmed/paidAt`, `payments` upsert |
| Customer favorites equipment | `favorites` insert (unique index blocks duplicates) |
| Admin changes role | `user.role` update |

## 9. ER Diagram

See the complete Mermaid ER diagram: **[assets/database-erd.md](./assets/database-erd.md)**
