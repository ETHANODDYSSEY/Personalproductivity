# Chain — Coding and Debugging

**Use case:** Diagnose and fix a bug, or implement a spec'd change, with cheap models doing the
mechanical cycles.
**Final output format:** Working code + assumptions list + test evidence + (bugs) confirmed
root cause.

## Debugging sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Structure the report | S01 | T3 | Error/expected/actual/tried schema |
| 2 | Reduce to minimal repro | human + S09 | T3 | The repro IS the compression |
| 3 | **Diagnosis plan** | S10 | **T1** | ≤4 ranked hypotheses + discriminating tests |
| 4 | Execute test steps | S10-exec | T3 | Fixed result-row format (repeatable loop) |
| 5 | Confirm root cause | S10 | T2 | Only the surviving hypothesis + evidence |
| 6 | Implement fix | S09 | T2–T3 | Touched interfaces only, not whole files |
| 7 | Verify (run tests) | tooling + S10-exec | T3 | Report table, not prose |
| 8 | Quality gate | S22 | T2 | Criteria 1, 2, 7 + assumptions audit |

## Feature/change sequence

| # | Step | Skill | Tier |
|---|---|---|---|
| 1 | Spec the change | S01 | T3 |
| 2 | **Change plan** (files, order, risks — 5 lines) | S10/S09 planning | **T1** if architectural (trigger 7), else T2 |
| 3 | Implement per file | S09 | T2–T3 (repeatable) |
| 4 | Verify + gate | tooling, S22 | T3/T2 |

## Fable 5 (T1) steps and why

- **Diagnosis (step 3)** — hypothesis generation across a system is exactly where frontier
  reasoning outperforms; cheap models anchor on the first plausible cause.
- **Architecture decisions** — new components, data models, API shape (escalation trigger 7).
  Never delegate these downward; a wrong architecture makes every cheap downstream step waste.

## Delegated cheap steps

Steps 4, 6, 7 — the edit-test-report loop. This loop runs many times per bug; it is the chain's
compounding saving. T1 writes the loop's instructions once; T3 executes them repeatedly.

## Quality control checkpoints

- After step 3: do the tests actually discriminate between hypotheses? (30-second human check.)
- After step 6: assumptions list reviewed — an empty assumptions list from a cheap model is
  itself a warning sign.
- Step 8: hard fail on invented APIs (criterion 9); two failed fix attempts at T3 → escalate the
  *diagnosis*, not just the fix (trigger 8).

## Token notes

- Trim stack traces to your frames + first library frame.
- Never paste the whole codebase; the minimal repro plus touched interfaces is the context.
- Test results travel as table rows, not logs.
