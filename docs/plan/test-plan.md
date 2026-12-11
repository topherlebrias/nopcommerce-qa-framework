# Test Plan

## 1. Document control

| Item | Value |
| --- | --- |
| Project | Enterprise E-Commerce Quality Engineering Framework |
| Application under test | nopCommerce 4.90.3 |
| Author | Christopher Lebrias |
| Version | 1.0 |
| Date | 2026-12-11 |
| Status | Final |
| Related document | Test Strategy (docs/strategy/test-strategy.md) |

## 2. Introduction and objectives

This plan describes what will be tested in nopCommerce 4.90.3, in what order, by whom and with which deliverables. The general approach, risk analysis, environments and criteria are defined in the Test Strategy and are not repeated here.

Objectives:

- Verify the main business flows of the store: catalog, cart, checkout and order processing.
- Verify that money amounts are consistent across the storefront, the admin area and the database.
- Verify role-based access to admin functions.
- Build an automated suite that runs in CI and produces reports and evidence.

## 3. Test items

| Item | Version | Location |
| --- | --- | --- |
| nopCommerce web application | 4.90.3 | Docker image nopcommerceteam/nopcommerce:4.90.3 |
| PostgreSQL database | 17 | Docker image postgres:17 |

## 4. Features to be tested

| ID | Feature | Priority | Related risk | Test types |
| --- | --- | --- | --- | --- |
| F-01 | Registration and login | Medium | R6 | UI, API, negative |
| F-02 | Catalog navigation and search | Medium | R4 | UI, negative, data-driven |
| F-03 | Shopping cart | High | R1, R4 | UI, negative, data-driven |
| F-04 | Guest checkout | High | R1, R3 | UI, smoke, database |
| F-05 | Registered customer checkout | High | R1, R3 | UI, smoke, database |
| F-06 | Order processing in the admin area | High | R1, R5 | UI, database |
| F-07 | Admin product management | Medium | R4 | UI, API |
| F-08 | Admin customer management | Medium | R4 | UI |
| F-09 | Roles and access control | High | R2 | UI, negative |

## 5. Features not to be tested

- Credit card and other online payment methods
- Forums, blogs, news, polls and product reviews
- Multi-vendor and multi-store functions
- Performance, load and security penetration testing
- Native mobile applications

## 6. Approach

The test approach follows the Test Strategy. For this plan:

- High priority features are automated first and included in the smoke suite where possible.
- Every feature has scenarios and test cases that reference its feature ID.
- Exploratory sessions continue when a new area is added, and their findings update the risk register.
- Defects are recorded according to the severity scale in the Test Strategy.

## 7. Deliverables

| Deliverable | Location | Status |
| --- | --- | --- |
| Test strategy | docs/strategy/test-strategy.md | Done |
| Exploratory session notes | docs/exploration | Sessions 01 and 02 done |
| Test plan | docs/plan/test-plan.md | This document |
| Test scenarios | docs/scenarios | Planned |
| Test cases | docs/test-cases | Planned |
| Automation framework and tests | tests, pages, core | Planned |
| Requirements traceability matrix | docs/traceability | Planned |
| Defect reports | docs/defects | Planned |
| Test execution reports | docs/reports | Planned |
| Test summary report | docs/reports | Planned |

## 8. Milestones

| Milestone | Content |
| --- | --- |
| M1 | QA documents complete: strategy, plan, scenarios, test cases |
| M2 | Framework foundation and first automated login test |
| M3 | Smoke suite running in GitHub Actions |
| M4 | Cart and checkout suites |
| M5 | Order lifecycle suite across storefront and admin |
| M6 | API tests, negative tests and database validation |
| M7 | Parallel execution, cross-browser runs, Allure reports and traces |
| M8 | Traceability matrix, defect reports, summary report and final documentation |

## 9. Roles and responsibilities

| Role | Person | Responsibilities |
| --- | --- | --- |
| QA automation engineer | Christopher Lebrias | Test design, automation, execution, defect reporting, documentation |

## 10. Suspension and resumption criteria

Testing is suspended when:

- the storefront or admin area is not reachable,
- the smoke suite fails,
- a defect blocks the checkout flow.

Testing resumes when the environment is healthy again, the smoke suite passes, or the blocking defect has a workaround.

## 11. Risks and contingencies

| Risk | Contingency |
| --- | --- |
| Web API plugin cannot be used in a local environment | Use the storefront HTTP endpoints for API-level checks |
| Environment setup is slow in CI because of the installation wizard | Prepare a database baseline or script the installation |
| Flaky UI tests | Rely on auto-waiting, isolate test data and review traces of every failure |
| Application behavior differs from expectation | Check the documentation and classify as defect or by design |