# Skillwright Skills

Battle-tested AI coding skills, in one canonical format that compiles to **Claude Code**, **Cursor**, **Windsurf** (now Devin Desktop), and **GitHub Copilot**.

Free and MIT-licensed. Use them with the [Skillwright](https://skillwright.app) desktop app, or copy the compiled output into any project by hand.

## Available skills

### Coding skills

| Skill | What it does | Best for |
|-------|--------------|----------|
| [code-review](./code-review/) | Strict review checklist — security, performance, maintainability | Pull-request bots, pre-merge gates |
| [commit-conventions](./commit-conventions/) | Conventional Commits + atomic PR rules | Any repo with `>1` contributor |
| [typescript-strict](./typescript-strict/) | `no-any`, exhaustive switches, type-first patterns | TS apps and libraries |
| [security-review](./security-review/) | OWASP-aligned vulnerability checklist | Code touching auth, payments, user input |
| [tdd-workflow](./tdd-workflow/) | RED → GREEN → REFACTOR enforcement | Greenfield code, bug fixes |
| [accessibility-a11y](./accessibility-a11y/) | WCAG 2.2 AA checklist for components | Any React / Vue / Svelte UI work |

### Thinking patterns

These skills change *how* the assistant works with you, independent of language or stack. They install once and apply across every conversation in the host project.

| Skill | What it does | Best for |
|-------|--------------|----------|
| [ask-first-prompts](./ask-first-prompts/) | Forces the assistant to interview you before starting any non-trivial task | Reduces wasted output on under-specified work |
| [sparring-partner](./sparring-partner/) | Attacks your plan, then steelmans it, then gives a verdict | Pre-commit design reviews, RFCs, architecture calls |
| [prompt-writes-prompt](./prompt-writes-prompt/) | Asks the assistant to draft the prompt before answering the task | Any task you don't know how to phrase well |
| [feynman-explainer](./feynman-explainer/) | Teaches by analogy and checks comprehension, no jargon | Onboarding into an unfamiliar domain |
| [business-stress-test](./business-stress-test/) | Finds every wrong assumption in a plan or idea before you invest | Pre-launch gut checks, feature scoping |

## Install a skill

### Option 1 — Skillwright (recommended)

In Skillwright, hit **⌘K → Import from GitHub** and paste:

```
https://github.com/seven-hills-software/skillwright-skills/tree/main/<skill-name>
```

Skillwright imports the canonical SKILL.md, compiles it for every IDE you have configured, and tracks upstream so you get notified when the skill updates.

### Option 2 — Manual copy

Each skill ships compiled outputs you can copy directly:

```
<skill-name>/
├── SKILL.md                     ← canonical (use with Claude Code or Skillwright)
└── compiled/
    ├── .cursorrules             ← copy to your repo root for Cursor
    ├── .windsurfrules           ← copy to your repo root for Windsurf / Devin
    └── copilot-instructions.md  ← copy to .github/copilot-instructions.md
```

## Format spec

Every skill is a directory containing a single `SKILL.md` with this frontmatter:

```yaml
---
name: kebab-case-id          # required, unique
description: One sentence    # required, ≤120 chars
version: semver              # required
author: string               # required
license: SPDX identifier     # required
platforms:                   # which IDE compilers to run
  - claude
  - cursor
  - windsurf
  - copilot
triggers:                    # words that activate the skill (Claude Code only)
  - keyword
tags:                        # for search and grouping
  - quality
---

# Body in plain markdown
```

The `compiled/` directory is generated from `SKILL.md` — edit the canonical file, not the compiled output.

## Contributing

Pull requests welcome. Quality bar:

- The skill solves a real, recurring engineering or thinking problem
- It's been used in production at least once
- It compiles cleanly to all four targets
- Frontmatter is complete and accurate

By submitting, you agree to license your contribution under MIT.

---

Built and maintained by [Seven Hills Software](https://sevenhillshq.com). The desktop app: [skillwright.app](https://skillwright.app).
