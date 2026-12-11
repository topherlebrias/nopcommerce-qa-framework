# Exploratory Testing Session 02: Cart and Checkout as Guest

## Charter

Explore the product page, shopping cart and guest checkout flow to understand the order creation process and identify test candidates and defects.

## Session details

| Item | Value |
| --- | --- |
| Application | nopCommerce 4.90.3 (local Docker instance) |
| URL | http://localhost:8080 |
| Role | Guest (private window, not logged in) |
| Tester | Christopher Lebrias |
| Date | 2026-12-09 |
| Time box | 20 minutes |
| Browser | Brave 1.100.62 |

## Areas covered

- Product page: fields, quantity validation, shipping estimate
- Cart: add, update, remove, header count
- Guest checkout through order confirmation, with Check / Money Order
- Admin order list and order details

Not covered in this session: registered customer checkout, discount codes, gift cards, product reviews, shipments in detail, order cancellation by the customer.


## Observations

| # | Area | Action | Observed result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Search (follow-up to Session 01) | Searched with 2 characters | Message: "Search term minimum length is 3 characters" | Different from the empty-box alert seen in Session 01 |
| 2 | Cart | Entered quantity 0 for Apple iPhone 16 128GB | Item is removed | |
| 3 | Cart | Entered quantity -1 for Apple iPhone 16 128GB | Message: "This product is required in the quantity of 0" | Confirm exact wording |
| 4 | Cart | Entered "abc" as quantity for Apple iPhone 16 128GB | No message, no change | |
| 5 | Cart | Entered 100 as quantity for Apple iPhone 16 128GB | Amount is multiplied by 100 | |
| 6 | Cart | Entered 2.5 as quantity for Apple iPhone 16 128GB | No message, no change | |
| 7 | Cart | Entered "s4" as quantity for Apple iPhone 16 128GB | No message, no change | |
| 8 | Cart | Entered 1 as quantity for Apple MacBook Pro (minimum order 2) | Red label: "The minimum quantity allowed for purchase is 2." | |
| 9 | Cart | Entered -2 as quantity for Apple MacBook Pro | Same red label as row 8 | |
| 10 | Cart | Entered 2.5 as quantity for Apple MacBook Pro | No message, quantity returns to the default of 2 | |
| 11 | Cart | Entered 100000 as quantity for Apple MacBook Pro | Message: "The maximum quantity allowed for purchase is 10000." | |
| 12 | Product page | Opened Lenovo IdeaCentre | Price $500.00; picture; no short description; quantity box; buttons: Add to cart, Add to wishlist, Compare, Email a friend; reviews section | |
| 13 | Product page | Opened the shipping dialog ("Ship to") on Lenovo IdeaCentre before entering anything | Shipping Method table shows options for shipping. | |
| 14 | Product page | Entered Philippines, Metro Manila and zip "asdsadsad", then Apply | Options listed: Ground (-, $0.00), Next Day Air (-, $0.00), 2nd Day Air (-, $0.00), Pickup (-, $1.99) | Letters accepted as a zip code |
| 15 | Product page | Repeated with zip "1116" and with a 26-digit number | Same four options and prices as row 14 | Result does not change with the zip code |
| 16 | Product page | Opened Apple MacBook Pro | Price $1,800.00; picture; short description; quantity box with minimum 2 and default 2, editable; buttons: Add to cart, Add to wishlist, Compare, Email a friend; reviews section | |
| 17 | Product page | Looked at the reviews section on both products | Shows "Was this review helpful? Yes No (0/0)" and "Only registered users can write reviews" | Guests cannot write reviews |
| 18 | Cart | Clicked Add to cart on Lenovo IdeaCentre | Green bar appears at the top: "The product has been added to your shopping cart", with a link to the cart and an X to close | The bar covers the cart button while it is showing |
| 19 | Cart | Opened the shopping cart page | Shows SKU LE_IC_600, product image, product name (clickable, opens the product page), price $500.00 and a quantity field | |
| 20 | Cart | Changed the quantity with the up and down arrows and by typing | Quantity changes and the sub-total updates automatically | |
| 21 | Cart | Set the quantity to 0 and, separately, pressed the down arrow until 0 | The product disappears from the cart | |
| 22 | Cart | Added 2 Lenovo IdeaCentre, clicked Continue shopping, then added 2 more of the same product | The cart holds one line with quantity 4 | Same product merges into one line |
| 23 | Cart | Added Apple MacBook Pro with 12 Lenovo IdeaCentre already in the cart | Header shows Shopping Cart(14): 12 plus 2, the total quantity, not the 2 distinct products | |
| 24 | Cart | Removed Lenovo IdeaCentre from the cart | Header changes to Shopping Cart(2) | |
| 25 | Cart | Scrolled to the bottom of the cart page with Apple MacBook Pro in the cart | Shows Sub-Total, Shipping, Tax, Total; terms of service checkbox; Checkout button; Estimate shipping; Request a quote; discount code box with Apply coupon; gift card box with Add gift card; gift wrapping dropdown (Yes/No, default No) | |
| 26 | Checkout | Clicked Checkout as a guest | Page "Welcome, Please Sign In!" with the option to checkout as guest | |
| 27 | Checkout | Continued as guest to the billing address step | Form fields: First name*, Last name*, Email*, Company, Country*, State / province, City*, Address 1*, Address 2, Zip / postal code*, Phone number*, Fax number | * marks required fields |
| 28 | Checkout | Filled only the required fields with dummy values and continued | Moves on to the next step | Dummy values such as "asd" and a phone of "qwe" were accepted |
| 29 | Checkout | Clicked Back to edit the billing details | The entered details are gone and the form starts empty | See defect candidate 2 |
| 30 | Checkout | Reached the shipping step | Option shown: Next Day Air ($0.00) | Confirm whether other options were listed |
| 31 | Checkout | Selected Credit Card with dummy card details | Dummy details not accepted | Record the exact message |
| 32 | Checkout | Selected Check / Money Order | Page shows mailing instructions: send a check or money order to the address shown, with a note that orders may be held up to 10 days for check clearing | Text is editable from the admin panel |
| 33 | Checkout | Reached the confirm step | Billing address, payment method, shipping address, shipping method, a product table (SKU, image, name, price, quantity not editable, total), then Sub-Total, Shipping, Tax, Total and a Confirm button | |
| 34 | Checkout | Clicked Confirm | Page "Thank you. Your order has been successfully processed!" with Order number 6 and a link to the order details | |
| 35 | Order | Opened the order details from the confirmation page | Order #6; date 2026-12-09; status Pending; total $3,600.00; Print, PDF invoice and Cancel order buttons; same address and shipping details as the confirm step | |
| 36 | Order | Looked at the bottom of the order details page | A Re-order button is shown | |
| 37 | Admin orders | Opened Sales > Orders and found order 6 | Order status Pending; Payment status Pending; Shipping status Not yet shipped; customer name shown; created 12/09/2026 5:07:06 AM; total $3,600.00; View button | Created time differs from the local time of checkout |
| 38 | Admin orders | Opened order 6 with View | Actions available: Cancel, Change status, Edit order total, Mark as paid | |
| 39 | Admin orders | Opened the Change status options | Options: pending, processing, complete, cancelled | |
| 40 | Admin orders | Opened Edit order total | Editable fields: order subtotal, subtotal discount, shipping, payment method additional fee, tax rates, tax, order discount, order total | |
| 41 | Admin orders | Looked at billing and shipping address sections | All address fields are editable | |
| 42 | Admin orders | Clicked "View address on Google Maps" on the shipping address | Map opened on a location in Quezon City, not matching the USA address entered at checkout | See Questions |
| 43 | Admin orders | Looked at the shipping method field | Free-text field; any text can be entered | |
| 44 | Admin orders | Added a shipment with tracking number and admin comment | Shipment is added | Dummy text used |
| 45 | Admin orders | Looked for a way to add products | Products from the whole catalog can be added to the order | |
| 46 | Admin orders | Edited the quantity of Apple MacBook Pro from 2 to 7 | Item quantity changes; the order total does not update automatically | See defect candidate 3 |
| 47 | Admin orders | Looked for gift wrapping settings | Gift wrapping cannot be edited | |
| 48 | Admin orders | Looked for a Save or Done button after editing | No such button; changes are saved already when returning to the order list | |

