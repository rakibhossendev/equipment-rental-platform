# Pagination

The API implements **server-side pagination** through a single reusable utility:
`apps/server/src/utils/pagination.js`. Every paginated list endpoint uses it, and the
response envelope carries a `meta` object.

---

## 1. Supported Query Parameters

| Parameter | Type | Default | Behavior |
|---|---|---|---|
| `page` | integer | `1` | Parsed with `parseInt(..., 10)`. If `NaN` or `< 1` → falls back to the default (`1`) |
| `limit` | integer | `10`* | If `NaN` or `< 1` → default. If `> maxLimit` → **clamped to `maxLimit`** |

\* The public equipment catalog (`GET /equipments`) uses **`defaultLimit: 12`**; all other
paginated endpoints use `10`. Every endpoint uses **`maxLimit: 100`**.

**Derived values (not query params):**

```
skip = (page - 1) × limit
```

Invalid input never produces an error — values silently normalize (covered by
`test/pagination.test.js`).

---

## 2. Response Metadata

Endpoints pass `getMeta(total)` to `sendAPIResponse(...)`, which adds `meta` to the
envelope:

```json
{
  "success": true,
  "message": "Equipment fetched successfully",
  "data": [ /* page slice */ ],
  "meta": {
    "page": 1,
    "limit": 12,
    "total": 57,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPrevPage": false
  }
}
```

| Meta field | Type | Calculation |
|---|---|---|
| `page` | integer | Requested (normalized) page |
| `limit` | integer | Effective page size |
| `total` | integer | `countDocuments(query)` — **database-level** count of the *filtered* set; non-number/negative input is coerced to `0` |
| `totalPages` | integer | `Math.ceil(total / limit)` |
| `hasNextPage` | boolean | `page < totalPages` |
| `hasPrevPage` | boolean | `page > 1 && totalPages > 0` |

`meta` is **only** present on paginated endpoints (omitted otherwise — see
`sendAPIResponse` and the envelope tests).

---

## 3. Total Record Calculation

Pattern used by every list handler:

```js
const { page, limit, skip, getMeta } = parsePaginationParams(request.query, {
  defaultLimit: 10,
  maxLimit: 100,
});

const total = await collection.countDocuments(query);   // full filtered count
const data  = await collection.find(query)
  .sort(sortQuery)
  .skip(skip)
  .limit(limit)
  .toArray();

return sendAPIResponse(response, data, true, 200, "…", getMeta(total));
```

Counts are always computed **after** filters are applied, so `total` reflects the filtered
result set, not the whole collection.

---

## 4. Filtering with Pagination

Filters are applied to the Mongo query **before** `countDocuments`/`find`, so pagination
operates on the filtered set.

**Example — customer rentals with status filter:**

```bash
GET /my-rentals?bookingStatus=Confirmed&paymentStatus=Paid&page=2&limit=10
Authorization: Bearer <customer-jwt>
```

```json
{
  "success": true,
  "message": "My rentals fetched successfully",
  "data": [ /* 10 confirmed+paid bookings, items 11–20 */ ],
  "meta": { "page": 2, "limit": 10, "total": 23, "totalPages": 3, "hasNextPage": true, "hasPrevPage": true }
}
```

Supported filters per endpoint:

| Endpoint | Filter params |
|---|---|
| `GET /equipments` | `search`, `category`, `rentalType`, `minPrice`, `maxPrice`, `availability` |
| `GET /equipments/all-equipments` | `search`, `status` |
| `GET /my-equipments` | `search`, `status` |
| `GET /users` | `search`, `role` |
| `GET /my-rentals` | `search`, `bookingStatus`, `paymentStatus` |
| `GET /all-rentals` | `search`, `bookingStatus`, `paymentStatus` |
| `GET /favorites` | `search` |
| `GET /owner-rentals` | *(none — pagination only)* |

---

## 5. Search with Pagination

Search strings are **regex-escaped** with `escapeRegex()` before interpolation:

```js
const sanitized = escapeRegex(search.trim());
query.$or = [ { equipmentName: { $regex: sanitized, $options: "i" } }, … ];
```

- Case-insensitive (`$i`).
- Metacharacters (`. * + ? ^ $ { } ( ) | [ ] \`) are neutralized → no ReDoS / regex
  injection (`test/pagination.test.js` covers this).
- Empty/whitespace-only `search` is ignored.

```bash
GET /equipments?search=excavator%20(320)&page=1&limit=12
```

---

## 6. Sorting with Pagination

Default sort is **deterministic**: `{ createdAt: -1, _id: -1 }` — the `_id` tie-break
prevents documents with identical timestamps from shifting between pages.

The public catalog accepts a `sort` param:

| `sort` value | Sort applied |
|---|---|
| *(absent)*, `recent`, `newest` | `{ createdAt: -1, _id: -1 }` |
| `price-asc` | `{ rentalPrice: 1, _id: -1 }` |
| `price-desc` | `{ rentalPrice: -1, _id: -1 }` |

```bash
GET /equipments?sort=price-asc&page=1&limit=12
```

---

## 7. Empty Results

A valid query with no matches returns `200` with an empty array and zeroed meta — never
`404`:

```json
{
  "success": true,
  "message": "Equipment fetched successfully",
  "data": [],
  "meta": { "page": 1, "limit": 12, "total": 0, "totalPages": 0, "hasNextPage": false, "hasPrevPage": false }
}
```

Special case: `GET /owner-rentals` for an owner with no equipment short-circuits with
`data: []`, `message: "No equipment found"`, `meta.total = 0`.

---

## 8. Invalid Page Handling

Normalization rules (never an error):

| Input | Result |
|---|---|
| `page=0`, `page=-5`, `page=abc`, `page=` (empty) | `page = 1` |
| `limit=0`, `limit=-10`, `limit=abc` | `limit = default (10 or 12)` |
| `limit=5000` | `limit = 100` (clamped to `maxLimit`) |
| `page=99` beyond the last page | `data: []`, `hasNextPage: false`, `hasPrevPage: true` (out-of-range pages are legal; `meta.totalPages` tells the client the real range) |

---

## 9. Endpoints Supporting Pagination

| Endpoint | Default limit | Max | Notes |
|---|---|---|---|
| `GET /equipments` | 12 | 100 | Public catalog; search/filter/sort |
| `GET /equipments/all-equipments` | 10 | 100 | Admin |
| `GET /my-equipments` | 10 | 100 | Owner |
| `GET /users` | 10 | 100 | Admin; sensitive-field projection |
| `GET /my-rentals` | 10 | 100 | Customer; projected fields |
| `GET /all-rentals` | 10 | 100 | Admin; populated customer/owner info per page slice |
| `GET /owner-rentals` | 10 | 100 | Owner; populated/reshaped per page slice |
| `GET /favorites` | 10 | 100 | Customer |

> Population of related documents (customer/owner/equipment info) happens **only for the
> current page slice** after `skip/limit` — counts stay at the database level, avoiding
> full-collection scans for metadata.

---

## 10. Client-Side Contract

The frontend types mirror this contract in `apps/web/typescript/main.ts`:

```ts
export interface PaginationMeta {
  page: number;
  limit: number;
  total: number;
  totalPages: number;
  hasNextPage: boolean;
  hasPrevPage: boolean;
}

export interface EquipmentListResponse {
  success?: boolean;
  message?: string;
  data: Equipment[];
  meta?: PaginationMeta;
}
```

Actions pass query strings through verbatim, e.g.
`getAllEquipment(query)` → `fetch(\`${NEXT_PUBLIC_API_BASE_URL}/equipments?${query}\`)`.
