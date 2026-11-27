# Implementation Plan: Expense and Budget Visualizer

## Overview

Build a standalone single-page web application (no build step, no framework) consisting of three files: `index.html`, `css/style.css`, and `js/app.js`. Application logic in `app.js` is organized into five layers — Storage, State, Validator, Controller, and Renderer — wired together in an `init()` function. Chart.js is loaded from CDN. Property-based tests live in `tests/app.test.js` and are executed via `tests/index.html`.

## Tasks

- [x] 1. Create project file structure and static HTML shell
  - Create `index.html` with the five semantic sections (`<header>`, `#balance`, `#form`, `#list`, `#chart`), the `<canvas id="spending-chart">` element, and the Chart.js CDN `<script>` tag followed by `<script src="js/app.js">`.
  - Create `css/style.css` as an empty file (styling added in task 3).
  - Create `js/app.js` as an empty file (logic added in subsequent tasks).
  - Create `tests/index.html` with CDN links for fast-check and a `<script src="app.test.js">` tag.
  - Create `tests/app.test.js` as an empty file (tests added in subsequent tasks).
  - _Requirements: 6.3, 6.4_

- [ ] 2. Implement the Storage Layer and State Layer
  - [ ] 2.1 Implement Storage Layer in `js/app.js`
    - Define the `loadTransactions()` function: reads `localStorage["expense_transactions"]`, parses JSON, returns the array; on any parse failure or missing key returns `[]` and sets a module-level `storageWarning = true` flag.
    - Define the `saveTransactions(txns)` function: serializes and writes to `localStorage`; silently no-ops on failure and sets `storageWarning = true`.
    - Initialize module-level `let transactions = []` as the State Layer and `let storageWarning = false`.
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [ ]* 2.2 Write property test for Storage round-trip (Property 1)
    - **Property 1: Storage round-trip preserves transactions**
    - Use fast-check to generate arbitrary arrays of valid Transaction objects; assert `loadTransactions()` after `saveTransactions(txns)` deep-equals `txns`.
    - Annotate: `Feature: expense-budget-visualizer, Property 1: Storage round-trip preserves transactions`
    - **Validates: Requirements 5.1, 5.2, 5.3**

- [ ] 3. Implement the Validator and core computation functions
  - [ ] 3.1 Implement Validator in `js/app.js`
    - Define `isNonEmptyString(value)`: returns `true` if `value.trim().length > 0`.
    - Define `isPositiveNumber(value)`: returns `true` if `parseFloat(value) > 0` and `isFinite`.
    - Define `isSupportedCategory(value)`: returns `true` if value is one of `"Food"`, `"Transport"`, `"Fun"`.
    - Define `validateForm(name, amount, category)`: returns a `ValidationResult` object `{ valid, errors: { name?, amount?, category? } }`.
    - _Requirements: 1.3, 1.4_

  - [ ] 3.2 Implement `computeBalance` and `computeCategoryTotals` in `js/app.js`
    - Define `computeBalance(txns)`: returns sum of all `txn.amount`; returns `0` for empty array.
    - Define `computeCategoryTotals(txns)`: returns `{ Food: n, Transport: n, Fun: n }` with per-category sums.
    - _Requirements: 3.1, 3.4, 4.1_

  - [ ]* 3.3 Write property tests for Validator rejection (Properties 2 & 3)
    - **Property 2: Validator rejects all blank or whitespace-only names**
    - Generate strings from `/^\s*$/`; assert `validateForm(s, "10", "Food").valid === false` and `errors.name` is non-empty.
    - **Property 3: Validator rejects non-positive amounts**
    - Generate floats `≤ 0`; assert `validateForm("item", String(n), "Food").valid === false` and `errors.amount` is non-empty.
    - Annotate: `Feature: expense-budget-visualizer, Property 2` and `Property 3`
    - **Validates: Requirements 1.3, 1.4**

  - [ ]* 3.4 Write property tests for balance and category totals (Properties 4 & 5)
    - **Property 4: Balance equals sum of all transaction amounts**
    - Generate arbitrary valid transaction arrays; assert `computeBalance(txns) === txns.reduce((s,t) => s + t.amount, 0)`.
    - **Property 5: Category totals partition the balance**
    - Generate arbitrary valid transaction arrays; assert `Object.values(computeCategoryTotals(txns)).reduce((s,v) => s + v, 0) === computeBalance(txns)`.
    - Annotate: `Feature: expense-budget-visualizer, Property 4` and `Property 5`
    - **Validates: Requirements 3.1, 3.4, 4.1**

