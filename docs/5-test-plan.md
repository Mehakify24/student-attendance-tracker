# Test plan

These tests are designed and verified via static design walkthroughs (not executed, because the system is design-only with no implemented code).

## Test Cases

| ID | Requirement | Test Scenario | Expected Result | Walkthrough Outcome |
|---|---|---|---|---|
| T1 | FR1 | Wrong password entered at login | Login refused; no session issued | Verified against Auth module & Login screen |
| T2 | FR1 | Student attempts to open faculty marking page | Access denied via role check (`USER.role`) | Verified against role-based Auth flow |
| T3 | FR3 | Same `(subject_id, date, period)` marked twice | Second entry blocked; prompt to edit existing session | Verified against `SESSION` constraint & marking flow |
| T4 | FR4, FR5 | 18 attended of 24 held (`75.0%`) | Displays `75.0%` and `OK` (no shortage warning) | Verified boundary rule (`>= 75.0%`) |
| T5 | FR4, FR5 | 17 attended of 24 held (`70.8%`) | Displays `70.8%` and `LOW` shortage warning | Verified calculation & threshold flag |
| T6 | FR4 | No classes held (`0` sessions recorded) | Displays `N/A` without division-by-zero error | Verified edge-case handling rule |
| T7 | NFR3 | Faculty edits an existing attendance record | `ATTENDANCE.status` updated and `AUDITLOG` row created | Verified against `ATTENDANCE` & `AUDITLOG` schema |
| T8 | FR2 | Administrator adds a student enrolment | `ENROLMENT` created; student appears in class list | Verified against `ENROLMENT` FK & Mark Attendance list |
| T9 | FR6 | Faculty exports subject attendance report | CSV columns and percentages match on-screen values | Verified against Reporting module & Student table |
| T10 | NFR1 | Load Mark Attendance screen for a 60-student class | Single indexed query renders screen under 3s budget | Verified by design (indexed FKs, lightweight HTML) |
| T11 | NFR2 | Inspect stored user credentials | Only salted `password_hash` stored; no plaintext field | Verified against `USER` schema |
| T12 | NFR4 | View dashboards on 375px mobile viewport | Tables/forms stack cleanly without horizontal overflow | Verified against compact wireframe widths |

## Requirements Traceability Matrix

| Requirement | Increment | Design Artifact | Test Cases |
|---|---|---|---|
| FR1 (Role-based login) | Increment 1 | `USER` table, Auth tier, Login wireframe | T1, T2 |
| FR2 (Master data & enrolments) | Increment 1 | `USER`, `SUBJECT`, `ENROLMENT`, Manage Records wireframe | T8 |
| FR3 (Mark attendance, block duplicates) | Increment 2 | `SESSION`, `ATTENDANCE`, Marking flow, Mark Attendance wireframe | T3 |
| FR4 (Attendance percentage calculation) | Increment 2 | `SESSION`/`ATTENDANCE` aggregation, My Attendance wireframe | T4, T5, T6 |
| FR5 (Shortage threshold highlighting) | Increment 3 | Threshold rule (`<75%`), My Attendance wireframe (`LOW`/`OK`) | T4, T5 |
| FR6 (CSV export) | Increment 3 | Reporting tier, Use-case diagram | T9 |
| NFR1 (Load < 3s) | Integration | Three-tier architecture, relational indexes | T10 |
| NFR2 (Hashed passwords) | Increment 1 | `USER.password_hash` | T11 |
| NFR3 (Audit logging on edits) | Increment 2 | `AUDITLOG` table, Marking flow edit path | T7 |
| NFR4 (Mobile compatibility) | Increment 1–3 | Responsive wireframes (`4-screens.md`) | T12 |
