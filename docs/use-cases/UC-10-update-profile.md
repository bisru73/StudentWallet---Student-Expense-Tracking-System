# UC-10 Update Profile

| Field | Value |
|---|---|
| **ID** | UC-10 |
| **Name** | Update Profile |
| **Primary actor** | Student |
| **Related** | FR-06, FR-18, FR-19 · US-04, US-15, US-16 |
| **Author** | Dagim Arega (0179/17) |

**Brief description:** A student views their profile and changes their full name.

## Preconditions
- The student is logged in.

## Trigger
The student chooses **Profile**.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Student chooses Profile. | System shows the full name (editable) and the username (read-only). |
| 2 | Student changes the full name and submits. | System validates the name using BR-01 (see UC-01). |
| 3 | | System saves the new name. |
| 4 | | System shows the profile with a confirmation message. |

## Alternative flows
- **2a. The name is invalid or empty:** the system shows an error message and keeps the old name.
- **2b. Student cancels:** nothing is changed.

## Exception flows
- **1a. The session has expired:** the system sends the student to the login page (UC-02). Nothing is changed.

## Postconditions
- **Success:** the student's full name is updated.
- **Failure:** the stored profile is unchanged.

## Acceptance criteria
- Given a logged-in student, when they enter a valid new name, then the new name is saved and shown.
- Given an empty name, when they submit, then an error is shown and the old name remains.
- Given a student, then the username cannot be changed on this page.