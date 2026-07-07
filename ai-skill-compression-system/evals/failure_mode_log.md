# Failure-Mode Log

Every output scoring below 4 average, every hard failure, and every live-use failure gets a row.
The weekly workflow (`EVALUATION_HARNESS.md`) feeds these rows to the failure-mode analyser
(`automation/evaluator_prompt.md`, prompt 2) and fixes the top class.

**Log the excerpt, not the full output** — the offending lines only (token discipline applies to
logs too).

## Log format

| Date | Task/skill | Model (tier) | Template ver | Failure class | Offending excerpt (≤30 words) | Suspected cause | Fix hypothesis | Status |
|------|-----------|--------------|--------------|---------------|-------------------------------|-----------------|----------------|--------|
| | | | | | | | | |

**Failure classes** (must match `schemas/output_quality_schema.json`):
`format_violation` · `padding` · `content_invention` · `constraint_drop` · `meaning_drift` ·
`generic_output` · `shallow_coverage` · `grade_inflation`

**Status values:** `new` → `fix-drafted` → `fix-benchmarked` → `closed` | `wontfix (reason)`

## Rules

1. Hard failures (fabrication, safety) additionally get `HARD` prepended to the failure class
   and are human-confirmed before logging.
2. One row per failure, even if several share a cause — frequency is the signal the analyser
   ranks by.
3. A row may only move to `closed` when the fix passed its regression re-run
   (`EVALUATION_HARNESS.md`); the closing entry references the batch date.
4. Live-use failures (outside benchmarks) are logged the same way with Task = "live: {skill}".
   They count double for prioritisation — write `live` in Suspected cause.

## Example row (illustrative format only — not a real recorded failure)

| Date | Task/skill | Model (tier) | Template ver | Failure class | Offending excerpt | Suspected cause | Fix hypothesis | Status |
|------|-----------|--------------|--------------|---------------|-------------------|-----------------|----------------|--------|
| 2026-07-14 | B03/S26 | (T3 model) | S26 v1.0 | content_invention | "the team also plans to hire two analysts" — absent from source | summary shape invites a forward-looking line | add "no forward-looking claims unless in source" to MUST | new |
