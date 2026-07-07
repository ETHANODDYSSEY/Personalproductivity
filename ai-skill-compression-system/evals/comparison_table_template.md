# Comparison Table Template

One table per benchmark batch. Copy the block below into a dated file or section
(`runs/2026-07-14.md` style) and fill it from real runs only — **never enter estimated or
imagined results as data**.

## Batch header (fill every field)

```
Batch date:          YYYY-MM-DD
Scorer:              model + evaluator prompt version (e.g. "T2-modelname, evaluator v1.0")
Spot-check:          which rows re-scored by T1/human
Template versions:   e.g. "S17 v1.2, S18 v1.0"
Condition:           first-output-only | with-repair
```

## Results table

| Task | Model (tier) | Template ver | Prompt tok | Output tok | Total tok | Avg score | Core min | QPT (score÷tok×1000) | Verdict | Ref score | Ref total tok | Ref QPT | Gap (ref−cand) |
|------|--------------|--------------|-----------:|-----------:|----------:|----------:|---------:|----------------------:|---------|----------:|--------------:|--------:|---------------:|
| B01  |              |              |            |            |           |           |          |                        |         |           |               |         |                |
| B02  |              |              |            |            |           |           |          |                        |         |           |               |         |                |

*(add rows per task × model; 5 runs per task minimum — one row per run, or one row per task with
score = mean and a note of the range)*

## Batch summary (compute after filling)

```
UOR (this batch):            usable (avg ≥4, core ≥3) ÷ total runs = __ %
Hard-failure rate:           __ / __   (must be 0 for any promotion decision)
Mean quality gap vs ref:     __        (target ≤1.0)
Mean QPT ratio (cand÷ref):   __        (target ≥2.0)
Tokens per usable output:    total batch tokens ÷ usable outputs = __
```

## Decision line

One line, mechanical: `PROMOTE / HOLD / DEMOTE / REDESIGN — because <which threshold>`.

## Notes

- Reference (Ref) columns come from the stored T1 reference run for each task — reuse them
  across batches until the task or reference changes.
- Token counts from the API's usage fields where available; tokeniser estimates otherwise —
  note which.
- QPT comparisons are only valid within the same task; never average QPT across task classes
  (`EVALUATION_HARNESS.md`).
