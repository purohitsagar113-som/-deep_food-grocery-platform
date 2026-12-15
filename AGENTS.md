# Food + Grocery Delivery Platform — Project Instructions

## Project purpose

Build a production-minded platform for customer food ordering, grocery ordering
from one platform-owned grocery store, restaurant management, delivery
operations, and platform administration. Treat this file as the baseline for
all future work in this repository.

## Product requirements

- Customers can discover restaurants, browse menus, place food orders, and
  follow order and delivery progress.
- Customers can order groceries from the platform's single grocery store.
- Grocery complaints can be submitted and reviewed by an administrator; refunds
  are manually reviewed rather than automatically granted.
- Restaurant owners can register and, after admin approval, manage only their
  own restaurant's menu, orders, and sales.
- Delivery partners can register and, after admin approval, view and update
  deliveries assigned to them.
- Administrators can review registrations, manage platform operations, and
  review grocery complaints and refund requests.
- Support cash on delivery (COD) and online payments. Online payment
  confirmation must be verified by the backend, not trusted from the client.
- Provide role-appropriate order status updates and delivery tracking. Location
  sharing must be appropriately authorized and limited to its operational
  purpose.

Treat these as product goals, not authorization to invent unresolved business
policies. Ask for clarification before implementing material choices such as
commission and pricing rules, cancellation/refund policy, delivery assignment
and dispatch, inventory reservation, retention periods, or location-sharing
behavior.

## Technology stack

- Customer website and admin panel: Next.js and React.
- Mobile application: React Native and Expo.
- Backend: Java 21, Spring Boot, and REST APIs.
- Authentication and authorization: Spring Security, JWT, and role-based access
  control (RBAC).
- Persistence: PostgreSQL with Spring Data JPA and Hibernate.
- Backend build: Maven.
- Online payments: Razorpay.
- Maps and location: Google Maps API.
- Image storage: Cloudinary.
- Version control and collaboration: Git and GitHub.

Do not add dependencies, provision external services, or incur paid usage
without the user's permission. Confirm supported versions and compatibility
when implementing modules; do not silently change the agreed stack.

## Proposed architecture and boundaries

The planned repository layout is:

```text
food-grocery-platform/
├── apps/
│   ├── website/       # Customer Next.js application
│   ├── mobile/        # Customer React Native / Expo application
│   ├── admin/         # Admin Next.js application
│   └── backend/       # Java 21 / Spring Boot REST API
├── packages/
│   └── shared/        # Deliberately selected, platform-neutral shared assets
├── AGENTS.md
├── CLAUDE.md
├── README.md
└── .gitignore
```

This is a proposal, not a requirement to create all directories immediately.
Keep deployable applications independently buildable. Share only code that is
genuinely reusable and compatible across consumers; do not couple the backend
to JavaScript packages or introduce a shared package before there is a concrete
need.

Keep the backend as the authority for identity, access control, business rules,
prices, inventory, order state, payment status, and audit-relevant actions.
Organize backend code by clear domain boundaries as it grows (for example,
identity, restaurants, catalog, groceries, orders, payments, delivery, and
administration). Use explicit API request/response DTOs rather than exposing
persistence entities. Keep UI responsibilities and API clients organized
within their respective applications.

Use REST contracts that are explicit, validated, versionable where appropriate,
and consistent across clients. Model important state transitions explicitly;
reject invalid transitions on the server. Keep database schema changes
reviewable and reproducible with a migration approach selected before the first
schema is introduced.

## Security and privacy requirements

- Enforce least privilege on the server for every protected operation. A
  frontend route guard or hidden UI control is never an authorization boundary.
- Authenticate with Spring Security and JWT. Validate token signature,
  issuer/audience as configured, expiry, and intended use. Keep signing keys
  and token secrets out of source control; define rotation and storage choices
  before production.
- Apply RBAC to customer, restaurant owner, delivery partner, and administrator
  operations. Define permissions deliberately; do not grant broad admin-like
  access as a shortcut.
- Enforce restaurant-wise isolation in backend queries and service methods.
  Derive the permitted restaurant scope from the authenticated identity and
  verified server-side relationships, not a client-supplied restaurant ID.
  Test attempts to read or mutate another restaurant's records.
