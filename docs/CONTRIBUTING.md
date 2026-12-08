# Contributing

Thanks for your interest in improving the Equipment Rental Platform. This document
explains how to set up a development environment, the standards we hold changes to, and
how to submit them.

---

## 1. Getting Set Up

Follow [Getting Started](./GETTING_STARTED.md) — in short:

```bash
git clone <repository-url>
cd Equipmet_Rental_Platform
npm install
cp apps/web/.env.example apps/web/.env.local   # fill in values
cp apps/server/.env.example apps/server/.env   # fill in values
npm run dev
```

Verify your environment before starting work:

```bash
npm run lint    # must report 0 errors
npm test        # must pass (31 tests)
```

---

## 2. Project Structure at a Glance

```
apps/web/     Next.js 16 frontend — pages, UI, Better Auth, API actions
apps/server/  Express 5 API — routes, middleware, MongoDB access
docs/         Project documentation (you are here)
```

Read these before making non-trivial changes:

| File | Why |
|---|---|
| `apps/web/AGENTS.md` | UI/design-system rules (shadcn `base-nova`, tokens, dark mode, motion) |
| `apps/server/AGENTS.md` | API conventions, auth rules, route layout |
| `docs/ARCHITECTURE.md` | How requests flow through both apps |
| `docs/DEVELOPMENT_GUIDE.md` | Workflow recipes (new endpoint, new feature) |

---

## 3. Development Workflow

1. **Branch** from the default branch with a descriptive name:
   ```bash
   git checkout -b feat/favorite-sorting
   # prefixes: feat/, fix/, docs/, refactor/, test/, chore/
   ```
2. **Implement** following the conventions in
   [Development Guide §2](./DEVELOPMENT_GUIDE.md#2-coding-standards):
   - Server: ESM, `sendAPIResponse` envelope, validation before queries, ownership
     filters, `escapeRegex` on user input, whitelisted updates.
   - Web: env via `src/config/env-config.ts`, shared types in `typescript/main.ts`,
     data access through actions in `src/lib/action/**`, UI per `apps/web/AGENTS.md`.
3. **Test** your change:
   - Add/extend tests in `apps/server/test/` for any server behavior change.
   - Manually verify the affected flows in the browser (both roles where relevant).
4. **Document** user-visible or API-visible changes:
   - Endpoint changes → `docs/API_DOCUMENTATION.md` + `docs/openapi.yaml`
   - New env vars → `docs/ENVIRONMENT_VARIABLES.md` + the relevant `.env.example`
   - Schema changes → `docs/DATABASE.md` + `docs/assets/database-erd.md`
5. **Run the gates:**
   ```bash
   npm run lint
   npm test
   npm run build
   ```
6. **Commit** with conventional messages:
   ```
   feat(server): add rating filter to favorites listing
   fix(web): reset form state after failed signup
   docs: clarify webhook replica-set requirement
   chore(server): bump stripe dependency
   ```

---

## 4. Pull Request Guidelines

- **One concern per PR** — refactors separate from features.
- **Describe the change:** what, why, how to test (steps or screenshots for UI).
- **Link related issues** if any.
- **Checklist** (reviewers will look for these):
  - [ ] `npm run lint` → 0 errors
  - [ ] `npm test` → all passing (new behavior covered by tests)
  - [ ] `npm run build` → succeeds
  - [ ] No secrets, `.env` files, or personal data committed
  - [ ] API contract changes documented (API docs + OpenAPI + `typescript/main.ts`)
  - [ ] No unrelated formatting churn
- **Do not** weaken or remove security checks to make a feature work; propose the
  secure alternative (see [Security — recommended improvements](./SECURITY.md)).

---

## 5. Coding Standards (summary)

- **JavaScript (server):** ESM only, `async/try-catch` handlers, explicit numeric
  statuses, generic error messages to clients, relative imports.
- **TypeScript (web):** strict-friendly types, no `any` for API payloads, shared types
  centralized in `typescript/main.ts`.
- **Naming:** route files `*.route.js`; web actions in `src/lib/action/<domain>/`.
- **Database:** no migrations — additive, defensive reads; new indexes go in
  `createIndexes()` in `apps/server/src/config/db.js`.
- **Commits:** conventional prefixes; small and focused.

---

## 6. Testing Guidelines

- Runner: Node's built-in `node:test` with `assert/strict` — no extra dependencies.
- Put tests in `apps/server/test/` (`*.test.js`).
- Prefer pure-function tests for utilities; mock `req`/`res` for middleware; use
  fixtures for behavioral/security constraints.
- Every security-relevant change (auth, ownership, validation) needs a test.

```bash
npm test                                   # root
npm run test --workspace apps/server       # explicit
```

---

## 7. Reporting Bugs

Open an issue with:

1. **Environment:** OS, `node -v`, `npm -v`, browser (for UI bugs).
2. **Steps to reproduce** — minimal, deterministic.
3. **Expected vs. actual** behavior, including the API envelope `message` or console
   output (redact tokens, connection strings, and keys).
4. **Screenshots** for UI issues.

Security vulnerabilities: **do not** open a public issue — contact the maintainers
privately with the details and a reproduction.

---

## 8. Documentation Contributions

- Match the style of existing docs: professional English, consistent Markdown, working
  relative links, syntax-highlighted code fences.
- Never document a feature that doesn't exist in source; if you propose one, mark it
  clearly as a proposal.
- Keep secrets and real credentials out of docs — placeholders only
  (`sk_test_...`, `your-key`).

---

## 9. License & Ownership

See [LICENSE](./LICENSE.md). By contributing, you agree that your contributions are
distributed under the same terms as the repository's declared license (currently
`ISC` in `apps/server/package.json`; see the license doc for details).
