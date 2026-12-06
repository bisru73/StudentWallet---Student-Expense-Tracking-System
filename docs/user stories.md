# User Stories — StudentWallet

**Prepared by:** Dagim Arega (0179/17) · **Phase:** 2 (Requirements) · **Week:** 1

Format: *As a <type of user>, I would like to <goal>, in order to <justification>.*

**Actors:** **Guest** = a visitor who is not logged in. **Student** = a registered, logged-in user.

## Story overview

| ID | Story (short) | Related FR | Related use case |
|---|---|---|---|
| US-01 | Register an account | FR-01, FR-02 | UC-01 |
| US-02 | Log in | FR-03, FR-04 | UC-02 |
| US-03 | Log out | FR-05 | UC-03 |
| US-04 | View and update my profile | FR-06 | UC-10 |
| US-05 | Record income | FR-07 | UC-04 |
| US-06 | Record an expense with a category | FR-08, FR-11 | UC-05 |
| US-07 | View my transactions | FR-09 | UC-06 |
| US-08 | Edit or delete a transaction | FR-10 | UC-06 |
| US-09 | See spending per category | FR-12 | UC-08 |
| US-10 | See my balance | FR-13 | UC-07 |
| US-11 | View a monthly summary | FR-14 | UC-08 |
| US-12 | Set a monthly budget | FR-15 | UC-09 |
| US-13 | See spending against my budget | FR-16 | UC-09 |
| US-14 | Be told when I overspend | FR-17 | UC-09 |
| US-15 | Keep my data private | FR-18 | UC-01 to UC-10 |
| US-16 | Get clear messages for invalid input | FR-19 | UC-01 to UC-10 |

## Stories and acceptance criteria

### US-01 Register an account
**As a** guest, **I would like to** register with my full name, a username and a password, **in order to** keep my own private financial records.
- Given I am not registered, when I submit valid details, then my account is created and I can log in.
- Given the username already exists, when I submit, then I see "Username already taken" and no account is created.

### US-02 Log in
**As a** guest with an account, **I would like to** log in with my username and password, **in order to** access my records.
- Given valid credentials, when I log in, then I see my dashboard.
- Given a wrong username or wrong password, when I log in, then I see "Invalid username or password" and am not logged in.

### US-03 Log out
**As a** student, **I would like to** log out, **in order to** protect my records on a shared computer.
- Given I am logged in, when I choose Log out, then my session ends and I see the login page.
- Given I have logged out, when I open a protected page, then I am sent to the login page.

### US-04 View and update my profile
**As a** student, **I would like to** view and change my full name, **in order to** keep my details correct.
- Given I am logged in, when I change my name to a valid value, then the new name is saved and shown.
- Given I enter an empty name, when I save, then I see an error and the old name is kept.

### US-05 Record income
**As a** student, **I would like to** record money I receive (source, amount, date), **in order to** know how much money I have.
- Given an amount greater than 0 and a valid date, when I save, then the income appears in my transactions.
- Given an amount of 0 or less, when I save, then I see an error and nothing is stored.

### US-06 Record an expense with a category
**As a** student, **I would like to** record an expense with an amount, date and category, **in order to** see where my money goes.
- Given a valid amount, date and category, when I save, then the expense is stored under that category.
- Given no category is chosen, when I save, then I see an error and nothing is stored.

### US-07 View my transactions
**As a** student, **I would like to** see my transactions, newest first and filtered by month, **in order to** review what I did.
- Given I have transactions, when I open the list, then the newest is first and only my own are shown.

### US-08 Edit or delete a transaction
**As a** student, **I would like to** correct or remove a transaction, **in order to** fix my mistakes.
- Given an existing transaction of mine, when I change its amount to a valid value, then the balance is recalculated.
- Given an existing transaction of mine, when I delete it, then it no longer appears and the balance is recalculated.
### US-09 See spending per category
**As a** student, **I would like to** see my total expenses per category for a month, **in order to** know which categories use most of my money.
- Given expenses in several categories, when I choose a month, then each category total is correct.

### US-10 See my balance
**As a** student, **I would like to** see my total income, total expenses and remaining balance, **in order to** know how much I can still spend.
- Given income and expenses, when I open my dashboard, then remaining balance = total income − total expenses.

### US-11 View a monthly summary
**As a** student, **I would like to** see income, expenses and remaining balance for one month, **in order to** understand my monthly spending.
- Given transactions on the first and last day of a month, when I view that month, then both are included.
- Given a transaction on the last day of the previous month, when I view this month, then it is not included.

### US-12 Set a monthly budget
**As a** student, **I would like to** set a spending limit for a month, **in order to** control my spending.
- Given an amount greater than 0, when I save, then the budget is stored for that month.
- Given an amount of 0 or less, when I save, then I see an error and no budget is stored.

### US-13 See spending against my budget
**As a** student, **I would like to** see how much I spent and how much budget is left, **in order to** monitor my spending.
- Given a budget and expenses, when I view the month, then spent and remaining budget are shown.

### US-14 Be told when I overspend
**As a** student, **I would like to** be told when my expenses exceed my budget, **in order to** stop spending in time.
- Given expenses greater than the budget, when I view the month, then the month is marked as overspent.
- Given expenses exactly equal to the budget, then the month is not marked as overspent.

### US-15 Keep my data private
**As a** student, **I would like** other students not to see or change my records, **in order to** keep my finances private.
- Given I am logged in as student A, when I try to reach student B's records, then access is refused.

### US-16 Get clear messages for invalid input
**As a** student, **I would like to** see clear error messages when I enter invalid data, **in order to** correct it.
- Given invalid input in any form, when I submit, then I see what is wrong and my stored data is unchanged.