- Keep grocery catalog, inventory, and orders scoped to the one platform-owned
  store. Do not treat grocery operations as belonging to an arbitrary
  restaurant.
- Validate and normalize all untrusted input at API boundaries. Use parameter
  binding and safe ORM/query patterns; do not construct SQL from user input.
  Return safe error responses without stack traces or sensitive internals.
- Never trust client-supplied prices, totals, roles, ownership, payment status,
  delivery assignment, or order state. Recompute or verify authoritative
  values on the backend.
- Verify Razorpay payment notifications using the provider's documented
  cryptographic verification and server-side order/payment records. Handle
  retries and duplicate notifications safely (idempotently); do not mark an
  order paid based only on a client redirect or callback.
- Keep credentials, API keys, signing keys, database passwords, and personal
  data out of source files, commits, logs, screenshots, and error messages.
  Use the approved secret-management mechanism for each environment. Commit
  only clearly non-secret examples when needed.
- Restrict access to personal information and precise location data to the
  minimum required role, purpose, and duration. Do not expose one customer's
  order or location to another customer.
- Use HTTPS in deployed environments and secure cookie/storage practices
  appropriate to each client. Review CORS, CSRF, rate limits, session/token
  lifecycle, and security headers when configuring the API and web clients.
- Protect image uploads by validating file type and size, controlling upload
  authorization, and avoiding public exposure of sensitive content.
- Record security-relevant administrative and financial actions in an
  appropriately protected audit trail without logging secrets or unnecessary
  personal data.
- Add authorization, tenant-isolation, payment-verification, and input
  validation tests alongside the features they protect. Security-sensitive
  behavior must fail closed.

## Coding standards

- Prefer small, focused, readable changes that follow the conventions and
  formatting already established in the relevant application.
- Use clear names, explicit types, and simple control flow. Avoid unnecessary
  abstractions, duplicated business rules, hidden side effects, and broad
  exception handling.
- Keep API, domain/business, persistence, and presentation concerns separated.
  Do not put business authorization rules only in UI code.
- Handle expected failures explicitly and return consistent, safe API errors.
  Do not silently swallow exceptions or report success after a failed operation.
- Make database writes transactional where required for consistency. Consider
  concurrent updates, duplicate requests, and retry behavior for orders,
  inventory, and payments.
- Avoid logging credentials, tokens, payment secrets, full payment details, or
  unnecessary personal data.
- Document non-obvious decisions and externally visible API behavior. Keep
  documentation current when requirements, setup, or workflows change.
- Do not add application modules, business logic, dependencies, paid services,
  or generated scaffolding as part of repository setup alone.

## Quality and testing

- Add focused tests for new behavior and regressions. Cover validation,
  authorization, role boundaries, restaurant isolation, important state
  transitions, and payment notification verification where relevant.
- Use unit tests for isolated logic and integration tests for persistence,
  security filters, and API behavior where appropriate.
- Run the narrowest relevant test and static-check commands after a change;
  run broader builds when integration risk warrants it. Report commands that
  could not be run and the reason.
- Do not claim a change is verified unless the relevant check has completed.
- Keep test data synthetic; never use production customer, payment, or
  credential data.

## Development workflow

1. Read this file and the relevant application documentation before changing
   code. Check the existing working tree and preserve unrelated user changes.
2. Confirm requirements that materially affect security, financial behavior,
   data ownership, or architecture before implementing them.
3. Make the smallest complete change, update directly related documentation,
   and add focused tests.
4. Review the final diff for accidental files, secrets, generated output, and
   unrelated edits.
5. Run relevant checks and report what changed, what passed or failed, and any
   manual steps or unresolved decisions.
6. Do not initialize Git, overwrite existing files, install packages, create
   paid-service accounts, or deploy without explicit user authorization.

## Current project status

The repository has project documentation and an initial backend scaffold under
`apps/backend/`. The backend exposes only a minimal health route, denies other
requests by default, and does not yet implement JWT authentication, RBAC,
domain models, or business logic. The website, mobile app, admin panel, and
shared package remain planned. Do not represent scaffolded capabilities as
implemented features.
