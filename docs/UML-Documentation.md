# UML Documentation — StudentWallet

**Prepared by:** Bisrat Getachew (0169/17) · **Phase:** 2 and 3 · **Week:** 2

**Tool:** Enterprise Architect (EA). Every diagram has a PNG in `docs/diagrams/` and its EA project file in `docs/model/`. Only the author edits their own EA file.

## 1. Diagrams and who made them

| Diagram | Use case | Purpose | PNG file | EA file | Author | Merged |
|---|---|---|---|---|---|---|
| Use Case Diagram | all | Overview of actors and functions | `UseCaseDiagram.png` | `0169-17-use-case-diagram` | Bisrat | [ ] |
| Activity | UC-02 Log In | Flow of the login, with every alternative | `UC-02-Login-Activity.png` | `0179-17-login-diagrams` | Dagim | [ ] |
| Sequence | UC-02 Log In | Object interactions of the login | `UC-02-Login-Sequence.png` | `0179-17-login-diagrams` | Dagim | [ ] |
| Activity | UC-05 Record Expense | Flow of recording an expense | `UC-05-RecordExpense-Activity.png` | `0703-17-expense-diagrams` | Yoseph | [ ] |
| Sequence | UC-05 Record Expense | Object interactions | `UC-05-RecordExpense-Sequence.png` | `0703-17-expense-diagrams` | Yoseph | [ ] |
| Activity | UC-08 View Monthly Summary | Flow of the summary, with the budget check | `UC-08-MonthlySummary-Activity.png` | `2010-17-summary-diagrams` | Werkneh | [ ] |
| Sequence | UC-08 View Monthly Summary | Object interactions | `UC-08-MonthlySummary-Sequence.png` | `2010-17-summary-diagrams` | Werkneh | [ ] |
| Activity | UC-09 Set Monthly Budget | Flow of setting a budget | `UC-09-SetBudget-Activity.png` | `0141-17-budget-diagrams` | Bereket | [ ] |
| Sequence | UC-09 Set Monthly Budget | Object interactions | `UC-09-SetBudget-Sequence.png` | `0141-17-budget-diagrams` | Bereket | [ ] |
| Class Diagram | whole system | Static structure: 20 classes in 5 packages | `StudentWallet-ClassDiagram.png` | `StudentWallet` | Thomas | [ ] |
| Class Diagram (updated) | whole system | After reverse engineering | `StudentWallet-ClassDiagram-Updated.png` | `StudentWallet` | Thomas | [ ] |

PNG files are in `docs/diagrams/`. EA files (`.qea` or `.eap`) are in `docs/model/`. The guidelines ask for three to four use cases with an Activity and a Sequence Diagram each: UC-02, UC-05, UC-08 and UC-09.

## 2. How to read each diagram

| Diagram | What to look for |
|---|---|
| Use Case | One boundary named StudentWallet, actors Guest and Student outside it, UC-01 to UC-11 inside. UC-08 and UC-09 include UC-11 |
| Activity | Initial node, actions, decisions with guards, merges, control flows, final nodes. Swimlanes separate Student and System |
| Sequence | Actor, boundary objects (WebServer, PageRenderer), control objects (controllers), entity objects (Student, Wallet, Budget). Messages in time order, returns dashed, `alt` boxes for alternatives |
| Class | Classes with attributes and types, operations with parameters and return types. Inheritance (Income and Expense extend Transaction), composition (Student owns Wallet, Wallet owns transactions and budgets), aggregation (shared services such as Validator and SessionManager), association, dependency |

## 3. Design rules every diagram follows

- In-memory storage only. **No database** appears anywhere.
- The actor talks only to boundary objects. Controllers never talk to the actor.
- Controllers receive the logged-in `Student` from the session, never a student ID from a form (FR-18).
- Use case numbers are UC-01 to UC-11 (budget is UC-09 and UC-11).
- A month runs from its first to its last day, inclusive. Overspent only when expenses are strictly greater than the budget.

## 4. Consistency checks (done by the coordinator)

| Check | Result |
|---|---|
| Every message in a sequence diagram exists in a class spec | [ ] |
| Class names and signatures in the Class Diagram match the class specs | [ ] |
| Every FR has a use case and a class (see `Requirements-Traceability.md`) | [ ] |
| All file names are lower-case folders with hyphens and no spaces | [ ] |
| PNGs are readable | [ ] |

## 5. How a diagram is exported

1. In EA, open the diagram, then right-click the background → **Save as Image…** → PNG.
2. Open the PNG and check that every label is readable.
3. Save the project (Ctrl+S) and close EA before copying the file, so no lock files are committed.
4. Upload the PNG to `docs/diagrams/` and the EA file to `docs/model/` on the author's own branch, then open a Pull Request.

## 6. Known issues

- EA's unregistered trial may put a watermark on exported images. To be confirmed with the instructor.
- The phase-3 report `Phase_2_Report.md` keeps its name from the guidelines. To be confirmed with the instructor.
