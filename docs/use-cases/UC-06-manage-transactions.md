# UC-06 Manage Transactions

| Field | Value |
|---|---|
| **ID** | UC-06 |
| **Name** | Manage Transactions |
| **Primary actor** | Student |
| **Related** | FR-09, FR-10, FR-13, FR-18, FR-19 · US-07, US-08, US-15, US-16 · BR-05 to BR-09 |
| **Author** | Yoseph Mulugeta (0703/17) |

**Brief description:** A student views their own transactions, newest first and filtered by month, and corrects or deletes a transaction.

## Preconditions
- The student is logged in (UC-02).

## Trigger
The student chooses **Transactions**.

## Main success scenario (view and filter)
| Step | Actor action | System response |
|---|---|---|
| 1 | Student chooses Transactions. | System shows the student's **own** transactions, newest first, each with its type (income or expense), date, amount, source or category, and description. The current balance is shown. |
| 2 | Student selects a month in the filter. | System validates the month (BR-11). |
| 3 | | System shows only the transactions from the first to the last day of that month, inclusive, newest first. |

## Alternative flows
- **1a. The student has no transactions:** the system shows "No transactions yet" with links to Add income and Add expense.
- **2a. The student chooses "All months":** the system shows all transactions again.
- **2b. The month is invalid:** the system shows an error message and keeps the list unchanged.
- **3a. No transaction exists in the chosen month:** the system shows "No transactions in this month".

### Edit a transaction (alternative flow E, starts after step 1)
| Step | Actor action | System response |
|---|---|---|
| E1 | Student chooses Edit on one of their transactions. | System shows a form with the current values. The type cannot be changed (an income stays an income, an expense stays an expense). |
| E2 | Student changes the values and submits. | System validates them with the same rules as UC-04 (income) or UC-05 (expense). |
| E3 | | System saves the changes and recalculates the total income, total expenses and remaining balance. |
| E4 | | System shows the updated list with a confirmation message. |

- **E2a. A value is invalid:** the system shows a message for each invalid field and keeps the old values. Nothing is changed.
- **E2b. The student cancels:** nothing is changed.

### Delete a transaction (alternative flow D, starts after step 1)
| Step | Actor action | System response |
|---|---|---|
| D1 | Student chooses Delete on one of their transactions. | System asks "Delete this transaction? This cannot be undone." with **Confirm** and **Cancel** (a step on the page itself). |
| D2 | Student chooses Confirm. | System removes the transaction. |
| D3 | | System recalculates the total income, total expenses and remaining balance. |
| D4 | | System shows the updated list with a confirmation message. |

- **D2a. The student chooses Cancel:** nothing is deleted.

## Exception flows
- **1b. The session has expired:** the system sends the student to the login page (UC-02). Nothing is changed.
- **E3a / D2b. The transaction does not exist, or belongs to another student** (for example, the number in the address was changed): the system shows "Transaction not found" and changes nothing. It never reveals that the transaction exists (FR-18).
- **E3b / D2c. The system cannot store the change:** the system shows a general error message and the transaction is unchanged.

## Business rules
- BR-13 A month runs from its first day to its last day, inclusive. A transaction on the last day is in the month, and one on the first day of the next month is not. *(from UC-11)*
- BR-16 Transactions are ordered by date, newest first. For the same date, the one added last comes first. *(proposed here, new)*

## Postconditions
- **View:** nothing is changed.
- **Edit, success:** the transaction has the new values and the balance is recalculated.
- **Delete, success:** the transaction no longer exists and the balance is recalculated.
- **Failure or cancel:** the stored data is unchanged.

## Acceptance criteria
- Given three transactions on different dates, when the student opens Transactions, then the newest date is first and only the student's own transactions are shown.
- Given a transaction on 31 March and another on 1 April, when the student filters March, then only the first is shown.
- Given an expense of 100.00, when the student edits the amount to 150.00, then the balance decreases by a further 50.00.
- Given an income of 200.00, when the student deletes it and confirms, then it disappears and the balance decreases by 200.00.
- Given the student chooses Delete and then Cancel, then the transaction remains.
- Given student B uses the address of student A's transaction to edit or delete it, then "Transaction not found" is shown and nothing is changed.
- Given the student edits an expense and removes its category, then an error is shown and the old values are kept.
