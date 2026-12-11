# Test Scenarios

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

- Scenario IDs follow SC-<feature number>-<sequence>. The feature number refers to the feature IDs in the test plan (F-01 to F-09).
- Source refers to the row of the exploratory session notes the scenario comes from, for example S02 r11 is row 11 of session 02. "Planned" means the behavior has not been explored yet.
- Priority follows the test plan.

## 3. F-02 Catalog navigation and search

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

## 4. F-03 Shopping cart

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

## 5. F-04 Guest checkout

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

## 6. F-06 Order processing in the admin area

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

## 7. Features still to be covered

Scenarios for F-01, F-05, F-07, F-08 and F-09 will be added after exploratory session 03.