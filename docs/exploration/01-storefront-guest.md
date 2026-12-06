# Exploratory Testing Session 01: Storefront as Guest

## Charter

Explore the public storefront as a guest customer to understand the catalog, search, product pages, cart and checkout, and to identify test candidates and defects.

## Session details

| Item | Value |
| --- | --- |
| Application | nopCommerce 4.90.3 (local Docker instance) |
| URL | http://localhost:8080 |
| Role | Guest (private window, not logged in) |
| Tester | Christopher Lebrias |
| Date | 2026-12-06 |
| Time box | 30 minutes |
| Browser | Brave 1.100.62 |

## Areas covered
- Navigation (partial: Computers category and popular tags)
- Search

## Observations

| # | Area | Action | Observed result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigation | Clicked "Computers" in top menu | Shows subcategories Desktops, Notebooks, Software; no products listed directly | It shows all the clickable subcategories|
| 2 | Navigation | Opened Computers > Desktops | 3 products listed; "Sort by" has 6 options and tried it all |The Sort feature is working|
| 3 | Navigation | Scrolled down to Popular tags and clicked "nice" | 4 products listed | No identification why is categorized as "nice"|
| 4 | Search | Typed a product name in the search box | A suggestion list appears while typing; searching shows the matching product | Autocomplete present |
| 5 | Search | Searched for the first letters "app" | All products whose names start with "app" are listed |3 items listed |
| 6 | Search | Searched for "zzz" | Message: "No products were found that matched your criteria." | no item listed|
| 7 | Search | Clicked Search with the box empty | Browser alert from localhost: "Please enter some search keyword" | Alert dialog, not text on the page |
| 8 | Search | Searched for the text `<b>test</b>` | Same message as "zzz": "No products were found that matched your criteria."; markup not shown as bold, no error | no items listed|

## Defect candidates

| # | Summary | Steps to reproduce | Expected | Actual |
| --- | --- | --- | --- | --- |

## Questions

- Why is a product tag named "nice" shown under Popular tags, and how are products assigned to it?
- Does a search for "app" also find products where "app" appears in the middle of the name, or only at the start?


## Test ideas## Test ideas

- Search with a full product name returns that product
- Search with a partial name returns matching products
- Search with a keyword that matches nothing shows the "no products" message
- Search with an empty box shows the alert and does not navigate
- Autocomplete suggestions appear while typing
- Search with HTML tags returns the "no products" message and does not render the markup
- Sorting a product list changes the order as the selected option says
- Clicking a product tag lists only products carrying that tag