- [ ] 4. Implement the Renderer
  - [ ] 4.1 Implement `renderBalance` and `renderList` in `js/app.js`
    - `renderBalance(txns)`: formats `computeBalance(txns)` as currency and updates `#balance-amount` text content.
    - `renderList(txns)`: rebuilds `<ul id="transaction-list">` innerHTML; each `<li>` shows item name, amount, category, and a delete button with `data-id` attribute; shows an empty-state message when `txns` is empty.
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 3.1, 3.4_

  - [ ] 4.2 Implement `renderChart` and `renderAll` in `js/app.js`
    - Store Chart.js instance in a module-level variable; destroy before recreating on each call.
    - `renderChart(txns)`: when `txns` is empty, destroy any existing chart instance and show a "No data yet" text node in place of the canvas; otherwise create a new pie chart with category labels and computed totals from `computeCategoryTotals`.
    - `renderAll()`: calls `renderBalance(transactions)`, `renderList(transactions)`, and `renderChart(transactions)` in sequence.
    - Add Chart.js CDN failure handling: if `window.Chart` is undefined, show "Chart unavailable" in the chart section and skip chart rendering.
    - _Requirements: 4.1, 4.2, 4.3, 4.4_

- [ ] 5. Checkpoint — Verify rendering pipeline
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Implement the Controller and `init()`
  - [ ] 6.1 Implement `handleFormSubmit` in `js/app.js`
    - Prevent default form submission.
    - Read values from `#item-name`, `#amount`, and `#category` fields.
    - Call `validateForm()`; if invalid, display inline error messages beneath each invalid field and return without creating a transaction.
    - If valid, build a Transaction object: `{ id: crypto.randomUUID() ?? fallback, name, amount: parseFloat(amount), category }`.
    - Push to `transactions`, call `saveTransactions(transactions)`, call `renderAll()`, then reset the form.
    - Clear any existing inline error messages on each new submission attempt.
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 5.1_

  - [ ] 6.2 Implement `handleDeleteClick` and `init()` in `js/app.js`
    - `handleDeleteClick(event)`: identify the clicked delete button via event delegation on `#transaction-list`; read `data-id`; filter `transactions` to remove the matching entry; call `saveTransactions(transactions)` then `renderAll()`.
    - `init()`: call `loadTransactions()` and assign result to `transactions`; if `storageWarning` is true, insert a non-blocking banner ("Storage unavailable — changes will not be saved") at the top of the page; wire `submit` listener on `#expense-form` to `handleFormSubmit`; wire delegated `click` listener on `#transaction-list` to `handleDeleteClick`; call `renderAll()`.
    - Register `init` on `DOMContentLoaded`.
    - _Requirements: 2.5, 5.2, 5.3, 5.4_

  - [ ]* 6.3 Write property test for delete balance adjustment (Property 6)
    - **Property 6: Deleting a transaction removes it and adjusts the balance**
    - Generate a non-empty array of valid Transaction objects and pick a random index; assert that after removing the transaction at that index, `computeBalance(remaining)` equals original balance minus removed `amount`.
    - Annotate: `Feature: expense-budget-visualizer, Property 6: Deleting a transaction removes it and adjusts the balance`
    - **Validates: Requirements 2.5, 3.3**

- [ ] 7. Add CSS styling in `css/style.css`
  - Style the page layout: centered container, header with app title, balance section, form with field and error message styling, transaction list with scrollable overflow, and chart canvas.
  - Add visual differentiation for category labels (e.g. colour-coded badges for Food, Transport, Fun).
  - Style the storage-unavailable warning banner (non-blocking, dismissible or auto-visible).
  - Style the delete button on each transaction list item.
  - _Requirements: 2.2, 5.4, 6.1_

- [ ] 8. Final checkpoint — End-to-end integration
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints validate incremental progress before wiring everything together
- Property tests use fast-check (CDN) with a minimum of 100 iterations each
- Unit tests and property tests are complementary — property tests cover universal invariants; unit tests cover specific scenarios and edge cases
- The `crypto.randomUUID()` fallback is `Date.now().toString() + Math.random().toString(36)`

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1"] },
    { "id": 2, "tasks": ["2.2", "3.1", "3.2"] },
    { "id": 3, "tasks": ["3.3", "3.4"] },
    { "id": 4, "tasks": ["4.1", "4.2"] },
    { "id": 5, "tasks": ["5"] },
    { "id": 6, "tasks": ["6.1", "6.2"] },
    { "id": 7, "tasks": ["6.3", "7"] },
    { "id": 8, "tasks": ["8"] }
  ]
}
```
