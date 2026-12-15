# StudentWallet — Phase 2 Summary and Verification

## 1. Overview

StudentWallet is a Java-based web application developed for SEng5331 (Software Engineering Tools and Practice) at Wollo University, Kombolcha Institute of Technology, to help students record income and daily expenses, categorize spending, track balances, and manage monthly budgets. Phase 2 (Requirements Analysis & UML Modeling) consolidates the project proposal, system actors, user stories, functional and non-functional requirements, use case specifications, Use Case Diagram (`UC-1` to `UC-13`), and behavioral Activity and Sequence diagrams. Establishing this SRS v1.2–aligned modeling baseline ensures design consistency before Phase 3 implementation begins.

## 2. Deliverables Table

| Deliverable | Assigned Member | Repository Path / Link | Current Repo Status |
| --- | --- | --- | --- |
| Project Proposal & PR Template | Bisrat Getachew | `docs/Project-Proposal.md`, `.github/pull_request_template.md` | Merged (PR #8) |
| User Stories, Actors & Use Cases (`UC-01` to `UC-10`) | Dagim Arega | `docs/user stories.md`, `docs/use-cases/UC-01-register-account.md`, `docs/use-cases/UC-02-log-in.md`, `docs/use-cases/UC-03-log-out.md`, `docs/use-cases/UC-10-update-profile.md` | Merged (PR #7); `docs/Actors_and_Requirements.md` and `UC-04`–`UC-09` specs pending |
| Requirements Specification | Thomas Mulugeta | `docs/requirment.md`, `requirment.md` | Merged (PR #6); path normalization pending |
| UC-4 Record Expense Diagrams | Thomas Mulugeta | `docs/design/diagrams/Record_Expense_Activity.png`, `docs/design/diagrams/Record_Expense_Sequence.png` | Pending upload to `main` |
| UC-6 Set Budget Limits Diagrams | Yoseph Mulugeta | `docs/design/diagrams/Set_Budget_Activity.png`, `docs/design/diagrams/Set_Budget_Sequence.png` | Pending upload to `main` |
| UC-9 Generate Monthly Summary Diagrams | Bereket Haile | `docs/design/diagrams/Monthly_Summary_Activity.png`, `docs/design/diagrams/Monthly_Summary_Sequence.png` | In Review (`Monthly_Summary_Activity.png` on `feature/phase-2-bereket`, reverted in PR #3; sequence pending) |
| Phase 2 Summary and Verification | Werkneh Shumie | `docs/Phase_2_Summary.md` | Merged (PR #4); summary update PR pending |
| Use Case Diagram & EA Model | Bisrat Getachew | `docs/design/diagrams/StudentWallet_Use_Case_Diagram.png`, `docs/design/StudentWallet_EA.qea` | Pending upload to `main` |

## 3. Verification Table

| Diagram / Model | SRS v1.2 Reference | Status | Alignment Notes |
| --- | --- | --- | --- |
| Use Case Diagram | Use Cases (UC-1 to UC-13), Actors, Figures 2–8 | Pending | Pending upload to `main` and verification of 3 actors (`Student`, `Administrator`, `Email Service (SMTP)`), 13 use cases, and `<<extend>>` links (`UC-11` -> `UC-4`; `UC-10` -> `UC-9`). |
| Record Expense Activity Diagram | UC-4, Figures 3 & 6 | Pending | Pending upload to `main` and verification of Student/System swimlanes, input validation loop, balance check prompt, and 80%/100% budget warnings. |
| Record Expense Sequence Diagram | UC-4, Figures 3 & 6 | Pending | Pending upload to `main` and verification of lifelines, `alt` blocks, and warning status returns (`NORMAL`, `NEAR_LIMIT`, `EXCEEDED`). |
| Set Budget Limits Activity Diagram | UC-6, Figures 5 & 8 | Pending | Pending upload to `main` and verification of positive amount validation and non-blocking over-budget warning flow. |
| Set Budget Limits Sequence Diagram | UC-6, Figures 5 & 8 | Pending | Pending upload to `main` and verification of `setLimit`, budget limit checks, and progress bar refresh flow. |
| Monthly Summary Activity Diagram | UC-9, Figures 4 & 7 | In Review | Submitted on `feature/phase-2-bereket` and reverted from `main` in PR #3; awaiting review of empty-month handling, summary rendering, `UC-10` comparison, and PDF/CSV export. |
| Monthly Summary Sequence Diagram | UC-9, Figures 4 & 7 | Pending | Pending upload to `main` and verification of read-only queries, summary calculations, and optional export block. |

## 4. Member Contributions

> Commit counts aggregate commits across all branches (`git shortlog -sne --all`).

| Member | Branch Name | Commit Count | Pull Request Link / Status |
| --- | --- | --- | --- |
| Dagim Arega | `feature/dagim-0179-17-user-stories`, `feature/dagim-0179-17-login-diagrams` | 19 (`dagmdagm491-netizen`: 11, `Your Full Name`: 8) | [PR #7](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/7) merged; merged [PR #4](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/4); diagrams PR pending |
| Thomas Mulugeta | `feature/tomas-4911/17-requirments` | 10 (`thomas` + `tomas`) | [PR #6](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/6) merged |
| Yoseph Mulugeta | `feature/phase-2-Yoseph` | 10 (`Yoseph-Z-Mulugeta`) | PR pending; contributed to [PR #7](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/7); merged [PR #6](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/6) |
| Bereket Haile | `feature/phase-2-bereket` | 14 (`Bereket-Haile` + `Bereket Haile`) | [PR #1](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/1), [PR #2](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/2), [PR #3 (revert)](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/3) merged |
| Werkneh Shumie | `feature/phase-2-werkneh` | 25 (`goldy` + `werkneh shumie`) | [PR #4](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/4), [PR #5](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/5) merged; Summary update PR pending |
| Bisrat Getachew | `feature/bisrat-0169-17-project-skeleton` | 12 (`Bisrat Getachew` + `bisru73`) | [PR #8](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/8) merged; merged [PR #7](https://github.com/bisru73/StudentWallet---Student-Expense-Tracking-System/pull/7) |

## 5. Issues & Resolutions

- **Single Source of Truth for SRS v1.2**: Instead of duplicating full specification text across markdown files, SRS references link to [docs/StudentWallet.docx](docs/StudentWallet.docx) (confirm `docs/StudentWallet.docx` is committed to `docs/` on `main`).
- **Pending Diagram & EA Deliverables**: `docs/design/diagrams/Monthly_Summary_Activity.png` was merged in PR #2 and reverted in PR #3 (`revert-2-feature/phase-2-bereket`), `feature/phase-2-Yoseph` currently contains a placeholder file at `docs/Design/diagram` (uppercase `Design`), and the remaining UML PNGs plus `docs/design/StudentWallet_EA.qea` are not yet on `main`. **Resolution**: Upload all exported diagrams under lowercase `docs/design/diagrams/` and `docs/design/StudentWallet_EA.qea`, keeping verification statuses as `Pending` or `In Review` until verified against SRS v1.2 Figures 2–8.
- **Target Branch Conventions & Merge Hygiene**: Multiple branches exist across contributors (`feature/<member>-...` and `feature/phase-2-<member>`), and concurrent edits to `README.md` required manual conflict resolution in PR #6 (`c353830`). **Resolution**: Target `main` via clean single-purpose feature branches (using `feature/phase-2-werkneh` for summary updates), sync branches with `main` before opening PRs with `.github/pull_request_template.md`, and keep concurrent edits isolated to assigned files.
- **File Naming, Coverage, and Git Identity Consistency**: PR #6 added both `docs/requirment.md` and root `requirment.md` (spelling typo), PR #7 added `docs/user stories.md` (space in filename) and `UC-01`–`UC-03`, `UC-10` (leaving `UC-04`–`UC-09` and `docs/Actors_and_Requirements.md` pending), and commits appear under multiple or unconfigured git identities (`goldy`/`werkneh shumie`, `thomas`/`tomas`, `Bereket-Haile`/`Bereket Haile`, `Bisrat Getachew`/`bisru73`, and `Your Full Name <your-email@example.com>`). **Resolution**: Standardize paths inside `docs/` without spaces or duplicate root copies, complete remaining `UC-04`–`UC-09` specs, and configure consistent local `git config user.name` and `user.email`.
Keep concurrent edits isolated to assigned files and verify branch hygiene before merging