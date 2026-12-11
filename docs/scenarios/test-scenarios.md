# Test Scenarios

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

- Scenario IDs follow SC-<feature number>-<sequence>. The feature number refers to the feature IDs in the test plan (F-01 to F-09).
- Source refers to the row of the exploratory session notes the scenario comes from, for example S02 r11 is row 11 of session 02. "Planned" means the behavior has not been explored yet and will be confirmed when the test case is written.
- Priority follows the test plan.

## 3. F-01 Registration and login

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-01-01 | A visitor registers with valid details, sees the registration completed page and is logged in after Continue | Medium | UI, smoke | S03 r3, r10 |
| SC-01-02 | Registering with empty required fields shows a message for each required field | Medium | UI, negative | S03 r2 |
| SC-01-03 | Registering with an email that already exists is rejected with a message | Medium | UI, negative | S03 r4 |
| SC-01-04 | Registering with an invalid email format is rejected with a message | Medium | UI, negative, data-driven | S03 r5 |
| SC-01-05 | Password length limits are enforced at 5, 6, 64 and 65 characters | Medium | UI, negative, data-driven | S03 r7, r8 |
| SC-01-06 | Registering with a confirmation password that does not match is rejected | Medium | UI, negative | S03 r9 |
| SC-01-07 | Logging in with valid credentials shows My account and Log out in the header | Medium | UI, smoke | S03 r16 |
| SC-01-08 | Logging in with a wrong password shows the credentials message | Medium | UI, negative | S03 r13 |
| SC-01-09 | Logging in with an unregistered email shows the "No customer account found" message | Medium | UI, negative | S03 r14 |
| SC-01-10 | Logging in with empty fields shows the email required message | Medium | UI, negative | S03 r15 |
| SC-01-11 | Logging out returns the customer to the logged-out storefront | Medium | UI | S03 r12 |
| SC-01-12 | Spaces around the email are ignored at login, and spaces in the password are treated as characters | Low | UI, negative, data-driven | S03 r18, r19 |
| SC-01-13 | Remember me keeps the customer logged in after the browser is closed and reopened | Low | UI | Planned |

## 4. F-02 Catalog navigation and search

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-02-01 | Searching for a full product name returns that product | Medium | UI | S01 r4 |
| SC-02-02 | Searching for part of a product name returns the matching products | Medium | UI | S01 r5 |
| SC-02-03 | Searching for a keyword that matches nothing shows the "no products" message | Medium | UI, negative | S01 r6 |
| SC-02-04 | Searching with an empty box shows an alert and does not run a search | Medium | UI, negative | S01 r7 |
| SC-02-05 | Searching with fewer than 3 characters shows the minimum length message | Medium | UI, negative | S02 r1 |
| SC-02-06 | Search text containing HTML tags is shown as plain text and not interpreted | Medium | UI, negative | S01 r8 |
| SC-02-07 | Autocomplete suggestions appear while typing in the search box | Low | UI | S01 r4 |
| SC-02-08 | Sorting a product list reorders the products according to the selected option | Medium | UI | S01 r2 |
| SC-02-09 | Clicking a product tag lists only the products with that tag | Low | UI | S01 r3 |
| SC-02-10 | Top menu categories lead to their subcategories and product lists | Medium | UI | S01 r1 |

## 5. F-03 Shopping cart

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-03-01 | Adding a product shows a confirmation and the product appears in the cart | High | UI, smoke | S02 r18, r19 |
| SC-03-02 | Adding the same product again increases the quantity on the existing cart line | High | UI | S02 r22 |
| SC-03-03 | The cart header count equals the sum of all line quantities | Medium | UI | S02 r23, r24 |
| SC-03-04 | Changing a line quantity updates the sub-total | High | UI | S02 r20 |
| SC-03-05 | Setting a line quantity to 0 removes the line | Medium | UI | S02 r2, r21 |
| SC-03-06 | A negative quantity is rejected with a message | High | UI, negative | S02 r3 |
| SC-03-07 | Non-numeric and decimal quantities are not accepted | Medium | UI, negative, data-driven | S02 r4, r6, r7 |
| SC-03-08 | A quantity below a product's minimum order shows the minimum quantity message | High | UI, negative | S02 r8, r9 |
| SC-03-09 | A quantity above the maximum allowed shows the maximum quantity message | High | UI, negative | S02 r11 |
| SC-03-10 | Quantities at and around the minimum and maximum limits behave correctly | High | UI, data-driven | S02 r8, r11 |
| SC-03-11 | The cart sub-total equals the sum of price times quantity over all lines | High | UI | S02 r20, r23 |
| SC-03-12 | The shipping estimate lists the available shipping methods for the selected country and state | Medium | UI | S02 r13 to r15 |

## 6. F-04 Guest checkout

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-04-01 | A guest completes checkout with Check / Money Order and receives an order number | High | UI, smoke | S02 r26 to r34 |
| SC-04-02 | Leaving required billing fields empty blocks the checkout | High | UI, negative | S02 r27 |
| SC-04-03 | The confirm step shows the cart contents, addresses, shipping method and totals matching the cart | High | UI | S02 r33 |
| SC-04-04 | The order total equals the sum of price times quantity plus shipping and tax | High | UI, database | S02 r33, r35 |
| SC-04-05 | The order details page shows status Pending and the same data as the confirm step | High | UI | S02 r35 |
| SC-04-06 | Credit card payment with invalid card details is rejected with a message | Medium | UI, negative | S02 r31 |
| SC-04-07 | Billing details entered during checkout are kept when the customer goes back | Medium | UI | S02 r29 |
| SC-04-08 | Checkout cannot continue unless the terms of service are accepted | High | UI, negative | Planned |

