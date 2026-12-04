# Backend API

ASP.NET Core 8 Web API for the restaurant website, using Entity Framework Core with SQLite.

## Quick Start

Run these in `Backend/RestaurantAPI`:

1. Install the EF Core tools (once per machine): `dotnet tool install --global dotnet-ef`
2. Create or update the database: `dotnet ef database update`
3. Start the API: `dotnet run`
4. Open Swagger UI: http://localhost:5000/swagger

## Project Structure

```
RestaurantAPI/
├── Controllers/                    API endpoints
│   ├── MenuItemsController.cs
│   ├── ReservationsController.cs
│   └── OrdersController.cs
├── Models/                         Data models
│   ├── MenuItem.cs
│   ├── Reservation.cs
│   └── Order.cs                    Order and OrderItem
├── Data/
│   ├── RestaurantDbContext.cs      Tables, relationships and sample data
│   └── RestaurantDbContextFactory.cs   Used by the dotnet ef tools
├── Migrations/                     Database schema history
├── Properties/launchSettings.json  Ports (http://localhost:5000)
├── Program.cs                      Startup: database, CORS, Swagger
├── appsettings.json                Connection string and opening hours
└── RestaurantDB.db                 SQLite database file
```

The controllers talk to the database directly through `RestaurantDbContext`; there is no separate service layer.

## Database

The database is a single SQLite file, `RestaurantDB.db`, next to the project. No database server is needed. Details are in [docs/DATABASE.md](../docs/DATABASE.md).

### Update After Model Changes
```shell
dotnet ef migrations add YourMigrationName
dotnet ef database update
```

### Start With a Fresh Database
Delete `RestaurantDB.db`, then run `dotnet ef database update`. This recreates the tables and the 5 sample menu items.

## Testing the API

Use Swagger UI at http://localhost:5000/swagger, or a tool like Postman.

### Example: Create a Menu Item
```http
POST /api/MenuItems
Content-Type: application/json

{
  "name": "Lasagna",
  "description": "Classic Italian lasagna",
  "price": 16.99,
  "category": "Pasta",
  "isAvailable": true
}
```

### Example: Update an Order Status
The body is a JSON string:
```http
PATCH /api/Orders/1/status
Content-Type: application/json

"Preparing"
```

## Configuration

### Connection String
In `appsettings.json`:
```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=RestaurantDB.db"
}
```
The design-time factory in `Data/RestaurantDbContextFactory.cs` uses the same path for the `dotnet ef` commands.

### Opening Hours
Reservations outside these hours are rejected with `400 Bad Request`:
```json
"RestaurantHours": {
  "Open": "08:00",
  "Close": "23:00"
}
```
These hours do not match the hours shown on the frontend's home page (11:00–21:00, Sunday from 12:00). See the [project plan](../docs/Project_Plan.md).

### CORS
Requests are allowed from:
- http://localhost:3000 (Create React App default)
- http://localhost:5173 (Vite default)

Change this in `Program.cs` if the frontend runs on another port.

## Security

No endpoint requires a login yet. Anyone who can reach the API can read all reservations and orders and change or delete data. An admin login is planned in Phase 4 of the [project plan](../docs/Project_Plan.md).

## Continuous Integration

GitHub Actions (`.github/workflows/dotnet.yml`) restores and builds the backend on every push and pull request to `master`. The workflow also runs `dotnet test`, but there are no test projects yet.
