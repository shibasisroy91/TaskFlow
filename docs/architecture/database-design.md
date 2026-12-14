# TaskFlow — Database Design

Version: 1.0

Status: Proposed — Approved

## 1. Purpose

Define the physical database architecture, schema, integrity rules, access policies and recovery strategy for TaskFlow.

This document translates the approved domain model into an implementation-ready relational database design.

## 2. Database Technology

- Database engine: PostgreSQL
- Database name: taskflow
- Architecture: Single relational database instance
- Local provisioning: Docker Compose
- Local persistent storage: Docker named volume
- Backend connectivity: PostgreSQL connection pool

The exact PostgreSQL image version will be selected during infrastructure provisioning.

## 3. Naming Conventions

- Table names use plural snake_case.
- Column names use snake_case.
- Primary keys use the name id.
- Foreign keys identify the referenced entity, such as user_id.
- Constraint and index names must be descriptive and consistent.

## 4. Physical Data Model

### 4.1. Users

Stores registered user accounts.

| Column        | Data Type    | Nullable | Constraint or Default       |
| ------------- | ------------ | -------- | --------------------------- |
| id            | UUID         | No       | Primary key; generated UUID |
| name          | VARCHAR(100) | No       | Non-empty                   |
| email         | VARCHAR(254) | No       | Unique normalized email     |
| password_hash | TEXT         | No       | Non-empty                   |
| created_at    | TIMESTAMPTZ  | No       | Current timestamp           |

Email addresses will be trimmed and normalized to lowercase before storage and lookup.

This is TaskFlow's account identifier policy.

Plaintext passwords must never be stored.

### 4.2. Tasks

Stores personal tasks belonging to registered users.

| Column       | Data Type    | Nullable | Constraint or Default            |
| ------------ | ------------ | -------- | -------------------------------- |
| id           | UUID         | No       | Primary key; generated UUID      |
| user_id      | UUID         | No       | Foreign key referencing users.id |
| title        | VARCHAR(200) | No       | Non-empty                        |
| description  | TEXT         | Yes      | Optional                         |
| status       | VARCHAR(20)  | No       | Default pending                  |
| due_date     | DATE         | Yes      | Optional                         |
| created_at   | TIMESTAMPTZ  | No       | Current timestamp                |
| updated_at   | TIMESTAMPTZ  | No       | Current timestamp on creation    |
| completed_at | TIMESTAMPTZ  | Yes      | Conditional on task status       |

The backend must maintain updated_at when modifying a task.

### 4.3. Sessions

Stores authenticated user sessions.

| Column     | Data Type   | Nullable | Constraint or Default            |
| ---------- | ----------- | -------- | -------------------------------- |
| id         | UUID        | No       | Primary key; generated UUID      |
| user_id    | UUID        | No       | Foreign key referencing users.id |
| token_hash | TEXT        | No       | Unique and non-empty             |
| created_at | TIMESTAMPTZ | No       | Current timestamp                |
| expires_at | TIMESTAMPTZ | No       | Later than created_at            |

Session tokens must be generated using a cryptographically secure random generator.

Only a cryptographic hash of the session token is stored in the database.

Expired sessions must not authorize requests, even if their database records have not yet been deleted.

## 5. Relationships

- One user may own zero or more tasks.
- Every task must belong to exactly one existing user.
- One user may have zero or more sessions.
- Every session must belong to exactly one existing user.

Both foreign keys use restrictive deletion behaviour.

Account deletion and ownership transfer are outside the initial product scope.

## 6. Database Integrity Constraints

- All primary keys must be unique and non-null.
- Normalized email addresses must be unique.
- User names and task titles must not be blank.
- Email values must conform to the selected normalization policy.
- Task status must be pending or completed.
- Completed tasks must have a completion timestamp.
- Pending tasks must not have a completion timestamp.
- Sessions must reference existing users.
- Session expiration must occur after session creation.

Duplicate task titles are permitted.

Authentication, authorization and task ownership restrictions must additionally be enforced by the backend.

## 7. Normalization

The initial database schema follows the third normal form under the defined functional dependencies.

User information must not be duplicated unnecessarily in task or session records.

