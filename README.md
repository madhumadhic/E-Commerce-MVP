# Student Store

A learning-focused, full-stack e-commerce MVP built with React, TypeScript,
Express, and MongoDB. Shoppers can browse products, manage a cart, submit
checkout details, and view an order created by the server. Payment and delivery
are mock-only; the application does not process payments or contact delivery
providers.

## Features

- Browse products loaded from the backend.
- Search products and filter by category.
- View product details, price, and available stock.
- Add products to a cart, change quantities, and remove items.
- View cart subtotal and total.
- Enter and validate customer and delivery details at checkout.
- Create a mock order. The server validates the cart, checks product stock, and
  calculates prices from MongoDB product data rather than trusting browser
  prices.
- View an order confirmation retrieved from the backend.
- Show loading, empty, validation, and error states in the customer interface.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | React, TypeScript, React Router, Vite |
| Backend | Node.js, TypeScript, Express |
| Database | MongoDB with Mongoose |
| Frontend tests | Vitest, React Testing Library, `user-event`, jsdom |
| Backend/API tests | Vitest, Supertest |
| Frontend linting | Oxlint |

The client and server have separate `package.json` files and lockfiles. Run
their npm commands from their respective directories; there are no root-level
npm scripts.

## Architecture

```text
Browser
  React pages and components
       |
       | HTTP/JSON through the typed client API service
       v
  Express API
  routes -> controllers -> services -> Mongoose models
       |
       v
  MongoDB
  products and orders
```

The frontend owns presentation and in-session cart state. The Express backend
validates requests, applies order business rules, reads and writes MongoDB, and
returns JSON responses. The browser does not connect directly to MongoDB.

## Folder structure

```text
.
|-- client/
|   |-- src/
|   |   |-- assets/
|   |   |-- components/
|   |   |-- data/
|   |   |-- pages/
|   |   |-- services/
|   |   |-- types/
|   |   |-- utils/
|   |   `-- App.tsx, App.test.tsx, main.tsx
|   |-- package.json
|   `-- package-lock.json
|-- server/
|   |-- src/
|   |   |-- config/
|   |   |-- controllers/
|   |   |-- middleware/
|   |   |-- models/
|   |   |-- routes/
|   |   |-- services/
|   |   |-- tests/
|   |   `-- app.ts, server.ts
|   |-- package.json
|   `-- package-lock.json
|-- docs/
|-- .env.example
|-- .gitignore
`-- README.md
```

## Prerequisites

- Node.js and npm versions compatible with the dependencies in the client and
  server lockfiles. The package manifests do not pin a Node.js engine version.
- A MongoDB instance, either local or hosted, and its connection URI.
- A terminal and a browser.

## Installation

From the project root, install each package set separately:

```powershell
cd client
npm ci
cd ..\server
npm ci
cd ..
```

`npm ci` installs the locked dependencies from each package's `package-lock.json`.

## Environment setup

### Backend

From the project root, copy the example file to the server's local environment
file:

```powershell
Copy-Item .env.example server\.env
```

Edit `server/.env` with local settings:

```dotenv
PORT=5000
MONGODB_URI=<your MongoDB connection URI>
CLIENT_ORIGIN=http://localhost:5173
```

Replace the MongoDB placeholder with a valid local or hosted connection URI.
`MONGODB_URI` is required. `PORT` defaults to `5000` if it is blank or unset.
`CLIENT_ORIGIN` must match the browser origin used by the frontend; the example
matches Vite's usual local development origin.

### Frontend

Create `client/.env.local` with the API base URL:

```dotenv
VITE_API_BASE_URL=http://localhost:5000/api
```

This is public browser configuration. Do not put database credentials, API
keys, or other secrets in `VITE_` variables. Keep `server/.env` private and do
not commit it.

## Run the application

Start MongoDB first and make sure the backend environment is configured.

### Backend development server

In a terminal:

```powershell
cd server
npm run dev
```

The server connects to MongoDB before listening. The default local API origin is
`http://localhost:5000`; its health endpoint is
`http://localhost:5000/api/health`.

