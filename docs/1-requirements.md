# Requirements

## Purpose
Replace paper registers with a web system that records attendance and flags students below the required percentage (assumed 75%, configurable).

## Users
| User | Needs |
|---|---|
| Faculty | Mark and correct attendance for their classes |
| Student | View subject-wise attendance and shortage warnings |
| Administrator | Manage students, subjects, faculty and enrolments |

## Functional requirements
- FR1: Role-based login
- FR2: Administrator manages students, subjects and enrolments
- FR3: Faculty marks attendance by class and date; duplicate sessions are blocked
- FR4: Percentage = classes attended / classes held x 100
- FR5: Students below the threshold are highlighted
- FR6: Reports can be exported as CSV

## Non-functional requirements
- NFR1: Pages load within 3 seconds
- NFR2: Passwords are hashed
- NFR3: Attendance edits are logged
- NFR4: Screens work on mobile

## Scope & Assumptions
- **In scope:** Web-based attendance tracking for one department/institution across Faculty, Student, and Administrator roles; configurable shortage threshold (default `75%`); CSV report export.
- **Out of scope:** Biometric/RFID/QR hardware integration, automated SMS/email alerts, and native mobile apps.
