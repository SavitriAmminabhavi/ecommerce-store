# Test Plan: Kiln & Loom Store

## Objective
Check that customers can find products, manage the cart and place a demo order.

## In scope
Page load, search, category filter, cart, demo checkout, mobile layout, keyboard use.

## Out of scope
Real payments, login, server and API testing, performance and security testing.

## Test types
Functional, UI, compatibility, basic accessibility, automated smoke tests (Playwright).

## Environment
Chrome plus one other browser, on one computer and one phone. Record versions in the summary.

## Entry criteria
The site opens and test cases are ready.

## Exit criteria
All test cases run, failures reported, no open high-severity bugs.

## Severity
- High: a main task is blocked
- Medium: a task works with difficulty
- Low: minor problem with an easy workaround

## Risks
The cart is not saved after refresh. Only a limited set of devices is available.

## Deliverables
Test plan, test cases, bug reports, test summary, automation scripts.
