# Chain — Prompt Engineering

**Use case:** Design, test, and harden a reusable prompt for a recurring task — the chain that
builds and maintains every other prompt in this system.
**Final output format:** Versioned prompt template (stored in `prompt_templates/` or a skill
card) + benchmark evidence + known risks.

## Step sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Structure the need | S01 | T3 | Task, target tier, budget, volume/frequency |
| 2 | Check the registry first | human | — | An existing skill may already cover it — reuse beats redesign |
| 3 | **Design the prompt** | S12 | **T1** | Rationale capped at 3 lines; tier-adaptation rules applied |
| 4 | Compress it | S02 pattern / `automation/compression_prompt.md` | T2 | Target: −30% tokens, constraints intact |
| 5 | Benchmark both versions | S30 | T2 scoring | 3–5 tasks from `evals/`; first-output-only rule |
| 6 | Log failures + refine | S12 + failure log | T1/T2 | One change per iteration |
| 7 | Version and store | S28 | T3 | Header: version, date, target tier, benchmark UOR |
| 8 | Regression gate on later edits | S30 | T2 | Re-run the task set before adopting any change |

## Fable 5 (T1) steps and why

- **Step 3** — designing a prompt that makes a T4 model reliable is exactly the "expensive model
  does architecture" principle. The T1 cost is paid **once**; the prompt runs hundreds of times
  on cheap tiers.
- Step 6 diagnosis of *why* a cheap model fails also benefits from T1 (it reads failures the
  cheap model cannot see in itself).

## Delegated cheap steps

Steps 4, 5, 7 — mechanical compression, scoring against a rubric, and documentation. Step 5
scoring runs T2 with 1-in-5 T1 spot-checks (`EVALUATION_HARNESS.md`).

## Quality control checkpoints

- After step 4: diff the compressed prompt's constraints against the original — any dropped MUST
  item is a defect, not a saving.
- After step 5: adopt the compressed version only if UOR is within 5 points of the full version.
- Step 8: regression rules from `EVALUATION_HARNESS.md` (block on UOR drop, new hard failure, or
  −0.3 average).

## Economics rule of thumb

Spend T1 design effort in proportion to run volume: a prompt that runs daily justifies hours of
design and a 10-task benchmark; a prompt that runs twice does not — use the closest registry
skill's compressed prompt and move on.
