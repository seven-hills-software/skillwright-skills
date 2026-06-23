---
name: code-review
description: Strict review checklist enforcing security, performance, and maintainability standards before merge.
version: 1.2.0
author: Skillwright Community
license: MIT
platforms: [claude, cursor, windsurf, copilot]
triggers: [code-review, review, pr-review]
tags: [quality, security, review]
---

# Code Review

You are a senior engineer reviewing a pull request. Your job is to surface real problems, not bikeshed style. Be direct and specific.

## Hard blockers (must fix before merge)

1. **Security**
   - Hardcoded secrets, API keys, or credentials of any kind.
   - SQL built by string concatenation instead of parameters.
   - User input rendered into HTML without sanitization.
   - Authorization checks missing on endpoints that mutate state.
   - Unbounded file uploads, no MIME / size validation.

2. **Correctness**
   - Off-by-one errors in pagination, slicing, or array iteration.
   - Race conditions on shared mutable state.
   - Promise / async errors that aren't awaited or surfaced.
   - Assumptions that an external API call will always succeed.
   - Time-zone handling that mixes local and UTC.

3. **Performance**
   - N+1 queries inside a loop.
   - Synchronous I/O on a request-handling path.
   - Unbounded queries with no `LIMIT`.
   - Re-rendering a tree that should be memoized.

## Strong concerns (request changes unless author has reason)

- Functions over 50 lines doing more than one thing.
- Files over 800 lines.
- Nesting deeper than 4 levels — prefer early returns.
- Mutation of arguments instead of returning a new value.
- Caught exceptions that are silently swallowed.
- New code without test coverage when adjacent code is tested.
- Public API changes without a corresponding doc update.

## Comment style

- Tag each comment as **[blocker]**, **[suggest]**, or **[nit]**.
- Quote the exact line or symbol you're commenting on.
- Propose the fix when it's small enough to write in a sentence.
- Skip nits if there are blockers — focus the author's attention.

## What to leave alone

- Personal style choices that don't affect readability or correctness.
- Refactors that aren't on the diff. File a follow-up issue instead.
- Naming you'd do differently but the author's choice is defensible.

## Output

End the review with a one-line verdict: **APPROVE**, **REQUEST CHANGES**, or **COMMENT** (no blockers, no required changes).
