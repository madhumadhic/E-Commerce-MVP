# E-Commerce Application Architecture

This note describes the implemented student e-commerce MVP. The browser owns
the user interface and in-session cart; the Express server owns request
validation, order calculations, and database access. Payment and delivery are
mock-only.

## Architecture diagram

```text
+---------------------------------------------+
| Browser                                     |
| React Router pages and reusable components  |
|                                             |
| App state: cart items                       |
| API service: typed HTTP/JSON requests       |
+----------------------+----------------------+
                       |
                       | VITE_API_BASE_URL
                       | GET /api/products
                       | GET /api/products/:id
                       | POST /api/orders
                       | GET /api/orders/:id
                       v
+---------------------------------------------+
| Node.js + Express                           |
|                                             |
| app middleware -> routes -> controllers     |
|                            -> services       |
| centralized not-found and error handling    |
+----------------------+----------------------+
                       |
                       | Mongoose
                       v
+---------------------------------------------+
| MongoDB                                     |
| products collection | orders collection     |
+---------------------------------------------+
```

The browser does not connect to MongoDB directly. The API base URL is supplied
through the frontend's `VITE_API_BASE_URL` environment setting. The backend
uses `CLIENT_ORIGIN` to configure the allowed browser origin.

## Folder responsibilities

### Frontend: `client/`

- `src/App.tsx`: declares routes and keeps cart items in React state. It passes
  cart actions to the relevant pages and clears the cart after a successful
  order response.
- `src/pages/`: route-level views for home, product listing, product details,
  cart, checkout, order confirmation, and not-found states.
- `src/components/`: reusable product, filter, header, and checkout-field UI.
- `src/services/api.ts`: reads the configured API URL, makes HTTP requests,
  validates response shapes, maps API products to frontend product types, and
  raises consistent API errors.
- `src/types/`: TypeScript types for API data, products, cart items, and
  checkout information.
- `src/utils/cart.ts`: cart updates, stock-limit guards, item count, subtotal,
  and total calculations.
- `src/utils/filterProducts.ts`: client-side filtering of the loaded product
  list.
- `src/utils/validateCheckout.ts`: client-side checkout validation.
- `src/data/` and `src/assets/`: frontend data and static assets.
- `src/App.test.tsx`, `*.test.ts`: UI, service, and utility tests.

### Backend: `server/`

- `src/server.ts`: loads dotenv configuration, validates the port, connects to
  MongoDB, and starts the HTTP listener.
- `src/app.ts`: configures CORS and JSON parsing, mounts API routes, and
  installs not-found and error handlers.
- `src/routes/`: maps health, product, and order paths to controllers.
- `src/controllers/`: translates HTTP requests into service calls and formats
  responses.
- `src/services/`: product queries and filtering, plus order input validation,
  stock checks, trusted-price calculation, and persistence.
- `src/models/`: Mongoose product and order schemas, including document
  validation.
- `src/config/`: database connection setup.
- `src/middleware/`: HTTP error definitions and centralized not-found/error
  responses.
- `src/tests/`: API, model, and application tests. Additional unit tests are
  colocated with the relevant config and service modules.

### Database

MongoDB contains `products` and `orders` collections accessed only through
Mongoose models in the server. There is no database seeding command in the
project; product documents must be present for product browsing and checkout.

## Backend request and response flow

1. Express receives a request after JSON parsing and CORS middleware.
2. The matching router calls its controller.
3. The controller validates route data and delegates business work to a
   service.
4. The service uses Mongoose to query or save documents.
5. The controller returns JSON. Successful product and order responses use a
   `{ "data": ... }` envelope; errors use
   `{ "error": { "code": "...", "message": "..." } }`.
6. The centralized error handler maps validation, missing-resource, database,
   and unexpected errors to HTTP responses without returning stack traces.

The health endpoint is an exception to the data envelope and returns
`{ "status": "ok" }`.

## API communication

The frontend's `src/services/api.ts` uses `fetch` and the configured
`VITE_API_BASE_URL`. It expects a JSON `data` response for products and orders,
checks response shapes, and converts API errors into `ApiRequestError`
instances. Pages use these errors to show loading, unavailable, retry, and
failure states.

