# Exploratory Testing Session 03: Registration, Login and Access Control

## Charter

Explore customer registration, login, logout and the checkout of a registered customer, and check which areas a guest and a registered customer can reach, to identify test candidates and defects.

## Session details

| Item | Value |
| --- | --- |
| Application | nopCommerce 4.90.3 (local Docker instance) |
| URL | http://localhost:8080 |
| Role | Guest, then registered customer (private window) |
| Tester | Christopher Lebrias |
| Date | 2026-12-11 |
| Time box | 25 minutes |
| Browser | Brave 1.100.62 |

## Areas covered

- Registration
- Login and logout
- Access control: admin address and another customer's order, as guest and as registered customer
- Registered customer checkout and the customer's order list

## Observations

| # | Area | Action | Observed result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Registration | Opened the Register page | Sections: Your Personal Details (gender radio buttons Male and Female, First name, Last name, Email), Company Details (Company name), Newsletter checkbox, Your Password (Password, Confirm password), Register button | |
| 2 | Registration | Clicked Register with all fields empty | Page jumps to Your Personal Details; red "required" messages shown on the text fields except Company name | Not verified whether the password fields also show a message |
| 3 | Registration | Registered with a first name that looks like an email address, a last name containing letters and digits, and a valid email | Page "Your registration completed" with a Continue button | Free text is accepted in the name fields |
| 4 | Registration | Registered again with the same email | Message: "The specified email already exists" | |
| 5 | Registration | Entered an email without the @ sign | Message: "Please enter a valid email address." | |
| 6 | Registration | Entered an email with an unusual long domain ending | Accepted; the account was registered | Syntax is valid, so this may be by design |
| 7 | Registration | Entered a password of 3 characters | Message: "Password must meet the following rules: must have at least 6 characters and not greater than 64 characters" | |
| 8 | Registration | Entered a password longer than 64 characters | Same message as row 7 | |
| 9 | Registration | Entered a different value in Confirm password | Message: "The password and confirmation password do not match." | |
| 10 | Registration | Clicked Continue on the registration completed page | Customer is logged in; header shows My account and Log out | |
| 11 | Registration | Registered with a password of six spaces followed by one letter | Registration succeeds | Meets the 6 to 64 character rule; see Questions |
| 12 | Authentication | Clicked Log out | Returns to the storefront in its logged-out layout; no message or notification | |
| 13 | Authentication | Logged in with a registered email and a wrong password | "Login was unsuccessful. Please correct the errors and try again." and "The credentials provided are incorrect" | |
| 14 | Authentication | Logged in with a correctly formatted email and an empty password | "Login was unsuccessful. Please correct the errors and try again." and "No customer account found" | Not verified whether this email was registered |
| 15 | Authentication | Clicked Log in with both fields empty | Message: "Please enter your email" | |
| 16 | Authentication | Logged in with correct credentials | Header shows My account and Log out instead of Register and Log in; the main page opens | |
| 17 | Authentication | Ticked Remember me, logged in, clicked Log out and returned to the login page | Login form is empty and the credentials must be entered again | See Questions |
| 18 | Authentication | Logged in with extra spaces before the email | Login succeeds | Spaces around the email appear to be ignored |
| 19 | Authentication | Logged in with a correct email and a password with extra spaces added | "Login was unsuccessful. Please correct the errors and try again." and "The credentials provided are incorrect" | Spaces in a password count as characters |
| 20 | Access control | Typed the admin address in the address bar while logged out | Redirected to /login?returnUrl=%2Fadmin; page "Welcome, Please Sign In!" with New Customer and Returning Customer sections, password show/hide icon, Remember me and Forgot password | Admin area not shown |
| 21 | Access control | Typed the admin address while logged in as the test customer | Redirected to the login page with returnUrl=/admin; message "You are already logged in as the test customer's name and email. You may log in with another account." | Admin area not shown; the customer stays logged in |
| 22 | Access control | Entered the customer's own credentials on that login page while already logged in | Same "already logged in" message; nothing changes | |
| 23 | Access control | Typed /orderdetails/6 while logged in as the test customer (order 6 was placed by a guest) | Redirected to /login?returnUrl=%2Forderdetails%2F6 with the same "already logged in" message | Order details not shown |
| 24 | Login page | Read the text at the bottom of the login page | Placeholder text: "Put your login / registration information here. You can edit this in the admin site." | Default content, editable in the admin |
| 25 | Checkout (registered) | Logged in as the test customer, added a product and started checkout | Checkout steps are the same as for a guest: billing address, shipping, payment, confirm | Not verified whether a "Checkout as guest" option is shown to a logged-in customer |
| 26 | Checkout (registered) | Reached the billing and shipping address step on a second checkout | A dropdown offers the addresses used in the previous order; selecting one fills in the details | Not verified whether the dropdown also appears on the first checkout |
| 27 | Checkout (registered) | Placed two orders with Check / Money Order | Order 7 (2 x Apple MacBook Pro, $3,600.00) and order 8 (1 x Lenovo IdeaCentre, $500.00) created | Order numbers continue from the guest order 6 |
| 28 | Customer orders | Opened My account > Orders | Both orders listed, newest first: order 8 ($500.00, Pending, 12/11/2026 5:07:36 AM) and order 7 ($3,600.00, Pending, 12/11/2026 5:04:58 AM); each has a Details button | |
| 29 | Customer orders | Compared the order times with the local time | Times are 8 hours behind the local time (5:07 AM shown at about 1:07 PM) | Same offset seen in the admin; the shop seems to display UTC |
| 30 | Customer orders | Registered a second customer and opened My account > Orders | The order list is empty | Correct: the second customer has no orders |
| 31 | Access control | Typed /orderdetails/7 (an order of another customer) while logged in as the second customer, in a single private window | Redirected to /login?returnUrl=%2Forderdetails%2F7; only the login page and the "already logged in" message with the second customer's name are shown; no order information | Access control works for this case |
| 32 | Access control | Typed /orderdetails/8 while logged in as the second customer | Same redirect to the login page; no order information | |

