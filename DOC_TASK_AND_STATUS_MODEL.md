# Task and Status Model

## Status lifecycle

`Not started → Assigned → In progress → Submitted for review → Completed`

Alternate transitions:
- `In progress → Blocked`
- `Blocked → In progress`
- `Submitted for review → Rework required`
- `Rework required → In progress`
- Any non-final state → `Cancelled` with reason

## Status integrity

- `Assigned` means owner and scope are recorded.
- `In progress` means work has actually begun in the conversation/tool workflow.
- `Blocked` requires a concrete blocker.
- `Submitted for review` requires a deliverable.
- `Completed` requires acceptance criteria to be satisfied to the extent verified.
- A task may be complete while the project remains incomplete.

## Board fields

Task ID | Task | Owner | Reviewer | Priority | Status | Depends on | Evidence | Notes
