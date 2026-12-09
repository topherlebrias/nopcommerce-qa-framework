# Test Strategy

## 1. Document control

| Item | Value |
| --- | --- |
| Project | Enterprise E-Commerce Quality Engineering Framework |
| Application under test | nopCommerce 4.90.3 |
| Author | Christopher Lebrias |
| Version | 0.1 |
| Date | 2026-12-09 |
| Status | Draft |

## 2. Purpose

This document defines the approach for testing nopCommerce, an open-source e-commerce platform. It describes what is tested, which test types and levels are used, how the test environment is set up and how results are reported. It is the basis for the test plan, test scenarios and automation framework.

## 3. Scope

### 3.1 In scope

| Module | Coverage |
| --- | --- |
| Authentication | Registration, login, logout |
| Catalog | Navigation, search, sorting, filtering |
| Shopping cart | Add, update, remove, totals |
| Checkout | Guest and registered customer checkout, Check / Money Order payment |
| Order lifecycle | Order creation in the storefront and processing in the admin area |
| Admin operations | Product management, customer management, order management |
| Roles and permissions | Guest, registered customer, administrator |
| Access control | Checks that guests and customers cannot reach admin functions or other customers' data |

### 3.2 Out of scope

- Performance, load and security penetration testing
- Real payment gateways and card processing
- Forums, blogs, news and other community features
- Multi-vendor and multi-store configurations
- Native mobile applications

## 4. Test levels and types

| Level or type | Purpose | Approach |
| --- | --- | --- |
| UI testing | Verify user-facing workflows | Automated with Playwright and Pytest using the Page Object Model |
| API testing | Verify service behavior without the UI, and prepare test data | Playwright API request context |
| Database validation | Verify that business actions are stored correctly | SQL queries against PostgreSQL |
| Smoke testing | Confirm the build is usable before deeper testing | Small suite, run on every push |
| Regression testing | Confirm existing behavior still works after changes | Full automated suite, run nightly and on pull requests |
| Negative testing | Verify error handling and input validation | Invalid, boundary and missing input |
| Data-driven testing | Run one scenario against many inputs | Pytest parametrization |
| Exploratory testing | Learn the application and find test ideas | Time-boxed manual sessions, recorded in docs/exploration |

## 5. Risk-based approach

Testing effort is prioritized by risk, so the areas where a failure costs the business the most are covered first and most deeply. Priority is derived from the likelihood of a failure and its impact on the business.

### 5.1 Risk register

| ID | Risk | Likelihood | Impact | Priority | Test focus |
| --- | --- | --- | --- | --- | --- |
| R1 | Incorrect order amounts (price, quantity, shipping, tax, totals) | Medium | High | High | Verify totals in cart, checkout, order details, admin and database; boundary quantities |
| R2 | Unauthorized access to admin functions or to other customers' orders | Medium | High | High | Role-based access checks for guest, customer and administrator |
| R3 | Checkout cannot be completed | Medium | High | High | Full guest and registered checkout in the smoke suite |
| R4 | Invalid input accepted or mishandled (quantities, addresses, search) | High | Medium | Medium | Negative, boundary and data-driven tests |
| R5 | Admin edits leave an order inconsistent (observed: total not updated after a quantity change) | Medium | Medium | Medium | Admin order edit scenarios with database validation |
| R6 | Account and session handling errors (login, logout, session expiry) | Medium | Medium | Medium | Authentication tests |

### 5.2 Effect on test priority

| Priority | Treatment |
| --- | --- |
| High | Automated first, included in the smoke suite where possible, covered at UI, API and database level |
| Medium | Automated in the regression suite |
| Low | Covered by exploratory testing, automated if time allows |

The risk register is reviewed after each exploratory session and after each significant defect.