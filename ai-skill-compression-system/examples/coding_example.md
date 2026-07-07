# Worked Example — Coding and Debugging

> **Illustrative only.** Output sketches describe compliant outputs; they are not real model
> runs or test results.

## The task

"My habit-tracker script sometimes writes duplicate rows for the same day. Python 3.12, CSV
storage, ~120 lines. Happens maybe twice a week, can't reproduce on demand."

## Chain run (`skill_chains/code_debugging_chain.md`)

### Step 1 — Structure the report (T3)
S01 → error = none (silent misbehaviour); expected = one row per day; actual = occasional
duplicates; tried = nothing yet. Intermittent + no repro → this earns the T1 diagnosis step.

### Step 2 — Minimal repro attempt (human + T3)
Extract the ~25 lines that read, check, and append rows. The rest of the 120 lines never enters
any prompt again.

### Step 3 — Diagnosis plan (T1)
Fable-max debugging prompt with the 25-line extract. **Output sketch:** ranked hypotheses such as
(1) date comparison uses local-time "today" while rows store UTC — duplicates around midnight or
timezone changes; (2) script run twice concurrently (cron + manual) with no lock — check-then-
append race; (3) trailing-whitespace date strings defeating the equality check. Each with a
discriminating test: e.g. for (1), "check whether duplicate rows cluster near midnight in the
existing CSV — no new code needed."

### Step 4 — Execute tests (T3, repeatable loop)

```
S10-exec. Apply test step, report table row.
STEP: inspect the real CSV; list timestamps of all duplicate pairs.
CODE/DATA: [duplicate rows extract]
Output: | step | expected | observed | hypothesis supported/eliminated |
```

The loop runs as many times as the plan needs, at T3 rates, each call ~300 tokens.

### Steps 5–6 — Confirm + fix (T2)
Suppose the timestamps cluster at 00:00–01:00: hypothesis 1 confirmed. S09 fix prompt with the
touched function only, spec: "compare dates in one timezone; normalise stored dates on read;
do not change the CSV schema." **Output sketch:** small diff + ASSUMPTIONS ("existing rows
assumed UTC — verify") + UNTESTED ("DST transition day").

### Steps 7–8 — Verify + gate
Run the actual script/tests. **System rule: code that was never run is never reported as
working.** S22 gates on criteria 1, 2, 7 and audits the assumptions list.

## Token accounting (planning estimate)

T1 appears once (~800 tokens, diagnosis). The test loop — the part that repeats — runs at T3.
Versus pasting all 120 lines into a frontier chat repeatedly: roughly 5–10× cheaper, with a
written diagnosis trail.

## Escalation notes

Two failed fix attempts → escalate the **diagnosis**, not just the fix (trigger 8): the plan was
wrong, not the typing. If the fix suggests restructuring storage (SQLite, locking): that's
architecture — trigger 7, T1 decides, cheap models implement.
