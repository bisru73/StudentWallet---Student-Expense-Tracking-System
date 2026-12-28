# Use Case Index and Use Case Diagram — StudentWallet

**Prepared by:** Bisrat Getachew (0169/17) · **Phase:** 2 (Requirements Analysis and UML Modeling) · **Week:** 1

## 1. Use Case Diagram

![StudentWallet Use Case Diagram](diagrams/UseCaseDiagram.png)

Source model: `model/0169-17-use-case-diagram` (Enterprise Architect).

## 2. Purpose

The diagram shows what StudentWallet offers and who uses each function. It gives one overview of the whole system. The detailed behavior of each use case is written in the files under `use-cases/`.

## 3. Actors

| Actor | Description |
|---|---|
| **Guest** | A visitor who is not logged in. Can register and log in. |
| **Student** | A registered, logged-in user. Uses every other function and sees only their own data. |

Guest and Student are separate actors. Being logged in is a precondition of the student use cases, not a type of user, so there is no generalization between them.

## 4. Use case list

| ID | Use case | Primary actor | Description file | Author | Requirements |
|---|---|---|---|---|---|
| UC-01 | Register Account | Guest | [UC-01](use-cases/UC-01-register-account.md) | Dagim Arega | FR-01, FR-02 |
| UC-02 | Log In | Guest | [UC-02](use-cases/UC-02-log-in.md) | Dagim Arega | FR-03, FR-04 |
| UC-03 | Log Out | Student | [UC-03](use-cases/UC-03-log-out.md) | Dagim Arega | FR-05 |
| UC-04 | Record Income | Student | [UC-04](use-cases/UC-04-record-income.md) | Yoseph Mulugeta | FR-07 |
| UC-05 | Record Expense | Student | [UC-05](use-cases/UC-05-record-expense.md) | Yoseph Mulugeta | FR-08, FR-11 |
| UC-06 | Manage Transactions | Student | [UC-06](use-cases/UC-06-manage-transactions.md) | Yoseph Mulugeta | FR-09, FR-10 |
| UC-07 | View Balance | Student | [UC-07](use-cases/UC-07-view-balance.md) | Werkneh shumie | FR-13 |
| UC-08 | View Monthly Summary | Student | [UC-08](use-cases/UC-08-view-monthly-summary.md) | Werkneh shumie | FR-12, FR-14 |
| UC-09 | Set Monthly Budget | Student | [UC-09](use-cases/UC-09-set-monthly-budget.md) | Bereket Haile | FR-15, FR-16 |
| UC-10 | Update Profile | Student | [UC-10](use-cases/UC-10-update-profile.md) | Dagim Arega | FR-06 |
| UC-11 | Check Budget Status | (none: included) | [UC-11](use-cases/UC-11-check-budget-status.md) | Bereket Haile | FR-16, FR-17 |

FR-18 (a student sees only their own data) and FR-19 (invalid input is rejected with a clear message) apply to all use cases.

## 5. Relationships and why they were chosen

| Relationship | Meaning |
|---|---|
| Association: Guest to UC-01, UC-02 | A guest can register and log in |
| Association: Student to UC-03 to UC-10 | A student can use these functions |
| «include»: UC-08 to UC-11 | The monthly summary always includes the budget status of that month |
| «include»: UC-09 to UC-11 | After setting a budget, the system always shows its status |

**Why «include» for UC-11:** two use cases always need the same behavior (compare the month's expenses with the budget and decide: within budget, over budget, or no budget set). Defining it once avoids repetition. It also covers FR-16 and FR-17.

**Why no «extend» and no «include» for login:** nothing in the system is an optional addition to another use case. Logging in is a precondition written in every student use case, and an arrow from every use case to Log In would make the diagram unreadable. The course warns against overusing both relationships.

## 6. Requirement coverage

| FR | Use case | FR | Use case |
|---|---|---|---|
| FR-01, FR-02 | UC-01 | FR-12 | UC-08 |
| FR-03, FR-04 | UC-02 | FR-13 | UC-07 |
| FR-05 | UC-03 | FR-14 | UC-08 |
| FR-06 | UC-10 | FR-15 | UC-09 |
| FR-07 | UC-04 | FR-16 | UC-09, UC-11 |
| FR-08, FR-11 | UC-05 | FR-17 | UC-11 (included by UC-08, UC-09) |
| FR-09, FR-10 | UC-06 | FR-18, FR-19 | All |

Every functional requirement from `Requirements.md` is covered by at least one use case.

## 7. Diagram verification checklist

- [ ] One diagram with a system boundary named `StudentWallet`
- [ ] Both actors outside the boundary, all 11 use cases inside
- [ ] Guest connects to UC-01 and UC-02 only
- [ ] Student connects to UC-03 through UC-10
- [ ] Two «include» arrows pointing at UC-11
- [ ] The PNG is readable and the EA source file is committed next to it
