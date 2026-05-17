---
name: spec-propose
description: Create or update a spec driving change proposal. Use when the user asks to write a spec, create a change, propose, plan, or split tasks, and the request has enough scope and behavior clarity. This skill writes spec files only; it does not implement code.
---

# Spec Propose

Write spec artifacts only. Do not implement code.

## Defaults

- Active path: `specs/changes/<YYYY-MM-context-short-name>/`.
- Default files: `README.md` and `tasks.md`.
- Add `requirements.md`, `design.md`, `evidence.md`, or `decisions.md` only when complexity justifies them.
- Use the creation month in the change id, not the day.
- Match the user's language unless instructed otherwise.

## Complexity

- `light`: one repo, clear boundaries. `README.md` + `tasks.md`.
- `standard`: multiple modules or tricky behavior. Add requirements/design only if useful.
- `program`: cross-repo, rollout/config/release complexity. Include repo ownership and final evidence.

For cross-repo proposals, read `references/cross-repo.md`.
For file templates, read `references/change-layout.md`.

## Flow

1. Choose location: repo-local, workspace copy, or cross-repo coordination change.
2. Set `Status: draft` if blocking questions remain; otherwise `Status: ready`.
3. Write observable acceptance criteria. Prefer EARS for complex behavior.
4. Split `tasks.md` by vertical slice, not backend/frontend/test layers.
5. Each task must include validation: command, manual action, environment check, or evidence target.
6. Mark HITL, parallelism, and dependencies when relevant.
7. Include Final Verification.
8. Self-check: Why, What, Non-Goals, acceptance, and tasks must not conflict.

## Output

Report change path, created/updated files, status, complexity, blocking questions, and recommended next skill.
