# UC-11 Check Budget Status

| Field | Value |
|---|---|
| **ID** | UC-11 |
| **Name** | Check Budget Status |
| **Primary actor** | Student (indirect: this use case is always included by UC-08 and UC-09, it is not started by the student directly) |
| **Included by** | UC-08 View Monthly Summary, UC-09 Set Monthly Budget |
| **Related** | FR-16, FR-17, FR-18 · US-13, US-14, US-15 · BR-05 |
| **Author** | Bereket Haile (0141/17) |

**Brief description:** For a given month, the system compares the student's total expenses with the student's budget and reports the amount spent, the amount remaining and whether the month is within or over budget.

## Preconditions
- The student is logged in.
- A month has been selected by the calling use case (UC-08 or UC-09).

## Trigger
UC-08 or UC-09 reaches its budget check step.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | | System receives the student and the month from the calling use case. |
| 2 | | System adds up the student's **expenses** from the first to the last day of that month, inclusive (the same date rule as FR-14). Income is not counted. |
| 3 | | System finds the student's budget for that month. |
| 4 | | System calculates the amount remaining = budget − expenses. |
| 5 | | System sets the status: **over budget** if expenses are strictly greater than the budget, otherwise **within budget** (FR-17). |
| 6 | | System returns the amount spent, the amount remaining and the status to the calling use case. |

## Alternative flows
- **2a. The student has no expenses in the month:** the amount spent is 0.00 and the status is within budget.
- **3a. No budget is set for the month:** the status is **no budget set**. The system returns only the amount spent, and the calling use case shows "No budget set for this month".
- **5a. Expenses equal the budget exactly:** the status is within budget and the remaining amount is 0.00.

## Exception flows
- **2b. The transactions cannot be read:** the system reports a general error to the calling use case. Nothing is changed.

## Business rules
- BR-12 Only the logged-in student's own expenses and budget are used (FR-18).
- BR-13 The month runs from its first day to its last day inclusive. An expense on the last day counts. An expense on the first day of the next month does not.
- BR-14 A negative remaining amount is shown as "over budget by X".

*BR-12 to BR-14 are new, proposed here, and have to be added to the validation list or the change log of `Requirements.md`.*

## Postconditions
- **Success:** the amount spent, the amount remaining and the status have been returned. **Nothing is stored or changed** (read-only).
- **Failure:** nothing is returned and nothing is changed.

## Acceptance criteria
- Given a budget of 1000.00 and expenses of 999.99, then the status is within budget and 0.01 remains.
- Given a budget of 1000.00 and expenses of exactly 1000.00, then the status is within budget and 0.00 remains.
- Given a budget of 1000.00 and expenses of 1000.01, then the status is over budget by 0.01.
- Given no budget for the month, then the status is no budget set.
- Given an expense on the last day of the month and one on the first day of the next month, then only the first is counted.
- Given income of 5000.00 and expenses of 200.00 in the month, then only 200.00 is counted as spent.
- Given another student has expenses in the same month, then they are not counted.
