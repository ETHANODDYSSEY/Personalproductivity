# Skill Card — Decision Analysis

**Covers registry skills:** S08 (Strategic decision-making), S23 (Risk analysis),
S25 (Recommendation generation).
**Used in chains:** `skill_chains/decision_making_chain.md`,
`skill_chains/business_case_chain.md`.

## Global constraints

- Recommendations are always tagged `[RECOMMENDATION]` and separated from facts and inferences.
- Scores and weights must be justified — no post-hoc scoring to fit a preferred option.
- Contradictory constraints are surfaced, not silently resolved (escalation trigger 9).

---

## S08 — Strategic decision-making (T1 best; T2 minimum)

### Full prompt (T1/T2)

```
Structure this decision.

DECISION: {DECISION}
OPTIONS: {OPTIONS}          (or: "propose 3–5 options")
CONSTRAINTS: {CONSTRAINTS}
DECISION-MAKER CONTEXT: {CONTEXT}

Output:
1. Criteria: ≤5, mutually exclusive, each with weight (sum 100) and a one-line
   reason for the weight.
2. Table: options × criteria, scores 1–5, one-line justification per score.
3. Weighted totals.
4. SENSITIVITY: which single criterion's weight would flip the result, and at what value.
5. [RECOMMENDATION]: one option, 2 lines of reasoning, plus the condition under which
   you would choose differently.
```

### Compressed prompt (T2)

```
S08. ≤5 weighted criteria (sum 100, 1-line why each) → score table 1–5 +1-line
justifications → totals → sensitivity (flip point) → [RECOMMENDATION] + reversal condition.
{DECISION} / {OPTIONS} / {CONSTRAINTS}
```

---

## S23 — Risk analysis (T2/T3)

### Full prompt (T3)

```
Identify risks for the plan below. Maximum 8.

Output table:
| Risk | Likelihood 1–5 | Impact 1–5 | L×I | Mitigation (one action) | Early-warning sign |

MUST:
1. Risks specific to this plan — no generic list items.
2. Differentiated scores (not everything 3/3).
3. Mitigation is an action, not a restatement ("hire earlier", not "manage hiring risk").
4. Early-warning sign is observable.

PLAN DIGEST:
{DIGEST}
```

### Compressed prompt (T3)

```
S23. ≤8 case-specific risks: L 1-5 / I 1-5 / L×I / one-action mitigation /
observable signal. Differentiated scores. {DIGEST}
```

---

## S25 — Recommendation generation (T1 best; T2 minimum)

### Full prompt (T1/T2)

```
Convert the analysis below into recommendations.

CONSTRAINTS: {CONSTRAINTS}
DECISION-MAKER: {WHO_DECIDES}

Output: up to 5 recommendations, priority order. Each:
- [RECOMMENDATION] Action (imperative, 1 line)
- Rationale: cites a specific point from the analysis (name it)
- Effort: H/M/L
- First step: concrete, doable this week
- Trade-off acknowledged: 1 line

MUST: no recommendation without a named analysis point behind it; not everything
may be "high priority".

ANALYSIS (tables from S07/S08/S23/S24):
{ANALYSIS}
```

### Compressed prompt (T2)

```
S25. ≤5 prioritised recs: [RECOMMENDATION] action / rationale-cites-analysis-point /
effort HML / this-week first step / 1-line trade-off. {CONSTRAINTS} /// {ANALYSIS}
```

---

## Typical flow

S01 intake → S02 digest → S07 and/or S24 analysis → S23 risks → S08 decision structure →
S25 recommendations → S26 exec summary → S22 gate. For personal decisions, S07/S24 are often
skippable: S01 → S08 → S23 → S25.
