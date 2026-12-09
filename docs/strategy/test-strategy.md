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