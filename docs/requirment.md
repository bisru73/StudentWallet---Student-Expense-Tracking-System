# Requirements Specification — StudentWallet

**Prepared by:** Thomas Mulugeta (4911/17) · **Phase:** 2 (Requirements Analysis) · **Week:** 1
**Course:** Software Engineering Tools and Practice (SEng5331), 3rd-Year Software Engineering, Section A
**Related documents:** `User-Stories.md`, `Use-Cases.md`, `use-cases/`, `Requirements-Traceability.md`

## 1. System overview

StudentWallet is a Java-based student expense tracking system that runs as a web application in the user's browser. It helps university students record their income and daily expenses, organize expenses into categories, see their balance calculated automatically, view a monthly summary and manage a monthly budget. Every student has a private account, and a student can see only their own records.

## 2. Problem statement

Students often have difficulty managing their money and tracking their daily expenses. They spend money on food, transportation, internet and educational materials, but they may not record how much they spend. As a result, they lose track of their money, exceed their budgets and struggle to understand where their money goes. This makes it difficult for students to manage their finances efficiently and save money for future needs.

## 3. Solution overview

StudentWallet gives each student a personal wallet. The student registers and logs in, records income and expenses, assigns each expense to a category, and the system calculates total income, total expenses and the remaining balance. The student can view a summary for any month, set a monthly budget and be told when spending goes over it.

## 4. Project objectives

| ID | Objective |
|---|---|
| OBJ-1 | Help students record and monitor daily income and expenses. |
| OBJ-2 | Organize expenses into different categories. |
| OBJ-3 | Calculate available balances automatically. |
| OBJ-4 | Help students create and manage monthly budgets. |
| OBJ-5 | Provide monthly financial summaries. |

## 5. Scope

**In scope (core):**

| Area | What the system does |
|---|---|
| User accounts | Register, log in, log out, view and update own profile |
| Transactions | Record income and daily expenses; list, edit and delete them |
| Categories | Every expense belongs to one predefined category: Food, Transportation, Internet, Educational materials, Other |
| Balance | Total income, total expenses and remaining balance, recalculated automatically |
| Monthly summary | Income, expenses and remaining balance for a chosen month |
| Budget | Set a monthly limit, see spending against it, identify overspending |
| Privacy | A student can only see and change their own records |

**Out of scope** (to keep the project realistic for four weeks): administrator role, multiple currencies, bank or mobile-money integration, recurring transactions, charts, data import, email-based password reset, shared wallets, public internet hosting, Ethiopian-calendar display.

**Optional extras** (only if all core work is merged and tested): per-category budgets, change password, CSV export. They are not part of the required requirements below.
## 6. Stakeholders

| Stakeholder | Interest in the system |
|---|---|
| University students (end users) | Want a simple, private way to track money and stay within a budget |
| Development team (six members) | Build, test and document the system within four weeks |
| Instructor Girmay A. | Evaluates the process, the UML models, the code engineering work, the tests and the GitHub collaboration |

## 7. Actors and their responsibilities

| Actor | Type | Responsibilities |
|---|---|---|
| **Guest** | Primary, human | A visitor who is not logged in. Can register an account and log in. Cannot see any financial data. |
| **Student** | Primary, human | A registered, logged-in user. Records income and expenses, manages and views their own transactions, views balance and monthly summaries, sets budgets, updates their profile and logs out. |

There are no external systems and no administrator in this version. A Guest becomes a Student after logging in. They are modeled as two separate actors, because being logged in is a precondition of the student use cases and not a type of user.

## 8. Assumptions and constraints

| ID | Statement |
|---|---|
| A-1 | One currency is used throughout: Ethiopian Birr (ETB). |
| A-2 | Dates are Gregorian internally. No Ethiopian-calendar conversion is provided. |
| A-3 | Data is kept in memory while the application runs. It is lost when the application stops, unless the optional file storage extra is added. |
| A-4 | The application runs locally and is opened in a browser at an address on the same computer. It is not hosted on a public server. |
| C-1 | The backend is written in Java. No framework and no database are used. |
| C-2 | Course tools: Enterprise Architect, Apache NetBeans, Git/GitHub, JUnit 4, Apache ANT. |
| C-3 | The project is completed in four weeks by six members. |

## 9. Functional requirements

Priority: **Must** = required for the core system. Verification: **T** = JUnit test, **M** = manual check in the browser, **R** = document or model review.

