# E-Commerce MVP User Stories

This document defines the expected behavior of the customer-facing MVP. It covers only the learning-focused shopping journey and mock checkout flow.

## 1. Browse Products

**User story**

As a shopper, I want to browse available products, so that I can discover items that I might want to purchase.

**Acceptance criteria**

- The product page displays a responsive list or grid of products.
- Each product card shows the product name, price, category, and an image or accessible image placeholder.
- The catalog loads from the server.
- Products are presented clearly in an empty, loading, success, or error state.

**Expected behavior**

When the shopper opens the product listing, the application requests the product catalog and displays the returned products. The layout adapts to the available screen size. If an image is unavailable, the interface shows an accessible placeholder.

**Positive scenario**

- The server returns products.
- The shopper sees product cards for each returned item.
- Prices are formatted consistently.

**Negative scenario**

- The server returns no products.
- The interface shows that no products are available rather than an empty page.
- The server fails or the request times out.
- The interface shows a recoverable error message and an option or instruction to retry.

## 2. Search Products

**User story**

As a shopper, I want to search for products, so that I can quickly find an item by name or description.

**Acceptance criteria**

- A search field is available on the product listing.
- Search compares text against product names and descriptions.
- Matching is case-insensitive.
- Search text is trimmed before it is applied.
- The result set updates for the submitted or live search behavior used by the implementation.
- The interface handles a search with no matches.

**Expected behavior**

The shopper enters a text query and receives products that match that query. Blank or whitespace-only search text should be treated as no search restriction.

**Positive scenario**

- A shopper searches for "phone".
- Products whose names or descriptions contain "phone" are displayed.

**Negative scenario**

- A shopper searches for text that does not match.
- The interface clearly displays "no products found."
- Whitespace-only search input does not create an artificial search restriction.

## 3. Filter Products by Category

**User story**

As a shopper, I want to filter products by category, so that I can narrow the catalog to relevant items.

**Acceptance criteria**

- The interface provides available categories and an "All categories" option.
- Selecting a category displays only matching products.
- Category filtering works with product search.
- Clearing the category filter restores the full search result set.
- The interface handles a category with no matching products.

**Expected behavior**

When a category is selected, the application adds the category restriction to the current search. Search and category selections are combined using an AND relationship between category and matching text.

**Positive scenario**

- A shopper selects "Electronics".
- Only products in the Electronics category are shown.
- Searching within that category returns only matching Electronics products.

**Negative scenario**

- A shopper selects a category with no products.
- The interface says that no products match the selected filters.
- The shopper can switch to "All categories" or clear search text.

## 4. View Product Details

**User story**

As a shopper, I want to view product details, so that I can decide whether the product meets my needs.

**Acceptance criteria**

- Every product card provides a way to open its details.
- The detail view shows name, description, price, category, image or placeholder, and stock status.
- The selected product is identified by a valid product ID.
- Invalid or missing product IDs produce a clear response.
- The interface provides a way to return to browsing.

**Expected behavior**

The shopper selects a product and the application loads that product's detail information. The data remains visually and semantically consistent with the product card.

**Positive scenario**

- A shopper selects an existing product.
- The details page displays that product's full information.

**Negative scenario**

- The product ID is invalid.
- The interface provides a 400-level-style user message rather than crashing.
- The product ID is valid but no product exists.
- The interface shows a not-found state.

## 5. Add Products to Cart

**User story**

As a shopper, I want to add products to my cart, so that I can purchase multiple items later.

**Acceptance criteria**

- An add-to-cart control is available on the product details page and may also be available on product cards.
- Adding a product for the first time creates a quantity of one.
- Adding an existing product increments that product's quantity.
- The cart cannot show the same product as duplicate line items.
- Out-of-stock products cannot be added.
- A visible cart count or confirmation updates after a successful addition.

**Expected behavior**

The application stores the selected product and quantity locally for the active session and updates cart totals. The operation is immediate and clear to the shopper.

**Positive scenario**

- A shopper adds an in-stock product.
- The cart contains one line item with quantity one.
- Adding the same product again increases its quantity to two.

**Negative scenario**

- A shopper attempts to add an out-of-stock product.
- The add control is disabled or the action is rejected with a clear message.
- A shopper unexpectedly loses product data.
- The cart operation is rejected safely and does not create a broken quantity.

## 6. Remove Products from Cart

**User story**

As a shopper, I want to remove products from my cart, so that I can remove items I no longer want to purchase.

**Acceptance criteria**

- Each cart line item has a remove control.
- Removing a line item removes the product and its entire quantity.
- The cart count, subtotal, and total update immediately.
- Removing the final item leaves an empty-cart state.
- The interface does not retain removed items.

**Expected behavior**

The shopper selects remove for a line item. The application deletes that line item and recalculates all cart values.

**Positive scenario**

- A cart contains two products.
- The shopper removes one.
- Only the remaining product is displayed and included in totals.

**Negative scenario**

- The shopper tries to remove an item that is not in the cart.
- The action is rejected or treated as a no-op without corrupting the cart.
- The cart becomes empty.
- The interface explains that the cart is empty and provides a route to browse products.

## 7. Update Product Quantities

**User story**

As a shopper, I want to update product quantities, so that I can purchase the number of units I need.

**Acceptance criteria**

- Each cart line item supports quantity increase and decrease controls.
- Quantity must be a whole number greater than zero.
- Decreasing a quantity of one requires removal behavior rather than producing a negative quantity.
- Quantity changes update item subtotal and cart totals immediately.
- The interface prevents quantities greater than available stock if stock limits are enforced.

