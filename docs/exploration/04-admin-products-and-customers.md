# Exploratory Testing Session 04: Admin Product and Customer Management

## Charter

Explore the administrator login, product management and customer management in the admin area, and check that admin pages are not reachable without an administrator login, to identify test candidates and defects.

## Session details

| Item | Value |
| --- | --- |
| Application | nopCommerce 4.90.3 (local Docker instance) |
| URL | http://localhost:8080/admin |
| Role | Administrator, then guest and registered customer for the access checks |
| Tester | Christopher Lebrias |
| Date | 2026-12-11 |
| Time box | 20 minutes |
| Browser | Brave 1.100.62 |

## Areas covered

- Administrator login and logout
- Product list, search, creation, editing and deletion
- Customer list, search and customer details
- Admin addresses opened as a guest and as a registered customer

## Observations

| # | Area | Action | Observed result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Admin login | Opened the admin address while logged out | Storefront home page shown (address bar http://localhost:8080/) | Differs from S03 r20, where the login page was shown; to be rechecked |
| 2 | Admin login | Logged in with the administrator credentials | The admin dashboard opens | |
| 3 | Admin login | Clicked Logout in the admin header | Returns to the storefront home page (http://localhost:8080/) | |
| 4 | Admin login | Logged in with the administrator email and a wrong password | "Login was unsuccessful. Please correct the errors and try again." and "The credentials provided are incorrect" | Same wording as the storefront login (S03 r13) |
| 5 | Products | Opened Catalog > Products | Search panel: Product name, Category, Search subcategories, Manufacturer, Vendor, Warehouse, Product type, Published, Go directly to product SKU. Buttons: Add new, Bulk edit products, Download catalog as PDF, Export, Import, Delete (selected). Table columns: Picture, Product name, SKU, Price, Stock quantity, Published, Edit | |
| 6 | Products | Searched the product list for "apple" | Three products: Apple iCam (APPLE_CAM, $1,300.00, stock 10000), Apple iPhone 16 128GB (A_16_128T, $799.00, stock 10000), Apple MacBook Pro (AP_MBP_13, $1,800.00, stock 9991) | See Questions about the stock |
| 7 | Products | Clicked Add new and saved with an empty form | Product name is marked required (*); message "Please provide a name." | Only the name was found to be required |
| 8 | Products | Created a product with a name and a price of 10 | Saved; the page returns to the product list (/Admin/Product/List) | |
| 9 | Products | Searched the storefront for the new product | The product is visible and can be added to the cart | |
| 10 | Products | Changed the price to 20 and saved | The storefront shows the new price | |
| 11 | Products | Entered a negative price (-5) and saved | Saved without an error; the price shows 0.00 | See defect candidate 1 |
| 12 | Products | Typed letters in the price field | Letters cannot be entered | |
| 13 | Products | Deleted the new product | Confirmation dialog "Are you sure?" with "Are you sure you want to perform this action?"; after confirming, the product is gone and a search for it shows "No data available in table" and "No products were