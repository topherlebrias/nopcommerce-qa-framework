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
| Browser | |

## Areas covered

- Registration
- Login and logout

Not covered yet in this session: registered customer checkout, access control.

## Observations

| # | Area | Action | Observed result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Registration | Opened the Register page | Sections: Your Personal Details (gender radio buttons Male and Female, First name, Last name, Email), Company Details (Company name), Newsletter checkbox, Your Password (Password, Confirm password), Register button | |
| 2 | Registration | Clicked Register with all fields empty | Page jumps to Your Personal Details; red "required" messages shown on the text fields except Company name | Not confirmed whether the password fields also show a message |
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
| 13 | Authentication | Logged in with a registered email and a wrong password | "Login was unsuccessful. Please correct the errors and try again." and "The credentials provided are incorrect" | Confirm the wrong-email-with-right-password case gives the same message |
| 14 | Authentication | Logged in with a correctly formatted email and an empty password | "Login was unsuccessful. Please correct the errors and try again." and "No customer account found" | Confirm whether this email was registered |
| 15 | Authentication | Clicked Log in with both fields empty | Message: "Please enter your email" | |
| 16 | Authentication | Logged in with correct credentials | Header shows My account and Log out instead of Register and Log in; the dashboard opens | Confirm which page opens |
| 17 | Authentication | Ticked Remember me, logged in, clicked Log out and returned to the login page | Login form is empty and the credentials must be entered again | See Questions |
| 18 | Authentication | Logged in with extra spaces before the email | Login succeeds | Spaces around the email seem to be ignored; confirm |
| 19 | Authentication | Logged in with a correct email and a password with extra spaces added | "Login was unsuccessful. Please correct the errors and try again." and "The credentials provided are incorrect" | Spaces in a password count as characters |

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