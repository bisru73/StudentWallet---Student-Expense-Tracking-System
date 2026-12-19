# Wallet and TransactionController — Class Specifications

**Prepared by:** Yoseph Mulugeta (0703/17) · **Phase:** 3 (System Design) · **Week:** 2
**Input to:** the shared Class Diagram (Thomas Mulugeta, 4911/17)
**Sources:** UC-04, UC-05, UC-06 · FR-07 to FR-14, FR-18, FR-19 · BR-05 to BR-09, BR-11, BR-13, BR-15, BR-16 · decision D2 (in-memory) · decision D3 (BigDecimal, 2 decimals)

**Conventions:** `-` private, `+` public. Java types. Money is `BigDecimal` with exactly two decimals. Amounts are compared with `compareTo`, never `equals`. A month is a `YearMonth` and runs from its first to its last day, inclusive.

## 1. Wallet — entity — `studentwallet.model`
**Purpose:** holds one student's transactions and budgets and calculates totals, balance and month figures. Created by `Student`, and deleted with it.

| Visibility | Attribute | Type |
|---|---|---|
| - | nextTransactionId | int |

The lists `transactions` and `budgets` are **not** attributes. They come from the composition roles (see Relationships).

| Visibility | Operation | Returns |
|---|---|---|
| + | Wallet() | (constructor, empty wallet, first id is 1) |
| + | addIncome(amount: BigDecimal, date: LocalDate, source: String, description: String) | Income |
| + | addExpense(amount: BigDecimal, date: LocalDate, category: Category, description: String) | Expense |
| + | findTransaction(id: int) | Transaction (null when not found) |
| + | updateIncome(id: int, amount: BigDecimal, date: LocalDate, source: String, description: String) | void |
| + | updateExpense(id: int, amount: BigDecimal, date: LocalDate, category: Category, description: String) | void |
| + | removeTransaction(id: int) | boolean |
| + | getTransactions() | List<Transaction> |
| + | getTransactionsInMonth(month: YearMonth) | List<Transaction> |
| + | getTotalIncome() | BigDecimal |
| + | getTotalExpenses() | BigDecimal |
| + | getBalance() | BigDecimal |
| + | getIncomeInMonth(month: YearMonth) | BigDecimal |
| + | getExpensesInMonth(month: YearMonth) | BigDecimal |
| + | getExpensesByCategory(month: YearMonth) | Map<Category, BigDecimal> |
| + | setBudget(month: YearMonth, limit: BigDecimal) | Budget |
| + | getBudget(month: YearMonth) | Budget (null when none) |

**Rules:**
- **Ids:** the wallet assigns ids starting at 1, increasing by 1, and never reuses an id after a delete.
- **Order (BR-16):** `getTransactions()` and `getTransactionsInMonth()` return transactions **newest date first**. For the same date, the higher id (added last) comes first. They return a **copy**, so the caller cannot change the wallet's own list.
- **Month filter (BR-13):** a transaction is in a month when its date is from the first to the last day of that month, inclusive. This is the only place where this rule is applied. `isInMonth` on `Transaction` is used by all month methods.
- **Totals:** `getTotalIncome` and `getTotalExpenses` add up every income or every expense, `getBalance` is total income − total expenses. The balance can be negative (BR-15). An empty wallet returns 0.00, never null.
- **Month figures:** `getIncomeInMonth` and `getExpensesInMonth` use only transactions in the month. `getExpensesByCategory` returns a map that contains **all five categories**, with 0.00 for a category without expenses. Income is never counted as expense.
- **Update:** `updateIncome` and `updateExpense` change the transaction with that id. They throw `IllegalArgumentException("Transaction not found")` when the id doesn't exist, and also when the transaction is of the other type (an income cannot be edited with `updateExpense`). The type of a transaction never changes.
- **Remove:** `removeTransaction` returns true when it removed a transaction and false when the id doesn't exist.
- **Budgets:** `setBudget` creates the budget for that month or replaces the limit of the existing one, so there is **at most one budget per month**. It returns the budget. `getBudget` returns null when none exists. Budget values are validated in `Budget`.
- **Null arguments** throw `IllegalArgumentException`. Whether an amount is above 0 is checked by `Transaction`. Format, maximum, decimals and future dates are checked once, in `Validator` (used by the controller), and not repeated here.