## Defect candidates

| # | Summary | Steps to reproduce | Expected | Actual |
| --- | --- | --- | --- | --- |
| | None identified so far | | | |

## Questions

- Are the limits exactly 6 and 64 characters for the password (is 6 accepted, is 5 rejected, is 64 accepted, is 65 rejected)?
- Is the duplicate email check case-insensitive?
- Is the Newsletter checkbox ticked by default?
- Does Remember me keep the customer logged in after the browser is closed and reopened without logging out?
- Is it by design that spaces around the email are ignored but spaces in the password are kept?
- Should a password made mostly of spaces be accepted, and is this controlled by a password policy setting in the admin?
- Is it by design that a customer who opens a restricted address sees a login page saying they are already logged in, instead of an access denied message?
- Can the administrator log in through the same login page and then reach the admin area?
- Does a logged-in customer see the "Checkout as guest" option?
- Does the saved-address dropdown appear on the first checkout, or only after a previous order?
- Are order times displayed in UTC, and can a customer or the admin change the time zone?

## Test ideas

- A visitor registers with valid details, sees the registration completed page and is logged in after Continue
- Registration with empty required fields shows a message for each field
- Registration with an email that already exists is rejected
- Registration with an invalid email format is rejected
- Password length boundaries: 5, 6, 64 and 65 characters
- Password and confirmation password must match
- Login with valid credentials shows My account and Log out in the header
- Login with a wrong password shows the credentials message
- Login with an unregistered email shows the "No customer account found" message
- Login with empty fields shows the email required message
- Logging out returns the customer to the logged-out storefront
- Login with spaces around the email succeeds, login with spaces in the password fails
- A guest opening the admin address is redirected to the login page
- A registered customer opening the admin address does not see the admin area
- A registered customer opening the details of another customer's order does not see the order
- The administrator can log in and reach the admin area
- A registered customer completes checkout with Check / Money Order and receives an order number
- A new order appears in My account > Orders with status Pending and the correct total
- Addresses from a previous order can be selected on a later checkout
- A customer sees only their own orders in My account > Orders
- A customer who opens the address of another customer's order does not see any order information