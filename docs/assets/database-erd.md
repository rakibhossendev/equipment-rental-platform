# Database ER Diagram

Entity-relationship diagram for `equipment-rental-platform-db`, generated from the
verified collection schemas (see [Database Documentation](../DATABASE.md)).

> Relationship cardinalities reflect **application-enforced** references (MongoDB has no
> foreign keys). Join fields are annotated on each relationship.

## Mermaid ER Diagram

```mermaid
erDiagram
    USER ||--o{ EQUIPMENTS : "creatorEmail (owns listing)"
    USER ||--o{ BOOKINGS : "userEmail (places booking)"
    USER ||--o{ FAVORITES : "userId (saves favorite)"
    EQUIPMENTS ||--o{ BOOKINGS : "equipmentId (booked listing)"
    EQUIPMENTS ||--o{ FAVORITES : "equipmentId (favorited listing)"
    BOOKINGS ||--o| PAYMENTS : "bookingId (settled by)"

    EQUIPMENTS {
        ObjectId _id PK
        string creatorEmail "owner email, join → user.email"
        string equipmentName "required"
        string description "default empty"
        string category "Construction, Electronics, ..."
        string location "required, searchable"
        number rentalPrice "required, > 0"
        string rentalType "Daily | Weekly | Monthly"
        int availableQuantity "required, >= 0, decremented on payment"
        string equipmentCondition "default Good"
        string brand "default empty"
        string model "default empty"
        string equipmentImage "ImageBB URL"
        string rentalTermsAndConditions "default empty"
        object ownerInformation "{name, email(server-set), phone, address}"
        string status "Pending | Approved | Rejected, server-set"
        date createdAt "sort key"
        date updatedAt "updated on edit"
    }

    USER {
        ObjectId _id PK "JWT sub"
        string name "required"
        string email UK "unique, join key"
        boolean emailVerified "Better Auth"
        string image "avatar URL"
        string role "admin | owner | customer, default customer, server-set"
        string phoneNumber "optional"
        string address "optional"
        date createdAt
        date updatedAt
    }

    BOOKINGS {
        ObjectId _id PK
        ObjectId equipmentId FK "→ equipments._id"
        string equipmentName "denormalized"
        string userEmail "join → user.email"
        string startDate "YYYY-MM-DD"
        string endDate "YYYY-MM-DD"
        int quantity "1..availableQuantity"
        int rentalDuration "computed server-side"
        string rentalType "Daily | Weekly | Monthly"
        number totalPay "price × duration × qty, server-computed"
        string bookingStatus "Pending | Confirmed | Completed | Cancelled"
        string paymentStatus "Pending | Paid"
        string stripeSessionId "Checkout session id"
        date paidAt "set by webhook"
        date createdAt "sort key"
    }

    PAYMENTS {
        ObjectId _id PK
        ObjectId bookingId FK "→ bookings._id"
        string userEmail "customer email"
        string stripeSessionId UK "upsert idempotency key"
        string transactionId "PaymentIntent id"
        number amount "amount_total / 100"
        string currency "bdt"
        string paymentStatus "Paid"
        date createdAt
    }

    FAVORITES {
        ObjectId _id PK
        ObjectId equipmentId FK "→ equipments._id"
        string userId "JWT sub → user._id"
        string userEmail "denormalized"
        string equipmentName "denormalized"
        string category "denormalized"
        string equipmentImage "denormalized"
        date createdAt "sort key"
    }
```

## Relationship Summary

| Parent | Child | Join field (child) | Cardinality | Enforced by |
|---|---|---|---|---|
| `user` | `equipments` | `creatorEmail` = `user.email` | 1 : N | App filters `{creatorEmail: jwt.email}` on owner routes |
| `user` | `bookings` | `userEmail` = `user.email` | 1 : N | App filter `{userEmail: jwt.email}` |
| `user` | `favorites` | `userId` = `user._id` (string) | 1 : N | App filter `{userId: jwt.sub}` + delete filter |
| `equipments` | `bookings` | `equipmentId` = `equipments._id` | 1 : N | App lookups; quantity guarded by webhook transaction |
| `equipments` | `favorites` | `equipmentId` = `equipments._id` | 1 : N | Unique index `{equipmentId, userId}` |
| `bookings` | `payments` | `bookingId` = `bookings._id` | 1 : 0..1 | Webhook transaction upserts on `stripeSessionId` |

## Indexes (verified against a live database)

| Collection | Index | Notes |
|---|---|---|
| `equipments` | `{status: 1, createdAt: -1}` | Public catalog |
| `equipments` | `{creatorEmail: 1, createdAt: -1}` | Owner listings |
| `user` | `{email: 1}` **unique** | Login identity |
| `bookings` | `{userEmail: 1, createdAt: -1}` | Customer rentals |
| `bookings` | `{equipmentId: 1, createdAt: -1}` | Owner/admin rentals |
| `favorites` | `{userId: 1, createdAt: -1}` | Favorites list |
| `favorites` | `{equipmentId: 1, userId: 1}` **unique** | One favorite per user per equipment |
| `payments` | `{_id: 1}` | Default only |
