# Class Specifications — Summary & Rendering (2010/17)

**Owner:** Werkneh Shumie (2010/17) · **Phase:** 2/3 Design  
**Scope:** UC-07 (View Balance), UC-08 (View Monthly Summary), FR-12 to FR-19, NFR-04, NFR-09

## 1. MonthlySummary
Immutable summary model holding monthly totals and category breakdowns using `BigDecimal` (scale 2, `HALF_UP`).

- **Fields:**
  - `YearMonth month`
  - `BigDecimal totalIncome`
  - `BigDecimal totalExpenses`
  - `BigDecimal remainingBalance`
  - `Map<Category, BigDecimal> expensesByCategory`
  - `BudgetStatus budgetStatus`
  - `BigDecimal budgetLimit` (nullable when no budget is set)
  - `BigDecimal remainingBudget` (nullable when no budget is set)
- **Responsibilities:**
  - Represent read-only monthly summary data without database coupling.

## 2. SummaryController
Coordinates balance and monthly summary retrieval for the authenticated student.

- **Dependencies (Constructor injection / Aggregation):**
  - `Validator validator` (parses and validates month input per BR-11)
  - `BudgetController budgetController` (checks budget status, limit, and remaining budget via UC-11)
- **Methods:**
  - `BalanceSummary getBalance(Student student)` (uses `Wallet.getTotalIncome()`, `Wallet.getTotalExpenses()`, `Wallet.getBalance()`)
  - `MonthlySummary getMonthlySummary(Student student, String monthText)` (uses `Validator.parseMonth`, `Wallet.getIncomeInMonth`, `Wallet.getExpensesInMonth`, `Wallet.getExpensesByCategory`, and `BudgetController` methods)

## 3. PageRenderer
Renders HTML responses with XSS protection.

- **Methods:**
  - `String renderDashboard(Student student, BalanceSummary balanceSummary)`
  - `String renderSummaryPage(Student student, MonthlySummary summary)`
  - `static String escapeHtml(String input)` (escapes HTML special characters per NFR-09)

## 4. Collaborator Dependencies & Notes
- **Wallet (Yoseph):** (merged) — verify `getTotalIncome`, `getTotalExpenses`, `getBalance`, `getIncomeInMonth`, `getExpensesInMonth`, `getExpensesByCategory` (all 5 categories, `0.00` when unused).
- **Validator (Thomas):** `parseMonth(String monthText)` throws `IllegalArgumentException` on invalid input.
- **BudgetController (Bereket):** `checkBudgetStatus(student, month)`, `getBudget(student, month)`, `getRemainingBudget(student, month)`.
- **Storage & Money Rules:** In-memory only; all currency calculations use `BigDecimal` with two decimal places.
