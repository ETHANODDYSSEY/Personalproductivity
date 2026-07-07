# Skill Card — Writing and Editing

**Covers registry skills:** S15 (Writing improvement), S16 (Tone transformation).
**Used in chains:** most chains (polish step); `skill_chains/academic_assignment_chain.md`,
`skill_chains/research_report_chain.md`.

## Global constraints

- **Meaning is inviolable.** Editing never changes claims, hedges, numbers, or named terms.
- Length bounds stated and respected.
- British English unless the source text is deliberately otherwise.

---

## S15 — Writing improvement (T3; T4 acceptable for short texts)

### Full prompt (T3)

```
Improve the clarity, flow and concision of the text below.

MUST:
1. Do NOT change meaning, claims, or hedging strength.
2. Preserve these terms verbatim: {TERMS}.
3. Keep all numbers and names exactly as written.
4. Target register: {REGISTER}.
5. Length: {LENGTH_RULE} (e.g. "within ±10% of original" or "≤400 words").

Output: the revised text, then "CHANGES:" with ≤5 bullets summarising edit types.

TEXT:
{TEXT}
```

### Compressed prompt (T4)

```
S15. Polish only: same meaning/claims/hedges, keep {TERMS} + all numbers,
register {REGISTER}, {LENGTH_RULE}. Output text + CHANGES≤5. {TEXT}
```

### Notes
- Edit long documents **section by section**; whole-document passes at T3/T4 drift.
- The change log is the audit trail — check it against the meaning-drift repair prompt if
  anything looks off (`meaning_drift` in QUALITY_RUBRIC.md).

---

## S16 — Tone transformation (T3/T4)

### Full prompt (T3)

```
Rewrite the text in a {TONE} tone.

MUST:
1. Every content point survives — nothing dropped, nothing added.
2. ≤{N} words.
3. Match this example of the target tone: "{EXAMPLE_LINE}"
4. No apologetic openings or filler ("I hope this finds you well").

TEXT:
{TEXT}

Output: rewritten text only.
```

### Compressed prompt (T4)

```
S16→{TONE}, all points kept, ≤{N}w, match: "{EXAMPLE_LINE}". No filler. {TEXT}
```

### Notes
- One exemplar line of the target tone outperforms a paragraph describing it, at ~10% of the
  token cost (`TOKEN_EFFICIENCY_RULES.md` §7–8).
- Chain S16 after S15, not before — polish content first, then shift tone.

---

## Choosing between S15 and S16

| You want | Use |
|---|---|
| Same voice, better prose | S15 |
| Different voice, same content | S16 |
| Both | S15 → S16 (two cheap calls beat one confused one) |
| Content problems fixed | Neither — go back to the drafting skill |
