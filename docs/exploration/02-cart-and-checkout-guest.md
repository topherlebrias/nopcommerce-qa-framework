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
| Browser | |

## Areas covered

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

## Defect candidates

| # | Summary | Steps to reproduce | Expected | Actual |
| --- | --- | --- | --- | --- |
| 1 | Shipping estimate accepts invalid zip codes | 1. Open Lenovo IdeaCentre. 2. Open the "Ship to" dialog. 3. Choose Philippines, Metro Manila. 4. Enter "asdsadsad" as zip. 5. Click Apply | Invalid zip code is rejected or flagged (to be confirmed against the documentation) | Shipping options are listed as for a valid zip |

## Questions
- Why do non-numeric and decimal quantities (abc, 2.5, s4) give no message and no change? Is the silent rejection intended?
- What exactly happens when the quantity is exactly 10000, and at 10001?
- Do the shipping options and prices ever change by country, state or zip, or are they fixed in the default setup?
- Why does the review area show "Was this review helpful? Yes No (0/0)" when no review is visible?
- Does the quantity change save by itself, or only after clicking an "Update shopping cart" button?
- Is it by design that the header count shows total quantity (14) and not the number of distinct products (2)?
- What do the Sub-Total and Total show on the cart page, and do shipping or tax lines appear before checkout?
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