# TaskFlow — Development Workflow

Version: 1.0

Status: Proposed — pending approval

## 1. Purpose

Establish a consistent engineering workflow for developing, reviewing, testing, integrating and releasing TaskFlow.

## 2. Branching Strategy

TaskFlow follows GitHub Flow.

The main branch represents the stable integration baseline and should remain deployable once the application becomes operational.

All routine engineering changes must be implemented in short-lived branches and integrated through pull requests.

## 3. Branch Naming

- feature/ — New functionality
- fix/ — Bug corrections
- chore/ — Engineering maintenance
- docs/ — Documentation
- refactor/ — Internal restructuring
- test/ — Testing improvements
- infra/ — Infrastructure changes
- hotfix/ — Urgent production corrections

## 4. Commit Convention

TaskFlow follows Conventional Commits.

Format:

type(scope): description

Supported types include feat, fix, docs, refactor, test, perf, build, ci, chore and style.

Commits should represent coherent engineering changes.

## 5. Engineering Task Management

Implementation tasks and defects will be tracked through GitHub Issues beginning with database engineering.

Each task must define:

- Objective
- Scope
- Dependencies
- Technical approach
- Acceptance criteria
- Expected deliverables

Task lifecycle:

Backlog → Ready → In Progress → In Review → Verified → Done

## 6. Development Process

1. Identify and understand the engineering task.
2. Review requirements and dependencies.
3. Establish and approve the technical approach.
4. Create a branch from an up-to-date main branch.
5. Implement the agreed solution.
6. Perform applicable local verification.
7. Update relevant documentation.
8. Commit and push the changes.
9. Create a pull request.
10. Review the implementation.
11. Resolve blocking findings.
12. Merge verified changes.
13. Remove the completed development branch.
14. Synchronize the local main branch.

## 7. Pull Request Policy

All routine changes must be reviewed before merging.

Pull requests must describe the implemented changes, associated requirements, verification evidence and known limitations.

Squash and merge is the preferred merge strategy.

## 8. Quality Gates

Applicable quality gates include:

- Linting
- Type checking
- Unit tests
- Integration tests
- Application builds
- Security checks
- Architecture and code review
- Documentation verification

Automated gates will be introduced incrementally.

Until automated checks are available, applicable manual verification is required.

## 9. Definition of Ready

A task is ready when its requirements, scope, dependencies, technical approach and acceptance criteria are sufficiently understood.

## 10. Definition of Done

A task is done when:

- Acceptance criteria are satisfied.
- Applicable automated and manual checks pass.
- Blocking review findings are resolved.
- Relevant documentation is updated.
- Changes are merged into the target branch.
- No unresolved blocking defects remain.

## 11. Security Policy

Secrets, credentials, personal data, production database records and sensitive backups must never be committed to the repository.

Environment-specific secrets must be maintained outside version control.

The public repository must be inspected for sensitive content before pushing changes.

## 12. Release Management

TaskFlow will adopt Semantic Versioning.

Version 0.x represents initial development.

Version 1.0.0 will represent the first verified production release and its initial public API baseline.

Release tags must correspond to verified milestones.

## 13. Production Deployment

Production deployments must originate from verified code and use a documented deployment process.

Deployment and database migration recovery procedures must be established before production launch.

## 14. Exceptions

Temporary deviations from this workflow must be documented and justified.

Branch protection, automated quality gates and deployment automation will be configured during their respective engineering phases.
