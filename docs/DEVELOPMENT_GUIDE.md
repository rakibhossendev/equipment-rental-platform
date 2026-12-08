# Development Guide

Practical guide for working in this monorepo: conventions, workflows, and recipes for
adding features. All patterns below exist in the codebase today.

---

## 1. Repository Layout & Conventions

```
Equipmet_Rental_Platform/
├── package.json              # workspace root — all npm scripts live here
├── package-lock.json         # single lockfile
├── node_modules/             # hoisted deps (never commit)
├── docs/                     # this documentation
└── apps/
    ├── web/                  # Next.js 16 (App Router)
    │   ├── src/app/**        # routes (route groups: (public), (authentication), dashboard)
    │   ├── src/components/** # UI (shadcn/ui primitives + domain components)
    │   ├── src/lib/action/** # API calls, grouped by domain (equipment/, rentals/, ...)
    │   ├── src/lib/**        # auth config, jwt helpers, utils
    │   ├── src/config/**     # env accessor
    │   └── typescript/main.ts# shared TypeScript types
    └── server/               # Express 5 (ESM)
        ├── src/routes/<domain>/*.route.js   # routers, one file per resource/verb group
        ├── src/middleware/auth.js           # JWT + role guards
        ├── src/config/{env,db,stripe}.js    # configuration & DB handles
        ├── src/utils/{apiResponse,apiError,pagination}.js
        └── test/*.test.js                   # node:test suites
```

**Naming conventions (observed):**

