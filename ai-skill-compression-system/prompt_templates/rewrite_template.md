# Template — Rewrite (Tier 3–4)

**Version:** 1.0 · **Target tier:** T3 (T4 for short texts) · **Skills:** S15, S16

## Purpose

Improve or transform existing text — clarity polish (S15) or tone shift (S16) — with meaning
locked. The most-used cheap-tier template for writing work.

## Copy-ready prompt

```
Rewrite the text below. Mode: {MODE}   (polish = clearer/tighter, same voice |
tone-shift = change voice to {TONE}, same content)

MUST:
1. Meaning, claims, and hedging strength unchanged.
2. Keep verbatim: all numbers, names, and these terms: {TERMS}.
3. {LENGTH_RULE}  (e.g. "±10% of original" / "≤200 words")
4. {REGISTER_OR_TONE_RULE}  (polish: "register: {REGISTER}" | tone-shift: match this
   example line: "{EXAMPLE_LINE}")
5. No filler openings or apologies.

Output: rewritten text, then "CHANGES:" ≤5 bullets (types of edits made).

TEXT:
{TEXT}
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{MODE}` | `polish` or `tone-shift` |
| `{TONE}` / `{REGISTER}` | Target voice, named plainly ("formal", "warm but brief") |
| `{EXAMPLE_LINE}` | One line exemplifying the target tone (tone-shift mode only) |
| `{TERMS}` | Terms that must survive verbatim |
| `{LENGTH_RULE}` | Hard bound — always present |
| `{TEXT}` | The text; long documents section by section |

## Token-saving notes

- One template serves both S15 and S16 — one `{MODE}` switch instead of two prompts to maintain.
- The example line replaces paragraphs of tone description at ~10% of the cost.
- Section-wise processing keeps each call ≤4k tokens and prevents drift.

## Quality risks

- **Meaning drift** is the classic failure: "polishing" that softens a claim or deletes a
  load-bearing hedge. MUST 1 + the CHANGES log + the `meaning_drift` repair prompt
  (QUALITY_RUBRIC.md) are the controls.
- Tone caricature in tone-shift mode — the example line anchors against it.

## Best use cases

Polishing S06/S14/S20 drafts; formalising notes; adapting one text for two audiences (run twice
with different `{TONE}`).

## Example (filled in)

```
Rewrite the text below. Mode: tone-shift = change voice to "concise and professional",
same content.

MUST:
1. Meaning, claims, and hedging strength unchanged.
2. Keep verbatim: all numbers, names, and these terms: "extension request".
3. ≤120 words.
4. Match this example line: "I'm writing to request a short extension on the final report."
5. No filler openings or apologies.

Output: rewritten text, then "CHANGES:" ≤5 bullets.

TEXT:
hey so basically I've been swamped and the report that's due friday is like 70% done but
honestly the last section needs proper time... any chance of getting maybe monday instead?
that would really save me. it's the data section that's left mostly.
```