| ID | Requirement | Priority | User story | Use case | Verification |
|---|---|---|---|---|---|
| FR-01 | The system shall let a visitor register with a full name, a unique username and a password. | Must | US-01 | UC-01 | T, M |
| FR-02 | The system shall reject registration when the username already exists or any field is invalid. | Must | US-01, US-16 | UC-01 | T, M |
| FR-03 | The system shall let a registered student log in with a valid username and password. | Must | US-02 | UC-02 | T, M |
| FR-04 | The system shall reject invalid credentials with a message that does not reveal which field was wrong. | Must | US-02 | UC-02 | T, M |
| FR-05 | The system shall let a logged-in student log out, ending the session. | Must | US-03 | UC-03 | T, M |
| FR-06 | The system shall let a student view and update their own full name. | Must | US-04 | UC-10 | T, M |
| FR-07 | The system shall let a student record an income with an amount greater than 0, a date, a source and an optional description. | Must | US-05 | UC-04 | T, M |
| FR-08 | The system shall let a student record an expense with an amount greater than 0, a date, a category and an optional description. | Must | US-06 | UC-05 | T, M |
| FR-09 | The system shall list the student's own transactions, newest first, filterable by month. | Must | US-07 | UC-06 | T, M |
| FR-10 | The system shall let a student edit and delete their own transactions. | Must | US-08 | UC-06 | T, M |
| FR-11 | The system shall assign each expense exactly one category from a predefined list. | Must | US-06 | UC-05 | T |
| FR-12 | The system shall show the total of expenses per category for a chosen month. | Must | US-09 | UC-08 | T, M |
| FR-13 | The system shall calculate total income, total expenses and remaining balance (income − expenses) for the student, and update them after every change. | Must | US-10 | UC-07 | T, M |
| FR-14 | The system shall produce a monthly summary (income, expenses, remaining balance) counting only transactions from the first to the last day of that month, inclusive. | Must | US-11 | UC-08 | T, M |
| FR-15 | The system shall let a student set or update a monthly budget limit greater than 0 for a month. | Must | US-12 | UC-09 | T, M |
| FR-16 | The system shall show, for a month with a budget, the amount spent and the amount of budget remaining. | Must | US-13 | UC-09, UC-11 | T, M |
| FR-17 | The system shall flag a month as overspent when its expenses exceed the budget limit (strictly greater). | Must | US-14 | UC-11 (included by UC-08 and UC-09) | T, M |
| FR-18 | The system shall allow a student to access and change only their own data. | Must | US-15 | All student use cases | T, M |
| FR-19 | The system shall reject invalid input with a clear message and leave stored data unchanged. | Must | US-16 | All use cases | T, M |

**Predefined expense categories (FR-11):** Food, Transportation, Internet, Educational materials, Other.

## 10. Data validation rules

These rules make FR-02, FR-07, FR-08, FR-15 and FR-19 testable. They are the rules that the `Validator` class will implement and the JUnit tests will check.

| ID | Applies to | Rule | Source |
|---|---|---|---|
| BR-01 | Full name | 2–50 characters, letters and spaces only | UC-01 |
| BR-02 | Username | 4–20 characters, letters, digits and underscore only, unique (case-insensitive) | UC-01 |
| BR-03 | Password | At least 8 characters, with at least one letter and one digit, and at least one uppercase and one lowercase character | UC-01 |
| BR-04 | Confirm password | Must match the password, must be strong password | UC-01 |
| BR-05 | Amount (income, expense) | Greater than 0, at most 2 decimal places, at most 1,000,000.00 ETB | Proposed here |
| BR-06 | Transaction date | Required, a valid calendar date, not later than today | Proposed here |
| BR-07 | Income source | Required, 2–50 characters | Proposed here |
| BR-08 | Description | Optional, at most 100 characters | Proposed here |
| BR-09 | Expense category | Required, exactly one of the five predefined categories | FR-11 |
| BR-10 | Budget amount | Same limits as BR-05 | Proposed here |
| BR-11 | Budget month | A valid year and month | Proposed here |

Boundary examples for tests: amount 0.00 is invalid, 0.01 is valid, 1,000,000.00 is valid, 1,000,000.01 is invalid. A date of today is valid and tomorrow is invalid. A password of 7 characters is invalid and 8 characters with a letter and a digit is valid. BR-05 to BR-08, BR-10 and BR-11 are new in this document and have to be accepted by Yoseph (transactions) and Bereket (budget). See the change log.

## 11. Non-functional requirements

| ID | Category | Requirement | How it is verified |
|---|---|---|---|
| NFR-01 | Security | Passwords shall be stored only as salted hashes, never as plain text. | Unit test of the password hashing class; code review |
| NFR-02 | Security | Sessions shall expire after 30 minutes of inactivity. | Unit test of session timeout; manual check |
| NFR-03 | Performance | Any page shall load within 2 seconds for a student with up to 1,000 transactions. | Manual timing on a team laptop with 1,000 test transactions |
| NFR-04 | Accuracy | Money shall be handled to exactly two decimal places with no rounding drift in totals. | Unit tests with amounts such as 0.10 and 0.20; code review |
| NFR-05 | Usability | A new student shall be able to record a first expense within 2 minutes, without help. | Trial with at least three classmates who are not on the team |
| NFR-06 | Maintainability | All business logic shall be testable with JUnit without starting a browser or server. | The JUnit test suite runs with no server started |
| NFR-07 | Portability | The application shall run on Windows and Linux with only a JDK installed. | Run on a Windows team laptop. Linux is expected to work because only standard Java is used. |
| NFR-08 | Build | One command (`ant jar`) shall compile and package the application. | Run the command from a clean checkout |
| NFR-09 | Security | All text entered by a user shall be HTML-escaped when it is displayed in a page. | Unit test of the page rendering class |

NFR-09 was added in Week 1. The original list of Stage 2 ended at NFR-08.

## 12. Requirements validation

| Quality check | Result |
|---|---|
| Every functional requirement has one user story (`User-Stories.md`) | Checked in review |
| Every functional requirement has at least one use case (`Use-Cases.md`) | Checked in review |
| Every requirement is unambiguous and testable (a measurable value or a yes/no check) | Checked in review |
| Functional and non-functional requirements are kept separate | Yes: Section 9 and Section 11 |
| Requirements do not describe the design or the code | Yes |
| IDs are permanent: FR-01 to FR-19, NFR-01 to NFR-09, BR-01 to BR-11 | Yes |

## 13. Traceability

The full chain Requirement → User Story → Use Case → Design Element → Java Class/Method → Test Case is kept in `Requirements-Traceability.md`. The first three links are in the table in Section 9.

## 14. Change log

| Version | Change | By |
|---|---|---|
| 1.0 | First version for Week 1. Added NFR-09 and rules BR-05 to BR-11. | Thomas Mulugeta |
