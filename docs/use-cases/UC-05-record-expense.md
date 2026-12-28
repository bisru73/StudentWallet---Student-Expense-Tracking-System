# UC-05 Record Expense

| Field | Value |
|---|---|
| **ID** | UC-05 |
| **Name** | Record Expense |
| **Primary actor** | Student |
| **Related** | FR-08, FR-11, FR-13, FR-18, FR-19 · US-06, US-15, US-16 · BR-05, BR-06, BR-08, BR-09 |
| **Author** | Yoseph Mulugeta (0703/17) |

**Brief description:** A student records money they spend and assigns it to one category, so that it is subtracted from their balance and can be summarised later.

## Preconditions
- The student is logged in (UC-02).

## Trigger
The student chooses **Add expense**.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Student chooses Add expense. | System shows a form: amount (ETB), date (today by default), category (Food, Transportation, Internet, Educational materials, Other) and description (optional). |
| 2 | Student fills in the form and submits. | System validates every field (BR-05, BR-06, BR-08, BR-09). |
| 3 | | System stores the expense, with its category, in the **logged-in student's own wallet**. |
| 4 | | System recalculates the total income, total expenses and remaining balance (FR-13). |
| 5 | | System shows the transaction list with the new expense first, the updated balance and a confirmation message. |

## Alternative flows
- **2a. One or more fields are invalid** (amount, date, category or description): the system shows a message for each invalid field, keeps the values the student entered and returns to the form. Nothing is stored.
- **2b. No category is chosen:** the system shows "Please choose a category" and returns to the form. Nothing is stored.
- **2c. The student cancels:** nothing is stored and the student returns to the previous page.

## Exception flows
- **1a. The session has expired:** the system sends the student to the login page (UC-02). Nothing is stored.
- **3a. The system cannot store the expense:** the system shows a general error message. Nothing is stored and the balance is unchanged.

## Business rules
- BR-05 Amount: greater than 0, at most 2 decimal places, at most 1,000,000.00 ETB. *(from `Requirements.md`)*
- BR-06 Date: required, a valid calendar date, not later than today. *(from `Requirements.md`)*
- BR-08 Description: optional, at most 100 characters. *(from `Requirements.md`)*
- BR-09 Category: required, exactly one of Food, Transportation, Internet, Educational materials, Other. *(from `Requirements.md`)*
- BR-15 An expense larger than the current balance is allowed, and the remaining balance is then shown as a negative amount. *(proposed here, new)*
- Budget warnings are not shown on this page. They are shown by UC-08 and UC-09 (via UC-11).

## Postconditions
- **Success:** the expense exists in the student's wallet with exactly one category, and the total expenses have increased and the remaining balance has decreased by exactly the amount. The record belongs to this student only.
- **Failure:** nothing is stored and the totals are unchanged.

## Acceptance criteria
- Given an amount of 50.00, the category Food and a date of today, when the student submits, then the expense is stored under Food and the balance decreases by 50.00.
- Given no category, when the student submits, then an error is shown and nothing is stored.
- Given an amount of 0.00, then it is rejected. Given 0.01, then it is accepted.
- Given a date of tomorrow, then it is rejected.
- Given a category that is not in the list (for example altered in the address bar), then it is rejected.
- Given an expense of 300.00 and a balance of 100.00, then the expense is stored and the balance shows -200.00.
- Given student A records an expense, when student B views their transactions or the monthly summary, then B does not see it.
