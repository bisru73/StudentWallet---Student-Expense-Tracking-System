# Web Classes — Class Specifications

**Prepared by:** Bisrat Getachew (0169/17) · **Phase:** 3 (System Design) · **Week:** 2

**Input to:** the shared Class Diagram (Thomas Mulugeta, 4911/17)

**Sources:** UC-01 to UC-11 · FR-03, FR-05, FR-18, FR-19 · NFR-02, NFR-03, NFR-06, NFR-07, NFR-09 · decision D1 (embedded JDK HTTP server, server-rendered HTML) · decision D2 (in-memory, no database)

**Conventions:** `-` private, `+` public. Java types. The web layer is thin: it routes requests, reads forms and shows pages. **It contains no business rules.** Those live in the controllers (NFR-06).

## 1. WebServer — boundary — `studentwallet.web`

**Purpose:** receives HTTP requests from the browser, finds the logged-in student, calls the right controller and returns the HTML page. It uses the HTTP server built into the JDK (`com.sun.net.httpserver.HttpServer`), so no library or framework is needed.

| Visibility | Attribute | Type |
|---|---|---|
| - | port | int |

The six collaborators are **not** attributes. They are drawn as aggregation roles: `authController`, `transactionController`, `budgetController`, `summaryController`, `sessionManager`, `pageRenderer`.

| Visibility | Operation | Returns |
|---|---|---|
| + | WebServer(port: int, authController: AuthController, transactionController: TransactionController, budgetController: BudgetController, summaryController: SummaryController, sessionManager: SessionManager, pageRenderer: PageRenderer) | (constructor) |
| + | start() | void |
| + | stop() | void |
| + | {static} parseFormData(body: String) | Map<String, String> |

Request handlers are **private helper methods** added during implementation. They are not part of the class diagram, and adding them changes no public signature.

**Rules:**

- **Session (FR-18, NFR-02):** after login the server sends the session id in a cookie named `SESSIONID` (`Path=/`, `HttpOnly`). On every protected request it calls `sessionManager.getStudent(sessionId)`. When that returns null the server redirects to `/login`, and **no controller is called**. The student is never taken from a form field or from the address.
- **Errors (FR-19):** a controller's `IllegalArgumentException` is caught and its message is shown on the same page, through `PageRenderer`, with the entered values kept. Any other exception shows a general error page and details are not shown to the user.
- **Output:** only `PageRenderer` builds HTML. Every user-entered value is escaped there (NFR-09).
- **Changes use POST** (record, edit, delete, login, logout, budget). Reading uses GET.
- **Unknown paths** return a 404 page. A wrong method returns 405.
- **Start-up:** `start()` listens on `port` (default 8080). `stop()` releases the port.
- **`parseFormData(body)`:** splits `key=value` pairs separated by `&`, decodes `%XX` and `+` (UTF-8), and returns a map. A null or empty body returns an empty map. A key without `=` gets the value `""`. A malformed percent sequence (for example `%G1`) throws `IllegalArgumentException("Invalid form data")`. It is static so it can be tested without a server (NFR-06).

**Routes**

| Method | Path | Use case | Controller call |
|---|---|---|---|
| GET | `/` | | redirect to `/dashboard` (logged in) or `/login` |
| GET, POST | `/register` | UC-01 | `authController.register(fullName, username, password, confirmPassword)` |
| GET, POST | `/login` | UC-02 | `authController.login(username, password)`, then sets the cookie |
| POST | `/logout` | UC-03 | `authController.logout(sessionId)`, clears the cookie |
| GET | `/dashboard` | UC-07 | `pageRenderer.renderDashboard(student)` |
| GET, POST | `/profile` | UC-10 | `authController.updateFullName(student, newFullName)` |
| GET | `/transactions` | UC-04, UC-05, UC-06 | `transactionController.listTransactions(student, monthText)` |
| POST | `/transactions/income` | UC-04 | `transactionController.recordIncome(...)` |
| POST | `/transactions/expense` | UC-05 | `transactionController.recordExpense(...)` |
| POST | `/transactions/update` | UC-06 | `updateIncome(...)` or `updateExpense(...)` |
| POST | `/transactions/delete` | UC-06 | `transactionController.deleteTransaction(student, id)` |
| GET, POST | `/budget` | UC-09, UC-11 | `budgetController.setBudget(...)`, `getBudget`, `getAmountSpent`, `checkBudgetStatus` |
| GET | `/summary` | UC-08 | `summaryController.getMonthlySummary(student, monthText)` |

Public pages are `/`, `/login` and `/register`. All others are protected.

**Relationships:** aggregation with `AuthController`, `TransactionController`, `BudgetController`, `SummaryController`, `SessionManager` and `PageRenderer`. Uses `Student` and `Map`.

## 2. StudentWalletApp — entry point — `studentwallet`

**Purpose:** starts the application. It creates the shared objects once and passes them in, so every class can be tested without the server.

| Visibility | Operation | Returns |
|---|---|---|
| + | {static} main(args: String[]) | void |

**Rules:** `main` creates the objects in this order, because later ones need earlier ones:

1. `Validator`, `PasswordHasher`, `StudentRepository`, `SessionManager`
2. `AuthController(studentRepository, passwordHasher, validator, sessionManager)`
3. `TransactionController(validator)` and `BudgetController(validator)`
4. `SummaryController(budgetController, validator)`
5. `PageRenderer()`
6. `WebServer(port, authController, transactionController, budgetController, summaryController, sessionManager, pageRenderer)`, then `start()`

The port is 8080, or the first command-line argument. It prints the address to open in the browser. All data lives in memory and is lost when the program stops.

**Relationships:** dependency «create» on `WebServer` and on the objects above.

## 3. What these classes need from other members (to be confirmed)

| Needs | From | Operations |
|---|---|---|
| `AuthController`, `SessionManager` | Dagim | `register`, `login`, `logout`, `updateFullName`; `createSession`, `getStudent`, `endSession` |
| `TransactionController` | Yoseph | `recordIncome`, `recordExpense`, `listTransactions`, `updateIncome`, `updateExpense`, `deleteTransaction` |
| `BudgetController` | Bereket | `setBudget`, `getBudget`, `getAmountSpent`, `checkBudgetStatus` |
| `SummaryController`, `PageRenderer` | Werkneh | `getMonthlySummary`; `renderLoginPage`, `renderRegisterPage`, `renderDashboard`, `renderProfilePage`, `renderTransactionsPage`, `renderBudgetPage`, `renderSummaryPage` |

## 4. Traceability

| Class | Requirements | Use cases |
|---|---|---|
| WebServer | FR-03, FR-05, FR-18, FR-19, NFR-02, NFR-03, NFR-06, NFR-07 | UC-01 to UC-11 (as the entry point) |
| StudentWalletApp | NFR-06, NFR-07, NFR-08 | all |
