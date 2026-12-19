# Awesome Pizza: Test Plan

**Application:** http://localhost:3000
**Date:** 2026-12-19
**Status:** Proposal. No tests have been written yet.

## 1. Application overview

An Express app serving a static UI and a REST API. Data is held in memory and resets when the server restarts.

| Area | Where | What it does |
|---|---|---|
| Menu | `/` | Lists 5 pizzas with quantity controls |
| Cart and ordering | `/` | Add, decrease, remove, enter a name, place an order |
| Order management | `/` | Look up an order by ID and change its status (no login needed) |
| Theme | all pages | Light/dark toggle saved in `localStorage` |
| Login | `/login.html` | Demo account `user` / `pass`; stores a token |
| Staff area | `/protected.html` | Secret data for logged-in users; logout |

| Endpoint | Purpose | Success / errors |
|---|---|---|
| `GET /api/daily-menu` | Menu | 200 |
| `GET /api/orders/:id` | Read an order | 200 / 404 |
| `POST /api/orders` | Create (`sender`, `contents[{name, quantity}]`) | 201 / 400 |
| `PUT /api/orders/:id` | Update `sender`, `status`, `contents` | 200 / 400, 404 |
| `POST /api/login` | Get a token | 200 / 401 |
| `GET /api/protected` | Staff data | 200 / 401 |
| `GET /api/admin` | Admin check | 200 / 401, 403 |

Statuses in the UI: `RECEIVED` → `DELIVERING` → `DELIVERED`, or `RECEIVED` → `CANCELED`.

Seeded orders: `order-001` (RECEIVED), `order-002` (DELIVERING), `order-003` (DELIVERED).

## 2. Scope and approach

- **Tool:** Playwright Test. API tests use the `request` fixture.
- **Browsers:** Chromium, Firefox and WebKit, plus one mobile viewport for a layout smoke test. API tests run once, not per browser.
- **Out of scope:** load testing, payments (none exist), a full security audit.

## 3. Test cases

Priority: **P1** core flow, **P2** important, **P3** nice to have.

### Menu and cart

| ID | P | Case | Expected |
|---|---|---|---|
| M-01 | P1 | Load the home page | 5 pizzas with name, description, image; no console errors |
| M-02 | P1 | Press `+` and `−` | Card count, cart and total stay in sync |
| M-03 | P2 | Press `−` at 0 | Stays 0, cart stays empty |
| M-04 | P1 | Add several pizzas, then Remove one | Line disappears, card resets, total updates |
| M-05 | P2 | Menu API fails (mocked) | "Error loading menu" message |

### Placing an order

| ID | P | Case | Expected |
|---|---|---|---|
| O-01 | P1 | Place an order with name and items | Message with ID, details shown as RECEIVED, form and cart cleared |
| O-02 | P1 | Button state: no name, no items, spaces-only name | Disabled |
| O-03 | P2 | Name with surrounding spaces, accents, apostrophe | Saved trimmed and displayed correctly |
| O-04 | P2 | Server returns an error (mocked) | Error message; cart and name kept |
| O-05 | P3 | Double-click Place Order | Only one order created |
| O-06 | P2 | Name containing HTML | Shown as plain text (see F-1) |

### Order management

| ID | P | Case | Expected |
|---|---|---|---|
| T-01 | P1 | Look up an existing order by button and by Enter | Correct details |
| T-02 | P2 | Empty ID, unknown ID | Matching message; details hidden for unknown ID |
| T-03 | P1 | RECEIVED → DELIVERING → DELIVERED | Badge and buttons update; none left at the end |
| T-04 | P1 | Cancel a RECEIVED order | CANCELED, no action buttons |
| T-05 | P3 | ID containing `/`, `?` or `#` | Handled as not found (likely fails: the ID is not URL-encoded) |

### Login and staff area

| ID | P | Case | Expected |
|---|---|---|---|
| A-01 | P1 | Valid login, by button and by Enter | Redirect to staff area with data |
| A-02 | P1 | Wrong or empty credentials | "Invalid username or password" |
| A-03 | P1 | Open `/protected.html` logged out | Login prompt and no secret data |
| A-04 | P1 | Logout | Token removed, back to login |
| A-05 | P2 | Invalid token in storage | Token cleared, redirect to login |
| A-06 | P3 | Open `/login.html` while logged in | Redirect to staff area |

