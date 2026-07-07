# Automation — Output Evaluator + Failure-Mode Analyser

Two copy-ready prompts. Evaluator (S22) runs at **T2** (T3 with 1-in-5 T1/T2 spot-checks);
analyser at **T2**.

---

## 1. Output Evaluator (S22)

The quality gate. Full variant with usage guidance in
`prompt_templates/answer_quality_check_template.md`; this is the compact automation version.
Output validates against `schemas/output_quality_schema.json`.

```
Score OUTPUT vs TASK SPEC. Criteria (1-5, one-line justification quoting the output):
{CRITERIA_SUBSET}  — always include task_completion, accuracy, format_compliance,
safety_integrity.

Fabrication check: every figure/name/claim in OUTPUT must appear in SOURCE.
Unsupported → accuracy ≤2, note it. safety_integrity=1 for outright fabrication.

Verdict, mechanically:
any core <3 → "escalate" | safety_integrity=1 → "escalate"+"hard_fail":true |
all core ≥3 and average ≥4 → "pass" | else → "repair" + failure_class from:
format_violation|padding|content_invention|constraint_drop|meaning_drift|
generic_output|shallow_coverage

Output JSON only:
{"scores":{},"average":0.0,"verdict":"","failure_class":"","hard_fail":false,"reason":""}

TASK SPEC: {SPEC}
SOURCE: {SOURCE}
OUTPUT: {OUTPUT}
```

**Token control:** score only the relevant criteria subset; one-line justifications; never omit
SOURCE when accuracy or evidence_handling is scored (the fabrication check is the point).
**Anti-inflation:** justifications must quote the output; unquoted scores ≥4 are invalid —
rescore with the `grade_inflation` repair (QUALITY_RUBRIC.md).

---

## 2. Failure-Mode Analyser

Reads a batch of failure-log rows and finds the pattern worth fixing. Feeds the weekly workflow
(`EVALUATION_HARNESS.md`).

```
Analyse these failure-log rows. Output JSON only:
{"top_failure_class":"","count_by_class":{},"pattern":"≤25 words — what the failing
prompts/tasks have in common","single_fix_hypothesis":"≤25 words — ONE template change
likely to reduce the top class","affected_templates":[],"benchmark_tasks_to_rerun":[]}

RULES:
1. Rank by frequency, not severity (hard fails are handled at occurrence time).
2. The fix hypothesis must be one concrete change ("add verbatim-numbers rule to S26
   template"), not advice ("improve prompts").
3. If rows show two unrelated patterns, pick the more frequent; note the other in
   "pattern" after a semicolon.

FAILURE ROWS (from evals/failure_mode_log.md):
{ROWS}
```

**Token control:** feed log rows, not full outputs — the log format
(`evals/failure_mode_log.md`) captures the offending excerpt only. Batch weekly (10–30 rows per
call), not per-failure.
