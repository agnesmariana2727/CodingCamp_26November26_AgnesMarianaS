# Requirements Document

## Introduction

The Expense and Budget Visualizer is a client-side web application that allows users to track personal expenses by entering transactions, viewing a categorized transaction list, monitoring a running total balance, and seeing a live pie chart of spending distribution by category. All data is persisted in the browser's Local Storage. The application is built with HTML, CSS, and vanilla JavaScript — no backend or build tooling required.

## Glossary

- **App**: The Expense and Budget Visualizer web application running in the user's browser.
- **Transaction**: A single expense record consisting of an item name, a monetary amount, and a category.
- **Transaction_List**: The scrollable on-screen list of all stored transactions.
- **Input_Form**: The HTML form through which users enter new transaction data.
- **Category**: A classification label for a transaction; one of: Food, Transport, or Fun.
- **Balance_Display**: The UI element at the top of the page showing the computed total of all transaction amounts.
- **Chart**: The pie chart rendered via Chart.js that visualises spending distribution by category.
- **Storage**: The browser's Local Storage API used to persist transaction data client-side.
- **Validator**: The client-side logic that checks Input_Form fields before a transaction is accepted.

---

## Requirements

### Requirement 1: Transaction Entry

**User Story:** As a user, I want to enter an expense with a name, amount, and category so that I can record where my money is going.

#### Acceptance Criteria

1. THE Input_Form SHALL provide three fields: Item Name (text), Amount (numeric), and Category (select with options Food, Transport, and Fun).
2. WHEN the user submits the Input_Form with all fields filled and Amount greater than zero, THE App SHALL add the transaction to the Transaction_List and persist it to Storage.
3. WHEN the user submits the Input_Form, THE Validator SHALL verify that the Item Name field is not empty, the Amount field contains a positive number, and a Category is selected.
4. IF the Validator detects that any required field is empty or Amount is not a positive number, THEN THE Input_Form SHALL display an inline error message identifying the invalid field and SHALL NOT add a transaction.
5. WHEN a transaction is successfully added, THE Input_Form SHALL reset all fields to their default empty state.

---

### Requirement 2: Transaction List

**User Story:** As a user, I want to see all my recorded expenses in a scrollable list so that I can review what I have spent.

#### Acceptance Criteria

1. THE Transaction_List SHALL display every stored transaction showing its Item Name, Amount, and Category.
2. WHILE one or more transactions are stored, THE Transaction_List SHALL be scrollable when the number of items exceeds the visible area.
3. WHEN a new transaction is added, THE Transaction_List SHALL update to include the new entry without requiring a page reload.
4. THE Transaction_List SHALL display a delete control alongside each transaction entry.
5. WHEN the user activates the delete control for a transaction, THE App SHALL remove that transaction from the Transaction_List and from Storage.

---

### Requirement 3: Total Balance Display

**User Story:** As a user, I want to see my total spending at a glance so that I can understand my overall expenditure.

#### Acceptance Criteria

1. THE Balance_Display SHALL show the sum of the Amount values of all stored transactions.
2. WHEN a transaction is added, THE Balance_Display SHALL update to reflect the new total within 100 milliseconds.
3. WHEN a transaction is deleted, THE Balance_Display SHALL update to reflect the new total within 100 milliseconds.
4. WHILE no transactions are stored, THE Balance_Display SHALL show a value of zero.

---

### Requirement 4: Spending Distribution Chart

**User Story:** As a user, I want a visual pie chart of my spending by category so that I can see which areas consume most of my budget.

#### Acceptance Criteria

1. THE Chart SHALL render a pie chart where each segment represents one Category and its proportional area reflects the total Amount spent in that category relative to all transactions.
2. WHEN a transaction is added or deleted, THE Chart SHALL re-render to reflect the updated category totals within 200 milliseconds.
3. WHILE no transactions are stored, THE Chart SHALL display a neutral empty state (such as an equal-segment placeholder or a "No data" message) rather than an error.
4. THE Chart SHALL label each segment with the Category name and its percentage of total spending.

---

### Requirement 5: Data Persistence

**User Story:** As a user, I want my transactions to be saved between sessions so that I do not lose my expense history when I close or refresh the browser.

#### Acceptance Criteria

1. WHEN a transaction is added, THE App SHALL write the updated transaction list to Storage before the Input_Form is reset.
2. WHEN a transaction is deleted, THE App SHALL write the updated transaction list to Storage before the Transaction_List re-renders.
3. WHEN the App initialises, THE App SHALL read all previously stored transactions from Storage and render them in the Transaction_List, Balance_Display, and Chart.
4. IF Storage is unavailable or returns malformed data, THEN THE App SHALL initialise with an empty transaction list and SHALL display a non-blocking warning message to the user.

---

### Requirement 6: Performance and Compatibility

**User Story:** As a user, I want the app to load quickly and respond without lag so that tracking expenses feels effortless.

#### Acceptance Criteria

1. THE App SHALL load completely in a modern browser (Chrome, Firefox, Edge, Safari) within 3 seconds on a standard broadband connection.
2. WHEN the user submits the Input_Form or deletes a transaction, THE App SHALL update the Transaction_List, Balance_Display, and Chart within 200 milliseconds.
3. THE App SHALL function as a standalone HTML file opened directly in a browser without requiring a local server.
4. THE App SHALL use exactly one CSS file located in the css/ directory and exactly one JavaScript file located in the js/ directory.