| Request | Purpose | Database interaction |
| --- | --- | --- |
| `GET /api/health` | Check that the API responds | None |
| `GET /api/products` | Load products; optional `search` and `category` query parameters are supported | `Product.find(...).sort(...).exec()` |
| `GET /api/products/:id` | Load one product | `Product.findById(...).exec()` |
| `POST /api/orders` | Validate and create an order | `Product.find(...)`, then `Order.save()` |
| `GET /api/orders/:id` | Load a saved order confirmation | `Order.findById(...).exec()` |

Product and order endpoints return `{ "data": ... }` on success. Common
failures include `400` for invalid request data or IDs, `404` for missing
products or orders, `409` for insufficient stock, `503` for unavailable
database connectivity, and `500` for unexpected server errors.

## Product browsing data flow

1. `ProductsPage` calls `getProducts()` when it loads.
2. The API service sends `GET /api/products`; the backend queries MongoDB and
   returns product documents in a `data` array.
3. The API service validates the response and maps MongoDB `_id` to the
   frontend's `id` field.
4. `ProductsPage` derives available categories from the loaded products.
   Search and category controls currently filter this loaded list in the
   browser using `filterProducts.ts`. Although the backend also supports
   optional `search` and `category` query parameters, the current page does not
   send them.
5. The page renders product cards or loading, empty, and error states.
6. Selecting a product opens its detail route. `ProductDetailsPage` requests
   `GET /api/products/:id` and handles missing, unavailable, loading, and
   retryable error states.

## Cart calculation

Cart items live in `App.tsx` React state as product-and-quantity pairs. They
are not persisted to local storage or MongoDB. The app passes add, remove, and
quantity-update handlers to the product, detail, and cart pages.

The helpers in `src/utils/cart.ts` prevent adding unavailable products or
exceeding known stock, reject non-positive or non-integer quantity updates, and
calculate the item count. Subtotal is accumulated in cents by rounding each
unit price to cents before multiplying by quantity. The current total equals
the subtotal; taxes and delivery charges are not included.

These client calculations are for immediate UI feedback only. They are not
trusted when an order is created.

## Checkout data flow

1. `CheckoutPage` displays customer and delivery fields and a cart summary.
2. `validateCheckoutDetails` checks the form in the browser. The page prevents
   submission when fields are invalid or the cart is empty.
3. A submission guard prevents another submit while the first request is in
   progress. The page shows the submitting state and any API error.
4. The request payload contains customer details, delivery address, and product
   IDs with quantities. It does not contain browser-calculated prices or
   totals.
5. If order creation succeeds, `App.tsx` clears the cart and the page navigates
   to `/order-confirmation/:orderId` using the server-generated ID. If it fails,
   the cart is not cleared.

## Order creation and database interaction

For `POST /api/orders`, `orderController` passes the request body to
`createMockOrder` in `orderService`:

1. The service validates that the body, customer, delivery address, product
   IDs, and quantities have acceptable shapes and values. It rejects an empty
   cart and combines repeated product IDs.
2. It queries MongoDB for the requested products with `Product.find`.
3. It rejects unknown products and quantities above the products' current
   stock.
4. It builds order item snapshots using product names and prices from MongoDB,
   not values sent by the browser.
5. It constructs an `Order` and calls `save()`. The order schema's pre-validate
   hook calculates subtotal in cents and sets total equal to subtotal.
6. The backend returns HTTP `201` with the saved order in `data`. A newly
   created order has status `confirmed`.

The order schema stores customer contact details, delivery address, item
snapshots, subtotal, total, status, and timestamps. There is no separate payment
or delivery integration or stored provider state; those flows are mock-only.
Stock is checked but is not reserved or decremented by order creation.

## Order confirmation

After a successful `POST /api/orders`, the browser navigates to the
server-generated order ID. `OrderConfirmationPage` calls
`GET /api/orders/:id`; the server validates the ID and loads the saved record
with `Order.findById`. The page displays the returned order ID, customer and
delivery details, ordered products, quantities, subtotal, total, and order
status. It shows loading, unavailable, and retryable error states when
appropriate.

**Privacy limitation:** the order lookup route currently has no authentication
or ownership check and returns customer contact and delivery details to anyone
who knows the order ID. Do not use real customer or institutional data with
this endpoint.
