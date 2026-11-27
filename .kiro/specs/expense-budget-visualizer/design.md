# Design Document

## Overview

The Expense and Budget Visualizer is a single-page, client-side web application delivered as a standalone HTML file. It has no server, no build step, and no framework dependencies. Users add expense transactions (name, amount, category), see them listed, watch a running balance update, and read a live pie chart of spending by category. All data lives in `localStorage`.

The three supported categories are **Food**, **Transport**, and **Fun**. The only external library is **Chart.js**, loaded from a CDN.

---

## Architecture

The application follows a simple **MVC-like layered architecture** entirely within a single JavaScript file:

```
index.html
├── css/style.css          ← All styling
└── js/app.js              ← All application logic
     ├── Storage Layer      (read/write localStorage)
     ├── State Layer        (in-memory transaction array)
     ├── Validator          (pure validation functions)
     ├── Controller         (event handlers — glue layer)
     └── Renderer           (DOM mutations + Chart.js calls)
```

```mermaid
flowchart TD
    User["User (Browser)"]
    Form["Input Form\n(HTML)"]
    Controller["Controller\n(Event Handlers)"]
    Validator["Validator\n(Pure Functions)"]
    State["In-Memory State\n(transactions[])"]
    StorageLayer["Storage Layer\n(localStorage)"]
    Renderer["Renderer\n(DOM + Chart.js)"]
    ChartJS["Chart.js (CDN)"]

    User -->|fills & submits| Form
    Form -->|submit event| Controller
    Controller -->|validate| Validator
    Validator -->|result| Controller
    Controller -->|mutate| State
    Controller -->|persist| StorageLayer
    StorageLayer -->|load on init| State
    Controller -->|trigger render| Renderer
    Renderer -->|update DOM| User
    Renderer -->|update chart| ChartJS
    ChartJS -->|canvas| User
```

**Data flows in one direction**: user action → controller → state mutation → persist → render. There is no two-way binding; the renderer reads from the in-memory state array and writes directly to the DOM.

---

## Components and Interfaces

### 1. HTML Structure (`index.html`)

```
<body>
  <header>          ← app title
  <section#balance> ← Balance_Display
  <section#form>    ← Input_Form (name, amount, category, submit button)
  <section#list>    ← Transaction_List (ul#transaction-list)
  <section#chart>   ← Chart canvas (canvas#spending-chart)
</body>
```

Chart.js is loaded via `<script src="https://cdn.jsdelivr.net/npm/chart.js">` **before** `js/app.js`.

### 2. Storage Layer

```js
// Public interface (module-level functions in app.js)
loadTransactions(): Transaction[]       // reads & parses localStorage
saveTransactions(txns: Transaction[]): void  // serializes & writes localStorage
```

- Key: `"expense_transactions"`
- Serialization format: JSON array of Transaction objects
- On malformed data or unavailable storage: returns `[]` and sets a warning flag

### 3. State Layer

A single module-level array `let transactions = []` holds the current state. All reads and writes go through the Controller which keeps this array as the single source of truth.

### 4. Validator

Pure functions with no side effects:

```js
validateForm(name: string, amount: string, category: string): ValidationResult
// Returns { valid: boolean, errors: { name?: string, amount?: string, category?: string } }

isPositiveNumber(value: string): boolean
isNonEmptyString(value: string): boolean
isSupportedCategory(value: string): boolean
```

The Validator never touches the DOM. The Controller reads its result and decides whether to show errors.

### 5. Controller

Event listeners wired in `init()`:

| Event | Element | Handler |
|---|---|---|
| `submit` | `#expense-form` | `handleFormSubmit()` |
| `click` (delegated) | `#transaction-list` | `handleDeleteClick()` |
| `DOMContentLoaded` | `document` | `init()` |

`handleFormSubmit()` flow:
1. Prevent default
2. Read field values
3. Call `validateForm()` — if invalid, show inline errors and return
4. Build a Transaction object (with generated UUID)
5. Push to `transactions`
6. Call `saveTransactions()`
7. Call `renderAll()`
8. Reset form

`handleDeleteClick()` flow:
1. Identify transaction by `data-id` attribute on the delete button
2. Filter it out of `transactions`
3. Call `saveTransactions()`
4. Call `renderAll()`

### 6. Renderer

```js
renderAll(transactions: Transaction[]): void
  renderList(transactions)      // rebuilds <ul> innerHTML
  renderBalance(transactions)   // updates #balance-amount text
  renderChart(transactions)     // updates/creates Chart.js instance
```

The Chart.js instance is stored in a module-level variable. On each `renderChart` call, if an instance exists it is **destroyed** before creating a new one (avoids Chart.js canvas reuse warnings).

**Empty-state handling for the chart**: when `transactions` is empty, the chart is destroyed (if it exists) and a "No data yet" text node is shown in its place.

---

## Data Models

### Transaction

```js
{
  id: string,        // crypto.randomUUID() or Date.now().toString() fallback
  name: string,      // non-empty, the item description
  amount: number,    // positive float, stored as a number (not string)
  category: string   // "Food" | "Transport" | "Fun"
}
```

### ValidationResult

```js
{
  valid: boolean,
  errors: {
    name?: string,       // human-readable error message
    amount?: string,
    category?: string
  }
}
```

### CategoryTotals (derived, never stored)

```js
{
  Food: number,
  Transport: number,
  Fun: number
}
```

Computed by `computeCategoryTotals(transactions)` immediately before rendering the chart.

### Storage Schema

