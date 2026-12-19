# UC-04 Record Income

| Field | Value |
|---|---|
| **ID** | UC-04 |
| **Name** | Record Income |
| **Primary actor** | Student |
| **Related** | FR-07, FR-13, FR-18, FR-19 · US-05, US-15, US-16 · BR-05, BR-06, BR-07, BR-08 |
| **Author** | Yoseph Mulugeta (0703/17) |

**Brief description:** A student records money they receive (for example an allowance or a payment), so that it is added to their total income and balance.

## Preconditions
- The student is logged in (UC-02).

## Trigger
The student chooses **Add income**.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Student chooses Add income. | System shows a form: amount (ETB), date (today by default), source and description (optional). |
| 2 | Student fills in the form and submits. | System validates every field (BR-05 to BR-08). |
| 3 | | System stores the income in the **logged-in student's own wallet**. |
| 4 | | System recalculates the total income, total expenses and remaining balance (FR-13). |
| 5 | | System shows the transaction list with the new income first, the updated balance and a confirmation message. |

## Alternative flows
- **2a. One or more fields are invalid** (amount, date, source or description): the system shows a message for each invalid field, keeps the values the student entered and returns to the form. Nothing is stored.
- **2b. The student cancels:** nothing is stored and the student returns to the previous page.

## Exception flows
- **1a. The session has expired:** the system sends the student to the login page (UC-02). Nothing is stored.
- **3a. The system cannot store the income:** the system shows a general error message. Nothing is stored and the balance is unchanged.

## Business rules (from `Requirements.md`)
- BR-05 Amount: greater than 0, at most 2 decimal places, at most 1,000,000.00 ETB.
- BR-06 Date: required, a valid calendar date, not later than today.
- BR-07 Source: required, 2–50 characters.
- BR-08 Description: optional, at most 100 characters.

## Postconditions
- **Success:** the income exists in the student's wallet, and the total income and the remaining balance have increased by exactly the amount. The record belongs to this student only.
- **Failure:** nothing is stored and the totals are unchanged.

## Acceptance criteria
- Given a valid amount of 500.00, a date of today and the source "Family", when the student submits, then the income is stored and the balance increases by 500.00.
- Given an amount of 0.00, when the student submits, then an error is shown and nothing is stored.
- Given an amount of 0.01 (the smallest valid amount) and an amount of 1,000,000.00 (the largest), then both are accepted. Given 1,000,000.01, then it is rejected.
- Given a date of today, then it is accepted. Given tomorrow's date, then it is rejected.
- Given a source of 1 character, then it is rejected. Given 2 characters, then it is accepted.
- Given an amount with three decimal places (for example 10.555), then it is rejected.
- Given student A records an income, when student B views their transactions, then B does not see it.
