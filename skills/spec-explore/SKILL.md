---
name: spec-explore
description: Explore whether a requested change needs the spec driving workflow before writing specs or code. Use when the user asks to investigate, brainstorm, clarify, grill, stress-test an idea, decide whether to use spec driving, or when scope, behavior, ownership, validation, rollout, or repo impact is unclear. If an active specs/changes/<change-id>/ already exists, use spec-review instead.
---

# Spec Explore

Pre-spec only. Do not write implementation code. Do not create full spec files.

## Modes

- `triage`: default. Decide fast path vs spec driving.
- `brainstorm`: rough goals or ideas. Give 2-3 options, trade-offs, and a recommendation.
- `grill`: stress-test an idea. Probe key assumptions one at a time; recommend an answer for each.

## Decision

Use spec driving for cross-repo work, multi-module changes, architecture shifts, breaking behavior, complex boundaries, multi-agent execution, or bugfixes that need evidence.

Use fast path for low-risk local edits: copy changes, single-file fixes, mechanical renames, temporary debugging, or an issue/MR that already defines behavior and validation.

If the answer is fast path, say so and stop. Do not force a spec.

## Flow

1. Inspect local docs/routes only when needed to identify repo or scope.
2. Classify scope: `repo` or `cross-repo`.
3. Identify context, likely modules/repos, and suggested change id: `YYYY-MM-<context>-<short-name>`.
4. Ask only blocking questions that affect scope, behavior, validation, compatibility, rollout, or ownership.
5. Ask one question at a time. Prefer 1-3 concrete options and a recommended default.
6. For breaking changes, require a compatibility strategy: strict removal, alias, migration warning, or feature flag.
7. For real-environment validation, identify the validation entrypoint before proposing work.

For cross-repo work, read `references/cross-repo.md`.

## Output

```markdown
## Recommendation
Exploration mode: triage | brainstorm | grill
Use spec driving: yes | no
Complexity: light | standard | program
Scope: repo | cross-repo
Context: <context>
Suggested change id: YYYY-MM-<context>-<short-name>

## Why / What / Non-Goals
...

## Acceptance Direction
- ...

## Options
- ...

## Open Questions
- ...

## Next Step
Run `spec-propose` when ready.
```