**Relationships:**
- **Composition:** `Student` ◆— 1 `Wallet` (role `wallet`). The student creates the wallet.
- **Composition:** `Wallet` ◆— 0..* `Transaction` (role `transactions`) and `Wallet` ◆— 0..* `Budget` (role `budgets`). The wallet owns them and they are deleted with it.
- Uses `Income`, `Expense`, `Category` and `YearMonth`.

## 2. TransactionController — control — `studentwallet.controller`
**Purpose:** all decisions for recording, listing, editing and deleting income and expenses (UC-04, UC-05, UC-06).

| Visibility | Operation | Returns |
|---|---|---|
| + | TransactionController(validator: Validator) | (constructor) |
| + | recordIncome(student: Student, amountText: String, dateText: String, source: String, description: String) | Income |
| + | recordExpense(student: Student, amountText: String, dateText: String, categoryText: String, description: String) | Expense |
| + | listTransactions(student: Student, monthText: String) | List<Transaction> |
| + | updateIncome(student: Student, id: int, amountText: String, dateText: String, source: String, description: String) | void |
| + | updateExpense(student: Student, id: int, amountText: String, dateText: String, categoryText: String, description: String) | void |
| + | deleteTransaction(student: Student, id: int) | void |

The field `validator` is drawn as an **aggregation** role (one `Validator` is shared by three controllers), not as an attribute.

**Rules:**
- **Own data only (FR-18):** every method receives the logged-in `Student` from the session and uses `student.getWallet()`. It never takes a student id from a form. A null student throws `IllegalArgumentException`.
- **Validation:** it uses `validator.parseAmount` (BR-05), `parseDate` (BR-06), `isValidSource` (BR-07, income only), `isValidDescription` (BR-08), `parseCategory` (BR-09, expense only) and `parseMonth` (BR-11). On any invalid value it throws `IllegalArgumentException` with a clear message and **changes nothing** (FR-19).
- `recordIncome` (UC-04) and `recordExpense` (UC-05) validate, then call `wallet.addIncome` or `wallet.addExpense`, and return the new transaction.
- `listTransactions` (UC-06): when `monthText` is null or empty it returns all transactions, otherwise only those in the parsed month, newest first.
- `updateIncome` and `updateExpense` validate with the same rules as recording, then call the wallet. A missing id (or one that belongs to another student, which cannot be found in this wallet) throws `IllegalArgumentException("Transaction not found")`. The message is the same in both cases, so it never reveals that another student's transaction exists.
- `deleteTransaction` calls `wallet.removeTransaction(id)` and throws `IllegalArgumentException("Transaction not found")` when it returns false. The confirmation step ("Delete this transaction?") is part of the web page, not of this class.

**Relationships:** aggregation with `Validator` (role `validator`). Uses `Student`, `Wallet`, `Transaction`, `Income`, `Expense`. Aggregated by `WebServer` (role `transactionController`).

## 3. What these classes need from other members (to be confirmed)

| Needs | From | Operation |
|---|---|---|
| `Transaction`, `Income`, `Expense` | Thomas | constructors with id, amount, date, description (and source or category); setters for amount, date, description (and source or category); `isInMonth(month: YearMonth): boolean`; `getAmount(): BigDecimal` |
| `Category` | Thomas | enumeration FOOD, TRANSPORTATION, INTERNET, EDUCATIONAL_MATERIALS, OTHER |
| `Validator` | Thomas | `parseAmount`, `parseDate`, `parseMonth`, `parseCategory`, `isValidSource`, `isValidDescription`, each throwing `IllegalArgumentException` with a clear message |
| `Budget` | Bereket | constructor `Budget(month: YearMonth, limit: BigDecimal)` and `setLimit(limit: BigDecimal): void` |

## 4. What other members need from these classes (confirmed by this spec)

| Who | Uses |
|---|---|
| Dagim (`Student`) | `Wallet()` public no-argument constructor |
| Bereket (`BudgetController`) | `setBudget`, `getBudget`, `getExpensesInMonth` |
| Werkneh (`SummaryController`, `MonthlySummary`) | `getTotalIncome`, `getTotalExpenses`, `getBalance`, `getIncomeInMonth`, `getExpensesInMonth`, `getExpensesByCategory`, `getTransactionsInMonth` |
| Bisrat (`WebServer`) | `TransactionController` methods above |

## 5. Traceability

| Class | Requirements | Use cases |
|---|---|---|
| Wallet | FR-07 to FR-14, FR-16, FR-18 | UC-04, UC-05, UC-06, UC-07, UC-08, UC-09, UC-11 |
| TransactionController | FR-07 to FR-11, FR-18, FR-19 | UC-04, UC-05, UC-06 |
