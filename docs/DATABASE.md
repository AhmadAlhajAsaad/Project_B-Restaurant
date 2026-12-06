# Database Documentation

## Overview

The restaurant database is an **SQLite** database managed with **Entity Framework Core 8**. It is a single file, `Backend/RestaurantAPI/RestaurantDB.db`, so no database server is needed.

- Tables and relationships are defined in `Data/RestaurantDbContext.cs`.
- The schema is created by migrations in `Migrations/` (currently one: `InitialCreate`).

## Connection String

In `Backend/RestaurantAPI/appsettings.json`:
```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=RestaurantDB.db"
}
```
The path is relative to the API project folder. The `dotnet ef` tools use the same path through `Data/RestaurantDbContextFactory.cs`.

## Schema

Types are the SQLite column types from the migration. SQLite does not enforce text lengths, so a maximum length set in the model is not checked by the database.

### MenuItems
Stores the dishes on the menu.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| Id | INTEGER | PK, auto-increment | Primary key |
| Name | TEXT | NOT NULL, max 200 in model | Dish name |
| Description | TEXT | NOT NULL | Dish description |
| Price | decimal(18,2) | NOT NULL | Price |
| Category | TEXT | NOT NULL | Category (Pizza, Pasta, Salad, Dessert, ...) |
| ImageUrl | TEXT | NULL | Optional image URL |
| IsAvailable | INTEGER | NOT NULL | Available (1) or not (0); defaults to available |
| CreatedAt | TEXT | NOT NULL | Creation time (UTC) |

### Reservations
Stores table reservations.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| Id | INTEGER | PK, auto-increment | Primary key |
| CustomerName | TEXT | NOT NULL, max 200 in model | Customer name |
| CustomerEmail | TEXT | NOT NULL, max 200 in model | Customer email |
| CustomerPhone | TEXT | NOT NULL | Customer phone |
| ReservationDate | TEXT | NOT NULL | Date of the reservation |
| ReservationTime | TEXT | NOT NULL | Time of day (`hh:mm:ss`) |
| NumberOfGuests | INTEGER | NOT NULL | Number of guests |
| SpecialRequests | TEXT | NULL | Optional special requests |
| Status | TEXT | NOT NULL | `Pending` (default), `Confirmed` or `Cancelled` |
| CreatedAt | TEXT | NOT NULL | Creation time (UTC) |

### Orders
Stores delivery orders.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| Id | INTEGER | PK, auto-increment | Primary key |
| CustomerName | TEXT | NOT NULL | Customer name |
| CustomerEmail | TEXT | NOT NULL | Customer email |
| CustomerPhone | TEXT | NOT NULL | Customer phone |
| DeliveryAddress | TEXT | NOT NULL | Delivery address |
| TotalAmount | decimal(18,2) | NOT NULL | Order total, as sent by the frontend |
| Status | TEXT | NOT NULL | `New` (default), `Preparing`, `Ready`, `Delivered` or `Cancelled` |
| CreatedAt | TEXT | NOT NULL | Creation time (UTC) |

### OrderItems
Stores the dishes in each order.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| Id | INTEGER | PK, auto-increment | Primary key |
| OrderId | INTEGER | NOT NULL, FK → Orders(Id), indexed | The order this item belongs to |
| MenuItemId | INTEGER | NOT NULL | The menu item that was ordered (no foreign key) |
| MenuItemName | TEXT | NOT NULL | Dish name at the time of ordering |
| Price | decimal(18,2) | NOT NULL | Price at the time of ordering |
| Quantity | INTEGER | NOT NULL | Quantity ordered |

`MenuItemName` and `Price` are copied into the order, so old orders keep their original name and price when the menu changes. `MenuItemId` has no foreign key, so a menu item can be deleted without affecting past orders.

### Relationships

- **Orders → OrderItems**: one-to-many. Deleting an order also deletes its items (cascade delete).
- Reservations and MenuItems have no relationships with other tables.

### Status Values

The status columns are plain text. The API does not check them, so any text is accepted. The values listed above are the ones the application uses.

