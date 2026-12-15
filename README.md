# Food + Grocery Delivery Platform

A planned multi-client platform for restaurant food ordering and grocery
delivery from one platform-owned store. It will support customers, restaurant
owners, delivery partners, and administrators through web, mobile, and backend
applications.

> **Project status:** The initial backend scaffold is in place. No customer,
> restaurant, grocery, delivery, payment, or administrative business logic has
> been implemented.

## Planned capabilities

- Customer food discovery, ordering, and order tracking.
- Grocery ordering from the platform's single grocery store.
- Restaurant owner registration, admin approval, and restaurant-scoped
  management of menus, orders, and sales.
- Delivery partner registration, admin approval, and assigned-delivery
  management.
- Admin tools for platform operations, approvals, complaints, and manually
  reviewed grocery refund requests.
- COD and online payments, with backend verification of online payment
  notifications.
- Delivery status updates and appropriately authorized location tracking.

Business policies such as pricing, commissions, cancellations, refund
eligibility, dispatch, inventory reservation, and location retention remain to
be defined before the related features are implemented.

## Technology stack

| Area | Planned technology |
| --- | --- |
| Customer website | Next.js, React |
| Mobile app | React Native, Expo |
| Admin panel | Next.js, React |
| Backend API | Java 21, Spring Boot, REST |
| Authentication and authorization | Spring Security, JWT, RBAC |
| Database and ORM | PostgreSQL, Spring Data JPA, Hibernate |
| Backend build | Maven |
| Online payments | Razorpay |
| Maps and location | Google Maps API |
| Image storage | Cloudinary |
| Version control | Git, GitHub |

External services and dependencies must not be added, and paid usage must not
be started, without the project owner's permission.

## Proposed monorepo layout

```text
food-grocery-platform/
├── apps/
│   ├── website/       # Customer website (Next.js / React)
│   ├── mobile/        # Customer app (React Native / Expo)
│   ├── admin/         # Admin panel (Next.js / React)
│   └── backend/       # REST API (Java 21 / Spring Boot / Maven)
├── packages/
│   └── shared/        # Shared assets only where there is a clear need
├── AGENTS.md          # Project-wide requirements and development rules
├── CLAUDE.md          # Claude instruction to follow AGENTS.md
├── README.md
└── .gitignore
```

The backend directory contains an initial application scaffold. The website,
mobile app, admin panel, and shared package remain planned; no business logic
has been implemented.

## Architecture and security principles

- The backend is authoritative for identity, permissions, ownership, pricing,
  order state, payment state, inventory, and delivery assignment.
- Enforce role permissions and restaurant-wise data isolation on every
  protected backend operation; never rely on frontend-only checks or
  client-supplied tenant identifiers.
- Keep the grocery catalog and orders scoped to the single platform-owned
  grocery store.
- Verify online payment notifications server-side against provider signatures
  and server-side records; safely handle duplicate notifications.
- Keep secrets out of source control and logs. Apply least privilege to
  personal and location data.
- Use explicit API DTOs, input validation, safe errors, reproducible schema
  migrations, and focused security and integration tests.

See [`AGENTS.md`](./AGENTS.md) for the full requirements, standards, security
rules, and development workflow.

## Development status and workflow

The backend scaffold is in [`apps/backend/`](./apps/backend/README.md). Maven
dependencies have not been installed or resolved. Add remaining applications
incrementally with their own setup instructions, tests, and documented
configuration. Do not put real API keys, database credentials, passwords, or
other secrets in tracked files.

The workspace is initialized as a local Git repository on `main`. No commit or
GitHub remote has been created or configured yet.
