# ADR-001 — Adopt Monorepo Architecture

Status: Accepted

## Context

TaskFlow contains frontend, backend, database, infrastructure and documentation components.

These components are maintained by a single developer and may require coordinated changes.

## Alternatives Considered

1. Separate repositories for each component.
2. A single monorepo containing all project components.

## Decision

TaskFlow will use a monorepo architecture.

All application source code, database migrations, infrastructure configurations, automation scripts and engineering documentation will be maintained within a single Git repository.

## Positive Consequences

- Simplified repository management
- Easier cross-component changes
- Centralized engineering documentation
- Simplified coordination of development and CI/CD

## Negative Consequences

- Reduced repository-level access isolation
- Potential increase in build complexity as the repository grows
- Greater need to maintain clear boundaries between components

## Review Conditions

Reconsider this decision if independent teams, security boundaries or repository scale introduce significant operational challenges.
