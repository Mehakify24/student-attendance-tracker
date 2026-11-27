# SDLC plan: Incremental model

## Model Selection & Suitability
The **Incremental model** delivers the system as a sequence of self-contained, verifiable modules rather than a single big-bang release. Each increment passes through planning, design, and design-level testing before moving to the next.

| Factor | Why it suits this project |
|---|---|
| **Scope** | Requirements decompose cleanly into three independent vertical slices: (1) authentication & master data, (2) core attendance marking & calculation, and (3) shortage alerts & CSV reporting. |
| **Risk** | Core attendance workflows—blocking duplicate `(subject_id, date, period)` sessions, handling `0` classes held, and logging edits—are designed and verified early in Increment 2, surfacing requirement gaps before reporting is added. |
| **Time** | Within a 6-week schedule, a usable core system (login, enrolment, and marking) is completely designed and verified by Week 4, protecting core functionality even if reporting features face schedule pressure. |

*Comparison:* Waterfall delays validation of core marking rules until the end; Spiral adds prototype/risk-analysis overhead disproportionate to a small single-team design project; RAD relies on rapid UI-builder implementation, whereas this project is design-only with structured data-integrity requirements.

## Development Phases & Schedule

| Phase | Plan, Design & Test Activities | Output | Week |
|---|---|---|---|
| **Planning** | Elicit user roles, FR1–FR6, NFR1–NFR4; bound scope and define increment slices | Requirements & SDLC Plan | 1 |
| **Increment 1** | Design three-tier architecture, `USER`/`SUBJECT`/`ENROLMENT` tables, Login & Admin screens; dry-run T1, T2, T8, T11 | Auth & Master Data Design | 2 |
| **Increment 2** | Design `SESSION`/`ATTENDANCE`/`AUDITLOG` tables, marking flow, Mark Attendance wireframe; verify T3–T7 | Core Marking & Audit Design | 3–4 |
| **Increment 3** | Design Student dashboard threshold highlighting (`<75%`), CSV export format; verify T5, T9 | Alerts & Reporting Design | 5 |
| **Integration** | Trace all FR/NFRs end-to-end across diagrams, wireframes, and test cases; compile final report | Traceability Matrix & Final Report | 6 |
