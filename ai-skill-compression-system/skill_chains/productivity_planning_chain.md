# Chain — Productivity Planning (Daily + Long-Term Project)

This file contains two chains: **daily/weekly planning** and **long-term project planning**.

---

## Chain 1 — Daily/Weekly Productivity Planning

**Use case:** Turn a task list + calendar into a realistic time-blocked plan. Runs daily/weekly —
the highest-frequency chain in the system, so it must be cheap.
**Final output format:** Time-block table + unscheduled list + overload warning if triggered.

### Step sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Collect inputs in structured form | human | — | `name \| estimate \| deadline \| priority` lines |
| 2 | Build the plan | S18 | T3 (T4 for simple days) | Fixed table output; no philosophy |
| 3 | Spot gate | S22 | T3, sampled | Check: buffers present, nothing dropped, ≤85% booked |

### T1 steps and why
**None.** Routine planning is deliberately frontier-free. Escalate only when priorities conflict
(trigger 9) — that becomes a decision-making chain run first.

### Cheap steps and the compounding saving
The whole chain is cheap and repeatable. Savings compound daily: a stable S18 template +
structured input lines ≈ 300 prompt tokens/day at T3/T4 rates, versus an unstructured frontier
conversation costing 10–30× that.

### Quality checkpoints
Weekly: did plans survive contact with reality? Chronic overruns → adjust estimate guidance in
the template, not the model tier.

---

## Chain 2 — Long-Term Project Planning

**Use case:** Plan a multi-week/month project, then maintain it weekly.
**Final output format:** Milestone table (done-when, estimates, dependencies, risks) + weekly
rollout plans.

### Step sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Structure the goal | S01 | T3 | Schema output |
| 2 | **Milestone breakdown** | S18 (long-term variant) | **T1/T2** | Milestone table only; done-when criteria |
| 3 | Risk pass | S23 | T2–T3 | ≤8 risks, table |
| 4 | Weekly rollout of current milestone | S18 | T3 (repeatable) | Milestones as tasks; only the active milestone in context |
| 5 | Weekly review + milestone update | S18 + human | T3 | Send deltas only ("done: X; slipped: Y") |
| 6 | Spot gate | S22 | T3 | Realism checks as chain 1 |

### T1 steps and why
Step 2 — decomposition with dependencies and estimates is judgement work; a bad milestone
structure invalidates every weekly plan after it (same logic as coding architecture, trigger 7's
planning cousin).

### Cheap steps
Steps 4–5 repeat weekly for the project's life — this is where the T1 planning investment pays
back. **Delta updates** (step 5) are the token trick: never resend the whole project state, only
what changed.

### Quality checkpoints
- After step 2: human sanity-check of estimates (models are systematically optimistic).
- Monthly: milestone table vs reality; >30% slippage → re-plan at T1/T2 rather than patching.
