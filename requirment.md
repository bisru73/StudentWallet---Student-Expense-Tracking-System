# Requirements Specification — StudentWallet

**Prepared by:** Thomas Mulugeta (4911/17) · **Phase:** 2 (Requirements Analysis) · **Week:** 1
**Course:** Software Engineering Tools and Practice (SEng5331), 3rd-Year Software Engineering, Section A
**Related documents:** `User-Stories.md`, `Use-Cases.md`, `use-cases/`, `Requirements-Traceability.md`

## 1. System overview

StudentWallet is a Java-based student expense tracking system that runs as a web application in the user's browser. It helps university students record their income and daily expenses, organize expenses into categories, see their balance calculated automatically, view a monthly summary and manage a monthly budget. Every student has a private account, and a student can see only their own records. The system is designed with a simple and user-friendly interface. The application is intended for individual student use.
## 2. Problem statement

Students often have difficulty managing their money and tracking their daily expenses. They spend money on food, transportation, internet and educational materials, but they may not record how much they spend. As a result, they lose track of their money, Some students also forget small daily purchases that accumulate over time, exceed their budgets and struggle to understand where their money goes. This makes it difficult for students to manage their finances efficiently and save money for future needs.

## 3. Solution overview

StudentWallet gives each student a personal wallet. The student registers and logs in, records income and expenses, assigns each expense to a category, and the system calculates total income, total expenses and the remaining balance. The student can view a summary for any month, set a monthly budget and be told when spending goes over it. All calculations are performed automatically by the system. and Users can access their records whenever they log in.

## 4. Project objectives

| ID | Objective |
|---|---|
| OBJ-1 | Help students record and monitor daily income and expenses. |
| OBJ-2 | Organize expenses into different categories. |
| OBJ-3 | Calculate available balances automatically & when its refreshed. |
| OBJ-4 | Help students create and manage monthly budgets. |
| OBJ-5 | Provide monthly financial summaries. |

## 5. Scope

**In scope (core):**

| Area | What the system does |
|---|---|
| User accounts | Register, log in, log out, View account information. and update own profile |
| Transactions | Record income and daily expenses; list, edit and delete them, Display transactions in an organized list. |
| Categories | Every expense belongs to one predefined category: Food, Transportation, Internet, Educational materials, Other. Allow users to identify expenses by their assigned categories |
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
