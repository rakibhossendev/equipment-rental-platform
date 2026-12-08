# Equipment Rental Platform — Documentation

Welcome to the complete documentation for the **Equipment Rental Platform**, a full-stack
equipment rental marketplace where customers rent equipment from equipment owners, with
role-based dashboards for **Admin**, **Owner**, and **Customer** users.

This directory is the single source of truth for understanding, installing, configuring,
operating, maintaining, and deploying the platform.

## Documentation Index

| Document | Description |
|---|---|
| [Getting Started](./GETTING_STARTED.md) | System requirements, installation, environment setup, first run |
| [Architecture](./ARCHITECTURE.md) | Monorepo layout, frontend/backend architecture, request lifecycles, diagrams |
| [Database](./DATABASE.md) | Collections, fields, relationships, indexes, validation rules |
| [ER Diagram](./assets/database-erd.md) | Complete Mermaid entity-relationship diagram |
| [API Documentation](./API_DOCUMENTATION.md) | Every REST endpoint with examples, errors, and pagination |
| [Authentication](./AUTHENTICATION.md) | Registration, login, sessions, JWT, JWKS verification |
| [Authorization](./AUTHORIZATION.md) | Roles, permissions, route guards, ownership rules |
| [Security](./SECURITY.md) | Implemented protections and recommended improvements |
| [Pagination](./PAGINATION.md) | Server-side pagination, filtering, search, sorting |
| [Environment Variables](./ENVIRONMENT_VARIABLES.md) | Every env var, purpose, required/optional status |
| [Development Guide](./DEVELOPMENT_GUIDE.md) | Conventions, workflows, adding features and endpoints |
| [Deployment](./DEPLOYMENT.md) | Production build and hosting instructions |
| [Troubleshooting](./TROUBLESHOOTING.md) | Common errors and their solutions |
| [Contributing](./CONTRIBUTING.md) | Development and contribution guidelines |
| [Changelog](./CHANGELOG.md) | Release history and versioning convention |
| [License](./LICENSE.md) | License status and terms |
| [OpenAPI Specification](./openapi.yaml) | Machine-readable OpenAPI 3.1 spec for the REST API |

## Project at a Glance

- **Frontend** — Next.js 16 (App Router), React 19, Tailwind CSS v4, shadcn/ui (Base UI)
- **Backend** — Express 5 (ESM), MongoDB native driver, Stripe Checkout
- **Auth** — Better Auth (email/password + Google) issuing JWTs, verified by the API via JWKS
- **Database** — MongoDB (`equipment-rental-platform-db`): `equipments`, `user`, `bookings`, `payments`, `favorites`
- **Payments** — Stripe Checkout (currency `bdt`) with a signed webhook and transactional fulfillment
- **Monorepo** — npm workspaces: `apps/web` + `apps/server`

## Quick Links

- Repository root README: [`../README.md`](../README.md)
- Frontend app: [`../apps/web/`](../apps/web/)
- Backend app: [`../apps/server/`](../apps/server/)
- Frontend design system / UI memory: [`../apps/web/AGENTS.md`](../apps/web/AGENTS.md)
- Backend engineering notes: [`../apps/server/AGENTS.md`](../apps/server/AGENTS.md)

## Reading Order for New Developers

1. [Getting Started](./GETTING_STARTED.md) — get the project running locally.
2. [Architecture](./ARCHITECTURE.md) — understand how the pieces fit together.
3. [Authentication](./AUTHENTICATION.md) + [Authorization](./AUTHORIZATION.md) — understand identity and access.
4. [API Documentation](./API_DOCUMENTATION.md) — look up any endpoint.
5. [Database](./DATABASE.md) — understand the data model.
