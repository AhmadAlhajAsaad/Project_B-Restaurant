# Frontend

React 18 + TypeScript application for the restaurant website, created with Create React App.

## Quick Start

1. Start the backend first (see the [main README](../README.md)); it runs at http://localhost:5000.
2. Install dependencies: `npm install`
3. Start the development server: `npm start`
4. Open http://localhost:3000

## Project Structure

```
src/
├── pages/                     Page components (each with an optional .css file)
│   ├── Home.tsx               Home.css
│   ├── Menu.tsx
│   ├── Reservations.tsx
│   ├── AllReservations.tsx    AllReservations.css
│   ├── Order.tsx
│   └── Orders.tsx             Orders.css
├── services/                  API calls (Axios)
│   ├── api.ts                 Axios client and API base URL
│   ├── menuService.ts
│   ├── reservationService.ts
│   └── orderService.ts
├── types/
│   └── index.ts               TypeScript interfaces (MenuItem, Reservation, Order, ...)
├── App.tsx                    Navigation bar and routes
├── index.tsx                  Application entry point
└── index.css                  Global styles
```

## Pages

| Route | Page | What it does |
|---|---|---|
| `/` | Home | Welcome section, feature highlights, and restaurant information: opening hours, location, contact |
| `/menu` | Menu | All menu items with prices and descriptions, filtered by category |
| `/reservations` | Reservations | Form to book a table: name, email, phone, date, time, number of guests, special requests |
| `/order` | Order Online | Browse the menu, add items to a cart, change quantities, enter delivery details and place the order |
| `/orders` | Order History | Table of all orders: customer, contact details, date, total, status and items |
| `/all-reservations` | All Reservations | Overview of all reservations with their status |

**Note:** Order History and All Reservations show every customer's personal details to anyone who opens the page. They will move behind an admin login (see the [project plan](../docs/Project_Plan.md)).

## Available Scripts

- `npm start` - Start the development server
- `npm run build` - Build for production into `build/`
- `npm test` - Run tests (there are no test files yet)
- `npm run eject` - Eject from Create React App (one-way; not recommended)

## Configuration

### API Base URL
Set in `src/services/api.ts`:
```typescript
const API_BASE_URL = 'http://localhost:5000/api';
```
Change it if the backend runs on another port.

## Validation and Errors

- The reservation form uses the browser's built-in validation: required fields, email format, and no dates in the past. The phone field is not checked beyond being required.
- When the API cannot be reached, pages show an error message asking you to check that the backend is running.
- Known issue: when the API rejects a reservation because it is outside opening hours, the form shows the same "make sure the backend is running" message instead of the real reason.

## Styling

Plain CSS, no UI library:
- Card-based layouts that use CSS Grid and wrap to fit the screen width
- A mobile breakpoint on the home page only; other pages have not been tested on phones yet

## Making Changes

### Adding a New Page
1. Create the component in `src/pages/`
2. Add a route in `App.tsx`
3. Add a link in the navigation bar in `App.tsx`

### Adding API Calls
1. Define types in `src/types/index.ts`
2. Add a function to a service in `src/services/`
3. Call the service from the page component

## Troubleshooting

### "Failed to load ... make sure the backend is running"
- Check that the API is running at http://localhost:5000 (open http://localhost:5000/swagger).
- Check that `API_BASE_URL` in `src/services/api.ts` matches the API's address.

### CORS errors
- The API only allows `http://localhost:3000` and `http://localhost:5173`. If the frontend runs on another port, add it in the backend's `Program.cs`.

### Build errors
- Reinstall dependencies: delete `node_modules`, then run `npm install`
- Clear the npm cache: `npm cache clean --force`
