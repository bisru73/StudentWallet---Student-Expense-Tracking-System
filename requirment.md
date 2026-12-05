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

