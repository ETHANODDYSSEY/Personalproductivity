# Chain — Decision-Making

**Use case:** A consequential choice with multiple options (course selection, tool adoption,
job offer, purchase, strategy pick).
**Final output format:** Weighted decision table + sensitivity note + tagged recommendation +
risk table.

## Step sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Structure the decision | S01 | T3 | Deliverable = "a decision on X by {date}"; stakes rated |
| 2 | Digest supporting material | S02 | T3 | Only if material >300 tokens |
| 3 | Stakeholder pass (if others affected) | S24 | T3 | Table; skip for solo decisions |
| 4 | **Decision structuring** | S08 | **T1** (T2 if stakes medium/low) | Criteria + weights + scored table + sensitivity |
| 5 | Risk pass on leading option | S23 | T2–T3 | ≤8 risks on ONE option only |
| 6 | **Recommendation** | S25 | **T1** (T2 low stakes) | Cites table rows; includes reversal condition |
| 7 | Quality gate | S22 | T2 | Post-hoc-scoring audit; criteria exclusivity check |

## Fable 5 (T1) steps and why

- **Step 4** — criteria design is the decision. Cheap models propose overlapping criteria and
  score to fit a vibe; frontier models are meaningfully better at weights and sensitivity.
- **Step 6** — committing to a justified recommendation with a reversal condition.
- Triggers 2 (consequence) and 4 (legal/financial) route the whole chain to T1 + human.

## Delegated cheap steps

Steps 1–3, 5 — structured tables from digests. For **low-stakes recurring decisions** (which
tool, which format), the whole chain can run T2/T3 once the S08 template is proven on the
benchmark.

## Quality control checkpoints

- After step 4: sensitivity note present? If a 10% weight shift flips the result, the decision is
  closer than the table implies — say so.
- Step 7 audit questions: Are criteria mutually exclusive? Does any score lack a justification?
  Does the recommendation follow from the totals, or contradict them?

## Honest limit

A decision table structures judgement; it does not replace it. The model recommends
(`[RECOMMENDATION]` tag); the human decides. Never let any tier present a recommendation as
the only rational option.