### Theme and layout

| ID | P | Case | Expected |
|---|---|---|---|
| U-01 | P2 | Toggle theme, reload, change page | Choice persists |
| U-02 | P3 | 375 px wide | No horizontal scroll, controls usable |
| U-03 | P3 | Keyboard use and labels | All controls reachable and named |

### API

| ID | P | Case | Expected |
|---|---|---|---|
| API-01 | P1 | Menu, create, read, update | Status codes and response shape as in section 1 |
| API-02 | P1 | Missing or invalid `sender`, `contents`, `quantity`, `status` | 400 with message |
| API-03 | P1 | Unknown order ID on read and update | 404 |
| API-04 | P2 | `contents: [null]`, malformed JSON, login with no body | 4xx JSON error (see F-4) |
| API-05 | P2 | Unknown pizza name, fractional quantity | 400 (see F-3) |
| API-06 | P2 | Invalid status change, e.g. DELIVERED → RECEIVED | Rejected (see F-2) |
| API-07 | P1 | Protected and admin without, with wrong, and with valid token | 401 / 403 / 200 |
| API-08 | P1 | Forged admin token | Rejected (see F-5) |

## 4. Findings from exploration

Confirmed on the running app, except F-6, which comes from reading the source.

| ID | Severity | Finding |
|---|---|---|
| F-1 | High | **Stored XSS:** HTML in the customer name runs when the order is displayed. |
| F-2 | Medium | The API allows any status change, including DELIVERED → RECEIVED. |
| F-3 | Medium | The API accepts pizzas not on the menu and fractional quantities. |
| F-4 | Medium | `contents: [null]` and an empty login request return 500. The latter, and malformed JSON, return an HTML error page with error details. |
| F-5 | High | `/api/admin` accepts a self-made base64 token `{"role":"admin"}`. |
| F-6 | High | Order read and update need no authentication; the token is one hard-coded value that never expires. |

Some of these may be deliberate in a practice app. **Open decision:** should tests for them assert the correct behaviour and fail, or be marked `test.fail()` so CI stays green? The recommendation is `test.fail()` with the finding ID.

## 5. Test data and isolation

- Each test creates its own order through the API. Seeded orders are used read-only, because changes persist until restart and tests run in parallel across three browsers.
- Each test starts with a fresh browser context, so theme and token do not leak.
- Do not assert on total order counts.

## 6. Proposed structure

```
Claude-Pizza-Test/
├── TEST_PLAN.md
├── playwright.config.js          # baseURL, webServer, UI and API projects
└── tests/
    ├── fixtures.js               # page objects and order setup shared by tests
    ├── helpers/
    │   └── api.js                # create order, get token
    ├── pages/
    │   ├── HomePage.js           # menu, cart, order form, order lookup
    │   ├── LoginPage.js
    │   └── StaffPage.js
    ├── ui/
    │   ├── menu-cart.spec.js           # M-01 to M-05
    │   ├── ordering.spec.js            # O-01 to O-06
    │   ├── order-management.spec.js    # T-01 to T-05
    │   ├── auth.spec.js                # A-01 to A-06
    │   └── theme-layout.spec.js        # U-01 to U-03
    └── api/
        ├── menu.api.spec.js            # API-01 (menu)
        ├── orders.api.spec.js          # API-01 to API-06 (orders)
        └── auth.api.spec.js            # API-04 (login), API-07, API-08
```

- **One spec per feature:** file names follow the sections of this plan, and each test title starts with its ID (`O-01 places an order`).
- **UI and API kept apart:** API tests run once, UI tests run in all three browsers.
- **Page objects:** order lookup is on the home page, so it stays in `HomePage.js`. Split it into an order panel object if that file grows too large.

## 7. Setup needed before writing tests

1. Set `baseURL: 'http://localhost:3000'` in `playwright.config.js`.
2. Delete `tests/example.spec.js`, which tests playwright.dev.
3. **CI:** the app lives in a separate project (`../AiPoweredTesting/awesome-pizza`), so GitHub Actions cannot reach `localhost:3000`. The workflow must check out and start the app (via `webServer` or a workflow step), or CI tests will fail.

## 8. Order of work and exit criteria

1. Setup, then all P1 cases.
2. P2 cases.
3. P3 cases.

Done when all P1 and P2 cases are automated and passing in the three browsers, apart from expected failures linked to a finding.
