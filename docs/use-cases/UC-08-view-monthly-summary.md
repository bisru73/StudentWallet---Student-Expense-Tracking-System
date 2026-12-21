# UC-08 View Monthly Summary

| Field | Value |
|---|---|
| **ID** | UC-08 |
| **Name** | View Monthly Summary |
| **Primary actor** | Student |
| **Includes** | UC-11 Check Budget Status |
| **Related** | FR-12, FR-14, FR-16, FR-17, FR-18, FR-19 · US-09, US-11, US-13, US-14, US-15, US-16 · BR-11, BR-13 |
| **Author** | Werkneh shumie (2010/17) |

**Brief description:** A student chooses a month and sees that month's income, expenses and remaining balance, the expenses per category, and how the month compares with the budget.

## Preconditions
- The student is logged in (UC-02).

## Trigger
The student chooses **Monthly Summary**.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Student chooses Monthly Summary. | System shows a month selector with the current month selected. |
| 2 | Student keeps or selects a month and submits. | System validates the month (BR-11). |
| 3 | | System calculates, from the **logged-in student's own wallet only**, the income and the expenses of that month. It counts only transactions from the first to the last day of the month, inclusive (BR-13). |
| 4 | | System calculates the remaining balance of the month = income of the month − expenses of the month. |
| 5 | | System calculates the total of the expenses for each category: Food, Transportation, Internet, Educational materials, Other (0.00 when a category has no expense). |
| 6 | | System performs **UC-11 Check Budget Status** for that month. |
| 7 | | System shows the summary: month, income, expenses, remaining balance, the five category totals, and the budget part (limit, amount spent, amount remaining and status). |

## Alternative flows
- **2a. The month is invalid:** the system shows an error message and keeps the previous summary. Nothing is calculated.
- **2b. The student cancels:** nothing changes.
- **3a. The month has no transactions:** income, expenses, the balance and every category show 0.00, with the text "No transactions in this month".
- **6a. No budget is set for the month:** the budget part shows "No budget set for this month". The rest of the summary is shown as usual.
- **6b. Expenses are greater than the budget:** the budget part shows "Over budget by X" (FR-17).
- **6c. Expenses are less than or equal to the budget:** the budget part shows "Within budget" and the amount remaining. Expenses exactly equal to the budget are within budget.

## Exception flows
- **1a. The session has expired:** the system sends the student to the login page (UC-02). Nothing is shown.
- **3b. The transactions cannot be read:** the system shows a general error message and no summary.

## Business rules
- BR-11 The month must be a valid year and month. *(from `Requirements.md`)*
- BR-13 A month runs from its first to its last day, inclusive. An expense on the last day counts. A transaction on the first day of the next month does not. *(from UC-11)*
- BR-18 The remaining balance of a summary covers **that month only**. The balance over all months is shown by UC-07. *(proposed here, new)*
- Income is never counted as an expense.

## Postconditions
- **Success:** the summary is shown and nothing is changed (read-only).
- **Failure:** no summary is shown and nothing is changed.

## Acceptance criteria
- Given income of 3000.00 and expenses of 1000.00 in the month, then the summary shows a remaining balance of 2000.00.
- Given an expense on the last day of March and one on 1 April, when the student views March, then only the first is counted.
- Given an expense on the first day of the month, then it is counted in that month.
- Given expenses of Food 300.00 and Transportation 100.00, then the summary shows Food 300.00, Transportation 100.00 and 0.00 for Internet, Educational materials and Other.
- Given a budget of 1000.00 and expenses of 999.99, then the status is within budget and 0.01 remains.
- Given a budget of 1000.00 and expenses of exactly 1000.00, then the status is within budget and 0.00 remains.
- Given a budget of 1000.00 and expenses of 1000.01, then the status is over budget by 0.01.
- Given no budget for the month, then "No budget set for this month" is shown.
- Given an invalid month, then an error is shown and no summary is calculated.
- Given student A has transactions, when student B views the same month, then B's summary contains nothing of A's.