---
name: spec-archive
description: Archive a completed spec driving change and optionally promote durable knowledge into long-term docs. Use when the user asks to archive, close, finalize, or clean up a specs/changes/<change-id>/ change that is already done.
---

# Spec Archive

Archive only completed work.

## Preconditions

- Change Status must be `done`.
- If not done, run `spec-review` first.
- Do not archive incomplete or disputed work.

## Flow

1. Read README, tasks, and optional evidence/design/decisions.
2. Confirm outcome: `shipped`, `cancelled`, or `superseded`.
3. Update README Status to `archived`.
4. Add or update an Outcome section when final result is unclear.
5. Move the full change directory:
   - from `specs/changes/<change-id>/`
   - to `specs/archive/recent/<change-id>/`
6. Decide what is useful six months later.
7. Promote only durable knowledge to long-term docs.

For durable-knowledge rules, read `references/archive-policy.md`.

## Output

Report archive path, outcome, long-term docs created/updated, and any follow-up items.
