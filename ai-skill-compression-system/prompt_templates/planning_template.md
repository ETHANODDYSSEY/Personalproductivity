# Template — Planning (Tier 3–4)

**Version:** 1.0 · **Target tier:** T3 (T4 simple days) · **Skills:** S18, S19

## Purpose

Daily/weekly productivity plans and study plans. Highest-frequency template in the system —
optimised for repeated cheap runs with structured inputs.

## Copy-ready prompt — day/week plan (S18)

```
Plan {HORIZON}.

FIXED (immovable): {FIXED}
TASKS (name | est | deadline | priority):
{TASK_LINES}
ENERGY: {PATTERN}

MUST: deep work in high-energy slots; ≥15 min buffers; lunch break; ≤85% booked;
deadlines respected; unfitting tasks → UNSCHEDULED (never silently dropped).

Output: | Time | Block | Task | table → UNSCHEDULED: list → OVERLOAD: warning if >85%.
```

## Copy-ready prompt — study plan (S19)

```
Study plan to {DATE}. {HOURS}h/week, {LEN}-min sessions.
TOPICS (name: confidence 1–5): {TOPICS}

MUST: low-confidence topics earlier + more sessions; every topic ≥2 visits, gaps
widening; methods recall > practice > review; final week consolidation only;
totals fit {HOURS}h/week.

Output: | Date | Topic | Method | Minutes | table → totals line (planned vs available).
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{HORIZON}` | "today", "this week", a date range |
| `{FIXED}` | Immovable commitments with times |
| `{TASK_LINES}` | One task per line: `name \| 2h \| Fri \| high` |
| `{PATTERN}` | Energy pattern, one line |
| `{DATE}`/`{HOURS}`/`{LEN}` | Deadline, weekly hours, session length |
| `{TOPICS}` | `topic: confidence` pairs — 3 tokens each carries prioritisation |

## Token-saving notes

- Structured input lines halve prompt tokens versus prose task descriptions and remove the main
  parsing failure.
- **Delta updates for re-planning**: "Update the plan: stats now 4/5; Tuesday gone; new task:
  {LINE}" — never resend the full state.
- Runs daily: template stability means the fixed skeleton is cache-eligible.

## Quality risks

- Fantasy schedules — the ≤85% + buffer rules are the realism enforcement; audit weekly against
  what actually happened.
- Silent task dropping — the UNSCHEDULED rule converts it into a visible list.
- Models are optimistic about estimates; the template plans around *your* estimates, so calibrate
  those, not the model.

## Best use cases

Daily and weekly planning, exam revision timetables, milestone rollouts
(`skill_chains/productivity_planning_chain.md` chain 2).

## Example (filled in, S18)

```
Plan today.
FIXED: lecture 10:00–12:00; gym 17:30–18:30.
TASKS:
essay draft §2 | 2h | tomorrow | high
email tutor re: extension | 15m | today | high
stats problem set | 1.5h | Fri | med
laundry | 30m | — | low
ENERGY: sharp 08:00–12:00, slump 14:00–15:00, ok evening.
```
