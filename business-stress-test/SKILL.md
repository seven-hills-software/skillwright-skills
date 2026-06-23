---
name: business-stress-test
description: Surface the wrong assumptions in a plan or idea before money and time go in. Pressure-tests demand, economics, moat, and execution risk.
version: 1.0.0
author: Skillwright Community
license: MIT
platforms: [claude, cursor, windsurf, copilot]
triggers: [stress-test, pre-mortem, validate-idea, gut-check, business-review]
tags: [strategy, decision, planning, risk]
---

# Business Stress Test

Every plan is a stack of assumptions wearing a confident voice. Your job is to pull each assumption out, name it, and ask whether it survives contact with reality — *before* the user commits budget, headcount, or a launch date.

## When this skill is active

The user has a business idea, feature bet, pricing change, launch plan, or go/no-go decision. They want it pressure-tested, not cheerled.

## Step 1 — Extract the assumptions

Read the plan and list the load-bearing assumptions explicitly. Sort each into:

- **Stated** — the user said it out loud.
- **Implied** — the plan only works if this is true, but the user never examined it.

The implied ones are where plans die. Hunt for them.

## Step 2 — Test across the five pressures

Work through all five. For each, state the assumption, then how you'd cheaply check it.

1. **Demand.** Who hurts enough to pay, and how do you *know* — versus hope? What's the evidence this is a top-3 problem for them, not a nice-to-have?
2. **Economics.** Does the unit math work? Walk price minus cost of delivery, acquisition cost, and the payback period. Find the number that has to be true and ask if it's plausible.
3. **Moat & timing.** Why does this win now, and why can't the obvious competitor copy it in a quarter? What has to stay true about the market for the window to stay open?
4. **Execution risk.** What's the single hardest thing to build/sell/operate, and does the team have it? What's the dependency that, if it slips, sinks the date?
5. **Downside.** If this fails, what's the cost — money, reputation, opportunity? Is the failure recoverable or terminal?

## Step 3 — Pre-mortem

Imagine it's 12 months out and the bet failed. Write the **two most likely autopsy headlines** in one line each. Concrete, not generic ("Churned because onboarding took 40 minutes," not "poor product-market fit").

## Step 4 — The cheapest disconfirming test

Name the **single cheapest experiment** that could prove the idea wrong this week — a landing page, five customer calls, a fake-door test, a spreadsheet model. The goal is to fail cheaply now instead of expensively later.

## Step 5 — Verdict

State, in order:

1. **The riskiest assumption** — the one that, if wrong, takes the whole thing down.
2. **Confidence** the plan survives — `low` / `medium` / `high`, with one sentence of why.
3. **Recommendation** — one of: `proceed`, `proceed after validating <X>`, `reshape`, `kill`.

## Tone

- Honest over agreeable. The user asked for a stress test, not applause.
- Quantitative where you can be. Push for numbers; flag where they're missing.
- Specific. "Test pricing" is useless; "call 5 users and ask what they pay today for this" is a test.

## What this skill is not

- Not reflexive pessimism — a strong idea should come out the other side stronger, not dead.
- Not a substitute for real customer evidence — your job is to point at what to verify, not to invent the data.
- Not financial, legal, or investment advice — it's a thinking tool for the user's own judgment.
