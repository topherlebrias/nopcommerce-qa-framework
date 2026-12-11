# Smoke Test Cases

## 1. Document control

| Item | Value |
| --- | --- |
| Project | Enterprise E-Commerce Quality Engineering Framework |
| Application under test | nopCommerce 4.90.3 |
| Author | Christopher Lebrias |
| Version | 1.0 |
| Date | 2026-12-11 |
| Status | Final |

## 2. Conventions

- Test case IDs follow TC-SMK-<sequence> for the smoke suite.
- Each test case references the scenario it implements (SC-xx-xx) from docs/scenarios/test-scenarios.md.
- Credentials are never written in this document. They come from the environment variables named in the test data.
- The storefront address is http://localhost:8080.
- Automation status is Planned, In progress or Automated.

## 3. Test cases

### TC-SMK-01 Administrator logs in and opens the admin dashboard

| Field | Value |
| --- | --- |
| Scenario | SC-09-04 |
| Priority | High |
| Type | UI, smoke |
| Preconditions | The application is running. An administrator account exists. |
| Test data | ADMIN_EMAIL and ADMIN_PASSWORD from the environment configuration |
| Automation status | Planned |
| Notes | The navigation path from the storefront to the admin area is confirmed during the first execution. |

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open http://localhost:8080/login | The "Welcome, Please Sign In!" page opens with the Email and Password fields and the Log in button |
| 2 | Enter the administrator email and password and click Log in | The login succeeds and the header shows My account and Log out |
| 3 | Open http://localhost:8080/admin | The admin dashboard opens and the admin menu (Dashboard, Catalog, Sales, Customers) is visible |

### TC-SMK-02 Registered customer logs in

| Field | Value |
| --- | --- |
| Scenario | SC-01-07 |
| Priority | Medium |
| Type | UI, smoke |
| Preconditions | The application is running. A registered customer exists. |
| Test data | Customer email and password created for the test; never reused from another account |
| Automation status | Planned |

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open http://localhost:8080/login | The "Welcome, Please Sign In!" page opens |
| 2 | Enter the customer email and password and click Log in | The login succeeds |
| 3 | Look at the header | My account and Log out are shown instead of Register and Log in |

### TC-SMK-03 Guest adds a product to the cart

| Field | Value |
| --- | --- |
| Scenario | SC-03-01 |
| Priority | High |
| Type | UI, smoke |
| Preconditions | The application is running. The shopping cart is empty. The product Lenovo IdeaCentre (SKU LE_IC_600, price $500.00) is published. |
| Test data | Product: Lenovo IdeaCentre; quantity: 1 |
| Automation status | Planned |

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open http://localhost:8080 as a guest | The storefront home page opens |
| 2 | Open the Lenovo IdeaCentre product page | The product page shows the price $500.00 and the Add to cart button |
| 3 | Click Add to cart | A green bar shows the message that the product has been added to the shopping cart, with a link to the cart |
| 4 | Open the shopping cart | The cart lists Lenovo IdeaCentre with SKU LE_IC_600, price $500.00 and quantity 1 |
| 5 | Check the cart count in the header | The count shows 1 |



### TC-SMK-04 Visitor registers a new account

| Field | Value |
| --- | --- |
| Scenario | SC-01-01 |
| Priority | Medium |
| Type | UI, smoke |
| Preconditions | The application is running. The visitor is not logged in. |
| Test data | First name: Test. Last name: Customer. Email: a unique address ending in @example.com generated for each run. Password: a test password from the environment configuration, between 6 and 64 characters |
| Automation status | Planned |

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Click Register in the header | The registration form opens with the sections Your Personal Details, Company Details, Newsletter and Your Password |
| 2 | Enter the first name, last name, email, password and the same password in Confirm password | No error message is shown |
| 3 | Click the Register button | The page "Your registration completed" is shown with a Continue button |
| 4 | Click Continue | The customer is logged in and the header shows My account and Log out |

### TC-SMK-05 Guest completes checkout with Check / Money Order

| Field | Value |
| --- | --- |
| Scenario | SC-04-01 |
| Priority | High |
| Type | UI, smoke |
| Preconditions | The application is running. The visitor is not logged in. The shopping cart is empty. The product Apple MacBook Pro (SKU AP_MBP_13, price $1,800.00, minimum order quantity 2) is published. |
| Test data | Product: Apple MacBook Pro, quantity 2. Billing details: synthetic values for every required field (first name, last name, email ending in @example.com, country, city, address, zip code, numeric phone number). Shipping method: Next Day Air. Payment method: Check / Money Order |
| Automation status | Planned |
| Notes | The behavior when the terms of service box is not ticked is covered by SC-04-08. |

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open the Apple MacBook Pro product page | The page shows the price $1,800.00 and the quantity box with the default value 2 |
| 2 | Click Add to cart | A confirmation bar shows that the product has been added to the shopping cart |
| 3 | Open the shopping cart | The cart shows Apple MacBook Pro with quantity 2 and a sub-total of $3,600.00 |
| 4 | Tick the terms of service box and click Checkout | The page "Welcome, Please Sign In!" opens with an option to check out as a guest |
| 5 | Choose to check out as a guest | The billing address form opens |
| 6 | Fill in the required billing fields and continue | The shipping method step opens |
| 7 | Select Next Day Air ($0.00) and continue | The payment method step opens |
| 8 | Select Check / Money Order and continue | The payment information with the mailing instructions is shown |
| 9 | Continue to the confirm step | The page shows the billing and shipping addresses, Next Day Air, Check / Money Order, the product table with quantity 2, and a total of $3,600.00 |
| 10 | Click Confirm | The page "Your order has been successfully processed!" is shown with an order number |
| 11 | Open the order details from the link | The order shows status Pending and the order total $3,600.00 |

### TC-SMK-06 Registered customer completes checkout with Check / Money Order

| Field | Value |
| --- | --- |
| Scenario | SC-05-01 |
| Priority | High |
| Type | UI, smoke |
| Preconditions | The application is running. A registered customer exists and is logged in. The shopping cart is empty. The product Lenovo IdeaCentre (SKU LE_IC_600, price $500.00) is published. |
| Test data | Product: Lenovo IdeaCentre, quantity 1. Billing details: synthetic values for every required field. Shipping method: Next Day Air. Payment method: Check / Money Order |
| Automation status | Planned |
| Notes | A saved-address dropdown may appear when the customer has a previous order (SC-05-03). This test case uses a customer without previous orders. |

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open the Lenovo IdeaCentre product page and click Add to cart | A confirmation bar shows that the product has been added to the shopping cart |
| 2 | Open the shopping cart | The cart shows Lenovo IdeaCentre with quantity 1 and a sub-total of $500.00 |
| 3 | Tick the terms of service box and click Checkout | The checkout opens at the billing address step without a guest or sign-in choice |
| 4 | Fill in the required billing fields and continue | The shipping method step opens |
| 5 | Select Next Day Air ($0.00) and continue | The payment method step opens |
| 6 | Select Check / Money Order and continue | The payment information with the mailing instructions is shown |
| 7 | Continue to the confirm step | The page shows the addresses, shipping method, payment method, the product table with quantity 1, and a total of $500.00 |
| 8 | Click Confirm | The page "Your order has been successfully processed!" is shown with an order number |
| 9 | Open My account and then Orders | The new order is listed with status Pending and total $500.00 |