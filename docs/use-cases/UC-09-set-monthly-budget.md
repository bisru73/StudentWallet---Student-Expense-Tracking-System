# UC-09 Set Monthly Budget

| Field | Value |
|---|---|
| **ID** | UC-09 |
| **Name** | Set Monthly Budget |
| **Primary actor** | Student |
| **Includes** | UC-11 Check Budget Status |
| **Related** | FR-15, FR-16, FR-17, FR-18, FR-19 · US-12, US-13, US-14, US-15, US-16 · BR-05, BR-10, BR-11 |
| **Author** | Bereket Haile (0141/17) |

**Brief description:** A student sets or updates the spending limit for a month and sees how much of it has been spent and whether it has been exceeded.

## Preconditions
- The student is logged in (UC-02).

## Trigger
The student chooses **Budget**.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Student chooses Budget. | System shows a form with the month (current month by default) and the budget amount. If a budget already exists for that month, its amount is shown. |
| 2 | Student selects a month, enters the amount and submits. | System validates the amount (BR-10) and the month (BR-11). |
| 3 | | System stores the budget for that student and month. An existing budget for the same month is replaced (a student has at most one budget per month). |
| 4 | | System performs **UC-11 Check Budget Status** for that month. |
| 5 | | System shows the budget, the amount spent, the amount remaining and the status (within budget or over budget). |

## Alternative flows
- **2a. The amount is invalid** (0 or less, more than two decimals, above the limit): the system shows an error message, keeps the old budget unchanged and returns to the form. Nothing is stored.
- **2b. The month is invalid:** the system shows an error message and returns to the form. Nothing is stored.
- **2c. The student cancels:** nothing is changed.
- **1a. No budget exists yet for the month:** the form is empty. The student continues at step 2.
- **5a. Expenses exceed the budget:** the system shows the month as **over budget** and the amount by which it is exceeded (result of UC-11).

## Exception flows
- **1b. The session has expired:** the system sends the student to the login page (UC-02). Nothing is changed.
- **3a. The system cannot store the budget:** the system shows a general error message and the old budget remains.

## Postconditions
- **Success:** the student has exactly one budget for the chosen month with the new amount. It belongs to this student only.
- **Failure:** the stored budget is unchanged.

## Acceptance criteria
- Given a valid month and an amount of 500.00, when the student submits, then the budget is stored and shown.
- Given an amount of 0.00, when the student submits, then an error is shown and no budget is stored.
- Given an amount of 0.01 (the smallest valid amount), when the student submits, then the budget is stored.
- Given an existing budget of 500.00 for a month, when the student sets 800.00 for the same month, then the month has one budget of 800.00.
- Given a budget of 1000.00 and expenses of 1000.00, then the month is **not** over budget. Given expenses of 1000.01, then it is over budget (decided by UC-11).
- Given student A has a budget, when student B opens the budget page, then B does not see A's budget.
