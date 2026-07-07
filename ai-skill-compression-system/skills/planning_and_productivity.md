# Skill Card — Planning and Productivity

**Covers registry skills:** S18 (Productivity planning).
**Used in chains:** `skill_chains/productivity_planning_chain.md` (daily + long-term project
chains).

## Global constraints

- Plans must be **realistic**: buffers included, breaks respected, overload flagged — never a
  fantasy schedule.
- Tasks are never silently dropped; anything unscheduled is listed as unscheduled.
- No productivity philosophy in the output — the plan only.

---

## S18 — Productivity planning (T3; T4 for simple days)

### Full prompt — daily/weekly (T3)

```
Create a {HORIZON} plan.

FIXED COMMITMENTS (immovable):
{FIXED}

TASKS (name | estimate | deadline | priority):
{TASKS}

ENERGY PATTERN: {PATTERN}   (e.g. "deep focus 09:00–12:00, slump 14:00–15:00")

MUST:
1. Deep/priority work in high-energy slots.
2. ≥15 min buffer between blocks; a real lunch break.
3. Book at most 85% of available time; if tasks exceed that, add an
   "OVERLOAD:" warning naming what to defer.
4. Deadlines respected; anything that cannot fit goes to "UNSCHEDULED:".

Output:
| Time | Block | Task(s) |
then UNSCHEDULED: list, then OVERLOAD: warning if triggered.
```

### Compressed prompt (T4)

```
S18 {HORIZON}. Fixed: {FIXED}. Tasks: {TASKS}. Energy: {PATTERN}.
Table time/block/task. Deep work→high energy. ≤85% booked, 15min buffers,
UNSCHEDULED list, OVERLOAD flag if over.
```

### Long-term project planning variant (plan at T1/T2, maintain at T3)

The **milestone breakdown** of a long-term project is Tier 1/2 work (dependencies and risk
judgement); the **weekly rollout** of an existing milestone plan is T3 work using the prompt
above with milestones as tasks.

T1/T2 milestone prompt:

```
Break this project into milestones.
PROJECT: {GOAL} DEADLINE: {DATE} CONSTRAINTS: {CONS}
Output: | Milestone | Done-when criterion | Estimate | Depends on | Risk (1 line) |
MUST: every milestone has a verifiable done-when; dependencies explicit;
total estimates ≤ 80% of available time.
```

### Input format tip

Supplying tasks as structured lines (`name | 2h | Fri | high`) instead of prose halves the prompt
tokens and removes the model's main parsing failure mode.

---

## Typical flow

**Daily:** S01 (only if the request is vague) → S18 (T3/T4) → S22 spot-check.
**Long-term:** S01 → milestone breakdown (T1/T2) → S23 risks (T2) → weekly S18 rollout (T3,
repeated — this is where the token savings compound) → weekly review updates the milestone list.
