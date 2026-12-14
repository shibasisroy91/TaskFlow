# TaskFlow — Domain Model

Version: 1.0

Status: Approved

## 1. Business Domain

Personal task management.

## 2. Subdomains

| Subdomain          | Classification |
| ------------------ | -------------- |
| Task Management    | Core           |
| Account Management | Generic        |

## 3. Entities

### User

Represents a registered individual.

Attributes:

- User identity
- Name
- Email address
- Registration date

### Task

Represents an individual activity owned by a user.

Attributes:

- Task identity
- Owner
- Title
- Optional description
- Status
- Optional due date
- Creation time
- Last modification time
- Conditional completion time

## 4. Entity Relationships

A user can own zero or more tasks.

A task must belong to exactly one user.

## 5. Task Lifecycle

| Current State | Action   | Resulting State |
| ------------- | -------- | --------------- |
| Non-existent  | Create   | Pending         |
| Pending       | Complete | Completed       |
| Completed     | Reopen   | Pending         |
| Pending       | Edit     | Pending         |
| Completed     | Edit     | Completed       |
| Pending       | Delete   | Removed         |
| Completed     | Delete   | Removed         |

Deletion terminates the task lifecycle.

## 6. Business Rules

| ID    | Rule                                                      |
| ----- | --------------------------------------------------------- |
| BR-01 | Every user must have a unique identity.                   |
| BR-02 | An email address cannot belong to multiple accounts.      |
| BR-03 | Users must be authenticated to manage tasks.              |
| BR-04 | Users can only access their own tasks.                    |
| BR-05 | Every task must have a valid owner.                       |
| BR-06 | Every task must have a non-empty title.                   |
| BR-07 | New tasks are always pending.                             |
| BR-08 | Task descriptions and due dates are optional.             |
| BR-09 | Duplicate task titles are permitted.                      |
| BR-10 | Completing a task records its completion time.            |
| BR-11 | Reopening a task clears its completion time.              |
| BR-12 | Pending and completed tasks can be edited.                |
| BR-13 | Pending and completed tasks can be deleted.               |
| BR-14 | Deleted tasks cannot be restored through the application. |
| BR-15 | Task ownership cannot be transferred.                     |

## 7. Domain Invariants

- Every task must have an existing owner.
- Every task must have a non-empty title.
- Task status must be either pending or completed.
- Completed tasks must have a completion time.
- Pending tasks must not have a completion time.

## 8. Value Objects

Potential domain value objects include:

- Email address
- Task title
- Due date

## 9. Derived Information

The following information is derived from existing tasks:

- Total task count
- Pending task count
- Completed task count
- Completion rate
- Overdue condition

A pending task is overdue when its due date has passed according to the applicable local date.

Overdue is not an independent task status.

## 10. Domain Exclusions

Task sharing, ownership transfer, recurring tasks, deleted task recovery and account deletion are outside the initial product scope.

Authentication sessions are technical application records rather than core business entities.