| Thing | Convention | Examples |
|---|---|---|
| Server route files | `<resource>.route.js` or `<verb>.<resource>.route.js` | `user.route.js`, `get.equipment.route.js` |
| Route variables | `*Router` (some `*Route`/`*Routers` — match the file you're in) | `userRouter`, `paymentRouter` |
| Web actions | `<verb>-<noun>.ts` or `<verb><Noun>.ts` in `src/lib/action/<domain>/` | `add-equipment.ts`, `myRental.ts` |
| Mongo collections | lowerCamel, exported as the variable name | `equipment`, `bookings`, `favorites` |
| Response helper | always `sendAPIResponse(...)` | never hand-rolled `res.json({...})` for envelopes |

---

## 2. Coding Standards

### Server (JavaScript / ESM)

- `"type": "module"` — use `import`/`export`, never `require`.
- One concern per file; routers export a single `Router` instance.
- Every handler is `async` and wrapped in `try/catch`; return explicit numeric statuses
  through `sendAPIResponse`; log internals with `console.error`, return generic messages.
- Validate **before** touching the database: `ObjectId.isValid()` first, then field
  checks, then query.
- Whitelist mutable fields — never spread `request.body` into `$set`.
- Sanitize any regex input with `escapeRegex()`.
- Import paths: relative (`../../config/db.js`). No aliases on the server.

### Web (TypeScript / React)

- Follow `apps/web/AGENTS.md` for UI/design-system rules (shadcn `base-nova`, Tailwind
  v4 tokens, framer-motion conventions, dark mode via CSS variables).
- All `process.env` reads go through `src/config/env-config.ts` — no scattered
  `process.env` in components (verified by grep: only the two config files read env).
- Shared types live in `typescript/main.ts`; component-private props stay local.
  Import via relative path: `import type { Equipment } from "../../../../typescript/main"`.
- Data fetching: create/extend an action in `src/lib/action/<domain>/` that attaches the
  Bearer token and uses `cache: "no-store"`; pages never call `fetch` directly.
- `export const dynamic = "force-dynamic"` on session-gated layouts/pages.

### Git

- Small, focused commits with conventional prefixes:
  `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- Never commit `.env*`, `node_modules`, `.next`, build output.
- Do not touch inner `.git` folders of `apps/*` (legacy sub-repos; see root README).

---

## 3. Shared Package Usage

There is **no `packages/` workspace**. "Sharing" happens two ways:

1. **TypeScript contract** — `apps/web/typescript/main.ts` declares every API payload
   (`Equipment`, `UserType`, `PaginationMeta`, `AdminRental`, `HomeData`, …). When the
   server changes a response shape, update this file.
2. **JSON envelope contract** — the server's `sendAPIResponse` defines
   `{ success, message, data, meta? }`. Actions parse that shape.

If you need true code sharing (e.g. validation schemas used by both apps), add a
`packages/shared` workspace and reference it from both `package.json` files — npm
workspaces supports it without extra tooling.

---

## 4. Validation Patterns

The server validates manually (no schema library). Follow the existing pattern:

```js
// 1. Path param
if (!ObjectId.isValid(id)) {
    return sendAPIResponse(response, null, false, 400, "Invalid equipment ID");
}
// 2. Required body fields
const requiredFields = ["equipmentName", "category", /* ... */];
for (const field of requiredFields) {
    if (data[field] === undefined || data[field] === null || data[field] === "") {
        return sendAPIResponse(response, null, false, 400, `${field} is required`);
    }
}
// 3. Ranges / enums
if (!Number.isFinite(data.rentalPrice) || data.rentalPrice < 0) {
    return sendAPIResponse(response, null, false, 400, "Invalid rental price");
}
if (!allowedStatus.includes(status)) {
    return sendAPIResponse(response, null, false, 400, "Invalid Equipment Status");
}
// 4. Whitelist before write
const allowedFields = ["equipmentName", /* ... */];
```

On the web side, form validation happens client-side before calling actions
(see `verify-password.ts` for the password rules).

---

## 5. API Development Workflow

1. **Design** the endpoint (method, path, auth, roles, query/body, response).
2. **Create or extend** a router in `apps/server/src/routes/<domain>/`.
3. **Mount** it in `src/app.js` if it's a new path (order matters: webhook before JSON parsing).
4. **Guard** it: `checkAuthenticateUser` then `verifyRole(...)` before the handler.
5. **Paginate** list endpoints with `parsePaginationParams` + `getMeta`.
6. **Add tests** in `apps/server/test/` (node:test + `assert/strict`).
7. **Expose it to the frontend** with an action in `src/lib/action/<domain>/`:
   ```ts
   export async function myThing(query = "") {
       const token = await getJWTTokenServer();
       const response = await fetch(`${env.NEXT_PUBLIC_API_BASE_URL}/my-thing?${query}`, {
           headers: { Authorization: `Bearer ${token}` },
           cache: "no-store",
       });
       if (!response.ok) throw new Error("Failed to fetch my thing");
       return response.json();
   }
   ```
8. **Update docs**: `docs/API_DOCUMENTATION.md`, `docs/openapi.yaml`, types in
   `typescript/main.ts`.

### Checklist for a new protected endpoint

- [ ] Mounted in `app.js`
- [ ] `checkAuthenticateUser` + `verifyRole(...)` present
- [ ] `ObjectId.isValid` / type checks before queries
- [ ] Ownership filter where the resource belongs to a user
- [ ] `sendAPIResponse` used for every return path
- [ ] Paginated + `meta` if it's a list
- [ ] `escapeRegex` on any `$regex` built from user input
- [ ] Action + TypeScript types added on the web side
- [ ] Tests added; `npm test` passes

---

## 6. Database Development Workflow

- No migrations — MongoDB is schemaless. Update code defensively:
  `doc.field ?? default` when reading fields you've newly introduced.
- **Indexes** are created in `createIndexes()` (`apps/server/src/config/db.js`) and run
  in the background on every boot. Add new indexes there; they're idempotent.
- Keep denormalized snapshots (booking `equipmentName`, favorite `equipmentName`) in sync
  at write time — the codebase already does this.
- Changing a response shape? Update the projection in the handler **and**
  `typescript/main.ts`.
- Test against a real database (Atlas or local replica set) — unit tests use mocks.

---

## 7. Error Handling Conventions

| Situation | How |
|---|---|
| Expected client mistake | `sendAPIResponse(response, null, false, 400, "…")` in the handler |
| Authn/authz failure | Middleware returns `401`/`403` (never reach the handler) |
| Missing resource / not visible | `404` with a message that doesn't leak existence across tenants |
| Unexpected exception | `throw` inside the try — the central handler in `app.js` returns JSON `500` |
| Need a typed error | `new ApiError(404, "…")` — both argument orders are normalized (tested) |

Never return `error.message` from unexpected exceptions to the client.

---

## 8. Testing Workflow

```bash
npm test                          # from repo root (runs apps/server tests)
npm run test --workspace apps/server   # equivalent
```

- Runner: Node's built-in `node:test` + `assert/strict` — no extra framework.
- Suites: `pagination.test.js`, `security.test.js`, `integration.test.js`
  (31 tests, all passing as of this writing).
- Style: pure-function tests where possible (`parsePaginationParams`, `escapeRegex`,
  `ApiError`, `sendAPIResponse`); middleware tests mock `req`/`res`; behavioral tests
  simulate constraints with in-memory fixtures.
- The **web app has no test runner configured** (only `eslint`). If you add one, wire it
  into the root `test` script alongside the server's.

---

## 9. Adding a New Feature (end-to-end example)

Scenario: *"customers can leave a review on completed rentals."*

1. **DB**: decide fields (`reviews: { bookingId, userEmail, rating, comment, createdAt }`);
   add an index in `createIndexes()`.
2. **API**: `src/routes/rentals/review.route.js`
   - `POST /rentals/:bookingId/review` — `checkAuthenticateUser, verifyRole("customer")`,
     validate booking belongs to `userEmail` and is `Completed`, insert.
   - Mount: `app.use("/rentals", reviewRouter)` (mind path collisions).
3. **Types**: add `Review` + payload interfaces to `apps/web/typescript/main.ts`.
4. **Action**: `src/lib/action/rentals/submit-review.ts` with Bearer token.
5. **UI**: component in the customer dashboard route group; follow `apps/web/AGENTS.md`.
6. **Tests**: ownership rule + validation cases in `apps/server/test/`.
7. **Docs**: endpoint table + OpenAPI entry + pagination entry if listable.

---

## 10. Daily Loop

```bash
npm run dev          # both apps, watch mode (server uses nodemon)
npm run lint         # ESLint (web) — 0 errors expected; 2 known warnings in auth forms
npm test             # server suite
npm run build        # production build of the web app
```

Known lint warnings (pre-existing, unused `router` variables in `SignInForm.tsx` /
`SignupForm.tsx`) are intentionally left alone unless you're touching those files.
