# Template — Answer Quality Check (Tier 2–3)

**Version:** 1.0 · **Target tier:** T2 (T3 with periodic T1 spot-checks) · **Skill:** S22

## Purpose

Score an output against the relevant subset of `QUALITY_RUBRIC.md` and return a mechanical
verdict: pass, repair (with failure class), or escalate. The gate at the end of every chain.

## Copy-ready prompt

```
Score the OUTPUT against the TASK SPEC on these criteria (1–5 each, one-line
justification quoting the output):

CRITERIA: {CRITERIA_SUBSET}
(always include: task_completion, accuracy, format_compliance, safety_integrity)

Then apply mechanically:
- any core criterion (task_completion, accuracy, format_compliance, safety_integrity) <3
  → verdict "escalate"
- safety_integrity = 1 (fabrication/harm) → verdict "escalate", note "hard fail"
- all core ≥3 and average ≥4 → "pass"
- otherwise → "repair" + failure_class from:
  format_violation | padding | content_invention | constraint_drop | meaning_drift |
  generic_output | shallow_coverage

Fabrication check: compare every figure, name, and claim in OUTPUT against SOURCE.
Anything unsupported → accuracy ≤2 and note it.

Output JSON only:
{"scores":{...},"average":0.0,"verdict":"pass|repair|escalate",
 "failure_class":"","reason":"one line"}

TASK SPEC: {SPEC}
SOURCE (material the output was based on): {SOURCE}
OUTPUT: {OUTPUT}
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{CRITERIA_SUBSET}` | Rubric criteria relevant to the task class (see QUALITY_RUBRIC.md) |
| `{SPEC}` | S01 task spec or the original prompt's MUST list |
| `{SOURCE}` | The material supplied to the producing model (for the fabrication check) |
| `{OUTPUT}` | The output being checked |

## Token-saving notes

- Score the relevant subset, not all 14 criteria (~40% output saving).
- One-line justifications quoting the output — minimum viable reasoning
  (`TOKEN_EFFICIENCY_RULES.md` §15), and quotes deter grade inflation.
- JSON verdict is machine-readable for automated repair/escalation routing.

## Quality risks

- Grade inflation by cheap scorers — the quote requirement plus 1-in-5 T1/T2 spot-checks
  (`EVALUATION_HARNESS.md`) are the controls.
- Missing fabrication when SOURCE is omitted to save tokens — never omit SOURCE when criterion
  `accuracy` or `evidence_handling` is scored.

## Best use cases

End of every chain; sampled checks on bulk cheap-tier work (1-in-5); benchmark scoring (S30).

## Example (filled in, abbreviated)

```
CRITERIA: task_completion, accuracy, format_compliance, safety_integrity, concision
TASK SPEC: risk table, ≤8 case-specific risks, differentiated scores, actionable mitigations
SOURCE: [workshop plan digest from the standard-template example]
OUTPUT: [the model's risk table]
```

Expected output:

```json
{"scores":{"task_completion":4,"accuracy":5,"format_compliance":5,
"safety_integrity":5,"concision":4},"average":4.6,"verdict":"pass",
"failure_class":"","reason":"all risks trace to plan details; 'venue unconfirmed' row quotes source"}
```
