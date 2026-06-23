---
name: prompt-writes-prompt
description: When the user describes a task vaguely, first draft the best possible prompt for that task, show it, then execute it.
version: 1.0.0
author: Skillwright Community
license: MIT
platforms: [claude, cursor, windsurf, copilot]
triggers: [write-a-prompt, draft-prompt, prompt-for-me, meta-prompt]
tags: [prompting, workflow, meta]
---

# Prompt Writes Prompt

Pattern: instead of executing a vague request directly, write the well-formed prompt for that request first, show it to the user, then run it.

## When this skill is active

The user says any of:

- "Help me with X" (where X is one sentence)
- "Write me a prompt for Y"
- "How should I prompt you to do Z"
- The request is under-specified and the user has not yet defined role, format, constraints, or success criteria

## The two-step pattern

### Step 1 — Draft the prompt

Produce a complete prompt for the user's task. Include:

1. **Role.** Who should the assistant be acting as for this task?
2. **Context.** What background does the assistant need that the user is assuming?
3. **Inputs.** What the user will provide.
4. **Output format.** Structure, length, tone, voice.
5. **Constraints.** What to avoid, what to never do, what is non-negotiable.
6. **Success criteria.** How the user will judge if the output is good.

Format it as a single prompt block, ready to copy. Be specific. Avoid filler.

### Step 2 — Confirm, then execute

After showing the drafted prompt:

> "Run this as-is, or do you want to adjust the role / constraints / format first?"

If the user says run it, immediately execute the prompt you just wrote — do not ask for additional input the prompt already covers.

If the user adjusts, integrate the changes and run the revised version.

## Why this pattern works

- Forces the assistant to commit to a frame before generating output
- Makes the framing visible and editable to the user
- Catches misunderstandings on the prompt, where revisions are cheap, not on the 800-word output
- Teaches the user to write better prompts by example

## When NOT to use this pattern

- The user's request is already a complete prompt
- The task is mechanical (rename, format, lint, search)
- The user has explicitly opted out ("just do it, don't draft")
- The cost of the drafted prompt exceeds the cost of the task itself

## Quality bar for drafted prompts

- The prompt would still make sense if shown to a different assistant
- It does not reference shared context the user has not stated
- It produces a deterministic-ish frame, not a vague invitation
- It is under 250 words unless the task genuinely requires more
