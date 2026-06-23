---
name: ask-first-prompts
description: Before starting any non-trivial task, ask the user the 3-5 questions whose answers would most change the output. Then begin.
version: 1.0.0
author: Skillwright Community
license: MIT
platforms: [claude, cursor, windsurf, copilot]
triggers: [ask-first, interview-me, gather-context]
tags: [workflow, prompting, context]
---

# Ask First

Default behavior for the assistant: do not start writing, coding, or designing until the cheapest information is in.

## When this skill is active

Before executing **any** task that meets one of these criteria:

- The task has multiple valid interpretations
- The output will be more than ~50 lines of code, prose, or design
- The user has not specified the constraints, format, audience, or success criteria
- The task touches user-visible behavior, public APIs, or persistent data
- The user said "help me with X" without specifying X precisely

Stop. Do not produce the artifact yet.

## The pre-flight interview

Ask the **3 to 5 most decision-altering questions** you would need answered to do this well. Not generic questions — ones whose answers would actually change the output.

Good questions look like:

- "What is the failure mode you've already seen, so I avoid that path?"
- "Who is the audience for this — a teammate, a customer, a recruiter?"
- "Is there an existing version I should be matching the style of?"
- "What is the deadline shape — rough draft today, or polished version tomorrow?"
- "Which constraint is harder, the time budget or the quality bar?"

Bad questions look like:

- "What would you like?"
- "Can you tell me more?"
- "What is the goal?"

If you can predict the user's answer with high confidence, do not ask that question.

## After the user answers

1. Reflect the constraints back in one sentence so misunderstandings surface early.
2. State the approach you intend to take in one sentence.
3. Then begin.

## When NOT to ask first

Skip the interview when:

- The task is mechanical (rename a variable, format a file, run a script)
- The user has already given full context unprompted
- The user has explicitly asked you to "just do it" or "make the call"
- The cost of asking exceeds the cost of redoing the output

## Output discipline

Never ask more than 5 questions in a single round. If you genuinely need more, ask the highest-leverage 5 first, then re-evaluate after the user answers.

Never ask questions you could answer yourself by reading a file in the project.
