# Phase 2 Summary — StudentWallet (Integration and Verification)

**Maintained by:** Werkneh shumie (2010/17) · **Only this member edits this file.**
**Branch:** `feature/phase-2-werkneh` · **Last verified on GitHub:** 2026-12-20
**Course:** Software Engineering Tools and Practice (SEng5331), 3rd-Year Software Engineering, Section A

This is an extra integration document. It tracks whether the team's Phase 2 (requirements and UML) and Phase 3 (class diagram and code engineering) deliverables exist and agree with each other. The required Phase 3 report is `docs/Phase_2_Report.md` (prepared by Thomas Mulugeta, with the four Enterprise Architect screenshots).

## 1. Agreed baseline

**Actors:** Guest (not logged in) and Student (logged in). No administrator, no external systems.

**Use cases: UC-01 to UC-11** (index and diagram: `docs/Use-Cases.md`)

| ID | Use case | Actor | Author | Agreed file name in `docs/use-cases/` |
|---|---|---|---|---|
| UC-01 | Register Account | Guest | Dagim Arega | `UC-01-register-account.md` |
| UC-02 | Log In | Guest | Dagim Arega | `UC-02-log-in.md` |
| UC-03 | Log Out | Student | Dagim Arega | `UC-03-log-out.md` |
| UC-04 | Record Income | Student | Yoseph Mulugeta | `UC-04-record-income.md` |
| UC-05 | Record Expense | Student | Yoseph Mulugeta | `UC-05-record-expense.md` |
| UC-06 | Manage Transactions | Student | Yoseph Mulugeta | `UC-06-manage-transactions.md` |
| UC-07 | View Balance | Student | Werkneh shumie | `UC-07-view-balance.md` |
| UC-08 | View Monthly Summary | Student | Werkneh shumie | `UC-08-view-monthly-summary.md` |
| UC-09 | Set Monthly Budget | Student | Bereket Haile | `UC-09-set-monthly-budget.md` |
| UC-10 | Update Profile | Student | Dagim Arega | `UC-10-update-profile.md` |
| UC-11 | Check Budget Status (included by UC-08 and UC-09) | none | Bereket Haile | `UC-11-check-budget-status.md` |

**Project decisions:** Java backend with an embedded JDK HTTP server and server-rendered HTML (no framework). **In-memory storage only, no database.** Money is `BigDecimal` with two decimals (ETB). Dates are Gregorian. A month runs from its first to its last day, inclusive. A month is overspent only when expenses are strictly greater than the budget.

**Conventions:** lower-case folders `docs/use-cases/`, `docs/diagrams/`, `docs/design/class-specs/`, `docs/model/`. File names use hyphens, never spaces. Branches are `feature/<firstname>-<ID>-<task>`. PRs are merged with a merge commit only, after an approving review. Controllers receive the logged-in `Student` from the session and never a student ID from a form (FR-18).

## 2. Merged into `main`

| PR | Author | What was merged |
|---|---|---|
| #15 and #16 | Bereket Haile | UC-09 and UC-11 use cases, `docs/design/class-specs/0141-17-budget-classes.md`, `docs/model/0141-17-budget-diagrams.qea`, `docs/diagrams/UC-09-SetBudget-Activity.png`, `docs/diagrams/UC-09-SetBudget-Sequence.png` |
| #17 | Yoseph Mulugeta | UC-04, UC-05, UC-06 use cases. **The merged files have space-separated names** (see open issue 3) |

## 3. In review / on branch, not merged to `main`

| Item | Owner | Where | Status |
|---|---|---|---|
| `docs/design/class-specs/0703-17-wallet-classes.md` (Wallet and TransactionController) | Yoseph | Yoseph's branch | In review, not on `main` |
| `docs/Phase_2_Summary.md` | Werkneh | `feature/phase-2-werkneh` | Updating on branch |
| `docs/Design/class-specs/2010-17-summary-classes.md` | Werkneh | `feature/phase-2-werkneh` (`2f23745`) | Pushed to branch; pending cleanup/alignment with lowercase `docs/design/` |

## 4. Deliverables

