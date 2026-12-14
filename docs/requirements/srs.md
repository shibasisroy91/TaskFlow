# TaskFlow — Software Requirements Specification

Version: 1.0

Status: Functional baseline; non-functional targets provisional

## 1. Purpose

Define the functional and non-functional requirements of TaskFlow.

## 2. Functional Requirements

| ID    | Requirement                                                |
| ----- | ---------------------------------------------------------- |
| FR-01 | The system shall allow users to register an account.       |
| FR-02 | The system shall allow registered users to authenticate.   |
| FR-03 | The system shall allow authenticated users to log out.     |
| FR-04 | Users shall be able to create personal tasks.              |
| FR-05 | Users shall be able to retrieve their own tasks.           |
| FR-06 | Users shall be able to edit their own tasks.               |
| FR-07 | Users shall be able to delete their own tasks.             |
| FR-08 | Users shall be able to mark tasks as completed.            |
| FR-09 | Users shall be able to filter tasks by status.             |
| FR-10 | Users shall be able to assign optional due dates.          |
| FR-11 | The system shall display task statistics.                  |
| FR-12 | Users shall be able to reopen completed tasks.             |
| FR-13 | Users shall be able to provide optional task descriptions. |

## 3. Non-Functional Requirements

| ID     | Category           | Requirement                                                                 |
| ------ | ------------------ | --------------------------------------------------------------------------- |
| NFR-01 | Capacity           | Support an initial target of 1,000 registered users.                        |
| NFR-02 | Concurrency        | Support an initial target of 50 concurrent users.                           |
| NFR-03 | Performance        | Target typical API response times below 500 ms under the expected workload. |
| NFR-04 | Availability       | Target 99.9% monthly availability, subject to infrastructure review.        |
| NFR-05 | Security           | Prevent unauthorized access to private user data.                           |
| NFR-06 | Persistence        | Committed task data shall survive normal application restarts.              |
| NFR-07 | Compatibility      | Support desktop, tablet and mobile web browsers.                            |
| NFR-08 | Recovery           | Maintain daily database backups.                                            |
| NFR-09 | Maintainability    | Maintain modular architecture and engineering documentation.                |
| NFR-10 | Cost               | Minimize initial infrastructure and operational expenditure.                |
| NFR-11 | Transport Security | Protect production network communication using HTTPS.                       |

## 4. Business Rules

Business rules and domain invariants are maintained in the domain model.

## 5. System Constraints

The initial application will focus exclusively on individual task management.

## 6. Outstanding Requirements

- Define session expiration policy.
- Define the user time zone policy.
- Define supported browser versions.
- Formalize performance measurement criteria.
- Reconcile availability and disaster recovery targets.
- Define account and personal data retention policies.

## 7. Verification

Each requirement must be traceable to relevant design decisions, implementation tasks and verification scenarios.
