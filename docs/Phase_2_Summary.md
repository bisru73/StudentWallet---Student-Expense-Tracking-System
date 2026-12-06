# StudentWallet — Phase 2 Summary and Verification

## 1. Overview

StudentWallet is a student expense-tracking system developed for course SEng5331 at Wollo University KIOT to help students manage personal finances, record daily expenses, enforce budget limits, and review monthly spending summaries. Phase 2 focuses on Requirements Analysis and UML Modeling based on SRS v1.2—defining system actors, functional and non-functional requirements, use cases, and behavioral/architectural diagrams in Enterprise Architect—to establish a verified design baseline before code engineering begins.

## 2. Deliverables Table

| Deliverable | Assigned Member | Repository Path / Link |
| --- | --- | --- |
| Actors and Requirements | Dagim Arega | `docs/Actors_and_Requirements.md` |
| UC-4 Record Expense Diagrams | Thomas Mulugeta | `docs/design/diagrams/Record_Expense_Activity.png`, `docs/design/diagrams/Record_Expense_Sequence.png` |
| UC-6 Set Budget Limits Diagrams | Yoseph Mulugeta | `docs/design/diagrams/Set_Budget_Activity.png`, `docs/design/diagrams/Set_Budget_Sequence.png` |
| UC-9 Generate Monthly Summary Diagrams | Bereket Haile | `docs/design/diagrams/Monthly_Summary_Activity.png`, `docs/design/diagrams/Monthly_Summary_Sequence.png` |
| Phase 2 Summary and Verification | Werkneh Shumie | `docs/Phase_2_Summary.md` |
| Use Case Diagram & EA Model | Bisrat Getachew | `docs/design/diagrams/StudentWallet_Use_Case_Diagram.png`, `docs/design/StudentWallet_EA.qea` |

## 3. Verification Table

| Diagram / Model | SRS v1.2 Reference | Alignment Status & Notes |
| --- | --- | --- |
| Use Case Diagram | Use Cases (UC-1 to UC-13), Actors, Figures 2–8 | Pending final verification against 3 actors (Student, Administrator, Email Service (SMTP)), 13 use cases, and `<<extend>>` links (UC-11 extends UC-4; UC-10 extends UC-9). |
| Record Expense Activity Diagram | UC-4, Figures 3 & 6 | Pending verification of Student/System swimlanes, validation loop, balance check prompt, and 80%/100% warnings. |
| Record Expense Sequence Diagram | UC-4, Figures 3 & 6 | Pending verification of lifelines, alt blocks, and warning status returns (`NORMAL`, `NEAR_LIMIT`, `EXCEEDED`). |
| Set Budget Limits Activity Diagram | UC-6, Figures 5 & 8 | Pending verification of positive amount validation and non-blocking over-budget warning flow. |
| Set Budget Limits Sequence Diagram | UC-6, Figures 5 & 8 | Pending verification of `setLimit`, budget limit checks, and progress bar refresh flow. |
| Monthly Summary Activity Diagram | UC-9, Figures 4 & 7 | Pending verification of empty-month handling, summary rendering, UC-10 comparison, and PDF/CSV export. |
| Monthly Summary Sequence Diagram | UC-9, Figures 4 & 7 | Pending verification of read-only queries, summary calculations, and optional export block. |

## 4. Member Contributions

- **Dagim Arega**: Documented the system actors (Student, Administrator, Email Service (SMTP)) and SRS v1.2 functional and non-functional requirements in `docs/Actors_and_Requirements.md`.
- **Thomas Mulugeta**: Modeled UC-4 (Record Expense) with Activity and Sequence diagrams covering input validation, balance checks, and 80%/100% warning flows (`docs/design/diagrams/Record_Expense_Activity.png`, `docs/design/diagrams/Record_Expense_Sequence.png`).
- **Yoseph Mulugeta**: Modeled UC-6 (Set Budget Limits) with Activity and Sequence diagrams covering positive limit validation, `setLimit` interactions, and non-blocking warning/progress refresh flows (`docs/design/diagrams/Set_Budget_Activity.png`, `docs/design/diagrams/Set_Budget_Sequence.png`).
- **Bereket Haile**: Modeled UC-9 (Generate Monthly Summary) with Activity and Sequence diagrams covering empty-month handling, summary calculations, UC-10 comparison, and PDF/CSV export (`docs/design/diagrams/Monthly_Summary_Activity.png`, `docs/design/diagrams/Monthly_Summary_Sequence.png`).
- **Werkneh Shumie**: Compiled and structured the Phase 2 summary, deliverables tracking, diagram verification matrix, and team contribution records in `docs/Phase_2_Summary.md`.
- **Bisrat Getachew**: Authored the overarching Use Case Diagram (UC-1 to UC-13 and `<<extend>>` relationships) and consolidated the Enterprise Architect project model (`docs/design/diagrams/StudentWallet_Use_Case_Diagram.png`, `docs/design/StudentWallet_EA.qea`).

## 5. Issues & Resolutions

- **Pending Final Cross-Check Against SRS v1.2**: All UML diagrams and the Enterprise Architect model (`.qea`) are queued for final peer verification against SRS v1.2 Figures 2–8, actor definitions, and `<<extend>>` relationships (`UC-11` -> `UC-4`, `UC-10` -> `UC-9`) prior to Phase 3 implementation.
- **Branch Isolation & Merge Hygiene**: To avoid merge conflicts across concurrent Phase 2 documentation updates, all summary edits were scoped strictly to `docs/Phase_2_Summary.md` on `feature/phase-2-werkneh` until team deliverables are integrated.
