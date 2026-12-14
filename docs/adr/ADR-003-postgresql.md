# ADR-003 — Adopt PostgreSQL

Status: Accepted

## Context

TaskFlow requires persistent storage for registered users, personal tasks and authenticated sessions.

The data model contains well-defined relationships, business invariants, uniqueness requirements and transactional operations.

The initial workload targets 1,000 registered users and 50 concurrent users.

## Alternatives Considered

1. PostgreSQL
2. MySQL
3. MongoDB
4. SQLite

## Decision

TaskFlow will use PostgreSQL as its primary relational database.

The initial architecture will use a single PostgreSQL instance with a normalized schema and database-enforced integrity constraints.

Local development will use Docker Compose and persistent storage.

## Positive Consequences

- Strong relational data integrity
- Primary key, foreign key and unique constraints
- Transaction support
- Flexible indexing and query capabilities
- Mature ecosystem
- Open-source database technology
- Practical experience with production-oriented relational database engineering

## Negative Consequences

- Requires database server provisioning and maintenance.
- Schema evolution requires controlled migrations.
- Backup and recovery procedures must be established.
- A single database instance introduces a potential single point of failure.

## Review Conditions

Reconsider the database architecture if workload, availability, scaling or operational requirements exceed the capabilities of the initial deployment.

Database technology replacement should only be considered when supported by demonstrated requirements.

## Implementation Status

Pending database infrastructure provisioning.
