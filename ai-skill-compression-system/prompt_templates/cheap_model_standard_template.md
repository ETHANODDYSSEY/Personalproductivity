# Template — Cheap Model Standard (Tiers 2–3)

**Version:** 1.0 · **Target tier:** T2–T3

## Purpose

Routine tasks with moderate structure: drafting from an outline, rewriting, table-based analysis,
planning. The workhorse template — less context, more structure.

## Copy-ready prompt

```
TASK: {TASK_ONE_LINE}

MUST (all of these — max 7):
1. {CONSTRAINT_1}
2. {CONSTRAINT_2}
3. Use ONLY the material below; mark anything missing as [UNKNOWN] — do not guess.
4. {LENGTH_CAP} (e.g. "≤300 words")
5. British English.

OUTPUT FORMAT:
{FORMAT}   (exact table columns / section headings / schema)

MATERIAL:
{MATERIAL}
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{TASK_ONE_LINE}` | One sentence, imperative ("Draft the email…", "Build the risk table…") |
| `{CONSTRAINT_1..n}` | ≤7 total, one rule each, no compound sentences |
| `{LENGTH_CAP}` | Hard cap in words/rows — always present |
| `{FORMAT}` | Exact output shape; a table header row is worth 50 words of description |
| `{MATERIAL}` | S02-digested content, ideally ≤4k tokens |

## Token-saving notes

- Fixed skeleton first, `{MATERIAL}` last → cache-friendly prefix on providers with caching.
- The MUST list replaces paragraphs of guidance; each item is checkable by S22.
- Rule 3 (use-only + [UNKNOWN]) is the anti-hallucination device — never remove it.
- No examples unless the format failed zero-shot on your benchmark; then exactly one.

## Quality risks

- More than 7 MUST items → random constraint dropping. Chain the task instead.
- Vague format ("a nice summary") → rambling. Always name the exact shape.
- Overlong `{MATERIAL}` quietly degrades compliance before it degrades content — digest first.

## Best use cases

S06 section drafts, S14 slides, S15/S16 rewrites, S17 emails, S18/S19 plans, S23/S24 tables,
S26 summaries, S27 restructuring.

## Example (filled in)

```
TASK: Build the risk table for the plan below.

MUST (all of these):
1. Maximum 8 risks, each specific to this plan — no generic list items.
2. Differentiated scores — not everything 3/3.
3. Use ONLY the material below; mark anything missing as [UNKNOWN] — do not guess.
4. Mitigations are actions ("hire the second tutor by August"), not restatements.
5. British English.

OUTPUT FORMAT:
| Risk | Likelihood 1–5 | Impact 1–5 | L×I | Mitigation | Early-warning sign |

MATERIAL:
Plan: launch a paid study-skills workshop series in September. Budget £900. One tutor
confirmed, second in discussion. Venue provisional (library room, free, unconfirmed).
Marketing via student union newsletter only. Break-even at 25 sign-ups across 6 sessions.
```
