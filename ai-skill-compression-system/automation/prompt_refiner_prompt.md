# Automation — Prompt Refiner + Cheap-Model Repair

Two copy-ready prompts. Refiner runs at **T1/T2** (it designs for cheaper models); repair runs
at **the same tier that produced the failure** (one attempt, then escalate).

---

## 1. Prompt Refiner

Improves an existing template using observed failures. Used in
`skill_chains/prompt_creation_chain.md` step 6 — one change per iteration, always benchmarked.

```
Refine this prompt template. Make EXACTLY ONE change, targeting the failure pattern.

INPUTS:
CURRENT TEMPLATE (version {V}):
{TEMPLATE}

FAILURE PATTERN (from failure-mode analyser):
{PATTERN}

FIX HYPOTHESIS:
{HYPOTHESIS}

RULES:
1. One change only: add/remove/reword a single rule, cap, or format element.
2. Do not grow the template by more than 20 tokens; prefer changes that shrink it.
3. All existing constraints survive unless the change explicitly replaces one.
4. Target tier unchanged — do not fix a T4 prompt by assuming T2 capability.

Output:
REVISED TEMPLATE (version {V+1}):
<template>
CHANGE: <one line — what changed and why it addresses the pattern>
RISK: <one line — what this change could break>
RERUN: <which benchmark tasks must be re-run before adopting>
```

**Token control:** the one-change rule keeps diffs reviewable and benchmarks attributable —
multi-change "improvements" make regression causes untraceable.

---

## 2. Cheap-Model Repair Prompt

Generic repair wrapper for a failed output. The specific `{REPAIR_INSTRUCTION}` comes from the
failure class table in `QUALITY_RUBRIC.md`. One repair attempt at the same tier; a second
failure escalates (never argue with a cheap model twice).

```
Your previous output failed a quality check.

FAILURE: {FAILURE_CLASS} — {REASON_LINE}

FIX INSTRUCTION:
{REPAIR_INSTRUCTION}

RULES:
1. Fix ONLY the named failure. Change nothing else.
2. Keep everything that passed: same format, same correct content.
3. Output the corrected version only — no apology, no explanation.

ORIGINAL TASK CONSTRAINTS (still binding):
{MUST_LIST}

PREVIOUS OUTPUT:
{OUTPUT}
```

**Per-class repair instructions** (from QUALITY_RUBRIC.md, restated for copy-paste):

| failure_class | {REPAIR_INSTRUCTION} |
|---|---|
| format_violation | Output ONLY the corrected version in exactly this format: {FORMAT} |
| padding | Cut to ≤{N} words. Delete filler, restated instructions, generic sentences. Keep every specific fact. |
| content_invention | Remove or mark [NEEDS SOURCE] every claim not in the supplied material: {SOURCE_REF} |
| constraint_drop | Satisfy this constraint: {CONSTRAINT}. Change nothing else. |
| meaning_drift | Restore the original meaning of the listed changed claims: {DRIFT_LIST} |
| generic_output | Every point must cite a specific input detail; delete points that cannot. |
| shallow_coverage | Complete only sections {LIST} against the task spec; leave the rest unchanged. |

**Token control:** the repair prompt re-sends the MUST list and previous output, not the full
original context — typically 40–60% smaller than a fresh attempt, and it converges better
because the passing parts are anchored.
