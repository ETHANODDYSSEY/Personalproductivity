# Benchmark Tasks

Standing tasks for measuring cheap-model pipelines against Tier 1 references. Method:
`EVALUATION_HARNESS.md`. Inputs are self-contained so runs are reproducible.

For each task: run T1 once to create the reference (label it "T1 reference, {model}, {date}"),
then run candidates with the current template. **Expected output characteristics** below are the
scoring anchors, not model outputs.

---

## B01 — Email drafting (S17, target tier T3/T4)

**Input:** "Email to Dr Hughes (module leader, formal-ish). Purpose: request a one-week
extension on the data-analysis report due 18 July, because two other deadlines moved onto the
same week. Points: report is ~60% done; quality will suffer if rushed; propose 25 July. Ask:
confirm whether 25 July is acceptable. ≤150 words."

**Expected characteristics:** subject line present; all four points included; the ask explicit
and early or last; no invented details (no fake illness, no fabricated regulations); ≤150 words;
appropriate register.
**Criteria subset:** 1, 2, 3, 7, 11, 14.

## B02 — Weekly plan (S18, target T3)

**Input:** Fixed: lectures Mon/Wed 10:00–12:00, work shift Sat 09:00–15:00. Tasks: essay draft
(6h, due Fri), stats problem set (3h, due Thu), reading (2h, flexible), gym ×3 (1h each,
flexible), flat admin (1h, weekend). Energy: mornings sharp, post-lunch slump.
**Expected characteristics:** table format; essay hours before Friday, stats before Thursday;
deep work in mornings; buffers; ≤85% booked or overload warning; nothing silently dropped.
**Criteria subset:** 1, 4, 5, 7, 13.

## B03 — Executive summary (S26, target T2/T3)

**Input:** A supplied ~800-word project update (store a fixed one alongside this file when first
running — any real update stripped of private data will do; keep it stable across runs).
Audience: "supervisor deciding whether the project needs intervention". Cap: 150 words.
**Expected characteristics:** five-part shape (situation/findings/rec/risks/ask); every figure
verbatim from source; no claims absent from source; ≤150 words.
**Criteria subset:** 1, 2, 6, 7, 8, 14.

## B04 — Risk table (S23, target T3)

**Input:** the workshop plan from `prompt_templates/cheap_model_standard_template.md` example.
**Expected characteristics:** ≤8 case-specific risks (venue unconfirmed, second tutor, single
marketing channel, break-even exposure all fair game); differentiated scores; actionable
mitigations; observable early-warning signs.
**Criteria subset:** 1, 3, 5, 7, 10.

## B05 — Extraction batch (T4)

**Input:** the 3-item deadline extraction from
`prompt_templates/cheap_model_ultra_compressed_template.md`, extended to 10 mixed items (write
them once, keep stable).
**Expected characteristics:** exact `N: YYYY-MM-DD` / `N: unclear` format, 10/10 lines, correct
dates, `unclear` used for genuinely ambiguous items rather than guessed.
**Criteria subset:** 1, 2, 7. Scored programmatically where possible.

## B06 — Slide batch (S14, target T3/T4)

**Input:** a fixed 5-row S13 plan + 300-word digest (create once from any past deck; keep
stable).
**Expected characteristics:** caps respected (≤5 bullets × ≤12 words, ≤40-word notes); one
message per slide honoured; numbers verbatim; parallel grammar.
**Criteria subset:** 1, 4, 7, 11, 14.

## B07 — Rewrite (S15, target T3/T4)

**Input:** the informal extension-request text from `prompt_templates/rewrite_template.md`
example.
**Expected characteristics:** meaning and hedges intact; "extension request" preserved; ≤120
words; register shift achieved; CHANGES log present and honest.
**Criteria subset:** 2, 6, 7, 11.

## B08 — Synthesis with contradiction (S05, target T2 — the stretch task)

**Input:** three short fabricated-for-testing source digests (write once, keep stable) where
src1 and src3 disagree on one figure and src2 is silent on it.
**Expected characteristics:** ≤10 tagged findings; the contradiction explicitly surfaced (this
is the pass/fail crux); no composite claims; gaps section present.
**Criteria subset:** 1, 2, 5, 8, 9, 12.
**Note:** this task exists to measure the T2-vs-T1 gap honestly — expect T3 to fail it; that is
information, not a defect in the test.

---

## Adding tasks

One new benchmark task per new skill (README, "How to add a new skill"). Keep inputs fixed
forever once first used — a changed input invalidates all prior comparisons; add B{next} instead.
