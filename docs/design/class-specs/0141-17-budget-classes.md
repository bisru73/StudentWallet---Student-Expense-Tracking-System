# Budget Classes — Class Specifications

**Prepared by:** Bereket Haile (0141/17) · **Phase:** 3 (System Design) · **Week:** 2
**Input to:** the shared Class Diagram (Thomas Mulugeta, 4911/17)
**Sources:** UC-09, UC-11 · FR-15, FR-16, FR-17, FR-18, FR-19 · BR-05, BR-10 to BR-14 · decision D3 (BigDecimal, 2 decimals)

**Conventions:** `-` private, `+` public. Java types. Money is `BigDecimal` fixed to two decimals. Amounts are compared with `compareTo`, never with `equals` (`new BigDecimal("10.5")` is not equal to `new BigDecimal("10.50")`).

## 1. Budget — entity — `studentwallet.model`
**Purpose:** the spending limit of one student for one month. A student has at most one budget per month.

| Visibility | Attribute | Type |
|---|---|---|
| - | month | YearMonth |
| - | limit | BigDecimal |

| Visibility | Operation | Returns |
|---|---|---|
| + | Budget(month: YearMonth, limit: BigDecimal) | (constructor) |
| + | getMonth() | YearMonth |
| + | getLimit() | BigDecimal |
| + | setLimit(limit: BigDecimal) | void |
| + | getRemaining(spent: BigDecimal) | BigDecimal |
| + | getStatus(spent: BigDecimal) | BudgetStatus |

**Rules:**
- The constructor and `setLimit` throw `IllegalArgumentException` if `limit` is null or 0 or less, or if `month` is null. The upper limit and the decimals are checked once, in `Validator.parseAmount` (BR-10), and not here.
- The limit is stored with exactly two decimals (`setScale(2, RoundingMode.HALF_UP)`).
- `getRemaining(spent)` returns limit − spent with two decimals. It can be negative. A null `spent` throws `IllegalArgumentException`.
- `getStatus(spent)` returns `OVER_BUDGET` only when spent is **strictly greater** than the limit (FR-17), otherwise `WITHIN_BUDGET`. It never returns `NO_BUDGET`.

**Relationships:** composition from `Wallet` (role `budgets`, 0..*). Dependency on `BudgetStatus`.

## 2. BudgetStatus — enumeration — `studentwallet.model`
**Purpose:** the result of comparing a month's spending with its budget.

| Literal | Meaning |
|---|---|
| WITHIN_BUDGET | Expenses are less than or equal to the limit |
| OVER_BUDGET | Expenses are strictly greater than the limit |
| NO_BUDGET | No budget has been set for the month |

**Relationships:** used by `Budget` (dependency), `BudgetController` (return type) and `MonthlySummary` (association, role `budgetStatus`).

## 3. BudgetController — control — `studentwallet.controller`
**Purpose:** all decisions for setting a budget and checking it (UC-09, UC-11).

| Visibility | Operation | Returns |
|---|---|---|
| + | BudgetController(validator: Validator) | (constructor) |
| + | setBudget(student: Student, monthText: String, limitText: String) | Budget |
| + | getBudget(student: Student, month: YearMonth) | Budget (null when none) |
| + | getAmountSpent(student: Student, month: YearMonth) | BigDecimal |
| + | getRemainingBudget(student: Student, month: YearMonth) | BigDecimal (null when no budget) |
| + | checkBudgetStatus(student: Student, month: YearMonth) | BudgetStatus |

The field `validator` is drawn as an **aggregation** role (one `Validator` is shared by three controllers), not as an attribute.

**Rules:**
- Every method receives the logged-in `Student` from the session and uses `student.getWallet()`. It never takes a student id from a form, so one student can never reach another's budget (FR-18, BR-12). A null student throws `IllegalArgumentException`.
- `setBudget` (UC-09): parses the month with `validator.parseMonth` (BR-11) and the amount with `validator.parseAmount` (BR-10). On invalid input it throws `IllegalArgumentException` with a clear message and stores nothing. Otherwise it calls `wallet.setBudget(month, limit)`, which creates the budget or replaces the existing one, and returns it.
- `getAmountSpent`: the total of the student's **expenses** from the first to the last day of the month, inclusive (BR-13). Income is not counted. It comes from `wallet.getExpensesInMonth(month)`.
- `getRemainingBudget`: null when there is no budget, otherwise `budget.getRemaining(spent)`.
- `checkBudgetStatus` (UC-11, read-only): `NO_BUDGET` when no budget exists, otherwise `budget.getStatus(spent)`.

**Relationships:** aggregation with `Validator`. Uses `Student`, `Wallet`, `Budget`, `BudgetStatus`. Aggregated by `SummaryController` (role `budgetController`) and by `WebServer`.

## 4. What these classes need from other members (proposed, to be confirmed)

| Needs | From | Operation |
|---|---|---|
| `Wallet` | Yoseph | `setBudget(month: YearMonth, limit: BigDecimal): Budget` (creates or replaces, one budget per month), `getBudget(month: YearMonth): Budget` (null when none), `getExpensesInMonth(month: YearMonth): BigDecimal` (expenses only, first to last day inclusive) |
| `Validator` | Thomas | `parseMonth(text: String): YearMonth` (BR-11), `parseAmount(text: String): BigDecimal` (BR-05, BR-10), each throwing `IllegalArgumentException` with a clear message |
| `PageRenderer` | Werkneh | `renderBudgetPage(student: Student, month: YearMonth, budget: Budget, spent: BigDecimal, status: BudgetStatus, message: String): String`. It calls `budget.getRemaining(spent)` when `budget` is not null |
| `WebServer` | Bisrat | gets the student from `sessionManager.getStudent(sessionId)`, redirects to login when null, catches `IllegalArgumentException` and re-renders the budget page with the message |

## 5. Traceability

| Class | Requirements | Use cases |
|---|---|---|
| Budget | FR-15, FR-16, FR-17 | UC-09, UC-11 |
| BudgetStatus | FR-17 | UC-09, UC-11 |
| BudgetController | FR-15 to FR-19 | UC-09, UC-11 |