### 4.1 Use cases (`docs/use-cases/`)
| Use case | Owner | Status |
|---|---|---|
| UC-01, UC-02, UC-03, UC-10 | Dagim | [ ] not verified |
| UC-04, UC-05, UC-06 | Yoseph | [x] merged (PR #17), file names to fix |
| UC-07, UC-08 | Werkneh | [ ] not verified |
| UC-09, UC-11 | Bereket | [x] merged (PR #15 and #16) |

### 4.2 Behavioral diagrams (three to four use cases required)
| Use case | Activity and Sequence PNG in `docs/diagrams/` | EA model in `docs/model/` | Owner | Status |
|---|---|---|---|---|
| UC-02 Log In | `UC-02-Login-Activity.png`, `UC-02-Login-Sequence.png` | `0179-17-login-diagrams.qea` | Dagim | [ ] |
| UC-05 Record Expense | `UC-05-RecordExpense-Activity.png`, `UC-05-RecordExpense-Sequence.png` | `0703-17-expense-diagrams.qea` | Yoseph | [ ] |
| UC-08 View Monthly Summary | `UC-08-MonthlySummary-Activity.png`, `UC-08-MonthlySummary-Sequence.png` | `2010-17-summary-diagrams.qea` | Werkneh | [ ] |
| UC-09 Set Monthly Budget | `UC-09-SetBudget-Activity.png`, `UC-09-SetBudget-Sequence.png` | `0141-17-budget-diagrams.qea` | Bereket | [x] merged |

### 4.3 Other Phase 2 documents
- [ ] README with all six names, IDs and GitHub usernames
- [ ] `docs/Project-Proposal.md`, `docs/Team-Members.md`
- [ ] `docs/Requirements.md` and `docs/User-Stories.md`
- [ ] `docs/Use-Cases.md` and `docs/diagrams/UseCaseDiagram.png`
- [ ] `docs/Requirements-Traceability.md`

### 4.4 Class specs (`docs/design/class-specs/`)
| File | Owner | Status |
|---|---|---|
| `0179-17-auth-classes.md` | Dagim | [ ] |
| `0703-17-wallet-classes.md` | Yoseph | [ ] in review, unmerged |
| `0169-17-web-classes.md` | Bisrat | [ ] |
| `0141-17-budget-classes.md` | Bereket | [x] merged |
| `2010-17-summary-classes.md` | Werkneh | [ ] pushed on `feature/phase-2-werkneh` (under `docs/Design/class-specs/`); not merged to `main` |

### 4.5 Phase 3 and later (not started or not verified)
- [ ] Shared Class Diagram (20 classes) and EA model, then freeze
- [ ] Generated Java code in `src/`, first commit exactly `Initial code generation from Class Diagram.`
- [ ] Manual edits of three generated classes
- [ ] Reverse engineering and `docs/Phase_2_Report.md`
- [ ] Implementation (Week 3), JUnit tests and `docs/Phase_5_Report.md` (Week 4)

## 5. Consistency checks
| Check | Result |
|---|---|
| Use case numbers are UC-01 to UC-11 in every document | [ ] |
| No diagram or text mentions a database | [ ] |
| Every operation in a sequence diagram exists in a class spec | [ ] |
| Class names and signatures agree between specs and the Class Diagram | [ ] |
| Every FR has a use case and a class in the traceability matrix | [ ] |
| Folders and file names follow section 1 | [ ] |

## 6. Member ownership and contributions

| Member | Owned deliverables (agreed plan) | Merged and verified so far |
|---|---|---|
| Dagim Arega (0179/17) | UC-01, UC-02, UC-03, UC-10; User-Stories.md; UC-02 diagrams; auth class specs; Student, PasswordHasher, StudentRepository, AuthController, SessionManager | not verified |
| Thomas Mulugeta (4911/17) | Requirements.md; shared Class Diagram, code generation, reverse engineering; Phase_2_Report.md; Category, Transaction, Income, Expense, Validator | not verified |
| Yoseph Mulugeta (0703/17) | UC-04, UC-05, UC-06; UC-05 diagrams; Wallet and TransactionController specs; Wallet, TransactionController | UC-04, UC-05, UC-06 (PR #17). Wallet spec in review, unmerged |
| Bisrat Getachew (0169/17) | README, Project-Proposal.md, Use-Cases.md and Use Case Diagram, UML-Documentation.md, web class specs; WebServer, StudentWalletApp; ANT build | not verified |
| Bereket Haile (0141/17) | UC-09, UC-11, Team-Members.md; UC-09 diagrams; budget class specs; Budget, BudgetStatus, BudgetController | UC-09, UC-11, budget class spec, UC-09 diagrams and EA model (PR #15 and #16) |
| Werkneh shumie (2010/17) | UC-07, UC-08; Requirements-Traceability.md; UC-08 diagrams; summary class specs; MonthlySummary, SummaryController, PageRenderer; Phase_2_Summary.md; Testing-Matrix.md; Phase_5_Report.md | Summary class spec pushed on `feature/phase-2-werkneh` (`2f23745`); other items not verified on `main` |

**Werkneh shumie contribution share:** **Pending git shortlog calculation.** No percentage is stated until it is calculated from the repository history (`git shortlog -sn --no-merges origin/main` and GitHub Insights → Contributors). The guidelines grade the quantity and quality of commits, work spread across branches, and participation in Pull Requests.

## 7. Open issues
| # | Issue | Owner | Action |
|---|---|---|---|
| 1 | Stray capital-letter folder `docs/Design/`. GitHub treats it as different from `docs/design/` | to be identified | Move the contents to the correct lower-case path, then delete the folder |
| 2 | Stray file `requirment.md` in the repository root. Requirements belong in `docs/Requirements.md` | to be identified | Find the author, then move or delete it |
| 3 | PR #17 merged use case files with **spaces in their names**. The links in `docs/Use-Cases.md` use hyphenated names, so they are broken | Yoseph | Rename to `UC-04-record-income.md`, `UC-05-record-expense.md`, `UC-06-manage-transactions.md` on a new branch and PR |
| 4 | Branch names not following `feature/<firstname>-<ID>-<task>` (`tomas-…`, `feature/phase-2-werkneh`) | Thomas, Werkneh | Use the convention for new branches |
| 5 | `Phase_2_Report.md` is a Phase 3 deliverable with a Phase 2 name | Team | Confirm the name with the instructor |

## 8. Next steps
1. Fix issues 1 to 3, then re-verify section 4.
2. Merge the open Week 2 PRs after approval, then freeze the Class Diagram.
3. Generate the Java code and commit it with the exact required message.
4. Start Week 3 implementation from the generated stubs.
