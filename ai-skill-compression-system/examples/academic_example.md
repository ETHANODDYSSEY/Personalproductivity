# Worked Example — Academic Assignment

> **Illustrative only.** This walkthrough shows how the chain and prompts fit together. The
> "output sketch" sections describe what a compliant output looks like — they are not real model
> outputs or benchmark results.

## The task

"2,000-word essay: 'Evaluate the impact of remote work on early-career employees.' Marking
criteria supplied: argument (40%), evidence use (30%), structure (15%), style (15%). Due in two
weeks. Six sources gathered."

## Chain run (`skill_chains/academic_assignment_chain.md`)

### Step 1–2 — Intake + digest (T3)
S01 spec: deliverable = 2,000-word argumentative essay; stakes = high (assessed);
ambiguity = low. Criteria carried verbatim in the S02 MUST-KEEP. Sources digested separately,
~250 words each.

### Step 3 — Outline + research questions (T1)
Fable-max template. Output: a thesis position, 4 section outline with word allocations, and per
section which of the 6 sources feed it. ~400 output tokens; this is the quality-determining call.

### Step 4–5 — Source evaluation + synthesis (T2/T1)
S04 table flags one source as skip (blog, no method). S05 produces ~9 tagged findings, one
contradiction (two sources disagree on isolation effects) flagged for the essay to address —
a marker of argument quality, not a problem.

### Step 6 — Section drafting (T3, repeatable)
Compressed prompt per section:

```
S06. Draft "Development and mentoring" (550w ±10%), findings only, [NEEDS SOURCE] gaps,
UK academic register, topic-sentence-first. Order: mentoring access, informal learning,
counter-case from F7. FINDINGS: [F2, F3, F7 + contradiction note]
```

**Output sketch:** 540 words, every claim tied to a supplied finding, the F7 counter-case
addressed rather than ignored, one `[NEEDS SOURCE]` where the draft wants a stat no source
provides.

### Steps 7–9 — Polish, rubric check, fixes (T3/T2)
S15 per section. S21 table against the four criteria — e.g. "evidence use: Partial — §2 leans on
one source; fix: bring F5 in". Fix loop re-drafts only §2.

### Step 10 — Gate (T2)
S22 with criteria 1, 2, 4, 8, 9. Fabricated-citation check against the source list is the hard
gate.

## Token accounting (planning estimate)

| Step | Tier | Approx tokens |
|---|---|---|
| Intake + digests | T3 | ~2,500 |
| Outline (T1) | T1 | ~1,200 |
| Eval + synthesis | T2/T1 | ~2,800 |
| 4 section drafts + polish | T3 | ~6,000 |
| Rubric check + fixes + gate | T2/T3 | ~3,000 |

Single-call T1 alternative: the full brief + six sources ≈ 12,000+ tokens in one frontier call,
with no per-section control and no audit trail. The chain moves ~60% of the token volume to T3
rates and keeps T1 where it changes the outcome (outline, synthesis).

## What would trigger escalation

Sources contradicting on the *core* thesis (trigger 6 escalates synthesis review), or criteria
weightings that conflict with the brief (trigger 9 → surface to user, don't guess).
