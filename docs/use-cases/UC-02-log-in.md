# UC-02 Log In

| Field | Value |
|---|---|
| **ID** | UC-02 |
| **Name** | Log In |
| **Primary actor** | Guest (a registered student who is not logged in) |
| **Related** | FR-03, FR-04, FR-19 · US-02, US-16 · NFR-01, NFR-02 |
| **Author** | Dagim Arega (0179/17) |

**Brief description:** A registered student proves who they are and starts a session to reach their private records.

## Preconditions
- The student has a registered account (UC-01).
- The student is not logged in.

## Trigger
The guest opens the login page and wants to sign in.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Guest opens the login page. | System shows a form: username, password. |
| 2 | Guest enters username and password and submits. | System checks that both fields are filled. |
| 3 | | System finds the student with that username. |
| 4 | | System checks the password against the stored salted hash. |
| 5 | | System starts a session for the student (expires after 30 minutes of inactivity). |
| 6 | | System shows the student's dashboard with the current balance. |

## Alternative flows
- **2a. A field is empty:** the system shows "Username and password are required" and returns to step 1's form.
- **3a. Username not found:** the system shows "Invalid username or password" and returns to the form.
- **4a. Wrong password:** the system shows the **same** message, "Invalid username or password", so it does not reveal which part was wrong (FR-04).
- **1a. Guest has no account:** the guest chooses Register and UC-01 starts.

## Exception flows
- **5a. The system cannot create the session:** the system shows a general error and the student stays logged out.

## Postconditions
- **Success:** the student has an active session. Protected pages are available to this student only.
- **Failure:** no session exists.

## Acceptance criteria
- Given a registered student and the correct password, when they log in, then the dashboard is shown.
- Given a wrong password, when they log in, then "Invalid username or password" is shown and no session starts.
- Given an unknown username, when they log in, then the same message is shown.
- Given a session that was inactive for 30 minutes, when the student opens a page, then they are sent to the login page.