## Defect candidates

| # | Summary | Steps to reproduce | Expected | Actual |
| --- | --- | --- | --- | --- |
| 1 | Shipping estimate accepts invalid zip codes | 1. Open Lenovo IdeaCentre. 2. Open the "Ship to" dialog. 3. Choose Philippines, Metro Manila. 4. Enter "asdsadsad" as zip. 5. Click Apply | Invalid zip code is rejected or flagged (to be confirmed against the documentation) | Shipping options are listed as for a valid zip |
| 2 | Billing details are lost when going back during checkout | 1. Add a product and start a guest checkout. 2. Fill in the billing address and continue. 3. Click Back. | Entered details are kept for editing (to be confirmed against nopCommerce documentation) | Form is empty |
| 3 | Order total does not update after editing an item quantity in admin | 1. Open an order in the admin. 2. Change the quantity of the ordered product from 2 to 7. | Order total reflects the new quantity (to be confirmed against documentation) | Order total stays at the original amount |

## Questions
- Why do non-numeric and decimal quantities (abc, 2.5, s4) give no message and no change? Is the silent rejection intended?
- What exactly happens when the quantity is exactly 10000, and at 10001?
- Do the shipping options and prices ever change by country, state or zip, or are they fixed in the default setup?
- Why does the review area show "Was this review helpful? Yes No (0/0)" when no review is visible?
- Does the quantity change save by itself, or only after clicking an "Update shopping cart" button?
- Is it by design that the header count shows total quantity (14) and not the number of distinct products (2)?
- What do the Sub-Total and Total show on the cart page, and do shipping or tax lines appear before checkout?
- Is it by design that the billing form accepts clearly invalid values such as letters in the phone number and an arbitrary country-state combination?
- What exact message does the Credit Card option give for invalid card details, and are there test card numbers that are accepted?
- Which shipping options are available at checkout, and do they depend on the address?
- What are the order, payment and shipping statuses after checkout, as seen in the admin?
- Is the order total supposed to update automatically after editing an item in the admin, and is there a setting that controls it?
- Why does "View address on Google Maps" open a location in Quezon City for a USA address?
- Why does the admin show 5:07 AM as the creation time of an order placed around 1:07 PM local time? Is the admin using UTC?
- Does the shipping status change after a shipment is added, and what changes after "Mark as paid"?
- Is the shipping method field in the admin meant to be free text?


