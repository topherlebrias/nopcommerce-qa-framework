# Test Strategy

## 1. Document control

| Item | Value |
| --- | --- |
| Project | Enterprise E-Commerce Quality Engineering Framework |
| Application under test | nopCommerce 4.90.3 |
| Author | Christopher Lebrias |
| Version | 1.0 |
| Date | 2026-12-11 |
| Status | Final |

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
| R5 | Admin edits leave an order inconsistent (observed in exploratory session 02: order total unchanged after an item quantity change) | Medium | High | High | Admin order edit scenarios with database validation |
| R6 | Account and session handling errors (login, logout, session expiry) | Medium | Medium | Medium | Authentication tests |

### 5.2 Priority matrix

Priority is determined from likelihood and impact using the matrix below.

| Likelihood \ Impact | Low | Medium | High |
| --- | --- | --- | --- |
| High | Medium | Medium | High |
| Medium | Low | Medium | High |
| Low | Low | Low | Medium |

### 5.3 Effect on test priority

| Priority | Treatment |
| --- | --- |
| High | Automated first, included in the smoke suite where possible, covered at UI, API and database level |
| Medium | Automated in the regression suite |
| Low | Covered by exploratory testing, automated if time allows |

The risk register is reviewed after each exploratory session and after each significant defect.

## 6. Test environments

| Environment | Purpose | Configuration |
| --- | --- | --- |
| Local | Test development and debugging | nopCommerce 4.90.3 and PostgreSQL 17 in Docker Compose on the tester's machine; storefront at http://localhost:8080, database exposed on localhost port 5433 |
| CI | Automated execution on every push and pull request | GitHub Actions runner starting the same Docker Compose stack (planned) |

### 6.1 Environment rules

- The environment is defined in docker/docker-compose.yml and can be rebuilt from the repository.
- The application version is pinned. Test results are only comparable between runs of the same version.
- Settings such as URLs, ports and credentials are read from environment variables. The repository contains only .env.example, never real values.
- The public nopCommerce demo is used for manual exploration only. It is shared and reset periodically, so automated tests do not run against it.

### 6.2 Browsers

| Phase | Browsers |
| --- | --- |
| Initial development and CI | Chromium |
| Cross-browser stage | Chromium, Firefox and WebKit |

## 7. Test data management

### 7.1 Principles

- Each test creates the data it needs and does not depend on data left by another test or on a specific run order.
- All data is synthetic. No real names, emails, addresses or payment details are used, because the repository is public.
- Values that must be unique, such as customer emails, are generated for each test run.
- Data is created through the quickest reliable route (HTTP requests or database setup where the application supports it), and through the UI only when the UI itself is what is being tested.
- The administrator credentials come from environment variables.

### 7.2 Data categories

| Category | Source | Notes |
| --- | --- | --- |
| Administrator account | Environment variables | Created during installation of the test environment |
| Registered customers | Generated per test | Unique email, fixed test password from configuration |
| Products | Sample catalog installed with the application | For example, Apple MacBook Pro with a minimum order quantity of 2 |
| Addresses | Static files in the test_data folder | Synthetic values |
| Payment | Check / Money Order only | Card payments are out of scope |
| Orders | Created by the test that needs them | Existing orders are never reused |

### 7.3 Baseline and reset

The baseline is a fresh installation with the sample catalog. If the data becomes inconsistent, the environment is rebuilt from the compose file and reinstalled.

## 8. Entry and exit criteria

### 8.1 Entry criteria

- The test environment is running from docker/docker-compose.yml and the storefront and admin area respond.
- The application version matches the pinned version in the compose file.
- Configuration is provided through environment variables.
- The smoke suite passes before the regression suite is executed.

### 8.2 Exit criteria

- All smoke tests pass.
- All High priority scenarios are automated and executed.
- Every failed test has been analyzed and classified as an application defect, a test defect or an environment issue.
- No Critical or High severity defect remains open without a documented decision.
- The test summary report is produced and test evidence is stored.

## 9. Defect management

nopCommerce is a third-party product, so defects are documented and classified but not fixed by this project. Behavior that matches the documented design is recorded as "by design" and is not reported as a defect.

### 9.1 Severity

| Severity | Definition |
| --- | --- |
| Critical | Core flow blocked (for example checkout cannot be completed) or incorrect money amounts are stored |
| High | Major function fails, or access control is bypassed, with no workaround |
| Medium | Function fails but a workaround exists, or incorrect handling of invalid input |
| Low | Cosmetic issue or minor inconvenience |

### 9.2 Lifecycle

New, Confirmed, Retested, Closed. A report can also end as Rejected (not reproducible or by design) or be Reopened if a retest fails.

### 9.3 Defect report content

Each report has an ID (BUG-001 and so on), a title, the environment and version, steps to reproduce, expected result, actual result, severity, evidence (screenshot or trace) and status. Reports are stored in docs/defects.

## 10. Tools, automation approach and reporting

### 10.1 Tools

| Area | Tool |
| --- | --- |
| Language | Python |
| Browser and API automation | Playwright for Python |
| Test runner | Pytest with pytest-playwright |
| Database access | PostgreSQL and a Python database driver |
| Reports | pytest-html and Allure |
| Version control | Git and GitHub |
| CI/CD | GitHub Actions |
| Environment | Docker and Docker Compose |

### 10.2 Automation approach

- Page Object Model separates page interaction from test logic.
- Tests are independent and create their own data.
- Waiting relies on Playwright auto-waiting and explicit conditions, not fixed delays.
- Pytest markers group tests: smoke, regression, api, db and negative.
- Failed UI tests keep a screenshot and a Playwright trace.
- Test code follows a consistent naming convention and is reviewed through pull requests.

### 10.3 Reporting and deliverables

- Test results are produced as HTML and Allure reports after each run.
- Screenshots and traces of failed tests are stored as CI artifacts.
- QA documents are kept in the docs folder: test plan, scenarios, test cases, traceability matrix, defect reports, execution report and summary report.

## 11. Assumptions and open decisions

| ID | Item | Status |
| --- | --- | --- |
| A1 | Core nopCommerce has no REST API. API tests will use the official Web API plugin if its license allows use in a local test environment; otherwise they will use the storefront HTTP endpoints. | Open, to be decided before the API test phase |
| A2 | Database validation depends on the nopCommerce schema in PostgreSQL. Tables are inspected before any query is written. | Open |
| A3 | Cross-browser execution is added after the Chromium suite is stable. | Planned |
| A4 | A fresh nopCommerce installation currently needs the installation wizard. CI will need the installation scripted or a prepared database. | Open |