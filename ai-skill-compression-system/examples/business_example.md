# Worked Example — Business Case

> **Illustrative only.** Output sketches describe compliant outputs; they are not real model
> runs or benchmark results.

## The task

"Should my two-person tutoring side-business add group workshops alongside 1-to-1 sessions?
I've written a one-page summary of finances and demand signals. Recommendation by Sunday."

## Chain run (`skill_chains/business_case_chain.md`)

### Steps 1–2 — Intake + digest (T3/T2)
S01: stakes = medium-high (own money, reversible-ish); ambiguity = low. Router note: trigger 2
borderline — judgement steps go T1, table steps stay cheap. S02 digest carries the figures
verbatim: session rate, workshop price point, room cost, current demand numbers.

### Step 3 — Framework analysis (T2)
Compressed prompt:

```
S07 SWOT→"add group workshops?". ≤4/quadrant, tag F/A, "So what:" line each,
case-specific only. [digest]
```

**Output sketch:** e.g. Strength "[F] 14-person waiting list — So what: group format converts
excess demand without more tutor hours." Weakness "[A] no group-teaching experience — So what:
pilot before committing to a term." Every point tied to a digest detail; assumptions visible.

### Steps 4–5 — Stakeholders + risks (T3)
S24 small table (co-tutor, existing 1-to-1 clients, venue). S23 risk table: ≤8 rows —
cannibalisation of 1-to-1 revenue, room booking dependency, no-show economics at the price
point, each with one action and one early-warning sign.

### Step 6 — Decision structure (T1)
S08 with options {don't / pilot 4 weeks / full term launch}. Criteria proposed: net income
effect, tutor-hours load, downside if it flops, learning value. Weighted table + sensitivity:
"flips to 'don't' if room cost assumption rises above £X — verify before Sunday."

### Steps 7–8 — Recommendation + summary (T1/T2)
S25: "[RECOMMENDATION] Run a 4-week pilot..." citing the S08 totals and the S23 cannibalisation
risk (with its mitigation). S26 exec summary at ≤150 words in the fixed five-part shape — the
version that actually gets read on Sunday.

### Step 9 — Gate (T2)
S22 emphasis: every figure in the summary matches the digest; the recommendation follows the
table rather than vibes; F/A tags audited.

## Why the tier split pays

The case is read in full once (digest). Steps 3–5 output ~1,000 tokens of tables at cheap rates;
steps 6–7 — the only genuinely hard judgement, maybe 1,500 T1 tokens — consume those compact
tables instead of the original page. The expensive model never sees raw material it didn't need.

## Escalation notes

If the digest had revealed contradictory constraints ("no extra hours" + "maximise income now"):
trigger 9, surface at intake. If real money at genuine risk (loan, lease): trigger 2 fully —
whole chain T1 + the human decides with the table, not from it.
