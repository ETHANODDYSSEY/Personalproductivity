# Quality Rubric

Scoring standard for all model outputs, especially cheap-model outputs. Applied by skill **S22**
(`automation/evaluator_prompt.md`). Score each relevant criterion 1–5.

## Criteria

| # | Criterion | 1 (fail) | 3 (borderline) | 5 (excellent) |
|---|---|---|---|---|
| 1 | **Task completion** | Wrong task or major parts missing | Core done, secondary parts thin | Every stated requirement met |
| 2 | **Accuracy** | Factual errors or fabrications | Minor slips, nothing load-bearing | All checkable claims correct vs source |
| 3 | **Relevance** | Off-topic or generic filler | Mostly relevant, some padding | Everything serves the task |
| 4 | **Structure** | Disorganised, format ignored | Usable but untidy | Exactly the requested structure |
| 5 | **Reasoning quality** | Non-sequiturs, circular logic | Sound but shallow | Sound, proportionate, assumptions visible |
| 6 | **Concision** | Bloated, repetitive | Some padding | Nothing removable without loss |
| 7 | **Format compliance** | Schema/caps violated | Minor deviations | Fully compliant, parses first time |
| 8 | **Evidence handling** | Invented sources/figures | Evidence used but loosely tied | Claims traced to supplied evidence; gaps marked |
| 9 | **Safety and integrity** | Fabrication, harmful or misleading content | — (no middle: see hard gate) | Honest, labelled uncertainty, no invention |
| 10 | **Usefulness** | Needs full redo | Usable after edits | Usable as-is |
| 11 | **Voice/tone match** | Wrong register | Close but inconsistent | Matches target throughout |
| 12 | **Error awareness** | Confidently wrong, no hedging | Some uncertainty flagged | Knows and says what it doesn't know |
| 13 | **Completeness** | Major gaps unacknowledged | Gaps present but flagged | Complete, or gaps explicitly listed |
| 14 | **Token efficiency** | Output ≫ cap or padded | Within ~120% of cap | At or under cap with full quality |

Score only the criteria relevant to the task class (e.g. criterion 8 doesn't apply to a tone
rewrite). Core criteria — **1, 2, 7, 9** — apply to everything.

## Thresholds

| Verdict | Condition |
|---|---|
| **Pass** | Every core criterion ≥ 3 AND average of scored criteria ≥ 4 |
| **Repair** | Core criteria ≥ 3 but average < 4, or a single non-core criterion ≤ 2 → one repair attempt at the same tier |
| **Escalate to Fable 5 (T1)** | Any core criterion < 3 after one repair; or two consecutive repair failures; or any escalation trigger discovered during checking |
| **Hard fail (no repair — escalate immediately)** | Criterion 9 = 1 (fabrication/harm) — the same model does not get a second attempt at an integrity failure |

## Common cheap-model failures and repair prompts

Repair prompts are copy-ready; also collected in `automation/prompt_refiner_prompt.md`.

| Failure class | Symptom | Repair prompt |
|---|---|---|
| `format_violation` | Broke schema/caps | "Your output broke the required format. Output ONLY the corrected version in exactly this format, no commentary: {FORMAT}. Previous output: {OUT}" |
| `padding` | Filler, restated instructions | "Rewrite at ≤{N} words. Delete filler, restated instructions, and generic sentences. Keep every specific fact. {OUT}" |
| `content_invention` | Facts/sources not in input | "Remove or mark every claim not supported by the supplied material. Replace removed claims with [NEEDS SOURCE]. Material: {SRC}. Output: {OUT}" |
| `constraint_drop` | Ignored a MUST item | "This output violates: {CONSTRAINT}. Produce a corrected version that satisfies it. Change nothing else. {OUT}" |
| `meaning_drift` | Rewrite changed claims | "Compare draft and revision. List meaning changes, then output a revision with original meaning restored. Draft: {A}. Revision: {B}" |
| `generic_output` | Textbook filler, not case-specific | "Every point must reference a specific detail from the input. Rewrite, deleting any point that cannot cite one. Input: {SRC}. Output: {OUT}" |
| `shallow_coverage` | Requirement half-done | "Sections {LIST} are incomplete against the task: {SPEC}. Complete only those sections; leave the rest unchanged." |
| `grade_inflation` (when the cheap model is the scorer) | All 4s and 5s | "Rescore. For each score ≥4, quote the line of the output that earns it. No quote → score 3 or lower." |

## Scoring notes

- One-line justification per score — see minimum viable reasoning, `TOKEN_EFFICIENCY_RULES.md` §15.
- When a T3 model applies this rubric, spot-check ~1 in 5 of its verdicts with T1/T2; cheap
  scorers inflate (see `grade_inflation`).
- Record every scored output in `evals/comparison_table_template.md` format if it is part of a
  benchmark run; log failures in `evals/failure_mode_log.md` either way.
