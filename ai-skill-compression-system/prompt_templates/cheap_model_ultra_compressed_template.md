# Template — Cheap Model Ultra-Compressed (Tier 4 / Tier 5)

**Version:** 1.0 · **Target tier:** T4 tiny models; T5 local models

## Purpose

Very cheap models on single-step tasks where token cost must be minimal: classification,
extraction, format conversion, template filling. One task, ≤5 rules, exact output shape.

## Copy-ready prompt

```
{TASK_VERB_PHRASE}
Rules: {R1}; {R2}; {R3}; unknown→"unclear".
Output exactly: {SHAPE}
---
{INPUT}
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{TASK_VERB_PHRASE}` | Imperative, ≤10 words ("Label each line work/personal/admin.") |
| `{R1..R3}` | ≤5 rules total, semicolon-separated, each ≤8 words |
| `{SHAPE}` | Exact output: an enum list, a JSON object with named keys, or one line |
| `{INPUT}` | The item(s); batch up to ~20 similar items |

## Token-saving notes

- Total prompt (excluding input) should be ≤80 tokens.
- The `unknown→"unclear"` reject-option is mandatory — it converts silent guessing into a
  detectable signal you can route to a higher tier.
- Batch similar items (`TOKEN_EFFICIENCY_RULES.md` §6); number them so outputs align:
  `1) …` in → `1: label` out.
- **Always validate output programmatically** against `{SHAPE}` — T4 compliance is good but not
  perfect; validation failure ×2 → escalate to T3.

## Quality risks

- Any judgement content sneaking in ("also assess whether this is a good idea") → garbage.
  T4 does mechanics only.
- Late-batch droop: item 18 scored lazier than item 2. Cap batches where your benchmark shows
  droop starting.
- Tiny models may echo the rules back — if so, add `No commentary.` as a rule (costs 3 tokens,
  saves many).

## Best use cases

S29 routing, tagging/classification, single-field extraction (dates, names, amounts), format
conversion (markdown→JSON), PKM note tagging, S14 at its most constrained.

## Example (filled in)

```
Extract the deadline from each item.
Rules: ISO date only; no year stated→assume 2026; unknown→"unclear".
Output exactly: one line per item, "N: YYYY-MM-DD" or "N: unclear"
---
1) Essay due 14 March
2) Register by end of next month (sent 3 June)
3) Pay whenever convenient
```

Expected output:

```
1: 2026-03-14
2: 2026-07-31
3: unclear
```
