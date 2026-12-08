# API Documentation Reference

The Equipment Rental Platform backend exposes a REST API powered by Express 5.

For the comprehensive, endpoint-by-endpoint reference with request and response payloads, query parameters, authorization requirements, and error states, see:

👉 **[API_DOCUMENTATION.md](./API_DOCUMENTATION.md)**

Machine-readable OpenAPI 3.1 specification:
👉 **[openapi.yaml](./openapi.yaml)**

---

## Quick Summary of Endpoints

### Base URL
- **Local Development:** `http://localhost:5000`
- **Authentication:** `Authorization: Bearer <JWT>` (issued by Better Auth via Next.js client)
- **Response Format:** Standard JSON envelope `{ success, message, data, meta? }`

### Public Endpoints
- `GET /` — Health & server status check
- `GET /home-data` — Aggregated catalog & summary statistics
- `GET /equipments` — Paginated equipment catalog (`page`, `limit`, `search`, `category`, `sort`, `minPrice`, `maxPrice`)
- `GET /equipments/all-equipments` — Paginated catalog for admin oversight
- `GET /equipments/:id` — Single equipment details (requires `Approved` status for customers)

### Authenticated Customer Endpoints
- `GET /users/me` — Current authenticated user profile
- `POST /payments/stripe` — Initialize Stripe Checkout session for equipment booking
- `GET /my-rentals` — Paginated rental history of the authenticated customer
- `GET /favorite` — Paginated favorite equipment listings of current user
- `POST /favorite/:equipmentId` — Add equipment to favorites
- `DELETE /favorite/:equipmentId` — Remove equipment from favorites

### Authenticated Owner Endpoints
- `POST /add-equipment` — Submit new equipment listing (defaults to `Pending` status)
- `GET /owner-equipments` — Paginated equipment owned by the authenticated owner
- `PUT /owner-action/edit/:id` — Update owner's own equipment listing
- `DELETE /owner-action/delete/:id` — Delete owner's own equipment listing
- `GET /owner-rentals` — Paginated booking requests & rental history for owner's equipment

### Authenticated Admin Endpoints
- `GET /users` — Paginated list of all registered users (credentials excluded)
- `PATCH /user-role/:id` — Promote or demote user role (`customer`, `owner`, `admin`)
- `PATCH /update-equipment-status/:id` — Approve or reject equipment listing (`Approved`, `Rejected`, `Pending`)
- `PUT /admin-action/edit/:id` — Administrative update of any equipment listing
- `DELETE /admin-action/delete/:id` — Administrative deletion of any equipment listing
- `GET /admin-rentals` — Paginated listing of all platform bookings
- `GET /analytics` — Platform-wide analytics (revenue, monthly booking trends, category breakdowns)

### Webhook Endpoints
- `POST /payments/webhook` — Stripe signature-verified webhook handler for automated fulfillment
