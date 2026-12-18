# Product Brief: Student E-Commerce MVP

## 1. Who Will Use the Application?

The primary users are students and general online shoppers using the application for a learning-focused demonstration.

- **Shoppers** browse products, compare items, add products to a cart, and complete a mock checkout.
- **Students and developers** use the application to practice full-stack development, testing, Git, API testing, and MongoDB integration.
- **Course instructors or reviewers** can use the application to evaluate the complete customer journey and implementation quality.

The application should be usable without an account, because authentication is not required for the MVP.

**Why this section matters:** It identifies the people the MVP must serve so feature decisions remain focused on a simple shopping experience.

## 2. What Problem Does It Solve?

The application provides a small, understandable e-commerce experience without requiring real payment processing or a production delivery system.

It helps shoppers practice the normal online-shopping process:

1. Discover products.
2. Search or filter the catalog.
3. Review product details.
4. Assemble a cart.
5. Enter checkout information.
6. Place a mock order.
7. Receive an order confirmation.

It also gives the student a complete application to build incrementally, rather than isolated frontend or backend exercises.

**Why this section matters:** It keeps the project centered on a realistic customer journey while clearly limiting it to an educational MVP.

## 3. Main User Journeys

### 3.1 Browse Products

The shopper opens the product listing and views available products, including a name, image or image placeholder, price, and category.

### 3.2 Search Products

The shopper enters search text and sees products whose names or descriptions match the query. Search should work together with category filtering.

### 3.3 Filter by Category

The shopper selects a category and sees only products from that category.

### 3.4 View Product Details

The shopper selects a product and opens a details view containing the product name, description, price, category, and availability information.

### 3.5 Manage the Shopping Cart

The shopper can:

- Add a product to the cart.
- Remove a product from the cart.
- Increase or decrease an item's quantity.
- Remove an item when its quantity reaches zero.
- Review item subtotals.
- View the calculated cart subtotal and total.

### 3.6 Complete Checkout

The shopper enters required contact and delivery details in a validated form. Invalid or missing values must produce clear feedback and prevent submission.

### 3.7 Place a Mock Order

After successful validation, the application sends the cart and checkout details to the server. The server creates an order using mock payment and delivery states.

### 3.8 View Order Confirmation

The shopper receives a confirmation containing an order identifier and a summary of the ordered items, totals, and mock delivery status.

**Why this section matters:** These journeys define the behavior the frontend and API must support from product discovery through confirmation.

## 4. Required MVP Features

### Product Browsing

- Display a responsive list or grid of products.
- Show product name, price, category, and an image or accessible placeholder.

### Product Search

- Allow text-based product search.
- Match search input against relevant product information.
- Display clear feedback when no products match.

### Category Filtering

- Provide a category selection control.
- Show only products in the selected category.
- Include an option to show all categories.

### Product Details

- Provide a dedicated product details experience.
- Show the same core product information consistently on cards and detail views.

### Shopping Cart

- Add products to a cart.
- Prevent duplicate line items for the same product.
- Remove products from the cart.
- Persist the cart during normal frontend session usage.

### Quantity Updates

- Allow the shopper to increase or decrease quantity.
- Prevent negative quantities.
- Update line-item and cart totals immediately after valid quantity changes.

### Cart Subtotal and Total Calculation

- Calculate each line-item subtotal as price multiplied by quantity.
- Calculate the cart subtotal as the sum of line-item subtotals.
- Display a total clearly.
- Keep calculation behavior consistent between frontend display and backend order creation.

### Checkout Form with Validation

- Collect name, contact information, and delivery address fields.
- Mark required fields clearly.
- Validate missing values and malformed input.
- Prevent an order from being created when validation fails.
- Do not collect real card details.

### Mock Order Creation

- Provide an API endpoint that creates and stores an order.
- Recalculate totals from product data or trusted server-side values.
- Mark payment and delivery states as mock values.
- Return a saved order or order identifier to the frontend.

### Order Confirmation

- Display the new order identifier.
- Show a concise order summary.
- Clearly communicate that payment and delivery are simulated.

**Why this section matters:** These features form the MVP boundary and acceptance checklist. Each feature must be demonstrated and tested before the project is considered complete.

## 5. Features Explicitly Out of Scope

The following features are not included in the MVP:

- User registration and login.
- Authentication, password recovery, or account profiles.
- Real payment collection or payment gateway integration.
- Real card, bank, or mobile-wallet processing.
- Real delivery booking or courier integration.
- Live delivery tracking.
- Inventory reservation or stock synchronization.
- Product creation and editing by an administrator.
- Seller or marketplace accounts.
- Reviews and ratings.
- Wishlist or favorites persistence.
- Discount codes or coupons.
- Tax, currency-conversion, and regional pricing rules.
- Refunds, cancellations, and return management.
- Email or SMS notifications.
- Production deployment and production security hardening.
- Advanced analytics or recommendation engines.

These exclusions keep the project focused on a complete mock shopping journey with database persistence and testable behavior.

**Why this section matters:** It prevents scope growth and clarifies that the checkout is educational simulation rather than a real commercial transaction.
