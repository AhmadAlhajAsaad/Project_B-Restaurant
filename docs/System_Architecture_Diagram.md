# System Architecture — Restaurant Website

## Overview

The restaurant website uses a **client–server architecture** with a separate frontend and backend:

- The **frontend** (React + TypeScript) runs in the browser and handles everything the user sees.
- The **backend** (ASP.NET Core Web API) handles the business rules and stores data.
- The **database** (SQLite) is a single file next to the backend.

The two parts only communicate through a REST API that exchanges JSON.

## Architecture Diagram

```text
+----------------------------------------+
|  Browser                               |
|  React + TypeScript (localhost:3000)   |
|                                        |
|  Pages:    Home, Menu, Reservations,   |
|            Order Online, Order History,|
|            All Reservations            |
|  Services: menuService,                |
|            reservationService,         |
|            orderService (Axios)        |
+-------------------+--------------------+
                    |
                    |  HTTP + JSON (REST)
                    |  http://localhost:5000/api
                    v
+-------------------+--------------------+
|  ASP.NET Core Web API (.NET 8)         |
|                                        |
|  Controllers:                          |
|    MenuItemsController                 |
|    ReservationsController              |
|    OrdersController                    |
|  CORS: localhost:3000, localhost:5173  |
|  Swagger UI (development only)         |
|                                        |
|  Entity Framework Core                 |
|    RestaurantDbContext                 |
+-------------------+--------------------+
                    |
                    |  EF Core (SQLite provider)
                    v
+-------------------+--------------------+
|  SQLite — RestaurantDB.db              |
|                                        |
|  Tables:                               |
|    MenuItems                           |
|    Reservations                        |
|    Orders ──< OrderItems               |
+----------------------------------------+
```

`Orders ──< OrderItems` means one order has many order items.

## Component Responsibilities

### Frontend (React + TypeScript)
- Shows restaurant information, the menu and the reservation and order forms
- Keeps the shopping cart and calculates the order total
- Checks form input before sending it (required fields, email format, no past dates)
- Sends requests to the API through the service layer in `src/services/`
- Shows loading states, success messages and error messages

### Backend (ASP.NET Core Web API)
- Exposes REST endpoints for menu items, reservations and orders
- Rejects requests with missing required fields
- Applies business rules: reservations are only accepted within opening hours (`RestaurantHours` in `appsettings.json`)
- Reads and writes data with Entity Framework Core. The controllers use `RestaurantDbContext` directly; there is no separate service layer.
- Allows cross-origin requests only from the local frontend addresses (CORS)

### Database (SQLite)
- Stores menu items, reservations, orders and order items
- Keeps a copy of the dish name and price in each order item, so past orders do not change when the menu does
- Deletes an order's items when the order is deleted (cascade delete)
- Details: [DATABASE.md](DATABASE.md)

## Communication Flow

Example: a guest places an order.

1. The guest opens the Order Online page; the frontend requests `GET /api/MenuItems`.
2. The API reads the menu items from the database and returns them as JSON.
3. The guest fills the cart and enters delivery details; the frontend calculates the total.
4. The frontend sends `POST /api/Orders` with the customer details, total and order items.
5. The API saves the order and its items, and returns the new order with `201 Created`.
6. The frontend shows a confirmation. The order now appears on the Order History page.

## Security

There is no authentication yet:
- Every endpoint can be called by anyone who can reach the API.
- The Order History and All Reservations pages show customer details to anyone.

## Planned Changes

These are planned in the [project plan](Project_Plan.md) and are not built yet:

- **Admin authentication (Phase 4):** an admin login with hashed passwords, a `Users` table for admin accounts, and `[Authorize]` on the endpoints that read customer data or change data.
- **Server-side order totals:** the API calculates the total from menu prices instead of trusting the browser.
- **Production deployment (Phase 6, optional):** HTTPS, CORS limited to the production domain, configuration from environment variables, and possibly SQL Server instead of SQLite (see [DATABASE.md](DATABASE.md#switching-to-sql-server)).
