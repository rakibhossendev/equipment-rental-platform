# API Documentation

Complete reference for the Express REST API served by `apps/server` (default
`http://localhost:5000`).

- **Base URL (local):** `http://localhost:5000`
- **Content type:** `application/json` (except the Stripe webhook, which requires the raw
  Stripe payload)
- **Authentication:** `Authorization: Bearer <JWT>` — see [Authentication](./AUTHENTICATION.md)
- **Machine-readable spec:** [`openapi.yaml`](./openapi.yaml) (OpenAPI 3.1)

---

## Table of Contents

- [Response Envelope](#response-envelope)
- [Authentication & Authorization Errors](#authentication--authorization-errors)
- [Pagination](#pagination)
- [Demo Accounts](#demo-accounts)
- [Endpoints](#endpoints)
  - [Health & Home](#health--home)
  - [Authentication (Better Auth, web app)](#authentication-better-auth-web-app)
  - [Users & Profile](#users--profile)
  - [Equipment Catalog](#equipment-catalog)
  - [Owner Equipment Management](#owner-equipment-management)
  - [Admin Equipment Management](#admin-equipment-management)
  - [Favorites](#favorites)
  - [Payments & Webhook](#payments--webhook)
  - [Rentals (Bookings)](#rentals-bookings)
  - [Analytics](#analytics)

---

## Response Envelope

Every JSON response from the API uses the same shape, produced by
`sendAPIResponse()` (`src/utils/apiResponse.js`):

```json
{
  "success": true,
  "message": "Equipment fetched successfully",
  "data": [],
  "meta": { "page": 1, "limit": 12, "total": 0, "totalPages": 0, "hasNextPage": false, "hasPrevPage": false }
}
```

| Field | Type | Present | Description |
|---|---|---|---|
| `success` | boolean | always | Outcome flag |
| `message` | string | always | Human-readable status message |
| `data` | any \| null | always | Payload (`null` on errors) |
| `meta` | object | **only** on paginated list endpoints | Pagination metadata (see [Pagination](./PAGINATION.md)) |

**Exceptions:** the Stripe webhook returns bare JSON (`{received: true, ...}`) or plain
text, and `GET /` returns an HTML string — Stripe and health checks don't use the envelope.

---

## Authentication & Authorization Errors

| Status | `message` | Cause |
|---|---|---|
| `401` | `Missing or invalid Authorization header` | No `Bearer` token, or header not starting with `Bearer ` |
| `401` | `Invalid or expired token` | JWT signature/exp invalid, or JWKS lookup failed |
| `401` | `Unauthorized user` / `Unauthorized access` | Token valid but missing `email`/`role` claim needed by the handler |
| `403` | `Forbidden: You do not have the required role to access this resource` | `verifyRole(...)` rejected the token's `role` |

Other common errors:

| Status | Meaning |
|---|---|
| `400` | Validation failure (invalid ObjectId, missing/invalid field, bad dates, bad role/status value) |
| `404` | Resource not found (or not visible to this user) |
| `409` | Conflict (duplicate favorite) |
| `500` | Unhandled server error (central error handler returns the envelope) |

---

## Pagination

List endpoints accept `page` and `limit` query parameters and return `meta`. Defaults:
`page=1`, `limit=10` (catalog uses `12`), maximum `limit=100`. Full details:
**[Pagination Documentation](./PAGINATION.md)**.

```bash
GET /equipments?page=2&limit=12
```

```json
{
  "success": true,
  "message": "Equipment fetched successfully",
  "data": [ /* 12 items */ ],
  "meta": { "page": 2, "limit": 12, "total": 57, "totalPages": 5, "hasNextPage": true, "hasPrevPage": true }
}
```

---

## Demo Accounts

> **⚠️ Status: NOT pre-seeded.** The database was inspected during documentation and the
> demo accounts below **do not currently exist**. There is no seed script in the
> repository. Follow the provisioning steps before offering these credentials to anyone.

Use **dedicated demo accounts only** — never real production administrator credentials.

| Role | Email | Password | Provisioning |
|---|---|---|---|
| Administrator | `admin@amin.com` | `Admin@1234` | 1. Sign up at `/sign-up` with these credentials (creates a `customer`). 2. Promote it: as an existing admin via `PATCH /update-user-role/:id`, **or** directly in MongoDB: `db.user.updateOne({email:"admin@amin.com"},{$set:{role:"admin"}})` |
| Equipment Owner | `owner@owner.com` | `Owner@1234` | 1. Sign up at `/sign-up`. 2. Promote to `owner` the same way (admin UI → Users, or the Mongo update above) |

**Security requirements for marketplace distribution:**

- These are **demo-only** credentials. The passwords above are intentionally **not**
  hardcoded anywhere in the source code — accounts are created through the normal signup
  flow.
- Change both passwords before any public deployment.
- Never reuse these addresses as real administrative accounts.
- The signup API does not accept a `role` (`input: false`), so a fresh account can never
  self-elevate — promotion requires an existing admin or direct database access.

---

# Endpoints

## Health & Home

### `GET /`

Plain-text health check (no auth, no envelope).

```bash
curl http://localhost:5000/
```

```html
<h1>Express server is running..</h1>
```

---

### `GET /home-data`

Public homepage payload: featured/recent equipment, distinct categories, platform stats.

| | |
|---|---|
| Auth | None |
| Role | Public |

**Rules:** only `status: "Approved"` equipment with `availableQuantity > 0` is returned.
Featured = 6 newest, recent = 4 newest.

**200 response**

```json
{
  "success": true,
  "message": "Homepage data fetched successfully",
  "data": {
    "featuredEquipment": [ { "_id": "...", "equipmentName": "Caterpillar 320D Excavator", "category": "Construction", "rentalPrice": 15000, "rentalType": "Daily", "location": "Dhaka", "availableQuantity": 2, "equipmentImage": "", "createdAt": "..." } ],
    "recentEquipment": [ /* up to 4 */ ],
    "categories": ["Agriculture", "Construction", "Electronics", "Photography", "Tools", "Vehicles"],
    "stats": { "totalEquipment": 24, "totalOwners": 9, "totalCustomers": 39, "completedRentals": 5 }
  }
}
```

**Errors:** `500 {"success":false,"message":"Internal server error"}`

---

## Authentication (Better Auth, web app)

Auth endpoints are **not** part of the Express API. They are served by the web app at
`/api/auth/*` via the Better Auth catch-all handler
(`apps/web/src/app/api/auth/[...all]/route.ts`). Used by the frontend:

| Method + path (relative to web app) | Purpose |
|---|---|
| `POST /api/auth/sign-up/email` | Email/password registration (role defaults to `customer`) |
| `POST /api/auth/sign-in/email` | Email/password login |
| `POST /api/auth/sign-in/social?provider=google` | Google OAuth login |
| `POST /api/auth/sign-out` | End session |
| `GET /api/auth/get-session` | Current session |
| `GET /api/auth/token` | Mint the JWT used as `Bearer` token for the API |
| `GET /api/auth/jwks` | Public JWKS — **consumed by the Express API to verify tokens** |

Full flows: [Authentication](./AUTHENTICATION.md).

---

## Users & Profile

### `GET /users`

Paginated user directory with search, role filter, and sensitive-field projection.

| | |
|---|---|
| Auth | Required |
| Role | `admin` |

**Query parameters**

| Param | Type | Default | Description |
|---|---|---|---|
| `page` | int ≥ 1 | `1` | Page number |
| `limit` | int 1–100 | `10` | Page size |
| `search` | string | — | Case-insensitive regex match on `name` or `email` (regex-escaped) |
| `role` | `admin`\|`owner`\|`customer` | — | Exact role filter |

**Response fields (projection — never includes credentials/tokens):**
`name`, `email`, `emailVerified`, `image`, `role`, `phoneNumber`, `address`,
`createdAt`, `updatedAt`.

```bash
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:5000/users?page=1&limit=10&role=owner&search=rahman"
```

```json
{
  "success": true,
  "message": "Data fetched successfully",
  "data": [ { "_id": "...", "name": "ARIF RAHMAN", "email": "arif.rahman@gmail.com", "role": "owner", "createdAt": "..." } ],
  "meta": { "page": 1, "limit": 10, "total": 9, "totalPages": 1, "hasNextPage": false, "hasPrevPage": false }
}
```

**Errors:** `401`, `403` (non-admin), `500`.

---

### `GET /users/profile`

Profile of the authenticated user.

| | |
|---|---|
| Auth | Required |
| Role | `admin`, `owner`, `customer` |

**200**

```json
{
  "success": true,
  "message": "Profile fetched successfully",
  "data": { "_id": "...", "name": "Jane Doe", "email": "jane@example.com", "image": null, "phoneNumber": "017...", "address": "Dhaka", "role": "customer", "createdAt": "..." }
}
```

**Errors:** `400 Invalid user ID`, `404 Profile not found`, `401`, `403`, `500`.

---

### `PATCH /users/profile`

Update the authenticated user's profile. Partial updates allowed.

| | |
|---|---|
| Auth | Required |
| Role | `admin`, `owner`, `customer` |

**Request body** (all optional; at least one required)

| Field | Type | Validation |
|---|---|---|
| `name` | string | non-empty after trim |
| `image` | string | must be string |
| `phoneNumber` | string | must be string |
| `address` | string | must be string |

```bash
curl -X PATCH -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","address":"Gulshan, Dhaka"}' \
  http://localhost:5000/users/profile
```

**200:** updated profile (same projection as `GET`). **Errors:**
`400 Name is required` · `400 Invalid profile image|phone number|address` ·
`400 No profile information provided` · `404 User not found` · `401` · `403` · `500`.

---

### `PATCH /update-user-role/:id`

Change a user's role.

| | |
|---|---|
| Auth | Required |
| Role | `admin` |

**Path:** `id` — MongoDB ObjectId of the user. **Body:** `{ "role": "admin" | "owner" | "customer" }`

```bash
curl -X PATCH -H "Authorization: Bearer $ADMIN_TOKEN" -H "Content-Type: application/json" \
  -d '{"role":"owner"}' http://localhost:5000/update-user-role/6b0211fa61689938feb4b0ea
```

**200** `{"success":true,"message":"User role updated successfully","data":null}`
**Errors:** `400 Invalid user ID` · `400 Invalid user role` · `404 User not found` · `401` · `403` · `500`.

---

## Equipment Catalog

### `GET /equipments`

Public catalog of **Approved** equipment with pagination, search, filters, and sorting.

| | |
|---|---|
| Auth | None (public) |

**Query parameters**

| Param | Type | Default | Description |
|---|---|---|---|
| `page` | int ≥ 1 | `1` | Page number |
| `limit` | int 1–100 | `12` | Page size |
| `search` | string | — | Case-insensitive regex (escaped) on `equipmentName` or `location` |
| `category` | string | — | Exact category match |
| `rentalType` | `Daily`\|`Weekly`\|`Monthly` | — | Exact match |
| `minPrice` | number | — | `rentalPrice >= minPrice` |
| `maxPrice` | number | — | `rentalPrice <= maxPrice` |
| `availability` | `available`/`true` \| `unavailable`/`false` | — | `availableQuantity > 0` or `<= 0` |
| `sort` | `price-asc` \| `price-desc` \| `recent`/`newest` | newest | Sort order; default `{createdAt:-1,_id:-1}` (deterministic tie-break) |

```bash
curl "http://localhost:5000/equipments?category=Construction&availability=available&sort=price-asc&page=1&limit=12"
```

```json
{
  "success": true,
  "message": "Equipment fetched successfully",
  "data": [ { "_id": "...", "equipmentName": "...", "status": "Approved", "...": "..." } ],
  "meta": { "page": 1, "limit": 12, "total": 7, "totalPages": 1, "hasNextPage": false, "hasPrevPage": false }
}
```

**Errors:** `500`.

---

### `GET /equipments/all-equipments`

Admin view of **all** equipment (any status).

| | |
|---|---|
| Auth | Required |
| Role | `admin` |

**Query:** `page`, `limit` (default `10`, max `100`), `search` (regex-escaped across
`equipmentName`, `category`, `location`, `creatorEmail`, `ownerInformation.name`),
`status` (`Pending`\|`Approved`\|`Rejected`).

**200:** array of full equipment documents + `meta`. **Errors:** `401`, `403`, `500`.

---

### `GET /equipments/:id`

Equipment detail.

| | |
|---|---|
| Auth | Required |
| Role | `customer`, `admin` |

- Customers can only see `status: "Approved"` equipment; admins see any status.
- Invalid ObjectId → `400 Invalid equipment ID`; not visible/found → `404 Equipment not found`.

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:5000/equipments/665f...
```

**200:** full equipment document. **Errors:** `400`, `401`, `403`, `404`, `500`.

> Note: owners fetch their own listings through `GET /equipments/my-equipment/:id` instead.

---

### `GET /equipments/my-equipment/:id`

Owner detail view of one of **their own** listings (any status).

| | |
|---|---|
| Auth | Required |
| Role | `owner` |

Query filter is `{_id, creatorEmail: jwt.email}` — other owners' listings return
`404 Equipment not found or you are not authorized to access it`.
**Errors:** `400 Invalid equipment ID`, `401`, `403`, `404`, `500`.

---

## Owner Equipment Management

### `GET /my-equipments`

The logged-in owner's listings, paginated with search and status filter.

| | |
|---|---|
| Auth | Required |
| Role | `owner` |

**Query:** `page`, `limit` (default `10`, max `100`), `search` (escaped regex across
`equipmentName`, `category`, `brand`, `model`), `status` (`Pending`\|`Approved`\|`Rejected`).

```bash
curl -H "Authorization: Bearer $OWNER_TOKEN" \
  "http://localhost:5000/my-equipments?status=Approved&search=excavator&page=1&limit=10"
```

**200:** equipment array + `meta`. **Errors:** `401`, `403`, `500`.

---

### `POST /add-equipment`

Create a listing. **Always stored with `status: "Pending"`** — the server overrides any
client-supplied status (mass-assignment protection).

| | |
|---|---|
| Auth | Required |
| Role | `owner` |

**Request body**

| Field | Type | Required | Validation |
|---|---|---|---|
| `equipmentName` | string | ✅ | non-empty |
| `category` | string | ✅ | non-empty |
| `location` | string | ✅ | non-empty |
| `rentalPrice` | number | ✅ | finite, > 0 |
| `rentalType` | `Daily`\|`Weekly`\|`Monthly` | ✅ | non-empty |
| `availableQuantity` | integer | ✅ | integer ≥ 0 |
| `description` | string | — | default `""` |
| `equipmentCondition` | string | — | default `"Good"` |
| `brand`, `model` | string | — | default `""` |
| `equipmentImage` | string (URL) | — | default `""` |
| `rentalTermsAndConditions` | string | — | default `""` |
| `ownerInformation` | object | — | only `name`, `phone`, `address` accepted; `email` comes from the JWT |

```bash
curl -X POST -H "Authorization: Bearer $OWNER_TOKEN" -H "Content-Type: application/json" \
  -d '{"equipmentName":"Bosch Hammer Drill","category":"Tools","location":"Dhaka","rentalPrice":500,"rentalType":"Daily","availableQuantity":3}' \
  http://localhost:5000/add-equipment
```

**201**

```json
{ "success": true, "message": "Equipment added successfully", "data": { "insertedId": "...", "status": "Pending" } }
```

**Errors:** `400 <field> is required` · `400 Rental price must be a positive number` ·
`400 Available quantity must be a non-negative integer` · `401 Unauthorized user` (no email claim) ·
`401`/`403` · `500`.

---

### `PATCH /owner-action/update/:id`

Edit an owner's own listing. Field whitelist (12 editable fields + `ownerInformation`
{name, phone, address}). **Editing an Approved listing resets it to `Pending`** for re-review.

| | |
|---|---|
| Auth | Required |
| Role | `owner` |

**Body:** any subset of `equipmentName`, `description`, `category`, `location`,
`rentalPrice`, `rentalType`, `availableQuantity`, `equipmentCondition`, `brand`, `model`,
`equipmentImage`, `rentalTermsAndConditions`, `ownerInformation{ name, phone, address }`.

**Validation:** `rentalPrice` must be a finite number ≥ 0; `availableQuantity` an integer
≥ 0; at least one valid field required.

```bash
curl -X PATCH -H "Authorization: Bearer $OWNER_TOKEN" -H "Content-Type: application/json" \
  -d '{"rentalPrice":600}' http://localhost:5000/owner-action/update/665f...
```

**200:** updated document. Messages: `Equipment updated successfully` or
`Equipment updated successfully. It is now pending admin approval.` (when the listing was Approved).
**Errors:** `400 Invalid equipment ID` · `400 No valid fields provided for update` ·
`400 Invalid rental price` · `400 Invalid available quantity` ·
`404 Equipment not found or unauthorized` (IDOR guard) · `401` · `403` · `500`.

---

### `DELETE /owner-action/delete/:id`

Delete an owner's own listing. Filter includes `creatorEmail` — deleting another owner's
listing returns `404`.

| | |
|---|---|
| Auth | Required |
| Role | `owner` |

**200** `{"success":true,"message":"Equipment deleted successfully","data":{"deletedId":"..."}}`
**Errors:** `400`, `404 Equipment not found or unauthorized`, `401`, `403`, `500`.

---

## Admin Equipment Management

### `PATCH /update-equipment-status/:id`

Approve or reject a listing.

| | |
|---|---|
| Auth | Required |
| Role | `admin` |

**Body:** `{ "status": "Pending" | "Approved" | "Rejected" }`

```bash
curl -X PATCH -H "Authorization: Bearer $ADMIN_TOKEN" -H "Content-Type: application/json" \
  -d '{"status":"Approved"}' http://localhost:5000/update-equipment-status/665f...
```

**200** `{"success":true,"message":"Status updated successfully", ...}`
**Errors:** `400 Invalid Equipment Id` · `400 Invalid Equipment Status` · `404 Equipment not found` · `401` · `403` · `500`.

---

### `PATCH /admin-action/update/:id`

Admin edit of any listing. Same 12-field whitelist as the owner update (owners'
`ownerInformation` sub-update is **not** accepted here). Same price/quantity validation.

| | |
|---|---|
| Auth | Required |
| Role | `admin` |

**200:** updated document (`Equipment updated successfully`).
**Errors:** `400` (ID / no fields / price / quantity) · `404 Equipment not found` · `400 No changes made to equipment` · `401` · `403` · `500`.

---

### `DELETE /admin-action/delete/:id`

Permanently delete any listing.

| | |
|---|---|
| Auth | Required |
| Role | `admin` |

**200** `{"success":true,"message":"Equipment deleted successfully","data":{"deletedId":"..."}}`
**Errors:** `400 Invalid equipment ID` · `404 Equipment not found` · `400 Failed to delete equipment` · `401` · `403` · `500`.

---

## Favorites

All favorites endpoints require the **`customer`** role.

### `POST /favorites`

Save an Approved equipment to the caller's favorites.

| | |
|---|---|
| Auth | Required |
| Role | `customer` |

**Body:** `{ "equipmentId": "<ObjectId>" }`

```bash
curl -X POST -H "Authorization: Bearer $CUSTOMER_TOKEN" -H "Content-Type: application/json" \
  -d '{"equipmentId":"665f..."}' http://localhost:5000/favorites
```

**201:** favorite document (`_id`, `equipmentId`, `userId`, `userEmail`, `equipmentName`,
`category`, `equipmentImage`, `createdAt`).
**Errors:** `400 Invalid equipment ID` · `404 Approved equipment not found` ·
`409 Equipment already added to favorites` · `401 Unauthorized access` · `403` · `500`.
(A unique index on `{equipmentId, userId}` also backstops duplicates.)

---

### `GET /favorites`

The caller's favorites, paginated with search.

| | |
|---|---|
| Auth | Required |
| Role | `customer` |

**Query:** `page`, `limit` (default `10`, max `100`), `search` (escaped regex on
`equipmentName` or `category`).

**200:** favorites array + `meta`. **Errors:** `401`, `403`, `500`.

---

### `DELETE /favorites/:id`

Remove a favorite. The delete filter includes `userId: jwt.sub`, so users can only remove
their own favorites.

| | |
|---|---|
| Auth | Required |
| Role | `customer` |

**200** `{"success":true,"message":"Favorite removed successfully","data":{"deletedId":"..."}}`
**Errors:** `400 Invalid favorite ID` · `404 Favorite not found` · `401` · `403` · `500`.

---

## Payments & Webhook

### `POST /payments/stripe`

Create a booking and a Stripe Checkout session. **The price is computed server-side** —
never trusted from the client.

| | |
|---|---|
| Auth | Required |
| Role | `customer` |

**Request body**

| Field | Type | Required | Validation |
|---|---|---|---|
| `equipmentId` | ObjectId string | ✅ | valid ObjectId, exists, `status: "Approved"` |
| `startDate` | `YYYY-MM-DD` | ✅ | valid, not in the past |
| `endDate` | `YYYY-MM-DD` | ✅ | ≥ start date |
| `quantity` | integer | ✅ | ≥ 1 and ≤ `availableQuantity` |

**Server-side checks (in order):** valid inputs → equipment exists → Approved →
`creatorEmail !== jwt.email` (owners can't rent their own gear) → stock → dates →
duration computed by `rentalType` (`Daily`=days, `Weekly`=ceil(days/7),
`Monthly`=ceil(days/30)) → `totalPay = rentalPrice × duration × quantity`.

```bash
curl -X POST -H "Authorization: Bearer $CUSTOMER_TOKEN" -H "Content-Type: application/json" \
  -d '{"equipmentId":"665f...","startDate":"2026-12-01","endDate":"2026-12-05","quantity":1}' \
  http://localhost:5000/payments/stripe
```

**200**

```json
{
  "success": true,
  "message": "Stripe checkout session created successfully",
  "data": { "checkoutUrl": "https://checkout.stripe.com/c/pay/cs_test_...", "bookingId": "..." }
}
```

**Side effects:** inserts a `bookings` document (`bookingStatus: "Pending"`,
`paymentStatus: "Pending"`), then saves `stripeSessionId`. If session creation fails after
the insert, the booking remains Pending (no rollback — see [Security](./SECURITY.md)).

**Errors:** `400 Invalid booking information` · `404 Equipment not found` ·
`400 Equipment is not approved for rental` · `400 You cannot rent your own equipment` ·
`400 Not enough equipment available` · `400 Invalid rental dates` · `400 Invalid rental type` ·
`401`/`403` · `500 Failed to create payment session`.

---

### `POST /payments/webhook`

Stripe webhook receiver. **Requires the raw request body** — mounted with
`express.raw()` *before* `express.json()` in `app.js` (do not reorder).

| | |
|---|---|
| Auth | Stripe `stripe-signature` header, verified against `STRIPE_WEBHOOK_SECRET` |
| Role | n/a (external) |

**Processing (`checkout.session.completed` with `payment_status: "paid"`):**

1. Verify signature → `400 Invalid webhook signature` on failure.
2. Ignore other event types → `200 {received: true}`.
3. Run a **MongoDB transaction** (requires a replica set):
   - Skip if `booking.paymentStatus === "Paid"` (idempotency guard).
   - `$inc: {availableQuantity: -quantity}` guarded by `availableQuantity >= quantity`
     (rolls back the transaction if stock vanished).
   - Set booking → `paymentStatus: "Paid"`, `bookingStatus: "Confirmed"`, `paidAt`.
   - Upsert into `payments` keyed by `stripeSessionId` (replays never duplicate).

**Responses:** `200 {"received":true,"message":"Payment processed successfully"}` ·
`200 {"received":true,"message":"Payment is not completed"}` ·
`400 "Invalid webhook signature"` (text) · `400 "Invalid booking ID"` (text) ·
`500 {"message":"Webhook processing failed"}`.

**Local testing:** `stripe listen --forward-to localhost:5000/payments/webhook`

---

## Rentals (Bookings)

### `GET /my-rentals`

The customer's own bookings, paginated, with search and status filters.
Response documents are **projected** to: `equipmentName`, `startDate`, `endDate`,
`createdAt`, `totalPay`, `paymentStatus`, `bookingStatus`, `rentalDuration`,
`rentalType`, `quantity`.

| | |
|---|---|
| Auth | Required |
| Role | `customer` |

**Query:** `page`, `limit` (default `10`, max `100`), `search` (escaped regex on
`equipmentName`), `bookingStatus` (`Pending`\|`Confirmed`\|`Completed`\|`Cancelled`),
`paymentStatus` (`Pending`\|`Paid`\|`Failed`).

```bash
curl -H "Authorization: Bearer $CUSTOMER_TOKEN" \
  "http://localhost:5000/my-rentals?bookingStatus=Confirmed&page=1&limit=10"
```

**200:** rentals array + `meta`. **Errors:** `401 Unauthorized access`, `403`, `500`.

---

### `GET /all-rentals`

Admin view of **all** bookings with populated customer and owner information.

| | |
|---|---|
| Auth | Required |
| Role | `admin` |

**Query:** `page`, `limit` (default `10`, max `100`), `search` (escaped regex on
`equipmentName` or `userEmail`), `bookingStatus`, `paymentStatus`.

Each item is the booking document plus:

```json
{
  "customerInformation": { "name": "…", "email": "…", "phone": "…" },
  "ownerInformation": { "name": "…", "email": "…", "phone": "…" }
}
```

Population happens **only for the current page slice** (no N+1 over the full set).
**200:** array + `meta`. **Errors:** `401`, `403`, `500`.

---

### `GET /owner-rentals`

Bookings for all of the logged-in owner's equipment, paginated, with populated
customer/equipment/rental information.

| | |
|---|---|
| Auth | Required |
| Role | `owner` |

**Query:** `page`, `limit` (default `10`, max `100`). No search/filter parameters.

**Response shape (shaped, not raw):**

```json
{
  "success": true,
  "message": "Owner rental bookings fetched successfully",
  "data": [
    {
      "_id": "...",
      "customerInformation": { "name": "...", "email": "...", "phone": "..." },
      "equipmentInformation": { "equipmentName": "...", "brand": "...", "model": "...", "equipmentImage": "..." },
      "rentalDuration": { "startDate": "...", "endDate": "...", "duration": 5, "rentalType": "Daily" },
      "quantity": 1,
      "bookingAmount": 7500,
      "paymentStatus": "Paid",
      "bookingStatus": "Confirmed",
      "createdAt": "..."
    }
  ],
  "meta": { "page": 1, "limit": 10, "total": 12, "totalPages": 2, "hasNextPage": true, "hasPrevPage": false }
}
```

Owners with no listings get `200` with `data: []` and `meta.total = 0`.
**Errors:** `401`, `403`, `500`.

---

## Analytics

### `GET /analytics/dashboard-stats`

Role-aware dashboard statistics. The response shape depends on the token's `role`.

| | |
|---|---|
| Auth | Required |
| Role | `admin`, `owner`, `customer` (any authenticated user; shape varies by role) |

**Admin response**

```json
{
  "success": true,
  "message": "Admin dashboard analytics fetched successfully",
  "data": {
    "role": "admin",
    "overview": { "totalUsers": 51, "totalEquipment": 30, "totalBookings": 21, "pendingApprovals": 3, "completedRentals": 5, "totalRevenue": 45000 },
    "charts": {
      "monthlyRevenue": [ { "month": "Jun 2026", "revenue": 12000 } ],
      "monthlyBookings": [ { "month": "Jun 2026", "bookings": 4 } ],
      "categoryDistribution": [ { "category": "Construction", "count": 9 } ],
      "statusDistribution": [ { "status": "Approved", "count": 24 }, { "status": "Pending", "count": 3 }, { "status": "Rejected", "count": 3 } ]
    }
  }
}
```

- **Revenue** = sum of `payments.amount` where `paymentStatus: "Paid"`; falls back to
  `bookings.totalPay` for paid bookings when `payments` is empty (legacy data).
- `monthlyRevenue`/`monthlyBookings` cover the **last 6 months** (computed in-process
  from paid/all bookings).

**Owner response:** `overview` = `{totalEquipment, approvedEquipment, pendingEquipment,
totalRentalsReceived, completedRentals, activeBookings, pendingBookings, totalEarnings}`
and `charts` = `{monthlyEarnings, monthlyRentals, statusDistribution}`.
`totalEarnings` sums `totalPay` over the owner's **Paid** bookings.

**Customer response:** `overview` = `{totalRentals, activeBookings, pendingBookings,
completedRentals, totalPaid}`, `charts: null`.

**Errors:** `401 Unauthorized user` (missing role/email), `403`, `500 Failed to load dashboard analytics`.

---

## Endpoint Summary Table

| Method | Path | Auth | Role(s) | Paginated |
|---|---|---|---|---|
| GET | `/` | — | public | — |
| GET | `/home-data` | — | public | — |
| GET | `/users` | ✅ | admin | ✅ |
| GET | `/users/profile` | ✅ | admin, owner, customer | — |
| PATCH | `/users/profile` | ✅ | admin, owner, customer | — |
| PATCH | `/update-user-role/:id` | ✅ | admin | — |
| GET | `/equipments` | — | public | ✅ |
| GET | `/equipments/all-equipments` | ✅ | admin | ✅ |
| GET | `/equipments/:id` | ✅ | customer, admin | — |
| GET | `/equipments/my-equipment/:id` | ✅ | owner | — |
| GET | `/my-equipments` | ✅ | owner | ✅ |
| POST | `/add-equipment` | ✅ | owner | — |
| PATCH | `/owner-action/update/:id` | ✅ | owner | — |
| DELETE | `/owner-action/delete/:id` | ✅ | owner | — |
| PATCH | `/update-equipment-status/:id` | ✅ | admin | — |
| PATCH | `/admin-action/update/:id` | ✅ | admin | — |
| DELETE | `/admin-action/delete/:id` | ✅ | admin | — |
| POST | `/favorites` | ✅ | customer | — |
| GET | `/favorites` | ✅ | customer | ✅ |
| DELETE | `/favorites/:id` | ✅ | customer | — |
| POST | `/payments/stripe` | ✅ | customer | — |
| POST | `/payments/webhook` | Stripe sig | — | — |
| GET | `/my-rentals` | ✅ | customer | ✅ |
| GET | `/all-rentals` | ✅ | admin | ✅ |
| GET | `/owner-rentals` | ✅ | owner | ✅ |
| GET | `/analytics/dashboard-stats` | ✅ | any | — |
