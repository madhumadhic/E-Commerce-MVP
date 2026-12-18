# MVP Acceptance Criteria

These criteria define the minimum observable behavior required for an MVP feature to be considered complete.

## Product Browsing

- The product page requests and displays products from the backend.
- Product cards show name, price, category, and an accessible image or placeholder.
- Loading, success, empty, and error states are visually distinct.
- The layout is usable at mobile, tablet, and desktop widths.
- An empty catalog does not display a false error or populated sample products.
- A failed catalog request displays a clear, retryable error message.

## Product Search

- The search control accepts text input.
- Search checks product name and description case-insensitively.
- Leading and trailing whitespace are ignored.
- An empty or whitespace-only search is treated as "show all matching results."
- Search is combined with the selected category.
- A search with no matches displays a clear empty-result message.
- A search containing regex characters, such as `.`, `+`, or `*`, is handled without crashing or changing the search into unintended regular-expression behavior.

## Category Filtering

- The filter includes every catalog category represented by products.
- An "All categories" option removes the category restriction.
- Selecting a category returns only matching products.
- Category filtering is combined correctly with search.
- Clearing search or category filters restores the appropriate product set.
- A category with no matches displays a clear empty-result state.

## Product Details

- Selecting a product opens its details view or route.
- The details view shows name, description, price, category, image or placeholder, and availability.
- Details correspond to the product ID selected by the shopper.
- A valid but nonexistent ID displays a not-found state.
- An invalid ID displays a clear validation or not-found state rather than crashing.
- A route back to product browsing is available.

## Shopping Cart

- The cart stores product identity and quantity for a line item.
- A shopper can see every distinct product once and its quantity.
- The cart count is derived from total product units, or the interface consistently documents and displays whether it counts line items instead.
- The cart is not shared with another shopper unless persistence intentionally defines that behavior.
- An empty cart displays an empty state and a route to browse products.

## Add to Cart

The following criteria apply when the shopper activates an Add to Cart control:

- **The selected product is added.** Clicking Add to Cart creates a line item for the selected product or increments an existing line item.
- **The selected product is never added as an unintended duplicate row.** If the product already exists in the cart, its quantity increases by one rather than creating a second row with the same product ID.
- **The cart count updates.** The displayed cart count immediately increases by one unit after a successful addition.
- **Quantity cannot be less than one.** A product can only have quantity `>= 1`; zero and negative values are rejected or trigger explicit removal behavior.
- **The subtotal is recalculated correctly.** The affected line-item subtotal is price multiplied by the updated quantity, and the cart subtotal and total are recalculated from all line items.
- Out-of-stock products cannot be added.
- A successful addition gives visible feedback or immediately updates cart UI state.
- A failed or unavailable product action does not create a zero-quantity or duplicate line item.
- The frontend and server use the product ID, not an editable or submitted client-side price, as the source of product identity.

## Remove from Cart

- Remove is available for every cart line item.
- Removing a line item deletes the entire product quantity.
- The cart count, subtotal, line totals, and total update immediately.
- Removing the final item leaves a valid empty-cart state.
- Removing an item not present in the cart is a safe no-op or clear error.
- Removing and re-adding a product creates one valid line item with a quantity of one.

## Update Product Quantities

- Each line item allows valid quantity increase and decrease behavior.
- Quantity must be a positive whole number.
- A decrease from quantity one is blocked or performs an explicit remove action; it must never produce quantity zero or negative quantity.
- Direct quantity entry rejects empty, decimal, negative, and nonnumeric values.
- Valid quantity changes update the line subtotal and cart total immediately.
- The UI prevents or clearly reports a quantity that exceeds available stock if stock enforcement is implemented.
- The user is not allowed to submit a cart containing invalid quantities.

## Cart Subtotal and Total

- Line-item subtotal equals unit price multiplied by quantity.
- Cart subtotal equals the sum of all line-item subtotals.
- Cart total equals the calculated cart amount according to the MVP's defined pricing rules.
- There are no taxes, shipping charges, discounts, or other charges unless they are separately documented.
- The interface uses a consistent currency format.
- Totals update after add, remove, and quantity operations.
- An empty cart displays subtotal and total as zero.
- Negative prices, negative quantities, and malformed values cannot produce a valid total.
- Checkout order totals are recalculated or verified server-side using trusted product data.

## Checkout Form

- The form identifies required name, contact, and delivery-address fields.
- Missing fields block submission and display field-level errors.
- Contact values use a reasonable format check appropriate to the MVP.
- Address values reject missing required components.
- Field values remain available after validation errors so the shopper can correct them.
- Submission is blocked while the cart is empty.
- The form never requests or stores real card details.
- A valid submission sends cart line-item IDs and quantities plus validated checkout values.
- Server-side validation independently rejects the same malformed or missing data.

## Mock Order Creation

- A mock order is created only after successful checkout validation.
- The server verifies product IDs and cart quantities against the database.
- The server calculates or verifies the order total instead of trusting a client-submitted total.
- The saved order includes line items, checkout details, mock payment state, and mock delivery state.
- The response contains an order ID and enough summary data for confirmation.
- The checkout UI clearly labels payment and delivery as simulated.
- An empty cart, invalid checkout data, unavailable product, or invalid quantity does not create an order.
- A failure leaves no falsely confirmed or partially recorded order.

## Order Confirmation

- A successful mock order redirects or presents a confirmation view.
- Confirmation shows order ID, ordered items, quantities, and total.
- Payment is identified as simulated or mock.
- Delivery is identified as mock, such as "simulated pending delivery," rather than promised real delivery.
- Invalid or unknown order IDs show a not-found or error state.
- A failed order never produces a confirmation success state.
