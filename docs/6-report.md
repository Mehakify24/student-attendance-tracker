# Project Design Report: Student Attendance Tracker

**Course:** UCS 745 (Q2) | **Type:** Individual Software Design (No Implementation) | **SDLC Model:** Incremental  
**Artifacts:** [Requirements](1-requirements.md) · [SDLC Plan](2-sdlc-plan.md) · [Design](3-design.md) · [Screens](4-screens.md) · [Test Plan](5-test-plan.md)

---

## 1. System Overview & Chosen SDLC Model
The **Student Attendance Tracker** replaces paper-based class registers with a three-tier web system for **Faculty**, **Students**, and **Administrators**. It supports role-based authentication (`FR1`), student/subject/enrolment management (`FR2`), duplicate-safe attendance marking (`FR3`), live percentage calculation (`FR4`), configurable shortage flagging defaulting to `< 75%` (`FR5`), and CSV report export (`FR6`), backed by performance, password-hashing, audit-logging, and mobile-responsiveness constraints (`NFR1–NFR4`).

The **Incremental SDLC model** was selected over Waterfall, Spiral, and RAD for three reasons:
- **Scope:** The system divides naturally into three independent vertical increments—(1) authentication and master data, (2) attendance marking and calculation, and (3) shortage alerts and CSV reporting—allowing each module to be designed and verified cleanly.
- **Risk:** The highest-risk logic lies in attendance integrity (blocking duplicate sessions, handling zero held classes, and logging edits). Designing and validating this core in Increment 2 surfaces data-model or workflow flaws early, before downstream reporting depends on them.
- **Time Constraints:** Within a 6-week schedule, a complete, usable core design (login, enrolment, and marking) is verified by Week 4. Even if reporting scope faces time pressure, core attendance operations remain intact.

*Why not others?* Waterfall defers design validation until the end; Spiral introduces prototyping/risk-analysis overhead excessive for a small individual design project; RAD emphasizes rapid code/UI generation rather than disciplined schema and traceability design without implementation.

---

## 2. Development Phases Executed
Each increment followed a mini-cycle of **Plan → Design → Design-Level Verification**:

| Phase | Timeline | Key Activities & Deliverables |
|---|---|---|
| **Planning** | Week 1 | Defined problem statement, 3 user roles, `FR1–FR6`, `NFR1–NFR4`, scope boundaries, and 3-increment roadmap ([1-requirements.md](1-requirements.md), [2-sdlc-plan.md](2-sdlc-plan.md)). |
| **Increment 1: Auth & Master Data** | Week 2 | Designed three-tier architecture, `USER`, `SUBJECT`, and `ENROLMENT` entities, and Login / Manage Records wireframes; verified access-control and password-hashing rules (`T1, T2, T8, T11`). |
| **Increment 2: Core Marking & Audit** | Weeks 3–4 | Designed `SESSION`, `ATTENDANCE`, and `AUDITLOG` schema, marking flowchart, and Mark Attendance wireframe; verified duplicate blocking, percentage math, and audit logging (`T3–T7`). |
| **Increment 3: Alerts & Reporting** | Week 5 | Designed `< 75.0%` (`LOW`) vs. `>= 75.0%` (`OK`) dashboard rules, Student attendance wireframe, and CSV reporting flow; verified threshold and export consistency (`T5, T9`). |
| **Integration & Review** | Week 6 | Conducted end-to-end consistency checks across ER diagrams, wireframes, and test cases; finalized traceability matrix and this report ([5-test-plan.md](5-test-plan.md)). |

---

## 3. Testing Outcomes (Design-Level Verification)
Because this project is **design-only** with no executable code, testing was performed through **static design walkthroughs, control-flow tracing, and boundary-value dry-runs** against the ER schema, marking flow, and UI wireframes:

- **Full Requirements Coverage:** All 10 requirements (`FR1–FR6`, `NFR1–NFR4`) map cleanly to 12 test cases (`T1–T12`) in the Requirements Traceability Matrix with zero orphaned requirements or untraceable features.
- **Data Integrity & Concurrency Logic (`T3, T7, T8`):** Tracing the marking workflow confirmed that a unique constraint on `SESSION(subject_id, date, period)` prevents duplicate registers for the same lecture slot while offering a controlled edit path that records every change in `AUDITLOG`.
- **Calculation & Boundary Accuracy (`T4, T5, T6`):** Boundary dry-runs verified `18/24 = 75.0%` displays `OK` (no false shortage warning), `17/24 = 70.8%` triggers `LOW`, and `0` held classes displays `N/A` rather than failing on division by zero.
- **Security, Export & Responsiveness (`T1, T2, T9–T12`):** Schema and wireframe walkthroughs confirmed role-gated routes, salted `USER.password_hash` storage (no plaintext passwords), single-query class loading within the 3-second target, CSV parity with on-screen tables, and compact mobile-friendly layouts.

---

## 4. Conflict-Resolution Process
Even in an individual design project, competing stakeholder needs and constraints create design conflicts. Each conflict was resolved using a structured four-step process:
1. **Identify:** State the competing requirements or stakeholder goals explicitly.
2. **Assess Impact:** Evaluate options against data integrity risk, scope boundaries, and the 6-week timeline.
3. **Decide:** Select the simplest option that protects correctness without inflating scope.
4. **Trace:** Record the resolution in requirements, schema/wireframes, and test cases.

**Key Conflicts Resolved:**
- *Faculty marking speed vs. accidental submissions:* Faculty requested all students default to `Present` for fast roll call, risking accidental save of an unedited class. **Resolution:** Retained the `Present` default (`3-design.md` step E) and added a mandatory **Confirm summary** (`Present: X, Absent: Y`) before committing (`4-screens.md`).
- *Edit flexibility vs. grade/attendance accountability:* Faculty need to fix marking mistakes, while students and administrators require tamper-resistance. **Resolution:** Blocked duplicate session creation (`T3`) and routed corrections through an edit workflow that logs every change in `AUDITLOG` (`NFR3`, `T7`).
- *Feature creep vs. 6-week time constraint:* Potential additions such as automated SMS/email alerts and biometric/QR hardware check-in threatened scope stability. **Resolution:** Explicitly moved hardware integration and external messaging out of scope (`1-requirements.md`), satisfying shortage visibility via `LOW` dashboard indicators and CSV export (`FR5, FR6`).

---

## 5. Key Lessons Learned
1. **Test cases expose missing design rules early:** Writing boundary tests (`T6: 0 classes held`, `T4: exact 75.0%`) alongside the ER diagram caught division-by-zero and `>=` vs. `>` threshold ambiguities before any UI or database design solidified.
2. **Incremental slicing reduces rework:** Validating authentication and master data (`Increment 1`) before attendance sessions (`Increment 2`) ensured foreign-key relationships (`SUBJECT.faculty_id`, `ENROLMENT`) were stable before marking flows relied on them.
3. **Explicit scope boundaries protect schedule:** Documenting what is *out of scope* early prevents design bloat and keeps non-functional requirements (`NFR1–NFR4`) realistic for a small team or individual designer.
4. **Traceability is the backbone of design-only projects:** Without running code, a clear chain from `FR/NFR → Schema/Flow/Screen → Test Case` is the primary proof that every user need is genuinely solved by the design.
