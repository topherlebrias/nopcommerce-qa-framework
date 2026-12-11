# Smoke Test Cases

## 1. Document control

| Item | Value |
| --- | --- |
| Project | Enterprise E-Commerce Quality Engineering Framework |
| Application under test | nopCommerce 4.90.3 |
| Author | Christopher Lebrias |
| Version | 0.1 |
| Date | 2026-12-11 |
| Status | Draft |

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