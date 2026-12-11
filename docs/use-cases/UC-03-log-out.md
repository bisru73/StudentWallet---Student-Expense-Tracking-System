# UC-03 Log Out

| Field | Value |
|---|---|
| **ID** | UC-03 |
| **Name** | Log Out |
| **Primary actor** | Student |
| **Related** | FR-05, FR-18 · US-03, US-15 · NFR-02 |
| **Author** | Dagim Arega (0179/17) |

**Brief description:** A logged-in student ends their session so nobody else can use their records.

## Preconditions
- The student is logged in with an active session.

## Trigger
The student chooses **Log out**.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Student chooses Log out. | System ends the student's session. |
| 2 | | System discards the session data. |
| 3 | | System shows the login page with the message "You have been logged out". |

## Alternative flows
- **1a. The session has already expired:** the system shows the login page with "Your session has expired".

## Exception flows
None.

## Postconditions
- No active session exists for the student.
- Any protected page now redirects to the login page.

## Acceptance criteria
- Given a logged-in student, when they log out, then the login page is shown.
- Given the student has logged out, when they open a protected page address directly, then they are sent to the login page and no data is shown.