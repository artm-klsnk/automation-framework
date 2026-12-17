# Swag Labs UI Test Automation

[![Playwright Tests](https://github.com/artm-klsnk/automation-framework/actions/workflows/playwright.yml/badge.svg)](https://github.com/artm-klsnk/automation-framework/actions/workflows/playwright.yml)

UI test automation framework for [Swag Labs](https://www.saucedemo.com) — a demo e-commerce app — built with Playwright and TypeScript using the Page Object Model.

**Highlights**

- Covers login, catalog, cart and the full checkout flow
- Downloads the PDF receipt and checks its date, customer, prices and totals against the order
- Page Object Model with reusable components and custom fixtures
- Runs in GitHub Actions on every pull request, with an HTML report attached

## Tech stack

- [Playwright Test](https://playwright.dev/) — test runner and browser automation
- TypeScript (`strict` mode)
- Page Object Model + component objects
- [unpdf](https://github.com/unjs/unpdf) — PDF text extraction, used to verify downloaded order receipts

## What's covered

| Area | Scenarios |
| --- | --- |
| Login | Valid login, invalid credentials, locked-out user |
| Products | Sorting by name and price, adding to cart, opening product details |
| Cart | Empty state, product data matches the catalog, removing one, several or all items |
| Checkout | Required-field validation, price and tax totals, order confirmation |
| PDF receipt | Date, customer, prices and totals match the order |

## Getting started

Requires Node.js 24+ (see `.nvmrc`) — `unpdf` requires it.

```bash
git clone https://github.com/artm-klsnk/automation-framework.git
cd automation-framework
npm ci
npx playwright install --with-deps chromium
npm test
```

Run headed (visible browser) instead:

```bash
npm run test:headed
```

Open the HTML report:

```bash
npm run test:report
```

## Project structure

```
src/
  pages/
    LoginPage.ts
    ProductsPage.ts   # includes ProductCard
    CartPage.ts       # includes CartItem
    CheckoutInformationPage.ts # checkout step one: customer information form
    CheckoutOverviewPage.ts    # checkout step two: order overview, payment/shipping info, price totals
    CheckoutCompletePage.ts    # checkout step three: order-confirmation page
    ProductDetailPage.ts # single-product detail page opened from a product title (products list or cart)
    components/       # Header, Footer — shared chrome reused across pages
  fixtures/           # Playwright fixtures exposing page objects to tests
  data/                # Static test data: users, products (slugs, Product type, name list, random selectors), customer (random valid checkout info), messages (shared copy strings)
  utils/               # Pure helpers: price.ts (parse "$x.xx" to cents), pdf.ts (read a Download into text lines), orderReceipt.ts (parse those lines into a typed OrderReceipt)
tests/                 # Spec files
```

## Design decisions

- **Assertions live in page objects.** Specs read as a sequence of named steps
  (`login(...)` → `expectLockedOutErrorMessage()`), with no raw `expect` calls for page state.
- **Actions and assertions are separated.** Action methods only perform steps;
  `expect*` methods only verify state.
- **Stable locators.** Elements are located by `data-test` attributes via `getByTestId`, not CSS classes, where available.
- **Component objects for repeated UI.** A product card (`ProductCard`) or cart line (`CartItem`) is
  built from a product slug, so locators are generated rather than duplicated. Chrome shared by every
  page — menu, logo, title, cart badge (`Header`) and the social/footer links (`Footer`) — is its own
  component, composed into each page object instead of redeclared per page.
- **Test data is never inlined.** Credentials and product identifiers come from `src/data`.
- **Fixtures handle setup.** `productPageForRegularUser` and `cartPageForRegularUser` share a single
  login via a `regularUserSession` fixture, so specs start from the state they need without logging in twice.
- **Page-level tests vs. user journeys.** Specs under `tests/` open the page under test directly via
  `goto()` and verify that page in isolation wherever a page's state doesn't depend on a prior step.
  Checkout flow specs chain the steps that do depend on prior state (e.g. checkout information →
  overview → complete, to produce a real order with real totals) rather than jumping straight to the
  page under test. Journeys spanning unrelated areas (e.g. login → add to cart → complete checkout)
  will live under `tests/e2e` instead of being folded into these page-level specs.

## Roadmap

- [x] Cart flows (view, add, remove)
- [x] Checkout flow
- [x] CI with GitHub Actions
- [ ] Allure reporting
