# Worked Example — Productivity Planning

> **Illustrative only.** Output sketches describe compliant outputs; they are not real model
> runs.

## The task

Daily planning, every morning — the highest-frequency, lowest-glamour use case, and the one
where token savings compound hardest.

## The daily run (chain 1 of `skill_chains/productivity_planning_chain.md`)

No intake, no routing — the task is pre-routed once and the template is stable. One T3/T4 call:

```
Plan today.
FIXED: lecture 10:00–12:00; dentist 15:30–16:15.
TASKS:
essay §3 | 2h | tomorrow | high
reply to placement email | 15m | today | high
stats revision | 1h | Fri | med
tidy desk | 20m | — | low
ENERGY: sharp 08:00–12:00, slump 14:00–15:00.
```

**Output sketch:** time-block table putting essay §3 at 08:00–10:00 (high energy, high
priority), the email straight after lunch (slump-proof), stats after the dentist, buffers
between blocks, `UNSCHEDULED: tidy desk` rather than a fantasy 100% day, no overload warning
(booked ~70%).

## The economics

| Approach | Per day (rough) | Per month |
|---|---|---|
| Chatty frontier conversation ("help me plan my day…" + back-and-forth) | 3,000–8,000 T1-rate tokens | ~100–240k |
| This template at T3/T4 | ~450 tokens | ~13k |

Planning-token estimates, not a benchmark claim — but the shape is the point: a 10–20× reduction
on a task that recurs daily, with *more* consistent output because the format never varies.

## The weekly variant

Same template, `{HORIZON}` = "this week", task list longer, and **delta re-planning** midweek:

```
Update the plan: essay §3 done; dentist moved to Thu 09:00; new task:
book train | 10m | Wed | high.
```

Never resend the full week's state — deltas keep midweek calls under ~100 tokens.

## Quality control

S22 runs sampled (1-in-5 plans), checking three things mechanically: buffers present, nothing
silently dropped, ≤85% booked. The real check is weekly and human: did plans survive contact
with reality? Chronic overruns mean *your estimates* need calibrating — adjust the estimates in
your task lines; don't escalate the model, and don't let the model start "correcting" your
estimates for you (that's invention).

## When this escalates

The morning the task list contains a genuine conflict — two high-priority tasks that cannot both
meet their deadlines — S18's overload warning fires, and the *decision* about what slips is
trigger-9/2 territory: a quick S08 pass or simply your call. The planner plans; it doesn't get to
decide what matters.
