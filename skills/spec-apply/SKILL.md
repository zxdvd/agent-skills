---
name: spec-apply
description: Implement an existing spec driving change from tasks.md while keeping the spec and implementation synchronized. Use when the user asks to implement, apply, continue, or advance a specific specs/changes/<change-id>/ change.
---

# Spec Apply

Implement only an existing ready change.

## Preconditions

- Change must contain at least `README.md` and `tasks.md`.
- Status must be `ready` or `implementing`.
- If change id is unclear, list active `specs/changes/` candidates and ask the user to choose.
- If Status is `draft`, stop and send the user back to `spec-propose`.

## Flow

1. Read `README.md`, `tasks.md`, and relevant requirements/design/decisions/evidence files.
2. If Status is `ready`, update it to `implementing`.
3. Work one vertical slice at a time.
4. Respect `Parallel`, `HITL`, and `Depends on`.
5. Make the smallest code/doc changes needed for the current slice.
6. If implementation changes intended behavior, update the spec before continuing.
7. Run the task's validation command/action.
8. Check off a task only after validation passes or evidence is recorded.
9. When all implementation tasks are complete, set Status to `verifying`.

For validation evidence guidance, read `references/verification.md`.

## Output

Report files changed, task ids completed, validations run, remaining tasks, blockers, and whether the change is ready for `spec-review`.
