# StudentWallet — Phase 2 Summary and Verification

## 1. Overview

StudentWallet is a Java-based web application developed for SEng5331 (Software Engineering Tools and Practice) at Wollo University, Kombolcha Institute of Technology, to help students track income and daily expenses, categorize spending, calculate balances, and manage monthly budgets. Phase 2 (Requirements Analysis & UML Modeling) establishes the project proposal, actors, user stories, functional/non-functional requirements, use case specifications, Use Case Diagram (UC-1 to UC-13), and behavioral Activity and Sequence diagrams aligned with SRS v1.2 prior to Phase 3 implementation.

## 2. Deliverables Table

| Deliverable | Assigned Member | Repository Path / Link | Current Repo Status |
| --- | --- | --- | --- |
| Project Proposal & PR Template | Bisrat Getachew | `docs/Project-Proposal.md`, `.github/pull_request_template.md` | Merged to `main` (PR #8) |
| User Stories, Actors & Use Cases (`UC-01` to `UC-10`) | Dagim Arega | `docs/user stories.md`, `docs/use-cases/UC-01-register-account.md`, `docs/use-cases/UC-02-log-in.md`, `docs/use-cases/UC-03-log-out.md`, `docs/use-cases/UC-10-update-profile.md` | Merged to `main` (PR #7); `docs/Actors_and_Requirements.md` and `UC-04`–`UC-09` use case specs pending |
| Requirements Specification | Thomas Mulugeta | `docs/requirment.md` (also `requirment.md` at root) | Merged to `main` (PR #6); path normalization pending |
| UC-4 Record Expense Diagrams | Thomas Mulugeta | `docs/design/diagrams/Record_Expense_Activity.png`, `docs/design/diagrams/Record_Expense_Sequence.png` | Pending upload to `main` |
| UC-6 Set Budget Limits Diagrams | Yoseph Mulugeta | `docs/design/diagrams/Set_Budget_Activity.png`, `docs/design/diagrams/Set_Budget_Sequence.png` | Pending upload to `main` |
| UC-9 Generate Monthly Summary Diagrams | Bereket Haile | `docs/design/diagrams/Monthly_Summary_Activity.png`, `docs/design/diagrams/Monthly_Summary_Sequence.png` | `Monthly_Summary_Activity.png` on `feature/phase-2-bereket` (reverted from `main` in PR #3); sequence diagram pending |
| Phase 2 Summary and Verification | Werkneh Shumie | `docs/Phase_2_Summary.md` | Merged to `main` (PR #4); updated with PR #7 and PR #8 deliverables |
| Use Case Diagram & EA Model | Bisrat Getachew | `docs/design/diagrams/StudentWallet_Use_Case_Diagram.png`, `docs/design/StudentWallet_EA.qea` | Pending upload to `main` |

## 3. Verification Table

| Diagram / Model | SRS v1.2 Reference | Status | Alignment Notes |
| --- | --- | --- | --- |
| Use Case Diagram | Use Cases (UC-1 to UC-13), Actors, Figures 2–8 | Pending | Pending upload and verification against 3 actors (`Student`, `Administrator`, `Email Service (SMTP)`), 13 use cases, and `<<extend>>` relationships (`UC-11` extends `UC-4`; `UC-10` extends `UC-9`). |
| Record Expense Activity Diagram | UC-4, Figures 3 & 6 | Pending | Pending verification of Student/System swimlanes, input validation loop, balance check prompt, and 80%/100% budget warning branches. |
| Record Expense Sequence Diagram | UC-4, Figures 3 & 6 | Pending | Pending verification of lifelines, `alt` blocks, and warning status returns (`NORMAL`, `NEAR_LIMIT`, `EXCEEDED`). |
| Set Budget Limits Activity Diagram | UC-6, Figures 5 & 8 | Pending | Pending verification of positive amount validation and non-blocking over-budget warning flow. |
| Set Budget Limits Sequence Diagram | UC-6, Figures 5 & 8 | Pending | Pending verification of `setLimit`, budget limit checks, and progress bar refresh flow. |
| Monthly Summary Activity Diagram | UC-9, Figures 4 & 7 | In Review | Uploaded on `feature/phase-2-bereket` and reverted from `main` in PR #3; awaiting verification of empty-month handling, summary rendering, `UC-10` comparison, and PDF/CSV export. |
| Monthly Summary Sequence Diagram | UC-9, Figures 4 & 7 | Pending | Pending verification of read-only queries, summary calculations, and optional export block. |

## 4. Member Contributions

> Commit counts below aggregate commits across all repository branches (`git shortlog -sne --all`).

| Member | Branch Name | Commit Count | Pull Request Link |
| --- | --- | --- | --- |
| Dagim Arega | `feature/dagim-0179-17-user-stories` | 19 (11 as `dagmdagm491-netizen`, 8 as `Your Full Name`) | [PR #7](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/7) (also reviewed/merged [PR #4](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/4)) |
| Thomas Mulugeta | `feature/tomas-4911/17-requirments` | 10 (`thomas` + `tomas`) | [PR #6](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/6) |
| Yoseph Mulugeta | `main` (contributed to `feature/dagim-0179-17-user-stories`) | 7 | None of own branch yet (contributed to [PR #7](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/7); merged [PR #6](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/6)) |
| Bereket Haile | `feature/phase-2-bereket` | 14 (`Bereket-Haile` + `Bereket Haile`) | [PR #1](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/1), [PR #2](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/2), [PR #3 (revert)](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/3) |
| Werkneh Shumie | `feature/phase-2-werkneh` (also `feature/phase-2-werkneh-summary`, `feature/werkneh-2010-17-summary-use-cases`) | 20 (`goldy` + `werkneh shumie`) | [PR #4](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/4), [PR #5](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/5) |
| Bisrat Getachew | `feature/bisrat-0169-17-project-skeleton` | 12 (`Bisrat Getachew` + `bisru73`) | [PR #8](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/8) (also merged [PR #7](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/7)) |

## 5. Issues & Resolutions

- **Single Source of Truth for SRS v1.2**: Instead of copying full specification text into summary markdown files, SRS details reference [docs/StudentWallet.docx](docs/StudentWallet.docx) directly (ensure `docs/StudentWallet.docx` is committed to `docs/` if not yet tracked on `main`).
- **Pending Diagram Uploads & Reverted PR #2**: `docs/design/diagrams/Monthly_Summary_Activity.png` was merged in PR #2 and reverted in PR #3 (`revert-2-feature/phase-2-bereket`), while the remaining UML PNGs and `docs/design/StudentWallet_EA.qea` are not yet on `main`. **Resolution**: Re-submit all exported diagrams and the `.qea` model through dedicated feature branches after checking against SRS v1.2 Figures 2–8, keeping verification statuses as `Pending` or `In Review` until reviewed.
- **Branch, File Naming, and Path Consistency**: PR #6 left both `docs/requirment.md` and root `requirment.md` (with `requirment` spelling), PR #7 added `docs/user stories.md` (with a space in the filename) plus `docs/use-cases/UC-01`–`UC-03` and `UC-10` (with `UC-04`–`UC-09` and `docs/Actors_and_Requirements.md` still pending). **Resolution**: Consolidate documentation inside `docs/` using consistent kebab-case/snake_case filenames without spaces, remove duplicate root files, and add the remaining `UC-04`–`UC-09` specs.
- **Merge Conflicts & Git Author Identity Variance**: Concurrent `README.md` edits caused merge conflicts resolved in `c353830`, and commits appear under multiple or unconfigured git identities (`goldy`/`werkneh shumie`, `thomas`/`tomas`, `Bereket-Haile`/`Bereket Haile`, `Bisrat Getachew`/`bisru73`, and `Your Full Name <your-email@example.com>` on PR #7). **Resolution**: Scope documentation work to dedicated files per member, use `.github/pull_request_template.md`, and configure consistent local `git config user.name` and `user.email`.

> Note: Diagram verification statuses remain pending or in review until all Phase 2 diagrams and EA assets are submitted and merged.
> Day 1 summary updates recorded on feature/phase-2-werkneh-final pending team diagram completion.
