# UC-07 View Balance

| Field | Value |
|---|---|
| **ID** | UC-07 |
| **Name** | View Balance |
| **Primary actor** | Student |
| **Related** | FR-13, FR-18 · US-10, US-15 · NFR-04 |
| **Author** | Werkneh shumie (2010/17) |

**Brief description:** A student sees their total income, total expenses and remaining balance, calculated automatically from all of their recorded transactions.

## Preconditions
- The student is logged in (UC-02).

## Trigger
The student opens the **Dashboard** (shown after login) or chooses **Balance**.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Student opens the Dashboard. | System reads the transactions of the **logged-in student's own wallet only**. |
| 2 | | System adds up all income and all expenses, over all months. |
| 3 | | System calculates the remaining balance = total income − total expenses. |
| 4 | | System shows the total income, total expenses and remaining balance, each with two decimals and the currency ETB. |

## Alternative flows
- **2a. The student has no transactions:** total income, total expenses and the balance are all shown as 0.00.
- **3a. Expenses are higher than income:** the balance is shown as a negative amount (for example -200.00), with the text "Your expenses are higher than your income".

## Exception flows
- **1a. The session has expired:** the system sends the student to the login page (UC-02). Nothing is shown.
- **2b. The transactions cannot be read:** the system shows a general error message. No amounts are shown.

## Business rules
- BR-17 The balance covers **all months**. The balance of one month is shown by UC-08. *(proposed here, new)*
- Amounts are exact to two decimals. 0.10 + 0.20 is exactly 0.30 (NFR-04).

## Postconditions
- **Success:** the figures are shown and nothing is changed (read-only). The balance always reflects the latest recorded, edited and deleted transactions (FR-13).
- **Failure:** nothing is shown and nothing is changed.

## Acceptance criteria
- Given income of 5000.00 and expenses of 1200.50, when the student opens the Dashboard, then the balance is 3799.50.
- Given no transactions, then total income, total expenses and the balance are all 0.00.
- Given income of 100.00 and expenses of 300.00, then the balance is shown as -200.00.
- Given a balance of 500.00, when the student records an expense of 50.00 (UC-05), then the balance shown afterwards is 450.00.
- Given a transaction that is edited or deleted (UC-06), then the balance shown afterwards is recalculated.
- Given amounts of 0.10 and 0.20 as income, then the total income is exactly 0.30.
- Given student A has transactions, when student B opens the Dashboard, then B's figures contain nothing of A's.