**Expected behavior**

The shopper changes quantity through an increment, decrement, or validated quantity field. The application recalculates the line-item subtotal and cart total.

**Positive scenario**

- An item price is 100.
- Changing quantity from one to two updates the item subtotal to 200.
- Cart subtotal and total reflect the updated quantity.

**Negative scenario**

- The shopper enters zero, a negative number, or a decimal.
- The interface rejects the value and retains a valid quantity or shows validation feedback.
- The shopper decreases a quantity of one.
- The item is removed or requires an explicit remove action, never resulting in negative quantity.
- The shopper exceeds available stock.
- The interface shows a stock-limit message and prevents the change.

## 8. View Cart Subtotal and Total

**User story**

As a shopper, I want to view my cart subtotal and total, so that I know the current cost before checkout.

**Acceptance criteria**

- The cart shows a subtotal for the whole cart.
- The cart shows the final total clearly.
- Each line item shows a subtotal based on price multiplied by quantity.
- Totals update after additions, removals, and quantity changes.
- Totals use a consistent currency format.
- In this MVP, the total is based on the server-trusted product price and cart quantities.

**Expected behavior**

The interface calculates a preview of line-item subtotals and the cart total. For order creation, the server recalculates totals so a client-side price is not trusted.

**Positive scenario**

- Two items cost 100 and 50, with quantities two and one.
- The line-item subtotals are 200 and 50.
- The displayed subtotal and total are 250.

**Negative scenario**

- The cart is empty.
- The subtotal and total are both shown as zero and an empty-cart message is displayed.
- Product prices or quantities are invalid.
- The system does not calculate or submit negative or malformed totals.

## 9. Enter Checkout Details

**User story**

As a shopper, I want to enter my contact and delivery details, so that a mock order can be created.

**Acceptance criteria**

- The checkout form collects name, contact information, and delivery address.
- Required fields are visibly identified.
- The form does not collect or store real card details.
- Existing valid field values remain in place while the shopper edits the form.
- Submission cannot occur when the cart is empty.

**Expected behavior**

The shopper enters checkout values and receives field-level validation feedback. Valid values remain available while moving through validation and submission.

**Positive scenario**

- The shopper enters a name, valid contact information, and complete delivery address.
- The form is ready for submission.

**Negative scenario**

- A required field is empty.
- The corresponding field shows a clear error.
- The cart is empty.
- Checkout is blocked and the shopper is directed to add products.
- An address is incomplete.
- The form identifies the missing address part.

## 10. Validate Checkout Information

**User story**

As a shopper, I want the checkout form to validate my information, so that I can correct errors before placing an order.

**Acceptance criteria**

- Required fields are validated.
- Contact information is checked using a sensible format appropriate to the MVP.
- Address fields are checked for missing required values.
- Validation occurs before a mock order request is sent.
- All visible errors are specific and associated with their fields.
- Server-side validation rejects malformed or incomplete checkout data.

**Expected behavior**

The form first rejects invalid values at the field level and blocks submission. When data reaches the server, the server independently validates required fields and rejects invalid requests.

**Positive scenario**

- All required fields contain valid values.
- No field errors are shown.
- The checkout request is submitted successfully.

**Negative scenario**

- One or more fields are missing or malformed.
- The form displays field-level errors and retains valid values.
- The shopper bypasses the frontend or sends a malformed API request.
- The server returns a clear validation error and no order is created.

## 11. Place a Mock Order

**User story**

As a shopper, I want to place a mock order, so that I can complete the learning checkout journey without making a real payment.

**Acceptance criteria**

- The server creates an order only after valid checkout and cart data are supplied.
- The server recalculates the order total from product data or trusted server-side prices.
- The order stores ordered items, checkout details, mock payment state, and mock delivery state.
- The response includes an order identifier and order summary.
- The checkout UI clearly indicates that payment is simulated.
- No real card or payment account information is collected.
- An empty cart cannot create an order.

**Expected behavior**

After valid form submission, the client sends cart and checkout information to the order API. The server validates the request, creates and saves an order, and returns a confirmation payload.

**Positive scenario**

- The cart contains valid items and the checkout form passes validation.
- The server saves one mock order and returns its identifier and summary.
- The shopper is routed to the confirmation view.

**Negative scenario**

- The cart is empty.
- The server rejects order creation.
- Checkout values fail server-side validation.
- No order is saved and the shopper receives an actionable validation error.
- A product or price is unavailable.
- The server rejects the request without creating a partially completed order.
- A simulated request failure occurs.
- The shopper remains on checkout or receives a retryable error.

## 12. View Order Confirmation

**User story**

As a shopper, I want to view an order confirmation, so that I know whether the mock order was completed successfully.

**Acceptance criteria**

- The confirmation view shows an order identifier.
- The view summarizes ordered items and quantities.
- The view shows the mock order total.
- The view clearly identifies payment and delivery states as simulated.
- An unknown or invalid confirmation ID produces a not-found or error state.
- The confirmation can be revisited only when matching order data is available.

**Expected behavior**

After successful order creation, the application displays the returned confirmation summary. The customer understands that the payment and delivery were not real.

**Positive scenario**

- A successful mock order response includes an order identifier and summary.
- The confirmation page displays all required order information.

**Negative scenario**

- The shopper opens an unknown or invalid confirmation route.
- The interface clearly reports that the order cannot be found.
- Order creation fails.
- The shopper does not see a false success or confirmation.
