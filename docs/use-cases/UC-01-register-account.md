# UC-01 Register Account

| Field | Value |
|---|---|
| **ID** | UC-01 |
| **Name** | Register Account |
| **Primary actor** | Guest |
| **Related** | FR-01, FR-02, FR-19 · US-01, US-15, US-16 · NFR-01 |
| **Author** | Dagim Arega (0179/17) |

**Brief description:** A visitor creates a new StudentWallet account so they can keep private financial records.

## Preconditions
- The guest is not logged in.
- The registration page is available.

## Trigger
The guest chooses **Register**.

## Main success scenario
| Step | Actor action | System response |
|---|---|---|
| 1 | Guest opens the registration page. | System shows a form: full name, username, password, confirm password. |
| 2 | Guest enters the details and submits. | System validates every field (see rules below). |
| 3 | | System checks that the username is not already used. |
| 4 | | System stores the account with a **salted hash** of the password and creates an empty wallet for the student. |
| 5 | | System shows a success message and a link to the login page. |

## Alternative flows
- **2a. A field is invalid:** the system shows a message for each invalid field, keeps the entered values (except the passwords) and returns to step 1's form. Nothing is stored.
- **3a. Username already taken:** the system shows "Username already taken" and returns to the form. Nothing is stored.
- **2b. Guest leaves the page without submitting:** nothing is stored.

## Exception flows
- **4a. The system cannot store the account:** the system shows a general error message. No account is created.

## Business rules (proposed — Thomas's `Validator` must use the same rules)
- BR-01 Full name: 2–50 characters, letters and spaces only.
- BR-02 Username: 4–20 characters, letters, digits and underscore only, unique (case-insensitive).
- BR-03 Password: at least 8 characters, with at least one letter and one digit.
- BR-04 Confirm password must match the password.

## Postconditions
- **Success:** a new student account exists with a hashed password and an empty wallet. The guest is **not** automatically logged in.
- **Failure:** no account is created.

## Acceptance criteria
- Given valid details and an unused username, when the guest submits, then the account is created and the success message is shown.
- Given a username that exists, when the guest submits, then "Username already taken" is shown and no second account exists.
- Given a password shorter than 8 characters, when the guest submits, then an error is shown and no account is created.
- Given the stored account, then the password is not stored in plain text.