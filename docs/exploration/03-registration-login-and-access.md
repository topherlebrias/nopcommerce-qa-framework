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

Not covered yet in this session: login, logout, registered customer checkout, access control.

## Observations

| # | Area | Action | Observed result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Registration | Opened the Register page | Sections: Your Personal Details (gender radio buttons Male and Female, First name, Last name, Email), Company Details (Company name), Newsletter checkbox, Your Password (Password, Confirm password), Register button | |
| 2 | Registration | Clicked Register with all fields empty | Page jumps to Your Personal Details; red "required" messages shown on the text fields except Company name | Not confirmed whether the password fields also show a message |
| 3 | Registration | Registered with a first name that looks like an email address, a last name containing letters and digits, and a valid email | Registration succeeds; no confirmation page or message was displayed | Free text is accepted in the name fields; see Questions |
| 4 | Registration | Registered again with the same email | Message: "The specified email already exists" | |
| 5 | Registration | Entered an email without the @ sign | Message: "Please enter a valid email address." | |
| 6 | Registration | Entered an email with an unusual long domain ending | Accepted; the account was registered | Syntax is valid, so this may be by design |
| 7 | Registration | Entered a password of 3 characters | Message: "Password must meet the following rules: must have at least 6 characters and not greater than 64 characters" | |
| 8 | Registration | Entered a password longer than 64 characters | Same message as row 7 | |
| 9 | Registration | Entered a different value in Confirm password | Message: "The password and confirmation password do not match." | |

## Defect candidates

| # | Summary | Steps to reproduce | Expected | Actual |
| --- | --- | --- | --- | --- |
| | None identified so far | | | |

## Questions

- After clicking Register with valid data, which page is shown, and is the customer logged in automatically (is the account email or "Log out" visible in the header)?
- Are the limits exactly 6 and 64 characters for the password (is 6 accepted, is 5 rejected, is 64 accepted, is 65 rejected)?
- Is the duplicate email check case-insensitive?
- Is the Newsletter checkbox ticked by default?

## Test ideas

- A visitor registers with valid details and the account is created
- Registration with empty required fields shows a message for each field
- Registration with an email that already exists is rejected
- Registration with an invalid email format is rejected
- Password length boundaries: 5, 6, 64 and 65 characters
- Password and confirmation password must match