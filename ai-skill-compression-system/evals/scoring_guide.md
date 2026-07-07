# Scoring Guide

How to score benchmark runs consistently. Rubric definitions: `QUALITY_RUBRIC.md`. Method
context: `EVALUATION_HARNESS.md`.

## Who scores

| Situation | Scorer |
|---|---|
| Routine benchmark runs | T2 with `automation/evaluator_prompt.md` |
| 1 in 5 of those runs | T1 or human re-score (inflation control) |
| Hard-fail candidates (suspected fabrication) | Always human-confirmed before logging |
| Programmatically checkable tasks (B05 format) | Script first, model only for residual criteria |

## Scoring procedure

1. Score the **reference first**, then the candidate, in separate calls (prevents anchoring the
   candidate's score to the reference's wording).
2. Use the task's criteria subset from `evals/benchmark_tasks.md` — plus the four core criteria,
   always.
3. Every score ≥4 needs a quote from the output in its justification; no quote → cap at 3.
4. Record token counts (prompt + output) from the producing call, not the scoring call.
5. Enter the row in `comparison_table_template.md` format immediately — unrecorded runs don't
   exist.

## Consistency rules

- Same scorer model + same evaluator prompt version for every row in one comparison batch. If
  the scorer changes, note it in the batch header; do not mix scorers silently.
- Scores are integers 1–5 per criterion; the average is one decimal place.
- When torn between two scores, take the lower (systematic mild deflation beats noisy inflation).
- Do not rescore an output because the number "feels wrong" — rescoring on vibes is how metrics
  die. Spot-check batches, not single rows you dislike.

## Calibration anchors (use these to steady the 3/4 boundary)

- **3 = you would use it after edits.** Ten minutes of your editing rescues it.
- **4 = you would use it as-is** for the real purpose, perhaps with one trivial touch.
- **5 = you would not be embarrassed if a demanding reader saw it unedited.**
- A format violation that a script would reject is a 2 on criterion 7 at best, regardless of
  content quality.

## Interpreting results

| Signal | Reading |
|---|---|
| Candidate average within 0.5 of reference | Cheap pipeline is effectively matching on this task class |
| Gap 0.5–1.0 | Acceptable if UOR ≥80% and QPT ≫ reference |
| Gap >1.0 | Template redesign or tier escalation — do not tweak |
| Candidate beats reference | Verify before celebrating: usually scorer noise or a stale reference |
| High variance across runs of same task | Template underconstrains; tighten format before comparing tiers |

## Metrics recap

- **QPT** = average rubric score ÷ total tokens (prompt + output) × 1,000.
- **UOR** = outputs with average ≥4 and all core ≥3 ÷ total outputs.
- **Hard-failure rate** = fabrication/safety/format-invalid ÷ total. Target 0; any hard failure
  blocks de-escalation (MODEL_ROUTING_MATRIX.md).