Task statistics and overdue conditions will be derived from existing task records.

No denormalization will be introduced without a demonstrated requirement.

## 8. Indexing Strategy

| Table    | Columns             | Purpose                         |
| -------- | ------------------- | ------------------------------- |
| users    | id                  | Primary key lookup              |
| users    | email               | Account lookup and uniqueness   |
| tasks    | id                  | Individual task lookup          |
| tasks    | user_id, created_at | User task listing and ordering  |
| tasks    | user_id, status     | Status filtering and statistics |
| sessions | id                  | Primary key lookup              |
| sessions | token_hash          | Session lookup and uniqueness   |
| sessions | user_id             | User session management         |
| sessions | expires_at          | Expired-session cleanup         |

Primary key and unique constraints automatically create supporting indexes.

Additional indexes must be evaluated against actual query patterns and execution plans.

## 9. Database Operations

The database must support:

- User registration and lookup
- Session creation, validation and invalidation
- Task creation, retrieval, modification and deletion
- Task completion and reopening
- Task status filtering
- Task statistics aggregation
- Expired-session cleanup

Every task operation initiated by a user must be scoped to that authenticated user's identity.

## 10. Transactions

PostgreSQL's default Read Committed isolation level will be used initially.

Related changes must be executed atomically.

Completing a task must update its status, completion timestamp and modification timestamp together.

Reopening a task must update its status and modification timestamp while clearing its completion timestamp.

Multi-statement operations requiring atomicity must use explicit transactions.

## 11. Concurrency

The initial application adopts a last-write-wins policy for conflicting task edits.

Updates should modify only the fields relevant to the requested operation.

This policy may allow later changes to overwrite earlier changes to the same field.

Optimistic concurrency control may be introduced if stronger conflict detection becomes necessary.

## 12. Date and Time Policy

Event timestamps will use TIMESTAMPTZ.

Task due dates will use DATE.

Overdue conditions will be calculated using the applicable user-local calendar date.

The backend may accept a validated IANA time zone identifier for date-dependent calculations.

The time zone will not be persisted in the initial schema.

## 13. Data Deletion

Tasks will be permanently deleted from the live database when deleted by their authenticated owner.

Sessions will be invalidated when users log out or their sessions are revoked.

Expired sessions will be removed through a controlled cleanup mechanism.

Deleted records may remain in retained database backups until those backups expire.

## 14. Database Access and Security

Separate database roles will be established for:

- Application runtime
- Schema migrations
- Administration
- Backup operations

The application runtime must not possess unnecessary administrative or schema modification privileges.

Production database connections must not be exposed directly to the public internet.

Credentials must remain outside version control.

Application database operations must use parameterized queries.

## 15. Migrations

All database schema changes must be version-controlled.

Migration files will reside in database/migrations.

Development seed data will reside in database/seeds.

Applied migrations must not be modified retrospectively in shared environments.

Subsequent schema changes must be introduced through new migrations.

Migration tooling will be selected during implementation.

## 16. Backup and Recovery

Initial proposed recovery policy:

- Backup frequency: Every 24 hours
- Backup retention: 30 days
- Backup storage: Separate from the application server
- Backup encryption: Required
- Restoration testing: Monthly
- Recovery Point Objective: 24 hours
- Recovery Time Objective: 4 hours

Restoration procedures must account for session invalidation so previously revoked sessions cannot become valid again.

Recovery objectives remain provisional until verified against production infrastructure and availability requirements.

## 17. Outstanding Decisions

- Exact PostgreSQL version and image
- Migration tooling
- Password hashing algorithm and parameters
- Session expiration duration
- Expired-session cleanup scheduling
- Database connection pool sizing
- Production database hosting configuration
- Production backup implementation
- Final recovery and availability objectives

## 18. Implementation Verification

Database implementation must verify:

- Successful database connectivity
- Persistence across container recreation
- Referential integrity
- Constraint enforcement
- Duplicate email prevention
- Valid task state transitions
- Transaction atomicity
- Role-based database permissions
- Migration reproducibility
- Backup and restoration correctness

Application-level authorization will be verified separately during backend and security engineering.
