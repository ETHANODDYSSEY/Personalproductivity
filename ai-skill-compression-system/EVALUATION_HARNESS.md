# Evaluation Harness

A lightweight benchmark system for testing whether cheap-model pipelines are actually improving.
Everything here produces **measurable results**; no vibes.

Components: this file (method) · `evals/benchmark_tasks.md` (tasks) · `evals/scoring_guide.md`
(how to score) · `evals/cheap_model_test_set.md` (per-tier test sets) ·
`evals/comparison_table_template.md` (results format) · `evals/failure_mode_log.md` (failure log).

## Core metrics

**Quality per token (QPT)**
> QPT = average rubric score ÷ estimated total tokens used (prompt + output), × 1,000 for
> readability.

Example: score 4.2, 1,400 tokens total → QPT = 3.0 per 1k tokens. A frontier run scoring 4.8 on
6,000 tokens → QPT = 0.8. The cheap pipeline wins on QPT even though it loses on raw quality —
that trade-off is acceptable **only when the usable-output threshold is also met**.

**Usable output rate (UOR)**
> UOR = number of outputs scoring ≥ 4 average (with all core criteria ≥ 3) ÷ total outputs tested.

Targets: UOR ≥ 80% before a task class may run at its cheap tier unsupervised; UOR < 50% means
the template is broken — redesign, don't tweak.

**Hard-failure rate**: fabrication, safety, or format-invalid outputs ÷ total. Target: 0. Any
hard failure blocks de-escalation regardless of UOR.

## Benchmark method

### 1. Build references (once per task)
For each benchmark task, produce a **Tier 1 reference output** (Fable-5-style, max effort). Store
it alongside the task. References are re-made only when the task changes. Do not fabricate
references — they must come from an actual frontier run or careful human authorship, and be
labelled with which.

### 2. Run candidates
Run the cheap model with the current template on each task. Record: model, template version,
prompt tokens, output tokens, date. No retries — first output is the measured output (retries are
a separate "with-repair" condition, recorded as such).

### 3. Score
Score candidate **and** reference against `QUALITY_RUBRIC.md` (same criteria subset, same scorer).
Scorer: T2 model with the evaluator prompt, spot-checked 1-in-5 by T1 or human. Enter rows in the
comparison table.

### 4. Compare
For each task: candidate score vs reference score (the **quality gap**), candidate QPT vs
reference QPT, pass/fail vs thresholds. A pipeline is "working" when the quality gap ≤ 1.0 on
average, UOR ≥ 80%, and QPT ≥ 2× the reference's.

### 5. Log failures
Every output scoring < 4, and every hard failure, gets a row in `evals/failure_mode_log.md`:
task, failure class (see rubric repair table), the offending excerpt, suspected cause,
prompt fix hypothesis.

## Iteration method

1. Pick the **most frequent** failure class from the log (not the most annoying).
2. Form one hypothesis: which single template change should fix it?
3. Change one thing. Version the template (`v1.3` in the file header).
4. Re-run only the affected benchmark tasks.
5. Keep the change if UOR and QPT don't regress and the failure class shrinks; otherwise revert.
6. Record in `CHANGELOG.md`.

## Regression test method

Before adopting any template/skill change or any tier de-escalation:
- Re-run the task class's full benchmark set (minimum 5 tasks) with the new version.
- Compare against the stored previous run.
- **Block the change** if: UOR drops, any new hard failure appears, or average score drops > 0.3.
- Quarterly: re-run the entire benchmark suite to catch drift (model providers update models
  silently; local models change with quantisation).

## Token-cost tracking

Track per run, in the comparison table: prompt tokens, output tokens, total, and (optionally)
price using your providers' current rates. Estimates from the tokeniser are fine; consistency
matters more than precision. Trend to watch weekly: **total tokens per usable output** =
total tokens spent on a task class ÷ number of usable outputs (this correctly punishes retries).

## Weekly improvement workflow (~30 minutes)

| Step | Action | Time |
|---|---|---|
| 1 | Skim the week's failure log; tally failure classes | 5 min |
| 2 | Pick top failure class; write one template fix | 10 min |
| 3 | Re-run affected benchmark tasks (3–5) | 5 min |
| 4 | Score, fill comparison rows, keep/revert | 5 min |
| 5 | Update CHANGELOG; note QPT + UOR trend | 5 min |

## Honest limitations

- Cheap-model scorers are noisy and inflate; spot-checks are not optional.
- 5-task benchmarks detect big regressions, not subtle ones; grow the set over time.
- QPT comparisons across different task classes are meaningless — compare within a class only.
- Nothing in `examples/` counts as a benchmark result; only runs you actually performed do.