## Test ideas
- Quantity 0 removes the item from the cart
- Negative quantity is rejected with a message
- Non-numeric quantity is not accepted
- Quantity below a product's minimum order shows the minimum-quantity message
- Quantity above the maximum (10000) shows the maximum-quantity message
- Boundary values: 1, 2 and 3 around a minimum of 2, and 9999, 10000 and 10001 around the maximum
- Search with fewer than 3 characters shows the minimum-length message
- Shipping estimate lists the available shipping methods for a selected country and state
- Shipping estimate behavior with a valid zip, an invalid zip and an empty zip
- Product page shows price, quantity box and the four action buttons
- Guests see the "Only registered users can write reviews" message
- Adding the same product twice increases the quantity on the existing cart line
- Cart header count equals the sum of all line quantities
- Setting a line quantity to 0 removes it
- Removing a line updates the cart header count
- Cart sub-total equals the sum of price times quantity for all lines
- Guest can complete checkout from cart to order confirmation with Check / Money Order
- Order total equals the sum of price times quantity plus shipping and tax
- Required billing fields (marked *) block the checkout when empty
- Confirmation page shows an order number and a link to the order details
- Order details show status Pending after checkout
- Credit card payment with invalid details is rejected with a message
- The order contents on the confirm step match the cart
- Re-order and Cancel order buttons appear on the order details page
- A guest order appears in the admin order list with status Pending, payment Pending, shipping Not yet shipped
- Admin can change the order status to processing, complete and cancelled
- Mark as paid changes the payment status
- Adding a shipment to an order changes its shipping status
- Admin can cancel an order
- Order details in the admin match what the customer saw at checkout (items, addresses, total)
- Order total in the storefront order details matches the admin