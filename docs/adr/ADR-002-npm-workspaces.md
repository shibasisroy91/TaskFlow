# ADR-002 — Adopt npm Workspaces

Status: Accepted

## Context

TaskFlow uses a monorepo containing separate JavaScript and TypeScript applications.

A dependency management strategy is required for these applications.

## Alternatives Considered

1. Independent npm packages with separate lockfiles.
2. Native npm workspaces.
3. Advanced monorepo tooling such as Nx or Turborepo.

## Decision

TaskFlow will use native npm workspaces.

The repository will maintain a root workspace configuration and a shared package lockfile.

Individual applications will declare their own dependencies and scripts.

## Positive Consequences

- Centralized dependency installation
- Consistent dependency resolution
- Support for future internal packages
- Minimal additional tooling
- Simplified monorepo management

## Negative Consequences

- Shared lockfile coordination
- Dependency hoisting may conceal undeclared dependencies if package boundaries are not properly enforced.
- Limited advanced build orchestration and caching compared with specialized tooling.

## Review Conditions

Evaluate advanced monorepo tooling if application count, build duration or dependency complexity significantly increases.

## Implementation Status

Workspace configuration will be introduced during application initialization.
