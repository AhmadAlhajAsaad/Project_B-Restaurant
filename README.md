# Restaurant Website

A full-stack restaurant website built with an ASP.NET Core Web API (C#), React with TypeScript, and an SQLite database.

## Features

- **Restaurant information**: opening hours, location and contact details on the home page
- **Menu**: browse dishes, filtered by category
- **Reservations**: book a table online; the API only accepts times within opening hours
- **Online ordering**: add dishes to a cart and place a delivery order
- **Order history**: table of all placed orders
- **All reservations**: overview of all bookings
- **REST API**: create, read, update and delete for menu items, reservations and orders, documented with Swagger

An admin login is not built yet. Until it is, the order history and reservation overview are visible to anyone. See the [project plan](docs/Project_Plan.md).

## Technology Stack

### Backend
- C# / ASP.NET Core 8.0 Web API
- Entity Framework Core 8
- SQLite (database file `Backend/RestaurantAPI/RestaurantDB.db`)
- Swagger for API documentation

### Frontend
- React 18 with TypeScript
- React Router for navigation
- Axios for API calls
- Plain CSS for styling

## Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) 16 or higher
- Visual Studio 2022 or VS Code

No database server is needed: SQLite stores the database in a single file.

## Project Structure

```
Backend/RestaurantAPI/   ASP.NET Core Web API (controllers, models, database)
frontend/                React + TypeScript app
docs/                    Project plan, requirements, architecture and database docs
```

## Setup Instructions

### Backend Setup

1. Go to the API project:
   ```shell
   cd Backend/RestaurantAPI
   ```

2. Install the Entity Framework tools (once per machine):
   ```shell
   dotnet tool install --global dotnet-ef
   ```

3. Create or update the database. This applies the existing migrations and adds 5 sample menu items:
   ```shell
   dotnet ef database update
   ```

4. Start the API:
   ```shell
   dotnet run
   ```
   In VS Code you can also run the task **Run backend API** (Terminal → Run Task).

5. Check that it works:
   - Swagger UI: http://localhost:5000/swagger
   - Example endpoint: http://localhost:5000/api/MenuItems

The connection string is in `appsettings.json` (`Data Source=RestaurantDB.db`). The reservation opening hours are there too, under `RestaurantHours`.

### Frontend Setup

1. Go to the frontend folder:
   ```shell
   cd frontend
   ```

2. Install dependencies:
   ```shell
   npm install
   ```

3. Start the development server:
   ```shell
   npm start
   ```
   The app opens at http://localhost:3000.

The frontend calls the API at `http://localhost:5000/api`. If you run the API on another port, change `API_BASE_URL` in `src/services/api.ts`.

## API Endpoints

### Menu Items
- `GET /api/MenuItems` - Get all menu items
- `GET /api/MenuItems/{id}` - Get one menu item
- `GET /api/MenuItems/category/{category}` - Get items in a category
- `POST /api/MenuItems` - Create a menu item
- `PUT /api/MenuItems/{id}` - Update a menu item
- `DELETE /api/MenuItems/{id}` - Delete a menu item

### Reservations
- `GET /api/Reservations` - Get all reservations
- `GET /api/Reservations/{id}` - Get one reservation
- `POST /api/Reservations` - Create a reservation (only within opening hours)
- `PUT /api/Reservations/{id}` - Update a reservation
- `PATCH /api/Reservations/{id}/status` - Update the status (Pending, Confirmed, Cancelled)
- `DELETE /api/Reservations/{id}` - Delete a reservation

### Orders
- `GET /api/Orders` - Get all orders, including their items
- `GET /api/Orders/{id}` - Get one order
- `POST /api/Orders` - Create an order with its items
- `PUT /api/Orders/{id}` - Update an order
- `PATCH /api/Orders/{id}/status` - Update the status (New, Preparing, Ready, Delivered, Cancelled)
- `DELETE /api/Orders/{id}` - Delete an order and its items

None of the endpoints require a login yet.

## Database

Four tables: `MenuItems`, `Reservations`, `Orders` and `OrderItems` (one order has many order items). Columns, sample data, queries and how to switch to SQL Server are in [docs/DATABASE.md](docs/DATABASE.md).

## Documentation

- [Project plan](docs/Project_Plan.md) — phases, status, next steps and risks
- [Functional & non-functional requirements](docs/Func_and_nonfunc.md)
- [System architecture](docs/System_Architecture_Diagram.md)
- [Database](docs/DATABASE.md)
- [Backend README](Backend/README.md) and [frontend README](frontend/README.md)

## Development

### Adding New Features

1. **Backend**: add controllers in `Controllers/`, models in `Models/`, and register new tables in `Data/RestaurantDbContext.cs`
2. **Frontend**: add pages in `src/pages/`, API calls in `src/services/`, and routes in `src/App.tsx`

### Running Migrations

After changing models:
```shell
cd Backend/RestaurantAPI
dotnet ef migrations add YourMigrationName
dotnet ef database update
```

## Troubleshooting

### CORS errors
- The API allows requests from `http://localhost:3000` and `http://localhost:5173`. If the frontend runs elsewhere, add its URL in `Program.cs`.

### Database errors (for example "no such table")
- Run `dotnet ef database update` in `Backend/RestaurantAPI`.
- To start with a fresh database, delete `RestaurantDB.db` and run `dotnet ef database update` again.

### Port conflicts
- Backend: change `applicationUrl` in `Properties/launchSettings.json`, and update `API_BASE_URL` in the frontend to match.
- Frontend: set the `PORT` environment variable before `npm start`.

### Build error MSB4062 in the VS Code terminal
If `dotnet run` in the VS Code terminal fails with *"Microsoft.NET.ProjectData.Tasks.WriteProjectDataSliceTask task could not be loaded … System.Runtime, Version=10.0.0.0"*, the cause is the C# Dev Kit extension, not the project. It needs the .NET 10 SDK, and only .NET 8 is installed. Either install the .NET 10 SDK, or run:
```shell
dotnet run --property:EnableProjectDataOnBuild=false
```
Running from a terminal outside VS Code also works.

## Future Enhancements

See [Future Enhancements in the project plan](docs/Project_Plan.md#future-enhancements). Admin login and management pages are planned next (Phase 4).

## License

This project serves educational purposes only.