### Frontend development server

In a second terminal:

```powershell
cd client
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

### Production build and start

Build the client:

```powershell
cd client
npm run build
```

Build and start the backend:

```powershell
cd server
npm run build
npm start
```

The server's `start` script runs the compiled `dist/server.js`; build it first.
The client also defines `npm run preview` for previewing a production build
locally.

## Database configuration

The server reads `MONGODB_URI` from `server/.env` and connects through Mongoose.
It stores product documents in the `products` collection and orders in the
`orders` collection. Product documents include a name, description, price,
category, image URL, and stock quantity. Orders store customer and delivery
details, ordered item snapshots, calculated subtotal and total, and a mock
status.

The repository does not provide a database seeding command. Product documents
must already exist in MongoDB for product browsing and order creation to work.

## API documentation

All API routes use the `/api` prefix. Successful product and order responses
use a `data` property, except the health endpoint. Errors use this shape:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "A readable error message."
  }
}
```

### Health

`GET /api/health`

Returns HTTP `200` when the API is responding:

```json
{ "status": "ok" }
```

### Products

`GET /api/products`

Returns products sorted newest first. Optional query parameters:

- `search` — search products.
- `category` — filter by category.

Example: `GET /api/products?search=bag&category=Accessories`

`GET /api/products/:id`

Returns one product. An invalid ID returns `400`; a valid but unknown ID returns
`404`.

A product contains `_id`, `name`, `description`, `price`, `category`,
`imageUrl`, and `stockQuantity`.

### Orders

`POST /api/orders`

Creates a mock order and returns HTTP `201`. Send customer details, a delivery
address, and product IDs with quantities:

```json
{
  "customer": {
    "name": "Example Customer",
    "email": "customer@example.test",
    "phone": "+1 555 010 0100"
  },
  "deliveryAddress": {
    "addressLine1": "1 Example Street",
    "city": "Example City",
    "state": "Example Region",
    "postalCode": "00000"
  },
  "items": [
    { "productId": "<existing MongoDB product ID>", "quantity": 2 }
  ]
}
```

Do not include prices or totals in the request; the server obtains current
prices from MongoDB and calculates the order subtotal and total. Empty carts and
invalid customer details or quantities are rejected. An unknown product returns
`404`; insufficient stock returns `409`.

`GET /api/orders/:id`

Returns a saved order confirmation. Invalid IDs return `400`; unknown orders
return `404`. The response contains the order ID, customer and delivery
details, ordered items, subtotal, total, and status.

### Common error statuses

- `400` — invalid JSON, request validation failure, or invalid ID.
- `404` — product or order not found.
- `409` — insufficient stock for an order.
- `413` — request body too large.
- `503` — database unavailable.
- `500` — unexpected server error; the response does not include a stack trace.

## Tests and checks

Run commands from the relevant package directory.

### Client

```powershell
cd client
npm test
npm run lint
npm run build
```

- `npm test` runs the Vitest and React Testing Library tests.
- `npm run lint` runs Oxlint.
- `npm run build` type-checks and builds the Vite frontend.

### Server

```powershell
cd server
npm test
npm run build
```

- `npm test` runs the Vitest tests under `server/src`, including API tests using
  Supertest.
- `npm run build` compiles the TypeScript server.

There is no server lint script configured in `server/package.json`.

## Known limitations

- This is a student MVP, not a production-ready commerce system. It has no user
  authentication, order ownership checks, or request rate limiting.
- **Privacy warning:** `GET /api/orders/:id` does not authenticate the requester
  and returns customer contact and delivery details. Do not use real customer
  or institutional data with this endpoint.
- Inventory is checked when an order is created but not reserved or decremented;
  concurrent orders may oversell stock.
- Order creation has no idempotency key, so retrying a request after an
  ambiguous network failure may create a duplicate order.
- Cart state is held in frontend memory and is lost when the page is refreshed.
- Payment and delivery are mock-only. No payment-card data is collected and no
  real payment or delivery provider is contacted.
- The automated API tests mock database operations; they do not prove behavior
  against a live MongoDB deployment.
