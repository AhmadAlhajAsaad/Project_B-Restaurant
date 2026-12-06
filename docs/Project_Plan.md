# Project Plan — Restaurant Website

**Last updated:** 4 December 2026
**Status:** Phases 1–3 done · Phase 5 started · Phase 4 (admin) is the main open work

## Project Goal

Build a full-stack restaurant website where guests can view the menu, book a table and order food online, and where administrators can manage the menu, reservations and orders.

| Part | Technology |
|---|---|
| Backend | ASP.NET Core Web API (C#, .NET 8) |
| Frontend | React 18 + TypeScript |
| Database | SQLite via Entity Framework Core |

> The original plan used SQL Server. The project switched to SQLite so it runs without installing a database server. SQL Server is still an option for production (see Phase 6).

### Scope

**In scope:** restaurant information, menu with categories, table reservations, online ordering, order history, and an admin area to manage the menu, reservations and orders.

**Out of scope for now:** online payments, customer accounts and email notifications — see [Future Enhancements](#future-enhancements).

---

## Status Overview

| Phase | Planned | Status | Work done (from Git history) |
|---|---|---|---|
| 1. Requirements & Planning | 1 week | ✅ Done | Dec 2025 – Jan 2026 |
| 2. Backend Development | 2 weeks | ✅ Done, validation incomplete | Dec 2025 – Jan 2026 |
| 3. Frontend Development | 2 weeks | ✅ Done | Dec 2025 – Apr 2026 |
| 4. Admin Functionality | 1 week | ⏳ Not started | — |
| 5. Testing & Refinement | 1 week | 🔶 Started (CI build, documentation) | Apr 2026 – |
| 6. Deployment (optional) | 1 week | ⏳ Not started | — |

Phases 2 and 3 grew beyond the original plan: online ordering, order history and an overview of all reservations were added.

---

## Phase 1: Requirements & Planning — ✅ Done

**Planned duration:** 1 week

### Tasks
- [x] Define functional and non-functional requirements
- [x] Identify system components and design the architecture
- [x] Create the initial database design (tables and relationships)
- [x] Write the project plan

### Deliverables
- Requirements: [Func_and_nonfunc.md](Func_and_nonfunc.md)
- Architecture: [System_Architecture_Diagram.md](System_Architecture_Diagram.md)
- Database design: [DATABASE.md](DATABASE.md)
- Project plan: this document

---

## Phase 2: Backend Development — ✅ Done, validation incomplete

**Planned duration:** 2 weeks

### Tasks
- [x] Create the ASP.NET Core Web API project (.NET 8)
- [x] Set up Entity Framework Core with SQLite (`RestaurantDB.db`)
- [x] Create the models: `MenuItem`, `Reservation`, `Order`, `OrderItem`
- [x] Create the initial migration, with 5 seeded menu items
- [x] Build REST API endpoints for menu items, reservations and orders: create, read, update, delete, plus status updates for reservations and orders
- [x] Enable CORS for the React app (`localhost:3000` and `localhost:5173`)
- [x] Add Swagger for testing the API (development only)
- [x] Reject requests with missing required fields (automatic through `[ApiController]`)
- [x] Only accept reservations within opening hours (08:00–23:00, set in `appsettings.json`)
- [ ] Complete server-side validation. Still missing:
  - email format for reservations and orders
  - price must not be negative; number of guests must be within a sensible range
  - reservation date must not be in the past (the form checks this, the API does not)
  - status must be one of the allowed values (the API currently accepts any text)
  - order total must be calculated from menu prices (the API currently stores the total the browser sends)

### Deliverables
- Working REST API for menu items, reservations and orders
- SQLite database created from migrations
- API endpoints testable in Swagger (`/swagger`)

---

## Phase 3: Frontend Development — ✅ Done

**Planned duration:** 2 weeks

### Tasks
- [x] Create the React + TypeScript project
- [x] Set up routing (React Router) and an API service layer (Axios)
- [x] Build the planned pages:
  - Home — with opening hours, location and contact details
  - Menu — with a category filter
  - Reservations — booking form
- [x] Build pages added beyond the plan:
  - Order Online — shopping cart and checkout
  - Order History — all orders in a table
  - All Reservations — overview of all bookings
- [x] Add client-side validation: required fields, email and phone input types, no past dates
- [x] Show loading states and error messages when the API cannot be reached

### Deliverables
- Working frontend connected to the API
- Grid layouts that adapt to screen width (testing on phones is part of Phase 5)

---

## Phase 4: Admin Functionality — ⏳ Not started

**Planned duration:** 1 week · **Priority:** highest of the open phases

**Why this comes next:** the Order History and All Reservations pages are public, so anyone can see every customer's name, email address and phone number, and the delivery address of every order. The API endpoints that change or delete menu items, orders and reservations are also open to anyone.

### Tasks
- [ ] Add an admin login with hashed passwords (requirements NFR-2.1 and NFR-2.2)
- [ ] Protect the admin API endpoints with `[Authorize]`: creating, editing and deleting menu items, and listing, updating and deleting reservations and orders. Placing a reservation or an order stays public.
- [ ] Put the Order History and All Reservations pages behind the admin login
- [ ] Create an admin dashboard as the starting page for admins
- [ ] Build a menu management page (the API and `menuService.ts` already support create, update and delete)
- [ ] Add status controls for reservations (Pending → Confirmed / Cancelled) and orders (New → Preparing → Ready → Delivered / Cancelled). The API endpoints exist; the frontend does not use them yet.

### Deliverables
- Admin area that requires a login
- Menu management page
- Reservation and order management with status updates

---

## Phase 5: Testing & Refinement — 🔶 Started

**Planned duration:** 1 week

### Tasks
- [x] Build the backend with GitHub Actions on every push and pull request to `master`
- [x] Bring the documentation in line with the code (4 December 2026): the README files, requirements, architecture and database documents now describe SQLite, the `Orders` and `OrderItems` tables and the current status. `SQL_SERVER_OPTIONS.md` was replaced by a section in [DATABASE.md](DATABASE.md#switching-to-sql-server).
- [ ] Add backend tests (xUnit), starting with the business rules: opening hours, order totals and validation. The CI workflow already runs `dotnet test`, but there are no test projects yet, so that step checks nothing.
- [ ] Add frontend tests (React Testing Library is already installed) and run them in CI
- [ ] Finish the server-side validation listed under Phase 2
- [ ] Use the same opening hours everywhere: the Home page says 11:00–21:00 (Sunday from 12:00), but the API accepts reservations from 08:00 to 23:00
- [ ] Show the API's reason in the reservation form when a reservation is rejected, for example outside opening hours (the form now says "make sure the backend is running")
- [ ] Measure the performance targets: pages load in under 2 seconds and the API responds in under 500 ms (NFR-1.1, NFR-1.2)
- [ ] Test in Chrome, Firefox, Safari and Edge, and on a phone (NFR-7.1, NFR-3.1)
- [ ] Stop tracking `RestaurantDB.db` in Git: add `*.db` to `.gitignore` and create the database from the migrations

### Deliverables
- Automated backend and frontend tests that run in CI
- No known high-priority bugs
- Recorded results of the performance and browser tests
- Documentation kept in line with the code

---

## Phase 6: Deployment (Optional) — ⏳ Not started

**Planned duration:** 1 week
**Precondition:** Phase 4 is finished, so customer data is not publicly visible.

### Tasks
- [ ] Choose hosting for the API and the frontend
- [ ] Choose the production database: SQLite (simple, single server) or SQL Server (more robust under load)
- [ ] Move configuration to environment variables: connection string, opening hours, allowed origins
- [ ] Restrict CORS to the production domain
- [ ] Deploy the backend and frontend over HTTPS
- [ ] Run a final end-to-end test on the live site

### Deliverables
- Live website
- Short deployment guide in the README

---

## Next Steps

In priority order:

1. **Admin login and protected pages and endpoints** (Phase 4) — closes the privacy gap.
2. **Admin management pages** for the menu, reservations and orders (Phase 4).
3. **Server-side validation**, including calculating order totals on the server (Phase 2).
4. **Opening hours and error messages**: one set of opening hours for the Home page and the API, and show the API's reason when a reservation is rejected (Phase 5).
5. **Automated tests**, so the CI pipeline actually tests something (Phase 5).
6. **Deployment**, if there is time (Phase 6).

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Customer details (names, emails, phone numbers, addresses) are visible to anyone | Privacy breach (GDPR) once the site is online | Admin login in Phase 4, before any deployment |
| API endpoints that change data have no authentication | Anyone can change or delete menu items, orders and reservations | `[Authorize]` on admin endpoints (Phase 4) |
| Order totals come from the browser | An order can be placed with a wrong price | Calculate totals on the server from menu prices |
| No automated tests | Changes can break features without anyone noticing | Tests for the business rules, run in CI (Phase 5) |
| Database file is committed to Git | Merge conflicts on a binary file; test data stays in the repository history | Ignore `*.db` and build the database from migrations |
| Opening hours differ between the Home page and the API | Guests can book at times the Home page says the restaurant is closed | One source for opening hours (Phase 5) |

## Definition of Done

A task is done when:

- it works end to end (page → API → database);
- the API validates its input and returns clear error messages;
- tests cover its business rules and pass in CI;
- the related documentation is updated;
- it is merged into `master` through a pull request.

## Tools & Technologies

| Area | Choice |
|---|---|
| Backend | ASP.NET Core Web API, C#, .NET 8 |
| ORM and database | Entity Framework Core 8, SQLite |
| API documentation | Swagger (Swashbuckle) |
| Frontend | React 18, TypeScript 4.9, React Router 6, Axios |
| Continuous integration | GitHub Actions (.NET build) |
| Version control | Git and GitHub (feature branches and pull requests) |
| IDE | Visual Studio / VS Code |

## Related Documents

- [README](../README.md) — setup and running the project
- [Functional & non-functional requirements](Func_and_nonfunc.md)
- [System architecture](System_Architecture_Diagram.md)
- [Database](DATABASE.md)

## Future Enhancements

- Online payments
- Customer accounts, so customers see only their own orders and reservations
- Email confirmation for reservations and orders
- Separate roles for staff and administrators
- Multi-language support
- Analytics dashboard (popular dishes, busy times)