## 7. F-05 Registered customer checkout

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-05-01 | A registered customer completes checkout with Check / Money Order and receives an order number | High | UI, smoke | S03 r25, r27 |
| SC-05-02 | A new order appears in My account > Orders with status Pending and the correct total | High | UI | S03 r28 |
| SC-05-03 | Addresses from a previous order can be selected on a later checkout | Medium | UI | S03 r26 |
| SC-05-04 | A customer sees only their own orders in My account > Orders | High | UI | S03 r30 |
| SC-05-05 | The stored order total equals the sum of price times quantity plus shipping and tax | High | UI, database | S03 r27 |
| SC-05-06 | The order time shown to the customer matches the time shown in the admin area | Low | UI | S03 r29 |

## 8. F-06 Order processing in the admin area

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-06-01 | A new order appears in the admin order list with status Pending, payment Pending and shipping Not yet shipped | High | UI | S02 r37 |
| SC-06-02 | The admin changes the order status to processing, complete and cancelled | High | UI | S02 r39 |
| SC-06-03 | Marking an order as paid changes its payment status | High | UI | S02 r38 |
| SC-06-04 | Adding a shipment to an order changes its shipping status | High | UI | S02 r44 |
| SC-06-05 | The admin cancels an order | Medium | UI | S02 r38 |
| SC-06-06 | The order details in the admin match what the customer entered at checkout | High | UI | S02 r35, r37 |
| SC-06-07 | Editing the quantity of an ordered item updates the order total | High | UI, database | S02 r46 |
| SC-06-08 | Adding a product to an existing order is reflected in the order total | Medium | UI, database | S02 r45 |
| SC-06-09 | The order data stored in the database matches the order shown in the admin | High | Database | S02 r35, r37 |

## 9. F-07 Admin product management

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-07-01 | Searching the admin product list by name returns the matching products | Medium | UI | S04 r6 |
| SC-07-02 | Saving a product without a name is rejected with the "Please provide a name." message | Medium | UI, negative | S04 r7 |
| SC-07-03 | A product created in the admin area appears in the storefront and can be added to the cart | High | UI, integration | S04 r8, r9 |
| SC-07-04 | Editing a product price in the admin area is reflected in the storefront | High | UI, integration | S04 r10 |
| SC-07-05 | A negative product price is rejected and not saved as 0.00 | High | UI, negative | S04 r11 |
| SC-07-06 | The price field does not accept letters | Low | UI, negative | S04 r12 |
| SC-07-07 | Deleting a product removes it from the admin list and the storefront after confirmation | Medium | UI | S04 r13 |
| SC-07-08 | The product list shows picture, name, SKU, price, stock quantity and published status | Low | UI | S04 r5 |
| SC-07-09 | The stock quantity of a product decreases by the ordered quantity when an order is placed | Medium | UI, database | Planned |

## 10. F-08 Admin customer management

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-08-01 | The customer list shows the registered customers | Medium | UI | S04 r14 |
| SC-08-02 | Searching the customer list by email returns the matching customer | Medium | UI | S04 r17 |
| SC-08-03 | The administrator can open a customer and see the editable details | Medium | UI | S04 r15 |
| SC-08-04 | The customer page lists the orders of that customer | Medium | UI | S04 r16 |
| SC-08-05 | Changes made to a customer by the administrator, such as the name, are saved | Medium | UI | Planned |
| SC-08-06 | A customer marked as not active cannot log in to the storefront | Medium | UI, negative | Planned |

## 11. F-09 Roles and access control

| ID | Scenario | Priority | Type | Source |
| --- | --- | --- | --- | --- |
| SC-09-01 | A guest who opens the admin address does not see any admin content | High | UI, negative | S03 r20; S04 r1, r18 |
| SC-09-02 | A registered customer who opens the admin address does not see the admin area | High | UI, negative | S03 r21 |
| SC-09-03 | A customer who opens the address of another customer's order does not see any order information | High | UI, negative | S03 r23, r31, r32 |
| SC-09-04 | The administrator can log in and reach the admin dashboard | High | UI, smoke | S04 r2 |
| SC-09-05 | The admin pages for orders, products and customers are not shown to a guest or a registered customer | High | UI, negative | S04 r18, r19 |
| SC-09-06 | Logging in to the admin area with a wrong password is rejected with the credentials message | High | UI, negative | S04 r4 |
| SC-09-07 | Logging out of the admin area returns to the storefront | Medium | UI | S04 r3 |

## 12. Coverage summary

| Feature | Scenarios | Planned only |
| --- | --- | --- |
| F-01 Registration and login | 13 | 1 |
| F-02 Catalog navigation and search | 10 | 0 |
| F-03 Shopping cart | 12 | 0 |
| F-04 Guest checkout | 8 | 1 |
| F-05 Registered customer checkout | 6 | 0 |
| F-06 Order processing in the admin area | 9 | 0 |
| F-07 Admin product management | 9 | 1 |
| F-08 Admin customer management | 6 | 2 |
| F-09 Roles and access control | 7 | 0 |
| Total | 80 | 5 |