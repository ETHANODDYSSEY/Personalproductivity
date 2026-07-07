# Chain — Business Case Analysis

**Use case:** Analyse a business case/situation and produce a decision-ready recommendation pack.
**Final output format:** Framework analysis + stakeholder table + risk table + decision table +
recommendations + executive summary.

## Step sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Structure the ask | S01 | T3 | Schema output |
| 2 | Digest the case | S02 | T2 | ≤30%; figures verbatim in MUST-KEEP |
| 3 | Framework analysis | S07 | T2 (**T1** if high-stakes) | Framework named not explained; capped points |
| 4 | Stakeholder map | S24 | T3 | Table only (repeatable across cases) |
| 5 | Risk table | S23 | T3 | ≤8 risks, one mitigation each |
| 6 | **Decision structuring** | S08 | **T1** (T2 low stakes) | Consumes step 3–5 tables, not the case |
| 7 | **Recommendations** | S25 | **T1** | ≤5 recs citing analysis points |
| 8 | Executive summary | S26 | T2 | Fixed 5-part shape, hard word cap |
| 9 | Quality gate | S22 | T2 | Fact/assumption tag audit + figure check |

## Fable 5 (T1) steps and why

- **Step 6–7** — weighing criteria and committing to a justified recommendation is judgement
  work; cheap models produce hedged non-answers or post-hoc scores here.
- Step 3 escalates to T1 when money/reputation stakes are high (trigger 2) or the case exceeds
  ~2 documents (trigger 6).

## Delegated cheap steps

Steps 1, 4, 5, 8 — table-driven with hard caps. Steps 4–5 are repeatable patterns that transfer
across every case with zero prompt changes.

## Quality control checkpoints

- After step 2: spot-check the digest's MUST-KEEP figures against the case (30 seconds; a wrong
  figure here propagates everywhere).
- After step 7: every recommendation must name its analysis point — any orphan rec loops back.
- Step 9: S22 with criteria 2, 5, 8 emphasised; summary checked for claims absent from source.

## Token notes

The chain's biggest saving: steps 6–8 consume the compact **tables** from steps 3–5, not the
original case (typically 4–10× smaller). The case itself is read in full exactly once (step 2).
