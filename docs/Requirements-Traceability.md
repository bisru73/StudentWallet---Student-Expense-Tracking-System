# Requirements Traceability Matrix — StudentWallet

**Maintained by:** Werkneh shumie (2010/17) · **Phase:** 2–5 · **Created:** Week 1
**Chain:** Requirement → User Story → Use Case → Design Element → Java Class/Method → Test Case

**Status:** Week 1. User stories and use cases are filled in. **Design elements** are taken from the class specs and the Stage 2 class list. **Java methods** are planned names and are confirmed or corrected in Week 3. **Test cases** are filled in in Week 4. Cells marked TBD are not done yet.

## Functional requirements

| Req. | User story | Use case | Design element | Java class / method (planned) | Test case |
|---|---|---|---|---|---|
| FR-01 | US-01 | UC-01 | Student, AuthController, PasswordHasher, StudentRepository | `AuthController.register`, `PasswordHasher.hash` | TBD |
| FR-02 | US-01, US-16 | UC-01 | AuthController, StudentRepository, Validator | `AuthController.register`, `StudentRepository.existsByUsername`, `Validator.isValidUsername` | TBD |
| FR-03 | US-02 | UC-02 | AuthController, PasswordHasher, SessionManager | `AuthController.login`, `PasswordHasher.verify`, `SessionManager.createSession` | TBD |
| FR-04 | US-02 | UC-02 | AuthController | `AuthController.login` (same message for both errors) | TBD |
| FR-05 | US-03 | UC-03 | AuthController, SessionManager | `AuthController.logout`, `SessionManager.endSession` | TBD |
| FR-06 | US-04 | UC-10 | Student, AuthController | `AuthController.updateFullName`, `Student.setFullName` | TBD |
| FR-07 | US-05 | UC-04 | Wallet, Income, TransactionController | `TransactionController.recordIncome`, `Wallet.addIncome` | TBD |
| FR-08 | US-06 | UC-05 | Wallet, Expense, TransactionController | `TransactionController.recordExpense`, `Wallet.addExpense` | TBD |
| FR-09 | US-07 | UC-06 | Wallet, TransactionController | `TransactionController.listTransactions`, `Wallet.getTransactions`, `Wallet.getTransactionsInMonth` | TBD |
| FR-10 | US-08 | UC-06 | Wallet, TransactionController | `TransactionController.updateIncome`, `updateExpense`, `deleteTransaction`, `Wallet.removeTransaction` | TBD |
| FR-11 | US-06 | UC-05 | Category, Expense, Validator | `Expense.setCategory`, `Validator.parseCategory` | TBD |
| FR-12 | US-09 | UC-08 | SummaryController, MonthlySummary, Wallet | `SummaryController.getMonthlySummary`, `Wallet.getExpensesByCategory` | TBD |
| FR-13 | US-10 | UC-07 | SummaryController, Wallet | `SummaryController.getBalance`, `Wallet.getBalance`, `Wallet.getTotalIncome`, `Wallet.getTotalExpenses` | TBD |
| FR-14 | US-11 | UC-08 | SummaryController, MonthlySummary, Wallet, Transaction | `SummaryController.getMonthlySummary`, `Wallet.getIncomeInMonth`, `Wallet.getExpensesInMonth`, `Transaction.isInMonth` | TBD |
| FR-15 | US-12 | UC-09 | Budget, BudgetController, Wallet | `BudgetController.setBudget`, `Wallet.setBudget` | TBD |
| FR-16 | US-13 | UC-09, UC-11 | Budget, BudgetController | `BudgetController.getAmountSpent`, `BudgetController.getRemainingBudget`, `Budget.getRemaining` | TBD |
| FR-17 | US-14 | UC-11 | Budget, BudgetStatus, BudgetController | `BudgetController.checkBudgetStatus`, `Budget.getStatus` | TBD |
| FR-18 | US-15 | UC-01 to UC-10 | All controllers, SessionManager, Wallet | Controllers receive the logged-in `Student`. `SessionManager.getStudent` | TBD |
| FR-19 | US-16 | UC-01 to UC-10 | Validator, WebServer, PageRenderer | `Validator.*`, errors shown by `WebServer` and `PageRenderer` | TBD |

## Non-functional requirements

| Req. | Design element | Java class / method (planned) | Verification |
|---|---|---|---|
| NFR-01 | PasswordHasher | `PasswordHasher.hash`, `PasswordHasher.verify` | TBD (unit test) |
| NFR-02 | SessionManager | `SessionManager.getStudent`, `SessionManager.isActive` | TBD (unit test) |
| NFR-03 | WebServer | pages with up to 1,000 transactions | TBD (manual timing) |
| NFR-04 | Transaction, Wallet, Budget, MonthlySummary | `BigDecimal` with two decimals | TBD (unit tests) |
| NFR-05 | PageRenderer | simple forms | TBD (trial with classmates) |
| NFR-06 | Controllers and entities | no server needed to test | TBD (test suite runs) |
| NFR-07 | Whole application | plain Java | TBD (manual) |
| NFR-08 | `build.xml` | target `jar` | TBD (`ant jar`) |
| NFR-09 | PageRenderer | `PageRenderer.escapeHtml` | TBD (unit test) |

## How this file is updated

| Week | Update | By |
|---|---|---|
| 1 | Requirements, user stories and use cases (this version) | Werkneh |
| 2 | Design elements checked against the Class Diagram | Werkneh |
| 3 | Java class and method names confirmed from the code | Each member sends corrections to Werkneh |
| 4 | Test cases linked to every row | Each member sends their test names to Werkneh |

## Change log

| Version | Change | By |
|---|---|---|
| 1.0 | First version, Week 1 | Werkneh shumie |