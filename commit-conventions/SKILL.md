---
name: commit-conventions
description: Conventional Commits format plus atomic-PR discipline. Keeps history readable and changelogs automatic.
version: 1.1.0
author: Skillwright Community
license: MIT
platforms: [claude, cursor, windsurf, copilot]
triggers: [commit, git, pr, pull-request]
tags: [git, workflow, hygiene]
---

# Commit Conventions

Every commit and pull-request title must follow Conventional Commits. The format is non-negotiable because release notes and version bumps are generated from it.

## Format

```
<type>(<optional scope>): <subject>

<optional body — wrapped at 72 columns>

<optional footer — issue refs, breaking change notices>
```

## Types

| Type       | When to use it                                                       |
|------------|----------------------------------------------------------------------|
| `feat`     | New user-facing capability                                           |
| `fix`      | Bug fix                                                              |
| `perf`     | Code change that improves performance                                |
| `refactor` | Restructure without changing behaviour                               |
| `docs`     | Documentation only                                                   |
| `test`     | Adding or correcting tests                                           |
| `build`    | Build system, dependencies, packaging                                |
| `ci`       | CI configuration                                                     |
| `chore`    | Maintenance with no source impact (e.g. version bumps)               |
| `revert`   | Revert of a previous commit (include the reverted SHA in the body)   |

## Subject line

- Imperative mood: `add` not `added` or `adds`.
- Lowercase, no trailing period.
- ≤72 characters total including type and scope.
- Describe **what** the commit changes, not how.

Good: `feat(auth): add WebAuthn fallback for legacy browsers`
Bad: `Updated some files for auth`

## Body

- Optional, but expected for any non-trivial change.
- Explain **why**, not what — the diff already shows what.
- Reference the design doc, ticket, or incident that motivated the change.
- Wrap lines at 72 columns.

## Footer

- `BREAKING CHANGE:` on its own line, followed by a description and the migration path.
- `Refs:` for issue numbers (`Refs: #123, #456`).
- `Co-authored-by:` for pair-programming credit.

## Atomic PR rules

- One PR = one reviewable concern. Mixing a refactor with a bug fix doubles review time.
- A PR's title must match the merge commit's title (use squash merge with conventional title).
- Keep PRs under 400 lines of diff where possible. If you need more, split.
- Every PR description ends with a "Test plan" checklist a reviewer can run.

## Common mistakes to flag

- Mixing `refactor` and `feat` in one commit. Split it.
- Using `chore` to disguise a behaviour change. Use the right type.
- Stacked WIP commits inside a PR. Squash before merge or use fixup commits.
- Force-pushing over a reviewer's pending feedback. Add a new commit instead.