```
localStorage["expense_transactions"] = JSON.stringify(Transaction[])
```

An empty list is stored as `"[]"`. The app treats any parse failure as an empty list.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Storage round-trip preserves transactions

*For any* non-empty array of valid Transaction objects, serializing the array to storage and then deserializing it must produce an array that is deeply equal to the original.

**Validates: Requirements 5.1, 5.2, 5.3**

---

### Property 2: Validator rejects all blank or whitespace-only names

*For any* string composed entirely of whitespace characters (including the empty string), passing it as the `name` argument to `validateForm` must produce a `ValidationResult` with `valid === false` and a non-empty `errors.name` message.

**Validates: Requirements 1.3, 1.4**

---

### Property 3: Validator rejects non-positive amounts

*For any* numeric string that parses to zero or a negative number, passing it as the `amount` argument to `validateForm` must produce a `ValidationResult` with `valid === false` and a non-empty `errors.amount` message.

**Validates: Requirements 1.3, 1.4**

---

### Property 4: Balance equals sum of all transaction amounts

*For any* array of valid Transaction objects, `computeBalance(transactions)` must equal the arithmetic sum of every `transaction.amount` in the array. When the array is empty the result must be zero.

**Validates: Requirements 3.1, 3.4**

---

### Property 5: Category totals partition the balance

*For any* array of valid Transaction objects, the sum of all values in `computeCategoryTotals(transactions)` must equal `computeBalance(transactions)`. No amount is double-counted or dropped.

**Validates: Requirements 4.1**

---

### Property 6: Deleting a transaction removes it and adjusts the balance

*For any* non-empty array of valid Transaction objects and any transaction `t` in that array, removing `t` by its `id` and recomputing the balance must yield a value exactly equal to the original balance minus `t.amount`.

**Validates: Requirements 2.5, 3.3**

---

## Error Handling

| Scenario | Behaviour |
|---|---|
| `localStorage` unavailable (private mode, quota exceeded) | `loadTransactions` returns `[]`; `saveTransactions` silently no-ops; a non-blocking banner ("Storage unavailable — changes will not be saved") is shown at the top of the page. |
| Malformed JSON in storage | Treated the same as unavailable: returns `[]` and shows the warning banner. |
| Form submitted with invalid data | Inline error messages appear beneath each invalid field. The transaction is not created. The form is not reset. |
| Chart.js CDN fails to load | The chart section shows a "Chart unavailable" message. All other features continue to work. |
| `crypto.randomUUID` unavailable | Falls back to `Date.now().toString() + Math.random().toString(36)` for ID generation. |

---

## Testing Strategy

### Scope

Because the application has no build tooling and no test runner configured, all tests are written as plain JavaScript functions that can be executed in the browser console or as a standalone `tests/app.test.js` file loaded via a simple `tests/index.html` runner (a minimal `<script>` that calls each test and logs pass/fail to the console).

### Unit Tests (example-based)

Cover specific scenarios and edge cases for each module:

**Validator**
- Accepts a fully valid form submission
- Rejects empty item name
- Rejects amount of `"0"`
- Rejects amount of `"-5"`
- Rejects an unsupported category string
- Accepts all three supported categories

**Storage Layer**
- `saveTransactions` then `loadTransactions` returns the same array (happy path)
- `loadTransactions` returns `[]` when storage key is absent
- `loadTransactions` returns `[]` and sets the warning flag when the value is `"not-json"`

**Balance / Category computation**
- `computeBalance([])` returns `0`
- `computeBalance` with known transactions returns the expected sum
- `computeCategoryTotals` with mixed categories returns the expected per-category sums

### Property-Based Tests

The property tests use **fast-check** (loaded from CDN in the test runner). Each test runs a minimum of **100 iterations**.

The property-based testing library chosen is **[fast-check](https://github.com/dubzzz/fast-check)** — a mature, CDN-distributable property-based testing library for JavaScript that requires no build tooling.

Tag format used in test comments: `Feature: expense-budget-visualizer, Property {N}: {property_text}`

| Property | Test approach |
|---|---|
| **Property 1** — Storage round-trip | Generate arbitrary arrays of valid Transaction objects; assert `loadTransactions(saveTransactions(txns))` deep-equals `txns`. |
| **Property 2** — Whitespace name rejection | Generate strings from `/^\s*$/`; assert `validateForm(s, "10", "Food").valid === false`. |
| **Property 3** — Non-positive amount rejection | Generate floats `≤ 0`; assert `validateForm("item", String(n), "Food").valid === false`. |
| **Property 4** — Balance equals sum | Generate arbitrary valid transaction arrays; assert `computeBalance(txns) === txns.reduce((s,t) => s + t.amount, 0)`. |
| **Property 5** — Category totals partition balance | Generate arbitrary valid transaction arrays; assert `sum(Object.values(computeCategoryTotals(txns))) === computeBalance(txns)`. |
| **Property 6** — Delete adjusts balance | Generate a non-empty array and pick a random index; assert balance after removal equals original balance minus removed amount. |

### Integration / Smoke Tests (manual)

- Open `index.html` directly in Chrome, Firefox, Edge, and Safari — verify no console errors on load.
- Add three transactions across all three categories — verify list, balance, and chart all update.
- Reload the page — verify transactions are restored from storage.
- Delete a transaction — verify list, balance, and chart all update.
- Submit empty form — verify inline error messages appear.
- Simulate storage failure (wrap `localStorage` calls in try/catch and throw) — verify warning banner appears and app still renders.
