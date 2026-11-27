# Design

## Use cases

```mermaid
flowchart LR
  A[Administrator] --> L([Log in])
  F[Faculty] --> L
  S[Student] --> L
  A --> M([Manage records])
  F --> K([Mark or correct attendance])
  F --> R([Export report])
  S --> V([View own attendance])
```

## Architecture (three-tier)

```mermaid
flowchart TD
  UI[Web interface] --> AUTH[Authentication]
  UI --> ATT[Attendance]
  UI --> REP[Reporting]
  AUTH --> DB[(Relational database)]
  ATT --> DB
  REP --> DB
```

## Database

```mermaid
erDiagram
  USER ||--o{ SUBJECT : teaches
  USER ||--o{ ENROLMENT : has
  SUBJECT ||--o{ ENROLMENT : includes
  SUBJECT ||--o{ SESSION : holds
  SESSION ||--o{ ATTENDANCE : records
  USER ||--o{ ATTENDANCE : receives
  USER ||--o{ AUDITLOG : makes
  USER {
    int user_id PK
    string name
    string role
    string password_hash
  }
  SUBJECT {
    int subject_id PK
    string name
    int faculty_id FK
  }
  ENROLMENT {
    int student_id FK
    int subject_id FK
  }
  SESSION {
    int session_id PK
    int subject_id FK
    date date
    int period
  }
  ATTENDANCE {
    int session_id FK
    int student_id FK
    string status
  }
  AUDITLOG {
    int log_id PK
    int user_id FK
    string change
    datetime time
  }
```

## Marking attendance

```mermaid
flowchart TD
  A[Faculty logs in] --> B[Select subject, date, period]
  B --> C{Session already marked?}
  C -- Yes --> D[Block duplicate and offer edit]
  C -- No --> E[Show students, all Present]
  E --> F[Mark absentees]
  F --> G[Confirm summary]
  G --> H[Save and update percentages]
```

## Key Design Rules & Constraints
- **Session uniqueness:** `SESSION` enforces a unique constraint on `(subject_id, date, period)` so duplicate sessions for the same class slot are blocked at both the database and workflow layers (FR3).
- **Composite keys:** `ENROLMENT` uses `(student_id, subject_id)` and `ATTENDANCE` uses `(session_id, student_id)` to prevent duplicate enrolments or duplicate marks per student per session.
- **Percentage & threshold rule:** `percentage = (classes attended / classes held) × 100` rounded to 1 decimal place; if `classes held = 0`, display `N/A` (no warning). Values `< 75.0%` display `LOW`; `>= 75.0%` display `OK` (FR4, FR5).
- **Auditability:** Any edit to an existing `ATTENDANCE` record writes an immutable entry to `AUDITLOG` capturing `user_id`, the `change`, and `time` (NFR3).
- **Security & responsiveness:** `USER.password_hash` stores one-way salted password hashes (NFR2), and all views in [Screens](4-screens.md) use a compact single-column layout suitable for mobile viewports (NFR4).
