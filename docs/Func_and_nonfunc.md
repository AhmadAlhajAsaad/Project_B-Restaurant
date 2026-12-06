# Restaurant Website — Functional & Non-Functional Requirements

## Table of Contents
- [Functional Requirements](#functional-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [Technology Stack](#technology-stack)
- [Implementation Status](#implementation-status)

**Status legend:** ✅ Implemented · 🔶 Partially implemented · ⏳ Planned · ⚠️ To be tested · ➖ Not applicable

Phase numbers refer to the [project plan](Project_Plan.md).

---

## Functional Requirements

### 1. User-Facing Functionality

#### FR-1.1 Restaurant Information Display
- **Description**: The system must display general restaurant information
- **Details**: Opening hours, location, and contact details must be easily accessible
- **Priority**: High
- **Status**: ✅ Implemented (Home page)
- **Known issue**: The Home page shows 11:00–21:00 (Sunday from 12:00), but the API accepts reservations from 08:00 to 23:00 (see FR-1.3)

#### FR-1.2 Menu Display
- **Description**: Users must be able to view the restaurant menu
- **Details**: Display dish name, description, price, and category with filtering options
- **Priority**: High
- **Status**: ✅ Implemented (Menu page with category filtering)

#### FR-1.3 Reservation System
- **Description**: The system must allow users to make reservations
- **Required Fields**:
  - Customer Name
  - Email Address
  - Phone Number
  - Reservation Date
  - Reservation Time
  - Number of Guests
  - Special Requests (optional)
- **Business Rule**: Reservations are only accepted within opening hours, set in `appsettings.json` (`RestaurantHours`, currently 08:00–23:00)
- **Priority**: High
- **Status**: ✅ Implemented (Reservations page with form validation; opening hours checked by the API)

#### FR-1.4 Reservation Confirmation
- **Description**: Users must receive immediate feedback after submitting a reservation
- **Details**: Display success or error messages clearly
- **Priority**: High
- **Status**: 🔶 Partially implemented
  - Success message: ✅
  - When the API rejects a reservation (for example outside opening hours), the page shows a general "make sure the backend is running" message instead of the reason

#### FR-1.5 Online Ordering
- **Description**: Users can place food orders for delivery
- **Features**:
  - Add items to cart
  - Adjust quantities
  - Enter delivery information
  - View order total
- **Priority**: Medium
- **Status**: ✅ Implemented (Order Online page)

#### FR-1.6 Order History & Retrieval
- **Description**: After placing an order, users must be able to view all past orders, including each order's owner information and the date it was placed.
- **Features**:
  - Orders are saved in the database and retrievable for future reference
  - A link in the navigation bar opens the order history
  - The page lists all orders with their owners, contact details, dates, totals, statuses and items
- **Priority**: High
- **Status**: ✅ Implemented (Order History page, `/orders`)
- **Note**: The page is visible to anyone. It will move behind the admin login (FR-4.1)

#### FR-1.7 Reservation Overview
- **Description**: All reservations can be viewed in one overview
- **Details**: Shows customer, contact details, date, time, number of guests, special requests and status
- **Priority**: Medium
- **Status**: ✅ Implemented (All Reservations page, `/all-reservations`)
- **Note**: The page is visible to anyone. It will move behind the admin login (FR-4.1)

---

### 2. Backend API Functionality

#### FR-2.1 Menu Items API
- **Endpoints**:
  - `GET /api/MenuItems` - Retrieve all menu items
  - `GET /api/MenuItems/{id}` - Retrieve specific menu item
  - `GET /api/MenuItems/category/{category}` - Retrieve items by category
  - `POST /api/MenuItems` - Create new menu item
  - `PUT /api/MenuItems/{id}` - Update menu item
  - `DELETE /api/MenuItems/{id}` - Delete menu item
- **Priority**: High
- **Status**: ✅ Implemented

#### FR-2.2 Reservations API
- **Endpoints**:
  - `GET /api/Reservations` - Retrieve all reservations
  - `GET /api/Reservations/{id}` - Retrieve specific reservation
  - `POST /api/Reservations` - Create new reservation (only within opening hours)
  - `PUT /api/Reservations/{id}` - Update reservation
  - `PATCH /api/Reservations/{id}/status` - Update reservation status (for example to `Cancelled`)
  - `DELETE /api/Reservations/{id}` - Delete reservation
- **Priority**: High
- **Status**: ✅ Implemented

#### FR-2.3 Orders API
- **Endpoints**:
  - `GET /api/Orders` - Retrieve all orders
  - `GET /api/Orders/{id}` - Retrieve specific order
  - `POST /api/Orders` - Create new order
  - `PUT /api/Orders/{id}` - Update order
  - `PATCH /api/Orders/{id}/status` - Update order status (for example to `Cancelled`)
  - `DELETE /api/Orders/{id}` - Delete order and its items
- **Priority**: High
- **Status**: ✅ Implemented

#### FR-2.4 Data Validation
- **Description**: All API endpoints must validate incoming data
- **Details**: Return appropriate HTTP status codes and error messages
- **Priority**: High
- **Status**: 🔶 Partially implemented
  - ✅ Missing required fields are rejected with `400 Bad Request` (automatic through `[ApiController]`)
  - ✅ Reservations outside opening hours are rejected with `400 Bad Request` and a message
  - ⏳ Not checked yet: email format, negative prices, number of guests, reservation dates in the past, status values (any text is accepted)
  - ⏳ The order total is stored as sent by the browser instead of being calculated from menu prices

---

### 3. Database Functionality

#### FR-3.1 Menu Items Storage
- **Table**: MenuItems
- **Fields**:
  - `Id` (Primary Key)
  - `Name` (Required)
  - `Description` (Required)
  - `Price` (Decimal, Required)
  - `Category` (Required)
  - `ImageUrl` (Optional)
  - `IsAvailable` (Boolean)
  - `CreatedAt` (DateTime)
- **Priority**: High
- **Status**: ✅ Implemented

#### FR-3.2 Reservations Storage
- **Table**: Reservations
- **Fields**:
  - `Id` (Primary Key)
  - `CustomerName` (Required)
  - `CustomerEmail` (Required)
  - `CustomerPhone` (Required)
  - `ReservationDate` (DateTime, Required)
  - `ReservationTime` (TimeSpan, Required)
  - `NumberOfGuests` (Integer, Required)
  - `SpecialRequests` (Optional)
  - `Status` (Pending/Confirmed/Cancelled)
  - `CreatedAt` (DateTime)
- **Priority**: High
- **Status**: ✅ Implemented

#### FR-3.3 Orders Storage
- **Tables**: Orders, OrderItems
- **Orders Fields**:
  - `Id` (Primary Key)
  - `CustomerName` (Required)
  - `CustomerEmail` (Required)
  - `CustomerPhone` (Required)
  - `DeliveryAddress` (Required)
  - `TotalAmount` (Decimal)
  - `Status` (New/Preparing/Ready/Delivered/Cancelled)
  - `CreatedAt` (DateTime)
- **OrderItems Fields**:
  - `Id` (Primary Key)
  - `OrderId` (Foreign Key)
  - `MenuItemId` (Integer)
  - `MenuItemName` (String)
  - `Price` (Decimal)
  - `Quantity` (Integer)
- **Priority**: High
- **Status**: ✅ Implemented

#### FR-3.4 Data Integrity
- **Description**: Database must enforce data constraints
- **Rules**:
  - Prevent negative prices
  - Validate email formats
  - Ensure required fields are not null
- **Priority**: High
- **Status**: 🔶 Partially implemented
  - ✅ Required fields are `NOT NULL` in the database and checked by the API
  - ⏳ Negative prices and email formats are not checked yet (see FR-2.4)

---

### 4. Admin Functionality

#### FR-4.1 Admin Login
- **Description**: Administrators log in before they can manage data or see customer details
- **Details**: The Order History and All Reservations pages, and the API endpoints that change data, require an admin login. Placing reservations and orders stays public.
- **Priority**: High
- **Status**: ⏳ Planned (Phase 4)

#### FR-4.2 Menu Management
- **Description**: Administrators can add, edit and remove menu items and mark them as unavailable
- **Details**: The API endpoints exist (FR-2.1); an admin page is still needed
- **Priority**: High
- **Status**: ⏳ Planned (Phase 4)

#### FR-4.3 Reservation and Order Management
- **Description**: Administrators can confirm or cancel reservations and update order statuses
- **Details**: The status endpoints exist (FR-2.2, FR-2.3); the admin interface is still needed
- **Priority**: High
- **Status**: ⏳ Planned (Phase 4)

---

## Non-Functional Requirements

### 1. Performance

#### NFR-1.1 Page Load Time
- **Requirement**: Main pages (Home, Menu) must load within 2 seconds
- **Target**: < 2 seconds on normal internet connection
- **Priority**: High
- **Status**: ⚠️ To be tested

#### NFR-1.2 API Response Time
- **Requirement**: API requests must respond within 500ms
- **Target**: < 500ms under normal load
- **Priority**: High
- **Status**: ⚠️ To be tested

#### NFR-1.3 Concurrent Users
- **Requirement**: Support at least 100 simultaneous users
- **Target**: No performance degradation with 100 concurrent users
- **Priority**: Medium
- **Status**: ⚠️ To be tested

---

### 2. Security

#### NFR-2.1 Authentication
- **Requirement**: Admin pages require authentication
- **Details**: No access without valid login credentials
- **Priority**: High
- **Status**: ⏳ Planned (Phase 4). At the moment no page or endpoint requires a login.

#### NFR-2.2 Password Security
- **Requirement**: Passwords must be encrypted
- **Details**: Never store passwords in plain text; store them hashed
- **Priority**: High
- **Status**: ⏳ Planned (Phase 4)

#### NFR-2.3 Input Validation
- **Requirement**: Prevent SQL injection and XSS attacks
- **Details**: Validate and sanitize all user input
- **Priority**: Critical
- **Status**: ✅ Implemented
  - SQL injection: Entity Framework Core uses parameterized queries
  - XSS: React escapes displayed text by default

#### NFR-2.4 CORS Configuration
- **Requirement**: Restrict API access to approved domains
- **Details**: CORS rules must specify allowed origins
- **Priority**: High
- **Status**: ✅ Implemented (localhost for development)

---

### 3. Usability

#### NFR-3.1 Responsive Design
- **Requirement**: Mobile-friendly on all screen sizes
- **Details**: Responsive layout using CSS Grid/Flexbox
- **Priority**: High
- **Status**: 🔶 Partially implemented
  - Grid layouts wrap to fit the screen width
  - Only the Home page has a mobile breakpoint
  - ⚠️ Not yet tested on phones

#### NFR-3.2 Navigation
- **Requirement**: Clear and simple navigation
- **Details**: Consistent layout and typography throughout
- **Priority**: High
- **Status**: ✅ Implemented

#### NFR-3.3 Error Messages
- **Requirement**: Meaningful error messages for invalid input
- **Details**: User-friendly feedback for all form validations
- **Priority**: High
- **Status**: 🔶 Partially implemented
  - The browser shows messages for invalid form fields
  - Errors returned by the API are not shown; the pages show a general message instead (see FR-1.4)

---

### 4. Reliability

#### NFR-4.1 Error Handling
- **Requirement**: System continues functioning with invalid user input
- **Details**: Graceful error handling without crashes
- **Priority**: High
- **Status**: ✅ Implemented

#### NFR-4.2 Peak Load Performance
- **Requirement**: Remain usable during peak hours
- **Details**: Handle dinner time traffic efficiently
- **Priority**: Medium
- **Status**: ⚠️ To be tested

#### NFR-4.3 Database Reconnection
- **Requirement**: Auto-reconnect if database connection is lost
- **Details**: Implement connection retry logic
- **Priority**: Medium
- **Status**: ➖ Not applicable with SQLite, which is a local file without a network connection. Needed if the project switches to SQL Server (`EnableRetryOnFailure` in Entity Framework Core).

---

### 5. Scalability

#### NFR-5.1 Cloud Deployment
- **Requirement**: Architecture supports cloud hosting
- **Details**: Stateless design, externalized configuration
- **Priority**: Medium
- **Status**: 🔶 Partially implemented
  - ✅ The API is stateless and reads its settings from `appsettings.json`
  - ⏳ CORS origins and the frontend's API address are hard-coded to localhost
  - ⏳ SQLite suits a single server only; see Phase 6 of the project plan

#### NFR-5.2 Feature Extension
- **Requirement**: Easy to add new features
- **Examples**: Online payments, loyalty program, mobile app
- **Priority**: Medium
- **Status**: ✅ Implemented (modular architecture)

#### NFR-5.3 Database Scalability
- **Requirement**: Database design supports future growth
- **Details**: Normalized schema, extensible without breaking changes
- **Priority**: Medium
- **Status**: ✅ Implemented

---

### 6. Maintainability

#### NFR-6.1 Backend Architecture
- **Requirement**: Follow clean architecture principles
- **Details**: Separation of controllers, services, and models
- **Priority**: High
- **Status**: 🔶 Partially implemented
  - Controllers: API endpoints
  - Models: Data entities
  - Data: DbContext
  - Services: not yet; the controllers use the DbContext directly

#### NFR-6.2 Frontend Best Practices
- **Requirement**: Follow React and TypeScript best practices
- **Details**: Component reusability, proper typing, state management
- **Priority**: High
- **Status**: 🔶 Partially implemented
  - TypeScript interfaces for all API data
  - Service layer for API calls
  - No shared components yet; each page is self-contained

#### NFR-6.3 Code Quality
- **Requirement**: Readable, commented, well-structured code
- **Details**: Consistent naming conventions, clear documentation
- **Priority**: High
- **Status**: ✅ Implemented

---

### 7. Compatibility

#### NFR-7.1 Browser Support
- **Requirement**: Function in all major browsers
- **Supported Browsers**:
  - Chrome (latest)
  - Firefox (latest)
  - Safari (latest)
  - Edge (latest)
- **Priority**: High
- **Status**: ⚠️ To be tested

#### NFR-7.2 Backend Compatibility
- **Requirement**: Run on .NET 8 or newer
- **Current**: .NET 8
- **Priority**: High
- **Status**: ✅ Implemented

#### NFR-7.3 Frontend Compatibility
- **Requirement**: Modern React and TypeScript versions
- **Current**: React 18, TypeScript 4.9
- **Priority**: High
- **Status**: ✅ Implemented

---

## Technology Stack

### Backend
- **Framework**: ASP.NET Core 8.0
- **Language**: C# 12
- **ORM**: Entity Framework Core 8.0
- **Database**: SQLite (switching to SQL Server is described in [DATABASE.md](DATABASE.md#switching-to-sql-server))
- **API Style**: RESTful

### Frontend
- **Library**: React 18.2
- **Language**: TypeScript 4.9
- **Routing**: React Router 6
- **HTTP Client**: Axios 1.6
- **Styling**: CSS3 (custom)

### Development Tools
- **.NET SDK**: 8.0
- **Node.js**: 16+
- **Package Manager**: npm
- **Version Control**: Git and GitHub
- **CI**: GitHub Actions (backend build)

---

## Implementation Status

The [project plan](Project_Plan.md) has the full status per phase, next steps and risks.

### ✅ Completed
1. Backend REST API with all CRUD operations for menu items, reservations and orders
2. Database schema with migrations and sample menu items
3. Frontend React application with routing
4. Restaurant information on the Home page
5. Menu display with category filtering
6. Reservation system with form validation and an opening-hours check
7. Online ordering with shopping cart
8. Order history and reservation overview pages
9. API service layer and TypeScript type definitions
10. CORS configuration
11. GitHub Actions build for the backend
12. Documentation (README, requirements, architecture, database, project plan)

### 🔶 Partially Completed
1. Server-side validation (FR-2.4, FR-3.4)
2. Error messages from the API in the frontend (FR-1.4, NFR-3.3)
3. Responsive design (NFR-3.1)

### ⏳ Planned
1. Admin login and protected pages and endpoints (Phase 4)
2. Admin pages for the menu, reservations and orders (Phase 4)
3. Unit and integration tests (Phase 5)
4. Performance testing and optimization (Phase 5)
5. Deployment (Phase 6, optional)
6. Later: customer accounts, payments, email notifications, order tracking, reviews and ratings, image upload for menu items

### ⚠️ To Be Tested
1. Cross-browser compatibility
2. Performance under load
3. Mobile device testing
4. Security testing
5. Accessibility compliance (WCAG)

---

## Quality Metrics

| Category | Target | Current Status |
|----------|--------|----------------|
| Code Coverage | > 80% | ⏳ No tests yet |
| API Response Time | < 500ms | ⚠️ To be measured |
| Page Load Time | < 2s | ⚠️ To be measured |
| Browser Support | 4 major browsers | ⚠️ To be tested |
| Mobile Responsive | 100% | ⚠️ To be tested |
| Documentation | Complete | ✅ Updated 4 December 2026 |

---

**Document Version**: 1.1
**Last Updated**: 4 December 2026
**Status**: Phases 1–3 complete; see the [project plan](Project_Plan.md)