## Seed Data

The `InitialCreate` migration adds five menu items:

| Id | Name | Category | Price |
|----|------|----------|-------|
| 1 | Margherita Pizza | Pizza | 12.99 |
| 2 | Pepperoni Pizza | Pizza | 14.99 |
| 3 | Caesar Salad | Salad | 9.99 |
| 4 | Spaghetti Carbonara | Pasta | 15.99 |
| 5 | Tiramisu | Dessert | 7.99 |

## Working With the Database

### Open the Database
Use any SQLite tool, for example:
- the `sqlite3` command-line tool (included with macOS): `sqlite3 Backend/RestaurantAPI/RestaurantDB.db`
- [DB Browser for SQLite](https://sqlitebrowser.org/)
- an SQLite extension for VS Code

### Common Queries

Available menu items in a category:
```sql
SELECT * FROM MenuItems
WHERE Category = 'Pizza' AND IsAvailable = 1
ORDER BY Name;
```

Pending reservations:
```sql
SELECT * FROM Reservations
WHERE Status = 'Pending'
ORDER BY ReservationDate, ReservationTime;
```

An order with its items:
```sql
SELECT o.Id, o.CustomerName, o.TotalAmount, oi.MenuItemName, oi.Price, oi.Quantity
FROM Orders o
INNER JOIN OrderItems oi ON o.Id = oi.OrderId
WHERE o.Id = 1;
```

Today's reservations:
```sql
SELECT * FROM Reservations
WHERE date(ReservationDate) = date('now', 'localtime')
ORDER BY ReservationTime;
```

Number of rows per table:
```sql
SELECT 'MenuItems' AS TableName, COUNT(*) AS Rows FROM MenuItems
UNION ALL SELECT 'Reservations', COUNT(*) FROM Reservations
UNION ALL SELECT 'Orders', COUNT(*) FROM Orders
UNION ALL SELECT 'OrderItems', COUNT(*) FROM OrderItems;
```

### Back Up the Database
Stop the API and copy `RestaurantDB.db`. With the API running, use:
```shell
sqlite3 Backend/RestaurantAPI/RestaurantDB.db ".backup RestaurantDB-backup.db"
```

## Migration Commands

Run these in `Backend/RestaurantAPI`. They need the EF Core tools: `dotnet tool install --global dotnet-ef`.

Apply all migrations (creates the database if it does not exist):
```shell
dotnet ef database update
```

Create a migration after changing a model:
```shell
dotnet ef migrations add MigrationName
```

Roll back to an earlier migration:
```shell
dotnet ef database update PreviousMigrationName
```

Remove the last migration (only if it has not been applied):
```shell
dotnet ef migrations remove
```

Start with a fresh database: delete `RestaurantDB.db`, then run `dotnet ef database update`.

## Indexes

`OrderItems.OrderId` is indexed. If the tables grow, these indexes would help the most:

- `MenuItems.Category` — filtering the menu by category
- `Reservations.ReservationDate` — finding reservations by date
- `Orders.Status` — finding open orders

Add them in `RestaurantDbContext.cs` with `HasIndex`, then create a migration, so the schema stays managed by EF Core:
```csharp
modelBuilder.Entity<MenuItem>().HasIndex(e => e.Category);
```

## Switching to SQL Server

SQLite is enough for development and a small single-server site. To use SQL Server instead, for example in production:

1. Add the package `Microsoft.EntityFrameworkCore.SqlServer` (version 8) to `RestaurantAPI.csproj`.
2. Replace `UseSqlite` with `UseSqlServer` in `Program.cs` and in `Data/RestaurantDbContextFactory.cs`.
3. Change the connection string, for example for SQL Server Express:
   `Server=localhost\SQLEXPRESS;Database=RestaurantDB;Trusted_Connection=True;TrustServerCertificate=True;`
4. Delete the `Migrations/` folder and create a new initial migration, because the current migrations contain SQLite-specific types.
5. Run `dotnet ef database update`.
